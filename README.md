# Enterprise SOC Home Lab

> **End-to-End Cyber Attack Simulation, Network IDS, Kernel Auditing, SIEM Correlation & NIST Incident Response**

![VirtualBox](https://img.shields.io/badge/VirtualBox-7.x-183A61?style=flat-square&logo=virtualbox)
![OPNsense](https://img.shields.io/badge/OPNsense-26.7-D94F00?style=flat-square)
![Suricata](https://img.shields.io/badge/Suricata-NIDS-E23237?style=flat-square)
![Linux auditd](https://img.shields.io/badge/Linux-auditd-FCC624?style=flat-square&logo=linux&logoColor=black)
![Splunk](https://img.shields.io/badge/Splunk_Enterprise-10.6-000000?style=flat-square&logo=splunk)
![NIST SP 800-61](https://img.shields.io/badge/NIST-SP%20800--61-0A66C2?style=flat-square)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-B22222?style=flat-square)

An end-to-end Security Operations Center (SOC) home lab featuring a segmented multi-VM virtual network, a simulated multi-stage SSH intrusion, and full-stack detection, investigation, and incident response in **Splunk Enterprise** — built with **VirtualBox**, **OPNsense**, **Suricata NIDS**, **Debian 13**, **Linux `auditd`**, and **Splunk Universal Forwarder**.

![Enterprise SOC Home Lab Architecture](assets/infographic.png)

---

## Repository Structure

```text
SOC-Home-Lab-/
├── README.md                                  # Project overview, architecture, & quick navigation
├── assets/
│   └── infographic.png                        # End-to-end SOC lab architecture & workflow infographic
├── detections/
│   ├── auditd/
│   │   └── soc-detection.rules                # Kernel FIM & discovery/escalation auditd rules
│   ├── splunk/
│   │   ├── queries.spl                        # 6 SPL detection & correlation queries
│   │   └── soc-dashboard.xml                  # Dark-mode Splunk SOC Operations Dashboard XML
│   └── suricata/
│       └── custom-soc.rules                   # Custom Suricata NIDS signatures (SID 1000001–1000002)
├── docs/
│   ├── architecture-and-master-doc.md         # Master technical reference, IR playbooks & verification
│   ├── step-by-step-deployment-guide.md       # Complete reproducible 11-phase deployment guide
│   └── Documentation.pdf                      # Full formatted PDF project report
└── presentation/
    └── index.html                             # Interactive dark-mode HTML project presentation deck
```

---

## Architecture & Network Topology

An attacker VM on an untrusted internal network (`ATTACK-LAN`) targets an internal Debian SSH server (`SOC-LAN`) behind an **OPNsense** perimeter firewall. Every stage of the attack is instrumented to produce deterministic telemetry across the perimeter, network IDS, host kernel, and SIEM:

```text
Recon (Nmap) ──▶ Brute Force (Hydra) ──▶ Firewall (OPNsense) ──▶ NIDS (Suricata) ──▶ Host Audit (auditd) ──▶ SIEM (Splunk) ──▶ Alerts & IR
```

| Zone / Interface | Network | Host / Role | IP Address | Key Stack & Telemetry |
| :--- | :--- | :--- | :--- | :--- |
| **WAN (`em0`)** | `10.0.2.0/24` (NAT) | OPNsense External | DHCP | Package updates only |
| **ATTACK-LAN (`em2`)** | `10.10.10.0/24` (Internal) | **Attacker VM** | `10.10.10.10` | Debian 13, `nmap`, `hydra`, `netcat` |
| **Perimeter Gateway** | `10.10.10.1` / `192.168.10.1` | **OPNsense Router** | `.1` (both LANs) | OPNsense 26.7, Suricata NIDS, Syslog (`UDP/1514`) |
| **SOC-LAN (`em1`)** | `192.168.10.0/24` (Host-Only) | **SSH-Server (Target)** | `192.168.10.10` | Debian 13, OpenSSH, `rsyslog`, `auditd`, Splunk UF (`TCP/9997`) |
| **SOC-LAN (`em1`)** | `192.168.10.0/24` (Host-Only) | **Splunk-SIEM** | `192.168.10.20` | Debian 13, Splunk Enterprise 10.6 (Web `:8000`) |
| **SOC-LAN (`em1`)** | `192.168.10.0/24` (Host-Only) | **Host PC (Analyst)** | `192.168.10.2` | VirtualBox Host-Only Adapter (DHCP disabled) |

### Firewall Segmentation Policy
- `ATTACK-LAN` → `SOC-LAN`: **Allow only `TCP/22` to `192.168.10.10`**; all other ports and hosts are blocked.
- `SOC-LAN` → `ATTACK-LAN`: **Explicitly blocked** to prevent outbound reverse shells.

---

## Verified Detection Results (2026-12-04 Run)

| Telemetry Layer | Metric / Evidence Verified |
| :--- | :--- |
| **Suricata NIDS (`UDP/1514`)** | **860** Suricata search events (`SOC ALERT: Attacker SSH Reconnaissance & Brute Force`); **1,226** cumulative Network IDS alerts on the end-of-day dashboard |
| **SSH Authentication (`auth.log`)** | **24** SSH auth events (`Failed` / `Accepted`) for `itadmin` from `10.10.10.10`; Hydra recovered password `3006` |
| **Linux Kernel `auditd` (`TCP/9997`)** | **29** post-exploitation discovery events (`discovery_cmds`) and **157** `sudoers_tampering` / `shadow_access` events (`success=yes`) |
| **Splunk SOC Dashboard KPIs** | **5** Suspicious Logins • **29** Failed SSH Logins • **44** Sensitive File Events • **11** Sudo Violations • **1,226** Network IDS Alerts |
| **Detection & IR Content** | **6** SPL queries • **4** real-time Splunk alerts • **2** custom Suricata SIDs • **1** dark-mode SOC dashboard • **5** NIST SP 800-61 IR playbooks |

---

## Quick Start & Documentation

1. **Deploy the Lab:** Follow the [Step-by-Step Deployment Guide](docs/step-by-step-deployment-guide.md) (Phases 1–11).
2. **Deploy Detection Rules:**
   - Suricata custom rules: [`detections/suricata/custom-soc.rules`](detections/suricata/custom-soc.rules)
   - Linux `auditd` rules: [`detections/auditd/soc-detection.rules`](detections/auditd/soc-detection.rules)
   - Splunk SPL queries: [`detections/splunk/queries.spl`](detections/splunk/queries.spl)
   - Splunk SOC Dashboard XML: [`detections/splunk/soc-dashboard.xml`](detections/splunk/soc-dashboard.xml)
3. **Review Full Analysis & IR Playbooks:** Read the [Master Technical Documentation](docs/architecture-and-master-doc.md) or the [PDF Report](docs/Documentation.pdf).
4. **View Presentation:** Open [`presentation/index.html`](presentation/index.html) in a browser for the interactive slide deck.

---

## Frameworks Applied

- **Cyber Kill Chain** — End-to-end correlation from Reconnaissance through Actions on Objectives.
- **MITRE ATT&CK Enterprise** — Mapped across `T1595` (Active Scanning), `T1110` (Brute Force), `T1082`/`T1033` (Discovery), `T1548.003` (Sudo Escalation), and `T1003.008` (`/etc/shadow` Access).
- **Diamond Model of Intrusion Analysis** — Adversary, Capability, Infrastructure, and Victim correlation.
- **NIST SP 800-61** — Preparation, Detection & Analysis, Containment/Eradication/Recovery, and Post-Incident Activity with 5 operational playbooks.

---

## Project Team

| Member | Email |
| :--- | :--- |
| **Youssef Haytham Mohamed Ahmed** | youssefhaytham457@gmail.com |
| **Mahmoud Tarek Mahmoud Mohamed** | mahmoudtarek5585@gmail.com |
| **Mostafa Ahmed Faragalla** | mostafa.faragalla1@gmail.com |
| **Ahmed Mohamed Abdelaziem Mohamed** | ahmed3azima13@gmail.com |
| **Mrwan Nabeeh Abdelwahab** | mrwannabeehabdelwahab@gmail.com |
