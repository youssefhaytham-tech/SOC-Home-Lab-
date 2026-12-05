# Playbook 3 — Unauthorized / unexpected privilege escalation

Final report, Chapter 5, Playbook 3. Detection detail: [../../detections/02-sudo-not-in-sudoers.md](../../detections/02-sudo-not-in-sudoers.md) — read it first: the report's query for this playbook is **not** the legacy "NOT in sudoers" query.

## Trigger

An auditd sudo-usage event immediately following a brute-force success, or any `sudo -l` / sudo command from an account not expected to hold admin rights. **A sudoers grant of `(ALL:ALL)` on an SSH-exposed account is treated as a standing trigger.**

## Detection query (report Chapter 5)

```spl
index=main sourcetype=linux_secure "sudo" "COMMAND="
| table _time host _raw
```

The `sudo -l` evidence is report Figure 2.5; file changes are covered by [Playbook 4](playbook-4-sensitive-file-tampering.md).

Note: the "user NOT in sudoers" alert correctly does **not** fire for an account like `itadmin` that holds an `(ALL:ALL)` grant — authorised-by-policy escalation is exactly the gap this playbook exists to catch.

## Response

1. Verify whether the sudo grant is intentional; if not, remove it immediately.
2. Audit `/etc/sudoers` and `/etc/sudoers.d/` for further changes.
3. Treat the session as fully compromised (continue with [../incident-response.md](../incident-response.md)).

## KPI

Number of SSH-exposed accounts with unrestricted `(ALL:ALL)` sudo rights (target: zero).
