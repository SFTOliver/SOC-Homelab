# SOC Home Lab

A self-hosted home lab that I'm building to practice the day-to-day work of a **Security Operations Center (SOC) analyst**: hardening hosts, centralizing visibility, monitoring availability, filtering and logging DNS, and (next) collecting and correlating security events in a SIEM.

Everything here runs on hardware I already own. I build it step by step and write each step up as I go, the way I would for a change ticket or a runbook at work.

> **Status:** Phase 2 in progress: base server, remote access, monitoring and DNS filtering are live. SIEM (Wazuh) is next.

---

## Architecture

```mermaid
flowchart LR
    internet((Internet))
    router[ISP fiber router<br/>NAT + DHCP]

    subgraph LAN[Home LAN]
        direction TB
        sft01["<b>SFT-01</b><br/>Debian 13 headless<br/>Docker host"]
        nitro["<b>Nitro 5</b><br/>Windows workstation<br/>admin + analyst box"]
        clients[Other home devices]
    end

    subgraph docker[Docker on SFT-01]
        kuma[Uptime Kuma<br/>availability monitoring]
        adguard[AdGuard Home<br/>DNS filtering + query logs]
    end

    tailnet{{Tailscale<br/>WireGuard mesh VPN}}

    internet --- router
    router --- sft01
    router --- nitro
    router --- clients
    sft01 --- docker
    clients -. DNS queries .-> adguard
    nitro <-. SSH, key-only .-> tailnet
    tailnet <-.-> sft01
```

No ports are forwarded on the router. All admin access goes over Tailscale, so nothing in the lab is reachable from the internet.

## Hardware

| Host | Role | Specs | OS |
|---|---|---|---|
| **SFT-01** (repurposed laptop) | 24/7 server, Docker host | Intel i3-7020U, 12 GB RAM, 128 GB SSD, wired Ethernet | Debian 13 (headless) |
| **Nitro 5** | Admin workstation, future SIEM/VM host | Intel i5-10300H, 32 GB RAM, RTX 3050 | Windows |
| Samsung S22 Ultra (spare) | Planned: extra node / mobile test device | 12 GB RAM | Android |

## What's running

| Service | Purpose | SOC skill it practices | Docs |
|---|---|---|---|
| Hardened Debian host | Minimal, headless base with least-privilege access | System hardening, attack-surface reduction | [01 – Base OS hardening](docs/01-base-os-hardening.md) |
| Tailscale | Zero-trust remote admin with no exposed ports | Secure remote access, network segmentation | [02 – Remote access](docs/02-remote-access-tailscale.md) |
| Docker + Compose | Reproducible service deployment | Infrastructure as code, change control | [03 – Docker & monitoring](docs/03-docker-and-monitoring.md) |
| Uptime Kuma | Availability checks and alerting | Monitoring, alert triage | [03 – Docker & monitoring](docs/03-docker-and-monitoring.md) |
| AdGuard Home | Network-wide DNS filtering and query logging | DNS visibility, threat hunting in DNS logs | [04 – DNS filtering](docs/04-dns-filtering-adguard.md) |

## Security decisions

- **SSH is key-only.** Password authentication and root login are disabled, and the root account is locked. Admin is done through a normal user with `sudo`.
- **No inbound exposure.** No router port forwards. Remote access only through Tailscale, which uses WireGuard and device-based authentication.
- **Pinned upstream DNS for containers.** The Docker daemon uses explicit resolvers, so containers don't depend on the host's VPN DNS. See the [troubleshooting log](docs/troubleshooting-log.md) for why.
- **Everything as config.** Services are defined in Compose files in this repo. Secrets live in local `.env` files that are git-ignored.
- **Resilience tested.** I verified that the host and all containers come back automatically after a reboot, because home power cuts do happen.

## Roadmap

- [x] **Phase 1 – Foundation:** Debian 13 headless, SSH hardening, Tailscale, Docker, Uptime Kuma
- [ ] **Phase 2 – Network visibility:** AdGuard Home *(done)*, static DHCP reservation for SFT-01, host firewall (`nftables`/`ufw`)
- [ ] **Phase 3 – SIEM:** Wazuh (manager + dashboard) with agents on SFT-01 and the Windows workstation; ship AdGuard query logs into it
- [ ] **Phase 4 – Detection:** CrowdSec or Suricata IDS; Sysmon on Windows; write and tune custom detection rules
- [ ] **Phase 5 – Attack & detect:** Run controlled attacks from a Kali VM (brute force, port scans, malicious DNS lookups), then investigate them in the SIEM and write incident reports
- [ ] **Phase 6 – Dashboards:** Grafana dashboards for security and health metrics

I'll write each phase up in `docs/` as I finish it.

## Skills demonstrated

- Linux system administration and hardening (Debian, OpenSSH, systemd)
- Secure remote access design (Tailscale / WireGuard, zero exposed ports)
- Containerization (Docker, Docker Compose)
- Monitoring and alerting (Uptime Kuma)
- DNS security and log analysis (AdGuard Home)
- Troubleshooting and root-cause analysis ([troubleshooting log](docs/troubleshooting-log.md))
- Technical documentation

## Repository layout

```
.
├── README.md
├── docs/                 # Step-by-step write-ups for each build phase
├── configs/              # Sanitized host configs (SSH, Docker daemon)
└── stacks/               # Docker Compose stacks, one folder per service group
```

## About me

I'm **Oliver de León**, a Cybersecurity Engineering student at UNICARIBE (Dominican Republic) working in IT support and aiming for SOC / blue-team roles.

- 🏆 1st place, Interuniversity CTF 2026 (13 universities), strongest in Cryptography
- 📜 Certified Multi-Cloud Red Team Analyst (MCRTA) · Google Cybersecurity Professional Certificate · Fortinet NSE 1 & 2 · Cisco Intro to Cybersecurity
- 🎯 Currently preparing for the Hack The Box CJCA

[LinkedIn](https://linkedin.com/in/olivergabrieldeleon) · [Hack The Box](https://profile.hackthebox.com/profile/019d4701-ecb7-712d-ba1c-2f9aa5c9a367)

---

*All configs in this repo are sanitized. Hostnames are real, but keys, tokens, tailnet names and internal addresses are removed or replaced with placeholders.*
