# Troubleshooting

Real problems hit while building this lab, and their verified fixes. Issues 1–9 are from the legacy documentation; issue 10 was added for this repository update.

| # | Problem | Symptom | Root cause | Fix |
|---|---|---|---|---|
| 1 | OPNsense boot loop | VM boots straight back into the installer after reboot | VirtualBox optical drive boots the ISO before the hard disk | Power off → Settings → Storage → eject/remove the OPNsense ISO |
| 2 | Inverted OPNsense NICs | WebGUI unreachable at 192.168.10.1; WAN has no NAT IP | OPNsense re-enumerated virtual NICs out of VirtualBox order | Explicitly map em0 → WAN, em1 → LAN (192.168.10.1), em2 → OPT1 (10.10.10.1) |
| 3 | Missing `/var/log/auth.log` on Debian 13 | Forwarder cannot locate `auth.log` | Debian 12/13 uses `systemd-journald` without `rsyslog` by default | `sudo apt install -y rsyslog && sudo systemctl enable --now rsyslog` |
| 4 | Forwarder silent permission denied | Forwarder connected, but 0 auth events reach Splunk | `/var/log/auth.log` is `640 root:adm`; `splunkfwd` lacks read permission | `sudo usermod -aG adm splunkfwd` and restart the Universal Forwarder |
| 5 | OPNsense rule-ordering drop | Nmap reports port 22 `filtered` despite the pass rule | Broad block rule sat above the TCP/22 pass rule | Move `ATK to SSH-SERVER tcp22` (FW-02) above the SOC-LAN block (FW-05) in the ATTACKLAN list |
| 6 | Suricata rules loaded = 0 | Log reports `1 rule files specified, but no rules were loaded!` | Downloading ET Open rules does not automatically enable them | Create an Alert **Policy** (or enable individual rules) and restart Suricata |
| 7 | OPNsense remote syslog sends 0 events | Splunk UDP/1514 listener receives zero firewall/IDS logs | Leaving **Levels** or **Facilities** at "Nothing selected" drops all logs | Select **All** Levels, **All** Facilities, leave Applications **EMPTY**, enable syslog in Suricata advanced settings |
| 8 | Dashboard XML parse error | `unexpected closing tag` when saving dashboard XML | Named regex groups `(?<alert_details>...)` contain angle brackets | Wrap every SPL search query inside `<![CDATA[ ... ]]>` tags |
| 9 | Splunk notification bell confusion | Bell icon shows no SSH attack popups | The top-bar bell is only for Splunk administrative system messages | Monitor **Activity → Triggered Alerts** and the auto-refreshing SOC dashboard panels |
| 10 | Splunk reads `dev=08:01` in audit PATH lines as a timestamp | auditd events get a wrong `_time` (events appear at a bogus time / out of order) | Splunk's default timestamp extraction scans the raw event for time-like strings and can pick up `dev=08:01` — the major:minor **device numbers** in auditd `PATH` records — as the event time | **Use the audit record's own time instead** (see below) |

## Issue 10 in detail — the `dev=08:01` timestamp problem

An auditd `PATH` record looks like:

```text
type=PATH msg=audit(1733...): item=0 name="/etc/shadow" inode=... dev=08:01 mode=0100600 ...
```

`dev=08:01` is not a time — it is the device major:minor of the filesystem object. But `08:01` *looks* like `HH:MM`, and Splunk's default timestamp recognition can extract it as `_time`, which scrambles timelines and dashboard panels built on audit events.

**Fix used in this project: our dashboard uses the audit record time instead** — i.e. event time comes from the audit record itself (the `msg=audit(<epoch>...)` header of the audit event), not from anything inside the `PATH` record. When you build or modify searches over `sourcetype=linux_audit`, keep that principle: never let a field inside a `PATH` record supply the event time.

> **TODO — unverified implementation detail:** the exact `props.conf` stanza used to pin timestamp extraction for `linux_audit` was not recorded in the final report or the old repo. The candidate below is a **standard, unverified** pattern — confirm it against the deployed Splunk configuration before relying on it:
>
> ```ini
> # UNVERIFIED CANDIDATE — check on the Splunk server / forwarder first
> [linux_audit]
> TIME_PREFIX = msg=audit\(
> TIME_FORMAT = %s%3N
> MAX_TIMESTAMP_LOOKAHEAD = 20
> ```
>
> Verify by comparing `_time` in Splunk against `ausearch -k shadow_access` output on the SSH server for the same event: they must agree, and no event should be timestamped from its `dev=` value.
