# Pi-hole DNS Sinkhole — Network-Wide Ad & Threat Blocking

A Raspberry Pi 5 running Pi-hole as the lab's primary DNS, sinkholing ads, trackers, and known-malicious domains for every device on the network, with Cloudflare as a resilient secondary resolver.

> **Status:** Stable / in progress
> **Tools:** Raspberry Pi 5, Raspberry Pi OS, Pi-hole, DNS

> **Opsec note:** All configs here are sanitized. Real IPs, hostnames, and credentials are redacted or replaced with placeholders. Values in `<angle brackets>` are examples to replace locally.

---

## Contents

1. [Summary](#1-summary)
2. [Architecture](#2-architecture)
3. [Install](#3-install)
4. [Pointing the network at Pi-hole](#4-pointing-the-network-at-pi-hole)
5. [Blocklists](#5-blocklists)
6. [Verifying it works](#6-verifying-it-works)
7. [Key decisions](#7-key-decisions)
8. [Outcome & next steps](#8-outcome--next-steps)

---

## 1. Summary

**Objective:** Install and configure Pi-hole on a Raspberry Pi and make it the DNS for the whole lab network.

**What it does now:** The Pi-hole server and web interface are stable and reachable from the Windows client, with a blocklist loaded and active across devices.

**Security relevance:** DNS-level filtering blocks ads **and** known-malicious domains for every device on the network at once — a lightweight, centralized control that also gives visibility into what each device is querying.

---

## 2. Architecture

```text
 Modem → pfSense Firewall → Router → Switch → Windows Client
                                          └──→ Raspberry Pi 5 (Pi-hole)

 DNS resolution order on every endpoint:
   Primary   : <PIHOLE_IP>      (Raspberry Pi running Pi-hole)
   Secondary : 1.1.1.1          (Cloudflare — used only if the Pi is down)
```

```mermaid
flowchart LR
    C[Windows / Linux Clients] -->|DNS query| PH[Pi-hole @ Raspberry Pi 5]
    PH -->|allowed| UP[Upstream resolver]
    PH -->|blocked domain| SINK[0.0.0.0 sinkhole]
    C -.fallback if Pi down.-> CF[Cloudflare 1.1.1.1]
```

| Item | Lab value |
|---|---|
| Pi-hole host | Raspberry Pi 5, `<PIHOLE_IP>` (static) |
| Web admin | `http://<PIHOLE_IP>/admin` |
| Primary DNS (all endpoints) | `<PIHOLE_IP>` |
| Secondary DNS | `1.1.1.1` (Cloudflare) |

---

## 3. Install

Give the Pi a **static** address first (via pfSense DHCP reservation or the Pi's own config) so clients can rely on it, then install Pi-hole:

```bash
# On the Raspberry Pi (Raspberry Pi OS)
sudo apt update && sudo apt -y full-upgrade
curl -sSL https://install.pi-hole.net | bash
```

The installer prompts for the upstream resolver, blocklists, and the interface to listen on. After it finishes, set/retrieve the admin password:

```bash
pihole setpassword          # set a new web-UI password (Pi-hole v6+)
# or on older versions: pihole -a -p
```

---

## 4. Pointing the network at Pi-hole

Two options — I use **per-endpoint DNS** with Cloudflare as a resilient secondary, rather than forcing it only at the router:

**Per endpoint (Windows):**
```powershell
# Primary = Pi-hole, Secondary = Cloudflare fallback
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "<PIHOLE_IP>","1.1.1.1"
```

**Per endpoint (Linux, systemd-resolved):**
```bash
sudo sed -i 's/^#\?DNS=.*/DNS=<PIHOLE_IP>/' /etc/systemd/resolved.conf
sudo sed -i 's/^#\?FallbackDNS=.*/FallbackDNS=1.1.1.1/' /etc/systemd/resolved.conf
sudo systemctl restart systemd-resolved
```

> **Design note:** setting Pi-hole primary with Cloudflare secondary keeps the internet working if the Pi reboots or fails — at the cost that some queries can bypass filtering during an outage. A stricter alternative is to hand out *only* Pi-hole via DHCP and run a second Pi-hole for redundancy.

---

## 5. Blocklists

Pi-hole ships with a default list; add curated lists in the admin UI (`Adlists`) or via CLI, then refresh gravity:

```bash
pihole -g                    # rebuild the gravity (blocklist) database
pihole -q doubleclick.net    # query which list(s) block a domain
```

Keep blocklists conservative at first to avoid breaking sites, then tune with the **Query Log** and per-client allow/deny lists.

---

## 6. Verifying it works

```bash
# From a client, confirm Pi-hole is answering and sinkholing
nslookup doubleclick.net <PIHOLE_IP>     # should resolve to 0.0.0.0 (blocked)
nslookup github.com      <PIHOLE_IP>     # should resolve normally
```

The admin dashboard at `http://<PIHOLE_IP>/admin` shows total queries, percent blocked, and top blocked domains — a quick health check that filtering is live.

---

## 7. Key decisions

- **Pi-hole vs. router-level blocking:** chose Pi-hole for per-client visibility, query logging, and granular allow/deny lists the ISP router can't offer.
- **Cloudflare as secondary:** availability over absolute enforcement — the network stays usable if the Pi is down.
- **Logging retention:** keep query logs long enough to troubleshoot false positives without hoarding browsing history; tune under `Settings → Privacy`.

---

## 8. Outcome & next steps

Network-wide ad and malicious-domain blocking is live and stable, managed from the Windows client, protecting every device behind the lab network.

**Next:** add DNS-over-HTTPS upstream (cloudflared), stand up a second Pi-hole for redundancy, and forward Pi-hole query logs into the SIEM for DNS threat-hunting.
