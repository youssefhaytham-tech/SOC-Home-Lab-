# Detection 02 — Sudo not in sudoers / unexpected sudo use

**Purpose:** Catch privilege-escalation attempts in two different shapes: (a) an account that is **not** in sudoers trying to use sudo, and (b) — the report's Playbook 3 approach — **any** sudo usage following a compromise, including from accounts that legitimately hold sudo.

**Data source:** SSH server `/var/log/auth.log` via Universal Forwarder, sourcetype `linux_secure`, index `main`.

> ⚠️ **Two different queries exist — do not conflate them.** The legacy documentation's Query 2 and the final report's Playbook 3 query answer different questions.

**Query A — legacy §10.2, Query 2 ("NOT in sudoers"):**

```spl
index=main "NOT in sudoers"
| rex "sudo:\s+(?<user>\S+)\s+: user NOT in sudoers ; TTY=(?<tty>\S+) ; PWD=(?<pwd>\S+) ; USER=(?<target_user>\S+) ; COMMAND=(?<attempted_command>.*)"
| table _time, host, user, target_user, attempted_command, pwd
```

**Query B — report Chapter 5, Playbook 3 (all sudo commands):**

```spl
index=main sourcetype=linux_secure "sudo" "COMMAND="
| table _time host _raw
```

**Test:** As a non-sudo lab account, run `sudo -l` / `sudo cat /etc/shadow` — Query A returns the `user NOT in sudoers` row. As `itadmin`, run `sudo -l` — Query A returns nothing (correctly), Query B returns the sudo session rows.

**Limitations:**

- Query A **correctly does not fire for `itadmin`**: that account holds an `(ALL:ALL)` grant, so its escalation is *authorised by policy* even though it is the attack. That is why the final report treats an `(ALL:ALL)` grant on an SSH-exposed account as a standing trigger in itself (Playbook 3 KPI: number of such accounts, target zero).
- Query B is high-volume during legitimate administration; it is a correlation/hunting query, not a standalone alert.
- A wrong sudo **password** (account is in sudoers, password mistyped) is a third shape — it appears on the dashboard's Sudo Violations panel, not in Query A.
