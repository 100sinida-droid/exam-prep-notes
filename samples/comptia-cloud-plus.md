# CompTIA Cloud+ (CV0-004) — Free 10-Question Sample (2027)

> Independent study material by Namho Shin. Not affiliated with or endorsed by CompTIA. All practice questions are original. Always confirm current exam objectives on the official CompTIA website.

10 questions picked from the workbook *CompTIA Cloud+ Practice Tests: 100 Exam-Style Questions & Explanations* — the opening Q1–Q10 (Part 1: Cloud Architecture and Design). Answer them first, then check the answer key and the explanations below.

- Areas: Cloud Architecture and Design (10) / Security (20) / Deployment (20) / Operations (20) / Troubleshooting (30)

## Questions

### Q1 · Cloud deployment models

A healthcare organization requires patient data to remain on infrastructure it controls while also allowing its development team to use publicly hosted services for non-sensitive workloads. Which cloud deployment model best describes this environment?

- **A.** Community cloud
- **B.** Hybrid cloud
- **C.** Public cloud
- **D.** Private cloud

### Q2 · Cloud service models

A startup development team deploys applications using a cloud service that provides pre-built runtime environments, database engines, and API frameworks. The team manages only their application code and data, not the underlying operating system or middleware. Which cloud service model is being used?

- **A.** Infrastructure as a Service (IaaS)
- **B.** Software as a Service (SaaS)
- **C.** Platform as a Service (PaaS)
- **D.** Hardware as a Service (HaaS)

### Q3 · Shared responsibility model

A company migrates its email system from an on-premises Exchange server to a cloud-based email service. Under the shared responsibility model, which security task remains the customer's obligation?

- **A.** Patching the underlying email server software and operating system
- **B.** Maintaining physical security of the data center facilities
- **C.** Managing network hardware, routers, and firewalls at the provider level
- **D.** Configuring multi-factor authentication for user accounts

### Q4 · NIST cloud characteristics

A cloud provider allows customers to automatically provision and deprovision compute resources based on real-time demand, charging them only for the resources actually consumed during the billing period. Which two NIST cloud characteristics are being described?

- **A.** On-demand self-service and measured resource usage
- **B.** Broad network access and resource pooling
- **C.** Rapid elasticity and broad network access
- **D.** Resource pooling and on-demand self-service

### Q5 · Multicloud vs hybrid

An enterprise architect is designing a strategy where the organization uses workloads across several public cloud providers while also maintaining an on-premises data center for legacy applications. Which architectural term best describes this approach?

- **A.** Hybrid cloud
- **B.** Multicloud
- **C.** Community cloud
- **D.** Private cloud

### Q6 · High availability design

A cloud architect needs to design a web application tier that achieves 99.99% uptime. The current architecture uses a single load balancer and a single web server. Which change best addresses the availability requirement?

- **A.** Deploy multiple web servers across multiple availability zones behind a redundant load balancer
- **B.** Implement a single load balancer with a backup web server in the same availability zone
- **C.** Increase the compute capacity of the single web server to handle more concurrent connections
- **D.** Add a second load balancer in the same availability zone as the first load balancer

### Q7 · Fault tolerance vs HA

A financial trading platform must continue processing transactions without interruption even if a server fails mid-transaction. Which design approach is most appropriate for this requirement?

- **A.** Fault tolerance with redundant components that continue processing during failure
- **B.** High availability with automatic failover to a standby server
- **C.** Disaster recovery with periodic failover to a secondary site
- **D.** Load balancing with health checks that redirect traffic away from failed nodes

### Q8 · Capacity planning inputs

A cloud operations team is planning storage capacity for the next fiscal year. They have collected six months of baseline utilization data showing steady growth and project a 20% increase in user count based on the sales forecast. Which approach should the team use to determine the required storage capacity?

- **A.** Allocate double the current storage to account for unexpected growth
- **B.** Analyze baseline utilization trends, apply the growth forecast, and provision with a safety margin
- **C.** Use the current month's storage usage as the capacity for the entire year
- **D.** Request capacity from the cloud provider without any analysis to avoid estimation errors

### Q9 · Auto-scaling policies

A retail company's e-commerce site experiences predictable traffic spikes every Friday evening during its weekly promotional events. The traffic pattern is consistent and repeats on the same schedule. Which auto-scaling policy is most appropriate for this workload?

- **A.** Scheduled scaling that provisions resources in advance based on a known time pattern
- **B.** Predictive scaling based on machine learning analysis of historical patterns
- **C.** Target-tracking scaling that adjusts resources to maintain a CPU utilization threshold
- **D.** Manual scaling where administrators adjust capacity each Friday

### Q10 · Disaster recovery metrics

An organization specifies that its database system must be able to resume operations within one hour of a disaster and that no more than 15 minutes of committed transactions can be lost. Which disaster recovery metrics do these requirements represent?

