# IR playbooks

Five NIST SP 800-61-mapped playbooks (final report, Chapter 5). Each maps one detected attack stage to a trigger, a detection query, a response procedure and a measurable KPI.

| # | Playbook | Trigger signal | Detection file |
|---|---|---|---|
| 1 | [SSH brute force](playbook-1-ssh-brute-force.md) | ≥ 3 failed logins, same source/user | [../../detections/04-ssh-brute-force.md](../../detections/04-ssh-brute-force.md) |
| 2 | [Port / service scanning](playbook-2-port-scanning.md) | Suricata custom SOC signature / scan pattern | [../../detections/06-suricata-alerts.md](../../detections/06-suricata-alerts.md) |
| 3 | [Privilege escalation](playbook-3-privilege-escalation.md) | Unexpected sudo use / `(ALL:ALL)` grant on an SSH-exposed account | [../../detections/02-sudo-not-in-sudoers.md](../../detections/02-sudo-not-in-sudoers.md) |
| 4 | [Sensitive-file tampering](playbook-4-sensitive-file-tampering.md) | `shadow_access` / `sudoers_tampering` event, or a SUCCEEDED Panel 2 row | [../../detections/03-sensitive-file-access.md](../../detections/03-sensitive-file-access.md) |
| 5 | [Post-exploitation discovery](playbook-5-post-exploitation-discovery.md) | `discovery_cmds` burst, or "Wrong sudo password" violations | [../../detections/01-discovery-commands.md](../../detections/01-discovery-commands.md) |

General incident flow: [../incident-response.md](../incident-response.md). Investigation method: [../investigation.md](../investigation.md).

> TODO: the Splunk alert configuration files behind these playbooks' triggers are not in this repo; trigger names/thresholds are as documented in the final report.
