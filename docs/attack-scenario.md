# Attack scenario

The simulated attack, stage by stage, as run in the demonstration on **4 December 2026** (final report, Chapter 2). One test account: **`itadmin`**. The sensitive-file stage is analysed for the `itadmin` test only.

> ⚠️ **Lab safety:** run these commands **only** inside this isolated lab, from the attacker VM (10.10.10.10) against the lab SSH server (192.168.10.10). Never against any other system. Passwords below are placeholders — use your own lab values (`<LAB_PASSWORD_ITADMIN>`).

## Stage 0 — Preconditions

Lab built per [setup/](setup/virtualbox-networks.md); Splunk receiving on TCP 9997 / UDP 1514; auditd rules loaded (`auditctl -l` checked); dashboard open on the Analyst PC.

## Stage 1 — Reconnaissance (06:07)

```sh
nmap -Pn -p 22 192.168.10.10
```

**Expected evidence:** `22/tcp open ssh` — and nothing else reachable: FW-02 passes only TCP 22, FW-04/FW-05 block the rest of SOC-LAN. OPNsense logs the logged pass; Suricata inspects the flow. (Report Figure 2.2.)

## Stage 2 — SSH brute force (06:14)

```sh
hydra -l itadmin -P passwords.txt ssh://192.168.10.10
```

The wordlist contains the lab `itadmin` password (`<LAB_PASSWORD_ITADMIN>`) among decoys. Hydra tries passwords **in parallel** — remember this when reading event order later.

**Expected evidence:** a cluster of `Failed password` events for `itadmin` from 10.10.10.10 in Splunk, then a success; Hydra reports the recovered credential. Detections: [../detections/04-ssh-brute-force.md](../detections/04-ssh-brute-force.md), [../detections/05-failed-then-accepted-compromise.md](../detections/05-failed-then-accepted-compromise.md). (Report Figure 2.3.)

## Stage 3 — Initial access and discovery (06:15–06:28)

```sh
ssh itadmin@192.168.10.10        # password: <LAB_PASSWORD_ITADMIN>
whoami
id
uname -a
hostname
cat /etc/passwd
sudo -l                          # → (ALL : ALL) ALL
```

**Expected evidence:** an `Accepted password` event correlated with the failure cluster; auditd `discovery_cmds` events for `whoami`/`id`/`uname`/`hostname`; `cat /etc/passwd` shows the local accounts (in the run: `itadmin` uid 1000, `splunkfwd` uid 1002 in the report's Figure 2.6 evidence); `sudo -l` returns `(ALL : ALL) ALL` — the finding that turns a credential compromise into full root compromise. (Report Figures 2.4–2.6.)

## Stage 4 — Sensitive files and persistence simulation (06:31–06:32)

```sh
cat /etc/shadow                                   # without sudo → denied ("Blocked")
sudo cat /etc/shadow                              # with sudo → allowed ("SUCCEEDED")
sudo touch /etc/sudoers.d/soc-backdoor-simulation # persistence simulation
sudo touch /etc/sudoers.d/good                    # second labelled simulation file
```

**Expected evidence:** auditd `shadow_access` and `sudoers_tampering` events; dashboard Panel 2 rows showing **Blocked** (= permission denied, no sudo) and **SUCCEEDED** (= allowed, with sudo). Neither simulation file contains any sudoers rules — they are labelled artefacts that prove the write path and the FIM watch, not working backdoors. Detection: [../detections/03-sensitive-file-access.md](../detections/03-sensitive-file-access.md). (Report Figures 2.7, 3.3.)

## Stage 5 — Detection in the dashboard (06:46–08:51)

No attacker action — this is what the SOC sees:

- **06:46–08:10:** logins preceded by failure bursts are verdicted **SUSPICIOUS** on dashboard Panel 1 — with the known exception that a success logged before its parallel failures shows as Normal.
- **08:40–08:51:** the Blocked-without-sudo / SUCCEEDED-with-sudo contrast appears in Panel 2, and a wrong sudo password appears in Panel 3 (Sudo Violations).

Then hand over to [investigation.md](investigation.md) and [incident-response.md](incident-response.md).
