---
slug: authorized-security-testing
title: "Authorization, scope and test types"
topic: security-testing
kind: concept
summary: "Why written authorization and scope separate pentesting from crime, and how vulnerability scans, pentests, red teams, and bug bounties differ."
goal: "Explain the legal and scoping requirements for authorized testing and distinguish vulnerability assessments, pentests, red teams, and bug bounties."
requires: [asset-inventory-and-scanning]
tags: [penetration-testing, authorization, scope, ethics]
related: [pentest-workflow-and-reporting, governance-and-risk]
---
## Why you need it

> **Key idea:** The **only** thing separating an authorized penetration test from a felony is **explicit written permission and strict scope**.

Before Corner Café Group launches its new multi-store ordering platform, the owner hires an independent security firm to test it the way a real attacker would. Without a signed **Rules of Engagement (RoE)** document defining exact hostnames, dates, and forbidden actions, that exact same testing is illegal unauthorized access.

## Written authorization and Rules of Engagement

> **Rules of Engagement (RoE):** a signed legal agreement defining **who** may test, **which** exact targets are in scope, **when** testing may run, **what** techniques are allowed or forbidden, and **who** to call immediately if something breaks.

Every authorized test requires:

- **Explicit written permission** from the legal owner of the systems (and cloud/hosting provider notification if required).
- **Exact scope:** specific domains (`staging.cornercafe.example`), IP ranges, and explicit **out-of-scope** exclusions (such as third-party payment processors or live POS terminals during morning rush).
- **Stop-and-escalate rules:** what to do if the tester finds an active real breach or sensitive customer data (stop, do not download bulk data, notify the emergency contact immediately).

**Standing rule for every tool in this course:** never scan, probe, or test any system you do not own or hold written authorization to test.

## Four distinct kinds of security testing

| Test type | Main question answered | Depth & realism |
|---|---|---|
| **Vulnerability assessment** | "What *known* weaknesses exist across our systems?" | Broad, largely automated scanning plus basic triage |
| **Penetration test (pentest)** | "Can a skilled tester chain flaws to reach a real goal within a fixed timebox?" | Manual + automated exploitation of real impact, scoped to specific apps or networks |
| **Red team exercise** | "Can our *defenders* (blue team) detect and stop a realistic stealthy adversary?" | Goal-oriented, stealthy, tests people + process + tech together (often paired as **purple teaming** to share detections) |
| **Bug bounty / VDP** | "What flaws can vetted external researchers find continuously?" | Ongoing crowdsourced testing governed by a published scope policy (**Vulnerability Disclosure Policy**) |

## Black-box, grey-box, and white-box testing

- **Black-box:** tester receives only a target name (simulates an outsider, spends more time on discovery).
- **Grey-box:** tester receives standard user accounts and architecture notes (best value per dollar for web apps—finds IDOR and business-logic flaws fast).
- **White-box:** tester receives full source code, configs, and test accounts (deepest coverage in limited time).

> **You might think:** black-box testing is always "more realistic" and therefore better.
>
> **Actually:** in a fixed 5-day pentest, **grey-box or white-box** testing finds far more high-impact bugs (like subtle access-control flaws) instead of burning three days guessing URLs.

## Common mistakes

- **Testing a live site "just to help them out" without written permission.** Unsolicited testing violates computer crime laws even with good intentions—use a published Vulnerability Disclosure Policy or Bug Bounty scope instead.
- **Forgetting third-party assets are out of scope.** Testing a SaaS vendor or shared cloud provider without their permission breaks the law and your contract.
- **Running a red team before basic hygiene exists.** If you do not yet have MFA, patching, and logging, fix those first before paying for stealthy red-team simulations.

## Recap

- **Written authorization** and **Rules of Engagement** are mandatory before any security test—never test systems you do not own or have written permission to test.
- Distinguish **vulnerability assessments** (broad known flaws), **pentests** (manual chaining), **red teams** (testing detection and response), and **bug bounties** (continuous crowdsourced discovery).
- **Grey-box and white-box** pentests usually deliver deeper findings per testing day than blind black-box tests.

**You now know the rules and types of authorized testing.** Next, lesson 19.2 walks through the **penetration testing workflow** and explains why the written remediation report is the real deliverable.
