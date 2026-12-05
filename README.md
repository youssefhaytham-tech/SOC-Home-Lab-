# Enterprise SOC Home Lab: SSH Attack Simulation, Detection Engineering and Incident Response

**Group 5**

| # | Team member |
|---|---|
| 1 | Youssef Haytham Mohamed Ahmed |
| 2 | Mahmoud Tarek Mahmoud Mohamed |
| 3 | Mostafa Ahmed Faragalla |
| 4 | Ahmed Mohamed Abdelaziem Mohamed |
| 5 | Mrwan Nabeeh Abdelwahab |

> Names only are listed here, by design. No email addresses, passwords, tokens or keys are committed to this repository — lab passwords appear only as placeholders such as `<LAB_PASSWORD_ITADMIN>`.

## Overview

A four-machine home SOC lab that simulates a realistic external attack against an internal Linux server and proves — with log, alert and dashboard evidence — that the monitoring stack detects, correlates and supports response to every stage. An attacker VM on an untrusted zone attacks a Debian 13 SSH server behind an OPNsense firewall; OPNsense + Suricata watch the network, Linux `auditd` watches the host, and Splunk Enterprise correlates everything in one dashboard. Incident response follows the NIST SP 800-61 life cycle.

## Problem

Many self-taught SOC trainees understand individual tools (a firewall, a SIEM, an IDS) in isolation but have never built or operated them together, end-to-end, against a live attack. Skills stay theoretical and detection content stays untested.

## Objectives

- Build a segmented lab network (attacker zone / internal zone) behind OPNsense.
- Forward host telemetry (SSH authentication, auditd) and network telemetry (firewall, Suricata) to Splunk.
- Simulate a multi-stage SSH attack: reconnaissance, brute force, discovery, privilege escalation, persistence simulation, sensitive-file access.
- Author and test detection content: 6 SPL queries, auditd rules keyed by purpose, a custom Suricata signature, and a SOC dashboard.
- Practise NIST SP 800-61 incident response with 5 documented playbooks.

## Scope

**In scope:** the four lab VMs below, the single logged SSH path from attacker to target, host and network telemetry into Splunk, the attack scenario in [docs/attack-scenario.md](docs/attack-scenario.md), and response on the target host.

**Out of scope:** production use, attacks on any system outside this isolated lab, lateral movement (none was observed, and see the limitation below), command-and-control (T1071 — not simulated), VLAN isolation and multi-factor authentication (both future work, not implemented).

## Architecture

```
                        VirtualBox NAT (updates only)
                                  │ em0 (WAN)
 ATTACK-LAN 10.10.10.0/24   ┌─────────────┐   SOC-LAN 192.168.10.0/24
 ┌──────────────┐           │  OPNsense   │  ┌────────────────────────┐
 │ Attacker VM  │── em2 ───▶│  firewall + │─▶│ Debian 13 SSH server   │
 │ 10.10.10.10  │  OPT1     │  Suricata   │  │ 192.168.10.10          │
 │ Nmap, Hydra  │ 10.10.10.1│ em1 LAN     │  │ auditd + Forwarder     │
 └──────────────┘           │ 192.168.10.1│  └──────────┬─────────────┘
   Only TCP 22 ──FW-02─────▶└─────────────┘     TCP 9997 │ Forwarder
   is passed, logged                 │          ┌───────▼─────────────┐
   UDP 1514 syslog (OPNsense ────────┘          │ Splunk Enterprise   │
   → Splunk)                                    │ 192.168.10.20 :8000 │
                                                └─────────────────────┘
                                  Analyst PC 192.168.10.2 (SOC-LAN)
```

| Machine | Role | Address |
|---|---|---|
| Attacker VM (Debian) | Threat actor — Nmap, Hydra, SSH client | 10.10.10.10 (ATTACK-LAN) |
| OPNsense | Firewall / IDS (Suricata). em0 = WAN (VirtualBox NAT), em1 = LAN, em2 = OPT1/ATTACKLAN | LAN 192.168.10.1; ATTACK-LAN gateway 10.10.10.1 |
| Debian 13 SSH server | SSH target — auditd + Splunk Universal Forwarder | 192.168.10.10 (SOC-LAN) |
| Splunk Enterprise | SIEM — indexer / search head, alerts, dashboard. Web :8000 | 192.168.10.20 (SOC-LAN) |
| Analyst PC | Management workstation (OPNsense WebGUI, Splunk Web) | 192.168.10.2 (SOC-LAN) |

