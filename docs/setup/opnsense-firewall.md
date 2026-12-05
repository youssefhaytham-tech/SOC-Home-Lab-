# Setup — OPNsense and firewall rules

**Purpose:** Install OPNsense as the only crossing point between ATTACK-LAN and SOC-LAN, assign em0/em1/em2, and apply the five-rule policy from the final report: exactly one logged pass (attacker → SSH TCP 22), everything else blocked.

## Steps — install and interfaces

1. Boot from the OPNsense ISO, log in as `installer` / `opnsense`, and run Guided Installation (`UFS` or `ZFS`).
2. After installation, **power off and eject/remove the ISO** before rebooting, to prevent an installer boot loop (see [../troubleshooting.md](../troubleshooting.md) #1).
3. At the console interface-assignment prompt:
   - LAGGs / VLANs: `N`
   - WAN interface: `em0`
   - LAN interface: `em1` → Console Option `2`: static IPv4 `192.168.10.1/24`, gateway: none, DHCP: `N`, keep HTTPS WebGUI.
   - OPT1 interface: `em2` → Console Option `2`: static IPv4 `10.10.10.1/24`, gateway: none, DHCP: `N`.
4. Rename OPT1 to `ATTACKLAN` in the WebGUI and log in at `https://192.168.10.1` from the Analyst PC (192.168.10.2). Change the default `root` password immediately; never commit it.

## Steps — firewall rules (final report, Figure 1.1)

OPNsense evaluates rules top-to-bottom, first match wins, per interface.

| ID | Interface | Action | Source → Destination | Port | Description (as configured) |
|---|---|---|---|---|---|
| FW-01 | LAN | Block | LAN net → 10.10.10.0/24 | any | BLOCK SOC-LAN to ATTACK-LAN |
| FW-02 | ATTACKLAN | Pass (logged) | 10.10.10.10 → 192.168.10.10 | TCP 22 (ssh) | ATK to SSH-SERVER tcp22 |
| FW-03 | ATTACKLAN | Disabled | 10.10.10.10 → 192.168.10.10 | ICMP | DIAG ATK to SSH-SERVER icmp |
| FW-04 | ATTACKLAN | Block | ATTACKLAN net → This Firewall | any | BLOCK ATK to FIREWALL |
| FW-05 | ATTACKLAN | Block | ATTACKLAN net → 192.168.10.0/24 | any | BLOCK ATK to SOC-LAN rest |

Notes:

- FW-02 is the containment instrument: disabling it, or adding a block for 10.10.10.10 above it, isolates the attacker in one action (used in containment — see [../incident-response.md](../incident-response.md)).
- FW-03 stays disabled; it exists only for diagnostics.
- Rule order on ATTACKLAN matters: FW-02 must sit above FW-05 or SSH is silently dropped (see [../troubleshooting.md](../troubleshooting.md) #5).

> **Limitation (do not over-claim this firewall):** OPNsense only sees traffic that *crosses* it. The SSH server, Splunk and the Analyst PC share the 192.168.10.0/24 segment, so traffic between them does **not** pass through OPNsense and these rules do **not** stop movement from a compromised SSH server to Splunk or the analyst PC. VLAN isolation for that is future work.

## Verify

- [ ] From the attacker VM: `nmap -Pn -p 22 192.168.10.10` reports `22/tcp open ssh`, and other SOC-LAN ports/hosts are filtered/blocked.
- [ ] From the attacker VM: the OPNsense WebGUI (192.168.10.1) and Splunk (192.168.10.20:8000) are unreachable.
- [ ] From SOC-LAN: `ping 10.10.10.10` is blocked (FW-01).
- [ ] OPNsense **Firewall → Log Files → Live View** shows the FW-02 pass entries logged when the attacker connects to TCP 22.
