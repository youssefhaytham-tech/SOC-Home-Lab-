# Detections

Detection content for the Enterprise SOC Home Lab, one file per detection. Each file gives the purpose, the exact SPL, the data source, how to test it, and its limitations.

| # | Detection | Data source | Playbook |
|---|---|---|---|
| 01 | [Discovery commands](01-discovery-commands.md) | auditd `discovery_cmds` | [Playbook 5](../docs/playbooks/playbook-5-post-exploitation-discovery.md) |
| 02 | [Sudo not in sudoers / unexpected sudo](02-sudo-not-in-sudoers.md) | `auth.log` / `linux_secure` | [Playbook 3](../docs/playbooks/playbook-3-privilege-escalation.md) |
| 03 | [Sensitive file access (FIM)](03-sensitive-file-access.md) | auditd `shadow_access`, `sudoers_tampering` | [Playbook 4](../docs/playbooks/playbook-4-sensitive-file-tampering.md) |
| 04 | [SSH brute force](04-ssh-brute-force.md) | `auth.log` / `linux_secure` | [Playbook 1](../docs/playbooks/playbook-1-ssh-brute-force.md) |
| 05 | [Failed-then-accepted compromise](05-failed-then-accepted-compromise.md) | `auth.log` / `linux_secure` | [Playbook 1](../docs/playbooks/playbook-1-ssh-brute-force.md) |
| 06 | [Suricata alerts](06-suricata-alerts.md) | OPNsense syslog (UDP 1514) | [Playbook 2](../docs/playbooks/playbook-2-port-scanning.md) |

Supporting content:

- [auditd-rules.md](auditd-rules.md) — the keyed audit rules behind detections 01 and 03, plus the unresolved `access_denied` TODO.
- [suricata-rule-notes.md](suricata-rule-notes.md) — the custom Suricata signature, its too-broad limitation, and the narrowing fix.

## Alerts

The final report states that **6 SPL queries and 4 scheduled alerts** were configured in Splunk in advance of the demonstration run. The four alert names, as documented in the final report and its playbooks, are built on the detections above — principally **"SSH Brute Force Detected"** (Playbook 1) and the alerts corresponding to the scanning, privilege-escalation and sensitive-file detections.

> **TODO:** alert configuration files (e.g. exported `savedsearches.conf`) are **not in this repo**. Alert names and thresholds in this documentation are as documented in the final report — do not treat them as verified configuration until the export is added.

## Reading results

Do not headline raw counts from a single run. Counts depend on the time window and on whether a raw search (one row per audit record — one action generates several records) or the deduplicated dashboard is quoted. See [../docs/investigation.md](../docs/investigation.md) §3.5 lessons and [../dashboards/README.md](../dashboards/README.md).
