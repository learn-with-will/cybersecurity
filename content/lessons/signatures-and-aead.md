---
slug: signatures-and-aead
title: "Digital signatures and authenticated encryption"
topic: cryptography
kind: concept
summary: "Why encryption alone does not stop tampering, how HMAC and digital signatures prove authenticity, and why modern apps use AEAD."
goal: "Explain why encryption does not guarantee integrity, and distinguish HMAC, digital signatures, and authenticated encryption (AEAD)."
requires: [symmetric-and-asymmetric-crypto]
tags: [cryptography, signatures, hmac, aead, integrity]
related: [symmetric-and-asymmetric-crypto, tls-and-https, jwt-security]
---
## Why you need it

> **Key idea:** Hiding a message does **not** automatically stop someone from **tampering** with it in transit.

Suppose Corner Café sends an encrypted payment webhook across the network. Without an integrity check, an attacker could flip bytes in the ciphertext. Even if the attacker cannot read the original text, those flipped bytes could corrupt the order or trick the server into accepting bad data.

Confidentiality and integrity are **separate** security goals. You need tools built specifically to prove a message came from the real sender and arrived untouched.

## HMAC: shared-key integrity

> **Key idea:** An **HMAC** combines a message with a **shared secret key** to produce a tamper-proof tag.

> **HMAC (Hash-based Message Authentication Code):** a cryptographic tag created by hashing a message together with a shared secret key, proving both integrity and authenticity to anyone who holds that key.

Why not just attach a plain SHA-256 hash? Because an attacker who changes the order total could simply compute a brand-new SHA-256 hash for the fake order! With an **HMAC**, the attacker does not have the secret key, so they cannot forge a valid tag.

Look at real Python 3.11 verification of a Corner Café webhook:

```python
# demo/verify_webhook.py
import hashlib
import hmac

key = b"cafe-webhook-secret-key"
msg = b"order=1042&total=4.50"
tag = hmac.new(key, msg, hashlib.sha256).hexdigest()

valid = hmac.compare_digest(tag, hmac.new(key, msg, hashlib.sha256).hexdigest())
tampered = hmac.compare_digest(
    tag, hmac.new(key, b"order=1042&total=0.05", hashlib.sha256).hexdigest()
)
print("Valid order:", valid, "| Tampered order:", tampered)
```

```text
Valid order: True | Tampered order: False
```

Always compare tags with `hmac.compare_digest()` instead of `==`. A constant-time comparison prevents timing side-channel leaks.

## Digital signatures: public-key authenticity

> **Key idea:** A **digital signature** is created with a **private key** and verified by anyone with the matching **public key**.

> **Digital signature:** a cryptographic proof created with the sender's private key over a message's hash, allowing anyone with the public key to verify who sent it and that it was not altered.

Notice the key direction is the **exact opposite** of asymmetric encryption:

| Goal | Sender uses | Receiver uses |
|---|---|---|
| **Confidentiality (asymmetric encryption)** | Recipient's **public** key | Recipient's **private** key |
| **Authenticity & integrity (digital signature)** | Sender's **private** key | Sender's **public** key |

Because only the holder of the private key could have signed the message, digital signatures also provide **non-repudiation**—the signer cannot easily claim someone else forged it. Software updates, TLS certificates, and signed packages all rely on digital signatures (such as Ed25519 or ECDSA).

> **You might think:** signing a message hides its contents so nobody else can read it.
>
> **Actually:** a digital signature proves **who sent it** and that **nothing changed**, while leaving the message readable. If you need secrecy too, you must also encrypt it.

## Authenticated encryption (AEAD)

> **Key idea:** **AEAD** gives you **confidentiality and integrity in one step**, so tampered ciphertext is rejected automatically.

> **AEAD (Authenticated Encryption with Associated Data):** an encryption mode—such as **AES-GCM** or **ChaCha20-Poly1305**—that encrypts data and attaches an authentication tag at the same time.

If an attacker flips even one bit of an AES-GCM ciphertext, decryption fails cleanly with an error instead of returning corrupted data. Modern standards like TLS 1.3 (Chapter 12) require AEAD ciphers exclusively.

## Common mistakes

- **Using plain encryption modes without authentication.** Modes like AES-CBC alone do not detect tampering; choose an AEAD mode like AES-GCM or ChaCha20-Poly1305.
- **Confusing encryption direction with signing direction.** Encrypt with the **public** key; **sign** with the **private** key.
- **Comparing MACs or hashes with plain `==`.** Use a constant-time helper like `hmac.compare_digest()` to avoid timing leaks.

## Recap

- Encryption protects confidentiality, not integrity; tampering requires a separate authenticity check.
- **HMAC** proves integrity and authenticity between two parties sharing a secret key.
- **Digital signatures** sign with the **private key** and verify with the **public key**, letting anyone check authenticity.
- **AEAD** modes (AES-GCM, ChaCha20-Poly1305) combine encryption and integrity safely in one standard primitive.

**You have finished chapter 5.** Next, chapter 6 applies cryptography and identity rules to **Authentication**—how Corner Café proves who is logging in.
