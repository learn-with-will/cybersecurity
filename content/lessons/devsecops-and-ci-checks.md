---
slug: devsecops-and-ci-checks
title: "Secure SDLC and CI security checks"
topic: devsecops
kind: task
summary: "How shifting security left in CI/CD catches bugs early, what SAST, DAST, SCA, secret, and IaC scans catch, and how to wire them into GitHub Actions."
goal: "Choose the right automated security checks (SAST, DAST, SCA, secret, IaC) for a CI/CD pipeline and configure a practical workflow."
requires: [threat-modeling-dfds, asset-inventory-and-scanning]
tags: [devsecops, secure-sdlc, ci-cd, sast, dast, sca]
related: [supply-chain-security, asset-inventory-and-scanning]
---
## Why you need it

> **Key idea:** Catching a hardcoded API key or SQL injection on a **pull request** takes two minutes to fix; catching it after **production launch** is an incident.

In traditional workflows, security reviewed an app only two days before launch—causing delays, resentment, and rushed workarounds. **DevSecOps** weaves fast, automated security guardrails into every stage of the **Secure Software Development Lifecycle (Secure SDLC)**—often called **shifting left**.

> **DevSecOps:** integrating security practices and automated checks throughout design, coding, CI/CD, and operations as a shared responsibility across development, security, and ops teams.

## Five automated CI/CD security checks

> **Key idea:** No single scanner catches everything—each automated tool inspects a **different layer** of your software.

| Check | Full name | What it inspects | What it catches (and misses) |
|---|---|---|---|
| **SAST** | Static Application Security Testing | Your source code (without running it) | Catches SQL concatenation, unsafe `shell=True`, weak hashes; misses runtime config & auth-logic bugs |
| **SCA** | Software Composition Analysis | Dependency lockfiles (`package-lock.json`, `requirements.txt`) & container layers | Catches known CVEs in third-party libraries; does not inspect your own custom code |
| **Secret scanning** | Credential & key detection | Git commits and pull requests | Catches leaked API keys, tokens, and private keys before merge |
| **IaC scanning** | Infrastructure-as-Code scanning | Terraform, CloudFormation, Kubernetes YAML, Dockerfiles | Catches public S3 buckets, wildcard IAM, and root containers before deploy |
| **DAST** | Dynamic Application Security Testing | Your running staging app over HTTP | Catches missing CSP/HSTS headers, reflected XSS, and runtime misconfigs; slower, so run on staging |

## Try it

Wire fast, low-noise checks onto every pull request in Corner Café Group's repository:

```yaml
# .github/workflows/security.yml
name: Security Checks
on: [pull_request]

permissions:
  contents: read

jobs:
  pr-security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Secret scan (gitleaks)
        uses: gitleaks/gitleaks-action@v2
      - name: Dependency audit (SCA)
        run: pip-audit -r requirements.txt
      - name: Static analysis (SAST)
        run: bandit -r app/ -ll
```

Notice `permissions: contents: read`: applying **least privilege** to the CI workflow token itself ensures a compromised step cannot push commits or publish releases.

> **You might think:** failing every pull request on any "Low" or "Info" scanner warning makes code maximally secure.
>
> **Actually:** noisy CI gates cause developers to disable checks or rubber-stamp overrides. Block merges on **high-confidence, high-impact findings** (leaked secrets, critical KEV dependencies, confirmed SQLi) and tune noisy rules first.

## Common mistakes

- **Running security checks only on `main` after merge.** Check pull requests *before* secrets or flaws land in the default branch.
- **Granting default `write-all` permissions to CI tokens.** Always declare minimal explicit `permissions` in workflow YAML.
- **Treating automated scanners as a replacement for code review and threat modeling.** Scanners rarely catch business-logic flaws like IDOR or broken authorization rules.

## Recap

- **DevSecOps** shifts security left into design, pull requests, and CI/CD so flaws are fixed cheaply before production.
- Combine **SAST** (your code), **SCA** (third-party packages), **secret scanning** (credentials), **IaC scanning** (cloud/K8s configs), and **DAST** (running staging app).
- Keep CI gates fast, low-noise, and least-privileged—blocking on high-confidence risks while tuning false positives.

**You can now automate security checks in CI/CD.** Next, lesson 22.2 defends the dependencies and build pipelines themselves: **Software supply chain security** (OWASP A03:2025).
