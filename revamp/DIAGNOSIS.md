# Diagnosis of the Legacy Cybersecurity Course

Measured on 2026-11-28 against both branches of `learn-with-will/cybersecurity`:
- **Original live React-era branch:** `claude/cybersecurity-learning-portal-miwu26` (commit `02d736a`)
- **Current `main` branch:** commit `c9053a4` (partial, broken `bites` migration)

## Metrics

| Metric | Original Live Branch (`02d736a`) | Current `main` Branch (`c9053a4`) |
|---|---|---|
| Format | Standalone React 19 app (24 mega-lessons) | Partial `bites` migration on `course-shell` |
| Lesson files | 24 lessons (~1,756–2,161 words each, ~47.9k words) | 52 `.md` files (59–220 words each); 40 inside ignored subdirectories |
| Missing original lessons | 0 / 24 | **12 / 24 (`lesson-07` through `lesson-18`) completely missing** |
| Validation (`validate-course.mjs`) | N/A (pre-shell) | **FAILED: 120 errors, 26 warnings** |
| Quiz bank | 144 questions across 24 JSON files | 5 questions across 2 of 15 topics |
| Single-choice answer bias | **48 / 48 (`100%`) are `"a"`** | **2 / 2 (`100%`) are `"a"`** |
| Glossary (`content/glossary.json`) | Missing | Missing |
| Interactive `@steps` diagrams | 0 (ASCII `text` blocks only) | 0 |
| Guided callouts (`Key idea`, `You might think`) | 0 | 0 |
| `content/legacy.json` entries | N/A | 1 / 24 (`lesson-23` only) |

## Root Problems

1. **Incomplete `main` branch cannot validate or ship.** Only 10 of 24 original lessons were partially split into 59–220 word stubs; 40 files were nested in subdirectories invisible to `course-shell`; 16 files lack valid YAML front-matter or slugs; scratch files (`bite-plan-23.md`, `05-quiz.md`) and stale `public/content/course-manifest.json` were committed.
2. **Invalid `course.json`.** Uses non-schema `home` keys (`search`, `slug`, `code`, `quiz`), a C-style `/* ... */` comment inside a bash block, and omits `python`, `javascript`, `http`, and `json` from `codeLanguages`.
3. **100% single-choice quiz bias.** Every single-choice question in both the original 24 quizzes (48/48) and `main` (2/2) has `"answer": "a"`. Because `course-shell` displays options in JSON order without shuffling, pressing `1` + `Enter` scores 100% without reading.
4. **Outdated security standards.** The original 24 lessons cite **OWASP Top 10 (2021)** (superseded by **OWASP Top 10:2025**, which merges SSRF into A01, moves Misconfiguration to A02, adds A03 Software Supply Chain Failures, moves Injection to A05, and adds A10 Mishandling of Exceptional Conditions), **NIST SP 800-63-3** (superseded by **SP 800-63-4**, July 2025), and **NIST SP 800-61 Rev. 2** (superseded by **SP 800-61 Rev. 3**, April 2025, aligned with NIST CSF 2.0), and predate **CVSS v4.0** and **PCI DSS 4.0.1** full enforcement.
5. **Rigid template & disconnected examples.** The original 14-section H1 template repeats ideas across Summary, Flash Cards, and Exercises while switching between unrelated toy examples (`users`, `reports-bucket`, `NorthBank Digital` only in Lesson 24).
6. **Stale documentation.** `README.md` and `prompts/cybersecurity-authoring-prompt.md` still describe the deleted React 19 shell and `public/quizzes/lesson-NN.json`.
