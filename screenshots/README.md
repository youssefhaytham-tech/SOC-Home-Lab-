# Screenshots

Captioned index of the screenshot evidence from the final report's Appendix.

> **TODO — not yet added:** the image files themselves are **not yet in this repository**. This index records what each screenshot is, where the report uses it, and what must be redacted before the file is committed. Add the images to this folder with the filenames below (or update the links) once redaction is done.
>
> **TODO — also not yet supplied:** `network_architecture.jpg` (the correct architecture diagram, report Figure 2.1) and standalone dashboard screenshots. Figure 2.1 below is that same diagram.

## Index (report Appendix)

| ID | Figure | Caption | Placed in | Redaction status |
|---|---|---|---|---|
| 1 | 1.1 | OPNsense Firewall: Rules — the single SSH pass rule and its surrounding blocks | Ch 1 — Firewall Rule Base | TODO — not yet added |
| 2 | 2.1 | Network architecture diagram — ATTACK-LAN (10.10.10.0/24) → OPNsense (WAN/LAN/OPT1) → SOC-LAN (192.168.10.0/24); log flows TCP 9997 / UDP 1514 | Ch 2 — Lab Architecture | TODO — not yet added (`network_architecture.jpg`) |
| 3 | 2.2 | Nmap — `nmap -Pn -p 22 192.168.10.10`, 22/tcp open ssh | Ch 2 — Reconnaissance | TODO — not yet added |
| 4 | 2.3 | Hydra — wordlist attack recovers the test account's weak password | Ch 2 — Brute Force | TODO — not yet added; **needs redaction (see below)** |
| 5 | 2.4 | SSH login as itadmin — Debian 13 banner | Ch 2 — Initial Access | TODO — not yet added; check before committing |
| 6 | 2.5 | Discovery — `whoami`, `id` (sudo group), `sudo -l` (ALL : ALL) ALL | Ch 2 — Discovery / Priv. Escalation | TODO — not yet added |
| 7 | 2.6 | `cat /etc/passwd` — itadmin 1000, splunkfwd 1002 | Ch 2 — Account Discovery | TODO — not yet added; check before committing |
| 8 | 2.7 | `sudo touch /etc/sudoers.d/soc-backdoor-simulation` | Ch 2 — Persistence Simulation | TODO — not yet added |
| 9 | 3.1 | Splunk auth search — Failed / Accepted pattern, itadmin from 10.10.10.10 | Ch 3 — Search Evidence | TODO — not yet added |
| 10 | 3.2 | Splunk `discovery_cmds` search — the discovery stage from the host side | Ch 3 — Search Evidence | TODO — not yet added |
| 11 | 3.3 | Splunk `sudoers_tampering` + `shadow_access` search — the sensitive-file stage | Ch 3 — Search Evidence | TODO — not yet added |
| 12 | 3.4 | Splunk Suricata search — alert burst under the custom SOC signature | Ch 3 — Search Evidence | TODO — not yet added |
| 13 | 3.5 | OPNsense firewall live log (earlier lab session) | Ch 3 — Search Evidence | TODO — not yet added |
| 14 | 3.6 | Suricata alerts in OPNsense (earlier lab session) | Ch 3 — Search Evidence | TODO — not yet added |
| 15 | 3.7 | SOC dashboard, top half — KPI tiles, Panels 1–2 | Ch 3 — Dashboard | TODO — not yet added |
| 16 | 3.8 | SOC dashboard, lower half — Panel 3, Discovery by User, Recent IDS Alerts | Ch 3 — Dashboard | TODO — not yet added |

## Needs redaction before committing

- **Figure 2.3 (Hydra) — MUST redact:** the Hydra output shows the recovered lab password in clear text. Blur/replace it with `<LAB_PASSWORD_ITADMIN>` before this image enters git. (Once committed, the password is in git history even if later removed.)
- **Figure 2.4 (SSH login) and Figure 2.6 (`/etc/passwd`) — check first:** confirm no real names, personal accounts, hostnames from outside the lab, or other personal data are visible beyond the lab accounts documented in this repo.
- **All screenshots — general check:** browser tabs/bookmarks, Splunk usernames, file paths from the analyst's real machine, and any email addresses must be cropped or blurred. Lab IP addresses (10.10.10.x, 192.168.10.x) are fine to show — they are the documented lab design.
