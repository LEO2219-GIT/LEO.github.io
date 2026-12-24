---
title: SQL injection deep-dive
parent: Concepts
---

# SQL injection deep-dive
{: .no_toc }

A close read of the classic **authentication-bypass payload list** — what each pattern does and why — plus the full taxonomy of SQL injection types.

<details open markdown="block">
<summary>Contents</summary>
{: .text-delta }
1. TOC
{:toc}
</details>

---

{: .warning }
> These payloads are for login forms on applications you own or are authorised to test. Running them against anyone else's site is illegal.

## The core idea

A login form usually builds a query like this behind the scenes:

```sql
SELECT * FROM users WHERE username = '<you>' AND password = '<you>';
```

The app pastes your input straight into the string. If it doesn't sanitise, **your input can change the query's logic instead of being treated as data.** Authentication bypass works by making the `WHERE` clause always true, or by commenting the password check out of existence. If the query returns any row, you're "logged in."

## Reading the payload list

### 1. Probes — "is it even injectable?"

```
'    "    &    ^    *
```

A lone quote is the universal test. If `username='admin'...` becomes `username='''...`, the extra quote breaks the SQL syntax and the app throws a database error or behaves oddly. **An error from a single quote is the tell that input reaches the query unescaped.** The `&`, `^`, `*` probes catch other parsers and injection contexts.

### 2. Tautologies — "make the condition always true"

```
or 1=1
' or '1'='1
" or "1"="1
or true--
```

These inject a condition that is *always* true. The query becomes:

```sql
... WHERE username='' OR '1'='1' AND password='...';
```

`'1'='1'` is always true, so the `WHERE` matches every row — the database returns users, and the app logs you in (usually as the first user). `1=1` is the quote-free version for numeric fields.

### 3. Comment terminators — "delete the password check"

```
admin' --
admin' #
admin'/*
```

The goal is to log in as a *specific* user (`admin`) and throw away everything after. SQL comment markers do that:

| Marker | Database | Effect |
|:-------|:---------|:-------|
| `-- ` (trailing space!) | Most (MySQL, MSSQL, Postgres) | Comment to end of line |
| `#` | MySQL | Comment to end of line |
| `/*` | MySQL / others | Start of block comment |

```sql
SELECT * FROM users WHERE username='admin' -- ' AND password='...';
```

Everything from `--` onward is ignored, so the password check vanishes and you're `admin` without knowing the password.

{: .tip }
> In MySQL the `--` comment **requires a space or control char after it** (`-- `), which is why some list entries look like `-- -`. The trailing `-` or space keeps it valid.

### 4. Quote style: `'` vs `"`

The list duplicates everything in single and double quotes:

```
admin' or '1'='1      ← app wrote  username='...'
admin" or "1"="1      ← app wrote  username="..."
```

You don't know whether the developer wrapped your input in single or double quotes, so you try both. One of them matches how the query was written and the breakout succeeds.

### 5. Parenthesis matching

```
') or ('1'='1
')) or (('x'))=(('x
") or ("1"="1
```

Sometimes the query wraps your input in parentheses:

```sql
... WHERE (username='<you>') AND ...
```

A bare `' or '1'='1` would leave an unbalanced `(` and error out. You add `)` to close the app's open paren, inject your `OR`, then `(` to re-balance so the rest of the query still parses. The `))`/`((` variants handle queries with nested parentheses.

### 6. The odd-looking ones

```
' or ''-'
' or ''&'
1' or 1.e(1) or '1'='1
```

These are **alternative tautologies and filter-evasion** tricks. `''-'`, `''&'` and `''*'` exploit implicit type-casting: strings get coerced to numbers (`''` → `0`), and the arithmetic (`-`, `&`, `*`) still evaluates to something the engine treats as truthy in context. `1.e(1)` is a float/expression trick to slip a tautology past naive keyword filters looking for `1=1`. You rarely need these until a WAF is blocking the obvious payloads.

### 7. The UNION auth-bypass — injecting a fake user

