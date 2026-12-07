# Troubleshooting Log

Real problems I ran into while building the lab, written up like short incident tickets: **symptom → investigation → root cause → fix → verification.**

---

## 1. Containers can't resolve domain names after enabling Tailscale

**Symptom:** After installing Tailscale with MagicDNS on SFT-01, Uptime Kuma's HTTP monitor started failing, and lookups from inside containers timed out. Lookups on the host itself still worked.

**Investigation:**

```bash
# On the host – works
dig google.com

# Inside a container – fails
docker exec -it uptime-kuma getent hosts google.com

# What resolver do containers inherit?
cat /etc/resolv.conf
# → nameserver 100.100.100.100   (Tailscale MagicDNS)
```

**Root cause:** Tailscale rewrote the host's `/etc/resolv.conf` to point at MagicDNS (`100.100.100.100`). Docker copies the host's resolver settings into containers, but that address only answers on the host's Tailscale interface. Traffic coming from the container network can't use it, so every lookup timed out.

**Fix:** Give Docker its own upstream resolvers in [`/etc/docker/daemon.json`](../configs/docker/daemon.json):

```json
{ "dns": ["1.1.1.1", "9.9.9.9"] }
```

```bash
sudo systemctl restart docker
```

**Verification:** Name lookups inside the container work again, and Uptime Kuma's HTTP monitor is back to green. ✅

**Takeaway:** A VPN client changing the host's DNS can quietly break dependent services. After adding any network component, check name resolution from **every** layer: host, container, and client.

---

## 2. Risk: server can't power itself back on after a long outage

**Context:** Power cuts and inverter switch-overs happen at home, and the server is meant to run 24/7.

**Investigation:** I checked the BIOS (InsydeH2O) for a *Restore on AC power loss* / *Power on after AC loss* setting.

**Finding:** This laptop's BIOS doesn't have that option. If an outage outlasts the battery, the server stays off until someone presses the power button.

**Mitigation:**
- The built-in battery covers the short cuts and inverter switch-overs that are common at home
- Every service has `restart: unless-stopped`, and Docker is enabled at boot, so **once the machine is on**, recovery needs no manual steps (verified by a reboot test)
- Uptime Kuma history shows exactly when the outage happened and how long it lasted

**Status:** Accepted risk, with the mitigations above.
