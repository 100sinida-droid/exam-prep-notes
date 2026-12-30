# Microsoft Azure Fundamentals (AZ-900) — Free 10-Question Sample (2027)

> Independent study material by Namho Shin. Not affiliated with or endorsed by Microsoft. All practice questions are original.

10 questions picked from the workbook *Microsoft Azure Fundamentals (AZ-900) Practice Tests 2027: 100 Exam-Style Questions with Detailed Explanations* — covering Cloud Concepts, Azure Architecture & Services, and Azure Management & Governance. Answer them first, then check the answer key and the explanations below.

- Areas: Cloud Concepts (30) / Azure Architecture and Services (40) / Azure Management and Governance (30)

## Questions

### Q1 · Economic Efficiency

A cloud provider operates a large data center with thousands of servers. When a customer needs compute resources, the provider allocates only the amount required at that moment rather than dedicating an entire server. What economic principle allows the provider to offer lower per-unit costs to customers?

- **A.** Economies of scale
- **B.** Vertical integration
- **C.** Supply chain management
- **D.** Total cost of ownership

### Q2 · Azure Resource Groups

A development team has deployed multiple Azure resources including a virtual machine, a storage account, and a virtual network for their application. They want to manage these resources together and apply consistent governance. What is the primary benefit of using Azure Resource Groups in this scenario?

- **A.** Resource groups automatically replicate resources across multiple Azure regions
- **B.** Resource groups allow related resources to be managed, deployed, and tagged as a single unit
- **C.** Resource groups eliminate the need for Azure role-based access control
- **D.** Resource groups reduce the overall cost of Azure resources by consolidating billing

### Q3 · Azure Cost Optimization

An organization is experiencing high Azure costs due to underutilized virtual machines and on-demand pricing for long-running workloads. Which strategy would most directly reduce their costs?

- **A.** Enabling Azure Advisor security recommendations
- **B.** Migrating all workloads to a single large virtual machine
- **C.** Purchasing reserved instances for predictable workloads and right-sizing overprovisioned VMs
- **D.** Increasing the number of subscriptions to spread costs

### Q4 · Shared Responsibility Model

A company is migrating its applications from an on-premises data center to Azure. The security team needs to understand which security tasks remain the customer's responsibility regardless of whether the company uses IaaS, PaaS, or SaaS. Which task is always the customer's responsibility in the shared responsibility model?

- **A.** Securing the physical data center facilities
- **B.** Maintaining the network hardware and cabling
- **C.** Ensuring the hypervisor isolates virtual machines from other tenants
- **D.** Managing identity and access to the cloud resources

### Q5 · Azure Networking Fundamentals

A company deploys a virtual network in Azure that contains two subnets: one for web servers and one for application servers. The company wants to block inbound traffic from the internet to the application subnet while still allowing outbound web requests from those servers. Which Azure component should the company use to accomplish this?

- **A.** Azure Firewall with application-layer rules
- **B.** An Azure ExpressRoute private peering connection
- **C.** A network security group (NSG) associated with the application subnet
- **D.** A private IP address range reserved within the virtual network address space

### Q6 · Azure Monitoring Tools

A development team needs to monitor the end-to-end performance and availability of a web application running in Azure, including request rates, response times, and exception tracking. Which Azure service is specifically designed for this purpose?

- **A.** Azure Monitor
- **B.** Azure Application Insights
- **C.** Azure Advisor
- **D.** Azure Policy

### Q7 · Private Cloud Use Cases

A hospital is migrating patient records to the cloud but must ensure that no external party can access the data and that the infrastructure meets strict regulatory compliance requirements. Which deployment model should the hospital most likely choose?

- **A.** Public cloud
- **B.** Community cloud
- **C.** Hybrid cloud
- **D.** Private cloud

### Q8 · Azure Blob Storage

A media company stores millions of video files in Azure Blob Storage. Files accessed frequently are needed immediately, while older files only need to be retrieved occasionally. The company wants to automatically move data between tiers based on age to reduce costs without manual intervention. Which feature should the company use?

- **A.** Azure Disk Storage with automatic tiering policies
- **B.** Azure Files with a provisioned SSD caching tier
- **C.** Blob storage lifecycle management rules based on blob age or last-modified date
- **D.** Blob storage access control lists (ACLs) applied at the container level

### Q9 · Azure Log Analytics

A company wants to collect and query log data from both Azure resources and their on-premises servers using a single centralized log analysis platform that supports cross-workspace queries. Which Azure service should they use?

- **A.** Azure Application Insights
- **B.** Azure Monitor
- **C.** Azure Log Analytics
- **D.** Azure Event Hub

### Q10 · Measured Consumption

A company uses Azure virtual machines only during business hours and shuts them down at night. They pay only for the hours the VMs were running. Which cloud characteristic ensures they are billed this way?

- **A.** Measured consumption
- **B.** Rapid elasticity
- **C.** Broad network access
- **D.** On-demand self-service

## Answer key

