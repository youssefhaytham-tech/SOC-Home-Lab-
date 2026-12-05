# Detection 01 — Post-compromise discovery commands

**Purpose:** Reconstruct the discovery stage from the host side. After a compromise, an attacker runs the standard enumeration set (`whoami`, `id`, `uname`, `hostname`). Because those binaries are watched by auditd under one key, a single search rebuilds the stage.

**Data source:** auditd `/var/log/audit/audit.log` via Universal Forwarder, sourcetype `linux_audit`, index `main`, key `discovery_cmds` (rules in [auditd-rules.md](auditd-rules.md)).

**Query (legacy §10.2, Query 1):**

```spl
index=main key="discovery_cmds"
| table _time, host, comm, exe, key, success
| dedup comm
```

**Playbook variant (report Chapter 5, Playbook 5)** — sorted, includes the user field, no dedup:

```spl
index=main key="discovery_cmds"
| table _time user host comm exe key success
| sort _time
```

**Test:** On the SSH server, run `whoami; id; uname -a; hostname`, wait for forwarding, and re-run the query — fresh rows appear with `success=yes`.

**Limitations:**

- The commands are benign in isolation — administrators run them daily. Detection value comes from context: which account ran them and how soon after a brute force.
- The legacy Query 1 does not show account or source IP, and results can include events from previous days — always bound the time range.
- `cat /etc/passwd` is **not** covered by the `discovery_cmds` watches (it is not one of the watched binaries); account discovery via `/etc/passwd` is visible in session evidence, not this key.
