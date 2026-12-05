# Detection 06 — Suricata NIDS alert extraction

**Purpose:** Pull the network layer into the same investigation: Suricata alerts forwarded from OPNsense, so network evidence can corroborate host evidence in Splunk.

**Data source:** OPNsense remote syslog, UDP 1514, index `main`, `host="192.168.10.1"`.

**Query (legacy §10.2, Query 6 — identical to report Chapter 5, Playbook 2):**

```spl
index=main host="192.168.10.1" "suricata"
| rex "suricata\[\d+\]:\s+(?<alert_details>.*)"
| table _time, host, alert_details
| sort - _time
```

**Test:** From the attacker VM run `nmap -Pn -p 22 192.168.10.10` and generate some SSH attempts, then re-run the query and inspect `alert_details` **and the destination port** of the underlying flows.

**Limitations:**

- **The custom SOC signature is too broad** (full analysis in [suricata-rule-notes.md](suricata-rule-notes.md)): in the demonstration, the visible flows under this signature were UDP DNS lookups to 8.8.8.8:53 and 1.1.1.1:53 — not SSH. These alerts confirm Suricata logs and forwards attacker traffic; they do **not** by themselves prove SSH reconnaissance or brute force. Always check the destination port (22 vs 53) before citing an alert.
- Volume under this signature is not a measure of SSH attack activity until the rule is narrowed to TCP/22 with a rate threshold.
- Because this telemetry originates on the firewall, it does not depend on the target host — an advantage for corroboration, but it cannot show what happened *on* the host after login.
