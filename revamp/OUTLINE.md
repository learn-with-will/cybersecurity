# Cybersecurity Course Outline (Guided Format)

Single source of truth for tracks, chapters, lesson order, slugs, kinds, aliases, and legacy mappings.
Running example: **Corner Café** (Tracks 1–2) growing into **Corner Café Group** (Track 3).

**Totals:** 3 tracks · 24 chapters · 54 lessons (34 Concept, 15 How-to, 2 Fix it, 3 Project).

---

## Track 1: Foundations (`foundations`, beginner)

1. **Cybersecurity fundamentals** (`fundamentals`, legacy `lesson-01` / `what-is-cybersecurity`)
   - 1.1 **Cybersecurity and the CIA triad** · `cia-triad` · `concept`
   - 1.2 **Assets, threats, vulnerabilities and risk** · `risk-and-vulnerabilities` · `concept`
2. **The threat landscape** (`threat-landscape`, legacy `lesson-02` / `the-threat-landscape`)
   - 2.1 **Threat actors and attack surfaces** · `threat-actors-and-surfaces` · `concept`
   - 2.2 **Threat frameworks and identifiers** · `threat-frameworks` · `concept`
3. **Security design principles** (`security-principles`, legacy `lesson-03` / `core-security-principles`)
   - 3.1 **Defense in depth and least privilege** · `defense-in-depth-and-least-privilege` · `concept`
   - 3.2 **Zero trust architecture** · `zero-trust` · `concept`
4. **Networking for security** (`networking-for-security`, legacy `lesson-04` / `networking-fundamentals`)
   - 4.1 **TCP/IP, addresses and ports** · `tcp-ip-and-ports` · `concept`
   - 4.2 **DNS and web request flow** · `dns-and-request-flow` · `concept`
5. **Cryptography** (`cryptography`, legacy `lesson-05` / `cryptography-essentials`)
   - 5.1 **Encoding, encryption and hashing** · `encoding-encryption-hashing` · `concept`
   - 5.2 **Symmetric and asymmetric encryption** · `symmetric-and-asymmetric-crypto` · `concept`
   - 5.3 **Digital signatures and authenticated encryption** · `signatures-and-aead` · `concept`
6. **Authentication** (`authentication`, legacy `lesson-06` / `authentication-basics`)
   - 6.1 **Authentication factors and passwords** · `authentication-factors` · `concept`
   - 6.2 **Password storage** · `password-storage` · `task`
7. **Authorization and access control** (`authorization`, legacy `lesson-07` / `authorization-and-access-control`)
   - 7.1 **Access control models** · `access-control-models` · `concept`
   - 7.2 **Broken access control and IDOR** · `broken-access-control` · `troubleshoot`
8. **Malware and social engineering** (`malware-and-social-engineering`, legacy `lesson-08` / `malware-and-social-engineering`)
   - 8.1 **Malware types and defenses** · `malware-types` · `concept`
   - 8.2 **Social engineering and phishing** · `social-engineering` · `concept`
   - 8.3 **Project: the Corner Café security baseline** · `project-cafe-baseline` · `build`

---

## Track 2: Hands-on defense (`hands-on-defense`, intermediate)

9. **Web application security** (`web-security`, legacy `lesson-09` / `web-application-security`)
   - 9.1 **Web trust boundaries and OWASP Top 10** · `web-trust-boundaries` · `concept`
   - 9.2 **Same-origin policy and CORS** · `same-origin-and-cors` · `concept`
10. **Injection and input handling** (`injection`, legacy `lesson-10` / `injection-attacks`)
    - 10.1 **SQL injection and parameterized queries** · `sql-injection` · `task`
    - 10.2 **Command injection and input validation** · `command-injection-and-validation` · `task`
11. **Browser and server-side web attacks** (`browser-and-ssrf-attacks`, legacy `lesson-11` / `xss-and-csrf`)
    - 11.1 **Cross-site scripting and CSP** · `cross-site-scripting` · `task`
    - 11.2 **Cross-site request forgery** · `csrf-defense` · `task`
    - 11.3 **SSRF and fail-safe error handling** · `ssrf-and-fail-safe-errors` · `concept`
12. **TLS and public key infrastructure** (`tls-and-pki`, legacy `lesson-12` / `tls-and-pki`)
    - 12.1 **TLS 1.3 and HTTPS** · `tls-and-https` · `concept`
    - 12.2 **Certificates, PKI and HSTS** · `certificates-and-pki` · `task`
