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

A ⭐ marks a quick, high-probability win. **(DC)** flags a strong Active Directory / Domain Controller indicator.

| Port | Service | First move |
|:-----|:--------|:-----------|
| **21** | FTP | Try `anonymous`/blank. `ls -la` for hidden files. Check the version for a known exploit. |
| **22** | SSH | Note the version. Got a key? `chmod 600` + `-i`. Creds? Spray carefully (lockout). |
| **23** | Telnet | Cleartext — grab the banner, try default creds. |
| **25 / 465 / 587** | SMTP | `VRFY`/`EXPN` user enumeration (`smtp-user-enum`). Open relay? |
| **53** | DNS | Zone transfer (`dig axfr`); hostname/domain enum. A DC runs DNS. |
| **69** | TFTP (UDP) | No auth — try reading/writing known filenames. |
| **79** | Finger | User enumeration (`finger user@host`) on old Unix. |
| **80 / 443** | HTTP(S) | Biggest surface. Fingerprint, dir-brute, vhosts, source, versions. Don't skip 443 just because 80 exists. |
| **88** | Kerberos | ⭐ **(DC)** AS-REP roast / Kerberoast. |
| **110 / 143** | POP3 / IMAP | Mail access — creds, read mailboxes for info. |
| **111 / 2049** | RPCbind / NFS | `showmount -e` for exports; `no_root_squash` → root. |
| **123** | NTP (UDP) | `ntpq` — host list, time (clock skew matters for Kerberos). |
| **135 / 139 / 445** | MSRPC / NetBIOS / SMB | Null session, list shares, `enum4linux-ng`; check SMBv1 / MS17-010. |
| **161 / 162** | SNMP (UDP) | Community `public`/`private` → `snmpwalk` dumps users, processes (with args!), software. |
| **389 / 636** | LDAP / LDAPS | **(DC)** Domain enum; anonymous bind? |
| **445** | SMB | ⭐ Shares, users, files, credential testing — see playbook below. |
| **464** | Kerberos pw-change | **(DC)** strong AD indicator. |
| **500** | IKE / IPsec (UDP) | `ike-scan` — VPN endpoint, aggressive-mode PSK capture. |
| **512 / 513 / 514** | r-services | `rexec`/`rlogin`/`rsh` — trust-based login, `.rhosts` abuse. |
| **515** | LPD | Old print daemon — known RCE exploits. |
| **548** | AFP | Apple file sharing — enumerate shares. |
| **554** | RTSP | Cameras/streams — default creds. |
| **593** | RPC over HTTP | Windows / RPC endpoint mapper. |
| **623** | IPMI (UDP) | ⭐ BMC hash dump (`msf ipmi_dumphashes`) — crack offline. |
| **873** | rsync | Anonymous modules — `rsync rsync://host/` to list, then pull files. |
| **1099** | Java RMI | `BaRMIe` / ysoserial deserialization → RCE. |
| **1433 / 1434** | MSSQL (1434 UDP browser) | `impacket-mssqlclient`; `xp_cmdshell` → RCE if sysadmin; linked servers. |
| **1521** | Oracle TNS | `odat` to enumerate SIDs and creds. |
| **1723** | PPTP | VPN endpoint — weak MS-CHAPv2. |
| **2049** | NFS | List/mount exports; `no_root_squash` → drop a SUID root shell. |
| **2121 / 2222** | FTP / SSH (alt) | Same as 21/22 — services love non-standard ports. |
| **2375 / 2376** | Docker API | Exposed API = run a container mounting `/` → host root. |
| **3000** | Node / Grafana | App or Grafana (CVE-2021-43798 LFI). |
| **3268 / 3269** | LDAP Global Catalog (/SSL) | **(DC)** forest-wide directory. |
| **3306** | MySQL | Creds; `LOAD_FILE` / `INTO OUTFILE` for read/write. |
| **3389** | RDP | `xfreerdp` with found creds; check BlueKeep on old boxes. |
| **4444 / 1337** | Common shell ports | A listener here often means someone else's shell / backdoor. |
| **5000** | HTTP (Flask) / UPnP | Dev web apps, Werkzeug debug console → RCE. |
| **5060 / 5061** | SIP | VoIP — user/extension enumeration. |
| **5432** | PostgreSQL | Creds; `COPY ... FROM PROGRAM` → RCE on modern versions. |
| **5555** | Android ADB | `adb connect` → shell, often root. |
| **5601** | Kibana | Known RCE in older versions; data via Elasticsearch. |
| **5672 / 15672** | AMQP / RabbitMQ mgmt | Default `guest:guest` on the management UI. |
| **5900 / 5901** | VNC | Remote desktop — default/no password, `vncviewer`. |
| **5985 / 5986** | WinRM (HTTP/HTTPS) | ⭐ `evil-winrm` with creds **or an NT hash** → clean shell. |
| **6000** | X11 | Open display → keylog, screenshot the session. |
| **6379** | Redis | Often no auth — write an SSH key / webshell via `CONFIG SET`. |
| **6667** | IRC | Botnet C2 / old `UnrealIRCd` backdoor. |
| **7001** | WebLogic | Deserialization RCE (several CVEs). |
| **8009** | AJP (Tomcat) | Ghostcat (CVE-2020-1938) — file read / RCE. |
| **8080 / 8000 / 8180 / 8081** | HTTP-alt | Admin consoles, Tomcat (`/manager` → WAR → RCE), Jenkins, proxies. |
| **8443 / 8834** | HTTPS-alt / Nessus | TLS admin apps, management panels. |
| **8888 / 8000** | Jupyter / web | Jupyter notebook → terminal → RCE. |
| **9000** | PHP-FPM / SonarQube | FastCGI RCE; app admin. |
| **9090** | Prometheus / Cockpit | Metrics, or a Linux web admin console. |
| **9200 / 9300** | Elasticsearch | Unauth cluster → dump indices; old-version RCE. |
| **9389** | AD Web Services | **(DC)** strong Active Directory indicator. |
| **10000** | Webmin | Known RCE (CVE-2019-15107); Linux admin. |
| **11211** | Memcached | Unauth — `stats`, dump cached keys. |
| **27017 / 27018** | MongoDB | Unauthenticated access → dump collections. |
| **50000** | SAP / DB2 | Enterprise app — version-specific exploits. |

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
