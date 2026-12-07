# 02 – Remote Access with Tailscale

**Goal:** Manage the lab from anywhere without opening a single port on the home router.

## Design

| Option | Exposure | Why I chose / didn't |
|---|---|---|
| Port-forward SSH (22) on the router | Public SSH, constant brute-force traffic | ❌ Puts the server on the internet |
| Self-hosted WireGuard / OpenVPN | One public UDP port | ⚠️ Works, but still needs a forward, and dynamic IP handling on a residential fiber line |
| **Tailscale** (WireGuard mesh) | **None.** Connections go out from each node, with NAT traversal | ✅ No inbound ports; devices authenticate through an identity provider |

## Setup

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

The Windows workstation runs the Tailscale client too. SSH from the workstation goes to the server's Tailscale name or address, so it works the same at home or away.

```bash
ssh oliver@sft-01   # resolved via Tailscale MagicDNS
```

## Security notes

- SSH is still key-only (see [01](01-base-os-hardening.md)). Tailscale is an extra layer on top, not a replacement for host hardening. That's defense in depth.
- Nodes are tied to my account, and new devices have to be authorized.
- **Planned:** Tailscale ACLs, so only the admin workstation can reach SSH on the server and other tailnet devices can reach only the web UIs.

## Lesson learned

Turning on MagicDNS on the host broke DNS **inside Docker containers**. Root cause and fix are in the [troubleshooting log](troubleshooting-log.md#1-containers-cant-resolve-domain-names-after-enabling-tailscale).
