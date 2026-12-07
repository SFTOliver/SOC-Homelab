# 04 – DNS Filtering & Logging (AdGuard Home)

**Goal:** Every DNS query on the network goes through one place I control, so I can **block** known-bad domains and **see** what each device is trying to reach.

## Why DNS matters for a SOC

Almost every attack makes DNS lookups: phishing links, malware calling home to its command-and-control server, data being sneaked out inside DNS queries. A central DNS resolver gives:

- **Prevention:** block ad, tracking, malware and phishing domains before a connection is made
- **Visibility:** a per-device log of every domain looked up, which is a strong source for threat hunting
- **Detection:** odd patterns stand out, like random-looking domains, a burst of failed lookups, or a device querying at 3 a.m.

## Deployment

Stack: [`stacks/dns/compose.yml`](../stacks/dns/compose.yml)

```bash
cd stacks/dns
docker compose up -d
# first-run wizard on :3000, then admin UI on :8080
```

Port 53 has to be free on the host before this starts (`sudo ss -lntup | grep :53`).

## What to look at in the query log

| Pattern | Possible meaning |
|---|---|
| Lots of random-looking subdomains of one domain | DNS tunneling / data exfiltration |
| Many failed (NXDOMAIN) lookups for random-looking names | Malware using a domain-generation algorithm (DGA) |
| Regular lookups of the same rare domain at fixed intervals | Malware checking in with its controller (beaconing) |
| A device suddenly querying a new country's TLDs | Possible compromise, or a new app worth checking |

## Next steps

- [ ] Point the router's DHCP DNS setting (or each device) at SFT-01, so the whole network is covered
- [ ] Give SFT-01 a DHCP reservation, so the DNS server's address never changes
- [ ] Add a monitor for AdGuard in Uptime Kuma
- [ ] **Phase 3:** Send AdGuard query logs to Wazuh, so DNS events can be correlated with host events
