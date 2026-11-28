---
slug: cloud-security-basics
title: "Cloud shared responsibility and misconfigurations"
topic: cloud-and-containers
kind: troubleshoot
summary: "The cloud shared responsibility model and how to fix the top OWASP A02:2025 misconfigurations: public storage, wildcard IAM, and leaked secrets."
goal: "Apply the shared responsibility model to diagnose and fix public storage buckets, overly permissive IAM roles, and hardcoded cloud secrets."
requires: [access-control-models, firewalls-and-segmentation]
aliases: [shared-responsibility-model, cloud-misconfiguration, secrets-management]
tags: [cloud-security, shared-responsibility, iam, misconfiguration, secrets]
related: [container-security, kubernetes-security, devsecops-and-ci-checks]
---
## What you see

> **Key idea:** Most cloud breaches do not exploit exotic provider flaws—they exploit **customer misconfigurations** (**OWASP A02:2025**).

Corner Café Group receives an urgent security email from a researcher: your cloud backup bucket `cornercafe-receipts-prod` is publicly readable on the internet—anyone can list and download customer receipts with one HTTP request. Worse, an audit of your deployment script turns up an IAM key with `"Action": "*"` and `"Resource": "*"` committed to Git.

## Why it happens

> **Key idea:** Cloud providers secure the **infrastructure of the cloud**; you are **always** responsible for **your data, identities, and configuration**.

Under the **Shared Responsibility Model**, the split depends on service type, yet **three things stay yours across every model**:

| Layer | IaaS (VMs) | PaaS (Managed DB/App) | SaaS (Email/CRM) |
|---|---|---|---|
| **Customer data, IAM & configuration** | **Customer** | **Customer** | **Customer** |
| **Application code & secrets** | **Customer** | **Customer** | Provider |
| **OS patching & host firewall** | **Customer** | Provider | Provider |
| **Physical data centers & hypervisor** | Provider | Provider | Provider |

Three recurring mistakes cause the vast majority of cloud incidents:

1. **Public object storage:** forgetting account-level "Block Public Access" or setting a bucket policy that allows `"Principal": "*"`.
2. **Wildcard IAM permissions:** granting `"Action": "*"` to "make deployment work," so one leaked credential controls the entire cloud account.
3. **Hardcoded long-lived secrets:** pasting static API keys into Git repos, container images, or build logs instead of using short-lived roles and a managed secrets manager.

> **You might think:** moving Corner Café's servers to AWS, Azure, or Google Cloud means the cloud provider handles security for you.
>
> **Actually:** the provider locks the data center doors and patches the hypervisor, while **you** still configure buckets, IAM roles, network security groups, and secrets.

## How to fix it

> **Key idea:** Default storage to **private**, scope IAM policies to **least privilege**, and replace static keys with **short-lived roles and a secrets manager**.

**Step 1. Lock down object storage at the account level.** Enable account-wide Block Public Access so no individual bucket can accidentally go public, enable default encryption, and turn on access logging.

**Step 2. Scope IAM policies to the exact action and resource prefix:**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::cornercafe-receipts-prod/2026/*"
    }
  ]
}
```

**Step 3. Rotate leaked keys and move to a secrets manager.** Immediately revoke any secret that touched Git history (simply deleting the line in a later commit does **not** remove it from Git history!). Load runtime secrets from a cloud Secrets Manager using workload identity / IAM roles instead of static access keys.

## Recap

- Under the **Shared Responsibility Model**, the customer always owns **data, IAM, and configuration** across IaaS, PaaS, and SaaS.
- **OWASP A02:2025 Security Misconfiguration** in the cloud most often means public storage buckets, wildcard IAM policies, exposed management ports, and leaked secrets.
- Enforce account-wide private storage defaults, least-privilege scoped IAM policies, short-lived workload identities, and immediate rotation of any secret committed to Git.

**You can now diagnose and fix core cloud misconfigurations.** Next, lesson 21.2 examines **Container isolation and hardening**—why containers are weaker boundaries than VMs and how to build hardened images.
