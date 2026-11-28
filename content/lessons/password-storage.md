---
slug: password-storage
title: "Password storage"
topic: authentication
kind: task
summary: "Why plaintext and fast SHA-256 password hashes fail offline cracking, and how to store passwords safely with unique salts and slow memory-hard KDFs."
goal: "Hash and verify passwords safely using a unique per-password salt and a slow memory-hard key derivation function."
requires: [authentication-factors]
tags: [authentication, password-storage, argon2, scrypt, salt]
related: [authentication-factors, encoding-encryption-hashing]
---
## Why you need it

> **Key idea:** Always assume your **password database could leak**—store passwords so stolen hashes stay useless.

Suppose an attacker steals a backup of Corner Café's `users` table. What happens next depends entirely on how you stored the passwords:

- **Plaintext:** the attacker logs into every customer and staff account immediately—and tries those same passwords on their bank and email accounts.
- **Fast hash (`SHA-256`):** modern GPUs test billions of guesses per second, cracking weak passwords in minutes.
- **Salted, slow memory-hard KDF:** cracking even a modest password takes enormous time and memory per guess.

## Salts, peppers, and slow KDFs

> **Key idea:** Password storage needs **two defenses together**: a **unique random salt** and a **slow, memory-hard KDF**.

> **Salt:** a unique, random value generated for each password and stored alongside its hash so identical passwords produce totally different hashes.

> **Pepper:** an optional secret value stored separately from the database (such as in an environment secret or KMS) and mixed in before hashing.

Salting is **mandatory**; it defeats precomputed lookup tables (**rainbow tables**) and hides whether two staff members picked the same password. Peppering is an optional extra layer.

For the hashing function itself, the **OWASP Password Storage Cheat Sheet** recommends a slow, memory-hard **Key Derivation Function (KDF)**:

| Algorithm | Status | Notes |
|---|---|---|
| **Argon2id** | **First choice** | Memory-hard and resistant to GPU/ASIC cracking |
| **scrypt** | **Strong** | Memory-hard; built straight into Python's `hashlib` and Node's `crypto` |
| **bcrypt** | **Good (legacy-friendly)** | Widely supported; note its 72-byte password length limit |
| **PBKDF2-HMAC-SHA256** | **Acceptable when required** | Needs high iteration counts; used when FIPS compliance requires it |

## Try it

Use Python's built-in `hashlib.scrypt` with a 16-byte random salt from `secrets.token_bytes` and constant-time comparison via `hmac.compare_digest` (tested on Python 3.11):

```python
# app/passwords.py
import hashlib
import hmac
import secrets

def hash_password(password: str) -> tuple[str, str]:
    salt = secrets.token_bytes(16)
    digest = hashlib.scrypt(
        password.encode("utf-8"), salt=salt, n=2**14, r=8, p=1, dklen=32
    )
    return salt.hex(), digest.hex()

def verify_password(password: str, salt_hex: str, digest_hex: str) -> bool:
    candidate = hashlib.scrypt(
        password.encode("utf-8"),
        salt=bytes.fromhex(salt_hex),
        n=2**14, r=8, p=1, dklen=32,
    )
    return hmac.compare_digest(candidate, bytes.fromhex(digest_hex))
```

In production apps, prefer **Argon2id** (such as `argon2-cffi` in Python or `argon2` in Node.js). Those libraries generate salts and encode parameters into one string automatically.

**Step 1. Hash the same passphrase twice.** Even with the exact same input (`"warm-espresso-morning-rain"`), each call generates a fresh salt and produces a completely different hash:

```text
salt hex: 28e2c71de2493faa457de177e1dd69f6
hash hex: 90c5490444bdd2c06028c03ca719c4263d2a8ee682086d4b847838684b7bc799
same password different hashes?: True
```

**Step 2. Verify a right and wrong password.** `verify_password()` returns `True` for the real passphrase and `False` for `"wrong-password"`.

> **You might think:** a salt must be kept secret like an encryption key.
>
> **Actually:** a salt does **not** need to be secret—it just needs to be **unique and random** per password. Storing the salt right next to the hash is standard and safe.

## Common mistakes

- **Hashing passwords with plain `SHA-256`, `MD5`, or `SHA-1`.** Fast hashes let attackers brute-force leaked databases at billions of tries per second.
- **Reusing one global salt for every user.** A shared salt lets an attacker crack everyone's password with one table and reveals duplicate passwords.
- **Encrypting passwords instead of hashing them.** If your server can decrypt passwords, an attacker who steals the server key gets every user's password in plain text.
- **Comparing password hashes with `==`.** Always use `hmac.compare_digest()` to prevent timing leaks.

## Recap

- Never store passwords in plain text, encrypted form, or fast hashes like SHA-256.
- Generate a **unique random salt** for every password and store it alongside the hash.
- Use a slow, memory-hard KDF—**Argon2id** first, or **scrypt** / **bcrypt**—and verify with constant-time comparison.

**You have finished chapter 6.** Next, chapter 7 moves from *who you are* (authentication) to *what you are allowed to do* (**authorization and access control**).
