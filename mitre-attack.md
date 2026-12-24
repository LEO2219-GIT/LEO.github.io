---
title: MITRE ATT&CK
nav_order: 12
---

# MITRE ATT&CK — mapping the attack
{: .no_toc }

[MITRE ATT&CK](https://attack.mitre.org/) is a knowledge base of real-world adversary behaviour, organised into **tactics** (the *why* — the attacker's goal at each step) and **techniques** (the *how* — the specific method, each with an ID like `T1190`). This page walks the 14 Enterprise tactics in order and maps the techniques used across this site — in the [boxes](boxes/), the [cheatsheet](cheatsheet) and the [concepts](concepts/) — onto each one.

<details open markdown="block">
<summary>Contents</summary>
{: .text-delta }
1. TOC
{:toc}
</details>

---

{: .warning }
> ATT&CK describes attacker behaviour for both offense and defense. Everything below is for authorised testing and for understanding how to *detect* these techniques — not a licence to run them anywhere you like.

## Why map to ATT&CK at all

Two reasons it's worth the habit:

- **It's a shared language.** "I got RCE then escalated" becomes "Exploit Public-Facing Application (T1190) → Abuse Elevation Control Mechanism (T1548)." Blue teams, reports and detection rules all speak in these IDs.
- **It turns a messy attack into a checklist.** The tactics line up almost exactly with [my methodology](methodology) — so ATT&CK is also a prompt for "what haven't I tried yet?"

| My methodology phase | ATT&CK tactic(s) |
|:---------------------|:-----------------|
| Recon | Reconnaissance, Resource Development |
| Enumeration | Discovery, Reconnaissance |
| Foothold | Initial Access, Execution |
| Local enumeration | Discovery |
| Privilege escalation | Privilege Escalation, Credential Access |
| Post-exploitation / pivot | Credential Access, Lateral Movement, Collection, C2, Exfiltration |

## The 14 tactics

### 1. Reconnaissance (TA0043)

*Gathering information to plan the attack.*

- **[Active Scanning (T1595)](https://attack.mitre.org/techniques/T1595/)** — port/vuln scanning with nmap. Sub-techniques cover scanning IP blocks (`.001`) and vulnerability scanning (`.002`).
- **[Gather Victim Host Information (T1592)](https://attack.mitre.org/techniques/T1592/)** — banners, versions, hostnames.

→ On this site: [Scanning & recon](cheatsheet#scanning--recon), [Networking primer](concepts/networking-primer).

### 2. Resource Development (TA0042)

*Building or acquiring the tooling for the attack.*

- **[Develop Capabilities (T1587)](https://attack.mitre.org/techniques/T1587/)** / **[Obtain Capabilities (T1588)](https://attack.mitre.org/techniques/T1588/)** — crafting a payload with `msfvenom`, downloading an exploit, building a wordlist with CeWL.

→ On this site: [Reverse shells](cheatsheet#reverse-shells), [Toolkit](tools).

### 3. Initial Access (TA0001)

*Getting the first foothold.*

- **[Exploit Public-Facing Application (T1190)](https://attack.mitre.org/techniques/T1190/)** — a web/service vulnerability (SQLi, upload, command injection, a known CVE). The RaspAP console RCE on [Walla](boxes/walla) sits here.
- **[Valid Accounts (T1078)](https://attack.mitre.org/techniques/T1078/)** — default or reused credentials. `admin:secret` on Walla; anonymous FTP on [OnSystemShellDredd](boxes/onsystemshelldredd).
- **[External Remote Services (T1133)](https://attack.mitre.org/techniques/T1133/)** — logging in over SSH/RDP/WinRM with found creds.

→ On this site: [Web exploitation](cheatsheet#web-exploitation), [Web vulnerabilities](concepts/web-vulnerabilities).

### 4. Execution (TA0002)

*Running attacker-controlled code on the target.*

- **[Command and Scripting Interpreter (T1059)](https://attack.mitre.org/techniques/T1059/)** — PowerShell (`.001`), Unix Shell (`.004`). Every reverse shell lands here.
- **[Exploitation for Client Execution (T1203)](https://attack.mitre.org/techniques/T1203/)** — a memory-corruption exploit; the [buffer overflow](concepts/buffer-overflow) primer is this tactic end to end.

→ On this site: [Reverse shells](cheatsheet#reverse-shells).

### 5. Persistence (TA0003)

*Keeping access across reboots and credential changes.*

- **[Create Account (T1136)](https://attack.mitre.org/techniques/T1136/)** — add a rogue user.
- **[Account Manipulation: SSH Authorized Keys (T1098.004)](https://attack.mitre.org/techniques/T1098/004/)** — drop your public key into `authorized_keys`.
- **[Scheduled Task/Job (T1053)](https://attack.mitre.org/techniques/T1053/)** — a cron job or Windows task that re-opens a shell.

{: .note }
> On CTF/exam boxes persistence is usually unnecessary — you root and grab the flag. It matters on real engagements, and the blue team watches for exactly these.

### 6. Privilege Escalation (TA0004)

*Going from a limited user to root / SYSTEM.*

- **[Abuse Elevation Control Mechanism (T1548)](https://attack.mitre.org/techniques/T1548/)** — Setuid/Setgid (`.001`, the SUID `cpulimit` on OnSystemShellDredd) and Sudo/Sudo Caching (`.003`).
- **[Access Token Manipulation (T1134)](https://attack.mitre.org/techniques/T1134/)** — the Potato attacks abusing `SeImpersonatePrivilege`.
- **[Exploitation for Privilege Escalation (T1068)](https://attack.mitre.org/techniques/T1068/)** — a kernel exploit (DirtyPipe, PwnKit).
- **[Scheduled Task/Job (T1053)](https://attack.mitre.org/techniques/T1053/)** — a writable root cron job.

→ On this site: [Linux privesc](concepts/linux-privilege-escalation), [Windows privesc / token table](cheatsheet#windows-privilege-escalation--abusing-privileges).

### 7. Defense Evasion (TA0005)

*Avoiding detection.*

- **[Indicator Removal (T1070)](https://attack.mitre.org/techniques/T1070/)** — clearing Windows event logs (`.001`) or shell history (`.003`). This is where `SeSecurityPrivilege` earns a mention.
- **[Impair Defenses (T1562)](https://attack.mitre.org/techniques/T1562/)** — disabling logging/AV.
- **[Use Alternate Authentication Material (T1550)](https://attack.mitre.org/techniques/T1550/)** — pass-the-hash sidesteps the need for a plaintext password *and* the logging around it.

### 8. Credential Access (TA0006)

*Stealing credentials — often the real prize.*

- **[OS Credential Dumping (T1003)](https://attack.mitre.org/techniques/T1003/)** — SAM (`.002`), LSASS (`.001`), NTDS (`.003`), and **[DCSync (T1003.006)](https://attack.mitre.org/techniques/T1003/006/)**. The [SeBackupPrivilege worked example](cheatsheet#worked-example-sebackupprivilege--domain-hashes) is `.002`/`.003`.
- **[Brute Force (T1110)](https://attack.mitre.org/techniques/T1110/)** — Password Cracking (`.002`), Password Spraying (`.003`).
- **[Steal or Forge Kerberos Tickets (T1558)](https://attack.mitre.org/techniques/T1558/)** — **[Kerberoasting (T1558.003)](https://attack.mitre.org/techniques/T1558/003/)**, AS-REP Roasting (`.004`), Golden Ticket (`.001`).
- **[Unsecured Credentials (T1552)](https://attack.mitre.org/techniques/T1552/)** — Credentials In Files (`.001`), Private Keys (`.004` — the stolen `id_rsa` on OnSystemShellDredd).

→ On this site: [Hashing, cracking & pass-the-hash](concepts/hashing-and-cracking), [Password attacks](cheatsheet#password-attacks).

### 9. Discovery (TA0007)

*Learning about the system and network from the inside.*

- **[Network Service Discovery (T1046)](https://attack.mitre.org/techniques/T1046/)** — scanning internal hosts after a pivot.
- **[Account Discovery (T1087)](https://attack.mitre.org/techniques/T1087/)** / **[Permission Groups Discovery (T1069)](https://attack.mitre.org/techniques/T1069/)** — `whoami /all`, BloodHound.
- **[File and Directory Discovery (T1083)](https://attack.mitre.org/techniques/T1083/)**, **[System Network Configuration Discovery (T1016)](https://attack.mitre.org/techniques/T1016/)**, **[Domain Trust Discovery (T1482)](https://attack.mitre.org/techniques/T1482/)**.

→ On this site: [Windows local enumeration](cheatsheet#windows-local-enumeration), [Active Directory](concepts/active-directory).

### 10. Lateral Movement (TA0008)

*Expanding from one host to others.*

- **[Remote Services (T1021)](https://attack.mitre.org/techniques/T1021/)** — SMB/Admin Shares (`.002`), SSH (`.004`), RDP (`.001`), WinRM (`.006`).
- **[Use Alternate Authentication Material: Pass the Hash (T1550.002)](https://attack.mitre.org/techniques/T1550/002/)** / **[Pass the Ticket (T1550.003)](https://attack.mitre.org/techniques/T1550/003/)** — move with a hash or ticket, no cracking.

→ On this site: [Active Directory](cheatsheet#active-directory), [AD attack path](concepts/active-directory).

### 11. Collection (TA0009)

*Gathering the target data.*

- **[Data from Local System (T1005)](https://attack.mitre.org/techniques/T1005/)**, **[Data from Network Shared Drive (T1039)](https://attack.mitre.org/techniques/T1039/)**, **[Archive Collected Data (T1560)](https://attack.mitre.org/techniques/T1560/)** — looting config files, shares and the flag itself.

### 12. Command and Control (TA0011)

*Communicating with the compromised host.*

- **[Application Layer Protocol (T1071)](https://attack.mitre.org/techniques/T1071/)** — the reverse shell's channel.
- **[Ingress Tool Transfer (T1105)](https://attack.mitre.org/techniques/T1105/)** — pulling linpeas/nc onto the target ([File transfer](cheatsheet#file-transfer)).
- **[Protocol Tunneling (T1572)](https://attack.mitre.org/techniques/T1572/)** / **[Proxy (T1090)](https://attack.mitre.org/techniques/T1090/)** — Internal Proxy (`.001`), Multi-hop Proxy (`.003`). This is [pivoting](concepts/pivoting) exactly.

### 13. Exfiltration (TA0010)

*Getting data out.*

- **[Exfiltration Over C2 Channel (T1041)](https://attack.mitre.org/techniques/T1041/)** — down the existing shell.
- **[Exfiltration Over Alternative Protocol (T1048)](https://attack.mitre.org/techniques/T1048/)** — a separate HTTP/SMB pull.

### 14. Impact (TA0040)

*The end effect on the target.*

- **[Data Encrypted for Impact (T1486)](https://attack.mitre.org/techniques/T1486/)** (ransomware), **[Account Access Removal (T1531)](https://attack.mitre.org/techniques/T1531/)**, defacement.

{: .note }
> Impact is the goal of real intrusions but mostly out of scope for CTF/exam work, where "root + flag" is the finish line. Worth knowing it exists so the picture is complete.

## Worked kill-chains

The boxes on this site, mapped tactic by tactic:

### Walla

| Step | Tactic | Technique |
|:-----|:-------|:----------|
| Found SSH/web on odd ports | Reconnaissance | Active Scanning (T1595) |
| `admin:secret` default login | Initial Access | Valid Accounts (T1078) |
| Web console → reverse shell | Execution | Command & Scripting Interpreter (T1059) |
| `sudo -l`, read the script | Discovery | File & Directory Discovery (T1083) |
| Writable root-run script → root | Privilege Escalation | Abuse Elevation Control Mechanism (T1548) |

### OnSystemShellDredd

| Step | Tactic | Technique |
|:-----|:-------|:----------|
| Full port scan finds FTP + SSH | Reconnaissance | Active Scanning (T1595) |
| Anonymous FTP login | Initial Access | Valid Accounts (T1078) |
| Download `id_rsa` from the share | Credential Access | Unsecured Credentials: Private Keys (T1552.004) |
| SSH in as hannah | Lateral Movement / Initial Access | Remote Services: SSH (T1021.004) |
| SUID `cpulimit` → root | Privilege Escalation | Abuse Elevation Control Mechanism: Setuid (T1548.001) |

{: .lesson }
> Mapping a box to ATT&CK after rooting it is the single best way to cement what you did — and it's how a professional report is structured. Each finding cites the tactic it enables and the technique ID, so a defender knows exactly what to detect and fix.

→ Full matrix and every technique: [attack.mitre.org](https://attack.mitre.org/) · defender's view: [MITRE D3FEND](https://d3fend.mitre.org/)
