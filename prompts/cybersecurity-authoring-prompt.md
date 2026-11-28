# Cybersecurity — Guided Authoring Contract

This contract governs every lesson, glossary entry, and quiz question in the guided Cybersecurity
course built on `learn-with-will/course-shell`. It keeps the course **beginner-friendly, strictly
defensive, readable, and factually verified against 2025–2026 primary standards**.

---

## 1. Audience, Voice, and Running Example

- **Target learner:** a motivated newcomer with basic computer literacy and no security background.
- **Voice:** plain, welcoming, second person ("you"), teacher-like rather than reference-manual style.
- **Running example:** **Corner Café** (Tracks 1–2) scaling to **Corner Café Group** (Track 3),
  using RFC 2606 / RFC 5737 reserved examples (`cornercafe.example`, `api.cornercafe.example`,
  `192.0.2.x`, `198.51.100.x`).
- **Track 1 readability:** average sentence ≤ 18 words, zero sentences > 30 words, zero forward
  references to terms defined in later lessons (checked by `course-shell/scripts/writing-notes.mjs`).
- **Define every term on first use** in a plain-English callout (`> **Term:** ...`) and add it to
  `content/glossary.json` with its `definedIn` slug.

## 2. Ethics and Defensive Framing (Non-Negotiable)

This is a **defender's** course. Offensive ideas are taught only to the depth needed to prevent and
detect them.

- Frame attacks as "how this flaw works, how to prevent it, and how to spot it."
- **No working exploit chains against real systems**, no live malware, no real credentials, hosts,
  or personal data.
- Every mention of a hands-on security tool (Nmap, Wireshark, Burp Suite, etc.) explicitly states:
  **only on systems you own or have written authorization to test.**
- Penetration testing emphasizes **written authorization, scope, and law** first.

## 3. Guided Lesson Format (`course-shell`)

- **File path:** `content/lessons/<slug>.md` (flat directory, kebab-case filename matching `slug`).
- **Front-matter:** `slug`, `title` (noun phrase, ≤ 60 chars, no raw backticks, never starts with
  `"Pitfall"`), `topic`, `kind` (`concept` | `task` | `build` | `troubleshoot`), `summary` (≤ 160
  chars, ends with punctuation), `goal` (≤ 160 chars, starts with capital, ends with period), `tags`
  (1–6), optional `requires` (0–4 earlier slugs), `aliases`, `related` (0–4).
- **Length:** aim for **900–1,400 words** (~6–10 min; up to ~1,800 words for `build` projects).
  Code blocks ≤ 25 lines each.
- **Sections by kind:**
  - `concept`: `## Why you need it` → noun `##` sections → `## Common mistakes` (1–5 bullets) → `## Recap` (3–6 bullets) → closing bridge.
  - `task`: `## Why you need it` → noun `##` sections → `## Try it` → `## Common mistakes` (1–5) → `## Recap` (3–6) → closing bridge.
  - `build`: `## What you'll build` → `## Steps` (≥ 2 steps) → `## Check your work` → `## Solution` → `## Recap`.
  - `troubleshoot`: `## What you see` → `## Why it happens` → `## How to fix it` → `## Recap`.
- **Visual elements:**
  - `> **Key idea:** ... **bold phrase** ...` at the top of major sections.
  - `> **You might think:** ...` / `> **Actually:** ...` for common security myths.
  - File-tabbed code blocks using a leading file comment (`# app/db.py`, `// server/app.js`,
    `# nginx/site.conf`) — never put `//` comments inside JSON fences.
  - Stepped `@steps` `sequence` / `flow` diagrams and `tree` diagrams where genuinely illuminating.
- **Allowed code fences:** `bash`, `python`, `javascript`, `sql`, `http`, `json`, `yaml`, `docker`,
  `text`, plus diagram kinds `sequence`, `flow`, `tree`.

## 4. Primary Sources (2025–2026 Baseline)

Cite primary standards; invent nothing:

- **OWASP:** Top 10:2025, Cheat Sheet Series, ASVS, WSTG (`https://owasp.org/`)
- **NIST:** CSF 2.0 (`https://www.nist.gov/cyberframework`), SP 800-63-4 (July 2025), SP 800-61
  Rev. 3 (April 2025), SP 800-207 (Zero Trust), SP 800-190 (Containers), FIPS 197 / 180-4 / 202
  (`https://csrc.nist.gov/`)
