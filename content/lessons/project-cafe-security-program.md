---
slug: project-cafe-security-program
title: "Project: the Corner Café Group security program"
topic: security-program
kind: build
summary: "Course capstone: assemble all 24 chapters into a complete NIST CSF 2.0 security program, 90-day prioritized roadmap, and KPI set for Corner Café Group."
goal: "Design an end-to-end NIST CSF 2.0 security program with layered controls, a prioritized 90-day roadmap, and outcome metrics."
requires: [security-program-design]
tags: [capstone, nist-csf, security-program, defense-in-depth, project]
related: [security-program-design, governance-and-risk, incident-response-lifecycle]
---
## What you'll build

> **Key idea:** Bring every track together into **one coherent, defense-in-depth program** that a real 60-person company could execute starting Monday.

**Corner Café Group** now operates 6 shops, a containerized cloud ordering API, a customer web & mobile app, a PostgreSQL database, a GitHub Actions CI/CD pipeline, and card payments (PCI DSS 4.0.1 + GDPR). You are designing their first complete security program:

```text
Corner Café Group Security Program (Capstone)
├── 1. NIST CSF 2.0 control map       (all 6 functions)
├── 2. Layered breach-survival trace  (how layers catch a real attack)
├── 3. 90-day prioritized roadmap     (Days 1–30, 31–60, 61–90)
└── 4. Executive KPI scorecard        (5 outcome metrics)
```

## Steps

**Step 1. Map two concrete controls into each of the six NIST CSF 2.0 functions.** Ensure every function (**Govern, Identify, Protect, Detect, Respond, Recover**) has real controls drawn from Tracks 1–3—not vague buzzwords.

**Step 2. Trace one end-to-end attack across layers.** Assume a phishing email slips past spam filters and tricks a store manager into entering their password. Show how **Protect, Detect, Respond, and Recover** layers stop that single mistake from becoming a catastrophic breach.

**Step 3. Sequence a realistic 90-day roadmap.** Split the rollout into **Days 1–30** (Tier 1 quick wins), **Days 31–60** (application, cloud, and CI hardening), and **Days 61–90** (verification, tabletop drills, and compliance readiness).

**Step 4. Define five outcome metrics.** Write five concrete KPIs (with realistic targets) that prove risk is actually dropping quarter over quarter.

## Check your work

Verify your program against these five checks:

1. All **six** NIST CSF 2.0 functions (including **Govern**, added in CSF 2.0) have concrete, named controls.
2. Card numbers are **transferred out of scope** via a tokenized PCI DSS 4.0.1 payment gateway rather than stored in Corner Café's own PostgreSQL database.
3. Days 1–30 tackle **fundamentals first** (FIDO2 MFA, asset inventory, private buckets, KEV patching, offline backups)—not exotic tooling.
4. Your breach trace demonstrates **defense in depth**: even when one control fails, later layers block, detect, contain, and recover.
5. Every KPI measures a real **security outcome** (coverage, SLA, drill time), never a vanity packet count.

## Solution

**1. NIST CSF 2.0 Control Map (`security-program.yaml`)**

```yaml
# docs/security-program.yaml
program: Corner Cafe Group Security Program
framework: NIST CSF 2.0
functions:
  govern:
    - Written security policies, standards, and quarterly risk register
    - Tokenized payment gateway to minimize PCI DSS 4.0.1 scope; GDPR data minimization
  identify:
    - Continuous cloud/host/repo asset inventory with named owners
    - DFD + STRIDE threat models for new features; CISA KEV + EPSS triage
  protect:
    - FIDO2 passkeys for admins/finance; Argon2id storage; RBAC + server-side IDOR checks
    - Parameterized SQL, output encoding + CSP, TLS 1.3 + HSTS, private buckets, non-root containers
  detect:
    - Centralized scrubbed UTC JSON logs (auth, 403s, IAM/bucket changes)
    - High-signal SIEM alerts mapped to MITRE ATT&CK + endpoint EDR
  respond:
    - Practiced NIST SP 800-61r3 playbooks (compromised account, ransomware, data leak)
    - Order-of-volatility snapshots, SHA-256 hashing, and chain of custody
  recover:
    - Tested 3-2-1 offline/immutable backups with documented restore runbooks
    - Blameless post-incident reviews feeding new tickets back into Govern
```

**2. Layered Breach-Survival Trace (Phished Manager Credential)**

```flow
@steps
phish: Phished password | manager clicks fake link @red
prot: Protect layer | FIDO2 passkey refuses fake domain @green
det: Detect layer | SIEM flags failed login burst from new IP @amber
resp: Respond layer | playbook revokes sessions & blocks sender @blue
recov: Recover layer | blameless review & updated mail filter @green
phish -> prot: Layer 1 blocks takeover
= Even with the real password, phishing-resistant MFA prevents login.
prot -> det: Layer 2 spots attempt
= Structured auth logs alert responders within minutes.
det -> resp: Layer 3 contains cleanly
= Team rotates sessions, confirms no persistence, and notifies staff.
resp -> recov: Layer 4 strengthens system
= Lessons learned tighten DMARC/email rules without blaming the manager.
```

**3. Prioritized 90-Day Rollout**

- **Days 1–30 (Tier 1 fundamentals):** enforce FIDO2 passkeys on owner/finance/cloud/GitHub accounts; enable account-wide Block Public Access on cloud storage; build asset inventory; verify 3-2-1 offline backup restore; patch all internet-facing CISA KEV vulnerabilities; isolate shop guest Wi-Fi from POS VLAN.
- **Days 31–60 (App, cloud & CI hardening):** audit API endpoints for parameterized SQL, IDOR ownership checks, output encoding + strict CSP, `__Host-` cookies, and HSTS; enforce non-root containers + Kubernetes `NetworkPolicy`; turn on CI secret scanning, SCA (`pip-audit`/`npm audit`), SAST, and SBOM generation.
- **Days 61–90 (Verify & mature):** ship structured JSON logs to centralized SIEM with 10 high-signal ATT&CK alerts; run a 45-minute ransomware & account-takeover tabletop drill; commission an authorized grey-box pentest on staging and retest fixes; review the risk register with leadership.

**4. Executive KPI Scorecard**

| KPI | Target |
|---|---|
| Admin, finance, and cloud accounts using phishing-resistant MFA | **100%** |
| Internet-facing CISA KEV vulnerabilities patched within 72 hours | **100%** |
| Publicly exposed cloud storage buckets or DB ports | **0** |
| Quarterly offline backup restore drill success | **Pass (< 2 hours)** |
| High-signal security alerts triaged within SLA (MTTD/MTTC) | **< 30 minutes** |

## Recap

- A resilient security program balances all six **NIST CSF 2.0** functions: **Govern, Identify, Protect, Detect, Respond, and Recover**.
- Defense in depth ensures no single human slip or software flaw turns into a business-ending breach.
- Sequence **Tier 1 fundamentals** first, verify with drills and authorized testing, and measure real **outcome KPIs**.

**Congratulations—you have completed the entire Cybersecurity Learn guided path!** Revisit any chapter as a reference, test yourself across all 24 chapter quizzes, and apply these habits to every system you build or defend.
