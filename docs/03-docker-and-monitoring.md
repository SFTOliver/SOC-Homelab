# 03 – Docker & Availability Monitoring (Uptime Kuma)

**Goal:** Run services as reproducible containers, and know right away when something in the lab or the internet link goes down.

## Docker

Docker Engine and the Compose plugin are installed from Docker's official Debian repository. Each group of services lives in its own folder under [`stacks/`](../stacks), with a `compose.yml`, plus a git-ignored `.env` file when it needs secrets.

Daemon config: [`configs/docker/daemon.json`](../configs/docker/daemon.json)
- Explicit upstream DNS for containers (see [troubleshooting log](troubleshooting-log.md))
- Log rotation, so container logs can't fill the 128 GB SSD

## Uptime Kuma

Stack: [`stacks/monitoring/compose.yml`](../stacks/monitoring/compose.yml)

```bash
cd stacks/monitoring
docker compose up -d
# UI on http://<SFT-01>:3001 (reached over Tailscale)
```

### Monitors

| Monitor | Type | What it tells me |
|---|---|---|
| Cloudflare DNS `1.1.1.1` | Ping | Is the internet link up? |
| Home router | Ping | Is the LAN / ISP equipment up? |
| `google.com` | HTTP(s) | Do DNS and HTTPS work end to end? |
| AdGuard Home | HTTP / DNS | Is the lab's DNS filter answering? |

Comparing them helps narrow a problem down. If the router answers but `1.1.1.1` doesn't, the ISP link is down. If `1.1.1.1` answers but `google.com` fails, it's a DNS problem. That's the same first-pass triage a SOC or NOC analyst does when an alert fires.

## Resilience test

I rebooted the host on purpose and checked that:

1. The Docker service starts on boot (`systemctl is-enabled docker` → `enabled`)
2. Every container comes back by itself (`restart: unless-stopped`)
3. Uptime Kuma shows the gap and the recovery in its history

✅ Passed. The lab recovers with no manual steps after a reboot.
