---
title: Active Directory attack path
parent: Concepts
---

# Active Directory attack path
{: .no_toc }

How one low-privileged domain user becomes Domain Admin. AD is the heart of most corporate networks — and most of the OSCP exam — so the attack path is worth knowing cold.

<details open markdown="block">
<summary>Contents</summary>
{: .text-delta }
1. TOC
{:toc}
</details>

---

{: .warning }
> Authorised labs only. These techniques against a domain you don't have written permission to test are criminal.

## What Active Directory is

Active Directory (AD) is Microsoft's directory service: one central database of every **user**, **computer** and **group** in an organisation, managed by one or more **Domain Controllers (DCs)**. You log in once and reach every resource you're allowed to — single sign-on built on **Kerberos** and **NTLM**.

That centralisation is the point *and* the problem: compromise the domain and you compromise everything joined to it. The goal of almost every AD attack is the **DC**, because the DC holds every password hash in the domain (in `NTDS.dit`).

## The shape of the attack

```
Foothold (one user/host)
      │  enumerate the domain
      ▼
Map users, groups, ACLs, sessions   ──►  BloodHound
      │  find a weakness in the graph
      ▼
Get credentials (roast / dump / reuse)
      │  move sideways
      ▼
Lateral movement (PtH, PsExec, WinRM)
      │  repeat until you land on, or control,
      ▼
Domain Controller  ──►  DCSync / dump NTDS  ──►  Domain Admin
```

## 1. Enumerate the domain

With any valid domain account — even the weakest — you can read most of the directory. The game-changer is **BloodHound**: it collects users, groups, sessions and permission relationships, then shows you the *shortest path* to Domain Admin as a graph.

```bash
nxc smb <DC> -u user -p pass --users --groups
bloodhound-python -u user -p pass -d domain.local -ns <DC> -c all
```

{: .lesson }
> AD is rarely broken by an exploit — it's broken by **misconfiguration**: excessive group membership, dangerous ACLs (one user can reset another's password), and credentials cached on machines they shouldn't be. BloodHound exists to surface exactly those paths.

## 2. Get more credentials

Several roads, often combined:

- **Kerberoasting / AS-REP roasting** — request crackable hashes for service and pre-auth-disabled accounts (see [Hashing & cracking](hashing-and-cracking#kerberos-roasting-for-crackable-hashes)).
- **Password spraying** — one common password against every user (avoids lockout from many passwords against one user).
- **Dumping local secrets** — admin on any host? Dump its SAM and LSASS for cached domain creds.

```bash
impacket-GetUserSPNs domain/user:pass -request      # Kerberoast
nxc smb <targets> -u users.txt -p 'Winter2026!' --continue-on-success  # spray
```

## 3. Move laterally

A credential or hash for an account that's local admin somewhere lets you execute code there — **without ever cracking the password** (pass-the-hash):

```bash
impacket-psexec domain/Administrator@<host> -hashes :<NT_hash>
evil-winrm -i <host> -u user -H <NT_hash>
impacket-wmiexec domain/user:pass@<host>
```

Each new host is a new enumeration vantage point — more sessions, more cached creds, closer to the DC.

## 4. Own the domain

Once you control an account with replication rights (or land on the DC itself), you pull **every** hash in the domain:

```bash
# DCSync — ask the DC to replicate password data to you
impacket-secretsdump domain/user:pass@<DC>
```

With the `krbtgt` hash you can forge a **Golden Ticket** — a Kerberos ticket for any user, valid until `krbtgt` is reset twice. That's total, persistent domain control.

## Why it keeps working

Flat trust, credential reuse, and over-permissioned accounts. The defences are the inverse: tiered admin (don't log domain admins into workstations), least privilege, strong service-account passwords (kills Kerberoasting), monitoring for replication from non-DCs, and regular `krbtgt` rotation.
