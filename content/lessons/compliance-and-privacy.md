---
slug: compliance-and-privacy
title: "Compliance frameworks and privacy"
topic: governance-risk-compliance
kind: concept
summary: "How NIST CSF 2.0, ISO 27001, SOC 2, PCI DSS 4.0.1, HIPAA, and GDPR work, how privacy differs from security, and why compliance is a floor."
goal: "Distinguish major security frameworks and privacy laws, explain privacy vs security, and articulate why compliance alone does not equal security."
requires: [governance-and-risk]
tags: [compliance, privacy, pci-dss, gdpr, nist-csf, iso-27001]
related: [governance-and-risk, security-program-design]
---
## Why you need it

> **Key idea:** Frameworks give you a **proven blueprint**; regulations set **legal minimums**—and **compliance is always the floor, never the ceiling**.

As Corner Café Group accepts credit cards in six stores and takes online orders from European visitors, legal and customer requirements arrive quickly: payment processors ask for **PCI DSS 4.0.1**, enterprise catering clients ask for **SOC 2**, and EU customers have rights under **GDPR**.

## Major security frameworks and regulations

| Name | Type | Who needs it & what it covers |
|---|---|---|
| **NIST CSF 2.0** | Voluntary framework | Any organization; organizes a full program across 6 functions (Govern, Identify, Protect, Detect, Respond, Recover) |
| **ISO/IEC 27001** | Certifiable international standard | Organizations building a formal Information Security Management System (**ISMS**) audited by accredited certifiers |
| **SOC 2** | Independent attestation report | SaaS and service providers proving Trust Services Criteria (Security, Availability, Confidentiality, Processing Integrity, Privacy) to business clients |
| **PCI DSS 4.0.1** | Mandatory industry standard | Anyone storing, processing, or transmitting **payment card data** (v4.0.1 fully enforced since March 31, 2025) |
| **HIPAA** | U.S. federal law | Healthcare organizations and business associates handling Protected Health Information (PHI) |
| **GDPR** | EU privacy law | Any organization processing personal data of people in the EU/EEA (strict consent, minimization, breach notification, and deletion rights) |

Smart engineering shrinks compliance scope: by letting a hosted payment processor handle card numbers directly via tokenization, Corner Café Group drastically reduces its **PCI DSS 4.0.1** audit burden *and* real breach risk at the same time.

## Privacy vs. security

> **Key idea:** **Security** protects data from unauthorized access; **privacy** governs whether you should **collect, use, keep, or share** personal data at all.

> **Privacy:** respecting individuals' rights over their personal information—collecting only what is needed, stating why clearly, limiting retention, and honoring deletion requests.

You can have strong security and still violate privacy: if Corner Café Group encrypts customer home addresses with AES-256 and locks the database behind FIDO2, yet sells those addresses to ad brokers without consent, security held while **privacy failed**.

Conversely, you cannot have privacy without security: if a public bucket leaks customer emails, both fail together. Following **data minimization** (never collecting personal data you do not truly need) strengthens both security and privacy at once.

## Why compliance is a floor, not a ceiling

> **Key idea:** Passing an annual audit proves you met a **checklist on audit day**—not that you are safe against tomorrow's attacker.

> **You might think:** passing a PCI DSS 4.0.1 or SOC 2 audit means Corner Café Group is secure.
>
> **Actually:** many major historical breaches happened to organizations that had **just passed** compliance audits. Compliance sets a minimum baseline; real security requires continuous risk reduction, patching, monitoring, and testing every single day.

## Common mistakes

- **Treating compliance as a once-a-year "checkbox" scramble.** Build continuous controls (automated logging, MFA, CI checks) so audit evidence is simply a byproduct of real security.
- **Collecting unnecessary personal data "in case marketing wants it later."** Unused personal data is toxic liability under privacy laws and an extra target for attackers.
- **Confusing voluntary frameworks with legal mandates.** NIST CSF 2.0 is a flexible blueprint; GDPR and PCI DSS carry real legal or contractual penalties.

## Recap

- **NIST CSF 2.0** and **ISO 27001** structure security programs; **SOC 2** attests controls to business customers; **PCI DSS 4.0.1** governs payment cards; **HIPAA** and **GDPR** protect health and personal data.
- **Security** protects data from unauthorized access; **privacy** governs lawful collection, purpose, minimization, and user rights.
- **Compliance is a floor, not a ceiling**—focus on continuous risk reduction and let compliance follow naturally.

**You have finished chapter 23.** Next, chapter 24 brings all 23 chapters together into **Security program design** and your final capstone project for **Corner Café Group**.
