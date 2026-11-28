---
slug: ids-ips-waf-vpn
title: "IDS, IPS, WAF and VPNs"
topic: network-defense
kind: concept
summary: "Clear distinctions between IDS, IPS, WAFs, and VPNs—how each inspects or protects network traffic and where each fits in defense in depth."
goal: "Distinguish IDS, IPS, WAF, and VPNs, compare signature vs anomaly detection, and place each control accurately in a network."
requires: [firewalls-and-segmentation]
tags: [network-security, ids, ips, waf, vpn]
related: [firewalls-and-segmentation, siem-and-detection]
---
## Why you need it

> **Key idea:** Firewalls decide **which ports** may connect; **IDS, IPS, WAFs, and VPNs** detect attacks, filter HTTP, and encrypt remote links.

Network security vendors love acronyms. Beginners often blur **IDS**, **IPS**, **WAF**, and **VPN** into one vague bucket. Each tool sits in a different spot and solves a different problem.

## Four distinct network controls

| Control | Full name | Mode / layer | What it does |
|---|---|---|---|
| **IDS** | Intrusion Detection System | **Passive** (watches a copy of traffic) | Detects suspicious patterns and sends **alerts**; does **not** block traffic |
| **IPS** | Intrusion Prevention System | **Inline** (traffic flows through it) | Detects suspicious patterns and can **drop or block** traffic in real time |
| **WAF** | Web Application Firewall | **Inline at HTTP/HTTPS (Layer 7)** | Inspects HTTP requests (URLs, headers, bodies) to block common web attacks like SQLi/XSS probes and bots |
| **VPN** | Virtual Private Network | **Encrypted tunnel** (WireGuard, IPsec, TLS) | Encrypts traffic between a remote device or branch and a private network across the public internet |

## IDS vs. IPS: detect vs. block

> **Key idea:** **IDS** alerts without risking accidental outages; **IPS** blocks inline but can break real traffic on a false positive.

Both IDS and IPS inspect traffic using two detection approaches:

- **Signature-based detection:** matches known attack patterns (like a known exploit payload). Very accurate for known attacks, but blind to brand-new techniques.
- **Anomaly-based detection:** learns normal traffic baselines and flags unusual spikes or weird behavior. Can spot novel attacks, but generates more **false positives**.

Because an **IPS** sits inline, a bad rule can accidentally drop legitimate Corner Café customer orders. Teams often run new rules in **detect-only (IDS)** mode first, tune out false positives, and only then switch proven rules to **block (IPS)** mode.

## Where a WAF fits (and where it does not)

> **Key idea:** A **WAF** buys time and blocks noisy automated web scanners, but it **never** replaces fixing bugs in your app code.

A **Web Application Firewall** terminates HTTPS at the edge (often at a CDN or reverse proxy) so it can inspect the decrypted HTTP request before forwarding it to Corner Café's backend. It is great at:

- Blocking automated vulnerability scanners and credential-stuffing bots.
- Providing a **virtual patch** while developers fix an urgent bug in production code.
- Enforcing rate limits on login and checkout endpoints.

> **You might think:** putting a WAF in front of Corner Café's API means you no longer need parameterized SQL queries or output encoding.
>
> **Actually:** determined attackers bypass WAF signatures using encoding tricks and app-specific logic flaws. A WAF is **defense in depth**, never a substitute for secure code.

## VPNs for encrypted remote access

> **Key idea:** A **VPN** builds an encrypted tunnel for administrative or branch access—it is **not** a magic shield against phishing or malware.

When Corner Café's owner needs SSH access to the server from home or travel Wi-Fi, connecting through a modern **VPN** (such as **WireGuard** or IPsec/TLS VPN) encrypts the link and lets the server firewall accept SSH **only** from the VPN's private address—hiding port 22 from the public internet completely.

Note the limit of commercial consumer VPNs: they hide your traffic from the local Wi-Fi hotspot and move your exit IP to the VPN provider, but they do **not** make you anonymous, stop phishing, or protect you if you download malware.

## Common mistakes

- **Treating IDS and IPS as identical.** IDS detects and alerts out-of-band; IPS sits inline and actively blocks.
- **Using a WAF as a permanent excuse to skip code fixes.** Virtual patching buys hours or days—still fix the underlying SQLi or XSS bug.
- **Assuming a VPN replaces zero trust or MFA.** Once inside a flat corporate VPN without MFA or segmentation, a stolen laptop can reach internal hosts.

## Recap

- **IDS** passively detects and alerts; **IPS** sits inline and blocks threats in real time.
- **WAFs** inspect Layer 7 HTTP traffic to filter common web probes, bots, and rate-limit abuse as defense in depth.
- **VPNs** (WireGuard, IPsec, TLS) create encrypted tunnels for remote administration and private network access.

**You have finished chapter 14.** Next, chapter 15 shifts from the network to the machines themselves: **Endpoint and OS hardening**.
