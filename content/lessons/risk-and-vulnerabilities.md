---
slug: risk-and-vulnerabilities
title: "Assets, threats, vulnerabilities and risk"
topic: fundamentals
kind: concept
summary: "How security teams separate assets, vulnerabilities, threats, exploits, and risk so they can fix what matters most."
goal: "Distinguish assets, vulnerabilities, threats, exploits, zero-days, and risk, and use risk to rank what to protect first."
requires: [cia-triad]
tags: [foundations, risk, threats, vulnerabilities]
related: [cia-triad, threat-actors-and-surfaces]
---
## Why you need it

> **Key idea:** People mix up **threats**, **vulnerabilities**, and **risk**, which leads to fixing the wrong problem first.

At Corner Café, the owner writes down three worries on a whiteboard:

- The shop laptop has not been updated in six months.
- A thief might steal customer email addresses.
- A power outage could knock out the espresso machine.

These three items are not the same kind of thing. One is a weakness. One is a danger. One is a business impact. When teams blur these words, they waste time on minor bugs while ignoring big dangers.

## The core security vocabulary

> **Key idea:** A **threat** uses a **vulnerability** to harm an **asset**, creating **risk**.

Learn five crisp terms that show up in every chapter of this course:

> **Asset:** anything of value that you need to protect, such as data, devices, accounts, or reputation.

> **Vulnerability:** a weakness in software, configuration, or a human process that can be abused.

> **Threat:** any person, group, or event that could cause harm to an asset.

> **Exploit:** a piece of code or a technique that takes advantage of a vulnerability.

> **Risk:** the chance that a threat will harm an asset, combined with how bad that harm would be.

People often write risk as a simple mental formula: **Risk = Likelihood × Impact**.

A tiny risk has low likelihood or low impact. A high risk is both likely to happen and painful when it does.

Step through how these pieces connect at Corner Café:

```flow
@steps
asset: Customer list | valuable asset @blue
vuln: Outdated web plugin | vulnerability @amber
threat: Data thief | threat @red
exploit: Automated script | exploit @red
risk: Leaked customer emails | high risk @primary
vuln -> threat: Attracts attention
= Automated scanners find the unpatched plugin on Corner Café's site.
threat -> exploit: Runs attack code
= The thief uses a public exploit built for that exact flaw.
exploit -> asset: Reaches the data
= The exploit bypasses login checks and reads the customer table.
asset -> risk: Causes real harm
= Customer trust drops and the café faces privacy fines.
```

## Zero-day vulnerabilities

> **Key idea:** A **zero-day** is a flaw with **no patch yet**, not a type of virus.

News stories often call any scary attack a "zero-day virus." That mixes up two ideas.

> **Zero-day:** a vulnerability that is unknown to the software maker, or known with zero days of warning before a fix exists.

Most breaches do **not** use zero-days. Attackers usually abuse known flaws that already had a patch for months. Keeping Corner Café's devices updated blocks far more real attacks than worrying about secret zero-days.

> **You might think:** a bug with a scary headline is always your top priority.
>
> **Actually:** a flaw on an **exposed** machine holding **valuable data** is far riskier than a worse flaw on an offline test laptop.

## Ranking risk in practice

> **Key idea:** You cannot fix everything at once, so **rank by likelihood and impact**.

Compare two real issues at Corner Café:

| Issue | Asset | Likelihood | Impact | Priority |
|---|---|---|---|---|
| Weak password on the public ordering admin page | Customer data & prices | High | High | **Fix today** |
| Outdated printer firmware on an isolated counter USB cable | Receipt printer | Very low | Low | **Fix later** |

Both issues are real vulnerabilities. Yet the admin password is exposed to the whole internet and protects sensitive data. Fixing it first cuts real risk fast.

## Common mistakes

- **Calling every bad event a "threat" or a "virus."** A missing software patch is a vulnerability, not a threat. Clear terms help you pick the right fix.
- **Treating all vulnerabilities as equal.** A flaw is only high risk when a threat can reach it and an important asset sits behind it.
- **Chasing zero risk.** Removing 100% of risk is impossible. Your goal is to reduce risk to a level the business can live with.

## Recap

- An **asset** is what you value; a **vulnerability** is a weakness; a **threat** is what can cause harm.
- An **exploit** turns a vulnerability into an attack, and a **zero-day** is a flaw with no patch yet.
- **Risk** combines how likely harm is with how much damage it would cause.
- Rank security work by risk so you fix exposed, high-impact weaknesses first.

**You now speak the basic language of security risk.** Next, chapter 2 looks at who attacks systems, how they get in, and how defenders name their moves.
