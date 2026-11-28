# Cybersecurity Learn

The content of the Cybersecurity course at <https://learn-with-will.github.io/cybersecurity/>: **54 guided lessons** across **3 tracks and 24 chapters** (updated for **OWASP Top 10:2025**, **NIST CSF 2.0**, **NIST SP 800-63-4**, **NIST SP 800-61 Rev. 3**, **CVSS v4.0**, and **PCI DSS 4.0.1**), plus a balanced bank of **192 quiz questions** and a plain-English glossary.

This repository holds **content only**. The site itself (lesson reader, guided roadmap, quizzes, progress tracking, and optional sign-in) is the shared [course shell](https://github.com/learn-with-will/course-shell).

```text
course.json              name, tracks, lesson kinds, brand colours, home page copy, code languages
content/topics.json      the 24 chapters in roadmap order across 3 tracks
content/lessons/*.md     one guided lesson per file (concept, task, build, troubleshoot)
content/glossary.json    plain-English definitions for security terms
content/legacy.json      redirects from the original 24 React-era lesson URLs
quiz/questions.json      the 192-question bank (8 per chapter, all 5 question types)
prompts/                 guided authoring contract, sources, and high-risk facts checklist
revamp/                  diagnosis, outline, and revamp plan
```

## Tracks

1. **Foundations** (Chapters 1–8, 18 lessons) — CIA triad, risk vocabulary, threat landscape, security design principles, zero trust, TCP/IP & DNS, cryptography, authentication & password storage, access control & IDOR, malware & social engineering, and the *Corner Café security baseline* project.
2. **Hands-on defense** (Chapters 9–16, 19 lessons) — Web trust boundaries & OWASP Top 10:2025, CORS, SQL & command injection, XSS & CSP, CSRF, SSRF & fail-safe error handling, TLS 1.3 & PKI/HSTS, sessions, JWTs, OAuth 2.0/OIDC, firewalls & segmentation, IDS/IPS/WAF/VPN, OS hardening & disk encryption/EDR, structured security logging & SIEM, and the *hardened Corner Café web stack* project.
3. **Production security & operations** (Chapters 17–24, 17 lessons) — Threat modeling (DFDs, STRIDE, attack trees), vulnerability management (CVSS 4.0, CISA KEV, EPSS), authorized penetration testing, incident response (NIST SP 800-61r3) & digital forensics, cloud, container & Kubernetes security, DevSecOps & software supply chain security, GRC & privacy, and the *Corner Café Group NIST CSF 2.0 security program* capstone.

## Working on the course

Clone the shell next to this folder, then run its commands with this folder as the argument (Node 22.18+ required):

```bash
git clone https://github.com/learn-with-will/course-shell.git ../course-shell
cd ../course-shell
npm ci
npm run dev -- ../cybersecurity                 # live preview at http://localhost:4200
npm run validate -- ../cybersecurity --strict   # the release check run by CI
npm run build -- ../cybersecurity               # production build
```

## Deployment

Pushing to `main` triggers `.github/workflows/deploy.yml`, which calls the shell's reusable workflow: it validates the course in strict mode, builds it with the latest `course-shell`, and publishes it to GitHub Pages.
