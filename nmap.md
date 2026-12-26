---
title: Nmap reference
nav_order: 13
---

# Nmap reference
{: .no_toc }

Everything I use `nmap` for, in one place — from a first scan to targeted NSE scripts. Set `TARGET` once and the commands below paste straight in.

<details open markdown="block">
<summary>Contents</summary>
{: .text-delta }
1. TOC
{:toc}
</details>

---

{: .warning }
> Scan only hosts you're **authorised** to test. Aggressive scans are noisy and intrusive; on a network you don't own they can be illegal and will get noticed.

```bash
export TARGET=192.168.x.x
```

## The two-step I run on every box

Ninety per cent of the time this is all you need to start:

```bash
# 1. Fast full-range TCP scan — find every open port
nmap -p- --min-rate 1000 -T4 -v --open -oN ports.txt $TARGET

# 2. Deep-scan ONLY the open ports (default scripts + versions)
nmap -p 22,80,445 -sC -sV -oN deep.txt $TARGET
```

{: .tip }
> Always `-p-` first. The default scan only covers the top 1,000 ports, and boxes love hiding SSH on 61000 or a web app on 8091. Pull the open ports from step 1, then version-scan just those in step 2 — far faster than `-sV` on all 65,535.

## Host discovery

```bash
nmap -sn 192.168.1.0/24          # ping sweep — which hosts are up, no port scan
nmap -Pn $TARGET                 # skip discovery — treat host as up (ping blocked)
nmap -Pn -n $TARGET              # also skip reverse-DNS (-n) for speed
nmap --packet-trace $TARGET      # see every packet (debugging)
```

| Flag | Meaning |
|:-----|:--------|
| `-sn` | Ping scan only — host discovery, no ports |
| `-Pn` | No ping — assume up (use when ICMP is filtered) |
| `-n` | No DNS resolution (speeds things up) |
| `-R` | Always resolve DNS |

## Scan types

```bash
sudo nmap -sS $TARGET            # SYN / "half-open" — fast, stealthy, needs root
nmap -sT $TARGET                 # TCP connect — full handshake, works as non-root & through proxies
sudo nmap -sU $TARGET            # UDP — slow but catches DNS/SNMP/TFTP
sudo nmap -sU -sS $TARGET        # UDP + TCP together
sudo nmap -sN / -sF / -sX $TARGET # Null / FIN / Xmas — firewall evasion probes
```

| Scan | Flag | When |
|:-----|:-----|:-----|
| SYN | `-sS` | Default when you have root — fast & quiet |
| Connect | `-sT` | No root, or scanning **through a SOCKS pivot** (`-sT -Pn`) |
| UDP | `-sU` | Don't forget it — SNMP/DNS/TFTP live here |
| Null/FIN/Xmas | `-sN`/`-sF`/`-sX` | Probing firewall behaviour |

## Port selection

```bash
nmap -p 80 $TARGET               # one port
nmap -p 80,443,445 $TARGET       # list
nmap -p 1-1000 $TARGET           # range
nmap -p- $TARGET                 # ALL 65,535 ports
nmap -F $TARGET                  # fast — top 100 ports
nmap --top-ports 20 $TARGET      # top N most common
nmap -p U:53,161,T:80,445 $TARGET # mix UDP and TCP in one scan
```

## Service, version & OS detection

```bash
nmap -sV $TARGET                 # service + version
nmap -sV --version-intensity 9 $TARGET   # try harder (0–9)
sudo nmap -O $TARGET             # OS fingerprint (needs root)
nmap -A $TARGET                  # aggressive: -sV -O --script=default --traceroute
```

{: .tip }
> `-sV` is what turns "port 8080 open" into "Apache Tomcat 9.0.30" → `searchsploit`. `-A` is convenient but loud and slow — on the exam prefer the targeted `-sC -sV` on known ports.

## NSE — the scripting engine

NSE scripts (in `/usr/share/nmap/scripts/`) do real enumeration and some exploitation.

```bash
nmap -sC $TARGET                         # run the "default" script category
nmap --script vuln $TARGET               # known-vuln checks (CVE probes)
nmap --script "http-*" -p 80 $TARGET     # all HTTP scripts (wildcard)
nmap --script smb-enum-shares,smb-enum-users -p 445 $TARGET
nmap --script <name> --script-args key=val -p <port> $TARGET
nmap --script-help "<name>"              # what a script does
ls /usr/share/nmap/scripts | grep <service>   # find scripts for a service
```

