---
slug: threat-actors-and-surfaces
title: "Threat actors and attack surfaces"
topic: threat-landscape
kind: concept
summary: "Who attacks systems and why, how an attack surface exposes weaknesses, and the path from attack vector to incident."
goal: "Identify the main kinds of threat actors and distinguish an attack surface from an attack vector."
requires: [risk-and-vulnerabilities]
tags: [threats, threat-actors, attack-surface, attack-vector]
related: [threat-frameworks, social-engineering]
---
## Why you need it

> **Key idea:** Knowing **who** might target you and **where** they can enter helps you focus your defenses.

Corner Café is a small local business. The owner might think, "Why would anyone hack a coffee shop?"

That assumption gets small teams breached every day. Most online attackers do not pick victims by hand. Automated scripts scan millions of addresses every hour, looking for any open door they can turn into money.

## Who attacks systems and why

> **Key idea:** **Threat actors** differ in their **goals**, **skills**, and **resources**.

> **Threat actor:** a person or group behind a deliberate attempt to harm or break into a system.

| Actor type | Main goal | Typical methods | Example risk to Corner Café |
|---|---|---|---|
| **Cybercriminals** | Direct money | Automated scans, stolen passwords, fake invoices, ransomware | Locking the POS laptop or stealing card data |
| **Opportunistic attackers** | Practice, mischief, easy wins | Public scripts against unpatched servers | Defacing the menu site |
| **Insiders** | Carelessness or grudge | Misusing valid staff accounts | A former barista still having admin login access |
| **Hacktivists** | Public attention or protest | Site takedowns, data leaks | Disrupting a high-profile brand |
| **Nation-state groups** | Espionage or sabotage | Long-term, well-funded operations | Rare for a café, common for utilities and governments |

Notice **insiders** on that list. Many insider incidents are not even malicious. A tired employee who emails the wrong spreadsheet causes a real leak without meaning to.

> **You might think:** small organizations are safe because they are too boring to target.
>
> **Actually:** automated attacks hit **everyone** on the internet. Criminals love small targets that lack basic defenses.

## Attack surface and attack vector

> **Key idea:** Your **attack surface** is every place someone can try to enter; an **attack vector** is the specific path they use.

> **Attack surface:** the full set of exposed doors into your system—web pages, open network ports, email inboxes, staff accounts, and physical devices.

> **Attack vector:** the specific route or method an attacker uses to get in, such as a phishing email or a weak login password.

Think of Corner Café as a physical shop:

- The **attack surface** is every door, window, roof hatch, and back gate.
- The **attack vector** is climbing through an unlocked back window.

Shrinking your attack surface is one of the cheapest security wins. Every unused account you delete and every unneeded service you turn off is one less door to guard.

## From weakness to incident

> **Key idea:** A security **incident** usually takes several small steps, not one magic click.

Step through how an automated attack turns a small weakness into a real incident:

```flow
@steps
surface: Exposed admin page | on the public internet @blue
vector: Stolen password | reused from another site @amber
access: Unauthorized login | attacker enters dashboard @red
incident: Altered menu & leaked emails | security incident @primary
surface -> vector: Scanner finds login
= A bot finds Corner Café's admin login page and tries leaked passwords.
vector -> access: Password matches
= One reused password works, giving the attacker full admin rights.
access -> incident: Damage happens
= The attacker exports customer emails and triggers a real incident.
```

> **Security incident:** an event that actually or potentially breaks the confidentiality, integrity, or availability of a system or its data.

Because attacks unfold in steps, defenders get multiple chances to stop them. Removing the public login page, blocking reused passwords, or requiring a second login factor would each have broken that chain.

## Common mistakes

- **Believing "we are too small to be targeted."** Automated bots scan every public address on the internet without caring about company size.
- **Confusing attack surface with attack vector.** The surface is everything exposed; the vector is the specific route an attacker takes.
- **Ignoring accidental insiders.** Honest staff mistakes cause many leaks, so good controls protect people from slipping up too.

## Recap

- **Threat actors** range from automated cybercriminals and careless insiders to well-funded nation-state groups.
- Your **attack surface** is every exposed entry point; an **attack vector** is the path an attacker uses to enter.
- Shrinking your attack surface lowers risk before an attacker even shows up.
- Incidents unfold in steps, giving defenders multiple places to break the chain.

**You now know who attacks systems and how they get in.** Next, lesson 2.2 introduces the shared catalogs defenders use to name attacks and flaws: MITRE ATT&CK, CVE, CWE, and CVSS.