- **MITRE / FIRST / CISA:** ATT&CK (`https://attack.mitre.org/`), CWE (`https://cwe.mitre.org/`),
  CVE (`https://www.cve.org/`), CVSS v4.0 (`https://www.first.org/cvss/`), CISA KEV
  (`https://www.cisa.gov/known-exploited-vulnerabilities-catalog`)
- **IETF RFCs:** TLS 1.3 (RFC 8446), TLS 1.0/1.1 deprecation (RFC 8996), HTTP Semantics (RFC 9110),
  HSTS (RFC 6797), OAuth 2.0 (RFC 6749), PKCE (RFC 7636), OAuth 2.1 draft (`draft-ietf-oauth-v2-1`),
  JWT (RFC 7519) (`https://www.rfc-editor.org/`)
- **Other primary references:** PCI DSS 4.0.1 (`https://www.pcisecuritystandards.org/`), CIS
  Controls & Benchmarks (`https://www.cisecurity.org/`), MDN Web Security
  (`https://developer.mozilla.org/en-US/docs/Web/Security`), PortSwigger Web Security Academy
  (`https://portswigger.net/web-security`), Ross Anderson *Security Engineering* (3rd ed.).

## 5. High-Risk Facts Checklist

1. **Encoding ≠ encryption ≠ hashing.** Base64/URL encoding gives zero confidentiality. Encryption is
   reversible with a key. Hashing is one-way.
2. **Password hashing.** Never store plaintext or raw SHA-256 hashes of passwords. Use a salted,
   slow, memory-hard KDF: **Argon2id** (preferred), **scrypt**, **bcrypt**, or **PBKDF2** (OWASP
   Password Storage Cheat Sheet). MD5 and SHA-1 are broken for collision resistance.
3. **Salt vs. pepper.** A **salt** is random, unique per password, and stored alongside the hash. A
   **pepper** is a secret stored separately. Salting is mandatory; peppering is optional.
4. **Asymmetric key direction.** Encrypt with the **public** key, decrypt with the **private** key.
   Sign with the **private** key, verify with the **public** key.
5. **Encryption ≠ integrity.** Use **authenticated encryption (AEAD)** such as AES-GCM or
   ChaCha20-Poly1305 to get both confidentiality and integrity. Never roll your own crypto.
6. **SSL is dead; say TLS.** SSL 2.0/3.0 and TLS 1.0/1.1 are deprecated/insecure (RFC 8996). Use
   **TLS 1.2 or 1.3**. HTTPS protects transit and proves server identity; it does not prove a site is
   trustworthy or protect data at rest.
7. **OWASP Top 10:2025 categories.** A01 Broken Access Control (includes SSRF), A02 Security
   Misconfiguration, A03 Software Supply Chain Failures, A04 Cryptographic Failures, A05 Injection,
   A06 Insecure Design, A07 Authentication Failures, A08 Software or Data Integrity Failures,
   A09 Security Logging and Alerting Failures, A10 Mishandling of Exceptional Conditions.
8. **NIST SP 800-63-4 (July 2025).** Long passphrases beat arbitrary complexity rules; no periodic
   forced rotation without compromise evidence; check passwords against breached lists; prefer
   phishing-resistant FIDO2/WebAuthn passkeys over TOTP over SMS OTP.
9. **NIST SP 800-61 Rev. 3 (April 2025).** Aligns incident response to NIST CSF 2.0's six functions
   (Govern, Identify, Protect, Detect, Respond, Recover) while retaining practical response stages.
10. **OAuth 2.1 is an Internet-Draft** (`draft-ietf-oauth-v2-1`), not yet a finalized RFC. Cite it
    as a draft consolidating OAuth 2.0 best practices (PKCE required, no Implicit/ROPC grants).
11. **Distinct terms.** AuthN ≠ AuthZ; vulnerability ≠ threat ≠ exploit ≠ risk; zero-day = unpatched
    vulnerability (not "a virus"); CVE ≠ CWE ≠ CVSS; CVSS base score = severity (not full risk);
    IDS ≠ IPS ≠ WAF; input validation ≠ output encoding; containers share the host kernel.

## 6. Quiz Rules (`quiz/questions.json`)

- **≥ 8 questions per chapter** (target 8–10), covering all 5 types (`single-choice`,
  `multiple-choice`, `fill-blank`, `ordering`, `match-pair`).
- Every `lesson` field references a current lesson slug (never an alias) belonging to that `topic`.
- **Plain text only** in `prompt`, `options`, `items`, `pairs`, and `explanation` (no raw Markdown
  backticks).
- **Balanced answer positions:** distribute `single-choice` answers evenly across `a`, `b`, `c`, `d`
  (~25% each) and vary `multiple-choice` answer positions.
