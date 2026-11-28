---
slug: command-injection-and-validation
title: "Command injection and input validation"
topic: injection
kind: task
summary: "How OS command injection happens when user input reaches a system shell, how to prevent it with argument-list APIs, and the real role of input validation."
goal: "Replace shell-invoking code with safe argument-list APIs and apply allow-list input validation as defense in depth."
requires: [sql-injection]
tags: [injection, command-injection, input-validation, owasp]
related: [sql-injection, cross-site-scripting]
---
## Why you need it

> **Key idea:** Passing user input into a **system shell** lets an attacker run arbitrary operating-system commands on your server.

Corner Café's operations dashboard includes a network diagnostic tool that checks whether a store's receipt printer IP is reachable. If a developer glues the user's IP string into `os.system("ping -c 1 " + host)`, an attacker submits `192.0.2.10; id` and the shell executes **both** `ping` and `id`.

This is the exact same root cause as SQL injection (lesson 10.1): mixing untrusted data into an interpreter's command string.

> **Command injection:** an attack where untrusted input injects shell metacharacters (such as `;`, `|`, `&&`, or `$()`) into a command string executed by an OS shell.

## Why shells are dangerous

> **Key idea:** A shell interprets punctuation like `;`, `|`, and `&&` as **command separators**—avoid invoking a shell whenever possible.

When you call `os.system(...)` or `subprocess.run(..., shell=True)`, Python hands your string to `/bin/sh` or `cmd.exe`. The shell parses operators before running any program.

Instead, pass the program and its arguments as a **list** with `shell=False` (the safe default in Python's `subprocess.run`). The OS launches the target binary directly and passes each list item as a literal argument—shell punctuation has zero special meaning.

## Try it

Compare the vulnerable shell call with the safe argument-list call plus strict IP validation (tested on Python 3.11):

```python
# app/printer_check_unsafe.py (vulnerable)
import os

def check_printer_unsafe(host: str) -> int:
    # VULNERABLE: shell interprets ';', '|', '&&', and backticks
    return os.system("ping -c 1 " + host)
```

```python
# app/printer_check_safe.py (fixed)
import ipaddress
import subprocess

def check_printer_safe(host: str) -> subprocess.CompletedProcess:
    # Defense in depth: allow only a valid IPv4/IPv6 address
    ip = str(ipaddress.ip_address(host))
    # Primary fix: argument list with shell=False (no shell invoked)
    return subprocess.run(
        ["ping", "-c", "1", ip],
        shell=False,
        capture_output=True,
        text=True,
        timeout=5,
    )
```

Passing `"192.0.2.10; echo INJECTED"` directly into a `subprocess.run(..., shell=False)` argument list prints the entire string as **one literal argument** without ever running `echo`:

```text
Received arg: 192.0.2.10; echo INJECTED
```

And with `ipaddress.ip_address(host)` added in front, `"192.0.2.10; echo INJECTED"` is rejected with `ValueError` before `subprocess.run` is even called.

## Same root cause across other interpreters

> **Key idea:** Whenever data crosses into **any** interpreter, use an API that separates **structure from values**.

- **NoSQL injection:** passing raw JSON objects into a MongoDB filter can inject query operators like `{"$ne": ""}`; validate expected scalar types (e.g., `isinstance(email, str)`).
- **Server-Side Template Injection (SSTI):** rendering untrusted user text as a template string (`Template(user_bio).render()`) executes template code; pass user text as a **template variable** instead.
- **Argument injection:** even without a shell, a user string starting with `-` (like `--output=/tmp/x`) can be parsed as a CLI flag by the target tool—insert `--` before user-supplied filenames or validate with an allow-list.

## The true role of input validation

> **Key idea:** **Allow-list input validation** is valuable **defense in depth**, never a substitute for parameterized APIs or output encoding.

> **Input validation:** checking incoming data at the trust boundary against expected type, length, range, or known-good patterns (**allow-list**).

| Approach | How it works | Verdict |
|---|---|---|
| **Allow-list** | Accept only known-good formats (e.g., valid IP address, `^[a-z0-9-]{1,30}$`, enum of drink sizes) | **Preferred**—fails closed on unexpected input |
| **Deny-list** | Try to strip or block "bad" characters (`;`, `'`, `<script>`) | **Fragile**—routinely bypassed with encoding or alternate syntax |

> **You might think:** strict input validation stops both SQL injection and XSS by itself.
>
> **Actually:** legitimate names like `O'Brien` contain an apostrophe, and math notes contain `<` and `>`. Validation alone cannot safely forbid every special character—**parameterized queries**, **safe OS APIs**, and **context-aware output encoding** (lesson 11.1) are what actually neutralize injection.

## Common mistakes

- **Using `subprocess.run(cmd_string, shell=True)` for convenience.** Always pass an argument list with `shell=False`—or better yet, use a native library (like Python's `socket` or `pathlib`) instead of spawning OS commands at all.
- **Relying on a character deny-list.** Blocking `;` misses `|`, `&&`, newline `\n`, and `$()`.
- **Forgetting argument injection (`-` flags).** Passing untrusted filenames to CLI tools without `--` or strict allow-listing lets attackers inject flags.

## Recap

- **Command injection** occurs when untrusted input is concatenated into a shell command (`os.system`, `shell=True`).
- Prevent it by preferring native libraries or passing argument lists with `shell=False`.
- Prefer **allow-list** validation over deny-lists, and treat validation as **defense in depth** alongside parameterized APIs and output encoding.

**You have finished chapter 10.** Next, chapter 11 moves into the browser and server-side web attacks: **XSS and CSP**, **CSRF**, and **SSRF & fail-safe error handling**.
