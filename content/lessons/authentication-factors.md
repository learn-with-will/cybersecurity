---
slug: authentication-factors
title: "Authentication factors and passwords"
topic: authentication
kind: concept
summary: "The three authentication factors, modern NIST SP 800-63-4 password rules, and why phishing-resistant MFA beats SMS codes."
goal: "Classify the three authentication factors, apply NIST SP 800-63-4 password guidance, and rank MFA methods by phishing resistance."
requires: [signatures-and-aead]
tags: [authentication, passwords, mfa, passkeys, nist]
related: [password-storage, social-engineering, sessions-and-cookies]
---
## Why you need it

> **Key idea:** **Authentication** proves **who you are**—and weak logins are the easiest front door for attackers.

Every morning, Corner Café's owner, bookkeeper, and baristas sign into the ordering dashboard. If an attacker steals the owner's password from another breached site, they walk straight through the front door looking like the owner.

Good authentication makes stolen passwords far harder to guess and useless on their own.

> **Authentication (AuthN):** verifying that a user or system really is who they claim to be.

## The three authentication factors

> **Key idea:** Strong login combines **two different kinds of proof**, not two copies of the same kind.

Every login proof belongs to one of three **authentication factors**:

| Factor | Plain English | Examples at Corner Café |
|---|---|---|
| **Knowledge** | Something you **know** | A password, passphrase, or PIN |
| **Possession** | Something you **have** | A hardware security key, a phone running an authenticator app, a passkey on your device |
| **Inherence** | Something you **are** | A fingerprint or face scan unlocking a device |

> **Multi-factor authentication (MFA):** requiring proof from **two or more** distinct factor categories before granting access.

Asking for a password *plus* your mother's maiden name is **not** true MFA—both are "something you know." Pairing a password with a hardware key or authenticator app is real MFA.

## Modern password rules (NIST SP 800-63-4)

> **Key idea:** **Length and uniqueness** beat short, weird passwords—and forced 90-day rotation does more harm than good.

**NIST SP 800-63-4** (*Digital Identity Guidelines*, finalized July 2025) replaces old, frustrating password myths with evidence-based rules:

- **Prefer long passphrases.** A random four-word passphrase like `warm-espresso-morning-rain` is easier to type and much harder to crack than `P@ssw0rd!`. (NIST SP 800-63-4 recommends at least 8 characters with MFA, or 15 characters when a password is used alone.)
- **Never reuse passwords across sites.** Use a **password manager** so every account gets a unique random password.
- **Drop arbitrary complexity rules.** Forcing "one uppercase, one symbol, one number" leads to predictable patterns.
- **Stop periodic forced rotation.** Only force a password change when there is evidence of compromise.
- **Check against breached-password lists.** Block passwords already known from public data breaches.

> **You might think:** requiring a symbol, a number, and a password change every 60 days makes accounts safer.
>
> **Actually:** NIST SP 800-63-4 advises **against** both. Users respond with predictable tweaks (`Spring2026!`) and write passwords down. Long, unique passwords plus MFA are vastly stronger.

## Ranking MFA methods by strength

> **Key idea:** All MFA helps, but **FIDO2/WebAuthn passkeys** stop phishing that defeats SMS and 6-digit codes.

Not every second factor resists a clever phishing page equally well:

| MFA method | How it works | Phishing resistance |
|---|---|---|
| **SMS / voice OTP** | Sends a 6-digit code over the phone network | **Weakest MFA**—vulnerable to phishing and SIM swapping (still far better than no MFA) |
| **Authenticator app (TOTP)** | Generates a rotating 6-digit code locally on your phone | **Stronger**—immune to SIM swap, but a user can still be tricked into typing the code into a fake site |
| **FIDO2 / WebAuthn (hardware key or passkey)** | Signs a cryptographic challenge bound to the exact website domain | **Phishing-resistant**—the device refuses to sign for a lookalike domain like `cornercafe-login.example` |

For Corner Café's owner and bookkeeper accounts, **FIDO2 security keys or passkeys** are the gold standard.

## Common mistakes

- **Reusing the same password across services.** One breach on an unrelated forum hands attackers your café admin account via credential stuffing.
- **Treating security questions as MFA.** Security questions are weak knowledge factors, often guessable from social media.
- **Assuming any MFA stops phishing.** Real-time phishing kits can relay SMS and TOTP codes; use FIDO2/WebAuthn for high-value accounts.

## Recap

- **Authentication** proves identity using three factor types: knowledge, possession, and inherence.
- **NIST SP 800-63-4** favors long, unique passphrases, password managers, and breached-password screening over complexity rules and periodic rotation.
- **MFA** is the single biggest account-security upgrade; prefer **FIDO2/WebAuthn passkeys** over TOTP apps over SMS codes.

**You now know how users prove who they are.** Next, lesson 6.2 shows how Corner Café's server must store those passwords safely in its database.
