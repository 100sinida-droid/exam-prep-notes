# AWS CLF-C02 — 60-Term Cheat Sheet (2027)

> Independent study material by Namho Shin. Not affiliated with or endorsed by the exam owner. All practice questions are original.

60 high-yield topics from the workbook *AWS Certified Cloud Practitioner (CLF-C02) Practice Tests 2027: 200 Exam-Style Questions with Detailed Explanations* — cover the right column and say it out loud.

| # | Term | What to remember |
| --- | --- | --- |
| 1 | Pay-as-you-go pricing | The AWS Cloud value proposition: paying only for what you use (pay-as-you-go) versus large upfront capital investment |
| 2 | Elasticity of resources | Benefit of elasticity: scaling resources up or down automatically to match demand |
| 3 | High availability and fault tolerance | Benefit of high availability and fault tolerance: continuing to operate despite component failure |
| 4 | Cloud agility and experimentation | Benefit of agility: ability to experiment and bring new products to market faster with minimal upfront cost |
| 5 | Global reach and low latency | Benefit of global reach: deploying an application close to users in multiple countries quickly |
| 6 | Speed of deployment | Benefit of speed of deployment: provisioning infrastructure in minutes instead of weeks |
| 7 | No need to guess capacity | Benefit of no need to guess capacity: eliminating the risk of over-provisioning or under-provisioning |
| 8 | CapEx to OpEx transformation | Benefit of trading capital expense for variable expense (CapEx to OpEx) |
| 9 | Economy of scale for customers | Benefit of economy of scale as seen by customers: AWS's scale lowers per-unit costs passed on as lower pricing |
| 10 | Undifferentiated heavy lifting | Benefit of stopping spending money running and maintaining data centers (undifferentiated heavy lifting) |
| 11 | Multi-AZ High Availability | High availability across multiple Availability Zones (a single-AZ app versus multi-AZ deployment) |
| 12 | Scalability vs Elasticity | Scalability versus elasticity: distinguishing planned scaling capacity from automatic demand matching |
| 13 | Speed to Market | Speed to market and rapid global deployment of workloads |
| 14 | Disaster Recovery | Disaster recovery and business continuity benefits of the AWS global infrastructure |
| 15 | Variable Expense | Cloud computing benefit for a startup with unpredictable traffic (variable expense, no upfront purchase) |
| 16 | Operational Excellence Pillar | Well-Architected Framework: operational excellence pillar |
| 17 | Security Pillar | Well-Architected Framework: security pillar |
| 18 | Reliability Pillar | Well-Architected Framework: reliability pillar |
| 19 | Performance Efficiency Pillar | Well-Architected Framework: performance efficiency pillar |
| 20 | Cost and Sustainability Pillars | Well-Architected Framework: cost optimization and sustainability pillars |
| 21 | Undifferentiated Heavy Lifting | Well-Architected Framework design principle: stop spending money on undifferentiated heavy lifting |
| 22 | Least Privilege Access | Well-Architected Framework design principle: implement a strong identity foundation / enforce least privilege |
| 23 | Infrastructure as Code | Well-Architected Framework design principle: automate to go faster (automation and IaC) |
| 24 | Disaster Recovery Testing | Well-Architected Framework design principle: test recovery procedures / anticipate failure |
| 25 | Data-Driven Architecture | Well-Architected Framework design principle: make architectural decisions driven by data / data-driven architecture |
| 26 | Security and Privacy Trade-offs | Well-Architected Framework design principle: be aware of security and privacy trade-offs |
| 27 | Cost Optimization | Well-Architected Framework design principle: optimize for cost / measure efficiency and costs against business outcomes |
| 28 | Sustainability Pillar | Choosing the right pillar for a stated requirement (e.g., which pillar focuses on minimizing environmental impacts) |
| 29 | Six Well-Architected Pillars | Well-Architected Tool and the Well-Architected Framework: what the six pillars represent |
| 30 | AWS CAF Six Perspectives | AWS Cloud Adoption Framework (AWS CAF): the six perspectives and what they cover (business, people, governance, platform, security, operations) |
| 31 | CAF Platform Perspective | AWS CAF: which perspective focuses on platforms and workloads migration (platform perspective) |
| 32 | Defining Business Outcomes | Cloud adoption strategy: defining business outcomes and aligning stakeholders before migration |
| 33 | Rehost Migration Strategy | Migration strategy: rehost (lift-and-shift) |
| 34 | Replatform Migration Strategy | Migration strategy: replatform (lift, tinker and shift, e.g., moving a database to Amazon RDS) |
| 35 | Refactor vs Repurchase | Migration strategy: refactor / re-architect versus repurchase (drop and shop) |
| 36 | Retain Retire Relocate | Migration strategy: retain, retire and relocate (6 Rs) |
| 37 | Migration Assessment Tools | Migration resources: AWS Migration Hub, AWS Application Discovery Service, AWS Migration Evaluator (business case/assessment) |
| 38 | Database Migration Services | Migration of databases: AWS Database Migration Service (AWS DMS) and AWS Schema Conversion Tool (AWS SCT) |
| 39 | Repurchase (Drop and Shop) | Migration strategy: repurchase (drop and shop) |
| 40 | Fixed vs Variable Costs | Fixed costs versus variable costs when moving to the cloud |
| 41 | On-Premises Cost Elimination | On-premises costs that disappear: hardware refresh, data center power, cooling, facility, and operational staff |
| 42 | Rightsizing Instances | Rightsizing: matching instance types and sizes to actual workload needs to reduce cost |
| 43 | Automation Benefits | Benefits of automation in cloud economics (reduced manual effort, fewer human errors) |
| 44 | Economies of Scale | Economies of scale: how AWS's large-scale infrastructure reduces customer costs |
| 45 | BYOL Licensing | Licensing strategies: Bring Your Own License (BYOL) versus license-included instances |
| 46 | BYOL Use Cases | BYOL use cases: reusing existing software licenses from an on-premises environment (e.g., Dedicated Hosts) |
| 47 | Cloud vs Purchase Cost | Financial impact comparison: buying physical servers for a 3-year project versus using cloud resources that can be turned off |
| 48 | AWS Security of Cloud | Shared responsibility model: AWS responsibilities (security OF the cloud) |
| 49 | Customer Security in Cloud | Shared responsibility model: customer responsibilities (security IN the cloud) |
| 50 | Physical Data Center Security | Shared responsibility: who is responsible for physical security of data center facilities (AWS) |
| 51 | EC2 Guest OS Patching | Shared responsibility: customer responsibility for guest OS patching on Amazon EC2 |
| 52 | RDS Shared Responsibility | Shared responsibility shifts: Amazon RDS — who patches the database engine (AWS) versus who manages credentials and data |
| 53 | Lambda Shared Responsibility | Shared responsibility shifts: AWS Lambda — customer responsibility is code, IAM, and data; AWS manages the runtime, OS and infrastructure |
| 54 | S3 Shared Responsibility | Shared responsibility: Amazon S3 — who manages bucket policies, ACLs and access configuration (customer) versus durability of the service (AWS) |
| 55 | Data Encryption Responsibility | Shared responsibility for data encryption: customer choice/responsibility for encrypting data in the cloud |
| 56 | Shared Controls Patch Management | Shared controls: patch management, configuration management, awareness and training (both AWS and customer) |
| 57 | Account Access Protection | Who is responsible for preventing unauthorized access to the customer's AWS account (the customer) |
| 58 | Network Traffic Security | Shared responsibility for network traffic in a VPC: customer responsible for security groups, network ACLs, and traffic routing |
| 59 | IAM Shared Responsibility | Shared responsibility for IAM: customer responsible for defining users, permissions, and credential rotation |
| 60 | Managed Service Responsibility | Shared responsibility for managed service (e.g., Amazon S3, DynamoDB) versus self-managed service on EC2 |

## More practice

- Free 10-question sample ($0+): https://shinnam.gumroad.com/l/aws-clf-c02-practice-tests-2027-free-sample
- Full workbook: https://payhip.com/namhoshin

*I am the author of the workbook linked above.*