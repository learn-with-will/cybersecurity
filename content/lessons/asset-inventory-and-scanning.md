---
slug: asset-inventory-and-scanning
title: "Asset inventory and vulnerability scanning"
topic: vulnerability-management
kind: concept
summary: "Why vulnerability management starts with an accurate asset inventory, how authenticated and unauthenticated scanners work, and how to handle scan noise."
goal: "Explain why continuous asset inventory is required before scanning and compare authenticated vs unauthenticated vulnerability scans."
requires: [threat-frameworks]
tags: [vulnerability-management, asset-inventory, scanning, cve]
related: [vulnerability-prioritization, devsecops-and-ci-checks]
---
## Why you need it

> **Key idea:** You **cannot patch what you do not know you run**—forgotten servers and shadow cloud apps cause some of the easiest breaches.

Corner Café Group now runs twelve store tablets, three cloud VMs, two databases, a staging server, and a marketing site. Six months ago, a contractor spun up a test server (`test-promo.cornercafe.example`) and forgot to delete it. Today, a critical CVE drops for its web server—and nobody patches it because it is not on any list.

**Vulnerability management** is the continuous cycle of discovering assets, scanning for weaknesses, prioritizing what matters, fixing them, and verifying the fix.

## Step zero: continuous asset inventory

> **Asset inventory:** a continuously updated catalog of every host, container, cloud account, domain, software package, and owner in your organization.

A static spreadsheet updated once a year goes stale in a week. Modern teams discover assets continuously from cloud APIs, DNS records, endpoint agents, and code repositories—and record **who owns** each asset so someone is accountable when a patch is needed.

## Authenticated vs. unauthenticated scanning

> **Key idea:** **Unauthenticated scans** show what an outsider sees; **authenticated scans** (or host agents) inspect installed packages from the inside with far higher accuracy.

| Scan type | How it works | Strengths & limits |
|---|---|---|
| **Unauthenticated (external) scan** | Probes public IPs and open ports from the outside without credentials | Shows your real internet-facing attack surface; misses internal packages and guesses versions from banners |
| **Authenticated (credentialed) scan** | Logs in with a dedicated read-only scan account (or runs an agent on the host) to list exact installed packages and patches | High accuracy and low false positives; catches local privilege-escalation flaws and unpatched libraries |
| **Software Composition Analysis (SCA)** | Scans app lockfiles (`package-lock.json`, `requirements.txt`) and container images in CI | Catches vulnerable open-source dependencies before they ever reach production (lesson 22.1) |

Only run vulnerability scanners against **systems you own or have written authorization to test**.

## False positives, false negatives, and verification

- **False positive:** the scanner flags a CVE that is not actually exploitable (for example, Linux distros often **backport** security fixes into an older version number, fooling naive banner checks).
- **False negative:** a real vulnerability exists, but the scanner missed it (for example, a custom app logic flaw or an unmonitored shadow server).
- **Rescan to verify:** never close a ticket just because someone clicked "upgrade"—rescan or check package versions to confirm the fix actually took effect.

> **You might think:** running a vulnerability scanner once a quarter is enough to stay secure.
>
> **Actually:** attackers scan the internet for newly published CVEs within **hours** of disclosure. Continuous discovery plus automated dependency and host scanning catches exposure in hours, not quarters.

## Common mistakes

- **Scanning without an owner assigned to each asset.** A PDF report with 400 findings sits untouched if nobody knows which team owns `test-promo.cornercafe.example`.
- **Relying only on unauthenticated external scans.** External scans miss internal hosts, backported patches, and application dependencies.
- **Confusing a vulnerability scan with a penetration test.** Scanners automatically check for *known* flaws; penetration testers think creatively about chained and logic bugs (lesson 19.1).

## Recap

- **Asset inventory** with clear ownership is the foundation of vulnerability management—shadow servers are prime targets.
- Combine **unauthenticated external scans** (attacker view), **authenticated/agent scans** (accurate package view), and **CI dependency scans**.
- Validate scanner findings against false positives (like backported patches) and always rescan to confirm remediation.

**You now know how vulnerabilities are found across a fleet.** Next, lesson 18.2 explains how to decide **which** findings to fix first using **CVSS 4.0, CISA KEV, and EPSS**.
