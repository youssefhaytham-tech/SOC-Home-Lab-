# Enterprise SOC Home Lab

An end-to-end Security Operations Center (SOC) home lab: a segmented virtual network, a simulated SSH attack, and full detection, investigation and incident response in Splunk — built with VirtualBox, OPNsense, Suricata, Linux `auditd` and Splunk Enterprise.

## Overview

An attacker machine on an untrusted network attacks a Debian SSH server behind an OPNsense firewall. Every stage of the attack — reconnaissance, brute force, discovery, privilege escalation and sensitive-file access — is logged at the perimeter (OPNsense + Suricata NIDS), on the host (`rsyslog` + kernel-level `auditd`) and correlated centrally in Splunk Enterprise, where custom SPL detections, real-time alerts and a live SOC dashboard reconstruct the whole intrusion. Incident response follows the NIST SP 800-61 lifecycle, with findings mapped to the Cyber Kill Chain, MITRE ATT&CK and the Diamond Model.

## Architecture

- **ATTACK-LAN** (`10.10.10.0/24`, VirtualBox Internal Network) — Attacker VM `10.10.10.10` (Nmap, Hydra), gateway OPNsense `em2` `10.10.10.1`
- **OPNsense 26.7 firewall + Suricata NIDS** — stateful segmentation between the zones; the attacker may reach **only TCP 22** on the SSH target, everything else to the SOC-LAN (firewall GUI, Splunk, host PC) is blocked, and SOC-LAN → ATTACK-LAN traffic is blocked to prevent reverse shells
- **SOC-LAN** (`192.168.10.0/24`, VirtualBox Host-Only Network) — gateway OPNsense `em1` `192.168.10.1`
  - **SSH Server (target)** — `192.168.10.10`, Debian 13, OpenSSH + `rsyslog` + `auditd` + Splunk Universal Forwarder
  - **Splunk SIEM** — `192.168.10.20`, Splunk Enterprise (Web `:8000`)
  - **Host PC (analyst)** — `192.168.10.2`
- **Log pipeline** — host logs (`auth.log`, `audit.log`) ship via the Splunk Universal Forwarder on **TCP 9997**; OPNsense firewall and Suricata syslog streams on **UDP 1514**; everything lands in Splunk `index=main`
- **WAN** — VirtualBox NAT (`em0`) for updates only

## Key Results — Verified Run, 2026-12-04

- **860** Suricata events in the Splunk search snapshot (signature "SOC ALERT: Attacker SSH Reconnaissance & Brute Force"); **1,226** Network IDS Alerts on the end-of-day dashboard (cumulative total — see the snapshot-vs-cumulative note in the master documentation)
- **157** `sudoers_tampering` + `shadow_access` auditd events (`success=yes`) — the compromised `itadmin` account held `(ALL : ALL) ALL` sudo, so privilege escalation **succeeded**
- **29** post-exploitation discovery events (`discovery_cmds`)
- **24** SSH authentication events (Failed/Accepted) for `itadmin` from `10.10.10.10`; Hydra recovered the password `3006`
- End-of-day SOC dashboard KPIs: **5** Suspicious Logins / **29** Failed SSH Logins / **44** Sensitive File Events / **11** Sudo Violations / **1,226** Network IDS Alerts
- **6** SPL detection queries, **4** Splunk alerts, **5** NIST SP 800-61 incident response playbooks

## Contents

- [Enterprise SOC Lab — Master Documentation](ENTERPRISE_SOC_LAB_MASTER_DOCUMENTATION.md) — the complete project documentation: architecture, deployment, attack scenarios, Kill Chain / Diamond Model / MITRE ATT&CK investigation, detection engineering (Suricata, auditd, SPL, alerts), the SOC dashboard, the NIST incident response lifecycle, playbooks, troubleshooting and the verification ledger
- [Complete SOC Lab — Step-by-Step Guide](COMPLETE_SOC_LAB_STEP_BY_STEP_GUIDE.md) — the hands-on build guide used to deploy the lab from scratch

The presentation deck and the Word lab report are available on request and are not included in this repository.

## Frameworks

- **NIST SP 800-61** — incident response lifecycle and playbooks
- **MITRE ATT&CK Enterprise** — technique mapping (`T1595` through `T1003`)
- **Diamond Model of Intrusion Analysis** — adversary / capability / infrastructure / victim
- **Cyber Kill Chain** — attack stage reconstruction

## Project Team

1. Youssef Haytham Mohamed Ahmed — youssefhaytham457@gmail.com
2. Mahmoud Tarek Mahmoud Mohamed — mahmoudtarek5585@gmail.com
3. Mostafa Ahmed Faragalla — mostafa.faragalla1@gmail.com
4. Ahmed Mohamed Abdelaziem Mohamed — ahmed3azima13@gmail.com
5. Mrwan Nabeeh Abdelwahab — mrwannabeehabdelwahab@gmail.com
