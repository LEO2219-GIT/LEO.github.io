---
title: Glossary
nav_order: 11
---

# Glossary
{: .no_toc }

Plain-English definitions for the terms that fly around in writeups and forums. If a word on this site tripped you up, it's probably here.

<details open markdown="block">
<summary>Contents</summary>
{: .text-delta }
1. TOC
{:toc}
</details>

---

## Access & movement

**Foothold** — your first code execution or login on a target. The start of the real work, not the end.

**Shell** — command-line access to a machine. A *reverse shell* has the target connect back to you; a *bind shell* listens on the target for you to connect to.

**TTY / interactive shell** — a "real" terminal with job control, tab-complete and arrow keys. A raw reverse shell is "dumb" until you [upgrade it](concepts/pivoting).

**Privilege escalation (privesc)** — going from a limited user to root (Linux) or SYSTEM/Administrator (Windows). *Vertical* = higher privilege; *horizontal* = another user at the same level.

**Lateral movement** — using access on one machine to reach another, usually by reusing credentials.

**Pivoting** — routing your traffic *through* a compromised host to reach a network you can't touch directly. See [Pivoting](concepts/pivoting).

**Persistence** — keeping access across reboots (a backdoor user, a scheduled task, an SSH key).

## Credentials & crypto

**Hash** — a one-way fingerprint of data. You can't reverse it, only guess-and-compare. See [Hashing & cracking](concepts/hashing-and-cracking).

**Pass-the-hash (PtH)** — authenticating with an NTLM hash *without* cracking it to plaintext. On Windows the hash itself is the credential.

**Salt** — random data added before hashing so identical passwords hash differently; defeats rainbow tables.

**NTLM / NTDS.dit / SAM** — Windows hash formats and the files that store them: SAM (local hashes), NTDS.dit (domain hashes on the DC).

**Kerberoasting / AS-REP roasting** — requesting crackable Kerberos material from Active Directory. See [Hashing & cracking](concepts/hashing-and-cracking#kerberos-roasting-for-crackable-hashes).

**DCSync** — abusing replication rights to make a Domain Controller hand you every password hash in the domain.

**PQC (post-quantum cryptography)** — algorithms designed to resist quantum attack. See the [PQC project](projects/pqc-vulnerability-assessor).

## Attacks & vulns

**RCE (remote code execution)** — running your code on a target over the network. The crown-jewel bug class.

**LFI / RFI** — Local / Remote File Inclusion: making an app include a file you control. See [Web vulnerabilities](concepts/web-vulnerabilities#file-inclusion-lfi--rfi).

**SQLi / XSS / SSRF / IDOR** — core web vulnerability classes, all defined in [Web vulnerabilities](concepts/web-vulnerabilities).

**Buffer overflow** — overwriting memory past a buffer to hijack execution. See the [primer](concepts/buffer-overflow).

**Payload** — the code delivered by an exploit (e.g. a reverse shell).

**Shellcode** — raw machine-code payload, typically for memory-corruption exploits.

**CVE** — Common Vulnerabilities and Exposures: the unique ID for a known, publicly disclosed vulnerability (e.g. `CVE-2021-4034`).

**0-day** — a vulnerability with no patch available yet.

## Tooling & process

**Enumeration** — systematically discovering what's there (ports, services, users, files). Where most pentest time — and most wins — happen.

**OSINT** — open-source intelligence: info gathered from public sources.

**Proof-of-concept (PoC)** — code that demonstrates a vulnerability is real and exploitable. (Central to the [PQC project](projects/pqc-vulnerability-assessor).)

**GTFOBins / LOLBAS** — catalogues of legit Unix / Windows binaries that can be abused to escalate or bypass controls.

**Pivot / proxy / tunnel** — see [Pivoting](concepts/pivoting).

## People & rules

**Red team** — offensive side (simulating attackers). **Blue team** — defensive side. **Purple team** — the two working together.

**Rules of engagement (RoE)** — the agreed scope and limits of an authorised test. Step outside them and it's no longer authorised.

**Responsible / coordinated disclosure** — reporting a real-world vulnerability to the vendor and giving them time to fix it before any public detail. Why the writeups here stay at method-and-results level for live software.

**CTF (capture the flag)** — a security game where you solve challenges or root machines to retrieve "flags." Every box on this site is effectively a CTF-style target.
