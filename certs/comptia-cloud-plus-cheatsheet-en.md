# CompTIA Cloud+ (CV0-004) — 30-Fact Cheat Sheet (2027)

> Independent study material by Namho Shin. Not affiliated with or endorsed by CompTIA. All practice questions are original. Always confirm current exam objectives on the official CompTIA website.

30 high-yield facts from the workbook *CompTIA Cloud+ Practice Tests: 100 Exam-Style Questions & Explanations* — cover the right column and say it out loud.

| # | Topic | What to remember |
| --- | --- | --- |
| 1 | CV0-004 exam format | Cloud+ V4 (launched September 24, 2024): maximum of 90 questions, 90 minutes, passing score 750 on a 100–900 scale; multiple-choice and performance-based questions. |
| 2 | CV0-004 domain weights | Cloud Architecture 23% · Deployment 19% · Operations 17% · Security 19% · DevOps Fundamentals 10% · Troubleshooting 12%. |
| 3 | Cloud deployment models | Public, private, hybrid (private plus public cloud), community (shared by organizations with common needs), and multicloud (workloads across several public cloud providers). |
| 4 | Cloud service models | IaaS: the customer still manages the OS and everything above it. PaaS: the provider runs the OS and middleware; the customer manages only application code and data. SaaS: the provider runs the whole application stack. |
| 5 | Shared responsibility model | In SaaS the customer still owns user-level controls — configuring MFA, access policies, and account permissions. The provider patches the underlying server software and OS and secures the data center. |
| 6 | NIST cloud characteristics | On-demand self-service, broad network access, resource pooling, rapid elasticity, and measured service. |
| 7 | Fault tolerance vs high availability | Fault tolerance keeps processing without interruption through a component failure (redundant components). High availability with failover recovers quickly but involves a brief interruption. |
| 8 | High availability design | Remove single points of failure: multiple servers across multiple availability zones behind a redundant load balancer. |
| 9 | Auto-scaling policies | Scheduled scaling for predictable spikes that repeat on a known schedule; target-tracking scaling reacts to current metrics. Increase the cooldown period and scale-in stabilization window to stop scaling thrashing. |
| 10 | RTO vs RPO | RTO (Recovery Time Objective) = maximum acceptable time to restore operations after a disaster. RPO (Recovery Point Objective) = maximum acceptable data loss, measured as time since the last recoverable point. |
| 11 | SAML 2.0 federated SSO | After the user authenticates at the IdP, the IdP sends a signed SAML assertion to the service provider, which validates the signature and creates the user's session. OIDC uses JWT tokens instead of SAML assertions. |
| 12 | Multi-factor authentication | Combine factors from different categories (something you know, have, are). A hardware security key is a phishing-resistant "something you have" factor. |
| 13 | RBAC and least privilege | Separate duties so no single role can both administer tenant resources and access other tenants' data. Remove unused IAM policy attachments. An explicit deny overrides any allow. |
| 14 | Privileged access management | Just-in-time access provisioning for the task, session recording, and automatic credential revocation when the task ends. |
| 15 | VPC segmentation | Place the database tier in a private subnet (no direct internet path) with a security group that allows inbound traffic only from the application tier's security group. |
| 16 | Zero trust | Verify every request explicitly: continuous authentication and authorization for every request, regardless of network location or prior sign-in. |
| 17 | Encryption at rest | Use customer-managed keys (CMK) through the cloud key management service when only your organization may control the encryption keys. |
| 18 | Envelope encryption | Each data key is encrypted by a master key, and the master key is encrypted by a root key stored in an HSM — one compromised data key exposes only its own data. |
| 19 | Encryption in transit | To require TLS 1.3 only, disable TLS 1.0/1.2 listeners at the termination point (the load balancer). If the client supports only TLS 1.2 and the server requires TLS 1.3, there is no common protocol version and the handshake fails. |
| 20 | Certificate lifecycle | Automate certificate issuance and renewal (ACME or a managed PKI service) with monitoring and alerting; manual calendar reminders do not scale. |
| 21 | Data residency | Geo-fencing policies restrict where data is stored and processed (e.g., EU-only regions), with monitoring for violations. Contracts and encryption alone do not enforce location. |
| 22 | Compliance evidence (SOC 2 Type II) | Type II tests operating effectiveness over a period, so it needs continuous monitoring logs and configuration change history — not a point-in-time scan, policy document, or design review. |
| 23 | Logging and log integrity | Centralize control-plane and data-plane logs in a SIEM or log analytics platform to correlate activity. Protect integrity with write-once, append-only storage and cryptographic hashing of entries. |
| 24 | Secrets management | Store credentials in a centralized secrets vault with programmatic rotation instead of source code, local files, or command-line arguments. |
| 25 | Data loss prevention (DLP) | A DLP solution at the network boundary inspects outbound traffic for sensitive data patterns and blocks unauthorized transfers in real time. |
| 26 | IaC and configuration management | Declare resources in version-controlled templates (IaC). Declarative = desired end state and the tool reconciles; imperative = step-by-step commands. Ansible-style tools are idempotent (re-run and fix only drift). |
| 27 | Immutable infrastructure | Build a new instance from a golden image with updates baked in and replace the old one — do not patch running instances in place. |
| 28 | CI/CD and deployment patterns | Gated pipeline: commit → build → automated tests → approval gate → deploy. Canary routes a small percentage of traffic to the new version; blue-green runs two identical environments; rolling replaces instances one at a time. |
| 29 | Migration strategies | Rehost (lift-and-shift: technical debt and legacy architecture are carried forward); replatform (minimal change, e.g., move a database to a managed service); refactor (re-architect, e.g., monolith to microservices or serverless). |
| 30 | Backup, DR, and troubleshooting drills | Match backup frequency to RPO (RPO 15 minutes → continuous snapshot or journaling at 15-minute or shorter intervals). 3-2-1: three copies, two different media, one offsite or immutable. Validate backups with test restores in an isolated environment; a snapshot is a point-in-time copy. Ping works but the app times out → check DNS next; large transfers stall over a VPN → MTU/fragmentation; DNS changes propagate after the record's TTL; burstable instances throttle to baseline when burst credits are depleted; CrashLoopBackOff / exit code 137 → check the exit code, liveness probe, and OOM killer (dmesg); terraform plan detects drift; "quota exceeded" points to an account-level quota; Kerberos is sensitive to clock skew (tolerance about five minutes); in a post-incident review separate the proximate trigger (e.g., an expired certificate) from the underlying cause (e.g., silent failure of the renewal automation). |

*I am the author of the workbook this cheat sheet summarizes. Independent study material — not affiliated with or endorsed by CompTIA. All facts are original study notes. Exam format and domain weights checked against CompTIA's published CV0-004 exam objectives.*