Log flows: Universal Forwarder **TCP 9997** (SSH server → Splunk); syslog **UDP 1514** (OPNsense → Splunk).

The full network diagram is Figure 2.1 in the final report. See [screenshots/README.md](screenshots/README.md) — **TODO: `network_architecture.jpg` has not yet been added to this repository.**

## Tech stack

| Layer | Technology |
|---|---|
| Virtualisation | Oracle VirtualBox (Host-Only + Internal/NAT networks) |
| Firewall / routing | OPNsense (em0 WAN NAT, em1 LAN, em2 OPT1) |
| Network IDS | Suricata on OPNsense (ET Open rules + one custom SOC signature) |
| Target OS | Debian 13, OpenSSH, rsyslog |
| Host auditing | Linux auditd (`augenrules`, keyed rules) |
| Log shipping | Splunk Universal Forwarder (TCP 9997), OPNsense remote syslog (UDP 1514) |
| SIEM | Splunk Enterprise (Web :8000, index `main`) |
| Attacker tools | Nmap, Hydra, OpenSSH client |
| Frameworks | NIST SP 800-61 Rev. 2 life cycle, MITRE ATT&CK, Diamond Model, Cyber Kill Chain |

## Quick start

Build the lab in this order — each guide ends with a verification check:

1. [docs/setup/virtualbox-networks.md](docs/setup/virtualbox-networks.md)
2. [docs/setup/opnsense-firewall.md](docs/setup/opnsense-firewall.md)
3. [docs/setup/ssh-server.md](docs/setup/ssh-server.md)
4. [docs/setup/splunk-enterprise.md](docs/setup/splunk-enterprise.md)
5. [docs/setup/universal-forwarder.md](docs/setup/universal-forwarder.md)
6. [docs/setup/auditd.md](docs/setup/auditd.md)
7. [docs/setup/attacker-vm.md](docs/setup/attacker-vm.md)
8. [docs/setup/suricata-syslog.md](docs/setup/suricata-syslog.md)

## Run the attack and investigate it (6 steps)

1. **Recon** — run the Nmap stage of [docs/attack-scenario.md](docs/attack-scenario.md); confirm only TCP 22 is reachable.
2. **Brute force** — run the Hydra stage; watch `Failed password` events appear in Splunk.
3. **Log in and discover** — SSH in as the test account and run the discovery set; check [detections/01-discovery-commands.md](detections/01-discovery-commands.md).
4. **Escalate and touch sensitive files** — `sudo -l`, shadow/sudoers access; check [detections/03-sensitive-file-access.md](detections/03-sensitive-file-access.md).
5. **Investigate** — work through [docs/investigation.md](docs/investigation.md) and open the [dashboard](dashboards/README.md).
6. **Respond** — follow [docs/incident-response.md](docs/incident-response.md) and the relevant [playbook](docs/playbooks/README.md).

## Results — how to read them

This repository deliberately does **not** headline raw event counts from one run: counts depend on the run, the time window and whether a raw search or the deduplicated dashboard is quoted, so the same incident legitimately produces different totals. Read results as patterns instead:

- Every attack stage produced the expected telemetry: firewall pass log → Suricata alert → `auth.log` Failed/Accepted pattern → keyed auditd events → dashboard panel.
- The Failed-then-Accepted correlation from one source address is the compromise signal — no single event shows it, the correlation does.
- The dashboard is the triage view (deduplicated, per-user, verdicts); raw Splunk searches are the evidence view. Use both, for different questions — see [dashboards/README.md](dashboards/README.md) and [docs/investigation.md](docs/investigation.md).
- Detections are documented one per file in [detections/](detections/README.md), each with its exact SPL, data source, test and limitations.

## Limitations

