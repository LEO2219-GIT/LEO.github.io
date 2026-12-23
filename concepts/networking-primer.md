---
title: Networking primer
parent: Concepts
---

# Networking primer
{: .no_toc }

Just enough networking to make scanning, pivoting and service enumeration make sense. If `nmap` output or a subnet mask ever felt like noise, start here.

<details open markdown="block">
<summary>Contents</summary>
{: .text-delta }
1. TOC
{:toc}
</details>

---

## Addresses, ports and the handshake

- **IP address** identifies a *host* (`192.168.1.50`). **Port** identifies a *service* on that host (`:80` = web). A host has 65,535 TCP ports and the same number of UDP ports.
- **A socket** is the pair: `192.168.1.50:80`. That's what you actually connect to.
- **TCP** is connection-oriented and reliable — it sets up with a **three-way handshake** (`SYN → SYN-ACK → ACK`). This is why port scans work: a port's response to a SYN tells you if it's open.
- **UDP** is connectionless and fire-and-forget — faster, but scanning it is slower and less certain (no handshake to confirm). DNS, SNMP, TFTP and DHCP live here.

```
Client ──SYN──▶ Server     "can we talk?"
Client ◀SYN-ACK─ Server    "yes, can you?"   → port is OPEN
Client ──ACK──▶ Server     "connected"
```

If the port is closed you get a `RST`; if it's firewalled you often get *nothing* (filtered) — which is itself a clue.

## Subnets & CIDR, briefly

A network is a block of addresses. CIDR notation says how big:

- `/24` = 256 addresses (`192.168.1.0`–`.255`) — the common small LAN.
- `/16` = 65,536 addresses. `/8` = ~16 million.
- The smaller the number, the bigger the network.

Private ranges (not routable on the internet, so ubiquitous in labs): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. Spotting a *second* private range on a compromised host is your cue to [pivot](pivoting).

## How scanning maps to this

| nmap does | ...which means |
|:----------|:---------------|
| `-sS` SYN scan | Sends SYN, reads the reply, never completes the handshake (stealthier, needs root) |
| `-sT` connect scan | Full handshake via the OS (works through proxies/pivots) |
| `-sU` UDP scan | No handshake → slow, relies on timeouts and ICMP |
| `-sV` | Talks to the port to fingerprint the *service and version* |
| `-Pn` | Skip host discovery — treat the host as up (needed when ping is blocked) |

{: .tip }
> Through a [SOCKS pivot](pivoting), always use `-sT -Pn` — SYN scans and ping don't survive a proxy. Elsewhere `-sS` is the faster default if you have root.

## Ports worth memorising

The handful that come up constantly — the [Ports & services](../ports-and-services) page has the full table with what to *do* at each.

| Port | Service | Port | Service |
|:-----|:--------|:-----|:--------|
| 21 | FTP | 443 | HTTPS |
| 22 | SSH | 445 | SMB |
| 25 | SMTP | 3306 | MySQL |
| 53 | DNS | 3389 | RDP |
| 80 | HTTP | 5985 | WinRM |
| 139 | NetBIOS | 88 | Kerberos (DC!) |

{: .lesson }
> Ports tell a story. 88/389/445/3268 together ≈ a **domain controller**. 445 alone ≈ a Windows file server. A high random port running HTTP ≈ an admin panel someone hoped you wouldn't find. Read the *set* of open ports, not each in isolation.

## DNS and name resolution

DNS maps names to IPs. As an attacker it's both a target and a tool:

- **Hosts file first:** many boxes need `echo "<ip> box.local" | sudo tee -a /etc/hosts` before the web vhost resolves.
- **Zone transfer** (`dig axfr`) can dump every record if misconfigured — instant network map.
- **Virtual hosts:** one IP can serve many sites by `Host:` header; fuzz for hidden ones.

## The OSI model, the useful version

You don't need all seven layers, but the idea — each layer wraps the one above — explains tunnelling: pivoting works because you can carry one connection *inside* another. The layers you'll name in practice: **network** (IP, routing), **transport** (TCP/UDP, ports), and **application** (HTTP, SMB, SSH — what the service actually speaks).
