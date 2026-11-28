---
slug: tls-and-https
title: "TLS 1.3 and HTTPS"
topic: tls-and-pki
kind: concept
summary: "Why SSL and older TLS versions are retired, how the TLS 1.3 handshake establishes forward-secret encrypted connections, and what HTTPS does and does not promise."
goal: "Explain how TLS 1.3 delivers confidentiality, integrity, server authentication, and forward secrecy, and state what HTTPS does not protect."
requires: [dns-and-request-flow, signatures-and-aead]
tags: [tls, https, cryptography, forward-secrecy]
related: [certificates-and-pki, sessions-and-cookies]
---
## Why you need it

> **Key idea:** **HTTPS** is simply HTTP running inside a **TLS** tunnel—protecting traffic against eavesdropping, tampering, and impostor servers.

Every time a customer types their password or card number on `https://cornercafe.example`, their browser and Corner Café's server perform a rapid cryptographic handshake before sending a single HTTP byte.

People still say "SSL certificate" out of habit, but **SSL 2.0 and SSL 3.0 are dead and broken**, and **TLS 1.0 and TLS 1.1 are deprecated** (RFC 8996). Modern servers should run **TLS 1.3** (RFC 8446) with **TLS 1.2** only where legacy clients require it.

> **TLS (Transport Layer Security):** the standard cryptographic protocol that secures network connections with encryption, integrity, and server authentication.

## How the TLS 1.3 handshake works

> **Key idea:** TLS 1.3 finishes key agreement and server authentication in **one round trip**, using **ephemeral keys** for forward secrecy.

Step through a customer's browser connecting to `https://cornercafe.example`:

```sequence
@steps
actor browser: Customer browser | TLS 1.3 client @blue
actor server: Corner Café | cornercafe.example:443 @green
browser -> server: ClientHello + ephemeral key share
= Browser lists supported TLS 1.3 AEAD ciphers and sends a fresh Diffie-Hellman key share.
server --> browser: ServerHello + key share + Certificate + signature
= Server sends its own fresh key share, its X.509 certificate, and a signature proving it owns the private key.
note browser: Verifies certificate chain & hostname @amber
= Browser confirms a trusted CA signed the cert for cornercafe.example.
browser -> server: Finished + encrypted GET /menu
= Both sides derive identical symmetric AEAD keys and exchange encrypted HTTP.
```

Three design wins in **TLS 1.3** (RFC 8446):

- **AEAD only:** weak legacy ciphers (RC4, 3DES, unauthenticated CBC) are completely removed—only authenticated encryption like AES-GCM and ChaCha20-Poly1305 is allowed.
- **Forward secrecy (mandatory):** every connection uses fresh ephemeral Diffie-Hellman keys (such as X25519). Even if an attacker steals Corner Café's long-term private certificate key next year, they **cannot decrypt** recorded past traffic.
- **Faster setup:** TLS 1.3 cuts the handshake to one round trip (1-RTT) instead of TLS 1.2's two round trips.

## What HTTPS guarantees—and what it does not

> **Key idea:** The browser padlock proves your **connection** is encrypted to that domain—never that the site itself is **honest or bug-free**.

| HTTPS **does** provide | HTTPS **does NOT** provide |
|---|---|
| **Confidentiality in transit:** Wi-Fi/ISP observers cannot read HTTP headers or bodies | **Site trustworthiness:** phishing sites get free valid HTTPS certificates in seconds |
| **Integrity in transit:** AEAD rejects tampered bytes on the wire | **Data-at-rest security:** once data reaches the server, TLS is finished |
| **Server authentication:** proves the server controls `cornercafe.example` | **Client authentication** (unless mutual TLS / mTLS is configured) or protection against SQLi/XSS |

> **You might think:** seeing the HTTPS padlock means a website is safe and legitimate.
>
> **Actually:** a padlock only means your connection to *that domain name* is encrypted. `https://cornercafe-free-prizes.example` can have a valid TLS certificate and still be a phishing scam.

## Common mistakes

- **Leaving TLS 1.0 or 1.1 enabled "just in case."** Old TLS versions expose downgrade and legacy cipher risks; enforce TLS 1.2+ (preferring TLS 1.3).
- **Assuming HTTPS protects passwords inside a breached database.** TLS ends at your web server or load balancer; still hash passwords with Argon2id/scrypt and encrypt sensitive data at rest.
- **Disabling TLS certificate verification in API clients (`verify=False`).** Skipping certificate checks lets any on-path attacker intercept your encrypted connection silently.

## Recap

- Use **TLS 1.3** (and TLS 1.2 where needed); SSL 2/3 and TLS 1.0/1.1 are deprecated (RFC 8996).
- The TLS 1.3 handshake combines ephemeral key exchange (**forward secrecy**), certificate-based **server authentication**, and **AEAD** bulk encryption in one round trip.
- HTTPS protects data **in transit** and verifies the server's domain—it does not vet a site's honesty or replace app security.

**You now know how TLS 1.3 encrypts a connection.** Next, lesson 12.2 explains how browsers actually know a server's certificate is trustworthy: **X.509 certificates, PKI, and HSTS**.
