---
slug: same-origin-and-cors
title: "Same-origin policy and CORS"
topic: web-security
kind: concept
summary: "How browsers isolate websites with the Same-Origin Policy, how CORS selectively relaxes cross-origin reads, and dangerous CORS misconfigurations."
goal: "Determine whether two URLs share an origin, explain how CORS headers work, and spot unsafe wildcard-with-credentials configurations."
requires: [web-trust-boundaries]
tags: [web-security, same-origin-policy, cors, browser-security]
related: [web-trust-boundaries, csrf-defense, cross-site-scripting]
---
## Why you need it

> **Key idea:** Without the **Same-Origin Policy**, any random tab you open could silently read your email or bank page in another tab.

Imagine you are signed into `app.cornercafe.example` in one browser tab and open a news article on `daily-news.example` in another. Because browsers automatically attach cookies to requests for a domain, a malicious script on `daily-news.example` could try calling `fetch('https://app.cornercafe.example/api/orders')`.

The browser's **Same-Origin Policy (SOP)** stops that script from reading the response.

## What makes an origin?

> **Key idea:** Two URLs share the **same origin** only when their **scheme**, **host**, and **port** all match exactly.

> **Origin:** the exact combination of protocol scheme (`https`), host (`app.cornercafe.example`), and port (`443`).

Compare URLs against `https://app.cornercafe.example:443/menu`:

| URL | Same origin? | Why |
|---|---|---|
| `https://app.cornercafe.example/orders` | **Yes** | Same scheme (`https`), host, and default port (`443`) |
| `http://app.cornercafe.example/menu` | **No** | Different scheme (`http` vs `https`) |
| `https://api.cornercafe.example/menu` | **No** | Different subdomain/host (`api.` vs `app.`) |
| `https://app.cornercafe.example:8443/menu` | **No** | Different port (`8443` vs `443`) |

SOP allows cross-origin **embedding** of some resources (like images or stylesheets) and even sending certain cross-origin requests—but it blocks cross-origin JavaScript from **reading** the response unless the target server explicitly opts in.

## CORS: controlled cross-origin reads

> **Key idea:** **CORS** lets a server tell the browser *exactly* which other origins may read its API responses.

> **CORS (Cross-Origin Resource Sharing):** a set of HTTP response headers through which a server opts in to letting specific cross-origin web pages read its responses.

Because Corner Café's frontend lives at `https://app.cornercafe.example` and its API lives at `https://api.cornercafe.example`, they are **different origins**. The API explicitly allows the frontend with exact response headers:

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://app.cornercafe.example
Access-Control-Allow-Credentials: true
Vary: Origin
```

For non-simple requests (such as `DELETE` or JSON requests with custom headers like `Authorization`), the browser first sends a **preflight `OPTIONS` request** asking the API whether the real method and headers are permitted.

Always include `Vary: Origin` when your server echoes an allow-listed origin so intermediate caches do not serve one origin's CORS header to another.

> **You might think:** CORS is a firewall that stops attackers from calling your API.
>
> **Actually:** CORS is enforced **only by browsers**. Tools like `curl` or Python ignore CORS headers completely—and browsers still send simple cross-origin requests before hiding the response. Never rely on CORS instead of authentication, authorization, or CSRF tokens.

## Dangerous CORS misconfigurations

> **Key idea:** Never blindly reflect the incoming `Origin` header—doing so punches a hole straight through the Same-Origin Policy.

Browsers forbid pairing `Access-Control-Allow-Origin: *` with `Access-Control-Allow-Credentials: true`. Some developers "work around" that error by blindly echoing whatever `Origin` header the request sent:

```javascript
// server/cors_unsafe.js (VULNERABLE)
app.use((req, res, next) => {
  res.setHeader('Access-Control-Allow-Origin', req.headers.origin); // trusts ANY site!
  res.setHeader('Access-Control-Allow-Credentials', 'true');
  next();
});
```

```javascript
// server/cors_safe.js (SAFE)
const ALLOWED_ORIGINS = new Set(['https://app.cornercafe.example']);

app.use((req, res, next) => {
  const origin = req.headers.origin;
  if (origin && ALLOWED_ORIGINS.has(origin)) {
    res.setHeader('Access-Control-Allow-Origin', origin);
    res.setHeader('Access-Control-Allow-Credentials', 'true');
    res.setHeader('Vary', 'Origin');
  }
  next();
});
```

Also never trust `Origin: null` (sandboxed iframes and local files can send `null`) or loose substring checks like `origin.includes('cornercafe.example')`, which matches `https://cornercafe.example.attacker.test`.

## Common mistakes

- **Blindly reflecting `req.headers.origin` with `Allow-Credentials: true`.** Any website on the internet can now read authenticated API responses from your logged-in users.
- **Using substring or prefix checks on `Origin`.** Always compare against an exact-match allow-list set.
- **Assuming CORS prevents CSRF.** Simple form POSTs still reach your server even if CORS blocks the attacker from reading the reply (lesson 11.2).

## Recap

- An **origin** is `scheme + host + port`; the **Same-Origin Policy** stops one origin's JavaScript from reading another origin's responses.
- **CORS** lets an API opt specific trusted origins into cross-origin reads via `Access-Control-Allow-Origin` and `Vary: Origin`.
- Never reflect arbitrary `Origin` headers or trust `Origin: null`; use an exact-match allow-list.
- CORS is a browser rule, not a server firewall—keep enforcing auth and CSRF defenses on the backend.

**You have finished chapter 9.** Next, chapter 10 covers **Injection and input handling**, continuing from SQL injection (10.1) to **OS command injection and input validation** (10.2).
