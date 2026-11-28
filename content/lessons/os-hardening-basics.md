---
slug: os-hardening-basics
title: "OS hardening, patching and SSH"
topic: endpoint-hardening
kind: task
summary: "How to harden a server or workstation by patching promptly, applying CIS Benchmarks, removing unused services, and locking down SSH."
goal: "Apply core OS hardening practices—patching, service reduction, least-privilege accounts, and key-only SSH configuration."
requires: [firewalls-and-segmentation]
tags: [hardening, patching, ssh, cis-benchmarks, endpoints]
related: [disk-encryption-and-edr, firewalls-and-segmentation, container-security]
---
## Why you need it

> **Key idea:** Out of the box, operating systems are tuned for **convenience**, not **security**—**hardening** strips away every unnecessary risk.

When Corner Café spins up a fresh Linux server to run its ordering API, the default image may allow SSH password logins, leave extra packages installed, and run services as overly privileged accounts. **OS hardening** closes those gaps before the server touches production traffic.

> **Hardening:** systematically reducing a device or operating system's attack surface by removing unneeded software, enforcing secure configuration baselines, applying patches, and restricting privileges.

## Four pillars of host hardening

1. **Timely patching:** automated security updates for the OS kernel, system libraries (like OpenSSL), and installed packages close known CVEs before automated scanners exploit them.
2. **Configuration baselines (CIS Benchmarks):** instead of guessing which 200 settings matter, follow vetted checklists like the **CIS Benchmarks** (Center for Internet Security) or NIST SP 800-123 (*Guide to General Server Security*).
3. **Minimal attack surface:** remove unused packages, disable unnecessary daemons, and verify which ports are actually listening (`ss -tulnp` on Linux).
4. **Least-privilege accounts:** run Corner Café's ordering app as a dedicated non-root user (`cafe-app` with `/usr/sbin/nologin`), never as `root`, and grant admin tasks via audited `sudo` instead of direct root login.

## Try it: hardening SSH and auditing listening services

**Step 1. Lock down OpenSSH in a drop-in config file** (`/etc/ssh/sshd_config.d/99-hardening.conf`). Always test your SSH key login in a **second terminal** before closing your current session:

```text
# /etc/ssh/sshd_config.d/99-hardening.conf
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AllowUsers cafe-admin
```

- `PermitRootLogin no` blocks direct logins as `root`.
- `PasswordAuthentication no` disables password brute-forcing completely—only cryptographic SSH keys (such as `ed25519`) work.
- `AllowUsers cafe-admin` allow-lists exactly who may open a shell.

**Step 2. Validate syntax and audit listening ports on your own server:**

```bash
# scripts/host-audit.sh
# Validate sshd config before reloading
sudo sshd -t && sudo systemctl reload ssh

# List every TCP/UDP socket currently listening on the host
ss -tulnp
```

Check the `ss -tulnp` output: if you see a database listening on `0.0.0.0:5432` (all interfaces) instead of `127.0.0.1:5432` (localhost only) or a private subnet IP, tighten its bind address immediately.

> **You might think:** disabling root SSH login breaks administrative work.
>
> **Actually:** admins sign in with their own named account and SSH key, then run `sudo` for specific privileged commands—giving you **individual accountability** in audit logs instead of anonymous `root` actions.

## Common mistakes

- **Running web apps as `root` (or Administrator).** If an attacker finds one command-injection or file-write bug, running as `root` hands them total control of the host immediately.
- **Applying `PasswordAuthentication no` without testing your SSH key first.** Always verify key login in a separate terminal before closing your active session.
- **Treating hardening as a one-time setup checklist.** Configuration drifts over time; re-check baselines and automate security updates continuously.

## Recap

- **OS hardening** combines prompt patching, **CIS Benchmarks**, removing unneeded services/ports, and running apps as non-root accounts.
- Lock down SSH with key-only authentication (`PasswordAuthentication no`), `PermitRootLogin no`, and `AllowUsers`.
- Audit listening ports (`ss -tulnp`) to confirm private services are not bound to `0.0.0.0`.

**You can now harden a host's configuration and remote access.** Next, lesson 15.2 covers protecting data at rest with **full-disk encryption** and catching threats on devices with **antivirus and EDR**.