- **A.** RTO of 15 minutes and RPO of one hour
- **B.** RTO of one hour and RPO of one hour
- **C.** RTO of 15 minutes and RPO of 15 minutes
- **D.** RTO of one hour and RPO of 15 minutes

## Answer key

| Question | Answer |
| --- | --- |
| Q1 | B |
| Q2 | C |
| Q3 | D |
| Q4 | A |
| Q5 | B |
| Q6 | A |
| Q7 | A |
| Q8 | B |
| Q9 | A |
| Q10 | D |

## Explanations

**Q1 — B.** A hybrid cloud combines a private cloud environment with public cloud services, allowing sensitive data to stay on controlled infrastructure while non-sensitive workloads leverage public providers. The organization described needs both controlled and public resources simultaneously. A community cloud is shared among organizations with common concerns but does not include a public component. A public cloud alone cannot guarantee data stays on controlled infrastructure. A private cloud alone cannot provide the public services the development team needs.

**Q2 — C.** Platform as a Service provides runtime environments, database engines, and API frameworks while the customer manages only application code and data. The provider handles the operating system and middleware layers. IaaS would require the customer to manage the operating system themselves. SaaS provides fully managed applications where the customer only uses the software without managing any infrastructure or platform components. Hardware as a Service is not a standard recognized cloud service model.

**Q3 — D.** In a SaaS model like cloud email, the customer is responsible for user-level security controls such as configuring multi-factor authentication, managing access policies, and controlling account permissions. Patching the underlying server software and operating system falls on the provider in a SaaS model. Maintaining physical data center security is always the provider's responsibility. Managing network hardware at the provider level is not a customer task regardless of the service model.

**Q4 — A.** On-demand self-service means customers can provision resources automatically without human interaction. Measured resource usage means the provider meters consumption and charges based on actual usage. Together these describe a system where resources are provisioned automatically and billed by consumption. Broad network access refers to access from any network location, not billing. Resource pooling refers to multi-tenancy, not automatic provisioning. Rapid elasticity refers to scaling up and down, not the billing model.

**Q5 — B.** Multicloud refers to using services from multiple cloud providers, which is the defining characteristic of this scenario where the organization leverages several public cloud providers. While the organization also has an on-premises component, the emphasis on multiple providers makes multicloud the most precise term. Hybrid cloud specifically means combining private and public cloud but does not require multiple public providers. Community cloud involves shared infrastructure among organizations with common needs. Private cloud refers to a single organization's own cloud environment.

**Q6 — A.** Achieving 99.99% uptime requires eliminating single points of failure and distributing across multiple availability zones. Deploying multiple web servers across multiple availability zones behind a redundant load balancer removes the single points of failure at both the load balancing and compute layers. A single availability zone still represents a single point of failure for the entire tier. Increasing capacity of one server does not address the single point of failure. A second load balancer in the same zone does not protect against zone-level outages.

**Q7 — A.** Fault tolerance means the system continues operating without interruption during component failure, which is exactly what a trading platform needs for mid-transaction continuity. High availability with failover provides fast recovery but involves a brief interruption during the failover process. Disaster recovery with periodic failover assumes a major disruption and involves significant downtime. Load balancing redirects traffic but still means the failed node stopped processing, which does not meet the continuous operation requirement.

**Q8 — B.** Effective capacity planning combines baseline utilization trends with growth forecasts and includes a safety margin to handle uncertainty. This data-driven approach ensures resources are sized appropriately for expected demand. Allocating double the current storage is arbitrary and wastes resources. Using current month's usage ignores projected growth entirely. Requesting capacity without analysis defeats the purpose of capacity planning and may result in over-provisioning or under-provisioning.

**Q9 — A.** Scheduled scaling is ideal for predictable, recurring traffic patterns because it provisions resources in advance based on a known schedule. Since the spikes happen every Friday evening at a consistent time, a schedule eliminates the need for reactive scaling or complex analysis. Predictive scaling is better suited for patterns that vary and require machine learning to identify trends. Target-tracking scaling reacts to current metrics and may be too slow for sudden predictable spikes. Manual scaling introduces human delay and error into a process that can be fully automated.

**Q10 — D.** RTO (Recovery Time Objective) is the maximum acceptable time to restore operations after a disaster, which is one hour in this scenario. RPO (Recovery Point Objective) is the maximum acceptable data loss measured as the time between the last backup and the disaster, which is 15 minutes. These are distinct metrics measuring different things: RTO measures downtime, RPO measures data loss. Swapping the values incorrectly assigns the data loss limit to recovery time and vice versa. Using the same value for both metrics ignores the separate requirements stated.

## More practice

- Full workbook *CompTIA Cloud+ Practice Tests: 100 Exam-Style Questions & Explanations* ($3.99): https://payhip.com/b/3a6YI
- All workbooks in the series: https://payhip.com/namhoshin

*I am the author of the workbook linked above. Independent study material — all questions are original.*
