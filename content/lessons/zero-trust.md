---
slug: zero-trust
title: "Zero trust architecture"
topic: security-principles
kind: concept
summary: "Why network perimeters alone fail, what NIST SP 800-207 zero trust means in plain English, and how to apply it step by step."
goal: "Explain why perimeter-only security fails and describe the core tenets of NIST SP 800-207 zero trust architecture."
requires: [defense-in-depth-and-least-privilege]
tags: [principles, zero-trust, nist, architecture]
related: [defense-in-depth-and-least-privilege, firewalls-and-segmentation]
---
## Why you need it

> **Key idea:** Being **inside the office network** no longer proves a device or user is safe.

For decades, companies guarded their networks like a medieval castle. A strong wall (a firewall) sat at the edge. Everything outside was untrusted. Everything inside the office was trusted.

Now look at Corner Café today:

- The owner checks sales from home Wi-Fi and a phone on cellular data.
- Orders live in a cloud service outside the shop.
- Customers connect to the café's guest Wi-Fi right next to the counter tablet.

There is no single wall anymore. Worse, if one laptop inside the old castle gets infected, the attacker can roam freely across every internal system.

## Never trust, always verify

> **Key idea:** **Zero trust** replaces "trust the inside network" with **verify every request, every time**.

> **Zero trust:** a security architecture (defined in **NIST SP 800-207**) where no user, device, or network location is trusted automatically—every access request must be verified.

Zero trust does not mean you distrust your coworkers as human beings. It means the **network location alone** grants zero special privileges.

Compare the old perimeter model with zero trust:

| Question | Perimeter ("castle and moat") | Zero trust (NIST SP 800-207) |
|---|---|---|
| **Where is trust granted?** | Inside the office network or VPN | Nowhere by default—earned per request |
| **How often is access checked?** | Mostly at the outer gate | On every session and sensitive resource |
| **What if one laptop is breached?** | Attacker moves sideways across the LAN | Isolated segments and strict checks block sideways movement |
| **How does remote work fit?** | Awkward—everything funnels through one gate | Natural—same checks apply from office, home, or cloud |

## How zero trust works in practice

> **Key idea:** Every request is checked using **identity**, **device health**, and **least privilege**.

Step through a zero-trust access check when Corner Café's bookkeeper opens payroll:

```sequence
@steps
actor user: Bookkeeper | laptop at home @blue
actor gate: Policy point | verifies request @primary
actor app: Payroll app | sensitive resource @green
user -> gate: Requests payroll page | sends identity & device info
= The request includes who is signing in and the state of their laptop.
note gate: Checks identity, MFA, device patch level, and role @amber
= Being on office Wi-Fi is not enough; every signal must pass policy.
gate -> app: Grants short-lived access | payroll only
= The bookkeeper gets least-privilege access to payroll, not the POS system.
app --> user: Loads payroll data
= Access is logged and expires automatically after the session ends.
```

Three habits bring zero trust to life:

1. **Verify explicitly:** check strong user identity (such as MFA), device health, and request context on every sensitive resource.
2. **Enforce least privilege:** grant narrow, time-limited access to one app or dataset instead of the entire internal network.
3. **Assume breach:** segment networks, encrypt internal traffic too, and log access so an intruder cannot move silently.

> **You might think:** zero trust is a product you buy from a vendor and plug into your router.
>
> **Actually:** zero trust is an **architecture and journey**, not a single box. You build it over time using identity controls, MFA, segmentation, encryption, and monitoring.

## Starting small at Corner Café

> **Key idea:** Even a small team can adopt zero trust **one practical step at a time**.

Corner Café does not need enterprise budgets to apply zero trust thinking:

- Put customer Wi-Fi on a separate network from the POS tablet and office laptop.
- Require strong sign-in plus MFA for every cloud app, even when signed in from the shop.
- Give each staff member their own least-privilege login instead of sharing a counter account.
- Encrypt traffic between the ordering site and its API, even inside the same cloud region.

## Common mistakes

- **Buying a "zero trust" product without changing access habits.** A tool cannot fix shared passwords or over-broad admin permissions.
- **Trusting internal traffic without encryption.** Attackers who reach one internal host can sniff unencrypted traffic if you only encrypt at the public edge.
- **Trying to switch everything overnight.** Zero trust works best as a phased migration, starting with your most sensitive assets first.

## Recap

- Perimeter-only ("castle and moat") security breaks down with cloud apps, remote work, and lateral movement.
- **Zero trust** (NIST SP 800-207) means **never trust by network location; always verify** every access request.
- It combines explicit identity and device checks, least-privilege access, encryption, and micro-segmentation.
- Zero trust is an architecture you build in phases, never a single product you buy.

**You have finished chapter 3.** Next, chapter 4 explains just enough networking—TCP/IP, ports, and DNS—so you can see how data travels across the wire and where attackers try to intercept it.