- **The custom Suricata rule is too broad.** It also fired on DNS lookups (UDP to 8.8.8.8:53 and 1.1.1.1:53). It confirms attacker traffic exists; it does **not** by itself prove SSH brute force. See [detections/suricata-rule-notes.md](detections/suricata-rule-notes.md).
- **The firewall does not stop movement from a compromised SSH server to Splunk or the analyst PC** — they share the 192.168.10.0/24 segment, so that traffic never crosses OPNsense.
- **Dashboard verdict limitation:** Panel 1 counts only failures logged *before* a success, so a success logged before parallel Hydra failures can show as **Normal**. See [dashboards/README.md](dashboards/README.md).
- **Single target host, one test account analysed** — the sensitive-file analysis covers the `itadmin` test only.
- **Counts depend on the run and window** — never quote a number without its time window and source (search vs dashboard).

## Future work

- VLAN isolation between the SSH server, the SIEM and the analyst PC (not implemented).
- Multi-factor authentication for SSH (not implemented).
- Narrow the custom Suricata rule to TCP/22 with a rate threshold.
- Key-based SSH authentication; disable password authentication.
- Reduce/remove unrestricted `(ALL:ALL)` sudo on SSH-exposed accounts.

## ⚠️ Lab safety

> All attack commands in this repository (Nmap, Hydra, SSH brute force, sudoers simulation) are **only for this isolated, self-owned lab network**. Never run them against any system you do not own or have explicit written permission to test. The lab networks have no route to production systems; keep it that way.

## Documentation index

- Setup: [VirtualBox networks](docs/setup/virtualbox-networks.md) · [OPNsense & firewall](docs/setup/opnsense-firewall.md) · [SSH server](docs/setup/ssh-server.md) · [Splunk Enterprise](docs/setup/splunk-enterprise.md) · [Universal Forwarder](docs/setup/universal-forwarder.md) · [auditd](docs/setup/auditd.md) · [Attacker VM](docs/setup/attacker-vm.md) · [Suricata & syslog](docs/setup/suricata-syslog.md)
- [Attack scenario](docs/attack-scenario.md) · [Investigation](docs/investigation.md) · [Incident response](docs/incident-response.md) · [Troubleshooting](docs/troubleshooting.md)
- [Playbooks](docs/playbooks/README.md): [1 SSH brute force](docs/playbooks/playbook-1-ssh-brute-force.md) · [2 Port scanning](docs/playbooks/playbook-2-port-scanning.md) · [3 Privilege escalation](docs/playbooks/playbook-3-privilege-escalation.md) · [4 Sensitive-file tampering](docs/playbooks/playbook-4-sensitive-file-tampering.md) · [5 Post-exploitation discovery](docs/playbooks/playbook-5-post-exploitation-discovery.md)
- [Detections](detections/README.md) · [Dashboard](dashboards/README.md) · [Screenshots index](screenshots/README.md)
- Legacy guides (setup steps only, outdated claims — see banner in each file): [ENTERPRISE_SOC_LAB_MASTER_DOCUMENTATION.md](ENTERPRISE_SOC_LAB_MASTER_DOCUMENTATION.md) · [COMPLETE_SOC_LAB_STEP_BY_STEP_GUIDE.md](COMPLETE_SOC_LAB_STEP_BY_STEP_GUIDE.md)

## TODO

- [ ] Add `network_architecture.jpg` and the 16 report screenshots to [screenshots/](screenshots/README.md) (redact the Hydra screenshot first).
- [ ] Replace [dashboards/soc-dashboard.xml](dashboards/soc-dashboard.xml) with the supplied `SOC_Dashboard_v2.xml` (not yet provided) and reconcile panel names.
- [ ] Verify on the SSH server (`auditctl -l`) whether `access_denied` auditd rules were deployed — see [detections/auditd-rules.md](detections/auditd-rules.md).
- [ ] Verify whether Suricata SID 1000002 exists as a separate deployed rule — see [detections/suricata-rule-notes.md](detections/suricata-rule-notes.md).
- [ ] Add the exported Splunk alert configuration files for the 4 scheduled alerts named in the final report — see [detections/README.md](detections/README.md).
- [ ] Confirm the exact `props.conf` fix for the `dev=08:01` timestamp issue — see [docs/troubleshooting.md](docs/troubleshooting.md).