| Question | Answer |
| --- | --- |
| Q1 | A |
| Q2 | B |
| Q3 | C |
| Q4 | D |
| Q5 | C |
| Q6 | B |
| Q7 | D |
| Q8 | C |
| Q9 | C |
| Q10 | A |

## Explanations

**Q1 — A.** Economies of scale allow cloud providers to purchase hardware, networking, and energy in bulk quantities, reducing the per-unit cost that can be passed to customers. Because providers serve many customers simultaneously, they can allocate resources dynamically and pass savings through consumption-based pricing. Vertical integration refers to a company controlling multiple stages of a supply chain, which is not the principle that drives cloud pricing. Supply chain management deals with the procurement and flow of goods, not the cost-sharing model of cloud computing. Total cost of ownership is an analytical framework for evaluating all costs over time, not a pricing principle.

**Q2 — B.** Azure Resource Groups provide a logical container that allows related resources to be managed together, deployed with templates, and tagged consistently. Resource groups do not replicate resources across regions; that requires specific services like Azure Backup or geo-replication. Resource groups do not eliminate RBAC; they actually help apply RBAC at the group level. Resource groups organize resources but do not inherently reduce costs or consolidate billing.

**Q3 — C.** Reserved instances provide significant discounts for committed, predictable workloads, and right-sizing ensures VMs are not overprovisioned, both directly reducing costs. Enabling Azure Advisor security recommendations improves security posture but does not optimize spending. Migrating all workloads to a single large VM would likely increase costs and reduce scalability. Increasing subscriptions does not reduce actual Azure spending; it only changes how costs are organized.

**Q4 — D.** Managing identity and access to cloud resources is always the customer's responsibility across all deployment models in the shared responsibility model, regardless of whether they use IaaS, PaaS, or SaaS. The customer controls who has access and what permissions they hold. Securing physical data center facilities is the provider's responsibility. Maintaining network hardware and cabling is managed by the cloud provider. Ensuring hypervisor isolation between tenants is a provider-level security control that customers cannot influence.

**Q5 — C.** Network security groups (NSGs) act as stateful firewalls that filter inbound and outbound traffic at the subnet or network-interface level, making them ideal for blocking unwanted inbound traffic to a specific subnet. Azure Firewall is a centralized, cloud-native firewall designed for broader network-level protection and is not the simplest tool for subnet-level filtering. ExpressRoute provides private connectivity to Microsoft, not traffic filtering between subnets. Reserving a private IP range does not control traffic flow or block connections.

**Q6 — B.** Azure Application Insights is specifically designed for monitoring application performance, including request rates, response times, exception tracking, and dependency analysis. Azure Monitor is a broader platform for collecting and analyzing metrics and logs across all Azure resources, but Application Insights is the specialized tool for application-level monitoring. Azure Advisor provides optimization recommendations, not real-time application monitoring. Azure Policy enforces compliance rules and is not a monitoring tool.

**Q7 — D.** A private cloud gives the hospital exclusive control over its infrastructure, ensuring that patient data is never shared with other organizations and that compliance requirements can be fully enforced. A public cloud shares hardware among many tenants, which may conflict with strict healthcare regulations. A community cloud is shared among a group of like-minded organizations, still introducing external access. A hybrid cloud includes public components, which would not satisfy the requirement that no external party can access the data.

**Q8 — C.** Blob storage lifecycle management rules automatically transition blobs between access tiers (Hot, Cool, Archive) based on criteria such as age or last-modified date, eliminating the need for manual intervention. Azure Disk Storage is a block-level service for virtual machines, not an object storage service with access tiers. Azure Files provides file-level sharing via SMB, not the object-level tiering described in the scenario. Access control lists manage permissions, not data movement between storage tiers.

**Q9 — C.** Azure Log Analytics (part of Azure Monitor) collects, stores, and analyzes log data from Azure resources and on-premises environments through agents and data connectors. It supports querying across multiple workspaces using Log Analytics queries. Azure Application Insights focuses on application performance monitoring rather than general log aggregation. Azure Monitor is the broader platform, but Log Analytics is the specific service for centralized log analysis. Azure Event Hub is designed for event streaming, not log querying.

**Q10 — A.** Measured consumption is the cloud characteristic where providers meter and bill customers based on actual resource usage rather than a fixed monthly capacity. The company pays only for the hours the VMs ran, which is pay-per-use billing. Rapid elasticity describes scaling resources up or down, not the billing model. Broad network access relates to device and location independence. On-demand self-service describes automated provisioning, not usage-based billing.

## More practice

- Free 10-question sample (PDF, $0+): https://shinnam.gumroad.com/l/azure-az-900-practice-tests-2027-free-sample
- Full workbook *Microsoft Azure Fundamentals (AZ-900) Practice Tests 2027: 100 Exam-Style Questions with Detailed Explanations* ($3.99): https://payhip.com/b/jXb5I
- All workbooks in the series: https://payhip.com/namhoshin

*I am the author of the workbook linked above. Independent study material — all questions are original.*