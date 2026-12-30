# CISSP Practice Tests 2027 — Free 10-Question Sample (2027)

> Independent study material by Namho Shin. Not affiliated with or endorsed by (ISC)². All practice questions are original.

10 questions picked from the workbook *CISSP Practice Tests 2027: 100 Exam-Style Questions Across All 8 Domains with Detailed Explanations* — spread across all eight CISSP domains. Answer them first, then check the answer key and the explanations below.

- Areas: Security and Risk Management (20) / Asset Security (10) / Security Architecture and Engineering (10) / Communication and Network Security (10) / Identity and Access Management (10) / Security Assessment and Testing (10) / Security Operations (20) / Software Development Security (10)

## Questions

### Q1 · CIA Integrity

A database administrator wants to ensure that financial transaction records have not been altered after being committed to the database. Which mechanism most directly supports this integrity objective?

- **A.** Applying digital signatures to transaction logs
- **B.** Implementing role-based access controls
- **C.** Using symmetric encryption for stored records
- **D.** Deploying a load balancer across multiple servers

### Q2 · Data Ownership

An organization is developing a data governance program. Which of the following is the most critical first step in establishing legal and operational responsibility for data assets?

- **A.** Creating a data classification policy to standardize sensitivity labels
- **B.** Identifying and formally assigning data owners for each data asset
- **C.** Implementing role-based access controls across all systems
- **D.** Deploying a data loss prevention tool to monitor data movement

### Q3 · Defense in Depth

A defense-in-depth strategy for a financial institution's payment processing environment requires which of the following approaches?

- **A.** Implementing a single hardened perimeter firewall with advanced threat detection capabilities
- **B.** Concentrating all security controls within the data center to simplify management and reduce costs
- **C.** Deploying multiple overlapping security controls that provide redundancy and diversity across physical, logical, and administrative layers
- **D.** Relying exclusively on network-level encryption to protect data in transit between all tiers

### Q4 · Network Segmentation

An organization needs to isolate its payment processing servers from the general corporate network to reduce the attack surface. Which network architecture technique BEST achieves this goal?

- **A.** Placing all servers on a single broadcast domain with host-based firewalls
- **B.** Using a flat network with default gateway routing to separate traffic
- **C.** Deploying IDS sensors on each server to monitor lateral movement
- **D.** Implementing VLANs with dedicated subnets and firewall rules between segments

### Q5 · Authentication Factors

A security analyst is reviewing authentication methods used by an organization. Which of the following correctly classifies a smart card reader as an authentication factor?

- **A.** Something you know, because the card contains information the user memorized
- **B.** Something you have, because the user possesses the physical card
- **C.** Something you are, because the card stores biometric data
- **D.** Something you use, because the card is a network device

### Q6 · Incident Response Plan

During an active security incident, the organization's incident response team identifies that a compromised server is actively exfiltrating data. The team's immediate priority should be which phase of the incident response lifecycle?

- **A.** Containment
- **B.** Eradication
- **C.** Recovery
- **D.** Detection

### Q7 · Business Continuity

A financial services firm wants to ensure that its payment processing systems remain available during a regional power outage. Which of the following is the MOST important element of the business continuity plan for this scenario?

- **A.** Including a detailed inventory of all IT assets and their depreciation values
- **B.** Identifying critical business functions and establishing alternate processing arrangements with defined activation criteria
- **C.** Documenting the chain of command for IT staff during non-critical outages
- **D.** Scheduling annual tabletop exercises that focus exclusively on natural disasters

### Q8 · Secure SDLC

A software development manager wants to reduce the cost of remediating security defects late in the release cycle. Which approach best integrates security into the entire development lifecycle?

- **A.** Hire a penetration testing firm to audit the application after each major release milestone
- **B.** Shift all security testing to the pre-production environment so developers are not distracted during coding
- **C.** Require the development team to obtain a third-party security certification before the product ships
- **D.** Adopt a Security Development Lifecycle (SDL) that embeds security requirements, threat modeling, code reviews, and security testing at every phase

### Q9 · Risk Management

A risk analyst is calculating the annualized loss expectancy (ALE) for a server that is exposed to a single threat. The threat has an annualized rate of occurrence (ARO) of 0.5 and a single loss expectancy (SLE) of $200,000. What is the ALE?

- **A.** $100,000
- **B.** $10,000
- **C.** $400,000
- **D.** $50,000

### Q10 · Retention Schedules

A company is implementing a records retention schedule. Which of the following is the most important factor that should drive the minimum retention period for a specific category of business records?

- **A.** The storage cost of maintaining the records on available infrastructure
- **B.** The operational preference of the business unit that generates the records
- **C.** The technical capability of the organization's archival system
- **D.** The legal and regulatory requirements applicable to the records

## Answer key

