---
title: Hashing, cracking & pass-the-hash
parent: Concepts
---

# Hashing, cracking & pass-the-hash
{: .no_toc }

Why stealing a password *hash* is often just as good as stealing the password itself.

<details open markdown="block">
<summary>Contents</summary>
{: .text-delta }
1. TOC
{:toc}
</details>

---

## What a hash is

A cryptographic hash is a **one-way** function: it turns any input into a fixed-size fingerprint, and you can't reverse the fingerprint back into the input. Systems store the hash of your password, not the password. When you log in, they hash what you typed and compare fingerprints — so (in theory) a stolen database leaks only hashes, not passwords.

```
password123  ──SHA-256──▶  ef92b778bafe771e89245b89ecbc08a44a4e166c06659911881f383d4473e94f
```

Change one character and the output changes completely. Same input always gives the same output — which is exactly the property an attacker exploits.

## How hashes get cracked

You can't reverse a hash, but you *can* guess. Hash your guesses, compare to the target, and when two fingerprints match, you've found the input.

- **Dictionary attack** — hash every word in a wordlist (`rockyou.txt` and friends). Fast, and devastating against human-chosen passwords.
- **Brute force** — try every combination up to some length. Guaranteed eventually, impractical past ~8 random characters.
- **Rule-based** — mutate dictionary words the way humans do (`Password` → `P@ssw0rd!`). The sweet spot.
- **Rainbow tables** — precomputed hash→input lookups, defeated by *salting*.

```bash
hashid '<hash>'                                   # identify the algorithm first
hashcat -m 0 hash.txt rockyou.txt                 # -m 0 = MD5, 1000 = NTLM, 1800 = sha512crypt
john --wordlist=rockyou.txt --rules hash.txt
```

{: .lesson }
> This is exactly where **AI raises the stakes** (see the [PQC project](../projects/pqc-vulnerability-assessor#where-ai-comes-in-cracking-the-implementations-not-just-the-maths)). Tools like PassGAN learn the *patterns* humans use and guess smarter than brute force — but gain almost nothing against a *truly random* secret. Long + random is the defence AI can't shortcut.

### Why salting matters

A **salt** is a random value added to each password before hashing, so identical passwords produce different hashes. It doesn't stop single-target cracking, but it breaks rainbow tables and stops an attacker cracking every reused password at once. A fast hash (MD5, SHA-1) with no salt is a gift; a slow salted hash (bcrypt, sha512crypt) is the point.

## Windows: NTLM and the hash *is* the credential

Windows stores local password hashes as **NTLM** in the SAM database, and domain hashes in **NTDS.dit** on the domain controller. The critical quirk:

> For NTLM authentication, the system proves you know the password by using the **hash itself** — never the plaintext. So possessing the hash is enough to authenticate. You don't need to crack it.

This is **pass-the-hash**. Dump the hash, then hand it straight to a login tool:

```bash
# Dump hashes (needs admin/SYSTEM or SeBackupPrivilege — see the cheatsheet)
impacket-secretsdump -sam SAM -system SYSTEM LOCAL

# Authenticate with the NT hash, no cracking required
evil-winrm -u Administrator -H <NT_hash> -i <IP>
impacket-psexec Administrator@<IP> -hashes :<NT_hash>
```

That's why dumping the SAM or NTDS (the [SeBackupPrivilege worked example](../cheatsheet#worked-example-sebackupprivilege--domain-hashes)) is so powerful — the loot is directly usable.

## Kerberos: roasting for crackable hashes

In an Active Directory domain, two Kerberos quirks hand you crackable material:

- **Kerberoasting** — any domain user can request a service ticket for an account that has a Service Principal Name. Part of that ticket is encrypted with the service account's password hash, so you can crack it offline.
- **AS-REP roasting** — accounts with "Kerberos pre-authentication" disabled will hand out an encrypted blob to *anyone*, again crackable offline.

```bash
impacket-GetUserSPNs domain/user:pass -request          # Kerberoast → $krb5tgs
impacket-GetNPUsers domain/ -usersfile users.txt -no-pass  # AS-REP → $krb5asrep
hashcat -m 13100 tgs.txt rockyou.txt                    # 18200 for AS-REP
```

## Defence, in one line

Long, random, unique passwords (a manager generates them); slow salted hashing server-side; and multi-factor so a cracked or stolen hash isn't enough on its own.
