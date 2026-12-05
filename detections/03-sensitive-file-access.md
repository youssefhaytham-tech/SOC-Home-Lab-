# Detection 03 — Sensitive file access / FIM (shadow & sudoers)

**Purpose:** Evidence the credential-access and persistence stage: reads of `/etc/shadow` and any access to `/etc/sudoers` or `/etc/sudoers.d/`, tagged by auditd at collection time.

**Data source:** auditd via Universal Forwarder, sourcetype `linux_audit`, index `main`, keys `shadow_access` and `sudoers_tampering` (rules in [auditd-rules.md](auditd-rules.md)).

**Scope note:** the sensitive-file analysis in the final report covers the **`itadmin` test only**.

**Query (legacy §10.2, Query 3):**

```spl
index=main (key="sudoers_tampering" OR key="shadow_access")
| table _time, host, comm, exe, name, key, success
| sort - _time
```

**Playbook variant (report Chapter 5, Playbook 4)** — same logic, slightly different field list:

```spl
index=main (key="sudoers_tampering" OR key="shadow_access")
| table _time host comm exe key success
| sort -_time
```

**Test:** On the SSH server run, in order: `cat /etc/shadow` (expect a denied event), `sudo cat /etc/shadow` (expect allowed), `sudo touch /etc/sudoers.d/soc-backdoor-simulation` (expect a `sudoers_tampering` event). Re-run the query after forwarding.

**How to read the results:**

- **Blocked / `success=no`** = permission denied — the command ran **without sudo**.
- **SUCCEEDED / `success=yes`** = allowed — here, because it ran **with sudo** under the `(ALL:ALL)` grant.
- One sudo action generates **several** audit records (the sudo invocation, the `unix_chkpwd` password check, the file operation), so a raw event list always overstates the number of distinct actions. The dashboard deduplicates the same activity into file events — raw search for evidence, deduplicated panel for the overview.
- `sudo` and `unix_chkpwd` records also occur during normal sudo use; they are not evidence of an attack on their own — context (account, timing, source session) decides.

**Limitations:**

- File watches detect access to the watched paths only; copying a file to an unwatched name first, or reading via an unwatched tool path, may not fire the key.
- The persistence files created in the demonstration (`soc-backdoor-simulation`, `good`) contained **no sudoers rules** — they are labelled simulation artefacts, not working backdoors.
