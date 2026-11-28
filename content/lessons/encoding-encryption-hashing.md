---
slug: encoding-encryption-hashing
title: "Encoding, encryption and hashing"
topic: cryptography
kind: concept
summary: "The three data transformations beginners confuse most—encoding, encryption, and hashing—shown side by side with real Python output."
goal: "Distinguish encoding, encryption, and cryptographic hashing, and choose the right one for a given security goal."
requires: [dns-and-request-flow]
tags: [cryptography, encoding, encryption, hashing]
related: [symmetric-and-asymmetric-crypto, password-storage]
---
## Why you need it

> **Key idea:** **Encoding**, **encryption**, and **hashing** solve three completely different problems.

People constantly say "we encrypted the Wi-Fi password with Base64" or "let's decrypt the SHA-256 hash." Both statements are wrong. Mixing these three up leads to broken security—like hiding secrets in Base64 where anyone can read them in one second.

## Three different jobs

> **Key idea:** **Encoding** changes format with no secret, **encryption** hides data with a key, and **hashing** creates a one-way fingerprint.

> **Encoding:** converting data into another format so systems can store or transmit it safely, with **no secret key** and **no confidentiality**.

> **Encryption:** scrambling readable data (**plaintext**) into unreadable data (**ciphertext**) using a **secret key**, so only someone with the right key can reverse it.

> **Cryptographic hash:** a one-way mathematical function that turns any input into a fixed-length fingerprint (**digest**). You cannot reverse a hash to get the original data back.

Compare all three side by side:

| Method | Reversible? | Needs a key? | Main purpose | Examples |
|---|---|---|---|---|
| **Encoding** | Yes, by anyone | No | Safe formatting and transport | Base64, URL encoding, UTF-8 |
| **Encryption** | Yes, with the key | Yes | Confidentiality (keeping secrets) | AES-GCM, ChaCha20-Poly1305 |
| **Hashing** | No (one-way) | No | Integrity checks and fingerprints | SHA-256, SHA-3 |

## Seeing encoding and hashing in action

> **Key idea:** Anyone can decode **Base64**, while changing one character completely changes a **SHA-256** hash.

Look at real Python 3.11 output for Corner Café:

```python
# demo/encode_and_hash.py
import base64
import hashlib

secret = "corner-cafe-wifi-2026"
encoded = base64.b64encode(secret.encode()).decode()
decoded = base64.b64decode(encoded).decode()

print("Base64:", encoded)
print("Decoded:", decoded)

print("SHA-256 $4.50:", hashlib.sha256(b"Latte: $4.50").hexdigest())
print("SHA-256 $4.51:", hashlib.sha256(b"Latte: $4.51").hexdigest())
```

```text
Base64: Y29ybmVyLWNhZmUtd2lmaS0yMDI2
Decoded: corner-cafe-wifi-2026
SHA-256 $4.50: 5aae02984e53f0dc4d72e5c6a3618765178e7491bec9dcdecdb08630432d0a34
SHA-256 $4.51: a787baa05566f2a4f496e1438748747deba1f4ce271f59de6a8f805fdcc8c4da
```

Notice two huge lessons in that output:

1. `Y29ybmVyLWNhZmUtd2lmaS0yMDI2` looks unreadable at a glance, yet `b64decode()` restores `corner-cafe-wifi-2026` with zero key. Base64 is **never** security.
2. Changing a single digit (`4.50` → `4.51`) produces a totally different 64-character SHA-256 digest. That is called the **avalanche effect**, and it makes tampering obvious right away.

> **You might think:** SHA-256 is strong, so it is a great way to store user passwords.
>
> **Actually:** SHA-256 is designed to be **fast**—a modern GPU can test billions of guesses per second. Passwords need slow, salted password-hashing algorithms like **Argon2id** (lesson 6.2).

## Broken hash functions: avoid MD5 and SHA-1

> **Key idea:** Never use **MD5** or **SHA-1** for security checks because attackers can craft **collisions**.

A secure hash must resist **collisions**—two different files that produce the exact same hash. Researchers broke collision resistance for **MD5** years ago and demonstrated practical collisions for **SHA-1** as well.

Use **SHA-256** (part of NIST FIPS 180-4, SHA-2) or **SHA-3** (NIST FIPS 202) for file integrity checks and fingerprints.

## Common mistakes

- **Calling Base64 "encryption."** Base64 has no key. Anyone who sees a Base64 string can decode it instantly.
- **Trying to "decrypt" a hash.** Hashes are one-way by design. To verify data, you hash the new input and compare the two digests.
- **Using MD5 or SHA-1 for integrity or signatures.** Both are cryptographically broken for collision resistance; use SHA-256 or SHA-3 instead.

## Recap

- **Encoding** (like Base64) formats data for transport and offers zero secrecy.
- **Encryption** (like AES-GCM) hides data with a key so only authorized holders can read it.
- **Hashing** (like SHA-256) creates a one-way fingerprint to detect changes.
- Avoid MD5 and SHA-1 for security; use SHA-256 or SHA-3 for integrity, and dedicated KDFs for passwords.

**You can now tell encoding, encryption, and hashing apart.** Next, lesson 5.2 explains the two families of encryption: **symmetric** (one shared key) and **asymmetric** (a public/private key pair).
