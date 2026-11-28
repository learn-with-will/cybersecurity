---
slug: defense-in-depth-and-least-privilege
title: "Defense in depth and least privilege"
topic: security-principles
kind: concept
summary: "Six timeless security design principles—defense in depth, least privilege, fail-safe defaults, separation of duties, complete mediation, and open design."
goal: "Apply defense in depth, least privilege, and related design principles to evaluate and improve a system's security."
requires: [threat-frameworks]
tags: [principles, defense-in-depth, least-privilege, design]
related: [zero-trust, access-control-models]
---
## Why you need it

> **Key idea:** Tools change every year, but **six core design principles** stay true across every system.

Corner Café could buy a fancy front-door lock and leave the cash drawer open all night. If the lock fails once, everything is gone.

Good security engineers never bet the whole business on one control. They build on proven design principles—most first written down by Saltzer and Schroeder in 1975—that still guide modern software and cloud architecture today.

## Defense in depth

> **Key idea:** Stack **independent layers** of defense so no single failure causes a full breach.

> **Defense in depth:** placing multiple independent security controls in layers, so if one layer fails, the next layer still slows, blocks, or detects the attacker.

See how layers protect Corner Café's customer order database:

```flow
@steps
req: Incoming request | from the internet @blue
auth: Login & second factor | blocks stolen passwords @primary
role: Role check | blocks wrong account @green
db: Scoped DB user | read-only on menu @green
logs: Security alerts | spots unusual queries @amber
req -> auth: Layer 1
= Even if someone guesses a password, a second factor stops the login.
auth -> role: Layer 2
= Even with a valid login, a barista account cannot open payroll data.
role -> db: Layer 3
= Even if app code has a bug, the database user cannot delete tables.
db -> logs: Layer 4
= Even if something slips through, alerts notify the owner quickly.
```

Notice the word **independent**. Putting three identical copies of the same weak lock on one door is not defense in depth—one key opens all three.

## Least privilege

> **Key idea:** Give every person and program **only the access needed** for its job, and nothing more.

> **Least privilege:** granting each user, account, or service the minimum permissions required to perform its intended task, for only as long as needed.

At Corner Café:

- A **barista** can view incoming drink orders and mark them ready. They cannot refund card payments or export the customer email list.
- The **ordering website** can read menu items and insert new orders. It cannot edit staff payroll.
- The **owner** uses a normal account for daily email and only signs into the admin account when changing settings.

Least privilege shrinks the **blast radius**—the maximum damage an attacker can do if an account is compromised.

## Four more timeless principles

> **Key idea:** **Fail-safe defaults**, **separation of duties**, **complete mediation**, and **open design** close common design loopholes.

| Principle | Plain-English rule | Corner Café example |
|---|---|---|
| **Fail-safe defaults** | Deny access by default; allow only what is explicitly granted | A brand-new staff account starts with zero permissions until assigned a role |
| **Separation of duties** | Split sensitive tasks across two people or steps | One person submits a supplier invoice; another approves the bank transfer |
| **Complete mediation** | Check permission on **every** access, not just once | Check the user's role on every API request, not only when hiding a UI button |
| **Open design** | Security should rely on secret keys, never on hiding how the system works | Use public, peer-reviewed encryption standards instead of a secret home-made formula |

> **You might think:** hiding how your system works ("security through obscurity") keeps attackers out.
>
> **Actually:** obscurity buys tiny delay at best and collapses the moment anyone inspects your app. **Open design** (Kerckhoffs's principle) assumes attackers know the design and protects the secret keys and controls instead.

## Fail closed vs. fail open

> **Key idea:** When a security check crashes, **fail closed** (deny access) unless human safety demands otherwise.

Suppose Corner Café's permission service times out during an admin request:

- **Fail open:** the app skips the check and lets the request through. An attacker who crashes the service gains admin access.
- **Fail closed:** the app rejects the request with an error until the check works again.

In physical buildings, fire doors fail open so people can escape. In software access checks, you almost always want to **fail closed**.

## Common mistakes

- **Using one shared admin account for daily work.** If that account is phished, the attacker inherits full control immediately.
- **Skipping permission checks after login.** Logging in proves who you are; complete mediation means checking whether you may perform *each* action.
- **Relying on hidden URLs as security.** Hiding `/secret-admin-99` does not replace real authentication and authorization.

## Recap

- **Defense in depth** layers independent controls so one failure does not become a full breach.
- **Least privilege** limits every user and program to only the permissions its job requires.
- **Fail-safe defaults** deny by default and fail closed when security checks error.
- **Separation of duties**, **complete mediation**, and **open design** prevent single-person abuse, skipped checks, and fragile secrecy.

**You now have the core design principles of security.** Next, lesson 3.2 shows how modern networks apply these ideas in **zero trust architecture**.
