---
slug: web-trust-boundaries
title: "Web trust boundaries and OWASP Top 10"
topic: web-security
kind: concept
summary: "Why browsers cannot enforce security on their own, where HTTP trust boundaries sit, and how OWASP Top 10:2025 maps modern web risks."
goal: "Identify web trust boundaries, explain why client-side checks are never security, and map key OWASP Top 10:2025 categories."
requires: [project-cafe-baseline]
tags: [web-security, owasp-top-10, http, trust-boundaries]
related: [same-origin-and-cors, sql-injection, broken-access-control]
---
## Why you need it

> **Key idea:** Anything running in a customer's **browser** is under the **user's control**, not yours.

Corner Café launches its online ordering app at `app.cornercafe.example`. The checkout form includes a hidden HTML field `<input type="hidden" name="price" value="4.50">` and JavaScript that checks `quantity >= 1`.

In ten seconds, a visitor opens browser DevTools, edits `price` to `0.01`, and submits the form. If the server trusts that incoming HTTP request without checking prices in its own database, the café just sold a latte for one penny.

## HTTP is stateless and untrusted

> **Key idea:** Treat every incoming **HTTP request**—headers, cookies, query strings, and JSON bodies—as **untrusted input**.

> **Trust boundary:** a line where data crosses from an untrusted zone (like a user's browser or the public internet) into a trusted zone (like your backend server and database).

```flow
@steps
browser: Customer browser | untrusted client @amber
boundary: Trust boundary | API gateway & backend @primary
server: Corner Café API | enforces rules & prices @green
db: Orders database | trusted store @blue
browser -> boundary: HTTP POST /api/orders
= A user can craft or edit any header, cookie, or JSON field before sending.
boundary -> server: Validates & authorizes
= The server checks session identity, permissions, and input types.
server -> db: Looks up real price
= Corner Café charges the database price, never a price sent by the browser.
```

Client-side validation is great for **user experience** (instant red text when someone mistypes an email). It is **zero security**—attackers bypass your browser code with `curl` or a proxy.

## The OWASP Top 10:2025

> **Key idea:** **OWASP Top 10:2025** is the consensus map of the ten highest-impact web application risks.

The Open Worldwide Application Security Project (**OWASP**) updated its flagship list in **2025** (superseding the 2021 edition). Notice how the risks connect directly to what you build in Track 2 and Track 3:

| Rank | OWASP Top 10:2025 category | What it covers (and key shift from 2021) |
|---|---|---|
| **A01** | **Broken Access Control** | IDOR, missing role checks, and now **SSRF** (folded in from 2021's A10) |
| **A02** | **Security Misconfiguration** | Default creds, open cloud storage, leaky headers (rose from #5) |
| **A03** | **Software Supply Chain Failures** | Compromised packages, build pipelines, unpatched dependencies (expanded from 2021's A06) |
| **A04** | **Cryptographic Failures** | Plaintext transport, weak hashes, broken key management |
| **A05** | **Injection** | SQL, OS command, NoSQL, template injection (was A03 in 2021) |
| **A06** | **Insecure Design** | Missing threat modeling and architectural flaws |
| **A07** | **Authentication Failures** | Weak passwords, broken session handling, missing MFA |
| **A08** | **Software or Data Integrity Failures** | Unverified updates, insecure deserialization, unsigned artifacts |
| **A09** | **Security Logging and Alerting Failures** | Missing audit logs or alerts that let breaches go unseen |
| **A10** | **Mishandling of Exceptional Conditions** | **New in 2025:** failing open on errors, leaking stack traces, logic flaws in edge cases |

> **You might think:** using HTTPS and a modern frontend framework automatically protects you from the OWASP Top 10.
>
> **Actually:** HTTPS only protects traffic **in transit**. It does nothing to stop broken access control (A01), SQL injection (A05), or misconfiguration (A02) on your server.

## Common mistakes

- **Trusting hidden form fields or client-computed totals.** Always look up authoritative prices, discounts, and user IDs on the server.
- **Confusing UX validation with security enforcement.** Keep browser checks for helpful feedback, and repeat every rule on the backend.
- **Treating HTTP headers like `Referer` or `User-Agent` as proof of identity.** Any HTTP client can set arbitrary header values.

## Recap

- Every byte crossing the **trust boundary** from browser to server is untrusted input.
- Client-side checks improve UX; **server-side checks** enforce security.
- **OWASP Top 10:2025** prioritizes Broken Access Control (including SSRF), Security Misconfiguration, Supply Chain Failures, Cryptographic Failures, Injection, and new A10 Exceptional Conditions.

**You now see where web trust boundaries sit.** Next, lesson 9.2 explains the browser's most important built-in boundary: the **Same-Origin Policy and CORS**.
