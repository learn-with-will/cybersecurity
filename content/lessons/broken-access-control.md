---
slug: broken-access-control
title: "Broken access control and IDOR"
topic: authorization
kind: troubleshoot
summary: "Diagnosing and fixing OWASP A01:2025 Broken Access Control and Insecure Direct Object References (IDOR) in an ordering API."
goal: "Spot an Insecure Direct Object Reference (IDOR) bug and fix it with server-side ownership and role checks."
requires: [access-control-models]
tags: [authorization, owasp, idor, broken-access-control]
related: [access-control-models, web-trust-boundaries]
---
## What you see

> **Key idea:** A logged-in customer changes one number in the URL and reads **someone else's receipt**.

Maya signs into Corner Café's ordering app and opens her receipt at:

```text
GET /api/orders/1042
```

Curious, she edits the URL in her browser to `1043`:

```text
GET /api/orders/1043
```

Instead of an error, the server returns Liam's order—his full name, drink, delivery address, and phone number. Maya is logged in, so the app assumed she was allowed to view any order ID she asked for.

**Broken Access Control** is **A01:2025**—the #1 risk in the **OWASP Top 10:2025**. This specific pattern is called an **Insecure Direct Object Reference (IDOR)**.

> **IDOR (Insecure Direct Object Reference):** an access-control bug where an app fetches a record directly from a user-supplied ID without checking whether the current user owns or is allowed to access it.

## Why it happens

> **Key idea:** The endpoint checked **authentication** ("is someone signed in?") but forgot **object-level authorization** ("does this order belong to them?").

Look at the vulnerable handler:

```python
# app/orders_unsafe.py (vulnerable)
def get_order_unsafe(order_id: int, current_user: str):
    if not current_user:
        return (401, {"error": "Unauthorized"})
    # BUG: never checks whether current_user owns this order!
    order = ORDERS.get(order_id)
    if order is None:
        return (404, {"error": "Not found"})
    return (200, order)
```

Two common myths hide this bug during testing:

> **You might think:** switching numeric IDs (`1042`) to random UUIDs fixes IDOR.
>
> **Actually:** random IDs make guessing harder, which is helpful defense in depth. Still, if a UUID leaks in a URL, log, or email, the missing server-side permission check exposes the record.

Another common miss is **vertical privilege escalation**—checking login on `POST /api/menu/prices` without verifying that `current_user` holds the `owner` role.

## How to fix it

> **Key idea:** Enforce **ownership and role checks on the server** for every single record and action—deny by default.

Fix the handler so it verifies ownership (or an explicit staff role) before returning any data:

```python
# app/orders_safe.py (fixed)
ORDERS = {
    1042: {"owner": "maya", "drink": "Latte", "total": 4.50},
    1043: {"owner": "liam", "drink": "Mocha", "total": 5.00},
}

def get_order_safe(order_id: int, current_user: str):
    order = ORDERS.get(order_id)
    if order is None or order["owner"] != current_user:
        return (403, {"error": "Forbidden"})
    return (200, order)
```

Tested on Python 3.11:

```text
maya -> 1042: (200, {'owner': 'maya', 'drink': 'Latte', 'total': 4.5})
maya -> 1043: (403, {'error': 'Forbidden'})
```

Even better, when querying a real database, include the owner right inside the `WHERE` clause:

```sql
SELECT id, drink, total
FROM orders
WHERE id = ? AND owner_id = ?;
```

That way, the database itself never even loads another customer's row. Add automated tests that try reading User B's order while signed in as User A so the bug can never creep back in.

## Recap

- **Broken Access Control (OWASP A01:2025)** occurs when apps verify identity without verifying permission on the requested object or action.
- **IDOR** lets a signed-in user access another person's data simply by swapping a record ID.
- Random UUIDs reduce guessing but never replace a **server-side ownership check**.
- Scope database queries to `current_user` and write tests that explicitly check cross-user access is denied.

**You have finished chapter 7.** Next, chapter 8 covers the two ways attackers most often reach staff and devices directly: **malware** and **social engineering**—finishing with your Track 1 Corner Café project.
