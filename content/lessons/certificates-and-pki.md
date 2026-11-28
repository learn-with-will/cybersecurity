---
slug: certificates-and-pki
title: "Certificates, PKI and HSTS"
topic: tls-and-pki
kind: task
summary: "How X.509 certificates and Certificate Authorities prove server identity, how to inspect a certificate chain, and how HSTS stops protocol downgrades."
goal: "Trace an X.509 certificate trust chain, inspect certificate fields safely, and configure HSTS on an HTTPS server."
requires: [tls-and-https]
tags: [tls, pki, certificates, hsts]
related: [tls-and-https, dns-and-request-flow]
---
## Why you need it

> **Key idea:** Encryption without **identity verification** only gives you an encrypted connection to an **impostor**.

During the TLS handshake, `cornercafe.example` hands your browser a public key. How does your browser know that key actually belongs to Corner Café and not to an attacker sitting on the Wi-Fi router?

That is the job of **Public Key Infrastructure (PKI)** and **X.509 certificates**.

## X.509 certificates and the chain of trust

> **Key idea:** A **Certificate Authority (CA)** digitally signs Corner Café's public key, and your OS already trusts a curated list of **root CAs**.

> **Certificate Authority (CA):** a trusted organization (such as Let's Encrypt or DigiCert) that verifies domain ownership and digitally signs X.509 certificates.

> **X.509 certificate:** a signed digital document binding a domain name (e.g., `cornercafe.example`) to a public key, along with its issuer, validity dates, and signature.

Browsers verify a **chain of trust** from bottom to top:

```flow
@steps
leaf: Leaf certificate | cornercafe.example @blue
inter: Intermediate CA | signed by Root CA @primary
root: Root CA | pre-installed in OS/browser trust store @green
leaf -> inter: Signed by
= The Intermediate CA verified Corner Café controls cornercafe.example and signed its cert.
inter -> root: Signed by
= The Root CA signed the Intermediate CA, keeping the Root private key safely offline.
```

Your browser checks four things before accepting the certificate:

1. **Signature chain:** every signature links cleanly back to a trusted **Root CA** in the OS/browser trust store.
2. **Hostname match:** the domain you typed matches the certificate's **Subject Alternative Name (SAN)** (e.g., `DNS:cornercafe.example`).
3. **Validity window:** the current date falls between `Not Before` and `Not After` (not expired).
4. **Revocation status:** the certificate has not been revoked early due to a compromised private key.

Automation via **ACME** (used by Let's Encrypt) issues free, short-lived certificates and renews them automatically—eliminating manual expiry outages.

## Try it: inspecting a certificate and enabling HSTS

**Step 1. Inspect a TLS certificate chain on a host you own or are testing.** With `openssl` (standard on Linux/macOS and bundled with Git for Windows):

```bash
# Inspect the certificate subject, issuer, SANs, and expiry dates
openssl s_client -connect cornercafe.example:443 -servername cornercafe.example </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

Notice `-servername` (SNI): modern servers host many domains on one IP address and need the hostname to return the right certificate.

**Step 2. Prevent HTTP downgrade with HSTS (RFC 6797).** Even if Corner Café redirects `http://` to `https://`, the very first plaintext `http://` request could still be intercepted by an on-path attacker (**SSL stripping**).

> **HSTS (HTTP Strict Transport Security):** an HTTPS response header telling browsers to connect **only** over HTTPS for that domain for a specified duration.

Add this header to Corner Café's HTTPS server (only **after** confirming every subdomain supports HTTPS if using `includeSubDomains`):

```http
HTTP/1.1 200 OK
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

Once a browser sees this header over HTTPS, it refuses to make plaintext HTTP requests to `cornercafe.example` for one full year (`31536000` seconds) and blocks users from clicking past broken-certificate warnings.

> **You might think:** self-signed certificates are fine for a public website as long as traffic is encrypted.
>
> **Actually:** browsers cannot verify a self-signed certificate against a trusted CA and display a scary full-page warning. Teaching users to click "Proceed anyway" trains them to ignore real attacks. Use a free automated CA like **Let's Encrypt** for public sites.

## Common mistakes

- **Forgetting to automate certificate renewal.** Expired certificates break site availability immediately—use ACME automation and expiry alerts.
- **Adding `includeSubDomains` to HSTS before checking legacy subdomains.** If `blog.cornercafe.example` lacks HTTPS, `includeSubDomains` locks visitors out of it.
- **Sending HSTS over plain HTTP.** Browsers ignore `Strict-Transport-Security` on unencrypted HTTP responses (RFC 6797); send it only on HTTPS responses.

## Recap

- **X.509 certificates** bind a domain name to a public key, signed in a **chain of trust** leading to a browser-trusted **Root CA**.
- Browsers verify signature chain, hostname (SAN), validity dates, and revocation status on every TLS connection.
- Automate certificate renewals with ACME and inspect certs using `openssl s_client` + `openssl x509`.
- Send **`Strict-Transport-Security` (HSTS)** over HTTPS to stop plaintext downgrade attacks.

**You have finished chapter 12.** Next, chapter 13 covers how web apps remember who is signed in across stateless HTTP requests: **sessions, cookies, JWTs, OAuth 2.0, and OpenID Connect**.
