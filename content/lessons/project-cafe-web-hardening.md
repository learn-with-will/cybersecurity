---
slug: project-cafe-web-hardening
title: "Project: the hardened Corner Café web stack"
topic: logging-and-detection
kind: build
summary: "Apply Track 2 by fixing four real vulnerabilities in Corner Café's ordering web service: SQLi, XSS + CSP, hardened cookies + HSTS, and scrubbed JSON security logging."
goal: "Harden a web endpoint against SQL injection, XSS, insecure cookies/headers, and leaky logging, and verify every fix automatically."
requires: [siem-and-detection]
tags: [project, web-security, hardening, sql-injection, xss, logging]
related: [sql-injection, cross-site-scripting, sessions-and-cookies, security-logging]
---
## What you'll build

> **Key idea:** Real web defense layers **parameterized queries**, **output encoding**, **strict browser headers**, and **scrubbed audit logs** together.

Corner Café's beta ordering service has four Track 2 flaws discovered before launch:

```text
Corner Café Web Stack Hardening (Track 2)
├── 1. Drink search SQL query       -> Parameterized sqlite3 query (Ch 10)
├── 2. Customer review rendering    -> HTML output encoding + CSP  (Ch 11)
├── 3. Session cookie & HTTPS       -> __Host- flags + HSTS header (Ch 12–13)
└── 4. Failed-login audit logging   -> Scrubbed UTC JSON log       (Ch 16)
```

You will write the hardened Python module `cafe_hardened.py` and run a self-check script confirming all four defenses pass.

## Steps

**Step 1. Fix the drink lookup query.** Replace string concatenation (`"... WHERE name = '" + name + "'"`) with a parameterized `sqlite3` query using `?` and a 1-element tuple `(name,)`.

**Step 2. Encode customer reviews before rendering.** Wrap review text with `html.escape(text, quote=True)` so `<script>alert("xss")</script>` displays as harmless literal text.

**Step 3. Build hardened HTTP response headers.** Return a dictionary of security headers containing:
- `Content-Security-Policy` blocking inline scripts and framing (`default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'`)
- `Strict-Transport-Security` (`max-age=31536000; includeSubDomains`)
- `Set-Cookie` using `__Host-session=<random>; HttpOnly; Secure; SameSite=Lax; Path=/`

**Step 4. Emit a safe JSON login-failure log.** Write `format_auth_failure(user, src_ip, reason)` that outputs single-line JSON with a UTC timestamp and **never** accepts or prints a password or session token.

**Step 5. Run the automated verification checks.** Confirm that `' OR '1'='1` returns `[]`, `<script>` is escaped to `&lt;script&gt;`, all three response headers are present, and the JSON log parses cleanly without leaking secrets.

## Check your work

Run your module against these five assertions:

1. `find_drink(conn, "Latte")` returns `[(1, 'Latte', 4.5)]`.
2. `find_drink(conn, "' OR '1'='1")` returns `[]` (not all rows).
3. `render_review('<script>alert("xss")</script>')` contains `&lt;script&gt;` and no raw `<script>`.
4. `security_headers(session_id)` includes `HttpOnly`, `Secure`, `SameSite=Lax`, `__Host-session=`, `Strict-Transport-Security`, and `Content-Security-Policy` without `'unsafe-inline'`.
5. `json.loads(format_auth_failure(...))` succeeds and contains `ts`, `event`, `user`, `src_ip`, and `reason`.

## Solution

```python
# app/cafe_hardened.py
from datetime import datetime, timezone
import html
import json
import sqlite3

def find_drink(conn: sqlite3.Connection, name: str) -> list[tuple]:
    return conn.execute(
        "SELECT id, name, price FROM drinks WHERE name = ?",
        (name,),
    ).fetchall()

def render_review(text: str) -> str:
    return f"<p>{html.escape(text, quote=True)}</p>"

def security_headers(session_id: str) -> dict[str, str]:
    return {
        "Content-Security-Policy": (
            "default-src 'self'; script-src 'self'; "
            "object-src 'none'; base-uri 'self'; frame-ancestors 'none'"
        ),
        "Strict-Transport-Security": "max-age=31536000; includeSubDomains",
        "Set-Cookie": (
            f"__Host-session={session_id}; "
            "HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=28800"
        ),
    }
```

```python
# app/cafe_hardened.py (audit logger and verification checks)
def format_auth_failure(user: str, src_ip: str, reason: str) -> str:
    return json.dumps({
        "ts": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
        "event": "auth.login.failed",
        "user": user,
        "src_ip": src_ip,
        "reason": reason,
    })

if __name__ == "__main__":
    import secrets
    conn = sqlite3.connect(":memory:")
    conn.execute("CREATE TABLE drinks (id INTEGER, name TEXT, price REAL)")
    conn.execute("INSERT INTO drinks VALUES (1, 'Latte', 4.50)")
    assert find_drink(conn, "Latte") == [(1, "Latte", 4.5)]
    assert find_drink(conn, "' OR '1'='1") == []
    assert "<script>" not in render_review('<script>alert("xss")</script>')
    hdrs = security_headers(secrets.token_urlsafe(32))
    assert "HttpOnly" in hdrs["Set-Cookie"] and "'unsafe-inline'" not in hdrs["Content-Security-Policy"]
    parsed = json.loads(format_auth_failure("owner@cornercafe.example", "198.51.100.42", "invalid_password"))
    assert parsed["event"] == "auth.login.failed"
    print("All 5 web hardening checks passed.")
```

## Recap

- Parameterized SQL queries keep user input out of database syntax.
- Output encoding stops XSS at the root, backed up by a strict CSP header.
- `__Host-` cookies (`HttpOnly`, `Secure`, `SameSite=Lax`) plus HSTS protect sessions in transit and across origins.
- Structured UTC JSON logs give defenders clean detection signals without exposing credentials.

**You have finished Track 2 (Hands-on defense)!** Next, Track 3 (**Production security & operations**) scales up to **Corner Café Group**—where Chapters 17–23 can be taken in any order before Chapter 24 brings the entire course together.
