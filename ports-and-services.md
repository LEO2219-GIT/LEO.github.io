---
title: Ports & services
nav_order: 10
---

# Ports & services
{: .no_toc }

A scan is only useful if you know what to *do* with each open port. This is my "I see port X, now what?" lookup — the first move for every common service.

<details open markdown="block">
<summary>Contents</summary>
{: .text-delta }
1. TOC
{:toc}
</details>

---

{: .tip }
> Read ports as a *set*. 88 + 389 + 445 + 3268 ≈ a domain controller. 445 alone ≈ a Windows file server. 80/443 on an odd high port ≈ a hidden admin panel. The combination tells you what the box *is* before you touch it.

## The big table

| Port | Service | First move |
|:-----|:--------|:-----------|
| **21** | FTP | Try `anonymous`/blank. `ls -la` for hidden files. Check the version for a known exploit. |
| **22** | SSH | Note the version. Got a key? `chmod 600` + `-i`. Creds? Spray carefully (lockout). |
| **23** | Telnet | Cleartext — grab the banner, try default creds. |
| **25 / 465 / 587** | SMTP | `VRFY`/`EXPN` to enumerate users (`smtp-user-enum`). Open relay? |
| **53** | DNS | Zone transfer (`dig axfr`). A DC runs DNS — big hint. |
| **69** | TFTP (UDP) | No auth — try reading/writing known filenames. |
| **80 / 443** | HTTP(S) | The biggest attack surface. Fingerprint, dir-brute, vhosts, source, versions. |
| **88** | Kerberos | **This host is a Domain Controller.** AS-REP / Kerberoast. |
| **110 / 143** | POP3 / IMAP | Mail creds, read mailboxes. |
| **111 / 2049** | RPCbind / NFS | `showmount -e` for exports; `no_root_squash` → root. |
| **135 / 139 / 445** | MSRPC / NetBIOS / SMB | Null session, list shares, `enum4linux-ng`, check for EternalBlue-era SMBv1. |
| **161** | SNMP (UDP) | Community `public`/`private` → `snmpwalk` dumps users, processes, software. |
| **389 / 636 / 3268** | LDAP(S) / Global Catalog | Domain enumeration; anonymous bind? **DC indicator.** |
| **1433** | MSSQL | `impacket-mssqlclient`; `xp_cmdshell` → RCE if you're sysadmin. |
| **1521** | Oracle TNS | `odat` to enumerate SIDs and creds. |
| **2375 / 2376** | Docker API | Exposed API = create a container mounting `/` → host root. |
| **3306** | MySQL | Try creds; `LOAD_FILE` / `INTO OUTFILE` for read/write. |
| **3389** | RDP | `xfreerdp` with creds; check for BlueKeep on old boxes. |
| **5432** | PostgreSQL | Creds; `COPY ... FROM PROGRAM` → RCE on modern versions. |
| **5985 / 5986** | WinRM | `evil-winrm` with creds **or an NT hash** → clean shell. |
| **6379** | Redis | Often no auth — write an SSH key or webshell via `CONFIG SET`. |
| **8080 / 8000 / 8180** | HTTP-alt | Admin consoles, Tomcat (`/manager` → WAR upload → RCE), Jenkins, proxies. |
| **27017** | MongoDB | Unauthenticated access → dump collections. |

## Per-service playbook

A little more depth on the ones that most often pay off.

### SMB (445) — the Windows workhorse

Null-session enumeration first (`smbclient -L -N`, `enum4linux-ng -A`). List and read shares — config files and backups full of creds live here. Old boxes: check for SMBv1 / MS17-010 (EternalBlue). With creds or a hash, `netexec` sprays across the whole subnet and `impacket-psexec`/`evil-winrm` gets a shell.

### HTTP (80/443) — the biggest surface

Spend the most time here. Fingerprint the stack, brute directories and vhosts, read the source and `robots.txt`, and pin the exact software version → `searchsploit`. CMS? Use the specific tool (`wpscan`). Look for upload fields, LFI, SQLi, and default admin panels. See [Web vulnerabilities](concepts/web-vulnerabilities).

### SNMP (161/udp) — the chatty one people forget

It's UDP, so default TCP scans miss it. A guessable community string (`public`) hands over a goldmine via `snmpwalk`: running processes (with command-line args — sometimes passwords!), installed software, user accounts and network interfaces.

### The database ports — often RCE, not just data

MySQL/MSSQL/PostgreSQL aren't only for reading data. MSSQL `xp_cmdshell`, PostgreSQL `COPY FROM PROGRAM`, and MySQL `INTO OUTFILE` can all reach code execution once you're in — so cracked DB creds can mean a shell, not just a dump.

→ Copy-paste enumeration commands: [Cheatsheet → Service enumeration](cheatsheet#service-enumeration)
