---
slug: oauth-and-oidc
title: "OAuth 2.0 and OpenID Connect"
topic: sessions-and-tokens
kind: concept
summary: "How OAuth 2.0 delegates scoped API access with Authorization Code + PKCE, how OpenID Connect adds user authentication, and what OAuth 2.1 draft codifies."
goal: "Distinguish OAuth 2.0 from OpenID Connect and trace the Authorization Code + PKCE flow safely."
requires: [jwt-security]
tags: [oauth, oidc, pkce, authentication, authorization]
related: [jwt-security, sessions-and-cookies, access-control-models]
---
## Why you need it

> **Key idea:** **OAuth 2.0** delegates limited **access** without sharing your password; **OpenID Connect (OIDC)** builds **sign-in identity** on top of it.

Corner Café wants two features:

1. Let a customer connect their calendar app so pickup reminders appear automatically—**without** giving Corner Café their calendar password.
2. Let customers click **"Sign in with Google / GitHub"** instead of creating yet another password.

**OAuth 2.0** (RFC 6749) solves #1 (**authorization**). **OpenID Connect (OIDC)** solves #2 (**authentication**).

> **OAuth 2.0:** an authorization framework that lets a user grant an application limited, scoped access to their resources on another service via an **access token**, without sharing their password.

> **OpenID Connect (OIDC):** an identity layer built on OAuth 2.0 that issues a signed JWT **ID token** proving who signed in.

## The Authorization Code + PKCE flow

> **Key idea:** Modern OAuth uses **Authorization Code with PKCE** so tokens never appear in browser URLs and stolen authorization codes cannot be redeemed.

**PKCE** (Proof Key for Code Exchange, RFC 7636) binds the initial login request to the final token exchange using a one-time random secret (`code_verifier`) and its SHA-256 hash (`code_challenge`).

Step through a customer signing into Corner Café with an OIDC provider:

```sequence
@steps
actor app: Corner Café | client app @blue
actor idp: Identity Provider | auth server @primary
actor api: Protected API | user profile @green
app -> idp: Redirects user + code_challenge + state
= Browser goes to the IdP; Corner Café never sees the user's password.
note idp: User logs in & consents to scopes @amber
= The user approves only the requested scopes (for example `openid email`).
idp --> app: Redirects back with short-lived code + state
= Corner Café verifies `state` matches to stop login CSRF.
app -> idp: Exchanges code + code_verifier (back channel)
= IdP checks SHA-256(code_verifier) == code_challenge and returns ID + access tokens.
app -> api: Calls API with access token
= Corner Café reads only the approved scopes, nothing more.
```

## OAuth 2.0 vs. OpenID Connect

| Feature | OAuth 2.0 | OpenID Connect (OIDC) |
|---|---|---|
| **Primary purpose** | Delegated **authorization** ("let app X read my calendar") | User **authentication** ("prove who this user is") |
| **Key token** | **Access token** (for calling APIs; often opaque to the client) | **ID token** (always a signed JWT meant for the client to verify) |
| **Standard scopes** | API-specific (e.g., `orders:read`) | Starts with `openid` (plus `profile`, `email`) |

## Modern best practices (OAuth 2.1 Internet-Draft)

> **Key idea:** Follow the security rules consolidated in the **OAuth 2.1 draft** (`draft-ietf-oauth-v2-1`, an active IETF Standards-Track Internet-Draft).

Even though OAuth 2.1 is still an Internet-Draft rather than a finalized RFC, its security requirements are already the modern industry baseline:

- **Require PKCE** for all Authorization Code flows (both public mobile/SPA clients and confidential server clients).
- **Drop legacy grants:** never use the **Implicit grant** (leaks tokens in URL fragments) or **Resource Owner Password Credentials (ROPC)** (forces apps to handle raw user passwords).
- **Enforce exact-match redirect URIs:** never use wildcards like `https://*.cornercafe.example/*`, which let attackers redirect authorization codes to an open redirector or compromised subdomain.
- **Validate `state` (and `nonce` in OIDC):** stops login CSRF and token replay.

> **You might think:** receiving a valid OAuth access token proves the user logged in to your app.
>
> **Actually:** an OAuth access token only grants **API access**—it is not proof of user authentication to your client. Use **OpenID Connect** and verify the signed **ID token** (`iss`, `aud`, `exp`, `nonce`) for login.

## Common mistakes

- **Using loose or wildcard `redirect_uri` matching.** Open redirectors plus loose URI matching let attackers steal authorization codes.
- **Skipping PKCE or `state` validation.** Without PKCE, intercepted codes can be exchanged by an attacker; without `state`, attackers can force a victim into an attacker-controlled account (login CSRF).
- **Requesting broad scopes "just in case."** Follow least privilege—ask only for the exact scopes Corner Café needs.

## Recap

- **OAuth 2.0** delegates scoped **authorization** via access tokens; **OpenID Connect (OIDC)** adds **authentication** via signed JWT ID tokens.
- Always use the **Authorization Code + PKCE** flow with exact redirect URI matching and `state`/`nonce` checks.
- Avoid the deprecated Implicit and Password (ROPC) grants, following the security practices consolidated in the **OAuth 2.1 Internet-Draft**.

**You have finished chapter 13.** Next, chapter 14 moves from application-layer defense to **Network defense**—firewalls, segmentation, IDS/IPS, WAFs, and VPNs.