13. **Sessions, tokens and federated identity** (`sessions-and-tokens`, legacy `lesson-13` / `session-management-and-tokens`)
    - 13.1 **Server-side sessions and cookie flags** · `sessions-and-cookies` · `task`
    - 13.2 **JSON Web Tokens** · `jwt-security` · `concept`
    - 13.3 **OAuth 2.0 and OpenID Connect** · `oauth-and-oidc` · `concept`
14. **Network defense** (`network-defense`, legacy `lesson-14` / `network-defense`)
    - 14.1 **Firewalls and network segmentation** · `firewalls-and-segmentation` · `task`
    - 14.2 **IDS, IPS, WAF and VPNs** · `ids-ips-waf-vpn` · `concept`
15. **Endpoint and OS hardening** (`endpoint-hardening`, legacy `lesson-15` / `endpoint-and-os-hardening`)
    - 15.1 **OS hardening, patching and SSH** · `os-hardening-basics` · `task`
    - 15.2 **Disk encryption and endpoint protection** · `disk-encryption-and-edr` · `concept`
16. **Logging, monitoring and detection** (`logging-and-detection`, legacy `lesson-16` / `logging-and-detection`)
    - 16.1 **Security logging** · `security-logging` · `task`
    - 16.2 **SIEM and detection engineering** · `siem-and-detection` · `concept`
    - 16.3 **Project: the hardened Corner Café web stack** · `project-cafe-web-hardening` · `build`

---

## Track 3: Production security & operations (`production-security`, advanced)

17. **Threat modeling** (`threat-modeling`, legacy `lesson-17` / `threat-modeling`)
    - 17.1 **Data-flow diagrams and trust boundaries** · `threat-modeling-dfds` · `task`
    - 17.2 **STRIDE and attack trees** · `stride-and-attack-trees` · `task`
18. **Vulnerability management** (`vulnerability-management`, legacy `lesson-18` / `vulnerability-management`)
    - 18.1 **Asset inventory and vulnerability scanning** · `asset-inventory-and-scanning` · `concept`
    - 18.2 **Vulnerability prioritization: CVSS, KEV and EPSS** · `vulnerability-prioritization` · `task`
19. **Authorized security testing** (`security-testing`, legacy `lesson-19` / `penetration-testing`)
    - 19.1 **Authorization, scope and test types** · `authorized-security-testing` · `concept`
    - 19.2 **Penetration testing workflow and reporting** · `pentest-workflow-and-reporting` · `concept`
20. **Incident response and forensics** (`incident-response`, legacy `lesson-20` / `incident-response-and-forensics`)
    - 20.1 **Incident response lifecycle** · `incident-response-lifecycle` · `concept`
    - 20.2 **Digital forensics and evidence handling** · `digital-forensics` · `concept`
21. **Cloud and container security** (`cloud-and-containers`, legacy `lesson-21` / `cloud-and-container-security`)
    - 21.1 **Cloud shared responsibility and misconfigurations** · `cloud-security-basics` · `troubleshoot` · aliases: `shared-responsibility-model`, `cloud-misconfiguration`, `secrets-management`
    - 21.2 **Container isolation and hardening** · `container-security` · `task` · aliases: `container-isolation`, `container-hardening`
    - 21.3 **Kubernetes security basics** · `kubernetes-security` · `concept` · aliases: `kubernetes-basics`
22. **DevSecOps and supply chain security** (`devsecops`, legacy `lesson-22` / `devsecops-and-secure-sdlc`)
    - 22.1 **Secure SDLC and CI security checks** · `devsecops-and-ci-checks` · `task`
    - 22.2 **Software supply chain security** · `supply-chain-security` · `concept`
23. **Governance, risk and compliance** (`governance-risk-compliance`, legacy `lesson-23` / `governance-risk-and-compliance`)
    - 23.1 **Security governance and risk management** · `governance-and-risk` · `concept`
    - 23.2 **Compliance frameworks and privacy** · `compliance-and-privacy` · `concept`
24. **Security program capstone** (`security-program`, legacy `lesson-24` / `capstone-security-program`)
    - 24.1 **Security programs and metrics** · `security-program-design` · `concept`
    - 24.2 **Project: the Corner Café Group security program** · `project-cafe-security-program` · `build`