**Script categories:** `auth`, `default` (`-sC`), `discovery`, `vuln`, `exploit`, `brute`, `safe`, `intrusive`, `malware`.

{: .warning }
> `vuln`, `exploit`, `brute` and `intrusive` scripts actively poke (and can crash) services. Fine on a lab; think twice elsewhere.

### NSE scripts I actually use

```bash
# SMB — enumeration + the big one
nmap -p445 --script smb-os-discovery,smb-enum-shares,smb-enum-users $TARGET
nmap -p445 --script smb-vuln-ms17-010 $TARGET          # EternalBlue check

# HTTP
nmap -p80 --script http-enum,http-title,http-headers,http-methods $TARGET
nmap -p80 --script http-wordpress-enum $TARGET

# FTP / SSH / DNS
nmap -p21 --script ftp-anon,ftp-syst $TARGET           # anonymous login?
nmap -p22 --script ssh-auth-methods,ssh2-enum-algos $TARGET
nmap -p53 --script dns-zone-transfer --script-args dns-zone-transfer.domain=box.local $TARGET

# Other
nmap -sU -p161 --script snmp-info,snmp-brute $TARGET
nmap -p3389 --script rdp-ntlm-info $TARGET             # leaks hostname/domain
nmap --script smb2-security-mode,ssl-enum-ciphers -p 445,443 $TARGET
```

## Timing & performance

```bash
nmap -T4 $TARGET                 # faster (T0 paranoid … T5 insane)
nmap --min-rate 1000 $TARGET     # at least N packets/sec — big speed-up on -p-
nmap --max-retries 1 $TARGET     # fewer retries = faster, less reliable
nmap --host-timeout 15m $TARGET  # give up on a slow host
```

| Template | Use |
|:---------|:----|
| `-T0`/`-T1` | Evade IDS (very slow) |
| `-T3` | Default |
| `-T4` | **The usual lab default** — fast, reliable on a good link |
| `-T5` | Fastest, drops accuracy — only on a LAN |

## Output

```bash
nmap -oN out.txt $TARGET         # normal, human-readable
nmap -oG out.grep $TARGET        # greppable (one host per line)
nmap -oX out.xml $TARGET         # XML (feed to other tools)
nmap -oA basename $TARGET        # all three at once ← do this
nmap --open ...                  # only show open ports
nmap -v / -vv $TARGET            # verbose (results as they arrive)
nmap --reason $TARGET            # why a port is open/closed/filtered
```

{: .tip }
> Use `-oA scans/target` on every scan. You'll re-read that output constantly — when you're stuck, the answer is usually in a scan you ran an hour ago. `grep open scans/target.gnmap` pulls open ports fast.

## Firewall / IDS evasion

```bash
sudo nmap -f $TARGET             # fragment packets
sudo nmap --mtu 16 $TARGET       # custom fragment size (multiple of 8)
sudo nmap -D RND:10 $TARGET      # decoys — hide your IP among fakes
sudo nmap -S <spoofed-ip> $TARGET # spoof source IP
sudo nmap -g 53 $TARGET          # source port 53 (slip past weak filters)
nmap --data-length 25 $TARGET    # pad packets
sudo nmap --scan-delay 1s $TARGET # slow down to dodge rate-based IDS
```

## Copy-paste recipes

```bash
# The standard opener (full TCP, then deep on open ports)
nmap -p- --min-rate 1000 -T4 --open -oA scans/tcp $TARGET
nmap -p <ports> -sC -sV -oA scans/deep $TARGET

# Quick top-ports look while the full scan runs
nmap -F -sV -oA scans/fast $TARGET

# Top UDP ports (run in background — it's slow)
sudo nmap -sU --top-ports 100 --open -oA scans/udp $TARGET

# Vuln sweep on known services
nmap -p <ports> --script vuln -oA scans/vuln $TARGET

# Scan through a SOCKS pivot (see Pivoting)
proxychains nmap -sT -Pn -p <ports> 10.10.20.5
```

→ Reading the output: [Ports & services](ports-and-services) · why `-sT -Pn` through a proxy: [Pivoting](concepts/pivoting) · the bigger picture: [Networking primer](concepts/networking-primer).
