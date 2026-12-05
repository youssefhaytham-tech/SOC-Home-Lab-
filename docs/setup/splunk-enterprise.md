# Setup — Splunk Enterprise (SIEM)

**Purpose:** Install the SIEM at 192.168.10.20: indexer/search head, receiving forwarder traffic on TCP 9997 and OPNsense syslog on UDP 1514, Web on :8000, all into index `main`.

## Steps

1. Assign static IP `192.168.10.20/24` (gateway `192.168.10.1`) in `/etc/network/interfaces`, same pattern as the [SSH server](ssh-server.md), then `sudo systemctl restart networking`.
2. Install Splunk Enterprise `.deb`, initialise, and enable systemd boot persistence:

```sh
sudo dpkg -i splunk-*-linux-amd64.deb
sudo /opt/splunk/bin/splunk start --accept-license
# Set the admin password when prompted — use <SPLUNK_ADMIN_PASSWORD>,
# stored in your password manager, never in this repo.
sudo /opt/splunk/bin/splunk enable boot-start -user splunk
sudo systemctl status splunk
```

3. In Splunk Web (`http://192.168.10.20:8000`):
   - **Forwarder receiving (TCP 9997):** Settings → Forwarding and Receiving → Configure receiving → New Receiving Port → `9997`.
   - **Syslog listener (UDP 1514):** Settings → Data Inputs → UDP → + Add new → Port `1514`, Sourcetype `syslog`, Index `main`.

## Verify

- [ ] `http://192.168.10.20:8000` loads from the Analyst PC (192.168.10.2) and you can log in.
- [ ] On the Splunk server: `ss -tlnp | grep 9997` and `ss -ulnp | grep 1514` both show listeners.
- [ ] Search `index=main | stats count by host` returns the Splunk host itself (internal logs) — proves indexing works before any forwarder is configured.
- [ ] After [universal-forwarder.md](universal-forwarder.md) and [suricata-syslog.md](suricata-syslog.md): the same search also shows `ssh-server` and `192.168.10.1`.
