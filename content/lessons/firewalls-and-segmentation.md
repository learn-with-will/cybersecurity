---
slug: firewalls-and-segmentation
title: "Firewalls and network segmentation"
topic: network-defense
kind: task
summary: "How stateful firewalls filter traffic by default-deny rules, and how network segmentation isolates Corner Café's guest Wi-Fi, POS, and servers."
goal: "Write a default-deny host firewall policy and design basic network segmentation separating untrusted and sensitive zones."
requires: [tcp-ip-and-ports, zero-trust]
tags: [network-security, firewalls, segmentation, vlan]
related: [ids-ips-waf-vpn, os-hardening-basics]
---
## Why you need it

> **Key idea:** A flat network lets one compromised laptop reach **every** device in the building; **firewalls and segmentation** build bulkheads that contain damage.

At Corner Café, customers connect phones to free shop Wi-Fi, the counter runs a payment terminal, and the back office runs a web/order server. If all three sit on one flat network, a stranger sipping espresso on guest Wi-Fi can scan the POS terminal and back-office server directly.

## Firewall types

> **Key idea:** Modern **stateful firewalls** track active connections and drop every unsolicited packet by default.

> **Firewall:** a network or host control that inspects packets or connections and allows or blocks them based on security rules.

| Firewall type | How it decides | Best use |
|---|---|---|
| **Packet-filtering (stateless)** | Checks each packet's IP, port, and protocol independently | High-speed router ACLs |
| **Stateful firewall** | Tracks active connection state; allows return traffic for approved outbound connections, blocks unsolicited inbound traffic | Host firewalls (`ufw`, `nftables`) and network edge firewalls |
| **Next-Gen Firewall (NGFW)** | Adds application-layer inspection and threat intelligence on top of stateful rules | Enterprise network perimeters |

Always configure firewalls with **default-deny inbound** (fail-safe defaults, lesson 3.1): block everything first, then explicitly allow only the ports your host must serve.

## Network segmentation and DMZs

> **Key idea:** **Segmentation** splits one network into isolated zones (VLANs or cloud subnets) so an intruder in one zone cannot reach another.

> **Network segmentation:** dividing a network into separate logical or physical zones with firewall policies controlling what may cross between them.

```flow
@steps
guest: Guest Wi-Fi VLAN | internet only @amber
pos: POS & Card VLAN | isolated payment zone @primary
app: Web / App Subnet | public 443 only @blue
db: Private DB Subnet | no public IP @green
app -> db: Port 5432 only
= Only the app server can talk to the database; guest Wi-Fi and POS cannot reach it at all.
```

- **Guest Wi-Fi VLAN:** allowed out to the internet only; **zero** routing to POS, office laptops, or servers.
- **POS VLAN:** locked down to payment-processor endpoints only (also vital for PCI DSS 4.0.1 scoping, lesson 23.2).
- **Public web tier (DMZ / public subnet) vs. private database subnet:** only port `443` (and port `80` redirect) faces the internet; the database lives in a private subnet reachable only from the app server.

## Try it: default-deny host firewall with `ufw`

On Corner Café's Linux web server, configure a strict default-deny inbound policy with `ufw` (Uncomplicated Firewall). Always allow your own admin SSH IP **before** enabling the firewall so you do not lock yourself out:

```bash
# scripts/firewall-setup.sh
# 1. Default deny inbound; allow outbound
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 2. Allow SSH ONLY from the owner's static admin VPN IP
sudo ufw allow from 198.51.100.25 to any port 22 proto tcp

# 3. Allow public HTTPS (and HTTP solely to redirect to HTTPS)
sudo ufw allow 443/tcp
sudo ufw allow 80/tcp

# 4. Enable and inspect numbered rules
sudo ufw enable
sudo ufw status numbered
```

Notice what is **not** allowed: PostgreSQL (`5432`), Redis (`6379`), and internal admin panels are blocked automatically by the default-deny rule.

> **You might think:** a strong perimeter firewall protects you from SQL injection or XSS on port 443.
>
> **Actually:** a stateful network firewall **must** allow port 443 through so customers can load Corner Café's site. It cannot see inside encrypted HTTPS payloads to judge whether an HTTP request contains SQL injection—application defenses are still essential.

## Common mistakes

- **Leaving `allow 22/tcp` open to `0.0.0.0/0` (the entire world).** Restrict SSH to a VPN or specific admin IPs, and disable password logins (lesson 15.1).
- **Putting guest Wi-Fi on the same subnet as POS terminals.** One click on guest Wi-Fi should never be able to ping internal shop hardware.
- **Forgetting outbound (egress) restrictions on sensitive servers.** Limiting egress from database and payment servers slows down malware command-and-control and data exfiltration.

## Recap

- **Stateful firewalls** track connections and enforce **default-deny** rules so only explicitly needed ports are reachable.
- **Network segmentation** isolates guest Wi-Fi, POS terminals, public web servers, and private databases to shrink blast radius.
- Network firewalls stop unauthorized port access, but they do not replace application-level defenses on allowed web ports.

**You can now lock down ports and segment a network.** Next, lesson 14.2 distinguishes the four other network defense controls people constantly confuse: **IDS, IPS, WAF, and VPNs**.
