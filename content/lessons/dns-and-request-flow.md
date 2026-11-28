---
slug: dns-and-request-flow
title: "DNS and web request flow"
topic: networking-for-security
kind: concept
summary: "How DNS turns a domain name into an IP address, the full journey of a web request, and where attackers try to eavesdrop or spoof."
goal: "Trace a web request from DNS lookup to HTTP response and identify the security risks at each step."
requires: [tcp-ip-and-ports]
tags: [networking, dns, http, web-request]
related: [tcp-ip-and-ports, tls-and-https]
---
## Why you need it

> **Key idea:** Every web request crosses **multiple stops**, and each stop is a place an attacker might **listen or lie**.

You type `cornercafe.example` into your phone. Half a second later, the drink menu appears. A lot happened in that half second. Knowing the exact steps helps you understand DNS spoofing, man-in-the-middle attacks, and why HTTPS exists.

## DNS: the internet's phonebook

> **Key idea:** **DNS** translates human-friendly domain names into machine-friendly **IP addresses**.

Humans remember `cornercafe.example`, not `198.51.100.10`. Before your browser can open a connection, it asks the **Domain Name System (DNS)** for the IP address.

> **DNS (Domain Name System):** the distributed lookup system that maps domain names (like `cornercafe.example`) to IP addresses.

A DNS lookup works in a quick chain:

1. Your device checks its own **local cache** in case it just looked up that name.
2. If not cached, it asks a **recursive resolver** (often run by your ISP, your office, or a public provider).
3. If not cached, the resolver walks the DNS tree: from the **root** servers, to the `.example` **TLD** servers, down to Corner Café's **authoritative nameserver**.
4. The authoritative server returns the IP address (`198.51.100.10`), and the resolver caches it for a set time (**TTL**, or Time To Live).

## The full journey of a web request

> **Key idea:** A browser resolves the **name**, opens a **TCP connection**, negotiates **TLS**, and exchanges **HTTP messages**.

Step through a customer loading Corner Café's menu:

```sequence
@steps
actor phone: Customer phone | browser @blue
actor dns: DNS resolver | port 53 @amber
actor web: Corner Café server | 198.51.100.10:443 @green
phone -> dns: Where is cornercafe.example?
= Your phone asks DNS to turn the domain name into an IP address.
dns --> phone: 198.51.100.10
= The resolver returns the server's IP address (or a cached copy).
phone -> web: TCP handshake + TLS setup | port 443
= Your phone establishes a reliable TCP connection and verifies the server with TLS.
phone -> web: GET /menu HTTP/1.1
= Inside the encrypted tunnel, the browser requests the menu page.
web --> phone: 200 OK (HTML menu)
= The server sends back the menu; the browser draws it on screen.
```

## Where attackers try to interfere

> **Key idea:** Unprotected DNS and unencrypted HTTP let an on-path attacker **redirect**, **read**, or **modify** your traffic.

Look at three classic network threats along that path:

- **Eavesdropping (passive sniffing):** on plain HTTP or unencrypted Wi-Fi, an observer captures everything sent—passwords, emails, and order details—without changing a byte.
- **On-path tampering (man-in-the-middle):** an attacker sitting between the customer and server silently alters the page in transit, such as injecting a fake payment form.
- **DNS spoofing:** if an attacker forges a fake DNS reply, `cornercafe.example` points to the attacker's lookalike server instead of `198.51.100.10`.

> **You might think:** a shady café Wi-Fi router can always read your passwords if you connect to it.
>
> **Actually:** with **HTTPS** (TLS, Chapter 12), the browser verifies the server's certificate. The Wi-Fi operator can see *which domain* you reached, but **cannot read or silently alter** the contents.

## Protecting the lookup and the connection

> **Key idea:** Defenders pair **encrypted DNS** with **HTTPS** so neither the lookup nor the request travels naked.

Modern browsers and operating systems protect both halves of the journey:

- **DNS over HTTPS (DoH)** or **DNS over TLS (DoT)** encrypts DNS lookups so a local Wi-Fi snooper cannot read or forge your DNS answers on the wire.
- **DNSSEC** adds cryptographic signatures to DNS records so resolvers can verify answers were not tampered with.
- **HTTPS (HTTP over TLS)** encrypts the HTTP request and response and proves you are talking to the real `cornercafe.example` server.

## Common mistakes

- **Assuming DNS replies are always trustworthy.** Plain UDP DNS has no built-in encryption or authentication; use HTTPS to verify the server you actually reach.
- **Forgetting that HTTPS still reveals the domain name.** Even with HTTPS, network observers can usually see which site you visited (via DNS or TLS server name), though not the specific page path or data.
- **Leaving HTTP port 80 serving sensitive pages.** Port 80 should only redirect visitors immediately to HTTPS on port 443.

## Recap

- **DNS** translates domain names like `cornercafe.example` into IP addresses using caches and authoritative servers.
- Every web request follows a chain: DNS lookup → TCP handshake → TLS setup → HTTP request and response.
- Unprotected network paths invite eavesdropping, on-path tampering, and DNS spoofing.
- Combining encrypted DNS (DoH/DoT) with HTTPS protects both the lookup and the data in transit.

**You have finished chapter 4.** Next, chapter 5 opens **Cryptography**—clearing up the difference between encoding, encryption, and hashing so you know how data is actually protected.
