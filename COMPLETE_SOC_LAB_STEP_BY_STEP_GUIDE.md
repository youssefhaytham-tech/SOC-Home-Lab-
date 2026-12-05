> **Legacy guide — setup steps only.** This file predates the final report and contains outdated claims (headline test counts, Suricata and firewall wording). For accurate, current content use README.md, docs/, detections/ and dashboards/. Passwords and emails have been redacted.

# wEnterprise SOC Home Lab: Complete Step-by-Step Deployment & Configuration Guide

**Author:** SOC Analyst Candidate  
**Project:** End-to-End Cyber Attack, Detection, Network IDS, & SIEM Engineering  
**Target Environment:** VirtualBox 7.x, OPNsense Firewall 26.7, Debian GNU/Linux 13, Suricata NIDS, Splunk Enterprise 10.6, Splunk Universal Forwarder  
**Verification Level:** 100% Tested & Verified

---

## Table of Contents

1. [Project Overview & Lab Architecture](#1-project-overview--lab-architecture)  
2. [Phase 1: Host Machine & VirtualBox Network Setup](#2-phase-1-host-machine--virtualbox-network-setup)  
3. [Phase 2: OPNsense Firewall Installation & Configuration](#3-phase-2-opnsense-firewall-installation--configuration)  
4. [Phase 3: Target Server (SSH-Server) Setup & Hardening](#4-phase-3-target-server-ssh-server-setup--hardening)  
5. [Phase 4: SIEM Server (Splunk Enterprise) Installation](#5-phase-4-siem-server-splunk-enterprise-installation)  
6. [Phase 5: Log Shipping Pipeline (Splunk Universal Forwarder)](#6-phase-5-log-shipping-pipeline-splunk-universal-forwarder)  
7. [Phase 6: Endpoint Telemetry & Kernel Auditing (auditd)](#7-phase-6-endpoint-telemetry--kernel-auditing-auditd)  
8. [Phase 7: Attacker Machine Setup & Reconnaissance](#8-phase-7-attacker-machine-setup--reconnaissance)  
9. [Phase 8: Network Intrusion Detection (Suricata NIDS) & Syslog](#9-phase-8-network-intrusion-detection-suricata-nids--syslog)  
10. [Phase 9: Splunk Detection Engineering (SPL Queries)](#10-phase-9-splunk-detection-engineering-spl-queries)  
11. [Phase 10: Real-Time Alerts & SOC Monitoring Dashboard](#11-phase-10-real-time-alerts--soc-monitoring-dashboard)  
12. [Phase 11: End-to-End Attack Simulation & Verification](#12-phase-11-end-to-end-attack-simulation--verification)  
13. [Comprehensive Troubleshooting Guide: Problems Faced & Solutions](#13-comprehensive-troubleshooting-guide-problems-faced--solutions)

---

## 1\. Project Overview & Lab Architecture

This guide provides the exact, reproducible, step-by-step instructions to build an enterprise SOC detection lab. Anyone following this guide from start to finish will achieve the exact same operational results:

$$\text{Recon (Nmap)} \longrightarrow \text{Brute Force (Hydra)} \longrightarrow \text{Firewall (OPNsense)} \longrightarrow \text{NIDS (Suricata)} \longrightarrow \text{Host Audit (auditd)} \longrightarrow \text{SIEM (Splunk)} \longrightarrow \text{Alerts} \longrightarrow \text{Dashboard}$$

### Network Addressing & Topology Architecture

```
                                 [ INTERNET ]
                                      │
                         VirtualBox NAT (10.0.2.0/24)
                                      │
                                 [em0  WAN]
                           ┌─────────────────────┐
                           │   OPNsense Router   │
                           │     & Suricata      │
                           └─────────────────────┘
                       [em2  OPT1]             [em1  LAN]
                      10.10.10.1/24          192.168.10.1/24
                            │                       │
                     (Internal Net)            (Host-Only)
                            │                       │
                   ┌─────────────────┐     ┌────────────────────────────────────────────────┐
                   │   Attacker VM   │     │  SSH Server    │  Splunk SIEM   │   Host PC    │
                   │   10.10.10.10   │     │ 192.168.10.10  │ 192.168.10.20  │ 192.168.10.2 │
                   └─────────────────┘     └────────────────────────────────────────────────┘
```

---

## 2\. Phase 1: Host Machine & VirtualBox Network Setup

### Step 1.1: Configure VirtualBox Host-Only Network

1. Open **Oracle VM VirtualBox Manager**.  
2. Go to **Tools** $\rightarrow$ **Network Manager** (or `File` $\rightarrow$ `Host Network Manager`).  
3. Select or create **VirtualBox Host-Only Ethernet Adapter**.  
4. Configure Adapter Properties:  
   - **IPv4 Address:** `192.168.10.2`  
   - **IPv4 Network Mask:** `255.255.255.0`  
5. Click the **DHCP Server** tab:  
   - **Uncheck** `Enable Server` (CRITICAL: DHCP must be disabled so all hosts maintain static addressing).  
6. Click **Apply**.

### Step 1.2: Virtual Machine Resource Plan

| VM Name | OS | vCPU | RAM | Storage | Network Adapter 1 | Network Adapter 2 | Network Adapter 3 |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| **OPNsense** | FreeBSD 64-bit | 2 | 2048 MB | 20 GB | NAT (`em0`) | Host-Only (`em1`) | Internal: `ATTACK-LAN` (`em2`) |
| **SSH-Server** | Debian 13 (CLI) | 1 | 1024 MB | 20 GB | Host-Only | None | None |
| **Splunk-SIEM** | Debian 13 (CLI) | 2 | 4096 MB | 30 GB | Host-Only | None | None |
| **Attacker** | Debian 13 (CLI) | 1 | 2048 MB | 20 GB | Internal: `ATTACK-LAN` | None | None |

---

## 3\. Phase 2: OPNsense Firewall Installation & Configuration

### Step 2.1: Install OPNsense

1. Attach the OPNsense ISO (e.g. `OPNsense-24.x-dvd-amd64.iso`) to the OPNsense VM.  
2. Boot the VM. At the login prompt, log in as:  
   - **User:** `installer`  
   - **Password:** `opnsense`  
3. Follow the guided installer:  
   - Keymap: `Default`  
   - Install mode: `Guided Installation` $\rightarrow$ `UFS` or `ZFS`  
   - Select target virtual hard disk (`da0` or `ada0`).  
4. Once installation completes, select **Reboot**.  
5. **CRITICAL GOTCHA:** Immediately power off the VM, go to **VM Settings $\rightarrow$ Storage**, and **Eject/Remove the ISO**. Otherwise, the VM will boot loop back into the installer\!

### Step 2.2: Interface Assignment (Console)

On first boot, OPNsense prompts for interface assignment:

1. Configure LAGGs / VLANs: `N`  
2. WAN interface: `em0`  
3. LAN interface: `em1`  
4. Optional interface 1 (OPT1): `em2`  
5. Proceed with assignment: `Y`

### Step 2.3: Set Static IP Addresses (Console Menu Option 2\)

1. Select option `2) Set interface IP address`:  
   - **Configure LAN (`em1`):**  
     - IPv4: `192.168.10.1`  
     - Subnet bit count: `24`  
     - IPv4 Gateway: Press Enter (None)  
     - Enable DHCP on LAN: `N`  
     - Change WebGUI to HTTP?: `N` (keep HTTPS)  
   - **Configure OPT1 (`em2`):**  
     - IPv4: `10.10.10.1`  
     - Subnet bit count: `24`  
     - IPv4 Gateway: Press Enter (None)  
     - Enable DHCP: `N`

### Step 2.4: Access WebGUI & Set Firewall Rules

Open your Windows host browser to: `https://192.168.10.1`  
*(Log in with `root` / `opnsense`)*.

Go to **Firewall $\rightarrow$ Rules $\rightarrow$ ATTACKLAN** (or OPT1). Add rules in this **exact top-to-bottom order**:

1. **Rule 1 (Allow SSH to Target):**

   - Action: `Pass`  
   - Interface: `ATTACKLAN`  
   - Protocol: `TCP`  
   - Source: `Single host or Network` $\rightarrow$ `10.10.10.10`  
   - Destination: `Single host or Network` $\rightarrow$ `192.168.10.10`  
   - Destination Port Range: `22 (SSH)` to `22 (SSH)`  
   - Description: `ATK to SSH-SERVER tcp22`  
   - Log packets: Checked `[x]`  
2. **Rule 2 (Block Access to Firewall):**

   - Action: `Block`  
   - Interface: `ATTACKLAN`  
   - Source: `ATTACKLAN net`  
   - Destination: `This Firewall`  
   - Description: `BLOCK ATK to FIREWALL`  
3. **Rule 3 (Block Lateral Access to Rest of SOC-LAN):**

   - Action: `Block`  
   - Interface: `ATTACKLAN`  
   - Source: `ATTACKLAN net`  
   - Destination: `Single host or Network` $\rightarrow$ `192.168.10.0/24`  
   - Description: `BLOCK ATK to SOC-LAN rest`

Go to **Firewall $\rightarrow$ Rules $\rightarrow$ LAN**:

1. Add rule above default allow:  
   - Action: `Block`  
   - Interface: `LAN`  
   - Source: `LAN net`  
   - Destination: `Single host or Network` $\rightarrow$ `10.10.10.0/24`  
   - Description: `BLOCK SOC-LAN to ATTACK-LAN (Prevent Reverse Shells)`

Click **Apply Changes**.

---

## 4\. Phase 3: Target Server (SSH-Server) Setup & Hardening

### Step 3.1: Network Configuration

Edit `/etc/network/interfaces`:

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

### Step 3.2: Install Required Services & Fix Debian 13 Logging

**CRITICAL GOTCHA:** Modern Debian defaults to `systemd-journald` and does not create `/var/log/auth.log`. We must install `rsyslog` to enable file-based authentication logging:

```sh
sudo apt-get update && sudo apt-get install -y openssh-server rsyslog
sudo systemctl enable --now rsyslog
sudo systemctl enable --now ssh
```

### Step 3.3: Create Target User Accounts

Create the lab victim account and assign password `<LAB_PASSWORD_VICTIM>`:

```sh
sudo adduser --disabled-password --gecos "" victim
echo "victim:<LAB_PASSWORD_VICTIM>" | sudo chpasswd
```

---

## 5\. Phase 4: SIEM Server (Splunk Enterprise) Installation

### Step 4.1: Network Configuration

Edit `/etc/network/interfaces`:

```sh
sudo tee /etc/network/interfaces << 'EOF'
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

auto enp0s3
iface enp0s3 inet static
    address 192.168.10.20/24
    gateway 192.168.10.1
    dns-nameservers 8.8.8.8 1.1.1.1
EOF

sudo systemctl restart networking
```

### Step 4.2: Install Splunk Enterprise

1. Copy the Splunk `.deb` installer (e.g. `splunk-10.6.x-linux-amd64.deb`) to `Splunk-SIEM`.  
2. Install and initialize:

```sh
sudo dpkg -i splunk-*-linux-amd64.deb
sudo /opt/splunk/bin/splunk start --accept-license
```

*(Enter administrator credentials, e.g., user: `Administrator` / password: `<SPLUNK_ADMIN_PASSWORD>`)*.

### Step 4.3: Configure Systemd Persistence

Ensure Splunk starts automatically on system boot:

```sh
sudo /opt/splunk/bin/splunk enable boot-start -user splunk
sudo systemctl status splunk
```

### Step 4.4: Enable Ingestion Ports

1. Open your browser on Windows to: `http://192.168.10.20:8000`  
2. **Enable Forwarder Receiving Port (TCP 9997):**  
   - Go to **Settings $\rightarrow$ Forwarding and Receiving**.  
   - Under *Receive Data*, click **Configure receiving**.  
   - Click **New Receiving Port**, enter `9997`, and click **Save**.  
3. **Enable Syslog Listener Port (UDP 1514):**  
   - Go to **Settings $\rightarrow$ Data Inputs $\rightarrow$ UDP**.  
   - Click **\+ Add new**.  
   - Port: `1514`  
   - Source type: Select `syslog`  
   - Index: `main`  
   - Click **Review** $\rightarrow$ **Submit**.

---

## 6\. Phase 5: Log Shipping Pipeline (Splunk Universal Forwarder)

Run these steps on **`SSH-Server` (`192.168.10.10`)**:

### Step 5.1: Install Universal Forwarder

```sh
sudo dpkg -i splunkforwarder-*-linux-amd64.deb
sudo /opt/splunkforwarder/bin/splunk start --accept-license
```

*(Set local forwarder admin user: `analyst` / password: `<SPLUNK_ADMIN_PASSWORD>`)*.

### Step 5.2: Configure File Permissions & Forwarding Target

**CRITICAL GOTCHA:** `/var/log/auth.log` is readable only by group `adm` (`640 root:adm`). The forwarder runs under service account `splunkfwd`. You must grant `splunkfwd` access:

```sh
sudo usermod -aG adm splunkfwd
```

### Step 5.3: Add Forward-Server and Log Monitor

```sh
sudo /opt/splunkforwarder/bin/splunk add forward-server 192.168.10.20:9997 -auth analyst:<SPLUNK_ADMIN_PASSWORD>
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/auth.log -sourcetype linux_secure -index main -auth analyst:<SPLUNK_ADMIN_PASSWORD>
sudo /opt/splunkforwarder/bin/splunk restart
```

Verify connection:

```sh
sudo /opt/splunkforwarder/bin/splunk list forward-server
# Active forwards: 192.168.10.20:9997
```

---

## 7\. Phase 6: Endpoint Telemetry & Kernel Auditing (auditd)

Run these steps on **`SSH-Server` (`192.168.10.10`)**:

### Step 6.1: Install auditd & Grant Read Permissions

```sh
sudo apt-get install -y auditd
sudo sed -i 's/^log_group = .*/log_group = adm/' /etc/audit/auditd.conf
sudo chmod 0750 /var/log/audit
sudo chmod 0640 /var/log/audit/audit.log 2>/dev/null || true
sudo systemctl restart auditd
```

### Step 6.2: Deploy SOC Kernel Detection Rules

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

### Step 6.3: Monitor Audit Logs in Splunk Forwarder

```sh
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/audit/audit.log -sourcetype linux_audit -index main -auth analyst:<SPLUNK_ADMIN_PASSWORD>
sudo /opt/splunkforwarder/bin/splunk restart
```

---

## 8\. Phase 7: Attacker Machine Setup & Reconnaissance

Run these steps on **`Attacker` (`10.10.10.10`)**:

### Step 7.1: Network Configuration

Edit `/etc/network/interfaces`:

```sh
sudo tee /etc/network/interfaces << 'EOF'
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

auto enp0s3
iface enp0s3 inet static
    address 10.10.10.10/24
    gateway 10.10.10.1
    dns-nameservers 8.8.8.8 1.1.1.1
EOF

sudo systemctl restart networking
```

### Step 7.2: Install Security Tools

Temporarily allow internet access on OPNsense, install tools, then remove internet access:

```sh
sudo apt-get update && sudo apt-get install -y nmap hydra netcat-traditional
```

### Step 7.3: Generate Controlled Wordlist

```sh
cat << 'EOF' > passwords.txt
admin123
password
<LAB_PASSWORD_VICTIM>
124326
<LAB_PASSWORD_ITADMIN>
1234
EOF
```

---

## 9\. Phase 8: Network Intrusion Detection (Suricata NIDS) & Syslog

### Step 8.1: Enable Suricata in OPNsense

1. In OPNsense WebGUI, navigate to: **Services $\rightarrow$ Intrusion Detection $\rightarrow$ Administration $\rightarrow$ Settings**.  
2. Configure:  
   - **Enabled:** `[x]` Checked  
   - **IPS mode:** Unchecked (Passive IDS)  
   - **Promiscuous mode:** `[x]` Checked  
   - **Interfaces:** Select `ATTACKLAN` (and `LAN`)  
3. Click the **Advanced (⚙️)** toggle at the top right:  
   - Check `[x]` **Enable syslog alerts**  
   - Check `[x]` **Enable eve syslog output**  
4. Click **Apply**.

### Step 8.2: Download ET Open Rules

1. Go to the **Download** tab.  
2. Enable `ET open/emerging-scan.rules` and `ET open/emerging-attack_response.rules`.  
3. Click **Download & Update Rules**.

### Step 8.3: Add Custom SOC Detection Signatures

Go to the **User defined** tab and add:

* **Rule 1 (Attacker SSH Recon):**  
  - Action: `alert` \| Protocol: `tcp` \| Source: `10.10.10.10` \| Destination: `192.168.10.10:22` \| SID: `1000001`  
  - Message: `SOC ALERT: Attacker SSH Reconnaissance & Brute Force`  
* **Rule 2 (Nmap Stealth SYN Scan):**  
  - Action: `alert` \| Protocol: `tcp` \| Source: `10.10.10.10` \| Destination: `192.168.10.10:22` \| SID: `1000002`  
  - Message: `SOC ALERT: Nmap Stealth SYN Port Scan Detected`  
* Click **Save Changes** $\rightarrow$ **Apply** $\rightarrow$ Click circular **Restart (🔄)** button.

### Step 8.4: Stream OPNsense Syslog to Splunk

1. In OPNsense, go to **System $\rightarrow$ Settings $\rightarrow$ Logging $\rightarrow$ Remote**.  
2. Click **`+` (Add)**:  
   - **Enabled:** `[x]` Checked  
   - **Transport:** `UDP(4)`  
   - **Hostname:** `192.168.10.20`  
   - **Port:** `1514`  
   - **Levels:** Click **Select All** *(CRITICAL GOTCHA: Leaving this empty sends 0 logs)*  
   - **Facilities:** Click **Select All**  
   - **Applications:** Leave **EMPTY** *(Sends all system, firewall, and Suricata events)*  
   - **Description:** `Splunk SIEM`  
3. Click **Save** $\rightarrow$ **Apply**.

---

## 10\. Phase 9: Splunk Detection Engineering (SPL Queries)

In **Splunk Web** (`http://192.168.10.20:8000/en-US/app/search/search`):

### 🔍 Query 1: Post-Compromise Discovery Binaries

```spl
index=main key="discovery_cmds"
| table _time, host, comm, exe, key, success
| dedup comm
```

&nbsp;

### 🚨 Query 2: Unauthorized Sudo Privilege Escalation

```spl
index=main "NOT in sudoers"
| rex "sudo:\s+(?<user>\S+)\s+: user NOT in sudoers ; TTY=(?<tty>\S+) ; PWD=(?<pwd>\S+) ; USER=(?<target_user>\S+) ; COMMAND=(?<attempted_command>.*)"
| table _time, host, user, target_user, attempted_command, pwd
```

&nbsp;

### 🛡️ Query 3: File Integrity Monitoring (FIM) Violations

```spl
index=main (key="sudoers_tampering" OR key="shadow_access")
| table _time, host, comm, exe, name, key, success
| sort - _time
```

&nbsp;

### ⚡ Query 4: SSH Brute Force Detection

```spl
index=main "Failed password"
| rex "for (?<user>\S+) from (?<src_ip>\S+)"
| stats count by src_ip, user
| where count >= 3
```

&nbsp;

### 🎯 Query 5: Potential Account Compromise

```spl
index=main ("Failed password" OR "Accepted password")
| rex "(?<status>Failed|Accepted) password for (?<user>\S+) from (?<src_ip>\S+)"
| stats count(eval(status="Failed")) as failures, count(eval(status="Accepted")) as successes by src_ip, user
| where failures >= 3 AND successes >= 1
```

&nbsp;

### 🌐 Query 6: Live Suricata NIDS Alert Extraction

```spl
index=main host="192.168.10.1" "suricata"
| rex "suricata\[\d+\]:\s+(?<alert_details>.*)"
| table _time, host, alert_details
| sort - _time
```

&nbsp;

---

## 11\. Phase 10: Real-Time Alerts & SOC Monitoring Dashboard

### Step 10.1: Save Real-Time Alerts

For each detection query, click **Save As $\rightarrow$ Alert**:

1. `SOC Alert - SSH Brute Force Detected` (High Severity)  
2. `SOC Alert - Unauthorized Sudo Escalation` (High Severity)  
3. `SOC Alert - Post-Exploitation Discovery Commands` (Medium Severity)  
4. `SOC Alert - Sensitive File Tampering Blocked` (Critical Severity)

*Trigger condition: Number of Results \> 0 \| Trigger: Per-Result \| Action: Add to Triggered Alerts.*

### Step 10.2: Complete SOC Operations Dashboard XML

Go to **Dashboards $\rightarrow$ Create New Dashboard $\rightarrow$ Classic $\rightarrow$ Edit Source (`<>`)**.  
Paste this complete dashboard definition:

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

## 12\. Phase 11: End-to-End Attack Simulation & Verification

Execute this full attack sequence from **`Attacker` (`10.10.10.10`)**:

### Step 1: Reconnaissance & Brute Force

```sh
nmap -Pn -p 22 192.168.10.10 && hydra -l victim -P passwords.txt ssh://192.168.10.10 -t 4
```

### Step 2: Post-Compromise Exploitation

```sh
ssh victim@192.168.10.10
# (Password: <LAB_PASSWORD_VICTIM>)

# 1. System Discovery
whoami
id
uname -a
hostname
cat /etc/passwd

# 2. Sudo Abuse & Privilege Escalation
sudo -l
sudo cat /etc/shadow
sudo cat /etc/sudoers

# 3. File Integrity Tampering
cat /etc/shadow
touch /etc/sudoers.d/backdoor

# 4. Exit
exit
```

---

## 13\. Comprehensive Troubleshooting Guide: Problems Faced & Solutions

This section contains every major issue, silent failure, and architectural quirk encountered during implementation and how to solve them:

### Problem 1: OPNsense Boot Loop After Installation

* **Symptom:** After completing the guided installation and rebooting, OPNsense loops straight back into the live CD installer prompt.  
* **Root Cause:** VirtualBox boots the virtual optical disc before the virtual hard drive by default.  
* **Solution:** Power off the VM. Go to **Settings $\rightarrow$ Storage** and remove/eject the OPNsense ISO file from the optical drive.

### Problem 2: Inverted Network Interfaces in OPNsense

* **Symptom:** WebGUI inaccessible at `192.168.10.1`, and WAN cannot obtain DHCP from NAT.  
* **Root Cause:** OPNsense re-enumerated the virtual NICs out of VirtualBox order (`em0` vs `em1` vs `em2`).  
* **Solution:** In the console interface assignment menu, explicitly map:  
  - `em0` $\rightarrow$ WAN (NAT, `10.0.2.15`)  
  - `em1` $\rightarrow$ LAN (Host-Only, `192.168.10.1`)  
  - `em2` $\rightarrow$ OPT1 (Internal `ATTACK-LAN`, `10.10.10.1`)

### Problem 3: Debian 13 Does Not Generate `/var/log/auth.log`

* **Symptom:** Splunk Universal Forwarder cannot find `/var/log/auth.log`.  
* **Root Cause:** Modern Debian 12/13 uses `systemd-journald` exclusively and does not deploy `rsyslog` out of the box.  
* **Solution:** Install and enable rsyslog: `sudo apt install -y rsyslog && sudo systemctl enable --now rsyslog`.

### Problem 4: Splunk Forwarder Silent Permission Denied

* **Symptom:** Splunk forwarder is running and connected, but zero authentication events reach Splunk.  
* **Root Cause:** `/var/log/auth.log` is owned by `root:adm` with mode `640`. The forwarder service account `splunkfwd` cannot read it.  
* **Solution:** Add `splunkfwd` to the `adm` group: `sudo usermod -aG adm splunkfwd` and restart the forwarder.

### Problem 5: OPNsense Rule Ordering Silent Drop

* **Symptom:** Nmap reports port 22 filtered even though an allow rule exists.  
* **Root Cause:** A broad block rule (`Block to 192.168.10.0/24`) was ordered above the specific SSH pass rule.  
* **Solution:** In OPNsense, rules are evaluated top-down on first match. Move `ATK to SSH-SERVER tcp22` to the very top.

### Problem 6: Suricata Rules Loaded \= 0

* **Symptom:** Log says `1 rule files specified, but no rules were loaded!`.  
* **Root Cause:** Downloading ET Open rules does not enable them by default.  
* **Solution:** Create an Alert policy in **Services $\rightarrow$ Intrusion Detection $\rightarrow$ Administration $\rightarrow$ Policy** or enable rules in the **Rules** tab, and restart Suricata.

### Problem 7: OPNsense Remote Syslog Sends 0 Events

* **Symptom:** Splunk UDP listener receives no data from `192.168.10.1`.  
* **Root Cause:** In OPNsense `Logging -> Remote`, leaving **Levels** or **Facilities** set to `Nothing selected` causes the syslog daemon to drop all logs.  
* **Solution:** Click **Select All** on Levels, **Select All** on Facilities, and leave Applications **EMPTY**. Enable Syslog in Suricata Advanced Settings.

### Problem 8: Splunk Dashboard XML Parse Error (Lines 112–114)

* **Symptom:** Error `unexpected closing tag` when saving Dashboard XML.  
* **Root Cause:** Named capture regex `(?<alert_details>...)` contains angle brackets that the XML parser misinterprets as HTML tags.  
* **Solution:** Wrap all SPL queries inside XML `<![CDATA[ ... ]]>` blocks.

### Problem 9: Notification Bell vs. Security Alerts in Splunk

* **Symptom:** User expected a popup or bell notification for SSH attacks.  
* **Root Cause:** Splunk's top bell icon is strictly for administrative system messages.  
* **Solution:** Security alerts fire into **Activity $\rightarrow$ Triggered Alerts** and custom auto-refreshing Operations Dashboards.