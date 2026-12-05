# Incident response

NIST SP 800-61 applied to the demonstration incident (final report, Chapter 4).

> **Framework note:** this project follows the **SP 800-61 Rev. 2** four-phase life cycle. Rev. 2 was **withdrawn in April 2025 and superseded by Rev. 3** — the Rev. 2 phases are used here because the project and its playbooks were structured around them; a production programme should map this material to Rev. 3.

**Severity: Critical.** Confirmed, complete compromise of the target host: a brute-forced administrator credential with unrestricted sudo, a successful `/etc/shadow` read, and demonstrated sudoers persistence. Observed activity was limited to one host — but the firewall does not by itself prevent movement from that host to others on SOC-LAN (same segment).

## Phase 1 — Preparation

Established *before* the simulated attack:

- OPNsense firewall rules (FW-01–FW-05) and Suricata with the custom SOC signature on the inspected interfaces.
- auditd on the target with keyed rules (`discovery_cmds`, `shadow_access`, `sudoers_tampering`), loaded via `augenrules`.
- Splunk receiving OPNsense/Suricata syslog (UDP 1514) and host logs via the Universal Forwarder (TCP 9997), with **six SPL detection queries and four scheduled alerts configured in advance**, feeding the SOC dashboard.
  - TODO: alert configuration files are not in this repo — names/thresholds are as documented in the final report. See [../detections/README.md](../detections/README.md).
- The five [playbooks](playbooks/README.md).

Preparation is what made the chain reconstructable from logs alone.

## Phase 2 — Detection and analysis

- **Authentication:** the Failed/Accepted search shows the brute-force pattern for `itadmin` from 10.10.10.10 — Accepted logins within seconds of failure clusters. This is what the "SSH Brute Force Detected" alert is built on; its verdict behaviour is visible on dashboard Panel 1 (SUSPICIOUS).
- **Discovery:** the Post-Exploitation Discovery detection matches the `discovery_cmds` events on `ssh-server`, independently confirming the discovery stage.
- **Sensitive files:** events match the `shadow_access` and `sudoers_tampering` keys; the dashboard presents the same activity deduplicated (Sensitive File Events) and records the wrong-sudo-password attempts (Sudo Violations).
- **Network:** Suricata events under the custom signature populate the Network IDS Alerts tile — but the visible December events are DNS traffic, so their volume is **not** a measure of SSH attack activity; port-22 alerts are evidenced from an earlier session at the firewall.
- **Note:** the alert for sudo use by an account *not* in sudoers correctly has no match for `itadmin`, which holds an `(ALL:ALL)` grant. Absence of that alert is not absence of escalation.

## Phase 3 — Containment, eradication and recovery

**Containment**

- The attacker IP 10.10.10.10 was blocked at OPNsense with a block rule placed **above** the SSH pass rule FW-02 (equivalently: disable FW-02).
- **The compromised `itadmin` account was disabled** (completed action, per the project team's later edit — not merely recommended).

**Eradication**

- The SSH server was searched for added or modified files; findings were investigated and the unauthorised files deleted — including the persistence-simulation files in `/etc/sudoers.d/` (`soc-backdoor-simulation`, `good`).
- `/etc/shadow` must be treated as **exposed**: rotate the credentials of **all** accounts on the host, not just `itadmin`.
- Review `/etc/sudoers` and `/etc/sudoers.d/`; remove or reduce the `(ALL:ALL)` sudo grant.

**Recovery**

- Weak passwords were replaced with strong passwords, with periodic rotation applied.
- Confirm the firewall and Suricata rules are intact and logging; keep monitoring the dashboard and alerts for recurrence before returning the host to normal use.

## Phase 4 — Post-incident activity (lessons learned)

- **Root cause:** the compromised account's weak password — a short numeric test password is trivially brute-forced by a wordlist attack.
- Granting an SSH-exposed account unrestricted `(ALL:ALL)` sudo turns any credential compromise into full root compromise with no intermediate barrier.
- Splunk's default alert schedule (once per day) delayed detection in earlier sessions; alerts were re-run manually during this exercise. In production, scheduling must match the acceptable detection latency.
- Detection content built in advance (SPL queries, auditd keys, Suricata signatures) made the chain reconstructable from logs alone — preparation validated.
- Always state the time window behind any quoted count (see [investigation.md](investigation.md)).
- Detection rules must be tested for precision: the custom Suricata rule also fired on DNS traffic and must be limited to TCP port 22 with a rate threshold.

## Future work (not implemented)

- **VLAN isolation:** separate the SSH server from the SIEM and analyst PC into different VLANs (or restrict traffic between them with host firewalls), so a compromised SSH server cannot reach them on a shared segment. **Not configured in the current lab.**
- **Multi-factor authentication:** require a second factor for SSH logins (one-time code or hardware security key). **Not implemented in the current lab.**
- Narrow the custom Suricata rule to TCP/22 with a threshold; move SSH to key-based authentication and disable password authentication.
