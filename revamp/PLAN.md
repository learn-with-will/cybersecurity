# Cybersecurity Course: Revamp Plan

Draft, 2026-11-28. Goal: rebuild the Cybersecurity course in the same **guided** format as the Angular revamp ([`angular-pilot`](file:///d:/Work/Web%20Project/learning-portal/angular-pilot)): an ordered learning path of tracks and chapters, noun-based chapter and lesson titles, complete topic lessons written in plain English, one cohesive running example (**Corner Café**), strict defensive framing, up-to-date 2025–2026 primary security standards, and locally verified code and configuration examples.

Nothing in [`cybersecurity/`](file:///d:/Work/Web%20Project/learning-portal/cybersecurity) has been changed yet.

---

## 1. Where the Course Is Today (Diagnosis)

Unlike other courses that were working `bites` sites before their guided revamp, [`cybersecurity/`](file:///d:/Work/Web%20Project/learning-portal/cybersecurity) is currently in a **split and broken state** across two branches:

| Dimension | Original Live Branch (`claude/cybersecurity-learning-portal-miwu26`, `02d736a`) | Current `main` Branch (`c9053a4` + uncommitted edit) | After the Revamp (`revamp/topics` → `main`) |
|---|---|---|---|
| **Shell & format** | Old standalone React 19 app (24 mega-lessons) | Broken, partial `bites` migration on `course-shell` | **`guided`** on shared [`course-shell`](file:///d:/Work/Web%20Project/learning-portal/course-shell) (`format: "guided"`, `tracks`, 4 `kinds`) |
| **Structure** | 3 levels, 24 long lessons (~1,756–2,161 words each, ~47.9k words) | 15 topics in `topics.json`; 52 partial `.md` files (59–220 words each) | **3 tracks, 24 chapters, 54 lessons** (~900–1,400 words each, ~7–9 hours) |
| **Validation** | Pre-shell React app | **Fails `validate-course.mjs` with 120 errors & 26 warnings** | **`validate --strict` passes** (0 errors, 0 warnings, clean writing notes) |
| **Lesson frame** | Rigid 14-section H1 template (Objectives, Analogies, Flash Cards, Exercises...) | Incomplete/inconsistent `bites` stubs (16 lack front-matter or slugs) | *Why you need it* → noun sections → *Try it* (`task`) → *Common mistakes* → *Recap* (+ `Project` and `Fix it` frames) |
| **Quiz bank** | 144 questions in 24 separate JSON files (**48/48 = 100% single-choice answers are `"a"`**) | Only **5 questions** across 2 of 15 topics (2/2 single-choice are `"a"`) | **~200–220 questions** (≥ 8 per chapter), all 5 types, evenly balanced across `a`/`b`/`c`/`d`, no raw backticks |
| **Glossary** | None | None | [`content/glossary.json`](file:///d:/Work/Web%20Project/learning-portal/angular-pilot/content/glossary.json) format (~65–80 plain-English terms across all tracks) |
| **Visuals & callouts** | ASCII diagrams in `text` blocks; no interactive diagrams or emphasis callouts | Almost no visuals; invalid `//` comments in JSON | `Key idea` callouts, `You might think / Actually` myth-busters, file-tabbed code blocks, stepped `@steps` `sequence`/`flow`/`tree` diagrams |
| **Examples** | Disconnected toy snippets (`users`, `reports-bucket`; *NorthBank Digital* appears only in Lesson 24) | Tiny abstract stubs | One cohesive running example: **Corner Café** (growing to **Corner Café Group** in Track 3) |
| **Standards currency** | OWASP Top 10 (2021), NIST SP 800-63-3, SP 800-61r2, older CVSS/PCI notes | Partial copy of 2021-era content | Refreshed to **OWASP Top 10:2025**, **NIST SP 800-63-4** (Jul 2025), **NIST SP 800-61r3** (Apr 2025), **NIST CSF 2.0**, **CVSS 4.0**, **PCI DSS 4.0.1**, **OAuth 2.1 draft** |

### Specific Defects Found in the Audit

1. **Broken `main` branch cannot build or deploy.**
   - Running `npm run validate -- ../cybersecurity` fails with **120 errors and 26 warnings**.
   - **12 of the 24 original lessons (`lesson-07` through `lesson-18`) have zero lesson files on `main`** (Authorization, Malware & Social Engineering, Web Application Security, Injection, XSS/CSRF, TLS/PKI, Sessions & Tokens, Network Defense, Endpoint Hardening, Logging & Detection, Threat Modeling, and Vulnerability Management were never migrated).
   - **40 of the 52 `.md` files** live inside 10 nested subdirectories under [`content/lessons/`](file:///d:/Work/Web%20Project/learning-portal/cybersecurity/content/lessons), which `course-shell` ignores (it only reads top-level `content/lessons/*.md`).
   - Scratch/junk files were committed as lessons ([`bite-plan-23.md`](file:///d:/Work/Web%20Project/learning-portal/cybersecurity/content/lessons/bite-plan-23.md), `incident-response-and-forensics/05-quiz.md`), and stale build artifacts remain in `public/content/course-manifest.json` and `public/content/legacy.json`.
2. **Invalid [`course.json`](file:///d:/Work/Web%20Project/learning-portal/cybersecurity/course.json) and uncommitted drift.**
   - Uses non-schema keys (`home.search`, `home.slug`, `home.code`, `home.quiz`) instead of `searchExamples`, `featuredLesson`, `featuredCode`, and `quizPreview`, puts a C-style `/* ... */` comment inside a bash snippet, omits `python`, `javascript`, `http`, and `json` from `codeLanguages`, and has an uncommitted local edit to `home.headline`.
   - [`content/legacy.json`](file:///d:/Work/Web%20Project/learning-portal/cybersecurity/content/legacy.json) only maps 1 of the 24 live React-era lessons (`lesson-23`).
3. **100% single-choice quiz answer bias.**
   - In the original 24 quizzes (`claude/cybersecurity-learning-portal-miwu26`), **48 of 48 (`100%`)** `single-choice` questions have `"answer": "a"`. On `main`, [`quiz/questions.json`](file:///d:/Work/Web%20Project/learning-portal/cybersecurity/quiz/questions.json) has only 5 questions total (and 2/2 single-choice are also `"a"`). Because `course-shell` renders options in JSON order without shuffling, pressing `1` + `Enter` scores 100% on single-choice items without reading.
4. **Standards drift since the original draft.**
   - **OWASP Top 10:2025** has superseded the 2021 edition cited throughout the original lessons: SSRF moved into **A01:2025 Broken Access Control**, Security Misconfiguration rose to **A02:2025**, **A03:2025 Software Supply Chain Failures** replaced Vulnerable Components, Injection moved from A03 to **A05:2025**, Logging became **A09:2025 Security Logging and Alerting Failures**, and **A10:2025 Mishandling of Exceptional Conditions** is brand new.
   - **NIST SP 800-63-4** (*Digital Identity Guidelines*, finalized July 31, 2025) and **NIST SP 800-61 Rev. 3** (*Incident Response*, finalized April 3, 2025, aligned to NIST CSF 2.0) superseded the older revisions referenced in the original course.
   - **CVSS v4.0** and **PCI DSS 4.0.1** (all future-dated requirements mandatory since March 31, 2025) need accurate treatment, and **OAuth 2.1** must be cited accurately as an active IETF Standards-Track Internet-Draft (`draft-ietf-oauth-v2-1`), not a finalized RFC.
5. **Stale docs and authoring contract.**
   - Both [`README.md`](file:///d:/Work/Web%20Project/learning-portal/cybersecurity/README.md) and [`prompts/cybersecurity-authoring-prompt.md`](file:///d:/Work/Web%20Project/learning-portal/cybersecurity/prompts/cybersecurity-authoring-prompt.md) still describe the deleted React 19 shell, 14-section H1 templates, and `public/quizzes/lesson-NN.json`.

---

## 2. Rules for Every Lesson (Matching the Angular Revamp)

- **Noun-based titles, no raw backticks.** Every chapter and lesson title is a crisp noun phrase ≤ 60 characters (*SQL injection and parameterized queries*, *Certificates, PKI and HSTS*)—never an imperative command, never `"Pitfall: ..."`, and never raw backticks in `title`.
- **One lesson = one cohesive topic.** Each original 2,000-word mega-lesson is split cleanly into 2–3 focused guided lessons (**900–1,400 words**, ~6–10 minutes each; up to ~1,800 words for capstone `build` projects), well within [`validate-course.mjs`](file:///d:/Work/Web%20Project/learning-portal/course-shell/scripts/validate-course.mjs) guided bounds (2–18 min / max 3,000 words / max 16 code blocks of ≤ 25 lines; `build`: max 20 min / 3,500 words / 20 blocks). Never pad to hit a word count.
- **Guided lesson frames (validated by `course-shell`):**
  - `concept` (*Concept*): `## Why you need it` → custom noun `##` sections → `## Common mistakes` (1–5 bullets) → `## Recap` (3–6 bullets) → closing bridge (`**You now know ...** Next, lesson X.Y ...`).
  - `task` (*How-to*): `## Why you need it` → noun sections → `## Try it` (hands-on steps + verified real output) → `## Common mistakes` → `## Recap` → closing bridge.
  - `build` (*Project*): `## What you'll build` → `## Steps` (≥ 2 numbered steps) → `## Check your work` → `## Solution` → `## Recap`.
  - `troubleshoot` (*Fix it*): `## What you see` → `## Why it happens` → `## How to fix it` → `## Recap`.
- **Rich `course-shell` visual features (already on `course-shell` `main`):**
  - `> **Key idea:** ... **bold phrase** ...` at the top of major sections.
  - `> **You might think:** ...` / `> **Actually:** ...` side-by-side myth-busters for classic security misconceptions (e.g., *"Base64 hides my config secret"*, *"HTTPS proves a website is trustworthy"*, *"SHA-256 is good enough for passwords"*, *"Input validation stops XSS"*, *"Compliance means we are secure"*).
  - File-tabbed code blocks using comment headers (`# app/db.py`, `// server/headers.js`, `# nginx/cornercafe.conf`, `# .github/workflows/security.yml`) so adjacent vulnerable/fixed or multi-file snippets render as clickable editor tabs. (Note: never put `//` comments inside strict JSON fences.)
  - Interactive stepped `@steps` diagrams (`sequence`, `flow`, `tree`, max 3–4 actors / 12 steps) for real flows: TCP/DNS/HTTP request journey, TLS 1.3 handshake, OAuth 2.0 + PKCE flow, SQLi vs parameterized query parsing, XSS/CSRF browser cookie flow, SIEM detection pipeline, and NIST SP 800-61r3 incident response.
- **Plain language & Track 1 readability.** Every security term is defined inline in plain English (`> **Term:** ...`) the first time it appears and recorded in `content/glossary.json` with its `definedIn` slug. Track 1 obeys [`writing-notes.mjs`](file:///d:/Work/Web%20Project/learning-portal/course-shell/scripts/writing-notes.mjs): average sentence ≤ 18 words, zero sentences > 30 words, and zero forward references to terms defined in later lessons.
- **Non-negotiable defensive ethics contract.** Preserved from [`prompts/cybersecurity-authoring-prompt.md`](file:///d:/Work/Web%20Project/learning-portal/cybersecurity/prompts/cybersecurity-authoring-prompt.md):
  - Strictly a **defender's** course: show the *shape* of an attack only to explain how to prevent and detect it.
  - Zero operational exploit chains against real systems, zero live malware, zero real credentials/PII/hosts. Use RFC 2606 / RFC 5737 reserved examples (`cornercafe.example`, `api.cornercafe.example`, `192.0.2.x`, `198.51.100.x`).
  - Every hands-on tool mention (Nmap, Wireshark, Burp Suite, etc.) explicitly reiterates: **only on systems you own or have written authorization to test.**
- **Quiz hygiene.** Every chapter has **≥ 8 questions** (target 8–10, ~3–4 per lesson), covering all 5 question types (`single-choice`, `multiple-choice`, `fill-blank`, `ordering`, `match-pair`), using current lesson slugs only, plain text (no raw Markdown backticks), and **balanced answer positions** (~25% each for `a`/`b`/`c`/`d` on `single-choice`, plus shuffled `multiple-choice` options).
- **Zero broken links or lost progress.** Keep `"id": "cybersecurity"` in `course.json` so browser storage keys and cloud progress stay intact. Map all **24 original live slugs** (`lesson-01`..`lesson-24`) in `content/legacy.json` with zero slug collisions, and add the 6 valid flat cloud/container slugs from `main` to `aliases` on Chapter 21 lessons.

---

## 3. Running Example: Corner Café → Corner Café Group

Every track follows one recognizable organization—**Corner Café**, matching the Angular, TypeScript, Web Performance, and Claude courses—scaling naturally as the learner advances:

| Track | Corner Café Context | What You Secure |
|---|---|---|
| **1. Foundations** | Neighbourhood café with an online menu/order sheet, POS tablet, staff accounts (`owner`, `barista`, `bookkeeper`), and office Wi-Fi | Assets & CIA map, threat surface, least-privilege roles, network path to `cornercafe.example`, file permissions (`chmod 600`), Argon2id password storage, IDOR order-receipt bug, fake supplier phishing email → **Project 8.3: the Corner Café security baseline** |
| **2. Hands-on defense** | Growing café launching a live ordering web app (`app.cornercafe.example`), API (`api.cornercafe.example`), and Linux host | OWASP Top 10:2025 trust boundaries, CORS, parameterized SQLite drink search, safe receipt export, XSS-safe customer reviews + CSP, CSRF tokens + `SameSite` cookies, SSRF menu-image fetcher, TLS 1.3 + HSTS, sessions/JWT/OAuth+PKCE, guest-vs-POS VLAN & firewall rules, SSH/OS hardening, structured JSON auth/order logging → **Project 16.3: the hardened Corner Café web stack** |
| **3. Production security & operations** | Multi-location **Corner Café Group** running containers in the cloud, CI/CD pipelines, and card payments (PCI DSS 4.0.1 + GDPR) | Ordering-system DFD & STRIDE threat model, CISA KEV + EPSS triage, authorized pentest scoping, credential-compromise incident response & evidence chain, cloud IAM/bucket remediation, hardened non-root container + K8s NetworkPolicy, GitHub Actions DevSecOps & SBOM supply chain, GRC risk register → **Project 24.2: the Corner Café Group security program (NIST CSF 2.0)** |

---

## 4. Proposed Outline: 3 Tracks, 24 Chapters, 54 Lessons

Kinds match Angular: **Concept** (`concept`), **How-to** (`task`), **Project** (`build`), **Fix it** (`troubleshoot`). All 24 original live lessons (`lesson-01`..`lesson-24`) map cleanly into Chapters 1–24 with zero gaps and zero slug collisions.

### Track 1: Foundations (`foundations`, beginner)
*Core security vocabulary, how networks and cryptography work, proving identity, controlling access, and recognizing everyday attacks. Read strictly in order. Assumes basic computer literacy; no security or programming background required.*

#### 1. Cybersecurity fundamentals (`fundamentals`) — *legacy `lesson-01` (`what-is-cybersecurity`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 1.1 | **Cybersecurity and the CIA triad** | `cia-triad` | Concept | What cybersecurity protects; Confidentiality, Integrity, and Availability with Corner Café scenarios; security as an ongoing process and trade-off, not a product or theater. |
| 1.2 | **Assets, threats, vulnerabilities and risk** | `risk-and-vulnerabilities` | Concept | Plain-English definitions and relationships (stepped flow diagram): asset, vulnerability, threat, exploit, zero-day, and risk (`likelihood × impact`). |

#### 2. The threat landscape (`threat-landscape`) — *legacy `lesson-02` (`the-threat-landscape`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 2.1 | **Threat actors and attack surfaces** | `threat-actors-and-surfaces` | Concept | Opportunistic criminals, insiders, hacktivists, and nation-states; attack surface vs attack vector; how an exposed weakness becomes an incident. |
| 2.2 | **Threat frameworks and identifiers** | `threat-frameworks` | Concept | How defenders communicate precisely: MITRE ATT&CK (tactics vs techniques), CVE (specific flaw ID), CWE (weakness category), and CVSS (severity score preview). |

#### 3. Security design principles (`security-principles`) — *legacy `lesson-03` (`core-security-principles`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 3.1 | **Defense in depth and least privilege** | `defense-in-depth-and-least-privilege` | Concept | Timeless principles: layered controls, least privilege, fail-safe defaults (fail closed), separation of duties, complete mediation, and open design (Kerckhoffs's principle vs obscurity). |
| 3.2 | **Zero trust architecture** | `zero-trust` | Concept | Why perimeter-only ("castle and moat") security breaks down; NIST SP 800-207 "never trust, always verify", per-request verification, micro-segmentation, and why zero trust is an architecture, not a product. |

#### 4. Networking for security (`networking-for-security`) — *legacy `lesson-04` (`networking-fundamentals`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 4.1 | **TCP/IP, addresses and ports** | `tcp-ip-and-ports` | Concept | TCP/IP layers, IP vs MAC addresses, ports and listening services, TCP vs UDP, and why plaintext traffic on the wire can be read or modified. |
| 4.2 | **DNS and web request flow** | `dns-and-request-flow` | Concept | Stepped diagram tracing a customer's phone from typing `cornercafe.example` through DNS resolution and TCP connection to an HTTP response, highlighting eavesdropping and spoofing points. |

#### 5. Cryptography (`cryptography`) — *legacy `lesson-05` (`cryptography-essentials`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 5.1 | **Encoding, encryption and hashing** | `encoding-encryption-hashing` | Concept | Clears up the #1 misconception with real runnable outputs: encoding (Base64/URL, zero secrecy), encryption (reversible with a key), and one-way hashing (SHA-256 vs broken MD5/SHA-1). |
| 5.2 | **Symmetric and asymmetric encryption** | `symmetric-and-asymmetric-crypto` | Concept | Shared-key encryption (AES) vs public/private key pairs (RSA, elliptic curves); key direction (encrypt with public, decrypt with private); why you use vetted libraries instead of rolling your own crypto. |
| 5.3 | **Digital signatures and authenticated encryption** | `signatures-and-aead` | Concept | Why encryption alone does not guarantee integrity; HMAC, digital signatures (sign with private, verify with public), and AEAD (AES-GCM / ChaCha20-Poly1305) providing both confidentiality and integrity. |

#### 6. Authentication (`authentication`) — *legacy `lesson-06` (`authentication-basics`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 6.1 | **Authentication factors and passwords** | `authentication-factors` | Concept | Knowledge, possession, and inherence factors; **NIST SP 800-63-4** password guidance (long passphrases, password managers, breached-password checks, no arbitrary complexity/rotation); MFA strength hierarchy (SMS OTP vs TOTP vs phishing-resistant FIDO2/WebAuthn passkeys). |
| 6.2 | **Password storage** | `password-storage` | How-to | Why plain and fast-hashed (SHA-256) passwords fail against offline cracking; unique per-password salts vs peppers; slow memory-hard KDFs (Argon2id, scrypt, bcrypt, PBKDF2) verified with runnable Python/Node examples. |

#### 7. Authorization and access control (`authorization`) — *legacy `lesson-07` (`authorization-and-access-control`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 7.1 | **Access control models** | `access-control-models` | Concept | AuthN vs AuthZ; DAC, MAC, RBAC, and ABAC; Unix file permissions (`chmod 600 config.json`) and ACLs for Corner Café staff accounts. |
| 7.2 | **Broken access control and IDOR** | `broken-access-control` | Fix it | OWASP **A01:2025**; symptom → cause → fix when changing `/orders/1042` to `/orders/1043` exposes another customer's receipt; enforcing server-side ownership and role checks on every endpoint. |

#### 8. Malware and social engineering (`malware-and-social-engineering`) — *legacy `lesson-08` (`malware-and-social-engineering`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 8.1 | **Malware types and defenses** | `malware-types` | Concept | Virus, worm, trojan, ransomware, spyware, rootkit, and botnet; how infections enter and persist; layered defenses (least privilege, patching, tested offline backups). |
| 8.2 | **Social engineering and phishing** | `social-engineering` | Concept | Phishing, spear-phishing, pretexting, MFA fatigue, and fake-invoice BEC against Corner Café; combining human verification habits with technical defenses (passkeys, SPF/DKIM/DMARC). |
| 8.3 | **Project: the Corner Café security baseline** | `project-cafe-baseline` | Project | Track 1 capstone: build an asset/CIA table, RBAC role matrix, NIST SP 800-63-4 password & MFA policy, config file permission rules, and phishing-verification procedure for Corner Café. |

---

### Track 2: Hands-on Defense (`hands-on-defense`, intermediate)
*Defending web applications, browsers, TLS connections, user sessions, networks, and servers — and building logs that reveal attacks early.*

#### 9. Web application security (`web-security`) — *legacy `lesson-09` (`web-application-security`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 9.1 | **Web trust boundaries and OWASP Top 10** | `web-trust-boundaries` | Concept | Stateless HTTP, why client-side validation is UX rather than security, trust boundaries, and an overview of **OWASP Top 10:2025** (calling out major changes from 2021). |
| 9.2 | **Same-origin policy and CORS** | `same-origin-and-cors` | Concept | Origins (`scheme + host + port`), how the browser's Same-Origin Policy isolates sites, how CORS safely permits cross-origin reads, and credentialed wildcard misconfigurations. |

#### 10. Injection and input handling (`injection`) — *legacy `lesson-10` (`injection-attacks`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 10.1 | **SQL injection and parameterized queries** | `sql-injection` | How-to | OWASP **A05:2025**; root cause (mixing data into SQL syntax); stepped query-parsing diagram; runnable vulnerable vs parameterized Python `sqlite3` Corner Café drink lookup; least-privilege DB accounts. |
| 10.2 | **Command injection and input validation** | `command-injection-and-validation` | How-to | OS command injection (`os.system` / `shell=True` vs argument-list `subprocess.run`), NoSQL/template injection pattern, and the proper role of allow-list input validation as defense in depth. |

#### 11. Browser and server-side web attacks (`browser-and-ssrf-attacks`) — *legacy `lesson-11` (`xss-and-csrf`) + OWASP 2025 gaps*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 11.1 | **Cross-site scripting and CSP** | `cross-site-scripting` | How-to | Stored, reflected, and DOM-based XSS on Corner Café customer reviews; context-aware output encoding (HTML, attribute, JS, URL), auto-escaping frameworks, and Content Security Policy (CSP) headers. |
| 11.2 | **Cross-site request forgery** | `csrf-defense` | How-to | Stepped diagram showing how ambient cookies enable CSRF; anti-CSRF tokens, `SameSite=Lax`/`Strict` cookies, `Origin`/`Sec-Fetch-Site` checks, and why CORS does not replace CSRF protection. |
| 11.3 | **SSRF and fail-safe error handling** | `ssrf-and-fail-safe-errors` | Concept | Covers two major **OWASP Top 10:2025** additions: SSRF (now in A01:2025 — abusing a café menu-image fetcher to reach internal metadata IPs) and **A10:2025 Mishandling of Exceptional Conditions** (failing closed, safe error responses without leaking stack traces). |

#### 12. TLS and public key infrastructure (`tls-and-pki`) — *legacy `lesson-12` (`tls-and-pki`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 12.1 | **TLS 1.3 and HTTPS** | `tls-and-https` | Concept | Why SSL 2/3 and TLS 1.0/1.1 are deprecated; stepped TLS 1.3 handshake diagram (ephemeral key exchange for forward secrecy + certificate auth → AEAD bulk encryption); what HTTPS does and does not protect. |
| 12.2 | **Certificates, PKI and HSTS** | `certificates-and-pki` | How-to | X.509 certificates, Certificate Authority trust chains, inspecting certificate fields and expiry with `openssl` / Node TLS, revocation basics, and `Strict-Transport-Security` (HSTS). |

#### 13. Sessions, tokens and federated identity (`sessions-and-tokens`) — *legacy `lesson-13` (`session-management-and-tokens`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 13.1 | **Server-side sessions and cookie flags** | `sessions-and-cookies` | How-to | High-entropy random session IDs, `HttpOnly`, `Secure`, `SameSite`, `__Host-` cookie prefix, idle/absolute timeouts, and preventing session hijacking and fixation (rotating ID on login). |
| 13.2 | **JSON Web Tokens** | `jwt-security` | Concept | Header, Base64URL payload (readable by anyone!), and signature; pinning allowed algorithms, checking `iss`/`aud`/`exp`, revocation trade-offs, and cookie vs `localStorage` storage risks. |
| 13.3 | **OAuth 2.0 and OpenID Connect** | `oauth-and-oidc` | Concept | Delegated access (OAuth 2.0 + OAuth 2.1 draft practices: Authorization Code + PKCE, exact redirect URIs, no Implicit/ROPC) vs sign-in identity (OIDC ID tokens); stepped flow diagram. |

#### 14. Network defense (`network-defense`) — *legacy `lesson-14` (`network-defense`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 14.1 | **Firewalls and network segmentation** | `firewalls-and-segmentation` | How-to | Stateless vs stateful firewalls, default-deny egress/ingress policies (`ufw` rule example), and segmenting Corner Café's guest Wi-Fi, POS terminals, and web/DB subnets. |
| 14.2 | **IDS, IPS, WAF and VPNs** | `ids-ips-waf-vpn` | Concept | Clean distinctions: IDS (detect/alert) vs IPS (inline block) vs WAF (HTTP inspection); signature vs behavioral detection; VPNs (WireGuard/IPsec/TLS) for encrypted administrative access. |

#### 15. Endpoint and OS hardening (`endpoint-hardening`) — *legacy `lesson-15` (`endpoint-and-os-hardening`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 15.1 | **OS hardening, patching and SSH** | `os-hardening-basics` | How-to | Reducing host attack surface: CIS Benchmarks, timely patching, disabling unused services, dedicated non-root service accounts, and hardened `sshd_config` (keys only, no root login). |
| 15.2 | **Disk encryption and endpoint protection** | `disk-encryption-and-edr` | Concept | Data-at-rest protection (LUKS, BitLocker, FileVault—and why it doesn't stop malware on a running unlocked machine), antivirus vs EDR, application allow-listing, and host firewalls. |

#### 16. Logging, monitoring and detection (`logging-and-detection`) — *legacy `lesson-16` (`logging-and-detection`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 16.1 | **Security logging** | `security-logging` | How-to | OWASP **A09:2025**; what to log (auth events, access denials, admin actions) vs what never to log (passwords, tokens, card numbers); structured JSON logs, UTC/NTP clock sync, centralized tamper-resistant storage. |
| 16.2 | **SIEM and detection engineering** | `siem-and-detection` | Concept | Log ingestion, normalization, and correlation into alerts; mapping detections to MITRE ATT&CK; tuning thresholds and context to beat alert fatigue. |
| 16.3 | **Project: the hardened Corner Café web stack** | `project-cafe-web-hardening` | Project | Track 2 capstone: fix four real flaws in a local Corner Café ordering script/config (parameterized SQLite query, escaped review output + CSP, `HttpOnly`/`Secure`/`SameSite` + HSTS headers, and scrubbed JSON security logs) and verify with an automated test script. |

---

### Track 3: Production Security & Operations (`production-security`, advanced)
*Designing secure architectures upfront, triaging vulnerabilities, managing incidents, securing cloud and CI/CD pipelines, and running a cohesive security program. Chapters 17–23 can be taken in any order; Chapter 24 synthesizes the entire course.*

#### 17. Threat modeling (`threat-modeling`) — *legacy `lesson-17` (`threat-modeling`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 17.1 | **Data-flow diagrams and trust boundaries** | `threat-modeling-dfds` | How-to | Adam Shostack's four questions; modeling Corner Café Online with external entities, processes, data stores, data flows, and explicit trust boundaries. |
| 17.2 | **STRIDE and attack trees** | `stride-and-attack-trees` | How-to | Applying STRIDE across each trust-boundary crossing, mapping attacker paths with a `tree` attack diagram, and translating top threats into prioritized engineering mitigations. |

#### 18. Vulnerability management (`vulnerability-management`) — *legacy `lesson-18` (`vulnerability-management`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 18.1 | **Asset inventory and vulnerability scanning** | `asset-inventory-and-scanning` | Concept | Why inventory is step zero; authenticated vs unauthenticated scanners, agent-based vs network scanning, and managing false positives and false negatives. |
| 18.2 | **Vulnerability prioritization: CVSS, KEV and EPSS** | `vulnerability-prioritization` | How-to | Why CVSS 3.1/4.0 Base score measures severity rather than risk; triaging real Corner Café findings using internet exposure, asset criticality, **CISA KEV**, and **EPSS**; patch vs compensate vs accept. |

#### 19. Authorized security testing (`security-testing`) — *legacy `lesson-19` (`penetration-testing`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 19.1 | **Authorization, scope and test types** | `authorized-security-testing` | Concept | Written authorization, scope, and Rules of Engagement (what separates testing from a crime); vulnerability scans vs penetration tests vs red teams vs bug bounties; black-, grey-, and white-box tests. |
| 19.2 | **Penetration testing workflow and reporting** | `pentest-workflow-and-reporting` | Concept | Engagement phases from scoping to retesting (stepped diagram); why the clear remediation report—not the exploit—is the real deliverable; defensive value of common tools (strictly authorized systems only). |

#### 20. Incident response and forensics (`incident-response`) — *legacy `lesson-20` (`incident-response-and-forensics`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 20.1 | **Incident response lifecycle** | `incident-response-lifecycle` | Concept | **NIST SP 800-61 Rev. 3** (aligned to NIST CSF 2.0) alongside the classic IR phases (prepare, detect/analyze, contain, eradicate, recover, review); stepped walkthrough of a Corner Café credential-compromise incident. |
| 20.2 | **Digital forensics and evidence handling** | `digital-forensics` | Concept | Preserving evidence before rebuilding: order of volatility (RAM and active connections before disk), hashing acquired images, maintaining chain of custody, and running blameless post-incident reviews. |

#### 21. Cloud and container security (`cloud-and-containers`) — *legacy `lesson-21` (`cloud-and-container-security`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 21.1 | **Cloud shared responsibility and misconfigurations** | `cloud-security-basics` | Fix it | Shared responsibility across IaaS/PaaS/SaaS; diagnosing and fixing OWASP A02:2025 cloud misconfigurations (public storage buckets, wildcard IAM policies, exposed admin ports, hardcoded secrets). *Aliases: `shared-responsibility-model`, `cloud-misconfiguration`, `secrets-management`.* |
| 21.2 | **Container isolation and hardening** | `container-security` | How-to | Linux namespaces/cgroups vs a VM's isolated kernel (why plain containers are not hostile-code sandboxes); minimal base images, non-root `USER`, dropped capabilities, read-only rootfs, image scanning, and runtime secrets. *Aliases: `container-isolation`, `container-hardening`.* |
| 21.3 | **Kubernetes security basics** | `kubernetes-security` | Concept | Control plane vs worker nodes, RBAC least privilege, Pod Security Standards, default-deny NetworkPolicies, and external secret management. *Aliases: `kubernetes-basics`.* |

#### 22. DevSecOps and supply chain security (`devsecops`) — *legacy `lesson-22` (`devsecops-and-secure-sdlc`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 22.1 | **Secure SDLC and CI security checks** | `devsecops-and-ci-checks` | How-to | Shifting security left without slowing teams down; what SAST, DAST, SCA, secret scanning, and IaC scanning catch and miss; a realistic GitHub Actions security gate for Corner Café's repo. |
| 22.2 | **Software supply chain security** | `supply-chain-security` | Concept | OWASP **A03:2025**; dependency confusion, typosquatting, and compromised build pipelines; pinned lockfiles, SBOMs (CycloneDX/SPDX), signed artifacts, and SLSA provenance basics. |

#### 23. Governance, risk and compliance (`governance-risk-compliance`) — *legacy `lesson-23` (`governance-risk-and-compliance`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 23.1 | **Security governance and risk management** | `governance-and-risk` | Concept | Policy, standard, procedure, and guideline hierarchy; accountability and ownership; risk registers and the four treatments (mitigate, transfer, avoid, accept). |
| 23.2 | **Compliance frameworks and privacy** | `compliance-and-privacy` | Concept | NIST CSF 2.0, ISO/IEC 27001, SOC 2, **PCI DSS 4.0.1** (handling Corner Café card payments), HIPAA, and GDPR/privacy vs security; why compliance is a floor, not proof of security. |

#### 24. Security program capstone (`security-program`) — *legacy `lesson-24` (`capstone-security-program`)*
| # | Lesson | Slug | Kind | Content |
|---|---|---|---|---|
| 24.1 | **Security programs and metrics** | `security-program-design` | Concept | Organizing every control from Chapters 1–23 around **NIST CSF 2.0** (Govern, Identify, Protect, Detect, Respond, Recover), sequencing fundamentals before exotic tooling, meaningful metrics, and running security as a loop. |
| 24.2 | **Project: the Corner Café Group security program** | `project-cafe-security-program` | Project | Course capstone: build a complete 6-function NIST CSF 2.0 security program, 90-day prioritized roadmap, and KPI dashboard for Corner Café Group. |

### Accounting Check
- **Totals:** Track 1 = **18 lessons** (8 chapters) · Track 2 = **19 lessons** (8 chapters) · Track 3 = **17 lessons** (8 chapters) → **3 tracks, 24 chapters, 54 lessons** (34 Concept, 15 How-to, 2 Fix it, 3 Project).
- **Legacy coverage:** All **24 original live slugs** (`lesson-01`..`lesson-24`) map cleanly in `content/legacy.json` with **0 collisions** against the 54 lesson slugs; the 6 valid cloud/container slugs on `main` are preserved via `aliases` in Chapter 21.

---

## 5. Verification Strategy ("No-Hallucination" Contract)

1. **Primary sources only (refreshed in `prompts/cybersecurity-authoring-prompt.md`):**
   - **OWASP:** Top 10:2025, Cheat Sheet Series (Password Storage, SQL Injection, XSS, CSRF, SSRF, Session Management, Logging, REST/JWT), ASVS, WSTG (`owasp.org`).
   - **NIST:** CSF 2.0, SP 800-63-4 (Jul 2025), SP 800-61 Rev. 3 (Apr 2025), SP 800-207 (Zero Trust), SP 800-190 (Containers), FIPS 197 / 180-4 / 202 (`csrc.nist.gov`).
   - **MITRE / FIRST / CISA:** ATT&CK, CWE, CVE, CVSS v4.0 (`first.org`), CISA KEV (`cisa.gov`).
   - **IETF RFCs:** TLS 1.3 (RFC 8446), TLS 1.0/1.1 deprecation (RFC 8996), HTTP Semantics (RFC 9110), HSTS (RFC 6797), OAuth 2.0 (RFC 6749) + OAuth 2.1 draft (`draft-ietf-oauth-v2-1`), JWT (RFC 7519), PKCE (RFC 7636).
   - **Standards & references:** PCI DSS 4.0.1 (`pcisecuritystandards.org`), CIS Controls/Benchmarks (`cisecurity.org`), MDN Web Security, PortSwigger Web Security Academy, Ross Anderson's *Security Engineering* (3rd ed.).
2. **Local scratch verification harness (never shipped in the repo):**
   - Run every runnable example locally using **Python 3.11** and **Node 24** (`node:crypto`, `node:tls`, `sqlite3`, `html.escape`, `subprocess.run`, `hashlib.scrypt` / `pbkdf2_hmac` / `hmac`, AES-GCM, Ed25519 signing/verification, JWT signing/verification, structured JSON logging, Track 2 hardening project test suite) and verify **exact outputs**.
   - Parse every JSON, YAML, Dockerfile, and Kubernetes manifest snippet mechanically (no syntax errors, no `//` comments in JSON, valid schema keys).
   - Inspect real TLS certificate output using local OpenSSL / Node `tls` rather than fabricating certificate text.
   - Any version- or date-sensitive recommendation states the standard edition explicitly (e.g., *OWASP Top 10:2025*, *NIST SP 800-63-4*) instead of ungrounded "fastest/best" claims.
3. **High-risk facts checklist** (carried forward and updated in `prompts/cybersecurity-authoring-prompt.md`):
   - Encoding ≠ encryption ≠ hashing; SHA-256 is wrong for passwords (use Argon2id/scrypt/bcrypt/PBKDF2); MD5/SHA-1 are broken for collision resistance.
   - Salt (unique per password, stored with hash) ≠ pepper (secret, stored separately).
   - Asymmetric key direction: encrypt with **public**, decrypt with **private**; sign with **private**, verify with **public**.
   - Encryption ≠ integrity (use AEAD such as AES-GCM or ChaCha20-Poly1305).
   - SSL is dead (use TLS 1.2/1.3); HTTPS proves server identity & protects transit, not site trustworthiness or data at rest.
   - AuthN ≠ AuthZ; input validation ≠ output encoding; IDS ≠ IPS ≠ WAF; CVE ≠ CWE ≠ CVSS; CVSS base score ≠ risk; zero-day = unpatched flaw, not "a virus"; containers share the host kernel.
   - OWASP Top 10:2025 numbering accurately distinguished from 2021 where referenced; OAuth 2.1 clearly labeled an Internet-Draft.

---

## 6. Execution Steps (`⏸` = Stop for Your Review)

| Step | What | Deliverable / Gate |
|---|---|---|
| **0** | Create sibling git worktree `cybersecurity-revamp` on branch `revamp/topics` from `main` (`c9053a4`), keeping existing [`cybersecurity/`](file:///d:/Work/Web%20Project/learning-portal/cybersecurity) untouched. Save approved plan to `revamp/PLAN.md` and full audit to `revamp/DIAGNOSIS.md`. | Clean isolated worktree |
| **1 ⏸** | Create `revamp/OUTLINE.md`, `content/topics.json`, complete 24-entry `content/legacy.json`, refreshed `prompts/cybersecurity-authoring-prompt.md` (guided contract + 2025–2026 standards checklist), and updated `course.json` (`format: "guided"`, `tracks`, 4 `kinds`, fixed `home` keys, `codeLanguages: ["bash", "python", "javascript", "sql", "http", "json", "yaml", "docker"]`, keeping `id: "cybersecurity"`). Remove the 52 broken stub files and stale `public/` folder in the worktree. | **You approve the outline & config** |
| **2 ⏸** | Set up the local Python 3.11 + Node 24 scratch verification harness. Write **2 pilot lessons** (plus their glossary entries and sample quiz questions): **1.1 *Cybersecurity and the CIA triad*** (Track 1 beginner concept, readability & tone check) and **10.1 *SQL injection and parameterized queries*** (Track 2 how-to with verified Python `sqlite3` code, stepped parsing diagram, file tabs, and `You might think / Actually`). Start preview server (`npm run dev -- ../cybersecurity-revamp`). | **You approve tone, depth, diagrams, and verification style** |
| **3** | Write **Track 1** (Chapters 1–8, 18 lessons) + balanced quiz questions (≥ 8/chapter) + `content/glossary.json` entries; verify Track 1 readability (0 long-sentence advisories) and run `validate-course.mjs`; commit per chapter (`Write chapter <n>: <title>`). | Track 1 complete (18 lessons) |
| **4 ⏸** | Mid-course check-in after Track 1 (including Project 8.3 and readability check). Log any adjustments in `revamp/FEEDBACK.md`. | **Feedback applied before Track 2** |
| **5** | Write **Track 2** (Chapters 9–16, 19 lessons) and **Track 3** (Chapters 17–24, 17 lessons), verifying every runnable snippet & config in the scratch harness; commit per chapter. | All 54 lessons written |
| **6** | Finalize balanced `quiz/questions.json` (~200–220 questions, evenly distributed across `a`/`b`/`c`/`d`, all 5 question types, zero raw backticks), complete `content/glossary.json`, polish `course.json` home copy, and rewrite `README.md`. Run `npm run validate -- ../cybersecurity-revamp --strict` + full self-audit pass (mirroring Angular's audit report). | `validate --strict` passes with 0 errors, 0 warnings, clean writing notes |
| **7 ⏸** | Full build & browser verification: `course-shell` build, home page ("Start with lesson 1.1"), path navigation across tracks, `Before you start`, quiz flow, 375 px mobile layout (light & dark), spot-check legacy `lesson-01`..`lesson-24` redirects + Chapter 21 `aliases` redirects. | **Ready to publish** |
| **8 ⏸** | Publish only on your approval: merge/push to `origin/main` (triggering `deploy.yml` on GitHub Pages — note: verify GitHub Pages source & default branch if `origin/HEAD` still points to `claude/cybersecurity-learning-portal-miwu26`), verify live URL (`https://learn-with-will.github.io/cybersecurity/`), output ready-to-paste portal card snippet, and remove scratch folder. | Live |

No changes to [`course-shell/`](file:///d:/Work/Web%20Project/learning-portal/course-shell) are expected: guided tracks, 4 kinds, `Key idea`, `You might think / Actually`, file-tabbed code blocks, `@steps` diagrams, `glossary.json`, `legacy.json`, and `aliases` redirects are all already live on shell `main`.

---

## 7. Decisions for You Before We Start

1. **Outline size (24 chapters / 54 lessons):** Keeping 24 chapters preserves a clean 1-to-1 alignment with the original 24-lesson curriculum while splitting each dense topic into 2–3 readable guided lessons plus 3 projects. Does 24 chapters / 54 lessons feel right, or would you prefer consolidating into fewer chapters (~18–20 chapters / ~45 lessons, e.g., folding *Cybersecurity fundamentals* + *Threat landscape*, *Authentication* + *Authorization*, or *Threat modeling* + *Vulnerability management*)?
2. **Running example:** Use **Corner Café** (growing into **Corner Café Group** in Track 3, matching Angular, TypeScript, Web Performance, and Claude), or would you prefer a dedicated security-focused company (such as *NorthBank Digital* from the original Lesson 24)?
3. **Brand color:** [`course.json`](file:///d:/Work/Web%20Project/learning-portal/cybersecurity/course.json) currently uses **`#0891b2`** (deep cyan-600, strong white-text contrast), while the old portal card used `#22C55E` (bright green). Keep `#0891b2` cyan, or switch to a deep security green (e.g., `#15803d`)?
4. **Track 3 order:** Make Chapters 17–23 "pick as you need" with Chapter 24 (*Security program capstone*) at the end, like Angular's *Professional* track?
5. **Worktree & git branch:** Start in a sibling worktree `cybersecurity-revamp` on branch `revamp/topics` (matching `angular-pilot`, `claude-revamp`, `system-design-revamp`, `typescript-revamp`, `web-performance-revamp`), leaving `cybersecurity/` untouched until publish?
