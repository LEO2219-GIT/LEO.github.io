---
title: Tools
nav_order: 8
---

# The toolkit
{: .no_toc }

The tools I actually reach for, grouped by phase, with one line on *what it's for* and *when I pick it over the alternatives*. Commands live in the [Cheatsheet](cheatsheet); this page is for picking the right tool.

<details open markdown="block">
<summary>Contents</summary>
{: .text-delta }
1. TOC
{:toc}
</details>

---

## Scanning & discovery

| Tool | What it's for | When I reach for it |
|:-----|:--------------|:--------------------|
| **nmap** | Port scanning, service/version detection, NSE scripts | Always first. `-p-` then `-sC -sV`. |
| **rustscan** | Very fast port discovery, hands off to nmap | When a full `-p-` nmap is too slow |
| **masscan** | Internet-scale SYN scanning | Large ranges, not single boxes |
| **autorecon** | Orchestrates enumeration across all open ports | Fire-and-forget while I read results |

## Web

| Tool | What it's for | When I reach for it |
|:-----|:--------------|:--------------------|
| **feroxbuster** | Recursive content/directory brute force | My default dir buster — fast, recursive |
| **gobuster** | Directory, DNS and vhost brute force | Simple, reliable; good for vhosts |
| **ffuf** | General-purpose fuzzer (params, vhosts, headers) | Anything that needs a `FUZZ` keyword |
| **Burp Suite** | Intercepting proxy, repeater, intruder | Inspecting/replaying requests by hand |
| **nikto / whatweb** | Quick server misconfig + tech fingerprint | First look at an unknown web app |
| **sqlmap** | Automated SQL injection and extraction | A confirmed/suspected injectable param |
| **wpscan** | WordPress-specific enumeration | Any WordPress target |

## Credentials & hashes

| Tool | What it's for | When I reach for it |
|:-----|:--------------|:--------------------|
| **hydra** | Online brute force across many protocols | Login forms, SSH, FTP guessing |
| **john the ripper** | Offline cracking, great format support | `*2john` conversions, odd hash types |
| **hashcat** | GPU-accelerated offline cracking | Big wordlists, rules, Kerberos hashes |
| **hashid** | Identify a hash's algorithm | Before cracking anything |
| **CeWL** | Build a wordlist from a target's website | Bespoke passwords tied to the org |

## Exploitation & shells

| Tool | What it's for | When I reach for it |
|:-----|:--------------|:--------------------|
| **searchsploit** | Offline exploit-db search | Match a version → known exploit |
| **msfvenom** | Generate payloads/shellcode | Reverse shells, BOF shellcode |
| **Metasploit** | Exploit framework + handlers | Allowed on labs; limited on the OSCP exam |
| **netcat / ncat** | Listener and raw connections | Catching shells, banner grabbing |
| **pwncat-cs** | Smart listener (auto TTY, file transfer) | A nicer shell-catcher than bare nc |

{: .warning }
> Know your rules of engagement. The OSCP exam restricts Metasploit to a single use — practise the manual path so you're not dependent on it.

## Privilege escalation

| Tool | What it's for | When I reach for it |
|:-----|:--------------|:--------------------|
| **linPEAS / winPEAS** | Automated local enumeration | First thing after landing a shell |
| **pspy** | Watch processes/cron without root | Spotting scheduled jobs and their commands |
| **GTFOBins** | Abuse recipes for Unix binaries | Any unusual SUID / `sudo -l` entry |
| **LOLBAS** | Living-off-the-land Windows binaries | Windows, download/exec without tooling |
| **Priv2Admin** | Windows privilege → SYSTEM map | Reading `whoami /priv` output |

## Windows & Active Directory

| Tool | What it's for | When I reach for it |
|:-----|:--------------|:--------------------|
| **netexec** (ex-crackmapexec) | Spray/enumerate SMB/WinRM/MSSQL at scale | Testing creds across many hosts |
| **impacket** | psexec, wmiexec, secretsdump, Kerberos | The AD swiss-army kit |
| **evil-winrm** | Interactive WinRM shell (password or hash) | Clean shell once I have creds/hash |
| **BloodHound** | Graphs AD attack paths | Finding the route to Domain Admin |
| **mimikatz** | Dump creds/tickets from memory | Post-exploitation on Windows |
| **Responder** | Poison LLMNR/NBT-NS, capture hashes | Getting a first foothold on a network |

## Pivoting & transfer

| Tool | What it's for | When I reach for it |
|:-----|:--------------|:--------------------|
| **chisel** | SOCKS/port tunnel over HTTP | Pivoting when there's no SSH |
| **ligolo-ng** | Pivot that presents a real interface | Cleaner than proxychains for deep pivots |
| **proxychains** | Route tools through a SOCKS proxy | Using a pivot with non-proxy-aware tools |
| **impacket-smbserver** | Instant SMB share | Moving files to/from Windows |

{: .tip }
> Don't collect tools you can't drive. Three or four you know deeply beat twenty you've only read about — the exam rewards fluency, not breadth.
