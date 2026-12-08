---
title: Cheatsheet
nav_order: 4
---

# Cheatsheet
{: .no_toc }

Commands I keep reaching for. Grows as I do more boxes.

<details open markdown="block">
<summary>Contents</summary>
{: .text-delta }
1. TOC
{:toc}
</details>

---

{: .warning }
> These are for machines you're authorised to test — practice labs, or systems you own. Nothing here belongs on a network you don't have permission to touch.

## Recon

```bash
export TARGET=192.168.x.x

# Full TCP port scan, then re-scan the open ports in depth
nmap -p- -sT -T4 -v --open $TARGET
nmap -p 21,61000 -sC -sV $TARGET
```

## FTP

```bash
ftp $TARGET            # try user "anonymous", blank password
# inside ftp: ls -la, then: get <file>
```

## SSH

```bash
chmod 600 id_rsa                       # SSH rejects a world-readable key
ssh -i id_rsa user@$TARGET -p <port>   # remember non-standard ports
```

## Linux privilege escalation

```bash
sudo -l                                   # what can I run as root?
find / -user root -perm /4000 2>/dev/null # SUID binaries
# look up anything unusual on https://gtfobins.github.io/
```

{: .tip }
> Whenever an unusual binary shows up as SUID or in `sudo -l`, check GTFOBins before anything else. It's the fastest path on a lot of easy and medium Linux boxes.

## Flags

```bash
cat local.txt   # user flag, usually in the home directory
cat proof.txt   # root flag (PG); HTB calls it root.txt
```
