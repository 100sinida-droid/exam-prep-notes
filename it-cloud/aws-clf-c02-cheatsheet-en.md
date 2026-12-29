# AWS Certified Cloud Practitioner (CLF-C02) — One-Page Exam Cheat Sheet (2027 Edition)

> Independent study sheet. Not affiliated with AWS or Amazon. All practice questions are original.

## 1 · Exam facts

| Item | Detail |
| --- | --- |
| Questions | 65 total — 50 scored + 15 unscored (not identified) |
| Time | 90 minutes |
| Pass score | 700 / 1000 (scaled 100–1000) |
| Question types | Multiple choice (1 answer) and multiple response (2+ answers) |
| Guessing | No penalty for wrong answers — never leave a blank |
| Scoring | Compensatory — overall 700 is what counts, not a minimum per domain |
| Language | Available in Japanese, German, Spanish, French and more |

## 2 · Domain weights (what to study first)

| Domain | Weight | Core topics |
| --- | --- | --- |
| 1. Cloud Concepts | **24 %** | Cloud value proposition, Well-Architected, migration strategies, economics |
| 2. Security and Compliance | **30 %** | Shared responsibility, IAM, encryption, compliance, logging/audit |
| 3. Cloud Technology and Services | **34 %** | Compute, storage, databases, networking, AI/ML |
| 4. Billing, Pricing, and Support | **12 %** | Pricing models, cost tools, support plans, budgets |

Security + Technology = **64 %** of the scored exam.

## 3 · Shared responsibility model

| Layer | AWS | Customer |
| --- | --- | --- |
| Physical facilities, hardware, network | ✔ | — |
| Hypervisor, managed service infrastructure | ✔ | — |
| Data, accounts, access permissions | — | ✔ |
| Encryption **settings** (e.g., S3, EBS, RDS) | — | ✔ |
| Guest OS patching (EC2) | — | ✔ |
| Guest OS patching (managed RDS/Lambda/S3) | ✔ | — |
| Network firewall rules (security groups, NACLs) | — | ✔ |

Rule of thumb: **"AWS is responsible for security OF the cloud; the customer for security IN the cloud."**

## 4 · Service → job (the 80 % most-tested map)

| Job | Service |
| --- | --- |
| Virtual servers | **Amazon EC2** |
| Serverless functions | **AWS Lambda** |
| Container orchestration | **Amazon EKS / ECS** |
| Object storage | **Amazon S3** |
| Block storage for EC2 | **Amazon EBS** |
| Shared file storage | **Amazon EFS** |
| Managed relational DB (MySQL, PostgreSQL…) | **Amazon RDS / Aurora** |
| Managed NoSQL | **Amazon DynamoDB** |
| Data warehouse | **Amazon Redshift** |
| DNS | **Amazon Route 53** |
| CDN | **Amazon CloudFront** |
| Virtual network | **Amazon VPC** |
| Load balancing | **Elastic Load Balancing (ELB)** |
| Auto-scaling | **EC2 Auto Scaling** |
| Identity & access | **AWS IAM** (users, groups, roles, policies; MFA) |
| Key management | **AWS KMS / CloudHSM** |
| Monitoring metrics & logs | **Amazon CloudWatch** |
| API audit trail | **AWS CloudTrail** |
| Resource configuration history | **AWS Config** |
| Advisor / best-practice checks | **AWS Trusted Advisor** |
| Multi-account governance | **AWS Organizations / Control Tower** |
| Cost analysis / budgets | **AWS Cost Explorer / AWS Budgets** |
| Pricing estimate | **AWS Pricing Calculator** |
| Serverless app integration (queue/fan-out) | **Amazon SQS / Amazon SNS** |
| Managed ML / generative AI | **Amazon SageMaker / Amazon Bedrock** |
| Static web hosting + CDN | **Amazon S3 + Amazon CloudFront** |
| DDoS protection | **AWS Shield** (Standard free; Advanced paid) |
| Web application firewall | **AWS WAF** |
| Virtual private network | **AWS Site-to-Site VPN / Client VPN** |

## 5 · Numbers to memorize

- **S3 storage classes:** Standard (frequent) → Standard-IA (infrequent, millisecond access) → One Zone-IA (single AZ, recreatable data) → Glacier Instant Retrieval (archive, ms) → Glacier Flexible Retrieval (minutes–hours) → Glacier Deep Archive (12 hours). **Intelligent-Tiering** moves objects automatically.
- **EBS** = block, **attached to one EC2 in one AZ**; **EFS** = shared file system across AZs; **S3** = object storage.
- **Lambda** = serverless, event-driven, **no servers to manage**, scales automatically.
- **EC2 pricing:** On-Demand (pay by second/hour), Savings Plans/Reserved (1–3 year commitment), Spot (cheap, can be interrupted), Dedicated Host (compliance/licensing).
- **Availability Zone** = one or more data centers in a Region.
- **Well-Architected Framework — 6 pillars:** Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability.
- **Cloud Adoption Framework (CAF) — 6 perspectives:** Business, People, Governance, Platform, Security, Operations.
- **7 migration strategies (7 Rs):** Retire, Retain, Rehost, Relocate, Replatform, Refactor, Repurchase.
- **Support plans (response times):**

| Plan | Technical support | Production down | Business-critical |
| --- | --- | --- | --- |
| Basic | Customer service only | — | — |
| Developer | Business-hours email | < 12 h (system impaired) | — |
| Business | 24×7 phone/chat/email | **< 1 h** | — |
| Enterprise On-Ramp | 24×7 | < 1 h | **< 30 min** |
| Enterprise | 24×7 + TAM | < 1 h | **< 15 min** |

- **Pillar of cost savings:** pay-as-you-go, larger scale = lower unit cost, no upfront capacity buying, benefit from AWS economies of scale.

## 6 · Five-question warm-up (answers below)

1. Which S3 class is best for an archive that is rarely read and can wait hours? → Glacier Flexible Retrieval / Deep Archive.
2. Which service gives a time-ordered record of API calls in your account? → CloudTrail.
3. What does the "Reliability" pillar focus on? → Recovering from failures, scaling, and mitigating disruptions.
4. Which tool sets a budget and sends alerts? → AWS Budgets.
5. In EC2, which option offers up to 90 % discount if the workload can be interrupted? → Spot Instances.

## 7 · More practice (author disclosure)

- Free 8-page sample pack: https://shinnam.gumroad.com/l/2027-free-sample-pack
- AWS CLF-C02 Practice Tests — 200 exam-style questions with detailed explanations, **$3.99**: https://payhip.com/b/f7IaQ
- The Zero-Dollar AI Playbook — 25 documented cases of income built with free AI tools, **$39**: https://payhip.com/b/5wRB6

*Disclosure: I am the author of the books linked above. The questions here are original practice items, not official AWS exam questions.*
