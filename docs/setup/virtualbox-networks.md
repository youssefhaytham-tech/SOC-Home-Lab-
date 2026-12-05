# Setup — VirtualBox networks

**Purpose:** Create the two isolated lab zones everything else sits on: SOC-LAN (Host-Only, 192.168.10.0/24) and ATTACK-LAN (10.10.10.0/24), with no DHCP surprises and no route out except OPNsense's NAT WAN.

## Networks

| Network | VirtualBox type | Subnet | Gateway (OPNsense) | Members |
|---|---|---|---|---|
| SOC-LAN | Host-Only Network | 192.168.10.0/24 | 192.168.10.1 (em1) | SSH server .10, Splunk .20, Analyst PC .2 |
| ATTACK-LAN | Internal Network | 10.10.10.0/24 | 10.10.10.1 (em2/OPT1) | Attacker VM .10 only |
| WAN | NAT (OPNsense em0 only) | DHCP from VirtualBox | — | Updates only |

## Steps

1. Open **Oracle VM VirtualBox Manager → Tools → Network Manager**.
2. Configure the **VirtualBox Host-Only Ethernet Adapter** with static IPv4 `192.168.10.2` and netmask `255.255.255.0`. This address is the Analyst PC on SOC-LAN.
3. Under the **DHCP Server** tab, **uncheck `Enable Server`** and click **Apply**. All lab addresses are static; a stray DHCP server breaks the addressing plan.
4. Create/select an **Internal Network** for ATTACK-LAN and attach only the Attacker VM and OPNsense em2 to it.
5. Attach adapters per VM:
   - OPNsense: Adapter 1 = NAT (em0/WAN), Adapter 2 = Host-Only (em1/LAN), Adapter 3 = Internal Network (em2/OPT1).
   - SSH server and Splunk: Host-Only (SOC-LAN) only.
   - Attacker VM: Internal Network (ATTACK-LAN) only (plus NAT temporarily if tooling must be installed — remove it afterwards).

## Verify

- [ ] Host can ping the OPNsense LAN address once OPNsense is up: `ping 192.168.10.1`
- [ ] Host **cannot** ping the attacker directly: `ping 10.10.10.10` fails from the host (no direct route — traffic must cross OPNsense).
- [ ] VirtualBox Network Manager shows DHCP **disabled** on the Host-Only adapter.
- [ ] Each VM has exactly the adapters listed above (`ip a` inside the VM matches its static address after the OS setup guides).
