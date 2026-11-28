---
slug: social-engineering
title: "Social engineering and phishing"
topic: malware-and-social-engineering
kind: concept
summary: "How social engineering manipulates human psychology through phishing, pretexting, and MFA fatigue, and how human plus technical defenses stop it."
goal: "Recognize common social engineering tactics and combine verification habits with technical defenses like FIDO2 and DMARC."
requires: [malware-types]
tags: [social-engineering, phishing, bec, defense]
related: [malware-types, authentication-factors, project-cafe-baseline]
---
## Why you need it

> **Key idea:** Attackers often skip hacking your software because **tricking a busy person** is much faster.

At 8:45 AM on a Monday, Corner Café's manager gets an email that looks like it came from their coffee bean supplier: *"URGENT: Our bank account changed today. Please wire $2,400 to the new account before noon or Friday's delivery will be cancelled."*

No software vulnerability was used. The attacker exploited **urgency**, **authority**, and a hectic morning.

> **Social engineering:** manipulating people into revealing secrets, transferring money, or taking unsafe actions by exploiting human habits like trust, urgency, or fear.

## Common social engineering tactics

> **Key idea:** Social engineering changes channels—email, phone, text, or push alerts—but relies on the **same psychological triggers**.

| Tactic | How it works | Corner Café example |
|---|---|---|
| **Phishing** | Broad fake emails or texts leading to a lookalike login page or malicious attachment | Fake "Verify your email account" link sent to all staff |
| **Spear-phishing** | Targeted message using real names, roles, or supplier details | Email naming the real café manager and bean supplier |
| **Business Email Compromise (BEC)** | Impersonating an owner or vendor to redirect a real payment | Fake supplier bank-change email asking for a $2,400 wire |
| **Pretexting** | Inventing a believable story over phone or chat ("IT support calling...") | Caller asking a barista to read back a login code |
| **MFA fatigue (prompt bombing)** | Flooding a user's phone with login approval prompts until they tap "Approve" to stop the noise | 20 push alerts at 11:00 PM after a stolen password |

Look for the classic **tells** of a phishing message:

- Artificial **urgency** or threats ("within 1 hour or account closed").
- A mismatched **sender domain** or lookalike URL (`cornercafe-billing.example` instead of `cornercafe.example`).
- An unexpected request for **passwords, MFA codes, gift cards, or new bank details**.

## Pairing human habits with technical defenses

> **Key idea:** Training helps, but **technical controls** must still protect people on their worst, busiest day.

Nobody is 100% alert at all times. Strong teams combine **clear human rules** with **technical safety nets**:

```flow
@steps
email: Fake supplier email | urgent wire request @red
tech: Email auth & passkeys | blocks spoofed domains & fake logins @blue
habit: Out-of-band callback | calls supplier on saved number @green
safe: Scam stopped | $2,400 stays in café account @green
email -> tech: Layer 1 (technical)
= SPF, DKIM, and DMARC flag spoofed senders; passkeys refuse fake login domains.
tech -> habit: Layer 2 (human rule)
= Even if an email slips through, Corner Café never changes bank details by email alone.
habit -> safe: Confirmed fake
= A 30-second phone call to the supplier's known number exposes the scam.
```

Four practical defenses for Corner Café:

1. **Out-of-band verification:** verify any bank-detail or urgent money request by calling the person on a **previously saved phone number**—never the number in the suspicious email.
2. **Phishing-resistant MFA (FIDO2/passkeys):** even if a staff member clicks a fake login link, a passkey checks the exact domain and refuses to sign in.
3. **Email authentication (SPF, DKIM, DMARC):** DNS records that help receiving mail servers spot and reject emails spoofing `@cornercafe.example`.
4. **Blameless reporting:** make it safe and fast for staff to report suspicious emails without fear of embarrassment.

> **You might think:** smart people never fall for phishing, so security awareness posters are enough.
>
> **Actually:** well-crafted spear-phishing fools security experts too. Always back up human habits with **passkeys**, **separation of duties** on payments, and **out-of-band callbacks**.

## Common mistakes

- **Calling the phone number printed inside the suspicious email.** Attackers put their own number there. Always use a number from your existing records.
- **Shaming staff who click a link.** Fear makes people hide mistakes, giving attackers hours of extra time before anyone responds.
- **Allowing one person to change vendor bank details without a second check.** Separation of duties stops most BEC losses immediately.

## Recap

- **Social engineering** exploits human urgency, authority, and trust rather than software bugs.
- Common forms include phishing, spear-phishing, BEC, pretexting, and MFA fatigue.
- Combine **human verification habits** (out-of-band callbacks, blameless reporting) with **technical safety nets** (FIDO2 passkeys, SPF/DKIM/DMARC).

**You have finished all the core concepts of Track 1.** Next, lesson 8.3 puts Chapters 1–8 together in your first project: **building the Corner Café security baseline**.
