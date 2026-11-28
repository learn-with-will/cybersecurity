---
slug: symmetric-and-asymmetric-crypto
title: "Symmetric and asymmetric encryption"
topic: cryptography
kind: concept
summary: "How symmetric shared keys and asymmetric public/private key pairs work, how hybrid encryption combines them, and why you never roll your own crypto."
goal: "Compare symmetric and asymmetric encryption, get the public/private key direction right, and explain why hybrid encryption is used."
requires: [encoding-encryption-hashing]
tags: [cryptography, symmetric, asymmetric, aes, rsa]
related: [encoding-encryption-hashing, signatures-and-aead, tls-and-https]
---
## Why you need it

> **Key idea:** Encryption needs a **key**, and how two strangers share that key is the central puzzle of cryptography.

Suppose Corner Café wants to send an encrypted sales report to its accountant across the internet. If both sides lock and unlock the file with the same secret key, how do they agree on that key without someone on the network stealing it first?

Modern cryptography solves this with two complementary tools: **symmetric** encryption and **asymmetric** encryption.

## Symmetric encryption: one shared key

> **Key idea:** **Symmetric encryption** uses the **same secret key** to encrypt and decrypt, making it very fast for large data.

> **Symmetric encryption:** encryption where the sender and receiver share one identical secret key.

Think of a padlock on Corner Café's storage closet. Both the owner and the manager hold identical copies of the same key.

- **Strength:** extremely fast, even for gigabytes of backups or video streams.
- **Standard algorithm:** **AES** (Advanced Encryption Standard, NIST FIPS 197, typically 128-bit or 256-bit keys) and **ChaCha20**.
- **Limitation:** the **key-distribution problem**. How do you safely get that shared key to a stranger across the public internet?

## Asymmetric encryption: a public/private key pair

> **Key idea:** **Asymmetric encryption** uses a linked **public key** and **private key** so anyone can lock a message that only the owner can open.

> **Asymmetric encryption (public-key cryptography):** encryption using a mathematically linked key pair—a **public key** you share freely and a **private key** you keep strictly secret.

Think of a locked mailbox outside Corner Café:

- Anyone can drop a letter through the slot (**public key**).
- Only the owner with the mailbox key can open it and read the letters (**private key**).

Get the direction crystal clear:

- To keep a message **confidential**, the sender encrypts with the recipient's **public key**.
- Only the recipient can decrypt it using their matching **private key**.

Common asymmetric families include **RSA** and **elliptic-curve cryptography (ECC)** such as X25519. Asymmetric math is much slower than AES, so it is rarely used to encrypt big files directly.

## Hybrid encryption: the best of both

> **Key idea:** Real systems like HTTPS use **asymmetric crypto** to agree on a session key, then **symmetric crypto** to encrypt the data.

Step through how Corner Café's browser and server combine both:

```flow
@steps
asym: Asymmetric step | agrees on a shared key @blue
symkey: Temporary session key | unique to this connection @primary
bulk: Symmetric encryption | AES-GCM encrypts all traffic @green
asym -> symkey: Establishes secret
= Using public-key math, both sides safely agree on a fresh shared key.
symkey -> bulk: Locks the stream
= Fast symmetric encryption protects every web request and response.
```

You get the convenience of public keys **and** the speed of symmetric encryption. Chapter 12 shows how TLS 1.3 runs this exact pattern in one round trip.

> **You might think:** writing your own custom encryption formula is safer because nobody knows how it works.
>
> **Actually:** custom crypto almost always hides subtle math or timing bugs that attackers break quickly. Follow the golden rule: **never roll your own crypto**—use vetted, maintained standard libraries.

## Common mistakes

- **Mixing up which key encrypts.** For confidentiality, always encrypt with the recipient's **public** key and decrypt with the **private** key.
- **Reusing one symmetric key forever with poor randomness.** Keys and nonces must come from a cryptographically secure random generator, never predictable numbers.
- **Encrypting huge files directly with RSA.** Asymmetric algorithms are slow and have tiny message-size limits; use hybrid encryption instead.

## Recap

- **Symmetric encryption** (such as AES) uses one shared key and is fast for bulk data.
- **Asymmetric encryption** (such as RSA or ECC) uses a public/private key pair to solve key exchange across untrusted networks.
- For secrecy, encrypt with the **public key** and decrypt with the **private key**.
- **Hybrid encryption** combines both, and the golden rule is always to use vetted standard libraries rather than inventing your own crypto.

**You now know how symmetric and asymmetric keys protect confidentiality.** Next, lesson 5.3 explains why encryption alone does not prove integrity—and how **digital signatures** and **AEAD** close that gap.
