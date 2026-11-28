---
slug: ssrf-and-fail-safe-errors
title: "SSRF and fail-safe error handling"
topic: browser-and-ssrf-attacks
kind: concept
summary: "How Server-Side Request Forgery abuses servers to reach internal networks, and how OWASP A10:2025 fail-safe error handling prevents fail-open bugs."
goal: "Explain how SSRF reaches internal services and apply allow-lists, egress blocks, and fail-closed error handling."
requires: [csrf-defense]
tags: [web-security, ssrf, owasp, error-handling]
related: [web-trust-boundaries, firewalls-and-segmentation, cloud-security-basics]
---
## Why you need it

> **Key idea:** Two high-impact flaws in **OWASP Top 10:2025** happen when a server fetches **user-chosen URLs** or **fails open** on unexpected errors.

Corner Café adds an admin feature: "Import a drink photo from a URL." The server downloads whatever URL the user submits. What if someone submits `http://127.0.0.1:8080/admin` or a cloud instance metadata address like `http://169.254.169.254/latest/meta-data/`?

Your server sits **inside** your private network, so it can reach internal endpoints that an outsider could never touch directly. That is **Server-Side Request Forgery (SSRF)**, now grouped inside **A01:2025 Broken Access Control**.

> **SSRF (Server-Side Request Forgery):** a flaw where an attacker tricks a server into making network requests to internal or unintended destinations on the attacker's behalf.

## How SSRF breaks network boundaries

Step through how an attacker turns Corner Café's image fetcher into an internal proxy:

```sequence
@steps
actor att: Attacker | public internet @red
actor app: Corner Café API | inside cloud VPC @blue
actor meta: Internal service | 169.254.169.254 or 127.0.0.1 @amber
att -> app: POST /import-image (url=internal IP)
= The attacker submits an internal address instead of a public photo URL.
app -> meta: Fetches URL from inside private network
= The server reaches internal services firewalled off from the internet.
meta --> app: Returns internal config or cloud credentials
= Sensitive internal data flows back to the café server.
app --> att: Reflects response or error details
= The attacker reads internal data they could never reach directly.
```

## Stopping SSRF in layers

> **Key idea:** Never let a server fetch **arbitrary user-supplied URLs**—enforce **domain allow-lists**, **private-IP blocks**, and **network egress rules**.

1. **Allow-list trusted hosts and schemes:** only permit `https://` and a fixed list of approved image CDN domains (e.g., `cdn.cornercafe.example`).
2. **Resolve DNS and block private/link-local IPs:** reject loopback (`127.0.0.0/8`, `::1`), private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), and cloud metadata (`169.254.169.254`). Check again on any HTTP redirect (or disable redirects).
3. **Require IMDSv2 on cloud VMs:** modern cloud metadata services (like AWS IMDSv2) require a session token header, blocking simple SSRF `GET` fetches.
4. **Segment and restrict egress:** run URL fetchers in an isolated worker with firewall rules that block internal subnets.

## OWASP A10:2025: Mishandling of Exceptional Conditions

> **Key idea:** **OWASP A10:2025** targets systems that **fail open**, leak internals, or corrupt state when an unexpected error occurs.

Think about what happens when Corner Café's app hits an unhandled exception (a database timeout, malformed JSON, or null user object):

- **Failing open:** an auth middleware catches a timeout exception, logs it, and calls `next()`—accidentally letting unauthenticated traffic into an admin route.
- **Leaking stack traces:** returning raw Python tracebacks, SQL queries, or internal file paths gives attackers a free blueprint of your codebase.
- **Partial state corruption:** an order payment fails halfway through, yet the loyalty-points update still commits.

Follow three fail-safe error rules:

1. **Fail closed:** any error in authentication, authorization, or validation must **deny** the request (`401`/`403`/`500`).
2. **Generic external messages, detailed internal logs:** show the customer `"Something went wrong. Reference ID: 8f3a21"` while writing full details strictly to server-side logs (lesson 16.1).
3. **Use transactions for multi-step writes:** roll back all changes if any step fails.

> **You might think:** returning detailed error messages helps customers report bugs faster.
>
> **Actually:** customers cannot fix a SQL syntax error or file path—only attackers benefit from it. Return a **safe correlation ID** to the user and look up the full error in your private logs.

## Common mistakes

- **Blocking only `"localhost"` by string name for SSRF.** Attackers bypass naive string checks with `127.0.0.1`, `[::1]`, or a public domain whose DNS record resolves to `127.0.0.1`.
- **Following HTTP 302 redirects after validating the first URL.** An allowed public URL can redirect straight to `http://169.254.169.254/`.
- **Catching exceptions broadly and continuing execution.** Broad `try/except: pass` blocks around security checks create silent fail-open holes.

## Recap

- **SSRF** (part of **OWASP A01:2025**) abuses a server's privileged network position to reach internal or cloud metadata services.
- Prevent SSRF with strict host/scheme allow-lists, resolved private-IP blocking, disabled redirects, IMDSv2, and isolated egress rules.
- **OWASP A10:2025 (Mishandling of Exceptional Conditions)** reminds defenders to **fail closed**, return generic user errors with a correlation ID, and keep stack traces in private logs.

**You have finished chapter 11.** Next, chapter 12 explains how HTTPS actually protects data on the wire: **TLS 1.3**, **X.509 certificates**, **PKI**, and **HSTS**.
