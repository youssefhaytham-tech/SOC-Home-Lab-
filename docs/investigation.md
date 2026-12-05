# Investigation

How the demonstration intrusion was reconstructed from telemetry (final report, Chapter 3). The attack itself is in [attack-scenario.md](attack-scenario.md); the dashboard reading guide is in [../dashboards/README.md](../dashboards/README.md).

## Executive summary

A single-host intrusion against the Debian 13 SSH server (192.168.10.10): reconnaissance → successful SSH brute force of the `itadmin` test account → host discovery → full privilege escalation via that account's unrestricted sudo. **No lateral movement beyond the target host was observed.** OPNsense blocks the attacker VM from the rest of SOC-LAN, but that does not protect against movement *from* the compromised SSH server: it shares the SOC-LAN segment with Splunk and the analyst PC, so that traffic does not pass through the firewall. Centralised logging (OPNsense, Suricata, auditd, Splunk) provides evidence across all stages.

## Timeline (4 December 2026)

| Time | Stage | Evidence | Report figure |
|---|---|---|---|
| 06:07 | Reconnaissance | Nmap finds 22/tcp open | 2.2 |
| 06:14 | Brute force | Hydra recovers the `itadmin` password (weak test password, `<LAB_PASSWORD_ITADMIN>`) | 2.3 |
| 06:15–06:28 | Access and discovery | Discovery commands; `sudo -l` shows `(ALL:ALL)` full rights | 2.4, 2.5, 3.8 |
| 06:31–06:32 | Sensitive files | `shadow` and `sudoers` audit events | 3.3 |
| 06:46–08:10 | Detection | Logins after failures marked SUSPICIOUS | 3.7 |
| 08:40–08:51 | File access | Blocked without sudo, SUCCEEDED with sudo | 3.7 |

## Diamond Model (report §3.2)

| Vertex | This incident |
|---|---|
| **Adversary** | External actor operating from the attacker VM (10.10.10.10), shown consistently by the Hydra output, the Splunk authentication search and the dashboard |
| **Infrastructure** | Entry through the OPNsense ATTACK-LAN interface via the single logged pass rule FW-02 into SOC-LAN (192.168.10.0/24); the firewall itself and all other SOC-LAN hosts are blocked to the attacker VM |
| **Capability** | Nmap service enumeration, a Hydra SSH dictionary attack against a weak test password, native Linux discovery commands, and sudo abuse of an `(ALL:ALL)` grant — including reads of `/etc/shadow` and writes to `/etc/sudoers.d/` |
| **Victim** | Debian 13 SSH server, 192.168.10.10 (`ssh-server`) — the `itadmin` test account |

## MITRE ATT&CK mapping (report §3.4)

| Attack stage | MITRE technique | Detection source | Evidence |
|---|---|---|---|
| Reconnaissance | T1595 / T1046 — Active Scanning / Network Service Discovery | OPNsense log / Suricata custom SOC signature | Nmap scan to tcp/22 (Fig. 2.2); Suricata alerts on port 22 from an earlier session (Fig. 3.6) |
| Credential Access / Initial Access | T1110.001 — Brute Force: Password Guessing; T1078 — Valid Accounts | Suricata SOC signature / Splunk auth search | Hydra recovers the weak test password (Fig. 2.3); Failed/Accepted pattern in the auth search (Fig. 3.1) |
| Discovery | T1082 / T1087.001 / T1033 — System, Account and Owner Discovery | auditd `discovery_cmds` | `whoami`, `id`, `uname`, `hostname`, `cat /etc/passwd` (Figs. 2.5–2.6); `discovery_cmds` search (Fig. 3.2) |
| Privilege Escalation | T1548.003 — Abuse Elevation Control: Sudo and Sudoers | auditd / `sudo -l` output | `sudo -l` returns `(ALL : ALL) ALL` (Fig. 2.5) |
| Credential Access | T1003.008 — OS Credential Dumping: `/etc/passwd` and `/etc/shadow` | auditd `shadow_access` | `sudo cat /etc/shadow` — recorded as SUCCEEDED in the dashboard (Fig. 3.7); combined sudoers/shadow search (Fig. 3.3) |
| Persistence (simulated) | T1548.003 / T1098 — Sudoers modification | auditd `sudoers_tampering` | Labelled files `soc-backdoor-simulation` and `good` created in `/etc/sudoers.d/` — containing no sudoers rules (Figs. 2.7, 3.7) |
| Command & Control | T1071 — **not simulated** | Blocked by design (FW-01/FW-05) | SOC-LAN → ATTACK-LAN and attacker VM → rest of SOC-LAN are blocked at OPNsense (Fig. 1.1) |

## How each Splunk search is read (report §3.5 lessons)

1. **Authentication search (Fig. 3.1) — correlation is the technique.** The search reduces the raw auth log to one row per attempt (user, source, status extracted by `rex`). Read the *pattern*: same account, same source (10.10.10.10), Accepted logins within seconds of clusters of Failed attempts. No single event shows compromise; the correlation does. This is the evidence base for Playbook 1.
2. **Parallel-login ordering.** In the 06:40 cluster the Accepted event is logged slightly *before* the Failed ones — expected when Hydra tries several passwords in parallel. Do not dismiss a success because it precedes some failures, and expect the dashboard Panel 1 to show such a login as Normal (it counts only earlier failures).
3. **Discovery search (Fig. 3.2) — context, not content.** `uname`/`id` events are benign in isolation; their value is which account ran them and how soon after a brute force. This search does not show account or source, and can include previous days' events — the dashboard's per-user discovery panel presents the same data aggregated.
4. **Sensitive-file search (Fig. 3.3) — one action = several audit records.** A single sudo action generates multiple records (sudo invocation, `unix_chkpwd` check, file operation), so raw counts overstate distinct actions. `sudo`/`unix_chkpwd` records also occur in normal sudo use. The dashboard deduplicates the same activity into file events: **raw search for evidence, deduplicated dashboard for the overview — use both, for different questions.**
5. **Suricata search (Fig. 3.4) — check the port before citing the alert.** The visible flows under the custom signature were DNS (UDP to 8.8.8.8:53 / 1.1.1.1:53), because the rule is too broad. The network layer corroborates the host layer only when the alert actually matches the traffic its name claims. See [../detections/suricata-rule-notes.md](../detections/suricata-rule-notes.md).
6. **Always state the time window** behind any count: a search snapshot and a cumulative dashboard describe the same incident at different times and aggregation levels, and their totals legitimately differ.
