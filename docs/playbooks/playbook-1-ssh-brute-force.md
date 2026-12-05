# Playbook 1 — SSH brute force

Final report, Chapter 5, Playbook 1. Detection detail: [../../detections/04-ssh-brute-force.md](../../detections/04-ssh-brute-force.md) and [../../detections/05-failed-then-accepted-compromise.md](../../detections/05-failed-then-accepted-compromise.md).

## Trigger

Suricata custom SOC signature, **or** the "SSH Brute Force Detected" alert (≥ 3 failed logins, same source IP and user, within the lookback window). On the dashboard, a successful login preceded by 3 or more failures within 10 minutes (default threshold) is marked **SUSPICIOUS**.

> Known limitation: a success logged *before* parallel Hydra failures shows as Normal on the dashboard — if in doubt, run Detection 05's correlation query before closing the incident.

## Detection query

```spl
index=main "Failed password"
| rex "for (?<user>\S+) from (?<src_ip>\S+)"
| stats count by src_ip, user
| where count >= 3
```

Evidenced by report Figure 3.1 (the Failed and Accepted pattern for `itadmin` from 10.10.10.10).

## Response

1. Block the source IP at the firewall (block rule above FW-02, or disable FW-02).
2. Disable or reset the targeted account.
3. Review for a subsequent successful login from the same source — if one exists, escalate: the incident is a compromise, not just an attempt (continue with Playbooks 3–5 and [../incident-response.md](../incident-response.md)).

## KPI

Mean time to block the source IP after the 3rd failed attempt.
