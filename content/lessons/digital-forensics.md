---
slug: digital-forensics
title: "Digital forensics and evidence handling"
topic: incident-response
kind: concept
summary: "How investigators preserve fragile digital evidence using the order of volatility, cryptographic hashes, chain of custody, and blameless post-incident reviews."
goal: "Apply the order of volatility, hash-verified evidence preservation, and chain of custody during an incident investigation."
requires: [incident-response-lifecycle]
tags: [forensics, incident-response, chain-of-custody, volatility]
related: [incident-response-lifecycle, encoding-encryption-hashing]
---
## Why you need it

> **Key idea:** Digital evidence is **fragile**—one careless reboot or file edit can erase the exact clues you need to prove what happened.

When Corner Café Group discovers an intruder on its ordering server, investigators need reliable answers: *How did they get in? Did they export customer card or email data? Do we legally need to notify customers?* **Digital forensics** (NIST SP 800-86) ensures those answers stand up to technical and legal scrutiny.

> **Digital forensics:** the disciplined process of collecting, preserving, analyzing, and reporting digital evidence without altering the original data.

## The order of volatility

> **Key idea:** Always collect the **most fragile (volatile) data first**—what disappears when power is lost goes before disk drives and backups.

Per **RFC 3227** (*Guidelines for Evidence Collection and Archiving*), collect evidence from **most volatile** to **least volatile**:

| Priority | Evidence source | Why it vanishes |
|---|---|---|
| **1 (Most volatile)** | CPU registers, cache, and **RAM (memory)** | Lost instantly on reboot or power-off; holds running malware and decryption keys |
| **2** | Active network connections, routing tables, running process list | Changes second by second as connections close |
| **3** | Temporary files (`/tmp`, swap space) | Overwritten rapidly during normal OS activity |
| **4** | Local hard drive / SSD contents and cloud disk snapshots | Persists across reboots until overwritten |
| **5 (Least volatile)** | Centralized remote logs, offline backups, archival media | Stored off-host and preserved long-term |

In cloud environments, taking a **VM memory + disk snapshot** and isolating the instance via security groups (blocking network traffic while keeping it powered on) preserves volatile state cleanly.

## Hashing and chain of custody

> **Key idea:** Never analyze the **original** evidence directly—hash it, work on a **verified copy**, and log every person who touches it.

1. **Bit-for-bit forensic copy:** acquire an image of the disk or log bundle using write-blocking or cloud snapshots, and run all analysis on a **working copy**.
2. **Cryptographic integrity hash (SHA-256):** compute a SHA-256 digest of the evidence immediately upon collection and record it. Later, anyone can re-hash the copy and prove mathematically that not a single bit changed.
3. **Chain of custody:** maintain a dated, signed log recording **who** collected the evidence, **when** (UTC), **where** it came from, its **SHA-256 hash**, and every time it was transferred or accessed.

> **Chain of custody:** a chronological audit trail documenting the collection, custody, transfer, and analysis of evidence to prove it was not tampered with.

## Blameless post-incident reviews

> **Key idea:** Ask **"what system gap allowed this?"** instead of **"who do we blame?"**

After recovery, run a **blameless postmortem** (with legal counsel involved for sensitive breaches):

- Reconstruct an objective UTC timeline from verified logs and evidence.
- Identify **contributing systemic causes** (missing MFA, overly broad IAM role, noisy un-tuned SIEM alert).
- Assign concrete, owner-backed follow-up tickets with due dates.

> **You might think:** running `ls` or opening suspect files on a live compromised server is harmless.
>
> **Actually:** touching files on a live machine alters timestamps, overwrites memory buffers, and can trigger attacker cleanup scripts. Isolate the host, capture volatile evidence and snapshots first, and analyze copies offline.

## Common mistakes

- **Powering off a compromised server before capturing memory or active connections.** Pulling the plug wipes RAM—often destroying fileless malware and live session clues.
- **Skipping SHA-256 hashes or chain-of-custody logs.** Without provenance and integrity proofs, evidence may be unusable in legal disputes or insurance claims.
- **Turning postmortems into finger-pointing sessions.** Blame makes staff hide future security signals; blameless reviews fix root causes.

## Recap

- Collect evidence in **order of volatility** (RAM and active network state first, disk and backups later).
- Preserve originals untouched, compute **SHA-256 hashes** immediately, analyze working copies, and maintain a **chain of custody**.
- Close every incident with a **blameless post-incident review** that turns root causes into concrete engineering fixes.

**You have finished chapter 20.** Next, chapter 21 tackles **Cloud and container security**—shared responsibility, misconfigurations, container isolation, and Kubernetes basics.
