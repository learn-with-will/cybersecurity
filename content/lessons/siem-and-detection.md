---
slug: siem-and-detection
title: "SIEM and detection engineering"
topic: logging-and-detection
kind: concept
summary: "How a SIEM collects and correlates logs into alerts, how detection rules map to MITRE ATT&CK, and how defenders fight alert fatigue."
goal: "Explain how a SIEM correlates events, distinguish true/false positives and negatives, and design high-signal detections."
requires: [security-logging, threat-frameworks]
tags: [siem, detection, monitoring, mitre-attack]
related: [security-logging, incident-response-lifecycle, project-cafe-web-hardening]
---
## Why you need it

> **Key idea:** Collecting logs that **nobody monitors** is like installing security cameras with the screens turned off.

Corner Café now collects structured logs from its web API, Linux SSH daemon, firewall, and cloud storage. That produces thousands of lines a day—no human can read them one by one. Defenders use a **SIEM** and focused **detection rules** to surface real attacks automatically.

> **SIEM (Security Information and Event Management):** a central platform that ingests logs from many sources, normalizes them into a shared format, correlates related events, and triggers alerts.

## From raw logs to an actionable alert

Step through how a SIEM spots a credential-stuffing attack followed by a successful login:

```flow
@steps
sources: Web API + SSH + Cloud | raw JSON logs @blue
ingest: Normalize & index | shared fields (user, src_ip) @primary
correlate: Correlation rule | 20 failures then 1 success @amber
alert: High-priority alert | mapped to MITRE ATT&CK @red
sources -> ingest: Ships in real time
= Logs from multiple systems arrive with synchronized UTC timestamps.
ingest -> correlate: Links across events
= One failed login is normal; 20 failures from one IP followed by a success is suspicious.
correlate -> alert: Pages responder
= Alert includes user, source IP, and ATT&CK technique T1110 (Brute Force).
```

Notice the power of **correlation**: a single failed login happens to everyone, and a single successful login is normal. Seeing 20 rapid failures followed by 1 success from the same unusual IP is a strong signal of compromise.

## Signal quality and alert fatigue

> **Key idea:** Too many noisy alerts cause **alert fatigue**, making responders ignore the one real breach buried in the inbox.

Every detection rule has four possible outcomes:

| | Real attack happened | Normal activity (no attack) |
|---|---|---|
| **Alert fired** | **True positive** (good catch) | **False positive** (noisy distraction) |
| **No alert** | **False negative** (missed breach) | **True negative** (quietly normal) |

If Corner Café triggers an alert on *every* single failed password, the owner gets 80 emails a week and sets up an email filter to archive them—guaranteeing a **false negative** when a real attacker breaks in.

Good **detection engineering** fights alert fatigue by:

- **Mapping detections to MITRE ATT&CK:** check whether you can actually spot the techniques that matter most to your stack (e.g., *Valid Accounts*, *Brute Force*, *Cloud Storage Modification*).
- **Adding context and thresholds:** alert on *impossible travel*, *new admin role assigned*, *MFA disabled*, or *10+ failed logins followed by success* rather than single typos.
- **Attaching a response playbook:** every alert should say *what happened* and *what the responder should check first*.

> **You might think:** turning on every built-in SIEM rule gives you the best security.
>
> **Actually:** un-tuned default rules drown small teams in false positives. Ten high-signal, well-tested alerts that someone actually investigates beat 500 ignored alerts every time.

## Common mistakes

- **Alerting on noisy single events without thresholds or context.** Start with high-confidence events (MFA disabled, new owner role, bucket made public, brute-force burst).
- **Never testing whether detections actually fire.** Periodically run safe, authorized test triggers (like a test failed-login burst on staging) to verify the pipeline still works.
- **Skipping log normalization.** If one service logs `ip_addr` and another logs `clientIp`, correlation rules silently miss half your stack.

## Recap

- A **SIEM** centralizes, normalizes, and correlates logs across systems to surface multi-step attacks.
- Map detection rules to **MITRE ATT&CK** techniques relevant to your real attack surface.
- Tune out **false positives** to avoid **alert fatigue**, focusing on high-signal alerts paired with clear next steps.

**You have finished all the core concepts of Track 2.** Next, lesson 16.3 puts Chapters 9–16 together in your Track 2 project: **hardening the Corner Café web stack**.
