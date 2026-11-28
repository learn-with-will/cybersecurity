---
slug: threat-frameworks
title: "Threat frameworks and identifiers"
topic: threat-landscape
kind: concept
summary: "How defenders share exact knowledge about attacks and flaws using MITRE ATT&CK, CVE, CWE, and CVSS."
goal: "Distinguish MITRE ATT&CK, CVE, CWE, and CVSS, and explain how defenders use each one."
requires: [threat-actors-and-surfaces]
tags: [threats, mitre-attack, cve, cwe, cvss]
related: [threat-actors-and-surfaces, vulnerability-prioritization]
---
## Why you need it

> **Key idea:** Shared catalogs let defenders describe **exact flaws and attack steps** without guesswork.

Imagine a software vendor emails Corner Café: "There is a bad bug in your web server. Fix it soon."

That message leaves you stuck. Which bug is it? How serious is it? How do attackers abuse it? Security teams solved this problem by building shared, public naming systems so everyone speaks the same language.

## MITRE ATT&CK: how attackers behave

> **Key idea:** **MITRE ATT&CK** catalogs the **goals** attackers pursue and the **techniques** they use.

> **MITRE ATT&CK:** a free, public knowledge base of real-world attacker tactics and techniques maintained by MITRE.

ATT&CK organizes attacker behavior into two simple levels:

- **Tactics** answer *why* an attacker is doing something (the goal), such as *Initial Access*, *Persistence*, or *Exfiltration*.
- **Techniques** answer *how* they do it, such as *Phishing* or *Valid Accounts*.

Defenders map alerts and security tests to ATT&CK. If Corner Café sees repeated logins from strange countries, the team maps that pattern to *Valid Accounts* and checks whether login monitoring can spot it.

## CVE, CWE, and CVSS: three different jobs

> **Key idea:** **CVE** names one bug, **CWE** names the bug family, and **CVSS** scores its severity.

Beginners often mix up these three acronyms because they appear together in security advisories. Each one has a distinct job:

> **CVE (Common Vulnerabilities and Exposures):** a unique public ID for one specific vulnerability in a specific product, such as `CVE-2024-0001`.

> **CWE (Common Weakness Enumeration):** a catalog of general weakness categories, such as *SQL Injection* (`CWE-89`) or *Missing Authentication*.

> **CVSS (Common Vulnerability Scoring System):** a standard 0.0 to 10.0 score that estimates how severe a vulnerability is.

See how all three describe the same flaw from different angles:

| Identifier | What it answers | Example | Maintained by |
|---|---|---|---|
| **CVE** | Which exact bug in which software? | One specific bug ID in version 2.4 of an ordering plugin | CVE Program (MITRE & partners) |
| **CWE** | What family of mistake caused it? | `CWE-89`: Improper Neutralization of SQL Commands | MITRE |
| **CVSS** | How severe is the bug on paper? | `8.8` (High) on a 0.0–10.0 scale | FIRST |

Think of medicine as an everyday comparison:

- **CWE** is the disease category ("bone fracture").
- **CVE** is one specific patient case number.
- **CVSS** is the triage severity score (0 to 10).

> **You might think:** a CVSS score of 9.8 means you must drop everything and patch right this minute.
>
> **Actually:** CVSS measures **technical severity**, not your café's real **risk**. A 9.8 bug in software you do not run—or on an offline machine—is less urgent than a 7.5 bug actively exploited on your public website.

Chapter 18 covers **CVSS v4.0** and real-world prioritization signals (like CISA KEV and EPSS) in full.

## Reading a security advisory

> **Key idea:** One advisory links **CVE**, **CWE**, **CVSS**, and the **fix version** in one place.

When Corner Café checks a software update notice, four lines tell the whole story:

```text
Advisory:  Corner Café Ordering Plugin 2.4.1
CVE:       CVE-2025-XXXXX (example placeholder ID)
Weakness:  CWE-89 (SQL Injection)
Severity:  CVSS 8.6 (High)
Fix:       Upgrade to version 2.4.2
```

With those four lines, you know whether you run the affected version, what kind of flaw it is, how serious it looks, and exactly how to fix it.

## Common mistakes

- **Treating CVE, CWE, and CVSS as interchangeable.** CVE is one specific bug ID, CWE is the general weakness type, and CVSS is a 0–10 severity score.
- **Treating CVSS as total risk.** Always combine severity with whether the system is exposed and whether attackers are actively exploiting it.
- **Assuming MITRE ATT&CK is a tool you install.** ATT&CK is a reference framework for understanding attacker behavior, not software you buy.

## Recap

- **MITRE ATT&CK** maps real attacker **tactics** (goals) and **techniques** (methods).
- **CVE** gives each publicly known vulnerability one unique identifier.
- **CWE** groups flaws into recurring weakness categories so developers can prevent whole classes of bugs.
- **CVSS** provides a 0.0–10.0 severity score, which is one input—not the only input—into risk decisions.

**You have finished chapter 2.** Next, chapter 3 introduces the timeless design principles that shape every strong defense, starting with defense in depth and least privilege.
