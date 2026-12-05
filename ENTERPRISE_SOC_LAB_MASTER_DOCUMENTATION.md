> **Legacy guide — setup steps only.** This file predates the final report and contains outdated claims (headline test counts, Suricata and firewall wording). For accurate, current content use README.md, docs/, detections/ and dashboards/. Passwords and emails have been redacted.

# Enterprise SOC Home Lab: Complete Project Documentation
### SSH Attack Simulation, Detection Engineering, Network DPI, Kernel Auditing, & NIST Incident Response

**Project Team:**
1. Youssef Haytham Mohamed Ahmed — [email removed]
2. Mahmoud Tarek Mahmoud Mohamed — [email removed]
3. Mostafa Ahmed Faragalla — [email removed]
4. Ahmed Mohamed Abdelaziem Mohamed — [email removed]
5. Mrwan Nabeeh Abdelwahab — [email removed]  
**Project Type:** End-to-End Defensive Security Engineering & Threat Simulation Capstone  
**Target Stack:** VirtualBox 7.x • OPNsense 26.7 • Debian GNU/Linux 13 • Suricata NIDS • Linux `auditd` • Splunk Enterprise 10.6 • Splunk Universal Forwarder  
**Frameworks Applied:** Cyber Kill Chain • MITRE ATT&CK Enterprise • Diamond Model of Intrusion Analysis • NIST SP 800-61  
**Project Artifacts (in this repository):** [README](README.md) • [Step-by-Step Guide](COMPLETE_SOC_LAB_STEP_BY_STEP_GUIDE.md) • this Master Documentation. The presentation deck and the Word lab report are available on request and are not included in this repository.

---

## Table of Contents

