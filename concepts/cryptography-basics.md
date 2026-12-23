---
title: Cryptography basics
parent: Concepts
---

# Cryptography basics
{: .no_toc }

The crypto you actually need as a pentester — enough to know what you're looking at, why it's safe or broken, and how it connects to the [PQC project](../projects/pqc-vulnerability-assessor).

<details open markdown="block">
<summary>Contents</summary>
{: .text-delta }
1. TOC
{:toc}
</details>

---

## Three jobs, three tools

Cryptography solves three different problems, and mixing them up is a common source of confusion:

| Goal | Tool | Example |
|:-----|:-----|:--------|
| **Confidentiality** (keep it secret) | Encryption | AES, ChaCha20, RSA |
| **Integrity + authenticity** (prove who sent it, unchanged) | Signatures / MACs | RSA/ECDSA signatures, HMAC |
| **Fingerprinting** (one-way identity) | Hashing | SHA-256, bcrypt |

## Symmetric encryption

One shared secret key encrypts *and* decrypts. Fast, used for the bulk of data.

- **AES** is the standard (AES-256 for a comfortable margin). ChaCha20 is the modern stream alternative.
- **The hard part is key distribution** — both sides need the same key without an eavesdropper getting it. That's what asymmetric crypto solves.
- **Quantum note:** Grover's algorithm roughly *halves* symmetric strength, so AES-128 → ~64-bit effective. The fix is cheap: use AES-256.

## Asymmetric (public-key) encryption

A **key pair**: a public key you share freely and a private key you guard. What one locks, only the other unlocks.

- **Encrypt to someone:** use their public key; only their private key decrypts.
- **Sign something:** encrypt a hash with *your* private key; anyone verifies with your public key — proving it came from you and wasn't altered.
- **RSA** and **elliptic-curve (ECC)** are the workhorses. ECC gives the same security as RSA with much smaller keys.
- **This is the half quantum breaks.** Shor's algorithm factors/solves the discrete-log problems RSA and ECC rely on, in polynomial time — which is the entire reason post-quantum cryptography exists.

{: .lesson }
> Why it matters here: the asymmetric layer protects *key exchange* and *signatures* — the foundation under TLS, SSH and code signing. Break it and you can forge signatures and decrypt "secure" traffic. See [why PQC matters](../projects/pqc-vulnerability-assessor#why-post-quantum-cryptography-matters).

## Hashing

A one-way fingerprint — covered in depth in [Hashing, cracking & pass-the-hash](hashing-and-cracking). The essentials:

- **Fast hashes (MD5, SHA-1/256)** are for integrity, *not* password storage — they crack far too quickly.
- **Password hashes (bcrypt, scrypt, Argon2)** are deliberately slow and salted.
- **Salting** makes identical passwords hash differently, defeating precomputed (rainbow) tables.

## How TLS/HTTPS ties it together

A single HTTPS connection uses all three, which is a neat summary of the whole field:

1. **Asymmetric** — the handshake verifies the server's certificate (a signed public key) and safely agrees on a shared secret.
2. **Symmetric** — that shared secret keys AES for the actual data, because it's fast.
3. **Hashing/MAC** — every record carries an integrity check so tampering is detected.

The certificate is vouched for by a **Certificate Authority** in a chain of trust (PKI) up to a root your system already trusts.

## Where it goes wrong (what you'll actually exploit)

- **Weak/unsalted password hashes** → fast offline cracking.
- **Hardcoded keys / secrets in source** → decrypt or sign at will.
- **Bad randomness** → predictable keys, tokens or IVs.
- **Downgrade / old protocols** (SSLv3, weak ciphers) → interception.
- **Implementation bugs** — the algorithm is fine but the *code* leaks: timing side channels, missing checks, secrets not wiped from memory. This is precisely what the [PQC Vulnerability Assessor](../projects/pqc-vulnerability-assessor) hunts for, and why "quantum-safe maths" isn't the same as "safe implementation."

{: .tip }
> As an attacker you rarely *break* good crypto — you find where it was used wrong: a secret in a repo, a hash that's cheap to crack, a token you can predict, or a key left in memory.
