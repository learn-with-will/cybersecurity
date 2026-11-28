---
slug: container-security
title: "Container isolation and hardening"
topic: cloud-and-containers
kind: task
summary: "How Linux namespaces and cgroups isolate containers, why sharing the host kernel is weaker than a VM, and how to harden Dockerfiles and container runtimes."
goal: "Explain container isolation vs VMs and harden a container image and runtime with minimal bases, non-root users, dropped capabilities, and runtime secrets."
requires: [cloud-security-basics, os-hardening-basics]
aliases: [container-isolation, container-hardening]
tags: [containers, docker, hardening, isolation, nist-800-190]
related: [cloud-security-basics, kubernetes-security, devsecops-and-ci-checks]
---
## Why you need it

> **Key idea:** A container is **not** a miniature virtual machine—it is an isolated Linux process sharing the **host's OS kernel**.

Corner Café Group packages its ordering API in a container so every store environment runs identically. By default, many Dockerfiles use a huge base image, run the app as `root`, and accidentally copy `.env` secrets right into the image layers. If an attacker breaks out of that container, they may reach the host machine and every other container on it.

## Container isolation vs. virtual machines

> **Container:** a packaged application process isolated on a shared host operating system using Linux **namespaces** (separate views of processes, filesystems, and network) and **cgroups** (CPU and memory limits).

| Dimension | Virtual Machine (VM) | Standard Linux Container |
|---|---|---|
| **Kernel** | Runs its **own** isolated guest OS kernel on a hypervisor | **Shares the host OS kernel** |
| **Isolation boundary** | Strong hardware-assisted boundary | Weaker—a host kernel vulnerability can allow a **container escape** |
| **Best use** | Multi-tenant untrusted code or strong workload isolation | Packaging and running your own trusted microservices efficiently |

> **You might think:** running untrusted user-submitted code inside a standard Docker container makes it safe.
>
> **Actually:** because containers share the host kernel, a single kernel bug can break isolation. Untrusted hostile code needs a VM or a hardened microVM/sandbox (such as gVisor or Firecracker).

## Try it

Following **NIST SP 800-190** (*Application Container Security Guide*), apply four image-hardening rules:

1. **Use a minimal base image** (such as `python:3.11-slim` or distroless) and pin digests/versions to reduce packages and CVEs.
2. **Create and switch to a non-root `USER`** so the app never runs as UID `0`.
3. **Never bake secrets into `ENV`, `ARG`, or `COPY .env`:** anyone with image-pull rights can inspect image layers with `docker history`. Inject secrets at runtime from a secret store.
4. **Scan images in CI** before pushing to a registry.

```docker
# Dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app/ ./app/
RUN useradd --create-home --shell /usr/sbin/nologin cafeuser \
    && chown -R cafeuser:cafeuser /app

USER cafeuser
EXPOSE 8000
CMD ["python", "-m", "app.server"]
```

At runtime, drop Linux capabilities, mount the root filesystem read-only, and forbid privilege escalation:

```bash
# scripts/run-container.sh
docker run --rm \
  --read-only \
  --cap-drop=ALL \
  --security-opt=no-new-privileges:true \
  --tmpfs /tmp:noexec,nosuid,size=64m \
  -p 127.0.0.1:8000:8000 \
  cornercafe/ordering-api:1.4.2
```

Notice `-p 127.0.0.1:8000:8000`: binding to localhost ensures only the local TLS reverse proxy reaches the container, never the public internet directly.

## Common mistakes

- **Running containers with `--privileged` or mounting `/var/run/docker.sock`.** Either flag effectively grants full `root` control over the host machine.
- **Passing secrets via `docker build --build-arg` or `COPY .env`.** Build arguments and copied files remain embedded in image layers.
- **Using `:latest` tags in production.** `:latest` is mutable and hides which exact patched version is deployed; pin specific version tags or SHA-256 digests.

## Recap

- Containers isolate processes with Linux **namespaces** and **cgroups**, but **share the host kernel**—making isolation weaker than a VM.
- Harden images by using minimal bases, switching to a **non-root `USER`**, scanning images in CI, and injecting secrets only at runtime.
- Harden runtime with `--read-only`, `--cap-drop=ALL`, `--security-opt=no-new-privileges:true`, and never `--privileged`.

**You can now harden individual containers.** Next, lesson 21.3 scales up to **Kubernetes security basics**—securing pods, RBAC, and cluster networking.
