---
slug: jwt-security
title: "JSON Web Tokens"
topic: sessions-and-tokens
kind: concept
summary: "How JWTs are structured, why their payload is readable by anyone, how to verify signatures and claims safely, and the trade-offs versus server sessions."
goal: "Explain the three parts of a JWT, list mandatory verification checks, and choose between server-side sessions and JWTs."
requires: [sessions-and-cookies]
tags: [jwt, tokens, authentication, cryptography]
related: [sessions-and-cookies, oauth-and-oidc, signatures-and-aead]
---
## Why you need it

> **Key idea:** A **JWT** carries signed claims inside the token itself, so APIs can verify it without a database lookup—at the cost of harder **revocation**.

When Corner Café adds a separate mobile app and a partner delivery API, looking up a session row in one shared database on every request can add coupling. **JSON Web Tokens (JWTs, RFC 7519)** let the auth server sign a compact JSON payload that any backend service can verify locally.

> **JSON Web Token (JWT):** a compact, URL-safe token made of three Base64URL-encoded parts—`header.payload.signature`—carrying signed claims about an identity.

## Anatomy of a JWT

Look at a real HS256-signed Corner Café token generated in Python 3.11:

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJtYXlhIiwicm9sZSI6ImJhcmlzdGEiLCJleHAiOjE5MDAwMDAwMDB9.<signature>
```

1. **Header:** declares the signing algorithm (`{"alg": "HS256", "typ": "JWT"}`).
2. **Payload (claims):** holds fields like subject (`sub: "maya"`), role (`role: "barista"`), issuer (`iss`), audience (`aud`), and expiration (`exp`).
3. **Signature:** an HMAC (for `HS256`) or asymmetric digital signature (for `RS256`/`ES256`/`EdDSA`) computed over `header.payload`.

Decoding the middle segment requires **no key at all**:

```text
decoded without key: {'sub': 'maya', 'role': 'barista', 'exp': 1900000000}
```

> **You might think:** a JWT hides its contents because it looks like random gibberish.
>
> **Actually:** a signed JWT (JWS) is only **Base64URL-encoded**, not encrypted! Anyone who holds the token can read every field in the payload—never put passwords, secrets, or sensitive personal data inside a JWT.

## Mandatory JWT verification rules

> **Key idea:** Never trust the token's own `alg` header to decide how to verify it—enforce an **explicit algorithm allow-list** and validate every claim.

When `api.cornercafe.example` receives a JWT, it must check all five items using a vetted JWT library:

1. **Pin allowed algorithms in server config** (for example `algorithms=["ES256"]` or `["HS256"]`). Never accept `"alg": "none"` and never let an `RS256` public key be misused as an `HS256` HMAC secret (algorithm confusion).
2. **Verify the cryptographic signature** before trusting any claim.
3. **Check `exp` (expiration) and `nbf` (not before):** keep access tokens **short-lived** (typically 5–15 minutes).
4. **Check `iss` (issuer) and `aud` (audience):** ensure the token was minted by Corner Café's auth server *for* this specific API.
5. **Use strong secrets or asymmetric keys:** for HMAC (`HS256`), use at least 256 bits of random key material; when multiple services verify tokens, prefer asymmetric signing (`ES256` / `EdDSA`) so only the auth server holds the private key.

## Server-side sessions vs. JWTs

| Question | Server-side session cookie | Stateless JWT |
|---|---|---|
| **Instant logout / revocation** | **Easy:** delete the row on the server | **Hard:** valid until `exp` unless you add a server-side revocation list |
| **Browser storage** | `HttpOnly; Secure; SameSite` cookie | Prefer `HttpOnly` cookie or in-memory short-lived token—avoid `localStorage` (readable by any XSS) |
| **Best fit** | Traditional web apps and dashboards | Short-lived API access tokens, OAuth 2.0 / OIDC, cross-service calls |

## Common mistakes

- **Putting sensitive data inside a JWT payload.** Base64URL is encoding, not encryption; assume users and intermediaries can read the claims.
- **Setting a 30-day `exp` on a stateless JWT.** If a user logs out or a laptop is stolen, that token stays valid for a month unless you track revocations.
- **Storing long-lived JWTs in `localStorage`.** A single XSS flaw lets an attacker exfiltrate `localStorage` tokens silently.

## Recap

- A **JWT** (`header.payload.signature`) is **signed**, not encrypted—anyone can decode the payload.
- Always pin allowed algorithms on the server, verify the signature, and check `exp`, `iss`, and `aud`.
- Keep JWT access tokens short-lived, avoid `localStorage` for sensitive long-lived tokens, and prefer plain server-side sessions for standard browser web apps.

**You now know how JWTs work and where they fit.** Next, lesson 13.3 explains **OAuth 2.0 and OpenID Connect**—how apps delegate access and let users "Sign in with …" safely.
