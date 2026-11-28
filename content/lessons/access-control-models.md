---
slug: access-control-models
title: "Access control models"
topic: authorization
kind: concept
summary: "How systems decide what an authenticated user may do using DAC, MAC, RBAC, ABAC, and Unix file permissions."
goal: "Distinguish authentication from authorization, compare DAC, MAC, RBAC, and ABAC, and read basic Unix file permissions."
requires: [password-storage]
tags: [authorization, access-control, rbac, abac, permissions]
related: [broken-access-control, defense-in-depth-and-least-privilege]
---
## Why you need it

> **Key idea:** Proving **who you are** is only half the job—the system must still decide **what you are allowed to do**.

Mia is a barista at Corner Café. She signs in with her own password and passkey. Authentication succeeded: the system knows she is Mia.

Now Mia clicks **Refund order** or tries to open `payroll.csv`. Should the system allow it? Answering that question is **authorization**.

> **Authorization (AuthZ):** deciding which resources and actions an authenticated identity is permitted to access.

## Four classic access control models

> **Key idea:** Pick an access control model that fits how your team manages **roles**, **owners**, and **rules**.

| Model | Full name | How it decides | Everyday example |
|---|---|---|---|
| **DAC** | Discretionary Access Control | The **owner** of a file or object chooses who can access it | Sharing a Google Doc or setting Linux file permissions |
| **MAC** | Mandatory Access Control | A central **system policy** enforces labels; owners cannot override it | Classified government systems or SELinux confinement |
| **RBAC** | Role-Based Access Control | Permissions attach to **roles**, and users are assigned roles | Corner Café roles: `barista`, `bookkeeper`, `owner` |
| **ABAC** | Attribute-Based Access Control | Policies check **attributes** of user, resource, action, and context | "Allow `barista` to edit orders **only** for their assigned store during shift hours" |

Most web apps start with **RBAC** because roles are easy to audit. When rules depend on location, time, or resource ownership, teams add **ABAC** checks (NIST SP 800-162).

## Corner Café's role matrix

> **Key idea:** Writing permissions in a simple **role matrix** exposes over-broad access immediately.

| Action | Customer | Barista | Bookkeeper | Owner |
|---|---|---|---|---|
| View public menu | Allow | Allow | Allow | Allow |
| View own orders | Allow | Allow | Allow | Allow |
| Mark order ready | Deny | Allow | Deny | Allow |
| Export payroll | Deny | Deny | Allow | Allow |
| Change staff roles | Deny | Deny | Deny | Allow |

Notice **fail-safe defaults** in action: every cell starts as **Deny** unless a role genuinely needs that permission.

## File permissions and ACLs

> **Key idea:** Operating systems enforce access control on every file using **owner, group, and other** permissions.

On Corner Café's Linux ordering server, the database config file holds credentials. Leaving it world-readable lets any local user or compromised service read it.

Linux uses three permission bits—**read (`4`)**, **write (`2`)**, and **execute (`1`)**—for three groups: **owner**, **group**, and **others**:

```bash
# Lock config.json so ONLY the file owner can read and write it
chmod 600 config.json
ls -l config.json
```

```text
-rw------- 1 cafe-app cafe-app 214 Nov 28 08:15 config.json
```

`600` means owner = `6` (read + write), group = `0` (none), others = `0` (none). When you need finer rules—like granting one extra backup user read-only access—operating systems also support **Access Control Lists (ACLs)**.

> **You might think:** once a user passes login, hiding the "Admin" button in the web interface keeps admin actions safe.
>
> **Actually:** anyone can send an HTTP request straight to `/api/admin/refund` without touching your button. Authorization must **always** be enforced on the **server**.

## Common mistakes

- **Blurring AuthN and AuthZ.** Checking "is the user logged in?" is authentication, not authorization. You must also check "may *this* user perform *this* action on *this* object?"
- **Setting `chmod 777` to make an error go away.** `777` lets every account on the machine read, edit, and run the file. Fix file ownership instead.
- **Forgetting to revoke old roles.** When a barista leaves Corner Café or changes jobs, stale permissions become an instant insider risk.

## Recap

- **Authentication** verifies *who* you are; **authorization** enforces *what* you may do.
- **DAC** delegates control to resource owners; **MAC** enforces central policy; **RBAC** groups permissions by role; **ABAC** evaluates rich attributes.
- On Linux, `chmod 600` restricts sensitive files strictly to their owner.
- Always enforce authorization on the server, never only by hiding UI buttons.

**You now know how access control models work.** Next, lesson 7.2 shows how broken access control—the #1 web risk in OWASP Top 10:2025—happens in real code and how to fix it.