1. [Executive Summary & Project Overview](#1-executive-summary--project-overview)
2. [Problem Statement, Objectives & Scope](#2-problem-statement-objectives--scope)
3. [Visual Architecture & Infographics](#3-visual-architecture--infographics)
4. [Lab Infrastructure & Network Addressing](#4-lab-infrastructure--network-addressing)
5. [OPNsense Firewall Policy & Segmentation Register](#5-opnsense-firewall-policy--segmentation-register)
6. [Step-by-Step Deployment & Log Shipping Pipeline](#6-step-by-step-deployment--log-shipping-pipeline)
7. [Threat Simulation & Attack Scenarios](#7-threat-simulation--attack-scenarios)
8. [Cyber Kill Chain & Evidence Timeline Correlation](#8-cyber-kill-chain--evidence-timeline-correlation)
9. [SOC Investigation: Diamond Model & MITRE ATT&CK Mapping](#9-soc-investigation-diamond-model--mitre-attck-mapping)
10. [Detection Engineering: Suricata, auditd, SPL Queries & Alerts](#10-detection-engineering-suricata-auditd-spl-queries--alerts)
11. [Splunk SOC Operations Dashboard & Verified Telemetry Results](#11-splunk-soc-operations-dashboard--verified-telemetry-results)
12. [Incident Response Lifecycle (NIST SP 800-61)](#12-incident-response-lifecycle-nist-sp-800-61)
13. [NIST-Mapped Operational IR Playbooks](#13-nist-mapped-operational-ir-playbooks)
14. [Comprehensive Troubleshooting Guide (9 Real Issues Solved)](#14-comprehensive-troubleshooting-guide-9-real-issues-solved)
15. [Verification Ledger & Definition of Done](#15-verification-ledger--definition-of-done)

---

## 1. Executive Summary & Project Overview

This document serves as the complete, consolidated technical reference for the **Enterprise SOC Home Lab** project. It brings together the architecture, deployment configuration, live attack simulations, detection engineering rules, investigation findings, incident response procedures, troubleshooting solutions, and verification metrics across all project deliverables.

The lab simulates a realistic external attacker targeting an internal Linux SSH server behind a segmented **OPNsense** firewall. Every action along the attack chain is instrumented to verify end-to-end defensive visibility across perimeter firewall logs, passive Network Intrusion Detection (**Suricata NIDS**), host authentication logging (**`rsyslog`**), kernel-level system-call & File Integrity Monitoring (**Linux `auditd`**), and centralized SIEM correlation (**Splunk Enterprise**):

$$\text{Recon (Nmap)} \longrightarrow \text{Brute Force (Hydra)} \longrightarrow \text{Firewall (OPNsense)} \longrightarrow \text{NIDS (Suricata)} \longrightarrow \text{Host Audit (auditd)} \longrightarrow \text{SIEM (Splunk)} \longrightarrow \text{Alerts} \longrightarrow \text{Dashboard \& IR}$$

### Key Project Outcomes
- **Multi-Zone Network Segmentation:** Isolated an untrusted Attacker Zone (`ATTACK-LAN`, `10.10.10.0/24`) from the protected internal network (`SOC-LAN`, `192.168.10.0/24`) with strict top-down OPNsense stateful rules and outbound reverse-shell blocking.
- **Unified Telemetry Pipeline:** Streamed OPNsense firewall and Suricata EVE syslog alerts (`UDP/1514`) alongside SSH authentication and `auditd` kernel events (`TCP/9997` via Splunk Universal Forwarder) into Splunk `index=main`.
- **Full Kill-Chain & Framework Validation:** Reconstructed multi-stage SSH intrusions end-to-end across the **Cyber Kill Chain**, **Diamond Model**, and **MITRE ATT&CK** (`T1595` through `T1003`).
- **Operational SOC Content:** Engineered **6 SPL correlation queries**, **4 real-time/scheduled alerts**, **2 custom Suricata signatures (`SID 1000001`, `1000002`)**, **1 dark-mode SOC Operations Dashboard**, and **5 NIST SP 800-61 IR playbooks**.

---

## 2. Problem Statement, Objectives & Scope

### 2.1 Problem Statement
Many aspiring SOC analysts learn individual security tools—such as a firewall, a network IDS, Linux auditing, or a SIEM—in isolation without building, integrating, and operating them together as a cohesive monitoring stack against a live, multi-stage cyberattack. This project bridges that operational gap by constructing a multi-VM enterprise simulation from scratch and proving, with captured log and dashboard evidence, that every stage of an attack produces deterministic telemetry, alerts, and incident response artifacts.

### 2.2 Core Objectives
1. Build a segmented two-zone VirtualBox lab network (`ATTACK-LAN` vs. `SOC-LAN`) behind an OPNsense perimeter firewall.
2. Forward both network telemetry (OPNsense pass/block logs, Suricata NIDS alerts) and host telemetry (`auth.log`, Linux `auditd`) to a centralized Splunk Enterprise SIEM.
3. Simulate a realistic SSH-focused attack chain: active reconnaissance, brute-force initial access, post-compromise discovery, privilege escalation, and sensitive-file access/tampering.
4. Author and test detection content (**6 SPL queries**, **4 alerts**, **1 live SOC dashboard**, custom Suricata SIDs, and `auditd` rules) proving full visibility.
5. Execute and document Incident Response using the **NIST SP 800-61** lifecycle, complete with measurable operational playbooks and lessons learned.

### 2.3 Scope Definition

| In Scope | Out of Scope |
| :--- | :--- |
| Multi-VM VirtualBox 7.x lab environment (`Attacker`, `OPNsense`, `SSH-Server`, `Splunk-SIEM`) | Windows endpoints and Active Directory attacks |
| OPNsense stateful firewalling and Suricata passive NIDS | Multi-host internal lateral movement |
| Linux `rsyslog` (`/var/log/auth.log`) and kernel `auditd` FIM/command tracking | Malware binary payloads, droppers, and external C2 frameworks |
| SSH brute force, host discovery, `sudo` escalation, and `/etc/shadow` / `/etc/sudoers` monitoring | Automated SOAR orchestration outside Splunk/OPNsense |
| NIST SP 800-61 IR lifecycle and 5 repeatable playbooks | Cloud/SaaS workload telemetry |

---

## 3. Visual Architecture & Infographics

All custom bright executive infographics generated for the project are listed below by file name. The infographic image files are not included in this repository and are available on request:

| Visual | Purpose | File |
| :--- | :--- | :--- |
| **Network Topology & Telemetry Flow** | Segmented VirtualBox zones, IP addressing, firewall boundaries, and log transport | `01_Network_Topology_Bright.jpg` |
| **Telemetry & Log Shipping Pipeline** | Data sources (`UDP/1514`, `TCP/9997`), Splunk ingestion (`index=main`), and dashboard outputs | `05_Telemetry_Pipeline_Bright.png` |
| **Cyber Kill Chain & Detection Mapping** | 6-stage Kill Chain correlating attacker commands to OPNsense, Suricata, `auditd`, and Splunk | `02_Cyber_Kill_Chain_Bright.jpg` |
| **MITRE ATT&CK Enterprise Matrix** | Tactics `TA0043`–`TA0006` and techniques `T1595`–`T1003` with verification status | `03_MITRE_ATTCK_Matrix_Bright.png` |
| **Diamond Model & Evidence Timeline** | Adversary, Capability, Infrastructure, Victim relationship and 6-step timeline | `06_Diamond_Model_Analysis_Bright.png` |
| **Live SOC Detection Dashboard KPIs** | Verified 2026-12-04 counts (Suricata `860` search events / `1,226` end-of-day dashboard IDS alerts, `29` discovery events, `157` sudoers/shadow `auditd` events) | `07_Live_SOC_Dashboard_Bright.png` |
| **NIST SP 800-61 IR Lifecycle** | Cyclic 4-phase IR execution applied to the lab incident and playbooks | `04_NIST_IR_Lifecycle_Bright.jpg` |

---

## 4. Lab Infrastructure & Network Addressing

### 4.1 Virtual Machine Resource & Adapter Plan

| VM Name | Operating System | vCPU | RAM | Storage | Adapter 1 | Adapter 2 | Adapter 3 |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| **OPNsense** | FreeBSD 64-bit (OPNsense 26.7) | 2 | 2048 MB | 20 GB | NAT (`em0`) | Host-Only (`em1`) | Internal: `ATTACK-LAN` (`em2`) |
| **SSH-Server** | Debian 13 CLI *(Ubuntu in initial draft)* | 1 | 1024 MB | 20 GB | Host-Only | — | — |
| **Splunk-SIEM** | Debian 13 CLI (Splunk 10.6) | 2 | 4096 MB | 30 GB | Host-Only | — | — |
| **Attacker** | Debian 13 CLI / Kali Linux | 1 | 2048 MB | 20 GB | Internal: `ATTACK-LAN` | — | — |

### 4.2 Verified Static Network Addressing & Interface Mapping

> **Critical Network Requirement:** The VirtualBox Host-Only Ethernet Adapter DHCP server **must be disabled** so every virtual machine retains static IP addressing without lease conflicts.

| Host / Appliance | Interface | Network Segment | IP Address / Mask | Default Gateway | Security & Operational Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **OPNsense** | `em0` (`WAN`) | VirtualBox NAT | `10.0.2.15/24` | `10.0.2.2` | Outbound updates and internet routing |
| **OPNsense** | `em1` (`LAN` / `SOC-LAN`) | VirtualBox Host-Only | `192.168.10.1/24` | None | Internal gateway, management WebGUI (`https://192.168.10.1`), Suricata monitoring |
| **OPNsense** | `em2` (`OPT1` / `ATTACKLAN`) | VirtualBox Internal (`ATTACK-LAN`) | `10.10.10.1/24` | None | Attacker-zone gateway, stateful firewalling, Suricata NIDS DPI |
| **Attacker VM** | `enp0s3` | `ATTACK-LAN` | `10.10.10.10/24` | `10.10.10.1` | Threat actor host (`nmap`, `hydra`, `netcat-traditional`, `ssh`) |
| **SSH-Server** | `enp0s3` | `SOC-LAN` | `192.168.10.10/24` | `192.168.10.1` | Target SSH server (`TCP/22`), `rsyslog`, `auditd`, Splunk Universal Forwarder |
| **Splunk-SIEM** | `enp0s3` | `SOC-LAN` | `192.168.10.20/24` | `192.168.10.1` | Splunk Enterprise 10.6 Indexer/Search Head (Web `:8000`, UF Rx `TCP/9997`, Syslog `UDP/1514`) |
| **Host PC** | `vboxnet` (Host-Only) | `SOC-LAN` | `192.168.10.2/24` | None | Analyst management workstation accessing OPNsense WebGUI & Splunk Web |

*(Note: Early report planning tables referenced conceptual draft addresses such as `10.10.10.3` / `10.10.10.4` and `192.168.10.116` / `192.168.10.117`; all deployed configurations, screenshots, Suricata rules, and SPL logs verified in production use the static addresses listed in the table above.)*

---

## 5. OPNsense Firewall Policy & Segmentation Register

OPNsense evaluates rules strictly **top-to-bottom on first match**. The policy isolates `ATTACK-LAN` so the attacker can only probe/reach port `22/tcp` on `SSH-Server` while protecting the firewall WebGUI, `Splunk-SIEM`, `Host PC`, and blocking outbound reverse shells.

| Rule ID | Interface | Order | Action | Source | Destination | Port / Protocol | Description / Objective | Logging |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| **FW-01** | `ATTACKLAN` | 1 | **Pass** | `10.10.10.10` | `192.168.10.10` | `TCP 22 (SSH)` | `ATK to SSH-SERVER tcp22` — Controlled SSH access to target | Enabled (`[x]`) |
| **FW-02** | `ATTACKLAN` | 2 | **Disabled** | `10.10.10.10` | `192.168.10.10` | `ICMP echo` | Diagnostic ping; disabled to enforce stealth | — |
| **FW-03** | `ATTACKLAN` | 3 | **Block** | `ATTACKLAN net` | `This Firewall` | `Any` | `BLOCK ATK to FIREWALL` — Blocks attacker access to OPNsense WebGUI | Default |
| **FW-04** | `ATTACKLAN` | 4 | **Block** | `ATTACKLAN net` | `192.168.10.0/24` | `Any` | `BLOCK ATK to SOC-LAN rest` — Prevents lateral movement to Splunk & Host PC | Default |
| **FW-06** | `LAN` | 1 (Top) | **Block** | `LAN net` | `10.10.10.0/24` | `Any` | `BLOCK SOC-LAN to ATTACK-LAN (Prevent Reverse Shells)` — Egress control | Default |

---

## 6. Step-by-Step Deployment & Log Shipping Pipeline

### 6.1 Phase 1: VirtualBox Host-Only Network
1. Open **Oracle VM VirtualBox Manager** → **Tools → Network Manager**.
2. Configure the **VirtualBox Host-Only Ethernet Adapter** with static IPv4 `192.168.10.2` and Netmask `255.255.255.0`.
3. Under the **DHCP Server** tab, **uncheck `Enable Server`** and click **Apply**.

### 6.2 Phase 2: OPNsense Installation & Interface Assignment
1. Boot from the OPNsense ISO, log in as `installer` / `opnsense`, and run Guided Installation (`UFS` or `ZFS`).
2. After installation, **power off and eject/remove the ISO** before rebooting to prevent an installer boot loop.
3. At the console interface assignment prompt:
   - LAGGs / VLANs: `N`
   - WAN interface: `em0`
   - LAN interface: `em1` → Console Option `2`: Static IPv4 `192.168.10.1/24`, Gateway: None, DHCP: `N`, Keep HTTPS WebGUI (`N`).
   - OPT1 interface: `em2` → Console Option `2`: Static IPv4 `10.10.10.1/24`, Gateway: None, DHCP: `N`.
4. Log into `https://192.168.10.1` (`root` / `opnsense`) and apply rules `FW-01` through `FW-06` in exact top-down order.

### 6.3 Phase 3: Target Server (`SSH-Server` — `192.168.10.10`)
1. Configure static networking in `/etc/network/interfaces`:
```sh
sudo tee /etc/network/interfaces << 'EOF'
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

auto enp0s3
iface enp0s3 inet static
    address 192.168.10.10/24
    gateway 192.168.10.1
    dns-nameservers 8.8.8.8 1.1.1.1
EOF
sudo systemctl restart networking
```
2. Install OpenSSH and `rsyslog` (required on Debian 13 so `/var/log/auth.log` is created alongside `systemd-journald`):
```sh
sudo apt-get update && sudo apt-get install -y openssh-server rsyslog
sudo systemctl enable --now rsyslog ssh
```
3. Create lab user accounts used across the attack scenarios (`victim` with password `<LAB_PASSWORD_VICTIM>` for standard privilege-denial testing; `itadmin` with password `<LAB_PASSWORD_ITADMIN>` and sudo group/policy for unrestricted escalation testing):
```sh
sudo adduser --disabled-password --gecos "" victim
echo "victim:<LAB_PASSWORD_VICTIM>" | sudo chpasswd
```

### 6.4 Phase 4: SIEM Server (`Splunk-SIEM` — `192.168.10.20`)
1. Assign static IP `192.168.10.20/24` (gateway `192.168.10.1`).
2. Install Splunk Enterprise 10.6 `.deb`, initialize, and enable systemd boot persistence:
```sh
sudo dpkg -i splunk-*-linux-amd64.deb
sudo /opt/splunk/bin/splunk start --accept-license
sudo /opt/splunk/bin/splunk enable boot-start -user splunk
sudo systemctl status splunk
```
3. In Splunk Web (`http://192.168.10.20:8000`):
   - **Forwarder Receiving (`TCP 9997`):** **Settings → Forwarding and Receiving → Configure receiving → New Receiving Port → `9997`**.
   - **Syslog Listener (`UDP 1514`):** **Settings → Data Inputs → UDP → + Add new** → Port `1514`, Sourcetype `syslog`, Index `main`.

### 6.5 Phase 5: Log Shipping Pipeline (Splunk Universal Forwarder on `SSH-Server`)
1. Install the Universal Forwarder `.deb` and start with local admin credentials (`analyst`).
2. Grant the service account `splunkfwd` read access to `adm`-owned logs (`/var/log/auth.log` has mode `640 root:adm`):
```sh
sudo dpkg -i splunkforwarder-*-linux-amd64.deb
sudo /opt/splunkforwarder/bin/splunk start --accept-license
sudo usermod -aG adm splunkfwd
```
3. Configure forward server and monitor `/var/log/auth.log`:
```sh
sudo /opt/splunkforwarder/bin/splunk add forward-server 192.168.10.20:9997 -auth analyst:<SPLUNK_ADMIN_PASSWORD>
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/auth.log -sourcetype linux_secure -index main -auth analyst:<SPLUNK_ADMIN_PASSWORD>
sudo /opt/splunkforwarder/bin/splunk restart
sudo /opt/splunkforwarder/bin/splunk list forward-server
```

### 6.6 Phase 6: Kernel Auditing (`auditd` on `SSH-Server`)
1. Install `auditd` and adjust log permissions for `adm` group visibility:
```sh
sudo apt-get install -y auditd
sudo sed -i 's/^log_group = .*/log_group = adm/' /etc/audit/auditd.conf
sudo chmod 0750 /var/log/audit
sudo chmod 0640 /var/log/audit/audit.log 2>/dev/null || true
sudo systemctl restart auditd
```
2. Deploy `/etc/audit/rules.d/soc-detection.rules` and load via `augenrules`:
```sh
sudo tee /etc/audit/rules.d/soc-detection.rules << 'EOF'
# File Integrity Monitoring (FIM)
-w /etc/sudoers -p rwa -k sudoers_tampering
-w /etc/sudoers.d/ -p rwa -k sudoers_tampering
-w /etc/shadow -p rwa -k shadow_access

# Discovery and Escalation Command Tracking
-w /usr/bin/whoami -p x -k discovery_cmds
-w /usr/bin/id -p x -k discovery_cmds
-w /usr/bin/uname -p x -k discovery_cmds
-w /usr/bin/hostname -p x -k discovery_cmds
-w /usr/bin/sudo -p x -k sudo_exec
EOF

sudo augenrules --load
sudo auditctl -l
```
3. Monitor `/var/log/audit/audit.log` in Splunk Forwarder:
```sh
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/audit/audit.log -sourcetype linux_audit -index main -auth analyst:<SPLUNK_ADMIN_PASSWORD>
sudo /opt/splunkforwarder/bin/splunk restart
```

### 6.7 Phase 7: Attacker Machine (`10.10.10.10`)
1. Configure static IP `10.10.10.10/24` (gateway `10.10.10.1`) in `/etc/network/interfaces`.
2. Install offensive tooling (`nmap`, `hydra`, `netcat-traditional`) during temporary internet allowance.
3. Create the controlled dictionary `passwords.txt`:
```text
admin123
password
<LAB_PASSWORD_VICTIM>
124326
<LAB_PASSWORD_ITADMIN>
1234
```

### 6.8 Phase 8: Suricata NIDS & Remote Syslog Streaming (OPNsense)
1. **Services → Intrusion Detection → Administration → Settings:**
   - **Enabled:** `[x]`
   - **IPS mode:** Unchecked (Passive IDS)
   - **Promiscuous mode:** `[x]`
   - **Interfaces:** `ATTACKLAN` (and `LAN`)
   - **Advanced (`⚙️`):** Check **Enable syslog alerts** and **Enable eve syslog output** → **Apply**.
2. **Download Tab:** Enable `ET open/emerging-scan.rules` and `ET open/emerging-attack_response.rules` → **Download & Update Rules** (and configure an **Alert Policy** under the Policy tab so rules load actively).
3. **User Defined Tab:** Add custom SOC rules (`SID 1000001` & `SID 1000002`), save, apply, and restart Suricata.
4. **System → Settings → Logging → Remote → `+` Add:**
   - **Enabled:** `[x]` | **Transport:** `UDP(4)` | **Hostname:** `192.168.10.20` | **Port:** `1514`
   - **Levels:** **Select All** | **Facilities:** **Select All** | **Applications:** **EMPTY** | **Description:** `Splunk SIEM`

---

## 7. Threat Simulation & Attack Scenarios

Two complementary validation runs were executed across the project documentation to test both **unrestricted administrative compromise** (Scenario A) and **blocked least-privilege/FIM enforcement** (Scenario B, the earlier guide validation run). **The primary evidence run for the results reported in Sections 8–12 is the verified run of 2026-12-04**, in which the attacker (`10.10.10.10`) brute-forced the `itadmin` account, escalated to full root equivalence, and was reconstructed end-to-end in Splunk; Scenario B is retained to document the least-privilege control case from the step-by-step guide.

### 7.1 Scenario A: Full Compromise via Weak Admin Credential (`itadmin`)
The verified evidence run of **2026-12-04** (06:07–06:42 EST, with dashboard activity continuing to ~08:51):
1. **Reconnaissance:** `nmap -Pn -p 22 192.168.10.10` confirms `22/tcp open ssh` (host up, 0.0012s latency; scan completed in 13.08s).
2. **SSH Brute Force:** `hydra -l itadmin -P passwords.txt ssh://192.168.10.10` recovers valid password `<LAB_PASSWORD_ITADMIN>` after failed attempts.
3. **Initial Access & Discovery:** `ssh itadmin@192.168.10.10` followed by `whoami; id; uname -a; hostname; cat /etc/passwd`.
4. **Privilege Escalation:** `sudo -l` reveals `User itadmin may run the following commands on ssh-server: (ALL : ALL) ALL`. Because `itadmin` holds unrestricted `sudo` rights, a single weak SSH credential yields immediate full root equivalence.
5. **Sensitive File Access (Credential Dumping):** `sudo cat /etc/shadow` and `sudo cat /etc/sudoers` both succeed — in the 2026-12-04 Splunk evidence, the combined search `key="sudoers_tampering" OR key="shadow_access"` returned **157 events** with `success=yes`, exposing every password hash and the host authorization policy.
6. **Persistence (Simulated):** The attacker simulated a sudoers backdoor with `sudo touch /etc/sudoers.d/soc-backdoor-simulation`, exercising the `sudoers_tampering` File Integrity Monitoring watch on `/etc/sudoers.d/`.

### 7.2 Scenario B: Least-Privilege & FIM Enforcement Validation (`victim`)
Documented in `COMPLETE_SOC_LAB_STEP_BY_STEP_GUIDE.md` (the earlier least-privilege validation run; retained as the control case, distinct from the 2026-12-04 evidence run above):
1. **Multi-Port Recon:** `nmap -Pn -p 21,22,23,80,443,8000 192.168.10.10` confirms only `22/tcp` is open while all other ports return `filtered` (verifying `FW-01`–`FW-04`).
2. **Brute Force:** `hydra -l victim -P passwords.txt ssh://192.168.10.10 -t 4` recovers `<LAB_PASSWORD_VICTIM>`.
3. **Discovery & Denied Escalation:** Inside `ssh victim@192.168.10.10`, the attacker runs discovery commands and attempts `sudo -l`, `sudo cat /etc/shadow`, `sudo cat /etc/sudoers`, `cat /etc/shadow`, and `touch /etc/sudoers.d/backdoor`.
4. **Control Verification:** Kernel permissions and `sudo` policy block unauthorized escalation (`victim is not in the sudoers file`) and block file tampering (`success=no`), triggering the `Unauthorized Sudo Attempts` and `Blocked File Tampering (FIM)` dashboard panels.

---

## 8. Cyber Kill Chain & Evidence Timeline Correlation

| Kill Chain Stage | Attack Step | Attacker Command | Expected & Captured Telemetry |
| :--- | :--- | :--- | :--- |
| **1. Reconnaissance** | Port & Service Discovery | `nmap -Pn -p 22 192.168.10.10` | OPNsense pass log (`ATK to SSH-SERVER tcp22`); Suricata `SID 1000002`; Live NIDS feed |
| **2. Weaponization & Delivery** | Wordlist Prep & Attack Delivery | `passwords.txt` + Hydra over `TCP/22` (`em2 -> em1`) | OPNsense stateful rule match; Suricata passive DPI on `ATTACKLAN` |
| **3. Exploitation** | SSH Brute Force & Initial Access | `hydra -l itadmin -P passwords.txt ssh://192.168.10.10` → `ssh itadmin@192.168.10.10` | Suricata `SID 1000001`; `auth.log` `"Failed password"` (≥3) followed by `"Accepted password"`; Brute Force & Compromised Logins panels |
| **4. Discovery** | Host & Account Enumeration | `whoami; id; uname -a; hostname; cat /etc/passwd` | `auditd` key `discovery_cmds`; Post-Exploitation Discovery alert (`29` events in the 2026-12-04 Splunk search) |
| **5. C2 & Privilege Escalation** | Interactive SSH & Sudo Check | `sudo -l` / `sudo cat /etc/shadow` | `auditd` `sudo_exec` / `NOT in sudoers` (`Query 2`); OPNsense LAN rule `FW-06` blocks reverse shells to `10.10.10.0/24` |
| **6. Actions on Objectives** | Credential Access / FIM Tampering | `sudo cat /etc/shadow`, `sudo cat /etc/sudoers`, `sudo touch /etc/sudoers.d/soc-backdoor-simulation` | `auditd` keys `shadow_access` & `sudoers_tampering` (`157` events, `success=yes`, in the 2026-12-04 run; blocked `success=no` in the earlier Scenario B validation) |

---

## 9. SOC Investigation: Diamond Model & MITRE ATT&CK Mapping

### 9.1 Diamond Model of Intrusion Analysis
- **Adversary:** External threat actor operating from the Attacker VM (`10.10.10.10` on `ATTACK-LAN`).
- **Infrastructure:** Attack path traversing `ATTACK-LAN` through OPNsense (`em2` `10.10.10.1` → `em1` `192.168.10.1`) into `SOC-LAN` (`192.168.10.0/24`).
- **Capability:** `nmap` service enumeration, `hydra` SSH dictionary brute force, native Linux discovery utilities (`whoami`, `id`, `uname`, `hostname`, `/etc/passwd`), and `sudo` abuse.
- **Victim:** Target Linux `SSH-Server` (`192.168.10.10`). The compromised account in the 2026-12-04 run was `itadmin` (brute-forced, password `<LAB_PASSWORD_ITADMIN>`, unrestricted `(ALL : ALL) ALL` sudo). The `victim` account also appears in the end-of-day dashboard evidence as a second account exercised from the attacker host (`10.10.10.10`) — with “Wrong sudo password” violations and its own discovery-command counts — but it was not the brute-forced account of the December 4 run. **Zero lateral movement** to other internal hosts (`Splunk-SIEM`, `Host PC`, or secondary Debian endpoints) was observed.

### 9.2 Consolidated MITRE ATT&CK Mapping

| Attack Stage | Tactic | Technique / Sub-Technique ID | Technique Name | Detection Source | Observed Proof |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Reconnaissance** | Reconnaissance (`TA0043`) | `T1595` / `T1595.001` | Active Scanning: Scanning IP Blocks / Port Scanning | OPNsense Firewall Log + Suricata `SID 1000002` | SYN scan to `22/tcp` open; non-permitted ports filtered |
| **Brute Force** | Credential Access (`TA0006`) | `T1110` / `T1110.001` | Brute Force: Password Guessing | Suricata `SID 1000001` + Splunk Query 4 | Repeated failed SSH logins in `/var/log/auth.log` |
| **Initial Access** | Initial Access (`TA0001`) | `T1078` | Valid Accounts | Splunk Query 5 (`linux_secure`) | `"Accepted password"` correlated immediately after failed bursts |
| **Discovery** | Discovery (`TA0007`) | `T1082`, `T1033`, `T1087` | System Info, System Owner/User & Account Discovery | Linux `auditd` (`discovery_cmds`) + Splunk Query 1 | Execution of `uname -a`, `hostname`, `whoami`, `id`, `cat /etc/passwd` |
| **Privilege Escalation** | Privilege Escalation (`TA0004`) | `T1548` / `T1548.003` | Abuse Elevation Control Mechanism: Sudo & Sudo Caching | `auditd` (`sudo_exec`) + `rsyslog` + Splunk Query 2 | `sudo -l` returns `(ALL:ALL) ALL` (`itadmin`) or `NOT in sudoers` (`victim`) |
| **Credential Access / FIM** | Credential Access (`TA0006`) / Persistence | `T1003` / `T1003.008` | OS Credential Dumping: `/etc/shadow` & Sudoers Tampering | Linux `auditd` (`shadow_access`, `sudoers_tampering`) + Query 3 | `sudo cat /etc/shadow` succeeded for `itadmin` (`157` combined `shadow_access` / `sudoers_tampering` events, `success=yes`, 2026-12-04); denied `/etc/sudoers.d/backdoor` attempts belong to the earlier Scenario B validation |

---

## 10. Detection Engineering: Suricata, auditd, SPL Queries & Alerts

### 10.1 Custom Suricata NIDS Signatures (OPNsense)

| SID | Action | Protocol | Source | Destination | Alert Message |
| :---: | :--- | :--- | :--- | :--- | :--- |
| `1000001` | `alert` | `tcp` | `10.10.10.10` | `192.168.10.10:22` | `SOC ALERT: Attacker SSH Reconnaissance & Brute Force` |
| `1000002` | `alert` | `tcp` | `10.10.10.10` | `192.168.10.10:22` | `SOC ALERT: Nmap Stealth SYN Port Scan Detected` |

*(Paired with ET Open `emerging-scan.rules` and `emerging-attack_response.rules`.)*

### 10.2 Six Splunk SPL Detection Queries

#### Query 1: Post-Compromise Discovery Binaries
```spl
index=main key="discovery_cmds"
| table _time, host, comm, exe, key, success
| dedup comm
```

#### Query 2: Unauthorized Sudo Privilege Escalation
```spl
index=main "NOT in sudoers"
| rex "sudo:\s+(?<user>\S+)\s+: user NOT in sudoers ; TTY=(?<tty>\S+) ; PWD=(?<pwd>\S+) ; USER=(?<target_user>\S+) ; COMMAND=(?<attempted_command>.*)"
| table _time, host, user, target_user, attempted_command, pwd
```

#### Query 3: File Integrity Monitoring (FIM) & Sensitive File Access
```spl
index=main (key="sudoers_tampering" OR key="shadow_access")
| table _time, host, comm, exe, name, key, success
| sort - _time
```

#### Query 4: SSH Brute Force Detection
```spl
index=main "Failed password"
| rex "for (?<user>\S+) from (?<src_ip>\S+)"
| stats count by src_ip, user
| where count >= 3
```

#### Query 5: Potential Account Compromise (Failure-to-Success Correlation)
```spl
index=main ("Failed password" OR "Accepted password")
| rex "(?<status>Failed|Accepted) password for (?<user>\S+) from (?<src_ip>\S+)"
| stats count(eval(status="Failed")) as failures, count(eval(status="Accepted")) as successes by src_ip, user
| where failures >= 3 AND successes >= 1
```

#### Query 6: Live Suricata NIDS Alert Extraction
```spl
index=main host="192.168.10.1" "suricata"
| rex "suricata\[\d+\]:\s+(?<alert_details>.*)"
| table _time, host, alert_details
| sort - _time
```

### 10.3 Four Scheduled / Real-Time Splunk Alerts
All configured with Trigger Condition: `Number of Results > 0`, Trigger: `Per-Result`, Action: `Add to Triggered Alerts`:
1. **`SOC Alert - SSH Brute Force Detected`** *(High Severity)*
2. **`SOC Alert - Unauthorized Sudo Escalation`** *(High Severity)*
3. **`SOC Alert - Post-Exploitation Discovery Commands`** *(Medium Severity)*
4. **`SOC Alert - Sensitive File Tampering Blocked`** *(Critical Severity)*

---

## 11. Splunk SOC Operations Dashboard & Verified Telemetry Results

### 11.1 Verified Telemetry Results — 2026-12-04 Evidence Run

| Metric | 2026-12-04 Result | Telemetry Source |
| :--- | :---: | :--- |
| **Suricata NIDS events (Splunk search, snapshot at 06:42)** | `860` events | OPNsense Suricata (`UDP/1514`); signature `SOC ALERT: Attacker SSH Reconnaissance & Brute Force`, `signature_id 4294967294` in the Splunk evidence |
| **Network IDS Alerts (SOC dashboard, end-of-day cumulative)** | `1,226` | SOC Operations Dashboard KPI tile |
| **Suspicious Logins (SOC dashboard)** | `5` | SOC Operations Dashboard KPI tile (verdict `SUSPICIOUS` when a login follows `5` recent failures) |
| **Failed SSH Logins (SOC dashboard)** | `29` | SOC Operations Dashboard KPI tile |
| **SSH authentication events (Splunk search, `Failed`/`Accepted password`)** | `24` events | `/var/log/auth.log` (`linux_secure`), all for `itadmin` from `10.10.10.10` |
| **Discovery events (`discovery_cmds` Splunk search)** | `29` events | `/var/log/audit/audit.log` (`linux_audit`) — `uname`, `id`, `whoami`, `hostname` on `ssh-server` |
| **Sensitive File Events (SOC dashboard)** | `44` | SOC Operations Dashboard KPI tile |
| **Sudo Violations (SOC dashboard)** | `11` | SOC Operations Dashboard KPI tile — “Wrong sudo password” on `cat /etc/shadow` and `touch /etc/sudoers.d/backdoor`, recorded for both `itadmin` and `victim` |
| **Shadow / Sudoers events (Splunk search, `sudoers_tampering` OR `shadow_access`)** | `157` events, `success=yes` | `/var/log/audit/audit.log` (`linux_audit`) |

> **Snapshot vs. cumulative:** the Splunk search figures above are snapshots over the morning evidence window (the Suricata search was run at 06:42 and returned `860` events; the authentication search returned `24` events), while the SOC dashboard KPI tiles are **end-of-day cumulative totals** over the full dashboard window (activity continued to ~08:51), which is why the dashboard shows the larger totals (`1,226` IDS alerts, `29` failed SSH logins). The two sets of figures describe the same December 4 run at different time windows and aggregation levels; they are not contradictory.
>
> **Second account in the dashboard evidence:** the dashboard's per-user panels show both `itadmin` and `victim` active from `10.10.10.10` — discovery counts of `itadmin`: `whoami` 5, `id` 9, `uname` 14, `hostname` 1; `victim`: `whoami` 3, `id` 5, `uname` 6, `hostname` 1. The brute-forced and compromised account of the run remains `itadmin` (Hydra, password `<LAB_PASSWORD_ITADMIN>`).

### 11.2 Complete Splunk Classic Dashboard XML (`SOC Threat Monitoring & Incident Response`)
*(All SPL queries are wrapped inside `<![CDATA[ ... ]]>` blocks to avoid XML parser collisions with regex capture brackets.)*

```xml
<dashboard version="1.1" theme="dark">
  <label>SOC Threat Monitoring &amp; Incident Response</label>
  <description>Unified SOC Operations: Suricata NIDS, SSH Brute Force, Auditd Host Telemetry, &amp; Privilege Escalation.</description>
  
  <row>
    <panel>
      <single>
        <title>Suricata Network IDS Alerts</title>
        <search>
          <query><![CDATA[index=main host="192.168.10.1" "suricata" ("SOC ALERT" OR "Alert" OR "Priority:") | stats count]]></query>
          <earliest>-24h@h</earliest>
          <latest>now</latest>
          <refresh>10s</refresh>
        </search>
        <option name="colorMode">block</option>
        <option name="rangeColors">["0x53a051","0xf8be34","0xdc4e41"]</option>
        <option name="rangeValues">[1,5]</option>
        <option name="useColors">1</option>
      </single>
    </panel>
    
    <panel>
      <single>
        <title>Failed SSH Logins (Brute Force)</title>
        <search>
          <query><![CDATA[index=main "Failed password" | stats count]]></query>
          <earliest>-24h@h</earliest>
          <latest>now</latest>
          <refresh>10s</refresh>
        </search>
        <option name="colorMode">block</option>
        <option name="rangeColors">["0x53a051","0xf8be34","0xdc4e41"]</option>
        <option name="rangeValues">[3,10]</option>
        <option name="useColors">1</option>
      </single>
    </panel>
    
    <panel>
      <single>
        <title>Compromised Logins (Breaches)</title>
        <search>
          <query><![CDATA[index=main "Accepted password" | stats count]]></query>
          <earliest>-24h@h</earliest>
          <latest>now</latest>
          <refresh>10s</refresh>
        </search>
        <option name="colorMode">block</option>
        <option name="rangeColors">["0x53a051","0xdc4e41"]</option>
        <option name="rangeValues">[1]</option>
        <option name="useColors">1</option>
      </single>
    </panel>
    
    <panel>
      <single>
        <title>Unauthorized Sudo Attempts</title>
        <search>
          <query><![CDATA[index=main "NOT in sudoers" | stats count]]></query>
          <earliest>-24h@h</earliest>
          <latest>now</latest>
          <refresh>10s</refresh>
        </search>
        <option name="colorMode">block</option>
        <option name="rangeColors">["0x53a051","0xdc4e41"]</option>
        <option name="rangeValues">[1]</option>
        <option name="useColors">1</option>
      </single>
    </panel>
    
    <panel>
      <single>
        <title>Blocked File Tampering (FIM)</title>
        <search>
          <query><![CDATA[index=main (key="sudoers_tampering" OR key="shadow_access") success=no | stats count]]></query>
          <earliest>-24h@h</earliest>
          <latest>now</latest>
          <refresh>10s</refresh>
        </search>
        <option name="colorMode">block</option>
        <option name="rangeColors">["0x53a051","0xdc4e41"]</option>
        <option name="rangeValues">[1]</option>
        <option name="useColors">1</option>
      </single>
    </panel>
  </row>
  
  <row>
    <panel>
      <chart>
        <title>Authentication Activity Timeline (Attacks vs Successes)</title>
        <search>
          <query><![CDATA[index=main ("Failed password" OR "Accepted password") 
| eval action=if(searchmatch("Failed password"), "Failed", "Accepted") 
| timechart count by action]]></query>
          <earliest>-24h@h</earliest>
          <latest>now</latest>
          <refresh>15s</refresh>
        </search>
        <option name="charting.chart">column</option>
        <option name="charting.chart.stackMode">stacked</option>
        <option name="charting.seriesColors">[0xdc4e41, 0x53a051]</option>
      </chart>
    </panel>
  </row>
  
  <row>
    <panel>
      <table>
        <title>Live Suricata Network Intrusion Alerts (OPNsense NIDS)</title>
        <search>
          <query><![CDATA[index=main host="192.168.10.1" "suricata" 
| rex "suricata\[\d+\]:\s+(?<alert_details>.*)"
| table _time, host, alert_details
| sort - _time]]></query>
          <earliest>-24h@h</earliest>
          <latest>now</latest>
          <refresh>15s</refresh>
        </search>
      </table>
    </panel>
    
    <panel>
      <table>
        <title>Endpoint Post-Exploitation &amp; Privilege Escalation Feed</title>
        <search>
          <query><![CDATA[index=main ("NOT in sudoers" OR key="discovery_cmds" OR key="sudoers_tampering" OR key="shadow_access") 
| eval violation=case(
    like(_raw, "%NOT in sudoers%"), "Unauthorized Sudo Escalation",
    like(_raw, "%discovery_cmds%"), "Discovery Command Executed",
    like(_raw, "%sudoers_tampering%"), "Sudoers File Tampering",
    like(_raw, "%shadow_access%"), "Shadow File Access Attempt"
  )
| table _time, host, violation, comm, success
| sort - _time]]></query>
          <earliest>-24h@h</earliest>
          <latest>now</latest>
          <refresh>15s</refresh>
        </search>
      </table>
    </panel>
  </row>
</dashboard>
```

---

## 12. Incident Response Lifecycle (NIST SP 800-61)

### Phase 1: Preparation
- Established OPNsense firewall segmentation (`FW-01`–`FW-06`) and Suricata NIDS (`ET Open` + `SID 1000001`/`1000002`) on `ATTACKLAN` and `LAN`.
- Configured `rsyslog`, `auditd` (`discovery_cmds`, `shadow_access`, `sudoers_tampering`, `sudo_exec`), and Splunk Universal Forwarder (`TCP/9997`).
- Built 6 SPL detection queries, 4 alerts, and the SOC Threat Monitoring Dashboard prior to launching the simulated attack.

### Phase 2: Detection & Analysis
- Correlated OPNsense firewall logs, Suricata alerts (`860` events in the 06:42 Splunk search snapshot; `1,226` cumulative on the end-of-day dashboard), SSH authentication events (`24` `Failed`/`Accepted password` events for `itadmin` from `10.10.10.10`), and endpoint `auditd` events in Splunk.
- Confirmed post-exploitation discovery (`29` events on `discovery_cmds`) and credential exposure (`157` `auditd` events matching `shadow_access` / `sudoers_tampering`, `success=yes`).

### Phase 3: Containment, Eradication & Recovery
- **Containment:** Block attacker source IP (`10.10.10.10`) at OPNsense; disable `itadmin` or enforce an immediate password reset; confirm `FW-06` blocks any reverse-shell egress.
- **Eradication:** Rotate password hashes for every local account exposed by the `/etc/shadow` read; inspect `/etc/sudoers` and `/etc/sudoers.d/` for unauthorized entries or backdoors.
- **Recovery:** Re-enable accounts only with strong, non-dictionary passwords (or SSH keys); revoke unrestricted `(ALL:ALL)` sudo rights; verify firewall, Suricata, `auditd`, and Splunk telemetry pipelines remain intact.

### Phase 4: Post-Incident Activity (Lessons Learned) & Hardening Recommendations
1. **Weak Password Root Cause:** Short numeric passwords (<LAB_PASSWORD_ITADMIN>, <LAB_PASSWORD_VICTIM>) are trivially brute-forced within seconds—disable SSH password auth in favor of SSH key-based authentication.
2. **Over-Privileged Sudo Exposure:** Granting `(ALL:ALL) ALL` to an SSH-accessible account turns any credential compromise directly into full root compromise with zero intermediate barrier.
3. **Alert Scheduling Latency:** Splunk's default once-per-day cron schedule delayed automated alerting during the exercise; production deployments require 1–5 minute intervals or real-time triggers.
4. **Value of Preparation & Inline IPS:** Pre-built `auditd` keys, SPL queries, and Suricata rules made the entire intrusion reconstructable purely from logs. Upgrading Suricata from passive IDS to inline IPS enables automated active blocking.

---

## 13. NIST-Mapped Operational IR Playbooks

### Playbook 1: SSH Brute Force
| Element | Specification |
| :--- | :--- |
| **Trigger** | Suricata `SID 1000001` or `SOC Alert - SSH Brute Force Detected` (`>=3` failed logins, same `src_ip` and `user`) |
| **Detection Query** | `index=main "Failed password" \| rex "for (?<user>\S+) from (?<src_ip>\S+)" \| stats count by src_ip, user \| where count >= 3` |
| **Response Procedure** | Block source IP at OPNsense; disable or reset targeted account; inspect logs for subsequent `"Accepted password"` from the same source |
| **KPI** | Mean time to block the source IP after the 3rd failed login attempt |

### Playbook 2: Port / Service Scanning
| Element | Specification |
| :--- | :--- |
| **Trigger** | Suricata `SID 1000002` (scan signature) or abnormal SYN packets targeting closed/monitored ports from one source |
| **Response Procedure** | Flag source IP as reconnaissance activity; correlate all subsequent events from that IP for 24 hours; add to watch-list |
| **KPI** | Percentage of brute-force incidents preceded by a logged scan from the same source (validates recon-to-access correlation) |

### Playbook 3: Unauthorized / Unexpected Privilege Escalation
| Element | Specification |
| :--- | :--- |
| **Trigger** | `auditd` `sudo` execution immediately following brute-force success, `NOT in sudoers` alert, or `sudo -l` from a non-admin account |
| **Response Procedure** | Verify whether the `sudo` grant is authorized; revoke immediately if unintended; audit `/etc/sudoers` and `/etc/sudoers.d/`; treat session as compromised |
| **KPI** | Number of SSH-exposed accounts holding unrestricted `(ALL:ALL)` sudo rights *(Target: `0`)* |

### Playbook 4: Sensitive File Access / Tampering (FIM)
| Element | Specification |
| :--- | :--- |
| **Trigger** | `auditd` key `shadow_access` or `sudoers_tampering` — any read of `/etc/shadow` or write to `/etc/sudoers*` outside approved maintenance windows |
| **Response Procedure** | Treat as full host compromise; rotate every credential hash exposed in `/etc/shadow`; restore `/etc/sudoers` from known-good backup; rebuild host if tampering is confirmed |
| **KPI** | Time elapsed from `shadow_access` event detection to full credential rotation across all affected accounts |

### Playbook 5: Post-Exploitation Discovery
| Element | Specification |
| :--- | :--- |
| **Trigger** | `auditd` key `discovery_cmds` — execution of `whoami`, `id`, `uname`, or `hostname` by a recently authenticated SSH account, or the `SOC Alert - Post-Exploitation Discovery Commands` alert (`29` events in the 2026-12-04 run) |
| **Detection Query** | `index=main key="discovery_cmds" \| table _time, user, host, comm, exe, key, success \| sort _time` |
| **Response Procedure** | Correlate the discovery burst with the preceding authentication events for the same account and source IP; if the account was brute-forced, treat the session as compromised, terminate it, and escalate to Playbooks 3 and 4 for the escalation and sensitive-file checks |
| **KPI** | Time elapsed from the first `discovery_cmds` event to confirmed compromise classification |

---

## 14. Comprehensive Troubleshooting Guide (9 Real Issues Solved)

| # | Problem | Symptom | Root Cause | Verified Solution |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **OPNsense Boot Loop** | VM boots straight back into installer after reboot | VirtualBox optical drive boots ISO before hard disk | Power off VM → **Settings → Storage** → eject/remove OPNsense ISO |
| **2** | **Inverted OPNsense NICs** | WebGUI unreachable at `192.168.10.1`; WAN lacks NAT IP | OPNsense re-enumerated virtual NICs out of VirtualBox order | Explicitly map `em0` → WAN, `em1` → LAN (`192.168.10.1`), `em2` → OPT1 (`10.10.10.1`) |
| **3** | **Missing `/var/log/auth.log` on Debian 13** | Splunk Forwarder cannot locate `auth.log` | Debian 12/13 uses `systemd-journald` without `rsyslog` by default | Run `sudo apt install -y rsyslog && sudo systemctl enable --now rsyslog` |
| **4** | **Forwarder Silent Permission Denied** | Forwarder connected, but 0 auth events reach Splunk | `/var/log/auth.log` is `640 root:adm`; `splunkfwd` lacks read permission | Run `sudo usermod -aG adm splunkfwd` and restart Universal Forwarder |
| **5** | **OPNsense Rule Ordering Drop** | Nmap reports port `22` filtered despite Pass rule | Broad `Block to 192.168.10.0/24` sat above the TCP/22 Pass rule | Move `ATK to SSH-SERVER tcp22` (`FW-01`) to top of `ATTACKLAN` rule list |
| **6** | **Suricata Rules Loaded = 0** | Log reports `1 rule files specified, but no rules were loaded!` | Downloading ET Open rules does not automatically enable them | Create an Alert **Policy** (or enable individual rules) and restart Suricata |
| **7** | **OPNsense Remote Syslog Sends 0 Events** | Splunk `UDP/1514` listener receives zero firewall/IDS logs | Leaving **Levels** or **Facilities** at `Nothing selected` drops all logs | Select **All** Levels, **All** Facilities, leave Applications **EMPTY**, and enable Syslog in Suricata Advanced Settings |
| **8** | **Dashboard XML Parse Error** | `unexpected closing tag` when saving Dashboard XML | Named regex groups `(?<alert_details>...)` have angle brackets | Wrap every SPL search query inside `<![CDATA[ ... ]]>` tags |
| **9** | **Splunk Notification Bell Confusion** | Bell icon shows no SSH attack popups | Top-bar bell is strictly for Splunk administrative system messages | Monitor **Activity → Triggered Alerts** and auto-refreshing SOC Dashboard panels |

---

## 15. Verification Ledger & Definition of Done

- [x] Multi-tier routed VirtualBox network configured with static IP addressing and disabled Host-Only DHCP
- [x] OPNsense routing, stateful inspection, and firewall rules `FW-01` through `FW-06` verified (`nmap` port `22` open; `21,23,80,443,8000` filtered)
- [x] Suricata NIDS deployed in promiscuous mode on OPNsense (`ET Open` + `SID 1000001`/`1000002`) and detecting live attacker traffic
- [x] Splunk Enterprise 10.6 configured with `systemd` boot persistence (`TCP/9997` and `UDP/1514` active)
- [x] Real-time SSH authentication logs (`/var/log/auth.log`) and kernel audit telemetry (`/var/log/audit/audit.log`) shipped via `splunkfwd`
- [x] OPNsense remote syslog streaming (`UDP/1514`) verified indexing live firewall & Suricata EVE events
- [x] Controlled Hydra brute-force, post-exploitation discovery, `sudo` privilege escalation, and FIM/credential-access chains validated end-to-end
- [x] All 6 SPL detection queries, 4 alerts, and live dark-theme SOC Operations Dashboard operational and verified
- [x] Full MITRE ATT&CK, Cyber Kill Chain, Diamond Model, and NIST SP 800-61 IR playbooks documented with visual infographics and presentation deck
