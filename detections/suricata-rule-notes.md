# Suricata rule notes

Suricata runs on OPNsense in passive IDS mode, promiscuous, on ATTACKLAN (and LAN), with syslog/EVE output forwarded to Splunk on UDP 1514. Setup: [../docs/setup/suricata-syslog.md](../docs/setup/suricata-syslog.md).

## Rules in use

| Source | Notes |
|---|---|
| ET Open `emerging-scan.rules` | Enabled and downloaded; an Alert Policy must be configured or rules load as 0 — see [../docs/troubleshooting.md](../docs/troubleshooting.md) #6 |
| ET Open `emerging-attack_response.rules` | Enabled and downloaded, same policy note |
| Custom SOC signature, SID 1000001 | `SOC ALERT: Attacker SSH Reconnaissance & Brute Force` — documented in the legacy master documentation §10.1 as an alert on traffic from the attacker (10.10.10.10) towards the SSH target (192.168.10.10) |

> **TODO — SID 1000002:** the legacy guides mention a second custom rule (SID 1000002, "Nmap Stealth SYN Port Scan Detected"). It is **not** confirmed in the final report. Verify on OPNsense (Services → Intrusion Detection → User Defined) whether it exists as a separate deployed rule before citing it anywhere.

## Known limitation — the custom rule is too broad

This is the most important fact about this detection:

- In the demonstration run, the flows visible in Splunk under the custom SOC signature (report Figure 3.4) were **UDP from the attacker VM to public DNS resolvers — 8.8.8.8:53 and 1.1.1.1:53**. These are DNS lookups, not SSH reconnaissance or brute force.
- The same signature was still firing on DNS traffic to 1.1.1.1 and 8.8.8.8 (port 53) in the dashboard's Recent IDS Alerts panel at the end of the session (report Figure 3.8).
- Alerts on the intended traffic (10.10.10.10 → 192.168.10.10:22) are shown from an earlier lab session at the firewall itself (report Figure 3.6).

**Correct interpretation:** the alerts confirm that Suricata logs and forwards traffic from the attacker, and that the forwarding pipeline works. They do **not**, by themselves, prove SSH brute force — host evidence (`auth.log`, [04-ssh-brute-force.md](04-ssh-brute-force.md)) does that. Never quote the IDS alert volume as a measure of SSH attack activity.

## Fix (future work / TODO)

- Limit the custom rule to **TCP, destination port 22**, destination 192.168.10.10, source 10.10.10.10.
- Add a **rate threshold** (e.g. `threshold` / detection-filter style counting) so a single connection does not alert but a brute-force burst does.
- Re-test both ways after narrowing: Hydra must still alert; DNS lookups must not.
- TODO: paste the exact current rule text from OPNsense here when it is next exported, so the "too broad" claim can be checked against the rule itself.
