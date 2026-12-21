# 01 – Base OS & Hardening (SFT-01)

**Goal:** Turn an old laptop into an always-on, headless Linux server with a small attack surface.

## Why this hardware

The laptop (Intel i3-7020U, 12 GB RAM, 128 GB SSD) was sitting unused. It uses little power, has a built-in battery for short power cuts, and is enough for a set of lightweight containers. Heavier workloads like the SIEM will go on the 32 GB workstation.

## Install

- **OS:** Debian 13, minimal install. No desktop environment, only the *SSH server* and *standard system utilities* tasks.
- **Hostname:** `SFT-01`
- **Accounts:** The root account is **locked**. Day-to-day admin is done through an unprivileged user with `sudo`.
- **Network:** Wired Ethernet (`enp1s0`) on the home LAN, with an address from DHCP. A DHCP reservation is on the to-do list. The Wi-Fi NIC is not used.

## SSH hardening

I generated a key pair on the admin workstation, copied the public key to the server, confirmed key login worked, and only then disabled passwords. That order avoids locking myself out.

```bash
# On the workstation
ssh-keygen -t ed25519 -C "workstation-admin"
ssh-copy-id admin@SFT-01   # done once, before disabling passwords
```

Server-side settings are in a drop-in file, so the distro's default `sshd_config` stays untouched:
[`configs/ssh/10-hardening.conf`](../configs/ssh/10-hardening.conf)

```bash
sudo cp 10-hardening.conf /etc/ssh/sshd_config.d/
sudo sshd -t && sudo systemctl reload ssh   # validate before reload
```

**Check:**

```bash
ssh -o PubkeyAuthentication=no admin@SFT-01
# → Permission denied (publickey).   ✅ password login refused
```

## Lid & power behavior

Because it's a laptop running headless, closing the lid must not suspend it:

```bash
# /etc/systemd/logind.conf
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
```

**Known limitation:** The BIOS has no *Power on after AC loss* option. If a power cut lasts longer than the battery, someone has to press the power button by hand. The battery covers the short cuts and inverter switch-overs that are common at home.

## Result

- Headless Debian 13 server, reachable only over SSH with keys
- Root locked, no password authentication
- Survives lid close and reboots
