# Detection 05 — Potential account compromise (failure-to-success correlation)

**Purpose:** The compromise signal: the same source and user shows a burst of failures **and** at least one success. This correlation — not any single event — is the core investigation technique of the project (report §3.5, Figure 3.1) and the verdict logic behind dashboard Panel 1.

**Data source:** SSH server `/var/log/auth.log` via Universal Forwarder, sourcetype `linux_secure`, index `main`.

**Query (legacy §10.2, Query 5):**

```spl
index=main ("Failed password" OR "Accepted password")
| rex "(?<status>Failed|Accepted) password for (?<user>\S+) from (?<src_ip>\S+)"
| stats count(eval(status="Failed")) as failures, count(eval(status="Accepted")) as successes by src_ip, user
| where failures >= 3 AND successes >= 1
```

**Test:** Complete the brute-force stage of [../docs/attack-scenario.md](../docs/attack-scenario.md) so Hydra both fails and succeeds against `itadmin` from 10.10.10.10, then re-run the query — one row with failures ≥ 3 and successes ≥ 1.

**Limitations:**

- **Ordering:** Hydra tries passwords in parallel, so an `Accepted` event can be logged slightly *before* the `Failed` events around it. This aggregated query still correlates them over the window, but the dashboard's Panel 1 verdict (which counts only failures logged *before* a success) can mark such a login **Normal** — a known limitation, documented in [../dashboards/README.md](../dashboards/README.md).
- A legitimate user who mistypes several times and then succeeds from their usual address matches the same shape; source address and account context decide whether it is a compromise.
- Window-sensitive: failures and success split across the search-window boundary will not correlate.