```
1234 ' AND 1=0 UNION ALL SELECT 'admin', '81dc9bdb52d04dc20036dbd8313ed055
```

This is the cleverest entry. It doesn't bypass the logic — it **manufactures a login row of your own**:

- `AND 1=0` makes the original query return *nothing* (discards all real rows).
- `UNION ALL SELECT 'admin', '<hash>'` appends one attacker-controlled row: username `admin`, password-hash column set to a hash *you* know.
- `81dc9bdb52d04dc20036dbd8313ed055` is the **MD5 of `admin`**.

So the app compares the password you type (`admin`) against the hash in "its" result — which is the hash you injected — and they match. You log in as admin, password `admin`. (This needs the right column count/order, hence the two-column `SELECT`.)

## Driving it with Burp Intruder

Burp **Intruder** automates sending the whole list. The attack type matters:

| Attack type | How it works | Use for |
|:------------|:-------------|:--------|
| **Sniper** | One payload set, one position at a time | A single field (just username) |
| **Battering ram** | One payload set, same value in *all* positions at once | Same bypass string into username **and** password together |
| **Pitchfork** | Multiple payload sets, iterated **in lockstep** (1st with 1st, 2nd with 2nd…) | Pairing a username list with a password list |
| **Cluster bomb** | Multiple payload sets, **every combination** | Brute forcing user × pass |

For this auth-bypass list, mark both the username and password parameters as positions and run **pitchfork** with the same list loaded on both — each request drops the same bypass string into both fields in parallel. Watch the **response length / status code** column: the request that logs in stands out as a different size (a redirect, a dashboard, a set-cookie) from all the failures.

{: .lesson }
> Don't just fire the list blind. Send one request to Repeater first, add a single `'`, and read the response. If it errors or changes, *then* unleash Intruder — and sort results by response length to spot the win instantly.

## The types of SQL injection

Auth bypass is just one use. SQLi is categorised by **how the data comes back to you**:

### In-band (classic) — the answer comes back in the response

- **Error-based** — provoke database errors that leak data in the error message. Fast when the app shows SQL errors.
- **UNION-based** — use `UNION SELECT` to append the results of *your* query (other tables, columns) to the app's output. The workhorse for dumping databases.

### Inferential (blind) — no data returned, so you ask yes/no questions

- **Boolean-based** — inject a condition and watch whether the page changes (a product appears or doesn't). True/false, one bit at a time: `AND SUBSTRING(password,1,1)='a'`.
- **Time-based** — when even the page doesn't change, make the *database* pause: `' OR IF(1=1, SLEEP(5), 0)-- ` (MySQL) or `'; WAITFOR DELAY '0:0:5'-- ` (MSSQL). A slow response = true. Painfully slow, but works when nothing else does.

### Out-of-band (OOB) — the answer comes back through a *different* channel

When there's no visible output and no timing signal, make the database connect *out* to a server you control (DNS or HTTP), smuggling data in the request — e.g. MySQL `LOAD_FILE`/UDF, MSSQL `xp_dirtree`, Oracle `UTL_HTTP`. Rare, but the fallback when in-band and blind both fail.

### Beyond login: what SQLi gets you

- **Read any table** — dump users, hashes, secrets (then [crack them](hashing-and-cracking)).
- **Read/write files** — MySQL `INTO OUTFILE` to drop a webshell; `LOAD_FILE` to read `/etc/passwd`.
- **Command execution** — MSSQL `xp_cmdshell`, PostgreSQL `COPY ... FROM PROGRAM` → a full shell.

## The fix, in one line

**Parameterised queries (prepared statements)** — the database treats your input strictly as data, never as query structure, so none of the above can change the query's meaning. Input validation and least-privilege DB accounts are defence in depth; parameterisation is the actual fix.

→ Payloads & `sqlmap`: [Cheatsheet → Web exploitation](../cheatsheet#web-exploitation) · context: [Web vulnerabilities](web-vulnerabilities#sql-injection-sqli)
