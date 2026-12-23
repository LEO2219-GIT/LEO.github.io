---
title: Methodology
nav_order: 6
---

# Methodology
{: .no_toc }

The repeatable process behind every box on this site. The techniques change; the loop doesn't. When I'm stuck, it's almost always because I skipped a step here — so this page is as much a checklist as an explanation.

<details open markdown="block">
<summary>Contents</summary>
{: .text-delta }
1. TOC
{:toc}
</details>

---

{: .warning }
> This describes testing against machines you're **authorised** to attack — labs, or systems you own. The same process run without permission is a crime.

## The loop

Penetration testing isn't a straight line, it's a loop you re-enter every time you gain access:

```
Enumerate → Find a weakness → Exploit → Land access → (new context) → Enumerate again...
```

Every shell is a new starting point. The user shell you just got sees files, services and credentials the anonymous attacker couldn't — so the first thing you do after landing *anywhere* is enumerate again, from the new vantage point.

{: .lesson }
> The single biggest beginner mistake — mine included — is **under-enumerating** and reaching for exploits too early. On easy and medium boxes the answer is almost always *visible*; the skill is looking properly, not knowing an obscure exploit.

## 1. Reconnaissance

Map what's exposed before you touch anything.

- **Full port scan first.** `nmap -p-` — never trust the top-1000 default. Services hide on odd ports.
- **Deep-scan the open ports.** `-sC -sV` for versions and default scripts. Write the output to a file.
- **Don't forget UDP.** SNMP, DNS and TFTP live there and are easy to miss.
- **Note everything.** Versions, banners, hostnames, odd ports. Each is a lead.

→ Commands: [Cheatsheet → Scanning](cheatsheet#scanning--recon)

## 2. Enumeration

Turn open ports into understanding. This is where most of the work — and most of the wins — happen.

- **Per service, ask: what is it, what version, and does it allow anonymous access?** Anonymous FTP, null-session SMB, and public SNMP communities are free wins.
- **Web gets the most time.** Fingerprint the stack, brute-force directories and vhosts, read the page source and `robots.txt`, and pin down the *exact* software version.
- **Catalogue credentials and usernames** as you find them — they're reusable across services (password reuse is everywhere).

→ Commands: [Cheatsheet → Service enumeration](cheatsheet#service-enumeration) · [Web enumeration](cheatsheet#web-enumeration)

## 3. Foothold (initial access)

Convert one weakness into code execution or a login.

- **Match the version to a known exploit** (`searchsploit`, exploit-db) — but read the exploit before running it.
- **Default and reused credentials** beat exploits more often than people expect. Try them everywhere.
- **Web → shell** via file upload, LFI-to-RCE, command injection, or SQLi.
- **Catch the shell** on a listener, then **upgrade it to a full TTY** immediately — a dumb shell will waste your time.

→ Commands: [Web exploitation](cheatsheet#web-exploitation) · [Reverse shells](cheatsheet#reverse-shells)

## 4. Local enumeration

You have a shell. Now look around *as this user*.

- **Who am I?** Groups, privileges (`sudo -l` on Linux, `whoami /all` on Windows).
- **Run an automated scan** (linPEAS / winPEAS) and read it — but don't rely on it blindly.
- **Hunt the quick wins:** SUID/caps and GTFOBins on Linux; service misconfigs, saved creds and `whoami /priv` tokens on Windows.
- **Look for reusable creds** in config files, history, backups, and databases.

→ Commands: [Linux privesc](cheatsheet#linux-privilege-escalation) · [Windows enumeration](cheatsheet#windows-local-enumeration)

## 5. Privilege escalation

Go from a limited user to root / SYSTEM.

- **Pick the path enumeration handed you** — don't guess. An unusual SUID binary, a writable service, a dangerous token, a cron job you can edit.
- **Confirm before firing.** Know what the exploit does and that it fits the target (kernel version, patch level).
- **On Windows, `whoami /priv` is often the whole game** — `SeImpersonate` → Potato, `SeBackup` → hash dump.

→ Commands: [Windows privesc](cheatsheet#windows-privilege-escalation--abusing-privileges) · Concepts: [Hashing & cracking](concepts/hashing-and-cracking)

## 6. Post-exploitation & pivoting

Root on one box is rarely the end — especially in a network or AD.

- **Loot:** hashes, keys, config secrets, tokens. Dump the SAM / NTDS on Windows.
- **Reuse credentials** across the network — pass-the-hash, password spray.
- **Pivot** to machines you couldn't reach before, tunnelling through your foothold.

→ Commands: [Active Directory](cheatsheet#active-directory) · [Pivoting](cheatsheet#pivoting--port-forwarding) · Concepts: [Pivoting explained](concepts/pivoting)

## 7. Document as you go

Not an afterthought — a habit that saves the engagement (and the exam).

- **Screenshot every win** with the flag and your IP visible.
- **Keep a running log** of commands, creds and findings per host.
- **Write it up.** Every box on this site is a writeup; the act of explaining it is what makes the technique stick.

{: .tip }
> Stuck? Re-read your own enumeration output — slowly. The thing you need is usually already on the screen from a scan you ran twenty minutes ago.
