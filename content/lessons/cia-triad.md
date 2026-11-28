---
slug: cia-triad
title: "Cybersecurity and the CIA triad"
topic: fundamentals
kind: concept
summary: "What cybersecurity protects, how confidentiality, integrity, and availability work together, and why security is an ongoing process."
goal: "Explain the three pillars of the CIA triad and recognize why real security is a balanced, ongoing process."
tags: [foundations, cia-triad, security-process]
related: [risk-and-vulnerabilities, defense-in-depth-and-least-privilege]
---
## Why you need it

> **Key idea:** Good security protects **data and services** without making them unusable.

Picture **Corner Café**, a busy neighbourhood coffee shop. Customers order drinks online. Staff check the order screen behind the counter. The owner tracks daily sales and supplier invoices on a laptop.

Three things can go wrong on a normal Tuesday morning:

- A stranger reads your customer email list and phone numbers.
- Someone edits an online order so a $5 mocha costs $0.05.
- A flood of bogus traffic knocks the ordering page offline during the morning rush.

Each failure hurts the café in a different way. **Cybersecurity** gives you a clear method to prevent, spot, and recover from all three.

> **Cybersecurity:** the practice of protecting computers, networks, and data from unauthorized access, tampering, or disruption.

## The CIA triad

> **Key idea:** Every security goal fits into three pillars: **Confidentiality**, **Integrity**, and **Availability**.

Security professionals call these three goals the **CIA triad**. The letters have nothing to do with an intelligence agency. They name the three properties you want your information to keep.

> **Confidentiality:** keeping information secret so only authorized people or systems can read it.

> **Integrity:** keeping information accurate and untampered, both when stored and when sent.

> **Availability:** keeping systems and data working when authorized users need them.

See how each pillar maps to Corner Café's daily work:

| Pillar | What it protects at Corner Café | Example failure |
|---|---|---|
| **Confidentiality** | Customer emails, staff payroll, supplier prices | A leaked spreadsheet exposes customer phone numbers |
| **Integrity** | Menu prices, order totals, daily sales records | A tampered order charges $0.05 for a $5 drink |
| **Availability** | The online menu, payment terminal, order screen | The ordering page crashes at 8:00 AM |

One action often relies on all three pillars at once. Step through a single online order:

```flow
@steps
order: Customer order | sent from phone @primary
conf: Confidentiality | hides customer details @blue
integ: Integrity | locks the drink price @green
avail: Availability | keeps checkout online @amber
done: Safe sale | barista makes the drink @green
order -> conf: Protects privacy
= Only Corner Café can read the customer's name and contact details.
conf -> integ: Protects accuracy
= Nobody in the middle can alter the drink choice or price.
integ -> avail: Protects uptime
= The order reaches the counter screen during the morning rush.
avail -> done: Completes the order
= All three pillars hold, so the café serves the customer safely.
```

> **You might think:** cybersecurity is mostly about hiding secrets.
>
> **Actually:** **integrity** and **availability** can matter even more. A public café menu needs no secrecy, yet altered prices or a crashed site still cause real harm.

## Balancing trade-offs

> **Key idea:** Perfect security does not exist; every control trades off **safety, cost, and usability**.

You could make Corner Café's laptop impossible to hack online. Unplug it from the internet, lock it in a steel safe, and throw away the key. That machine is now very secure and completely useless.

Real security always balances three forces:

- **Protection:** how much harm a control prevents.
- **Usability:** how smoothly staff and customers can still get work done.
- **Cost:** the money, time, and effort needed to run the control.

If a login screen asks baristas for a 30-character code every two minutes, staff will write that code on a sticky note. A control that frustrates people often makes security worse, not better.

## Security as a continuous process

> **Key idea:** Security is a **continuous loop**, never a one-time purchase.

Buying one tool does not make a system secure forever. New software flaws appear every week. Staff join and leave. Corner Café adds new features, like mobile ordering or loyalty cards.

Strong teams treat security as an ongoing habit:

1. **Protect** what matters most first.
2. **Watch** for signs that something went wrong.
3. **Respond** quickly when a problem occurs.
4. **Learn** from each mistake and tighten the system.

Watch out for **security theater**.

> **Security theater:** visible measures that look protective but add little real safety.

Forcing staff to change passwords every 30 days is a classic example. People just swap `Coffee1!` for `Coffee2!`, which annoys staff without stopping attackers.

## Common mistakes

- **Dropping Availability from the triad.** Teams often focus only on data leaks and forget uptime. A broken payment screen during rush hour is a security failure too.
- **Treating encryption as a cure-all.** Hiding data protects confidentiality, not availability. If someone deletes your only database backup, encrypted data is still gone.
- **Buying tools before fixing basics.** Expensive security software cannot save an organization that skips software updates or shares one staff password.

## Recap

- Cybersecurity protects systems and data from unauthorized access, tampering, and disruption.
- The **CIA triad** stands for **Confidentiality** (secrecy), **Integrity** (accuracy), and **Availability** (uptime).
- Every security decision balances protection against cost and usability.
- Security is an ongoing process, not a one-time product or security theater.

**You now know what cybersecurity aims to protect.** Next, lesson 1.2 explains the words defenders use to measure danger: assets, threats, vulnerabilities, and risk.
