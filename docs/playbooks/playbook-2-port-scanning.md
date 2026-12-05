# Playbook 2 — Port / service scanning

Final report, Chapter 5, Playbook 2. Detection detail: [../../detections/06-suricata-alerts.md](../../detections/06-suricata-alerts.md).

## Trigger

Suricata custom SOC signature (scan/reconnaissance pattern), or an unusual number of connection attempts to closed/monitored ports from one source.

## Detection query

```spl
index=main host="192.168.10.1" "suricata"
| rex "suricata\[\d+\]:\s+(?<alert_details>.*)"
| table _time host alert_details
```

Evidenced by report Figure 3.4 (alerts under the custom SOC signature).

> ⚠️ **Check the destination port (22) before acting:** the custom rule is too broad and also matches DNS traffic (port 53) — see [../../detections/suricata-rule-notes.md](../../detections/suricata-rule-notes.md). A port-53 alert is a false positive for this playbook, not reconnaissance.

## Response

1. Flag the source as reconnaissance activity.
2. Correlate with following events from the same IP for 24 hours (brute force next? → Playbook 1).
3. Add the source to a watch-list.

## KPI

Percentage of brute-force incidents preceded by a logged scan from the same source (validates recon-to-access correlation).
