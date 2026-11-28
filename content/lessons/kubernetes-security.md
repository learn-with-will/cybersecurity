---
slug: kubernetes-security
title: "Kubernetes security basics"
topic: cloud-and-containers
kind: concept
summary: "How Kubernetes clusters are structured and the four essential controls every cluster needs: RBAC, Pod Security Standards, NetworkPolicies, and secrets."
goal: "Identify the core Kubernetes security boundaries and apply RBAC, Pod Security Standards, NetworkPolicies, and secret-management best practices."
requires: [container-security]
aliases: [kubernetes-basics]
tags: [kubernetes, containers, cloud-security, rbac, network-policy]
related: [container-security, cloud-security-basics, firewalls-and-segmentation]
---
## Why you need it

> **Key idea:** By default, a fresh Kubernetes cluster lets **every pod talk to every other pod**—you must turn on isolation explicitly.

Corner Café Group deploys its ordering API, review service, and internal reporting jobs onto a managed Kubernetes cluster. If the review service is ever compromised, flat cluster networking lets the attacker connect directly to internal databases and query the Kubernetes API unless you configure cluster guardrails.

## Cluster architecture and trust boundaries

A Kubernetes cluster has two main zones:

- **Control plane:** the **API server** (the front door for every cluster action), **etcd** (the datastore holding cluster state and Secrets), scheduler, and controller manager. Never expose the API server unauthenticated or leave `etcd` unencrypted.
- **Worker nodes:** run your application **Pods** (one or more containers sharing network/storage) under the `kubelet` agent.

## Four essential Kubernetes security controls

> **Key idea:** Lock down a cluster with **RBAC**, **Pod Security Standards**, **default-deny NetworkPolicies**, and **proper secret handling**.

1. **RBAC (Role-Based Access Control):**
   - Give every workload its own dedicated **ServiceAccount** (never the `default` service account).
   - Set `automountServiceAccountToken: false` on pods that never call the Kubernetes API.
   - Bind narrow namespace `Role`s instead of cluster-wide `cluster-admin`.
2. **Pod Security Standards (PSS):**
   - Enforce the **`restricted`** (or at minimum `baseline`) Pod Security Standard on namespaces so Kubernetes automatically rejects privileged pods, host-network pods, and containers running as root.
3. **NetworkPolicies (east-west micro-segmentation):**
   - Apply a **default-deny** `NetworkPolicy` in each namespace, then explicitly allow only required pod-to-pod paths (for example, `ordering-api` → `orders-db` on port `5432`):

```yaml
# k8s/db-network-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ordering-api-to-db
  namespace: cafe-prod
spec:
  podSelector:
    matchLabels:
      app: orders-db
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: ordering-api
      ports:
        - protocol: TCP
          port: 5432
```

4. **Secrets management:**
   - Remember that Kubernetes `Secret` YAML manifests are only **Base64-encoded** (lesson 5.1!), **not** encrypted—never commit raw `Secret` manifests to Git.
   - Enable encryption at rest for `etcd`, or sync secrets dynamically from a cloud Secrets Manager (such as External Secrets Operator or CSI Secrets Store driver).

> **You might think:** Kubernetes `Secret` objects are encrypted by default when you write them in YAML.
>
> **Actually:** Kubernetes `Secret` manifests use plain **Base64** in YAML and are stored unencrypted in `etcd` unless encryption at rest is explicitly enabled. Treat them as sensitive and manage secrets through a dedicated secret store.

## Common mistakes

- **Skipping `NetworkPolicy` enforcement (or using a CNI plugin that ignores them).** Verify your cluster's networking plugin actually enforces `NetworkPolicy` rules.
- **Granting `cluster-admin` to CI deploy bots or developers.** Scope deploy permissions strictly to the target namespace and resource types.
- **Leaving `automountServiceAccountToken` enabled on internet-facing pods.** If an attacker compromises the web pod, disabling token mounting removes an easy pivot to the Kubernetes API.

## Recap

- Protect the Kubernetes **control plane** (authenticated API server, encrypted `etcd`) and isolate workloads on **worker nodes**.
- Enforce least-privilege **RBAC** with per-workload ServiceAccounts and `automountServiceAccountToken: false`.
- Use **Pod Security Standards** (`restricted`), default-deny **NetworkPolicies**, and external secret stores (never raw Base64 `Secret` YAML in Git).

**You have finished chapter 21.** Next, chapter 22 embeds automated security checks directly into how software is built and shipped: **DevSecOps and software supply chain security**.
