---
title: Nessus guide
nav_order: 14
---

# Nessus guide
{: .no_toc }

[Nessus](https://www.tenable.com/products/nessus) is Tenable's **vulnerability scanner** — it probes hosts against a huge database of checks and tells you which known vulnerabilities, misconfigurations and missing patches each one has. It's a *vulnerability assessment* tool, not an exploitation framework: it finds and rates weaknesses; you (or another tool) confirm and exploit them.

<details open markdown="block">
<summary>Contents</summary>
{: .text-delta }
1. TOC
{:toc}
</details>

---

{: .warning }
> Scan only hosts you own or are authorised to test. A Nessus scan is loud, intrusive, and unmistakable in logs. **It is also not permitted on the OSCP exam** (automated vulnerability scanners are banned) — treat it as a learning and real-engagement tool, and practise the manual enumeration on this site for the exam.

## Editions & setup

| Edition | Cost | Scope |
|:--------|:-----|:------|
| **Essentials** | Free (non-commercial) | A handful of IPs (≈5 on current versions; older ones allowed 16), plugin feed slightly delayed |
| **Essentials Plus / Professional** | Paid | More/unlimited IPs, compliance & audit templates, no feed delay |
| **Expert** | Paid | Adds external attack-surface and web-app features |

Essentials is the one to learn on — free for students and home labs.

```
# After install, the web UI runs over HTTPS:
https://localhost:8834
```

Register for an activation code, let it download **plugins** on first run (this takes a while — it's fetching the entire check database), create an admin account, and you're ready.

## How Nessus is built — the core concepts

Understanding these five words makes the whole tool make sense:

| Concept | What it is |
|:--------|:-----------|
| **Plugin** | A single vulnerability check, written in Tenable's NASL language. Each has an ID and maps to CVEs. ~200,000+ of them. |
| **Plugin family** | Plugins grouped by topic — *Windows*, *Web Servers*, *Databases*, *FTP*, *CGI abuses*, etc. You can enable/disable whole families. |
| **Policy** | A reusable, saved scan configuration (which plugins, ports, credentials, performance). Build once, scan many. |
| **Scan** | A policy pointed at specific targets and run. Produces results. |
| **Severity** | Each finding is rated by CVSS: **Critical → High → Medium → Low → Info**. |

## Types of scan (the function templates)

When you click **New Scan**, Nessus offers *templates* — pre-built policies for a purpose. They fall into four groups:

### Discovery

- **Host Discovery** — a light ping/port sweep to find live hosts and open ports. Run this *first* to map a range before committing to a heavy scan. (Nessus's version of `nmap -sn`.)

### Vulnerability

- **Basic Network Scan** — the everyday scan: a broad sweep of common vulnerabilities across all services on a host. Your default.
- **Advanced Scan** — the same engine with **every setting exposed** — hand-pick plugins, ports, timing. For when you need full control.
- **Advanced Dynamic Scan** — like Advanced, but you select plugins by a **filter** (e.g. "all plugins with CVSS ≥ 7") instead of a fixed list, so new matching plugins are included automatically.
- **Web Application Tests** — focuses the web-app plugins (injection, XSS, outdated components) on HTTP/HTTPS services.
- **Credentialed Patch Audit** — logs in with supplied credentials and checks which patches are missing (see below).
- **Malware Scan** — looks for known-bad files, processes and registry artefacts.

### Compliance & audit *(Professional+)*

- **Policy Compliance / Configuration Audit** — checks hosts against a hardening benchmark (CIS, DISA STIG) using an uploaded `.audit` file.
- **PCI DSS / SCAP & OVAL** — regulatory and standardised-content audits.

### Specialty / targeted

- Templates that hunt a **single high-profile vulnerability** (e.g. a Log4Shell, Spectre/Meltdown, or ransomware-specific check) — handy to sweep a fleet for one CVE fast.
- **Mobile Device Scan** — pulls device data via an MDM/Exchange connector.

{: .tip }
> Start with **Host Discovery** to find what's alive, then run a **Basic Network Scan** on the live hosts. Reach for **Advanced** only when you need to tune plugins or ports.

## Credentialed vs non-credentialed — the big one

This single choice changes result quality more than anything else.

- **Non-credentialed (remote):** Nessus scans from the outside like an attacker — banners, exposed services, network-facing flaws. Useful, but limited, and prone to guessing a version from a banner (false positives).
- **Credentialed (authenticated):** you give Nessus login creds (**SSH** for Linux, **SMB/Windows** for Windows, or database/API creds). It logs in and reads installed software and patch levels directly. This is **far more accurate and thorough** — it sees the missing patches a remote scan can only guess at, with far fewer false positives.

Add credentials under a scan's **Credentials** tab (SSH key or password, Windows account, etc.). Real vulnerability-management programmes almost always scan credentialed.

## A scan, start to finish

1. **New Scan → pick a template** (Host Discovery, then Basic Network Scan).
2. **Settings → Targets** — enter IPs, ranges (`192.168.1.1-50`) or CIDR (`192.168.1.0/24`).
3. **Credentials** — add SSH/Windows creds for a credentialed scan (strongly recommended).
4. *(Optional)* **Plugins / Advanced** — trim families or set a port range to speed things up.
5. **Save**, then **Launch** (▶). Watch progress per host.
6. **Review** — results sorted by severity, grouped by host and by vulnerability.
7. **Export** a report.

## Reading the results

Nessus lists findings **worst-first** (Critical → Info). For each one you get the description, affected hosts, the **CVE(s)**, a **CVSS score**, the **plugin output** (the evidence it found), and a **remediation** (usually "apply patch X" or "change setting Y").

{: .lesson }
> **Verify before you believe it.** A scanner *infers* — a Critical based on a version banner may be a false positive if the vendor back-ported a fix. On an engagement you confirm each real finding manually (that's the gap the [PQC project](projects/pqc-vulnerability-assessor) tackles for AI findings: an assertion isn't proof until something independent confirms it). Nessus points you at *where* to look; it doesn't prove exploitability.

The **Info** findings are not noise — they're free reconnaissance: detected software versions, open ports, certificates, SMB shares. Read them.

## Reporting & export

Export from a completed scan:

- **`.nessus`** — XML, the native format; re-import or feed to other tools.
- **PDF / HTML** — human-readable reports (executive summary or detailed).
- **CSV** — findings as rows, great for tracking remediation in a spreadsheet.

## Where it fits

In the [methodology](methodology), Nessus belongs in **enumeration / discovery** — it's breadth, fast. In [MITRE ATT&CK](mitre-attack) terms it's **Active Scanning: Vulnerability Scanning ([T1595.002](https://attack.mitre.org/techniques/T1595/002/))**.

| Nessus | nmap |
|:-------|:-----|
| Vulnerability *assessment* — "which known CVEs are here?" | Port/service *discovery* — "what's open and what version?" |
| Huge plugin database, credentialed depth, reports | Fast, precise, scriptable (NSE), scalable |
| Loud, heavyweight, commercial | Lightweight, free, exam-legal |

They complement each other: `nmap` maps the surface fast and precisely; Nessus does the broad known-vulnerability sweep. For OSCP, lean on [nmap](nmap) and manual enumeration — Nessus is for real-world vulnerability management, where its credentialed scanning and reporting are exactly what's wanted.

→ Related: [Nmap reference](nmap) · [Ports & services](ports-and-services) · [Methodology](methodology)
