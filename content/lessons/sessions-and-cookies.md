---
slug: sessions-and-cookies
title: "Server-side sessions and cookie flags"
topic: sessions-and-tokens
kind: task
summary: "How server-side sessions keep users signed in across stateless HTTP requests, which cookie flags are mandatory, and how to stop session hijacking and fixation."
goal: "Configure hardened session cookies with HttpOnly, Secure, SameSite, and __Host- prefix, and rotate session IDs on login."
requires: [certificates-and-pki]
tags: [sessions, cookies, authentication, web-security]
related: [jwt-security, csrf-defense, cross-site-scripting]
---
## Why you need it

> **Key idea:** HTTP forgets who you are after every request—a **session cookie** is the temporary pass that proves you already signed in.

Once Maya logs into `app.cornercafe.example`, she should not have to retype her password and passkey on every page click. Instead, the server creates a random **session ID**, stores Maya's session data on the server (for example in Redis or a database), and gives her browser a cookie holding only that opaque ID.

If an attacker steals or predicts that cookie, they become Maya without needing her password or MFA.

> **Session:** server-side state linked to a random, opaque session identifier carried by the browser on each request.

## Mandatory cookie security flags

> **Key idea:** Four cookie attributes—**`HttpOnly`**, **`Secure`**, **`SameSite`**, and **`__Host-`**—protect session cookies from theft and abuse.

| Attribute | What it stops |
|---|---|
| **`HttpOnly`** | Blocks JavaScript (`document.cookie`) from reading the cookie, limiting damage if an XSS bug occurs |
| **`Secure`** | Ensures the browser sends the cookie **only** over HTTPS, never plain HTTP |
| **`SameSite=Lax`** (or `Strict`) | Withholds the cookie on cross-site `POST` requests, blunting CSRF (lesson 11.2) |
| **`__Host-` name prefix** | Forces the browser to accept the cookie **only** when `Secure`, `Path=/`, and **no** `Domain` attribute are set (stopping subdomain cookie tossing) |

## Try it

**Step 1. Generate a high-entropy session ID and set a hardened cookie.** OWASP recommends at least 128 bits of cryptographic randomness (`secrets.token_urlsafe(32)` gives 256 bits):

```python
# app/sessions.py
import secrets

def create_session(user_id: str, store: dict) -> tuple[str, str]:
    session_id = secrets.token_urlsafe(32)
    store[session_id] = {"user_id": user_id}
    cookie = (
        f"__Host-session={session_id}; "
        "HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=28800"
    )
    return session_id, cookie
```

```http
Set-Cookie: __Host-session=<256-bit-random-id>; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=28800
```

**Step 2. Rotate the session ID on login and destroy it on logout.**

- **Stopping session fixation:** if an attacker tricks a victim into using a known pre-login session ID and the server keeps that same ID after login, the attacker is now logged in too. Always **issue a brand-new session ID** on authentication and privilege changes, and invalidate the old one.
- **Real logout:** deleting the cookie in the browser is not enough—a stolen copy would still work! Always **delete the session record on the server** when the user logs out or changes their password.
- **Timeouts:** enforce both an **idle timeout** (e.g., 30 minutes of inactivity for admin accounts) and an **absolute timeout** (e.g., 8–12 hours).

> **You might think:** storing the user's ID directly in a cookie (`user_id=42`) is fine if it is Base64-encoded.
>
> **Actually:** anyone can edit their own browser cookies in DevTools. A session cookie must hold an **unpredictable random ID** looked up on the server (or a cryptographically signed token verified on the server).

## Common mistakes

- **Omitting `HttpOnly` or `Secure` on session cookies.** Missing `HttpOnly` lets any XSS read the cookie; missing `Secure` lets an on-path HTTP request leak it.
- **Keeping the same session ID after login.** Always regenerate the session ID on authentication to prevent session fixation.
- **Only clearing the browser cookie on logout.** Server-side deletion is what actually invalidates a stolen session ID immediately.

## Recap

- Server-side sessions store user state on the backend and send only a high-entropy random ID (`≥ 128` bits) to the browser.
- Always set **`HttpOnly`**, **`Secure`**, **`SameSite=Lax`/`Strict`**, and prefer the **`__Host-`** cookie prefix.
- Regenerate session IDs on login (preventing fixation), delete sessions server-side on logout, and enforce idle and absolute timeouts.

**You now know how to harden classic server-side sessions.** Next, lesson 13.2 examines stateless **JSON Web Tokens (JWTs)**—what their signature guarantees, what it does not hide, and where JWTs fit.
