---
slug: stride-and-attack-trees
title: "STRIDE and attack trees"
topic: threat-modeling
kind: task
summary: "How to apply the STRIDE mnemonic to every DFD trust boundary, map multi-step attacker paths with attack trees, and turn findings into concrete tickets."
goal: "Apply STRIDE to a data-flow diagram, construct a simple attack tree, and map each threat to a concrete mitigation."
requires: [threat-modeling-dfds]
tags: [threat-modeling, stride, attack-trees, secure-design]
related: [threat-modeling-dfds, vulnerability-prioritization]
---
## Why you need it

> **Key idea:** Staring at a diagram and asking "what could go wrong?" leaves blind spots—**STRIDE** gives you a repeatable six-point checklist.

In lesson 17.1, you drew Corner Café Group's checkout DFD. Now you need a structured way to uncover threats across every arrow and box without forgetting subtle ones like log tampering or denial of service.

## The STRIDE mnemonic

> **STRIDE:** a threat-modeling mnemonic (originally developed at Microsoft) grouping threats into six categories—each matching a core security property.

| Letter | Threat | Security property violated | Corner Café Group example |
|---|---|---|---|
| **S** | **Spoofing** | Authentication | Attacker pretends to be a café manager on `/api/refund` |
| **T** | **Tampering** | Integrity | Attacker modifies the order total or webhook payload |
| **R** | **Repudiation** | Non-repudiation / Audit | Staff denies issuing a $500 refund because logs lack user IDs |
| **I** | **Information Disclosure** | Confidentiality | Stack trace or IDOR leaks customer addresses |
| **D** | **Denial of Service** | Availability | Bot floods `/api/orders` with huge payloads during morning rush |
| **E** | **Elevation of Privilege** | Authorization | Barista account calls an owner-only price-update endpoint |

## Try it

**Step 1. Build a compact STRIDE mitigation table** for the `Customer app -> Ordering API` boundary:

| Threat | Concrete scenario | Mitigation (engineering ticket) |
|---|---|---|
| **Spoofing** | Replayed or stolen session cookie | `__Host-` `HttpOnly` `Secure` `SameSite=Lax` cookie + MFA for staff |
| **Tampering** | Client sends `price: 0.01` in JSON | Server always looks up authoritative prices from `drinks` DB |
| **Repudiation** | Disputed manual refund | Structured UTC audit log recording `actor_id`, `order_id`, and `amount` |
| **Info Disclosure** | IDOR on `GET /orders/1043` | Scope SQL query with `WHERE id = ? AND owner_id = ?` |
| **Denial of Service** | Unbounded checkout request flood | Edge rate limiting + max request body size (16 KB) |
| **Elevation of Privilege** | Customer calls `/admin/menu` | Server-side RBAC check requiring `owner` role on every admin route |

**Step 2. Sketch an attack tree for your highest-value goal.**

> **Attack tree:** a branching diagram with the attacker's ultimate goal at the root and the alternative paths (`OR`) or combined steps (`AND`) needed to achieve it below.

```tree
Steal Corner Café customer emails
  [OR] Abuse web API | application layer @blue
    [A1] Exploit SQL injection | unparameterized search @red
    [A2] Exploit IDOR | enumerate /api/orders/{id} @red
  [OR] Take over owner account | identity layer @amber
    [B1] Phish password + TOTP | fake supplier login @red
    [B2] Credential stuffing | reused password from old breach @red
  [OR] Read exposed cloud backup | infrastructure layer @primary
    [C1] Public S3 storage bucket | misconfigured ACL @red
```

An attack tree instantly reveals **defense priorities**: if path `C1` (public storage bucket) is wide open, spending three weeks hardening `B1` leaves the easiest door unlocked. Capture top findings as trackable tickets:

```yaml
# docs/stride-tickets.yaml
- id: TM-01
  stride: Tampering
  boundary: internet-to-api
  mitigation: Compute order totals strictly from drinks table on the server
  priority: blocker
- id: TM-02
  stride: Information Disclosure
  boundary: internet-to-api
  mitigation: Scope GET /orders/{id} with WHERE id = ? AND owner_id = ?
  priority: blocker
```

> **You might think:** you must mitigate every single STRIDE item immediately before shipping.
>
> **Actually:** rank findings by **likelihood and impact** (lesson 1.2). Fix high-risk items before launch, track medium ones in the backlog, and explicitly document any low risk the business chooses to accept.

## Common mistakes

- **Listing vague threats like "hacker steals data."** Tie every STRIDE row to a specific DFD crossing, concrete attack path, and testable engineering ticket.
- **Forgetting Repudiation and Denial of Service.** Teams remember spoofing and data leaks but overlook audit trails and rate limits until an incident occurs.
- **Leaving the threat model in a slide deck.** Turn each accepted mitigation into a real issue tracker ticket and verify it in code review.

## Recap

- **STRIDE** systematically checks **Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, and Elevation of Privilege** at every trust boundary.
- **Attack trees** map the concrete paths an attacker can take toward a goal, highlighting the cheapest, easiest paths to close first.
- A threat model only creates security when its top findings become concrete engineering tickets.

**You have finished chapter 17.** Next, pick any Track 3 chapter—or continue in order with chapter 18 on **Vulnerability management** (asset inventory, scanning, and CVSS 4.0 + KEV/EPSS prioritization).
