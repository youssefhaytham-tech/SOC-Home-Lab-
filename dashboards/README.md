# SOC dashboard

The project dashboard is called **"SOC Operations Center"** in the final report (Chapter 3.6). The XML in this folder carries the label **"SOC Threat Monitoring & Incident Response"** — see the naming TODO below.

| File | What it is |
|---|---|
| [soc-dashboard.xml](soc-dashboard.xml) | Splunk Classic dashboard XML, extracted **exactly** from §11.2 of the previous repo documentation (`ENTERPRISE_SOC_LAB_MASTER_DOCUMENTATION.md`) |

> **TODO — version:** `SOC_Dashboard_v2.xml` was not supplied for this update. This XML is the version embedded in the old documentation; its panel set and names may differ from v2 and from the dashboard described in report §3.6. Replace this file with v2 when available and re-check the mapping table below.

## How to import into Splunk

Classic XML route (matches this file):

1. Splunk Web → **Dashboards** → **Create New Dashboard** → choose **Classic** → **Create**.
2. Open the dashboard → **Edit** → **Source** (the `</>` / "Edit Source" view).
3. Delete the skeleton XML, paste the full contents of [soc-dashboard.xml](soc-dashboard.xml), and **Save**.
   - Keep every SPL query inside its `<![CDATA[ ... ]]>` block — named regex groups like `(?<alert_details>...)` contain angle brackets and break the XML parser otherwise (see [../docs/troubleshooting.md](../docs/troubleshooting.md) #8).
4. Alternatively, copy the file into an app as `local/data/ui/views/soc_threat_monitoring.xml` and restart Splunk / reload the app.

Dashboard Studio dashboards use JSON, not this XML — do not paste this file into a Studio source editor.

## Time-range note

Every number on this dashboard is a total **for the selected time range**. A raw Splunk search over a short window and this dashboard over a full day describe the same incident at different windows and aggregation levels, and their totals legitimately differ. Always state the window behind any count you quote (report §3.5/§3.6 lesson).

## How to read it (report §3.6)

Read top-down: KPI tiles for triage, then the panels for verdicts and evidence. The analysis in the report covers the **`itadmin` test only**; dashboard totals also include activity from another test account, which is outside that analysis.

### The 5 KPI tiles

| KPI tile | How to read it | What it counts |
|---|---|---|
| Suspicious Logins | The headline tile: any value above zero means a login succeeded after a burst of failures and needs investigation | Logins verdicted SUSPICIOUS by the failed-then-accepted rule (Panel 1) |
| Failed SSH Logins | Background context: a rising count on its own is an attack in progress, not yet a compromise | All failed SSH authentications in the dashboard window |
| Sensitive File Events | Post-compromise activity: reads/writes against the files an attacker needs for credentials or persistence | Deduplicated `shadow_access` / `sudoers_tampering` file events (Panel 2) |
| Sudo Violations | Failed privilege attempts: someone is trying to use sudo without the right password | Sudo attempts rejected on a wrong sudo password (Panel 3) |
| Network IDS Alerts | Network-side volume; **currently includes unrelated DNS traffic** because the custom Suricata rule is too broad | All Suricata SOC-signature alerts in the dashboard window |

### Panel 1 — SSH Logins: Normal vs Suspicious

Every visible login is from 10.10.10.10, by password. A login is marked **SUSPICIOUS** when at least the threshold number of failures preceded it within 10 minutes, and **Normal** otherwise. (Playbook 1's default threshold is ≥ 3 failures — see [../docs/playbooks/playbook-1-ssh-brute-force.md](../docs/playbooks/playbook-1-ssh-brute-force.md). TODO: confirm the exact threshold encoded in the v2 dashboard when it is supplied.)

> **Known limitation:** only failures logged *before* the success are counted. Hydra tries passwords in parallel, so a success can be logged slightly before the failures around it (e.g. the 06:40 cluster) and then shows as **Normal**. A Normal verdict is not proof a login was benign — check the raw auth search in [../detections/05-failed-then-accepted-compromise.md](../detections/05-failed-then-accepted-compromise.md).

### Panel 2 — Sensitive File Access

One row per sensitive-file event:

- **Blocked** = permission denied — the command ran **without sudo** and Linux denied it.
- **SUCCEEDED** = allowed — here, explained by running it **with sudo** under the `(ALL:ALL)` grant, including a successful read of `/etc/shadow`.

"Blocked" does not mean the firewall blocked anything; it is a host permission result.

### Panel 3 — Sudo Violations

Sudo attempts rejected because of a **wrong sudo password**. In the demonstration, the `itadmin` rows include a wrong-password attempt to read the shadow file (with a mistyped path, `/etc/sadow`, preserved from the live session).

### Discovery Commands by User

Aggregates the auditd `discovery_cmds` events per user (`uname`, `id`, `whoami`, `hostname`). Discovery commands are benign in isolation — their value is context: which account ran them, and how soon after a brute force. See [../detections/01-discovery-commands.md](../detections/01-discovery-commands.md).

### Recent IDS Alerts

Live Suricata alerts under the custom SOC signature. At the end of the demonstration session this panel still showed the signature firing on **DNS traffic to 1.1.1.1 and 8.8.8.8 (port 53)** — false positives that confirm the rule needs narrowing to TCP/22 with a threshold. See [../detections/suricata-rule-notes.md](../detections/suricata-rule-notes.md).

## Mapping: this XML's 8 panels → report §3.6

| # | Panel title in [soc-dashboard.xml](soc-dashboard.xml) | Report §3.6 equivalent | Notes |
|---|---|---|---|
| 1 | Suricata Network IDS Alerts | KPI tile: Network IDS Alerts | Single-value count |
| 2 | Failed SSH Logins (Brute Force) | KPI tile: Failed SSH Logins | Single-value count |
| 3 | Compromised Logins (Breaches) | KPI tile: Suspicious Logins / Panel 1 verdicts | Naming differs — TODO reconcile with v2 |
| 4 | Unauthorized Sudo Attempts | — (no direct §3.6 equivalent) | Queries `"NOT in sudoers"`; note `itadmin` *is* in sudoers, so this correctly does not fire for the main test account |
| 5 | Blocked File Tampering (FIM) | Panel 2: Sensitive File Access | XML panel counts `success=no` only; §3.6 Panel 2 shows Blocked **and** SUCCEEDED rows — naming/scope differs, TODO reconcile with v2 |
| 6 | Authentication Activity Timeline (Attacks vs Successes) | Supports Panel 1 | Timechart of Failed vs Accepted |
| 7 | Live Suricata Network Intrusion Alerts (OPNsense NIDS) | Recent IDS Alerts | Expect DNS false positives |
| 8 | Endpoint Post-Exploitation & Privilege Escalation Feed | Panel 3 + Discovery Commands by User (combined) | XML merges what §3.6 presents as separate panels — TODO reconcile with v2 |

The KPI tiles for Sensitive File Events and Sudo Violations in §3.6 have no separate single-value panel in this XML version; they are represented through panels 5 and 8. **All naming differences above are TODO pending `SOC_Dashboard_v2.xml`.**