| Question | Answer |
| --- | --- |
| Q1 | A |
| Q2 | B |
| Q3 | C |
| Q4 | D |
| Q5 | B |
| Q6 | A |
| Q7 | B |
| Q8 | D |
| Q9 | A |
| Q10 | D |

## Explanations

**Q1 — A.** Integrity ensures data has not been improperly modified, and digital signatures provide cryptographic proof of data authenticity and detect any post-commitment alterations. Role-based access controls restrict who can access data but do not detect modifications that have already occurred. Symmetric encryption protects confidentiality rather than verifying that records remain unaltered. Load balancers distribute traffic for availability purposes and offer no integrity verification.

**Q2 — B.** Establishing legal and operational responsibility begins with formally assigning data owners who have the authority to make decisions about data usage, access, and protection. Without identified owners, accountability cannot be enforced. Creating a classification policy is important but depends on knowing who owns the data to be classified. Implementing access controls and deploying monitoring tools are operational measures that come after ownership is established. Data governance frameworks such as DAMA and COBIT emphasize that ownership assignment is foundational to all other governance activities.

**Q3 — C.** Defense in depth is the principle of layering multiple, diverse security controls so that if one control fails, others provide continued protection. This approach spans physical, logical, and administrative boundaries, creating redundancy and increasing the effort required for an attacker to compromise the system. Relying on a single hardened perimeter firewall creates a single point of failure and does not address internal threats. Concentrating all controls in one location ignores the need for layered protection across the entire environment. Depending solely on network-level encryption leaves physical, host, and application layers unprotected.

**Q4 — D.** VLANs create logical network segments that isolate traffic at Layer 2, while dedicated subnets enforce Layer 3 boundaries. Combined with firewall rules, this provides strong isolation between payment servers and general corporate resources. A single broadcast domain with host-based firewalls still allows potential lateral movement within the same segment. A flat network with default gateway routing provides no meaningful separation between hosts. IDS sensors are detective controls that monitor but do not prevent unauthorized access between segments.

**Q5 — B.** A smart card is classified as 'something you have' because authentication depends on the user physically possessing the card. The card itself does not require the user to know information, nor does it rely on biometric characteristics of the person. Classifying it as 'something you know' is incorrect because the card is a physical token, not memorized data. Describing it as 'something you are' is wrong because the card does not verify a biometric trait. Calling it 'something you use' is not a standard authentication factor category in the CISSP framework.

**Q6 — A.** Containment is the correct phase because once an active threat is identified and data is being exfiltrated, the immediate priority is to limit the scope and impact of the incident by isolating affected systems. Eradication focuses on removing the threat from the environment but comes after containment. Recovery involves restoring systems to normal operations and occurs later in the lifecycle. Detection is the phase where the incident is first identified, which has already occurred at this point.

**Q7 — B.** Business continuity planning centers on identifying critical business functions and the alternate arrangements needed to maintain them during disruptions. Payment processing is a critical function, so the plan must define when and how alternate processing activates. An asset inventory with depreciation is a financial reporting concern, not continuity. Chain of command for non-critical outages does not protect essential operations. Tabletop exercises limited to natural disasters ignore other disruption vectors.

**Q8 — D.** The Security Development Lifecycle (SDL) embeds security activities—threat modeling, secure coding standards, code reviews, and security testing—into every phase of the SDLC, catching defects early when they are cheapest to fix. Hiring a penetration testing firm only after each major release delays detection of defects to late in the cycle, which is the exact problem the manager wants to solve. Moving all security testing to pre-production still leaves coding-phase defects undetected and does not integrate security into the development process itself. Requiring a third-party certification is a point-in-time audit that does not address ongoing secure development practices.

**Q9 — A.** ALE is calculated by multiplying the SLE by the ARO: $200,000 × 0.5 = $100,000. The value of $400,000 would result from incorrectly multiplying SLE by 2 or misapplying the formula. The value of $50,000 might arise from dividing SLE by 4 or using an incorrect ARO. The value of $10,000 could come from a decimal placement error or using the wrong loss expectancy figure.

**Q10 — D.** Retention schedules must be grounded in legal and regulatory requirements because these establish the minimum and maximum timeframes that records must be kept. Failure to meet these requirements can result in spoliation of evidence, regulatory penalties, or inability to defend legal claims. Storage costs are an operational consideration that can influence retention decisions but cannot override legal mandates. Business unit preferences and technical capabilities are secondary factors that should be evaluated within the boundaries set by legal and regulatory obligations.

## More practice

- Free 10-question sample (PDF, $0+): https://shinnam.gumroad.com/l/cissp-practice-tests-2027-free-sample
- Full workbook *CISSP Practice Tests 2027: 100 Exam-Style Questions Across All 8 Domains with Detailed Explanations* ($3.99): https://payhip.com/b/pPjNa
- All workbooks in the series: https://payhip.com/namhoshin

*I am the author of the workbook linked above. Independent study material — all questions are original.*