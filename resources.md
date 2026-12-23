---
title: Resources
nav_order: 9
---

# Resources
{: .no_toc }

The references, practice platforms and reading I keep coming back to. Curated, not exhaustive — only things I've actually used.

<details open markdown="block">
<summary>Contents</summary>
{: .text-delta }
1. TOC
{:toc}
</details>

---

## Everyday references

The tabs that stay open during a box.

- **[HackTricks](https://book.hacktricks.wiki/)** — the encyclopedia. Per-service enumeration, Linux/Windows privesc, AD. Start here when you don't know what to do with a port.
- **[GTFOBins](https://gtfobins.github.io/)** — how to abuse a Unix binary (SUID, sudo, capabilities) to break out or escalate. Check it the moment you see an unusual binary.
- **[LOLBAS](https://lolbas-project.github.io/)** — the Windows equivalent: trusted binaries that can download, execute or bypass.
- **[PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)** — payloads and bypasses for web and more (SQLi, XSS, LFI, upload tricks).
- **[Priv2Admin](https://github.com/gtworek/Priv2Admin)** — maps each Windows privilege token to its route to SYSTEM.
- **[revshells.com](https://www.revshells.com/)** — generate a reverse shell in any language, set LHOST/LPORT, pick a listener.
- **[crackstation.net](https://crackstation.net/)** — instant lookup for unsalted common hashes before you bother cracking.

## Wordlists

- **[SecLists](https://github.com/danielmiessler/SecLists)** — the collection: usernames, passwords, directories, subdomains, fuzzing payloads. On Kali at `/usr/share/seclists`.
- **rockyou.txt** — the default password list. `/usr/share/wordlists/rockyou.txt` (gunzip it first).
- **raft-\* / directory-list** — directory brute-forcing lists inside SecLists.

## Practice platforms

Where the boxes on this site come from, roughly easiest first.

| Platform | Style | Good for |
|:---------|:------|:---------|
| **[TryHackMe](https://tryhackme.com/)** | Guided rooms | Fundamentals, learning a topic from zero |
| **[HackTheBox](https://www.hackthebox.com/)** | CTF + guided | Range of difficulty; Academy for structured learning |
| **[Proving Grounds](https://www.offsec.com/labs/)** | OSCP-like | The closest practice to the exam (Play is free-ish, Practice is paid) |
| **[VulnHub](https://www.vulnhub.com/)** | Downloadable VMs | Offline practice, run locally |

{: .tip }
> For OSCP specifically, the community-maintained **[TJnull / NetSecFocus list](https://docs.google.com/spreadsheets/d/1dwSMIAPIam0PuRBkCiDI88pU3yzrqqHkDtBngUHNCw8/)** of HTB and PG boxes is the standard prep path — work the "OSCP-like" machines.

## Reading & theory

- **[OWASP Top 10](https://owasp.org/www-project-top-ten/)** — the baseline web vulnerability categories.
- **[MITRE ATT&CK](https://attack.mitre.org/)** — the shared language for adversary techniques; good for mapping what you did to real-world TTPs.
- **[NIST post-quantum (FIPS 203/204/205)](https://csrc.nist.gov/projects/post-quantum-cryptography)** — the standards behind my [PQC project](projects/pqc-vulnerability-assessor).

## Standards & disclosure

If you find a real vulnerability outside a lab, handle it responsibly.

- **[CVE / NVD](https://nvd.nist.gov/)** — look up and reference known vulnerabilities.
- **Coordinated disclosure** — report to the vendor, give them time to fix, don't publish working exploits for unpatched, in-the-wild software. The writeups on this site are deliberately kept to method and aggregate results for exactly this reason.

{: .lesson }
> Bookmark fewer things than you think. HackTricks, GTFOBins, LOLBAS, PayloadsAllTheThings and SecLists cover the overwhelming majority of what a box needs — the rest is knowing how to read your own enumeration.
