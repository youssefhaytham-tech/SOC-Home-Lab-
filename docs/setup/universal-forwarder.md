# Setup — Splunk Universal Forwarder (SSH server → Splunk)

**Purpose:** Ship the SSH server's `/var/log/auth.log` (and, after [auditd.md](auditd.md), `/var/log/audit/audit.log`) to Splunk on TCP 9997. The classic failure here is silent: the forwarder connects but cannot *read* the logs — step 2 prevents that.

## Steps

1. Install the Universal Forwarder `.deb` and start it (set its local admin password when prompted — `<SPLUNK_ADMIN_PASSWORD>`, never committed):

```sh
sudo dpkg -i splunkforwarder-*-linux-amd64.deb
sudo /opt/splunkforwarder/bin/splunk start --accept-license
```

2. Grant the service account `splunkfwd` read access to `adm`-owned logs (`/var/log/auth.log` is mode `640 root:adm`):

```sh
sudo usermod -aG adm splunkfwd
```

3. Configure the forward server and monitor `auth.log`:

```sh
sudo /opt/splunkforwarder/bin/splunk add forward-server 192.168.10.20:9997 -auth analyst:<SPLUNK_ADMIN_PASSWORD>
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/auth.log -sourcetype linux_secure -index main -auth analyst:<SPLUNK_ADMIN_PASSWORD>
sudo /opt/splunkforwarder/bin/splunk restart
sudo /opt/splunkforwarder/bin/splunk list forward-server
# Expected: Active forwards: 192.168.10.20:9997
```

(Use the forwarder admin username you created at first start if it is not `analyst`.)

## Verify

- [ ] `splunk list forward-server` shows `192.168.10.20:9997` as active.
- [ ] Generate an event: attempt one SSH login to the SSH server (a deliberate failure is fine).
- [ ] In Splunk Web, `index=main sourcetype=linux_secure "Failed password"` (or `"Accepted password"`) returns your event within a minute.
- [ ] If the forwarder is connected but zero events arrive, see [../troubleshooting.md](../troubleshooting.md) #4 (permissions) before changing anything else.
