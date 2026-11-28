---
slug: threat-modeling-dfds
title: "Data-flow diagrams and trust boundaries"
topic: threat-modeling
kind: task
summary: "How to find security flaws before writing code using Adam Shostack's four questions, data-flow diagrams, and explicit trust boundaries."
goal: "Draw a data-flow diagram with explicit trust boundaries for an application architecture and apply the four questions of threat modeling."
requires: [web-trust-boundaries]
tags: [threat-modeling, secure-design, dfd, trust-boundaries]
related: [stride-and-attack-trees, web-trust-boundaries]
---
## Why you need it

> **Key idea:** Fixing a design flaw on a whiteboard takes **ten minutes**; fixing it after launch takes **months**—or follows a breach.

Corner Café has grown into **Corner Café Group**, a multi-location business building a mobile loyalty and ordering backend. Before developers write a single line of code, the team runs a **threat model**—preventing **OWASP A06:2025 Insecure Design** at the blueprint stage.

> **Threat modeling:** systematically analyzing a system's design to identify what can go wrong, prioritize the risks, and design mitigations before building.

## The four questions of threat modeling

Adam Shostack's classic framework boils threat modeling down to four plain questions:

1. **What are we working on?** (Draw the system's data flows and trust boundaries.)
2. **What can go wrong?** (Brainstorm threats systematically—using STRIDE in lesson 17.2.)
3. **What are we going to do about it?** (Add controls, redesign, or accept low risks.)
4. **Did we do a good enough job?** (Review whether the model matches what actually shipped.)

## Data-flow diagrams (DFDs)

> **Key idea:** A **data-flow diagram** maps how data moves across **four element types** and highlights every **trust boundary** it crosses.

| DFD element | What it represents | Corner Café Group example |
|---|---|---|
| **External entity** | People or outside systems you do not control | Customer phone, payment processor |
| **Process** | Code that transforms or routes data | Ordering API, auth service |
| **Data store** | Places where data rests | Orders PostgreSQL DB, receipt bucket |
| **Data flow** | Data moving between elements | HTTPS checkout request, SQL query |
| **Trust boundary** | Line where privilege or trust level changes | Internet ↔ API; API ↔ DB; Staff ↔ Customer |

## Try it

**Step 1. Sketch the data flows and mark every trust boundary crossing:**

```flow
@steps
cust: Customer app | untrusted internet @amber
api: Ordering API | public subnet @blue
pay: Payment gateway | third-party processor @primary
db: Orders DB | private subnet @green
cust -> api: HTTPS POST /orders (boundary 1)
= Crossing 1: untrusted customer input enters Corner Café's API.
api -> pay: Tokenized card charge (boundary 2)
= Crossing 2: API calls an external PCI-compliant payment processor (never storing raw cards).
api -> db: Parameterized INSERT (boundary 3)
= Crossing 3: API writes verified order totals to the private database.
```

**Step 2. Inspect every boundary crossing.** Whenever an arrow crosses a trust boundary, ask:
- How is the caller authenticated and authorized here?
- Is the data encrypted and integrity-protected in transit?
- What happens if the caller sends malformed or hostile data?
- Are sensitive actions logged without leaking secrets?

**Step 3. Record design decisions in version control.** Store the boundary checklist right next to the architecture doc so the team updates it whenever a new feature adds a data flow:

```yaml
# docs/threat-model-checkout.yaml
feature: Corner Cafe Group Checkout
boundaries:
  - name: internet-to-api
    controls: [tls-1.3, session-cookie-auth, server-side-price-lookup]
  - name: api-to-payment-gateway
    controls: [tokenized-card-charge, no-raw-pan-storage, webhook-hmac]
  - name: api-to-orders-db
    controls: [private-subnet, parameterized-sql, least-privilege-db-user]
```

> **You might think:** threat modeling requires a formal 40-page document written only by security specialists.
>
> **Actually:** a 45-minute whiteboard session with the engineers building the feature—drawing a simple DFD and asking the four questions—catches far more real flaws than an unread compliance binder.

## Common mistakes

- **Skipping trust boundaries on the diagram.** Without marked boundaries, you cannot see where untrusted input enters or privilege changes.
- **Threat modeling only once at the end of a project.** Run it during design, before code is locked in, and revisit when major flows change.
- **Modeling every tiny internal helper function.** Keep the DFD at the service/component level so real architectural risks stand out clearly.

## Recap

- **Threat modeling** catches **OWASP A06:2025 Insecure Design** flaws before code is written.
- Follow the four questions: what are we building, what can go wrong, what will we do, and did we do enough?
- Map external entities, processes, data stores, data flows, and **trust boundaries** in a DFD, then inspect every boundary crossing.

**You now have a data-flow diagram for Corner Café Group.** Next, lesson 17.2 walks every crossing systematically with **STRIDE** and **attack trees** to uncover concrete threats and mitigations.
