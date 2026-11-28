---
slug: disk-encryption-and-edr
title: "Disk encryption and endpoint protection"
topic: endpoint-hardening
kind: concept
summary: "What full-disk encryption protects (and what it does not), how antivirus compares to EDR, and how application allow-listing hardens endpoints."
goal: "Explain the threat model of full-disk encryption and compare traditional antivirus, EDR, and application allow-listing."
requires: [os-hardening-basics]
tags: [endpoint-security, disk-encryption, edr, hardening]
related: [os-hardening-basics, malware-types, siem-and-detection]
---
## Why you need it

> **Key idea:** **Full-disk encryption** protects a **stolen, powered-off device**; **endpoint protection (EDR)** watches for threats while the device is **running**.

Corner Café's owner leaves the shop laptop in the back of a car, and it is stolen overnight. Without disk encryption, the thief simply removes the SSD, plugs it into another computer, and reads every accounting file and customer list—bypassing the Windows or macOS login screen completely.

## Full-disk encryption (data at rest)

> **Key idea:** **Full-disk encryption (FDE)** encrypts the entire drive on disk so a thief without your unlock passphrase or recovery key sees only random noise.

> **Full-disk encryption:** encrypting every block of a storage drive—OS files, temporary caches, and user data—so the drive is unreadable when powered off or removed.

Every major operating system includes built-in FDE:

- **Windows:** BitLocker (paired with a hardware **TPM** chip)
- **macOS:** FileVault
- **Linux:** LUKS / dm-crypt

Store recovery keys safely in an enterprise management vault or offline password manager—if you lose both the passphrase and recovery key, your own data is permanently unreadable.

> **You might think:** turning on BitLocker or FileVault stops ransomware or spyware from reading your files.
>
> **Actually:** once you unlock and boot the laptop, the OS decrypts files transparently for every program running under your account. FDE protects **physical theft of powered-off media**—it does **not** protect a running, unlocked machine from malware.

## Antivirus vs. EDR vs. application allow-listing

> **Key idea:** Modern **EDR** moves beyond static malware signatures to monitor **live process behavior** and isolate compromised devices quickly.

| Control | How it works | Strengths & limits |
|---|---|---|
| **Traditional Antivirus (AV)** | Matches files against known malware signatures and heuristics | Fast and low-noise for known threats; misses novel or fileless attacks |
| **EDR (Endpoint Detection and Response)** | Continuously records process trees, network connections, and registry/file changes; flags suspicious behavior and can isolate a host remotely | Catches attacker behavior even without a known malware file; requires alert monitoring |
| **Application allow-listing** | Permits **only** approved, signed binaries to execute; blocks everything else | Very strong for fixed-purpose machines like Corner Café's POS terminal; harder to manage on developer laptops |

## Practical endpoint posture for Corner Café

- **POS counter tablet:** full-disk encryption + automatic OS updates + strict app allow-listing (runs only the POS app).
- **Owner & bookkeeper laptops:** BitLocker/FileVault enabled, automatic screen lock after 5 minutes, standard (non-admin) daily account, host firewall on, and built-in endpoint protection / EDR.

## Common mistakes

- **Assuming disk encryption protects a running, unlocked laptop.** Pair FDE with strong screen-lock timers, patching, and EDR.
- **Saving the BitLocker/FileVault recovery key on a sticky note taped to the laptop.** Keep recovery keys in a secure, separate vault.
- **Leaving host firewalls turned off on laptops.** Laptops constantly move onto untrusted hotel and café Wi-Fi networks—keep the host firewall enabled everywhere.

## Recap

- **Full-disk encryption** (BitLocker, FileVault, LUKS) protects data at rest if a device or drive is lost or stolen, not while unlocked against running malware.
- **Traditional AV** catches known signatures; **EDR** monitors live behavior and enables rapid host isolation; **allow-listing** excels on single-purpose endpoints like POS terminals.
- Store encryption recovery keys safely and keep automatic screen locks and host firewalls active on every laptop.

**You have finished chapter 15.** Next, chapter 16 teaches how defenders actually **see** attacks happening—**security logging**, **SIEM & detection engineering**, and your Track 2 **Corner Café web hardening project**.
