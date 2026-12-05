# Detection 04 — SSH brute force

**Purpose:** Detect password guessing against SSH: repeated `Failed password` events grouped by source IP and user, at or above a threshold. This is the detection behind Playbook 1 and the report's "SSH Brute Force Detected" alert.

**Data source:** SSH server `/var/log/auth.log` via Universal Forwarder, sourcetype `linux_secure`, index `main`.

**Query (legacy §10.2, Query 4 — identical to report Chapter 5, Playbook 1):**

```spl
index=main "Failed password"
| rex "for (?<user>\S+) from (?<src_ip>\S+)"
| stats count by src_ip, user
| where count >= 3
```

**Trigger (Playbook 1):** ≥ 3 failed logins, same source IP and user, within the lookback window; on the dashboard, a successful login preceded by ≥ 3 failures within 10 minutes is marked SUSPICIOUS.

**Test:** From the attacker VM, run the brute-force stage of [../docs/attack-scenario.md](../docs/attack-scenario.md):

```sh
hydra -l itadmin -P passwords.txt ssh://192.168.10.10
```

(placeholder password in the wordlist: `<LAB_PASSWORD_ITADMIN>` — lab only). Then re-run the query: one row, `src_ip=10.10.10.10`, `user=itadmin`, count above threshold.

**Limitations:**

- Failures alone prove an attack *in progress*, not a compromise — pair with [05-failed-then-accepted-compromise.md](05-failed-then-accepted-compromise.md).
- The threshold is a count over the search window; a slow, low-rate guess under the threshold/window will not fire.
- Does not detect key-based attacks or a single login with a leaked correct password (no failures to count).
