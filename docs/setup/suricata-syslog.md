# Setup — Suricata NIDS and remote syslog (OPNsense → Splunk)

**Purpose:** Turn on Suricata (passive IDS) on OPNsense with ET Open rules plus the custom SOC signature, and stream OPNsense firewall + Suricata logs to Splunk by syslog on UDP 1514. Rule analysis and the known too-broad-rule limitation: [../../detections/suricata-rule-notes.md](../../detections/suricata-rule-notes.md).

## Steps

1. **Services → Intrusion Detection → Administration → Settings:**
   - **Enabled:** `[x]`
   - **IPS mode:** unchecked (passive IDS)
   - **Promiscuous mode:** `[x]`
   - **Interfaces:** `ATTACKLAN` (and `LAN`)
   - **Advanced (⚙️):** check **Enable syslog alerts** and **Enable eve syslog output** → **Apply**.
2. **Download tab:** enable `ET open/emerging-scan.rules` and `ET open/emerging-attack_response.rules` → **Download & Update Rules**. Then create an **Alert Policy** under the Policy tab so the rules actually load — downloading alone leaves "rules loaded = 0" (see [../troubleshooting.md](../troubleshooting.md) #6).
3. **User Defined tab:** add the custom SOC rule (SID 1000001, as documented in [../../detections/suricata-rule-notes.md](../../detections/suricata-rule-notes.md)), save, apply, and restart Suricata.
   - TODO: the legacy guides also mention a SID 1000002 — verify on OPNsense whether it exists as a separate deployed rule before documenting it.
4. **System → Settings → Logging → Remote → `+` Add:**
   - **Enabled:** `[x]` | **Transport:** `UDP(4)` | **Hostname:** `192.168.10.20` | **Port:** `1514`
   - **Levels:** Select **All** | **Facilities:** Select **All** | **Applications:** leave **EMPTY** | **Description:** `Splunk SIEM`
   - Leaving Levels/Facilities unselected silently sends zero events (see [../troubleshooting.md](../troubleshooting.md) #7).

## Verify

- [ ] Suricata status shows the service running and a non-zero loaded-rules count.
- [ ] In Splunk: `index=main host="192.168.10.1" | stats count by sourcetype` returns fresh firewall/syslog events.
- [ ] From the attacker VM, run `nmap -Pn -p 22 192.168.10.10`, then search `index=main host="192.168.10.1" "suricata"` — events from 10.10.10.10 appear.
- [ ] Expect DNS false positives from the custom rule (UDP to 8.8.8.8:53 / 1.1.1.1:53) until it is narrowed — that is the known limitation, not a setup failure.
