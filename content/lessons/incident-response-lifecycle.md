---
slug: incident-response-lifecycle
title: "Incident response lifecycle"
topic: incident-response
kind: concept
summary: "How teams respond calmly when prevention fails—using NIST SP 800-61 Rev. 3 aligned to NIST CSF 2.0 alongside the classic response stages."
goal: "Trace an incident through preparation, detection, containment, eradication, recovery, and post-incident review under NIST SP 800-61 Rev. 3."
requires: [siem-and-detection]
tags: [incident-response, nist-800-61, nist-csf, containment, recovery]
related: [digital-forensics, security-program-design, siem-and-detection]
---
## Why you need it

> **Key idea:** Prevention **will** eventually fail once—having a practiced **incident response plan** turns a panic into calm, repeatable action.

At 6:15 AM, Corner Café Group's SIEM fires a high-priority alert: the bookkeeper's account signed in from an unfamiliar country, disabled MFA, and exported a customer order report. Every minute of confusion lets the attacker dig deeper.

## NIST SP 800-61 Rev. 3 and the response stages

> **Incident response (IR):** the organized process for preparing for, detecting, containing, eradicating, recovering from, and learning from security incidents.

In **April 2025**, NIST finalized **SP 800-61 Rev. 3** (*Incident Response Recommendations and Considerations for Cybersecurity Risk Management*), updating the classic 2012 guidance by aligning incident response directly with the six functions of **NIST CSF 2.0**: **Govern, Identify, Protect, Detect, Respond, and Recover**.

Inside that CSF 2.0 lifecycle, responders still execute six practical operational stages:

```flow
@steps
prep: 1. Prepare | playbooks, contacts & backups @blue
detect: 2. Detect & analyze | triage alert & scope impact @amber
contain: 3. Contain | stop the bleeding quickly @red
erad: 4. Eradicate | remove root cause & access @primary
recov: 5. Recover | restore clean systems & monitor @green
learn: 6. Post-incident review | blameless lessons learned @green
prep -> detect: Alert fires
= Practiced playbooks and centralized logs let responders confirm a real incident fast.
detect -> contain: Isolates threat
= Revoke sessions, disable the compromised account, and block attacker IPs.
contain -> erad: Fixes root cause
= Reset credentials, remove rogue API keys, and patch the entry point.
erad -> recov: Returns to normal
= Restore verified clean systems and watch closely for re-entry.
recov -> learn: Closes the loop
= Feed improvements back into Govern, Protect, and Detect.
```

## Walking Corner Café Group's compromised-account incident

1. **Prepare (before anything happens):** maintain an incident contact tree, offline backups, pre-written playbooks (for compromised account, ransomware, and data leak), and verified log retention.
2. **Detect & analyze:** confirm the alert is a true positive; check logs to see *when* the login happened, *what* was accessed, and whether any other accounts were touched.
3. **Contain:** immediately revoke active sessions/tokens for the bookkeeper account, disable the account, and preserve logs and evidence (lesson 20.2) *before* wiping anything.
4. **Eradicate:** check for persistence (new OAuth apps, forwarding email rules, newly created API keys or shadow admin users), remove them all, and fix the entry point (for example, enforce FIDO2 passkeys).
5. **Recover:** re-enable the account with fresh credentials and phishing-resistant MFA; monitor closely for anomalous activity over the next 7–14 days.
6. **Post-incident review:** hold a **blameless postmortem** within a week, notify affected parties/regulators if legally required, and turn every root cause into concrete tickets.

> **You might think:** the fastest move during a breach is to immediately wipe and reboot the affected server.
>
> **Actually:** wiping a machine before preserving volatile evidence destroys proof of *how* the attacker got in—meaning they can walk right back in through the exact same hole tomorrow. **Contain first, preserve evidence, then eradicate.**

## Common mistakes

- **Writing an incident plan and never practicing it.** Run short 45-minute **tabletop exercises** twice a year so everyone knows their role before a real crisis hits.
- **Revoking a password without revoking active sessions and OAuth tokens.** Changing a password alone often leaves existing session cookies or refresh tokens alive.
- **Skipping the search for persistence.** Attackers frequently add a backup SSH key, forwarding rule, or secondary admin account minutes after gaining access.

## Recap

- **NIST SP 800-61 Rev. 3** (April 2025) integrates incident response directly into **NIST CSF 2.0's** six functions.
- Operational response moves through **prepare → detect & analyze → contain → eradicate → recover → post-incident review**.
- Always **contain and preserve evidence** before wiping, revoke active sessions/tokens, hunt for persistence, and practice playbooks with tabletop exercises.

**You now know the incident response lifecycle.** Next, lesson 20.2 explains **digital forensics and evidence handling**—how to preserve fragile evidence cleanly without contaminating it.
