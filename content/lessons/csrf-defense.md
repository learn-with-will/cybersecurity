---
slug: csrf-defense
title: "Cross-site request forgery"
topic: browser-and-ssrf-attacks
kind: task
summary: "How CSRF tricks a logged-in user's browser into sending unwanted state-changing requests, and how SameSite cookies and anti-CSRF tokens stop it."
goal: "Explain how ambient browser cookies enable CSRF and defend state-changing endpoints with SameSite cookies and anti-CSRF tokens."
requires: [cross-site-scripting]
tags: [web-security, csrf, cookies, samesite]
related: [cross-site-scripting, sessions-and-cookies, same-origin-and-cors]
---
## Why you need it

> **Key idea:** **CSRF** abuses the fact that browsers **automatically attach session cookies** to requests, even when another website triggered them.

Maya is signed into `app.cornercafe.example`. While her session cookie is still active, she visits a compromised blog in another tab. That blog contains a hidden HTML form that auto-submits a `POST` request to `https://app.cornercafe.example/account/email` to change her account email to the attacker's address.

Maya's browser dutifully attaches her Corner Café session cookie to that request. To Corner Café's server, the request looks 100% authentic—unless the app defends against **CSRF**.

> **Cross-Site Request Forgery (CSRF):** an attack that tricks an authenticated user's browser into sending an unintended state-changing request to a trusted website.

## How a CSRF attack unfolds

Step through what happens when no CSRF defense is present:

```sequence
@steps
actor victim: Maya's browser | holds café cookie @blue
actor evil: Malicious site | blog.attacker.test @red
actor cafe: Corner Café | app.cornercafe.example @green
victim -> evil: Opens blog page
= Maya is already logged into Corner Café in another tab.
evil --> victim: Returns hidden auto-submitting form
= The form targets POST https://app.cornercafe.example/account/email.
victim -> cafe: POST /account/email + session cookie
= The browser automatically attaches Maya's Corner Café cookie!
cafe --> victim: 200 OK (email changed)
= Corner Café trusted the cookie alone and executed the attacker's change.
```

Notice the critical difference from XSS: in CSRF, the attacker **never** runs JavaScript inside `app.cornercafe.example` and does not need to read the response—they only need the state change to succeed.

## Defending against CSRF

> **Key idea:** Layer **`SameSite` cookies** with **anti-CSRF tokens** (or `Sec-Fetch-Site` / custom header checks) on every state-changing endpoint.

1. **`SameSite` cookie attribute (first layer):**
   - `SameSite=Lax` (modern browser default): sends the session cookie on top-level `GET` navigations (like clicking a link to Corner Café), but **withholds** it on cross-site `POST` form submissions and background requests.
   - `SameSite=Strict`: never sends the cookie on any cross-site request at all (best for high-risk admin dashboards).
2. **Anti-CSRF synchronizer token (classic primary layer):**
   - The server generates an unpredictable per-session secret token (`secrets.token_urlsafe(32)`), embeds it in Corner Café's forms or meta tags, and verifies it on every `POST`/`PUT`/`PATCH`/`DELETE` request using constant-time comparison.
   - Because of the Same-Origin Policy (lesson 9.2), `blog.attacker.test` **cannot read** Corner Café's page to steal the token.
3. **Fetch Metadata (`Sec-Fetch-Site`) & `Origin` checks:**
   - Modern browsers send `Sec-Fetch-Site: cross-site` on cross-site requests. Rejecting state-changing requests where `Sec-Fetch-Site` is `cross-site` (and verifying `Origin` matches `https://app.cornercafe.example`) adds fast, stateless defense in depth.
4. **Never change state on `GET`:**
   - Endpoints like `GET /orders/1042/cancel` can be triggered by a simple `<img>` tag or link even under `SameSite=Lax`. Keep `GET` read-only.

## Try it

Add a `SameSite=Lax` session cookie and verify an anti-CSRF token on state-changing requests:

```http
Set-Cookie: __Host-session=<random-id>; HttpOnly; Secure; SameSite=Lax; Path=/
```

```python
# app/csrf.py
import hmac
import secrets

def new_csrf_token() -> str:
    return secrets.token_urlsafe(32)

def verify_csrf(session_token: str, submitted_token: str) -> bool:
    if not session_token or not submitted_token:
        return False
    return hmac.compare_digest(session_token, submitted_token)
```

> **You might think:** configuring CORS stops CSRF attacks.
>
> **Actually:** CORS only blocks a cross-origin script from **reading the response**. A plain HTML `<form method="POST">` still submits and modifies data on your server unless you use `SameSite` cookies, anti-CSRF tokens, or non-simple custom headers.

## Common mistakes

- **Performing state changes (deletes, transfers, password resets) via `GET`.** `SameSite=Lax` still sends cookies on top-level `GET` links—always use `POST`/`PUT`/`DELETE` for mutations.
- **Using `SameSite=None` without an anti-CSRF token.** If a cookie must be sent cross-site (`SameSite=None; Secure`), CSRF tokens are mandatory.
- **Comparing CSRF tokens with `==` or using predictable values.** Generate tokens with a cryptographic RNG (`secrets.token_urlsafe`) and verify with `hmac.compare_digest`.

## Recap

- **CSRF** exploits automatic browser cookie attachment to forge state-changing requests from another site.
- Never allow `GET` requests to modify state.
- Defend every state-changing endpoint with **`SameSite=Lax` or `Strict` cookies**, **anti-CSRF tokens**, and **`Origin` / `Sec-Fetch-Site`** verification.
- Note that XSS bypasses CSRF tokens (because scripts on your origin can read the token), so both defenses are required.

**You now know how to defend browsers against XSS and CSRF.** Next, lesson 11.3 covers two major OWASP Top 10:2025 updates: **SSRF** and **fail-safe error handling**.
