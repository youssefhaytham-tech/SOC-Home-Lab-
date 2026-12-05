# Setup — auditd on the SSH server

**Purpose:** Kernel-level host auditing with keyed rules, so a Splunk search on a key (`discovery_cmds`, `shadow_access`, `sudoers_tampering`) reconstructs a whole attack stage. Full rule reference and the `access_denied` TODO: [../../detections/auditd-rules.md](../../detections/auditd-rules.md).

## Steps

1. Install `auditd` and adjust log permissions for `adm` group visibility (so the Splunk forwarder account can read the log):

```sh
sudo apt-get install -y auditd
sudo sed -i 's/^log_group = .*/log_group = adm/' /etc/audit/auditd.conf
sudo chmod 0750 /var/log/audit
sudo chmod 0640 /var/log/audit/audit.log 2>/dev/null || true
sudo systemctl restart auditd
```

2. Deploy `/etc/audit/rules.d/soc-detection.rules` and load via `augenrules`:

```sh
sudo tee /etc/audit/rules.d/soc-detection.rules << 'EOF'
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
EOF

sudo augenrules --load
sudo auditctl -l
```

3. Monitor `/var/log/audit/audit.log` in the Splunk Forwarder:

```sh
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/audit/audit.log -sourcetype linux_audit -index main -auth analyst:<SPLUNK_ADMIN_PASSWORD>
sudo /opt/splunkforwarder/bin/splunk restart
```

> **Timestamp warning:** auditd `PATH` records contain `dev=08:01` (major:minor device numbers), which Splunk's default timestamp extraction can misread as a time. This project's dashboard uses the audit record's own time instead — see [../troubleshooting.md](../troubleshooting.md) #10 before trusting event times.

## Verify

- [ ] `sudo auditctl -l` lists all 8 watches above with their keys.
- [ ] Run `whoami` and `sudo cat /etc/shadow` on the SSH server, then in Splunk: `index=main key="discovery_cmds"` and `index=main key="shadow_access"` each return fresh events.
- [ ] `ausearch -k sudoers_tampering` on the host returns records after touching a test file in `/etc/sudoers.d/`.
