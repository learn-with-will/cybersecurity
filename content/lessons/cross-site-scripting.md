---
slug: cross-site-scripting
title: "Cross-site scripting and CSP"
topic: browser-and-ssrf-attacks
kind: task
summary: "How stored, reflected, and DOM-based XSS run attacker JavaScript in a victim's browser, and how context-aware output encoding and CSP stop it."
goal: "Prevent XSS with context-aware output encoding and safe DOM APIs, and layer a Content Security Policy (CSP) as defense in depth."
requires: [same-origin-and-cors]
tags: [web-security, xss, output-encoding, csp]
related: [csrf-defense, sessions-and-cookies, same-origin-and-cors]
---
## Why you need it

> **Key idea:** **Cross-site scripting (XSS)** tricks a victim's browser into running **attacker JavaScript** inside your website's origin.

Corner Café adds a customer review box on `app.cornercafe.example`. A visitor submits a review containing `<script>...</script>` instead of plain text. If the server drops that review straight into the HTML page without encoding it, every future customer—and the café owner—runs that script inside `app.cornercafe.example`.

Because the script runs inside Corner Café's own origin, the Same-Origin Policy does **not** block it. It can read the page, perform actions as the logged-in user, or steal tokens stored in `localStorage`.

> **Cross-site scripting (XSS):** an injection flaw where untrusted input is rendered in a web page in a way that causes the browser to execute it as JavaScript.

## The three flavors of XSS

> **Key idea:** All three XSS types share one cause—unencoded untrusted data reaching an **executable browser context**.

| Type | Where the payload lives | Corner Café example |
|---|---|---|
| **Stored XSS** | Saved in the database and served to every viewer | Malicious script saved in a customer drink review |
| **Reflected XSS** | Sent in a URL parameter and echoed back immediately | `/search?q=<script>...` rendered unescaped in "Results for ..." |
| **DOM-based XSS** | Client-side JavaScript writes untrusted input into a dangerous DOM sink | `el.innerHTML = new URLSearchParams(location.search).get('q')` |

## Primary defense: context-aware output encoding

> **Key idea:** Encode untrusted data for the **exact context** where it is placed (HTML text, HTML attribute, JS, or URL), and use safe DOM APIs.

> **Output encoding (escaping):** converting special characters (like `<`, `>`, `"`, `'`, `&`) into safe literal representations right before rendering so the browser displays text instead of running code.

Look at real Python 3.11 `html.escape(..., quote=True)` output:

```python
# app/reviews.py
import html

def render_review_safe(review_text: str) -> str:
    # Converts <, >, &, ", ' into safe HTML entities
    return f"<p>{html.escape(review_text, quote=True)}</p>"
```

```text
raw:     <script>alert("xss")</script>
escaped: &lt;script&gt;alert(&quot;xss&quot;)&lt;/script&gt;
```

The browser displays the literal text `<script>alert("xss")</script>` on screen and never runs it.

In client-side JavaScript, never use `innerHTML` for untrusted text—use **`textContent`**:

```javascript
// public/reviews_unsafe.js (VULNERABLE to DOM XSS)
reviewEl.innerHTML = userReview;
```

```javascript
// public/reviews_safe.js (SAFE)
reviewEl.textContent = userReview;
```

Watch out for **URL contexts** too: HTML-escaping alone does **not** stop `<a href="javascript:alert(1)">`. Always validate user-supplied links against an allow-list of schemes (`https:` and `http:` only).

Modern frameworks (Angular, React, Jinja2 autoescape) encode HTML text by default—XSS usually enters when developers bypass those defaults (`innerHTML`, `dangerouslySetInnerHTML`, `bypassSecurityTrustHtml`, or `| safe`).

## Try it: layering Content Security Policy (CSP)

> **Key idea:** **CSP** is a browser response header that acts as a **safety net** if an XSS bug ever slips past encoding.

> **Content Security Policy (CSP):** an HTTP response header telling the browser which script, style, and image sources are allowed to load and run.

Add a strict CSP header on Corner Café's responses:

```http
HTTP/1.1 200 OK
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'
```

- `script-src 'self'` blocks inline `<script>` tags and scripts from external attacker domains.
- `object-src 'none'` disables legacy plugin objects.
- `frame-ancestors 'none'` also prevents **clickjacking** (embedding Corner Café inside an invisible attacker iframe).

> **You might think:** CSP replaces output encoding, or stripping `<script>` tags stops XSS.
>
> **Actually:** attackers trigger JavaScript without `<script>` tags (for example `<img src=x onerror=...>`) and can abuse loose CSP rules like `'unsafe-inline'`. **Output encoding** is the primary fix; **strict CSP** is defense in depth.

## Common mistakes

- **Using `innerHTML` instead of `textContent` for plain text.** `textContent` never parses HTML and eliminates DOM XSS cleanly.
- **Forgetting `javascript:` URLs in `href` or `src`.** Validate URL schemes against `https:` / `http:` before placing user URLs in links.
- **Adding `'unsafe-inline'` to `script-src` in CSP.** That single keyword disables most of CSP's XSS protection; move scripts to external files or use per-request nonces instead.
- **Sanitizing with a homemade regex.** If you genuinely must allow rich HTML (bold, links), use a vetted HTML sanitizer such as DOMPurify.

## Recap

- **XSS** (stored, reflected, or DOM-based) runs attacker JavaScript inside your origin.
- Stop it primarily with **context-aware output encoding**, auto-escaping templates, `textContent`, and URL scheme allow-lists (`https:`/`http:`).
- Layer a strict **Content Security Policy (CSP)** without `'unsafe-inline'` as defense in depth.

**You can now stop XSS in both server templates and browser code.** Next, lesson 11.2 tackles the other classic browser attack: **Cross-Site Request Forgery (CSRF)**.
