---
slug: project-cafe-baseline
title: "Project: the Corner Café security baseline"
topic: malware-and-social-engineering
kind: build
summary: "Apply Track 1 by assembling a practical security baseline for Corner Café: assets, RBAC roles, NIST SP 800-63-4 auth, permissions, and phishing checks."
goal: "Build a complete Track 1 security baseline covering assets, access roles, authentication policy, file permissions, and phishing defenses."
requires: [social-engineering]
tags: [project, foundations, baseline, access-control, authentication]
related: [cia-triad, access-control-models, authentication-factors, social-engineering]
---
## What you'll build

> **Key idea:** Strong security starts with **clear, boring fundamentals**—knowing what you own, who can touch it, and how to recover.

You are setting up the first security baseline for **Corner Café** before its ordering app scales up. You will assemble five concrete artifacts that apply everything from Chapters 1 through 8:

```text
Corner Café Security Baseline (Track 1)
├── 1. Asset & CIA priority table       (Chapters 1–2)
├── 2. Staff RBAC role matrix           (Chapters 3 & 7)
├── 3. Authentication & storage policy  (Chapters 5–6)
├── 4. Server config permissions check  (Chapters 4 & 7)
└── 5. Malware & BEC defense checklist  (Chapter 8)
```

## Steps

**Step 1. Map Corner Café's top assets and risks.** List four assets: the customer order list, menu prices, the ordering server config file, and the payment terminal. For each one, identify which CIA pillar hurts most if broken and one realistic threat vector.

**Step 2. Define least-privilege roles.** Create a role matrix for three staff roles (`barista`, `bookkeeper`, `owner`) across four actions: mark drinks ready, view customer emails, export payroll, and change staff permissions. Start every cell as **Deny**.

**Step 3. Write the authentication and password-storage rules.** Follow **NIST SP 800-63-4** and **OWASP** guidance: specify password length rules, MFA requirements (distinguishing owner/bookkeeper from general accounts), and how the backend must hash stored passwords.

**Step 4. Lock down the server config and ports.** Write the exact Linux permission command to protect `config.json` and list which ports should be open vs. closed to the public internet.

**Step 5. Write the malware and phishing safety net.** Add three concrete rules: backup strategy against ransomware, out-of-band verification for vendor bank changes, and what staff should do if they suspect they clicked a phishing link.

## Check your work

Verify your baseline against these five checks before reading the solution:

1. Every asset names a **specific** CIA impact, not just "gets hacked."
2. No barista can export payroll or change permissions (**least privilege** and **fail-safe defaults**).
3. Your password policy **does not** require 30-day rotation or arbitrary symbol rules, and **never** uses SHA-256 for password storage.
4. `config.json` is readable only by its owner (`600`), and database port `5432` is never exposed publicly.
5. Ransomware recovery relies on **tested offline backups**, and vendor payment changes require an **out-of-band callback**.

## Solution

**1. Asset & CIA priority table**

| Asset | Top CIA risk | Realistic attack vector | First defense |
|---|---|---|---|
| Customer order list | Confidentiality | Reused password on admin login | Unique passphrase + FIDO2 MFA |
| Menu prices | Integrity | Missing role check on price API | Server-side `owner` role check |
| `config.json` (DB creds) | Confidentiality | Over-broad file permissions | `chmod 600` owned by `cafe-app` |
| POS / ordering tablet | Availability | Ransomware or guest Wi-Fi attack | Separate guest Wi-Fi + offline backups |

**2. Staff RBAC role matrix**

| Action | Barista | Bookkeeper | Owner |
|---|---|---|---|
| Mark drinks ready | Allow | Deny | Allow |
| View customer emails | Deny | Deny | Allow |
| Export payroll | Deny | Allow | Allow |
| Change staff roles | Deny | Deny | Allow |

**3. Authentication & storage policy (`auth-policy.yaml`)**

```yaml
# docs/auth-policy.yaml
passwords:
  min_length_with_mfa: 8
  min_length_single_factor: 15
  block_breached_passwords: true
  periodic_forced_rotation: false
  storage_kdf: argon2id   # fallback: scrypt with unique 16-byte random salt

mfa:
  owner_and_bookkeeper: fido2-passkey
  barista: totp-or-passkey
```

**4. Server file permissions & port posture (`baseline-check.sh`)**

```bash
# scripts/baseline-check.sh
# Restrict credentials file to owner read/write only
chmod 600 /etc/cornercafe/config.json

# Public internet exposure:
#   443 (HTTPS) -> OPEN
#    80 (HTTP)  -> Redirect immediately to 443
#  5432 (DB)    -> CLOSED to public internet (private subnet only)
```

**5. Malware & BEC defense rules**

- **3-2-1 offline backups:** keep 3 copies of accounting and order records, on 2 media types, with 1 copy offline or immutable—tested quarterly.
- **Out-of-band payment verification:** any supplier bank-account change or wire over $500 requires calling the supplier on a previously saved phone number plus a second approver.
- **Blameless reporting:** staff report suspicious emails or accidental clicks immediately so the team can rotate sessions and block the sender fast.

## Recap

- A real security baseline starts with assets, least-privilege roles, strong authentication, minimal exposed ports, and recovery backups.
- NIST SP 800-63-4 favors long unique passphrases, breached-password checks, and FIDO2 passkeys over forced rotation.
- Technical controls (`chmod 600`, Argon2id/scrypt, separate Wi-Fi, offline backups) protect Corner Café even when human mistakes happen.

**You have finished Track 1 (Foundations)!** Next, Track 2 (**Hands-on defense**) opens with Chapter 9: **Web application security**, HTTP trust boundaries, and the **OWASP Top 10:2025**.
