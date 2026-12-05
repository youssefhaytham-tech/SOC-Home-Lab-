# auditd rules

Keyed audit rules on the SSH server (192.168.10.10). Keys are assigned at collection time, which is what makes one-key Splunk searches possible. Setup walkthrough: [../docs/setup/auditd.md](../docs/setup/auditd.md).

## Verified deployed rules

From `/etc/audit/rules.d/soc-detection.rules`, as documented in the legacy master documentation §6.6:

```sh
# File Integrity Monitoring (FIM)
-w /etc/sudoers -p rwa -k sudoers_tampering
-w /etc/sudoers.d/ -p rwa -k sudoers_tampering
-w /etc/shadow -p rwa -k shadow_access

# Discovery and Escalation Command Tracking
-w /usr/bin/whoami -p x -k discovery_cmds
-w /usr/bin/id -p x -k discovery_cmds
-w /usr/bin/uname -p x -k discovery_cmds
-w /usr/bin/hostname -p x -k discovery_cmds
-w /usr/bin/sudo -p x -k sudo_exec
```

| Key | Watches | Used by |
|---|---|---|
| `sudoers_tampering` | `/etc/sudoers`, `/etc/sudoers.d/` (rwa) | [03-sensitive-file-access.md](03-sensitive-file-access.md) |
| `shadow_access` | `/etc/shadow` (rwa) | [03-sensitive-file-access.md](03-sensitive-file-access.md) |
| `discovery_cmds` | exec of `whoami`, `id`, `uname`, `hostname` | [01-discovery-commands.md](01-discovery-commands.md) |
| `sudo_exec` | exec of `sudo` | supporting evidence for [02-sudo-not-in-sudoers.md](02-sudo-not-in-sudoers.md) |

## Install / load

```sh
sudo apt-get install -y auditd
sudo sed -i 's/^log_group = .*/log_group = adm/' /etc/audit/auditd.conf
sudo chmod 0750 /var/log/audit
sudo chmod 0640 /var/log/audit/audit.log 2>/dev/null || true
sudo systemctl restart auditd
# write the rules above to /etc/audit/rules.d/soc-detection.rules, then:
sudo augenrules --load
sudo auditctl -l
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/audit/audit.log -sourcetype linux_audit -index main -auth analyst:<SPLUNK_ADMIN_PASSWORD>
sudo /opt/splunkforwarder/bin/splunk restart
```

Verify with `auditctl -l` (all 8 watches listed) and by generating one event per key — see [../docs/setup/auditd.md](../docs/setup/auditd.md).

## TODO — `access_denied` rules (not in any source)

> **TODO — the exact deployed `access_denied` rules were not in the final report or the old repo.** No rule with key `access_denied` appears in any source document for this project. Verify on the SSH server with `auditctl -l` (and `cat /etc/audit/rules.d/soc-detection.rules`) and paste the exact deployed rules here. Until then, nothing in this repo should claim an `access_denied` detection exists.

For reference only, the standard candidate pattern for keying permission-denied syscalls is:

```sh
# UNVERIFIED CANDIDATE — not a deployed fact; check against `auditctl -l` first
-a always,exit -F arch=b64 -S open,openat -F exit=-EACCES -F exit=-EPERM -k access_denied
-a always,exit -F arch=b32 -S open,openat -F exit=-EACCES -F exit=-EPERM -k access_denied
```

If this candidate (or a variant) is confirmed deployed, document here: the exact rules, the Splunk search used against the key, a test that generates a denied access, and its false-positive behaviour (denied accesses are common in normal operation).
