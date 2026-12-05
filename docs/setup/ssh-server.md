# Setup — SSH server (Debian 13 target)

**Purpose:** Build the target: Debian 13 at 192.168.10.10 with OpenSSH, rsyslog (so `/var/log/auth.log` exists on Debian 13), and the lab test accounts used by the attack scenario.

## Steps

1. Configure static networking in `/etc/network/interfaces`:

```sh
sudo tee /etc/network/interfaces << 'EOF'
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

auto enp0s3
iface enp0s3 inet static
    address 192.168.10.10/24
    gateway 192.168.10.1
    dns-nameservers 8.8.8.8 1.1.1.1
EOF
sudo systemctl restart networking
```

2. Install OpenSSH and `rsyslog` (required on Debian 13 so `/var/log/auth.log` is created alongside `systemd-journald`):

```sh
sudo apt-get update && sudo apt-get install -y openssh-server rsyslog
sudo systemctl enable --now rsyslog ssh
```

3. Create the lab test accounts. Use your own lab-only passwords — never the ones from any earlier document, and never reuse a real password:

```sh
# itadmin: the brute-force target of the attack scenario.
# Granted unrestricted sudo ON PURPOSE for this lab, to demonstrate
# that a weak credential + (ALL:ALL) sudo = full compromise.
sudo adduser --disabled-password --gecos "" itadmin
echo "itadmin:<LAB_PASSWORD_ITADMIN>" | sudo chpasswd
sudo usermod -aG sudo itadmin
# Confirm the grant (expected in this lab, a finding anywhere else):
sudo -l -U itadmin   # expected: (ALL : ALL) ALL

# victim: second lab account used in earlier validation runs.
sudo adduser --disabled-password --gecos "" victim
echo "victim:<LAB_PASSWORD_VICTIM>" | sudo chpasswd
```

> The weak `itadmin` password is a deliberate lab weakness — it is the root cause the whole scenario demonstrates. Choose a short, wordlist-friendly **lab-only** value so Hydra can recover it, and record it only in your local password manager, not in this repo.

## Verify

- [ ] `ip a` shows `192.168.10.10/24`; `ping 192.168.10.1` (gateway) succeeds.
- [ ] `systemctl status ssh rsyslog` — both active.
- [ ] `tail -f /var/log/auth.log` shows a line when you log in by SSH from the Analyst PC.
- [ ] `sudo -l -U itadmin` prints `(ALL : ALL) ALL` (expected for this lab only).
- [ ] From the Analyst PC: `ssh itadmin@192.168.10.10` logs in with `<LAB_PASSWORD_ITADMIN>`.
