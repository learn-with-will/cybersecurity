---
slug: governance-and-risk
title: "Security governance and risk management"
topic: governance-risk-compliance
kind: concept
summary: "How organizations steer security through policies, standards, procedures, clear ownership, risk registers, and the four risk treatments."
goal: "Distinguish policies, standards, procedures, and guidelines, run a basic risk management cycle, and choose among the four risk treatments."
requires: [risk-and-vulnerabilities]
tags: [governance, risk-management, grc, policy]
related: [compliance-and-privacy, security-program-design, vulnerability-prioritization]
---
## Why you need it

> **Key idea:** Technical controls fail over time without **governance**—clear rules, named owners, and a structured way to make risk trade-offs.

When Corner Café was one shop, the owner made every security decision in their head. Now **Corner Café Group** has 60 employees across six locations. Without written rules and clear ownership, one store turns off MFA, another skips backups, and nobody knows who approves a new cloud vendor.

> **Security governance:** the leadership framework of policies, roles, accountability, and oversight that aligns security decisions with business goals.

## The document hierarchy

> **Key idea:** Separate **what must be true** (policy) from **specific minimums** (standard) and **step-by-step instructions** (procedure).

| Document | Mandatory? | Purpose | Corner Café Group example |
|---|---|---|---|
| **Policy** | Yes | High-level management mandate—rarely changes | "All staff accounts must use multi-factor authentication." |
| **Standard** | Yes | Specific, measurable technical requirement | "Owner and finance accounts must use FIDO2 passkeys; passwords stored with Argon2id." |
| **Procedure (Runbook)** | Yes | Step-by-step operational instructions | "How to revoke a lost YubiKey and issue a replacement in 5 steps." |
| **Guideline** | Optional | Helpful best-practice advice | "Tips for organizing shared entries in the password manager." |

Keeping policies short and stable lets procedures evolve as tools change without rewriting executive policy every quarter.

## The risk management cycle and four treatments

> **Key idea:** Every identified risk goes into a **risk register** and receives one of **four deliberate treatments**—never silent neglect.

Following **NIST SP 800-30 / SP 800-37**, risk management is a continuous four-step cycle:

1. **Identify** valuable assets, threats, and weaknesses.
2. **Assess** likelihood and impact (qualitatively as Low/Medium/High, or quantitatively in dollars).
3. **Treat** each risk deliberately with a named owner.
4. **Monitor & review** regularly as systems and threats change.

| Risk treatment | Plain-English meaning | Corner Café Group example |
|---|---|---|
| **Mitigate (Reduce)** | Add controls to lower likelihood or impact | Enforce FIDO2 passkeys and parameterized SQL queries |
| **Transfer (Share)** | Shift part of the financial or operational burden to another party | Use a PCI-compliant payment gateway instead of storing card numbers; carry cyber insurance |
| **Avoid** | Stop the risky activity altogether | Decide **not** to store customer birthdates or government IDs at all |
| **Accept** | Knowingly live with a small residual risk—with owner sign-off and an expiry date | Accept minor risk on an offline menu-display TV rather than spending $10,000 |

> **You might think:** buying cyber insurance means you transferred all your security risk.
>
> **Actually:** insurance only offsets **some financial costs**—it cannot restore lost customer trust or prevent downtime, and insurers now require baseline controls (MFA, offline backups, patching) before paying claims.

## Common mistakes

- **Writing 80-page policies that nobody reads or enforces.** Short, clear policies backed by measurable standards and automated checks actually work.
- **Listing risks in a register without a named owner or review date.** Unowned risks never get fixed.
- **Confusing risk avoidance with risk acceptance.** Avoidance removes the risky activity completely; acceptance keeps the activity and documents the remaining risk.

## Recap

- **Governance** sets direction and accountability through four layers: **Policies** (mandates), **Standards** (specific minimums), **Procedures** (how-to steps), and **Guidelines** (optional tips).
- Risk management cycles continuously through **Identify → Assess → Treat → Monitor**.
- Every risk gets one of four deliberate treatments: **Mitigate, Transfer, Avoid, or Accept**—tracked with an owner and review date in a **risk register**.

**You now know how organizations govern security risk.** Next, lesson 23.2 examines external **compliance frameworks and privacy laws**—and why compliance is a floor, not a ceiling.
