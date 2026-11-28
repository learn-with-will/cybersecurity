---
slug: tcp-ip-and-ports
title: "TCP/IP, addresses and ports"
topic: networking-for-security
kind: concept
summary: "How data moves across networks in layers, what IP addresses, MAC addresses, and ports do, and why unencrypted traffic is exposed."
goal: "Explain TCP/IP layers, IP vs MAC addresses, ports, and TCP vs UDP, and identify why plaintext traffic on the wire is risky."
requires: [zero-trust]
tags: [networking, tcp-ip, ports, packets]
related: [dns-and-request-flow, firewalls-and-segmentation]
---
## Why you need it

> **Key idea:** Nearly every cyberattack crosses a **network**, so you must know how data travels from one machine to another.

When a customer orders a latte on `cornercafe.example`, their phone sends tiny chunks of data through Wi-Fi, routers, and cables until they reach Corner Café's server.

Without a basic mental map of addresses and ports, firewalls, TLS, and network attacks feel like magic. With that map, they become straightforward.

## The TCP/IP layers

> **Key idea:** Network traffic is wrapped in **four layers**, like putting a letter inside nested envelopes.

> **Packet:** a small, structured chunk of data sent across a network, carrying both delivery headers and your actual payload.

Computers follow the **TCP/IP model**, which splits networking into four practical layers:

| Layer | Job | Everyday examples |
|---|---|---|
| **4. Application** | The message your app understands | HTTP/HTTPS (web), DNS (names), SSH (remote login) |
| **3. Transport** | Picks the right app on the machine and manages delivery | **TCP** (reliable), **UDP** (fast, no retry) |
| **2. Internet** | Routes packets across networks to the right machine | **IP** (IPv4 like `198.51.100.10`, IPv6) |
| **1. Network Access** | Moves bits across the local cable or Wi-Fi hop | Ethernet, Wi-Fi, **MAC addresses** |

Each layer wraps the layer above it with its own header. At the destination, the receiving computer unwraps the layers in reverse order.

## IP addresses vs. MAC addresses

> **Key idea:** A **MAC address** works on one local link; an **IP address** routes across the whole internet.

> **IP address:** a logical address assigned to a device on a network so routers know where to send packets.

> **MAC address:** a hardware address burned into a network card, used to deliver frames on the same local Wi-Fi or Ethernet network.

Think of sending a package across the country:

- The **IP address** is the final street address on the box. It stays the same from start to finish.
- The **MAC address** is the next delivery truck on the local hop. It changes at every router along the route.

Note that private IP addresses (such as `192.168.x.x` or `10.x.x.x`) are used inside home and café networks, while public IP addresses route across the open internet.

## Ports and services

> **Key idea:** An **IP address** finds the right computer; a **port number** finds the right program on that computer.

> **Port:** a numbered door (0 to 65535) on a computer that directs incoming network traffic to a specific listening program.

One Corner Café server might run a web server and an admin login service at the same time. Ports keep their traffic separate:

| Port | Common service | Security note |
|---|---|---|
| **22** | SSH (remote terminal) | Never leave open to the world with weak passwords |
| **53** | DNS (name lookup) | Runs over UDP (and TCP for larger replies) |
| **80** | HTTP (unencrypted web) | Redirect to HTTPS; never send passwords here |
| **443** | HTTPS (encrypted web) | Standard encrypted port for Corner Café's site |
| **3306 / 5432** | MySQL / PostgreSQL | Keep private—never expose directly to the internet |

Every open port is part of your **attack surface**. If Corner Café's server is not running a database for public users, port 5432 should never be reachable from the internet.

## TCP vs. UDP

> **Key idea:** **TCP** guarantees ordered delivery with a handshake; **UDP** sends packets fast without checking if they arrived.

- **TCP (Transmission Control Protocol):** starts with a **three-way handshake** (`SYN` → `SYN-ACK` → `ACK`), numbers every packet, and resends lost ones. Web pages, SSH, and email use TCP because missing bytes would break the data.
- **UDP (User Datagram Protocol):** skips the handshake and sends packets straight away. DNS lookups, live video calls, and online games use UDP because low delay matters more than re-sending an old frame.

> **You might think:** using a non-standard port (like moving SSH from port 22 to port 2222) hides a service from attackers.
>
> **Actually:** port scanners check all 65,535 ports in seconds. Changing a port reduces automated noise, but it is **never** a replacement for strong authentication and firewall rules.

## The security lesson of the wire

> **Key idea:** Anything sent **unencrypted** across a network can be **read or altered** by anyone along the path.

Your packets pass through Wi-Fi access points, routers, and internet providers before reaching the server. On plain HTTP (port 80), anyone sitting on the same café Wi-Fi or an intermediate router can read usernames, passwords, and session cookies in plain text. That is why encryption in transit (TLS, Chapter 12) is mandatory for modern apps.

## Common mistakes

- **Exposing database or admin ports to the public internet.** Databases belong on a private network behind the application server, not on a public IP.
- **Confusing IP and MAC addresses.** MAC addresses only matter on the local link; routers forward internet traffic using IP addresses.
- **Assuming local Wi-Fi traffic is private.** Without encryption (like HTTPS), traffic on shared Wi-Fi can be sniffed or modified.

## Recap

- The **TCP/IP model** organizes network communication into four layers: Application, Transport, Internet, and Network Access.
- **IP addresses** route packets across networks, **MAC addresses** deliver frames on a local link, and **ports** direct traffic to specific programs.
- **TCP** provides reliable, ordered delivery via a handshake; **UDP** trades reliability for speed.
- Unencrypted traffic on the wire can be read or tampered with—always close unused ports and encrypt sensitive traffic.

**You now know how packets reach a server and port.** Next, lesson 4.2 traces DNS and a full web request from start to finish, showing where attackers try to interfere.
