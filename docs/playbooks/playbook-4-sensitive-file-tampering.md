# Playbook 4 — Sensitive file access / tampering (FIM)

Final report, Chapter 5, Playbook 4. Detection detail: [../../detections/03-sensitive-file-access.md](../../detections/03-sensitive-file-access.md). The report's analysis covers the `itadmin` test only.

## Trigger

auditd key `shadow_access` or `sudoers_tampering` — any read of `/etc/shadow` or write to `/etc/sudoers.d/` outside a known maintenance window; on the dashboard, any Panel 2 row with result **SUCCEEDED** (= allowed, i.e. run with sudo; **Blocked** = permission denied, run without sudo).

## Detection query

```spl
index=main (key="sudoers_tampering" OR key="shadow_access")
| table _time host comm exe key success
| sort -_time
```

Evidenced by report Figure 3.3 and by the deduplicated view in dashboard Panel 2.

## Response

1. Treat as full host compromise.
2. Rotate **every** credential hash exposed in `/etc/shadow` — not just the compromised account's.
3. Remove any file added to `/etc/sudoers.d/` (in this run: `soc-backdoor-simulation` and `good` — both labelled simulation files containing no sudoers rules).
4. Restore `/etc/sudoers` from a known-good backup.
5. Rebuild the host if tampering is confirmed.

## KPI

Time from the `shadow_access` event to credential rotation of all affected accounts.
