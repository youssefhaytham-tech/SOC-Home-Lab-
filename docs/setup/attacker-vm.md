# Setup — Attacker VM

**Purpose:** The threat-actor machine: Debian at 10.10.10.10 on ATTACK-LAN only, with Nmap and Hydra and a small controlled wordlist. It can reach exactly one thing — TCP 22 on the SSH server (FW-02).

> ⚠️ **Lab safety:** these tools and the wordlist are for this isolated lab only. Never run them against any system you do not own or have explicit written permission to test.

## Steps

1. Configure static IP `10.10.10.10/24` (gateway `10.10.10.1`) in `/etc/network/interfaces`, same pattern as the [SSH server](ssh-server.md), and attach the VM to the ATTACK-LAN Internal Network only.
2. Install offensive tooling (`nmap`, `hydra`, `netcat-traditional`) during a temporary internet allowance (temporary NAT adapter), then remove that adapter:

```sh
sudo apt-get update && sudo apt-get install -y nmap hydra netcat-traditional
```

3. Create the controlled dictionary `passwords.txt`. It **must** contain your lab `itadmin` password (`<LAB_PASSWORD_ITADMIN>`) or Hydra cannot succeed; the rest are decoys:

```text
admin123
password
<LAB_PASSWORD_VICTIM>
124326
<LAB_PASSWORD_ITADMIN>
1234
```

Keep the real wordlist file out of git — `*password*` is in [../../.gitignore](../../.gitignore).

## Verify

- [ ] `ip a` shows `10.10.10.10/24` and no SOC-LAN address.
- [ ] `nmap -Pn -p 22 192.168.10.10` reports `22/tcp open ssh`; a wider scan of 192.168.10.0/24 shows everything else filtered/blocked.
- [ ] `ping 192.168.10.20` (Splunk) and the OPNsense WebGUI are unreachable.
- [ ] `hydra -h` and `nmap --version` run.
- [ ] You are ready for [../attack-scenario.md](../attack-scenario.md).
