---
title: Linux privilege escalation
parent: Concepts
---

# Linux privilege escalation
{: .no_toc }

You have a shell as a low-privileged user. This is the map of how that becomes root — every common vector, what makes it exploitable, and how to spot it.

<details open markdown="block">
<summary>Contents</summary>
{: .text-delta }
1. TOC
{:toc}
</details>

---

## The mindset

Root is almost never a single magic exploit. It's a **misconfiguration** or a **trusted thing you can tamper with** — a program root runs, a file root reads or writes, a credential root left lying around. Enumerate thoroughly, then match what you found to one of the vectors below. Run `linpeas.sh`, but understand each finding yourself.

```bash
id; sudo -l; uname -a           # who am I, what can I sudo, which kernel
find / -perm -4000 -type f 2>/dev/null   # SUID
getcap -r / 2>/dev/null                  # capabilities
```

## sudo rules

`sudo -l` lists what you may run as another user (often root), sometimes with no password.

- **A listed binary** → check [GTFOBins](https://gtfobins.github.io/); many (`vim`, `find`, `less`, `awk`, `python`, `tar`) can spawn a shell.
- **A script in a writable path** → edit it, then run it as root. The classic "the location is the vulnerability" bug (see the [Walla writeup](../boxes/walla)).
- **`LD_PRELOAD` / `LD_LIBRARY_PATH` preserved** (`env_keep`) → load a malicious shared library.
- **Wildcards** in a root cron/sudo command → argument-injection tricks (e.g. `tar` checkpoint actions).

## SUID / SGID binaries

A SUID binary runs as its *owner* (often root) no matter who launches it. An unusual one is a red flag.

- **Known binary** → GTFOBins has the SUID breakout one-liner.
- **Custom binary** → reverse it or run `strings`; look for it calling another program *by name* (not absolute path) → **PATH hijack**: put your own `id` or `service` earlier in `$PATH`.

```bash
# PATH hijack example
export PATH=/tmp:$PATH
echo -e '#!/bin/bash\n/bin/bash -p' > /tmp/<called-name>; chmod +x /tmp/<called-name>
/path/to/suid-binary
```

## Linux capabilities

Finer-grained than SUID. `cap_setuid` on a binary like `python` is game over:

```bash
getcap -r / 2>/dev/null
# python with cap_setuid+ep:
./python -c 'import os; os.setuid(0); os.system("/bin/bash")'
```

## Cron jobs

Scheduled tasks often run as root. If you can influence *what* runs, you win.

- **Writable script** that a root cron executes → edit it.
- **Writable directory in a wildcard** job → drop a file it'll pick up.
- Use **`pspy`** to watch processes/cron fire without root — it reveals jobs not in your crontab.

## Writable sensitive files

- **`/etc/passwd` writable** → add a root user with a known password hash (`openssl passwd`).
- **`/etc/shadow` readable** → crack root's hash offline.
- **Writable service unit / init script** → it runs as root on restart.
- **A root-owned script sourced by root's shell** (`.bashrc`, profile.d).

## Group memberships

```bash
id    # which groups am I in?
```

- **`docker`** → mount the host filesystem into a container as root: `docker run -v /:/mnt -it alpine chroot /mnt sh`.
- **`lxd`/`lxc`** → similar container escape to the host.
- **`disk`** → raw read/write of the disk device → read any file.
- **`adm`** → read logs (often full of leaked creds).

## NFS: no_root_squash

If the target exports a share with `no_root_squash`, a file you create *as root on your own box* stays root-owned on the target.

```bash
showmount -e TARGET
# mount it, drop a SUID root shell, run it on the target
```

## Kernel exploits — last resort

An old kernel (`uname -r`) may have a public local-root exploit (DirtyCow, DirtyPipe, PwnKit via `pkexec`). Powerful but **risky** — a bad one panics the box. Exhaust the config-based vectors above first; try kernel exploits only when enumeration is genuinely dry, and know what the exploit does.

## Credentials everywhere

Before anything clever, just *look*:

```bash
cat ~/.bash_history; cat ~/.ssh/id_rsa
grep -riE 'password|passwd|secret|api[_-]?key' /var/www 2>/dev/null
cat /var/www/**/config*.php 2>/dev/null        # DB creds → reuse for su
```

{: .lesson }
> The fastest real-world privesc isn't an exploit — it's a **reused password** found in a config file or history, used with `su`. Always loot for creds before reaching for a kernel exploit.

→ Commands: [Cheatsheet → Linux privesc](../cheatsheet#linux-privilege-escalation) · reference: [GTFOBins](https://gtfobins.github.io/)
