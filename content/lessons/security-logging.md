---
slug: security-logging
title: "Security logging"
topic: logging-and-detection
kind: task
summary: "What security events to log (and what never to log), how to write structured JSON audit logs, and why synchronized UTC clocks and central storage matter."
goal: "Design structured JSON security logs that capture high-value audit events while scrubbing sensitive secrets and preventing log injection."
requires: [os-hardening-basics, web-trust-boundaries]
tags: [logging, owasp, monitoring, audit]
related: [siem-and-detection, project-cafe-web-hardening, incident-response-lifecycle]
---
## Why you need it

> **Key idea:** Without **good security logs**, you cannot tell whether Corner Café was breached, how the attacker got in, or what they touched.

**Security Logging and Alerting Failures** is **A09:2025** in the OWASP Top 10:2025. When a breach happens without logs, investigators are flying blind—and attackers often remain inside networks for weeks unnoticed.

## What to log—and what NEVER to log

> **Key idea:** Log **who did what, when, from where, and whether it succeeded**—and strictly exclude **secrets and payment data**.

| Always log | Never log |
|---|---|
| Login successes and failures (with reason & source IP) | Plaintext passwords or password hashes |
| MFA challenges, failures, and resets | Session cookies, JWTs, API keys, or OAuth tokens |
| Authorization failures (`403 Forbidden` / IDOR attempts) | Credit card numbers (PAN/CVV) or government IDs |
| Role, permission, and price/config changes | Full raw request bodies containing sensitive personal data |
| Account creation, lockouts, and password resets | Private encryption keys |

## Try it: structured JSON audit logging

Plain free-text logs (`"Failed login for user maya"`) are fragile to search and vulnerable to **log injection** (where a user submits a fake newline `\n` inside a username to forge a second log line). Structured **JSON** logs serialize newlines safely and let monitoring tools query fields instantly.

Look at a clean Python 3.11 security logger for Corner Café:

```python
# app/audit_log.py
from datetime import datetime, timezone
import json

def log_security_event(event: str, user: str, src_ip: str, **details) -> str:
    # Always use UTC ISO-8601 timestamps; never pass passwords or tokens in details
    record = {
        "ts": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
        "event": event,
        "user": user,
        "src_ip": src_ip,
        **details,
    }
    return json.dumps(record)
```

Verified output:

```json
{"ts": "2026-11-28T08:15:02Z", "event": "auth.login.failed", "user": "owner@cornercafe.example", "src_ip": "198.51.100.42", "reason": "invalid_password"}
```

## Synchronized clocks and tamper-resistant storage

> **Key idea:** Logs stored only on the compromised server are the **first thing an attacker deletes**—ship logs off-host in real time.

Follow **NIST SP 800-92** (*Guide to Computer Security Log Management*):

1. **Synchronize clocks with NTP in UTC:** if the web server's clock is 4 minutes off from the firewall's clock, reconstructing an attack timeline becomes a nightmare.
2. **Ship logs centrally in near real time:** forward logs off the web server to a separate, append-only log store or SIEM where the web server account has **write-only** permissions (cannot delete or edit past logs).
3. **Define retention:** keep security logs long enough to investigate slow breaches (often 90 days hot + 1 year archived, depending on compliance needs like PCI DSS 4.0.1).

> **You might think:** logging every HTTP header makes debugging security incidents easier.
>
> **Actually:** HTTP headers routinely contain `Authorization: Bearer ...` tokens and `Cookie: __Host-session=...` IDs. Logging raw headers turns your log system into a goldmine of live credentials.

## Common mistakes

- **Logging passwords or `Authorization` headers during failed logins.** Scrub secrets at the logger middleware so no developer can leak them accidentally.
- **Keeping logs only in `/var/log` on the web server.** An intruder who gains root on the server simply wipes `/var/log`.
- **Using local server time zones instead of UTC.** Daylight-saving shifts and mixed server time zones break incident timelines.

## Recap

- **OWASP A09:2025** highlights logging and alerting gaps that hide breaches.
- Log authentication, authorization denials, and privilege/config changes in **structured JSON** with **UTC timestamps** synchronized via NTP.
- **Never** log passwords, session IDs, tokens, API keys, or payment card data.
- Forward logs to a **centralized, tamper-resistant** store where the source server cannot erase them.

**You now know how to produce clean, safe security logs.** Next, lesson 16.2 shows how defenders turn millions of log lines into real alerts using **SIEM and detection engineering**.
