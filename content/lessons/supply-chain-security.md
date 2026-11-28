---
slug: supply-chain-security
title: "Software supply chain security"
topic: devsecops
kind: concept
summary: "Defending against OWASP A03:2025 Software Supply Chain Failures using pinned lockfiles, SBOMs, signed artifacts, and SLSA build provenance."
goal: "Identify major software supply chain threats and apply lockfile pinning, SBOMs, artifact signing, and build provenance controls."
requires: [devsecops-and-ci-checks, signatures-and-aead]
tags: [supply-chain, devsecops, owasp, sbom, slsa]
related: [devsecops-and-ci-checks, vulnerability-prioritization]
---
## Why you need it

> **Key idea:** Modern apps are **80%+ third-party code**—a compromised library or build step bypasses every check you wrote in your own code.

**Software Supply Chain Failures** rose to **A03:2025** in the **OWASP Top 10:2025** (expanding 2021's *Vulnerable and Outdated Components*). Even if Corner Café Group's own Python code is spotless, installing one malicious package or running a tampered CI action can steal production secrets during the build.

## Common supply chain attack paths

| Attack path | How it works | Example |
|---|---|---|
| **Vulnerable dependency** | You ship an outdated open-source package with a known CVE | Old XML or HTTP parser with remote code execution |
| **Typosquatting** | Attacker publishes a malicious package named almost like a popular one | Installing `reqeusts` instead of `requests` |
| **Dependency confusion** | Public registry package shares a name with your private internal package at a higher version number | `pip` or `npm` pulls the attacker's public package instead of your private one |
| **Maintainer account takeover** | Attacker phishes a library maintainer and pushes a Trojanized release | Legitimate popular package suddenly steals CI env vars on install |
| **Compromised CI/CD pipeline** | Attacker modifies the build server or a floating GitHub Action tag to inject code into your release artifact | Mutable `@v4` tag silently updated to malicious commit |

## Defending Corner Café Group's supply chain

> **Key idea:** Know **what** goes into your build (**lockfiles & SBOMs**), pin **exact hashes**, and verify **who built it** (**signing & SLSA**).

1. **Pin exact versions and cryptographic hashes:**
   - Commit lockfiles (`package-lock.json`, `poetry.lock`, `requirements.txt` with `--hash=sha256:...`) and install with frozen lockfile commands (`npm ci`).
   - Pin third-party GitHub Actions to **full 40-character commit SHAs** (`actions/checkout@<sha>`) rather than mutable version tags.
2. **Generate an SBOM (Software Bill of Materials):**
   - > **SBOM (Software Bill of Materials):** a machine-readable inventory (in **CycloneDX** or **SPDX** format) listing every direct and transitive library inside a software build.
   - When the next major CVE breaks, Corner Café Group checks its SBOMs and knows in **seconds** which services are affected—instead of guessing across 20 repositories.
3. **Sign artifacts and verify provenance (SLSA):**
   - Sign container images and release binaries cryptographically (for example with **Sigstore / Cosign**), and verify signatures before deploying to Kubernetes.
   - Follow **SLSA** (*Supply-chain Levels for Software Artifacts*): build releases on ephemeral, isolated CI runners (never a developer's laptop) that attach tamper-evident build provenance proving *which commit* produced *which artifact*.
4. **Prevent dependency confusion:** reserve internal package namespaces (scopes like `@cornercafe/...`) and configure package managers to fetch private packages strictly from your private registry.

> **You might think:** locking dependencies to one version forever is the safest approach.
>
> **Actually:** pinning stops unexpected malicious updates, **not** newly discovered CVEs in old versions. Combine pinned lockfiles with automated, reviewed dependency updates (like Dependabot or Renovate) and SCA checks.

## Common mistakes

- **Running `npm install` instead of `npm ci` in CI.** `npm ci` strictly enforces the committed lockfile and fails if `package.json` and `package-lock.json` drift.
- **Using mutable tags (`@main` or `@v2`) for third-party CI actions.** Pin to an immutable commit SHA and review diffs when bumping.
- **Generating SBOMs and never storing or querying them.** Archive each release's SBOM alongside the build artifact so vulnerability triage can search them immediately.

## Recap

- **OWASP A03:2025 (Software Supply Chain Failures)** covers vulnerable libraries, typosquatting, dependency confusion, maintainer takeovers, and tampered CI pipelines.
- Pin exact versions and hashes via lockfiles (`npm ci`) and full commit SHAs for CI actions.
- Generate **SBOMs** (CycloneDX/SPDX) on every release so you can answer "are we affected?" in seconds.
- Build on isolated CI runners, sign release artifacts, and verify signatures and **SLSA** provenance before deploying.

**You have finished chapter 22.** Next, chapter 23 steps back to the organizational layer: **Governance, risk, and compliance (GRC)**.
