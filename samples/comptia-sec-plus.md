# CompTIA Security+ (SY0-701) — Free 10-Question Sample (2027)

> Independent study material by Namho Shin. Not affiliated with or endorsed by CompTIA. All practice questions are original.

10 questions picked from the workbook *CompTIA Security+ (SY0-701) Practice Tests 2027: 200 Exam-Style Questions with Detailed Explanations* — one spread across each SY0-701 domain. Answer them first, then check the answer key and the explanations below.

- Areas: General Security Concepts (20) / Threats, Vulnerabilities & Mitigations (40) / Security Architecture (40) / Security Operations (60) / Security Program Management & Oversight (40)

## Questions

### Q1 · CIA triad — integrity

A system administrator notices that the SHA-256 hash of a critical configuration file has changed unexpectedly. Which aspect of the CIA triad is most likely at risk?

- **A.** Availability, because the file might be corrupted and unreadable
- **B.** Confidentiality, because the configuration may contain sensitive data
- **C.** Accountability, because the change cannot be traced to a specific user
- **D.** Integrity, because the file may have been modified without authorization

### Q2 · Phishing variants

A security analyst receives a report that an email was sent to the organization's CFO containing a fraudulent invoice request that appeared to come from a known business partner. Which type of phishing attack is this?

- **A.** Phishing
- **B.** Whaling
- **C.** Spear phishing
- **D.** Smishing

### Q3 · CASB

A security analyst has been asked to implement a solution that provides visibility into all SaaS application usage, enforces data loss prevention policies on cloud data, and can control which users can access specific cloud services. Which technology best fits this requirement?

- **A.** Secure web gateway (SWG)
- **B.** Firewall-as-a-Service (FWaaS)
- **C.** Zero Trust Network Access (ZTNA)
- **D.** Cloud Access Security Broker (CASB)

### Q4 · SIEM

A security operations center is deploying a SIEM solution. Which of the following capabilities is the defining characteristic that distinguishes a SIEM from a basic log management tool?

- **A.** The ability to store logs for long-term retention and compliance auditing
- **B.** The ability to parse and index log files for keyword searching
- **C.** The ability to forward logs to a centralized storage location
- **D.** The ability to correlate events from multiple sources and generate real-time alerts based on detection rules

### Q5 · Security program elements

A security program manager notices that the organization's security program collects metrics and reviews incidents and audit findings, but never uses them to make iterative enhancements that strengthen the program over time. Which element of a security program is MOST lacking?

- **A.** Monitoring
- **B.** Risk management
- **C.** Continuous improvement
- **D.** Security awareness training

### Q6 · Zero Trust

An organization is transitioning to a zero trust architecture. Which of the following principles is MOST central to the zero trust model?

- **A.** Trusting all users once they have connected to the corporate network
- **B.** Requiring users to authenticate only when accessing resources from outside the network
- **C.** Verifying every request explicitly regardless of the user's location or network
- **D.** Granting broad access to trusted administrators to simplify management

### Q7 · Malware overview

A security analyst is reviewing malware classifications. Which type of malware is designed to replicate itself across a network without requiring user interaction or modifying existing files?

- **A.** Virus
- **B.** Worm
- **C.** Trojan horse
- **D.** Ransomware

### Q8 · Network segmentation and DMZ

A security architect is redesigning a data center network to reduce the risk of lateral movement after a single endpoint is compromised. The architect wants to enforce communication policies at the individual workload level rather than at broader network zones. Which of the following is the BEST approach?

- **A.** Implementing a DMZ with firewalls separating the web tier from the database tier
- **B.** Deploying microsegmentation with host-based or hypervisor-level policies that restrict traffic between individual workloads
- **C.** Creating VLANs to separate the finance, HR, and engineering subnets from one another
- **D.** Using a single flat network with a perimeter firewall to control all inbound and outbound traffic

### Q9 · Patch management

A system administrator receives an emergency patch for a critical remote code execution vulnerability affecting servers in the production environment. The patch has not yet been tested in a staging environment. Which approach should the administrator take to balance security and operational stability?

- **A.** Deploy the patch to production immediately since it is an emergency update
- **B.** Test the patch in a staging environment first, then deploy to production
- **C.** Skip the patch entirely until the next scheduled maintenance window
- **D.** Deploy the patch to a single production server and monitor for issues

### Q10 · Vendor assessment and due diligence

An organization is onboarding a new cloud service provider that will host sensitive customer data. Before signing a contract, the security team wants to evaluate the vendor's security posture. Which of the following is the MOST appropriate tool for this purpose during due diligence?

- **A.** A completed security questionnaire that the vendor answers and the organization reviews
- **B.** A penetration test performed by the organization's red team against the vendor's production environment
- **C.** A vulnerability scan run by the organization against the vendor's public-facing IP addresses
- **D.** A penetration test performed by the vendor's own team and shared with the organization

## Answer key

| Question | Answer |
| --- | --- |
| Q1 | D |
| Q2 | B |
| Q3 | D |
| Q4 | D |
| Q5 | C |
| Q6 | C |
| Q7 | B |
| Q8 | B |
| Q9 | B |
| Q10 | A |

## Explanations

**Q1 — D.** Integrity ensures that data has not been altered or modified by unauthorized parties. A changed hash value indicates the file's contents differ from what was previously verified, signaling potential unauthorized modification. Availability concerns whether the system is accessible and functional, not whether data has been tampered with. Confidentiality focuses on preventing unauthorized disclosure, which is not the concern when a hash mismatch is detected. Accountability relates to tracing actions to individuals, which is a related concept but not the CIA triad element directly at risk.

**Q2 — B.** Whaling specifically targets high-level executives such as a CFO, CEO, or other C-suite personnel, often using convincing scenarios like fraudulent wire transfers. General phishing casts a wide net targeting many users indiscriminately. Spear phishing targets a specific individual or small group using personalized information, but whaling is the more precise term for executive targeting. Smishing involves phishing via SMS messages, not email.

**Q3 — D.** A CASB sits between users and cloud applications, providing visibility into SaaS usage, enforcing DLP policies, and controlling application access based on organizational policy. A secure web gateway filters web traffic but does not provide deep integration with SaaS application APIs for granular policy enforcement. Firewall-as-a-Service controls network-level traffic but lacks the application-layer awareness needed for SaaS-specific DLP. Zero Trust Network Access focuses on identity-based access to applications rather than comprehensive cloud security policy enforcement and visibility.

**Q4 — D.** The defining characteristic of a SIEM is its ability to correlate events from multiple sources and generate real-time alerts based on detection rules. This correlation capability transforms raw logs into actionable security intelligence. Storing logs for retention is a basic log management function. Parsing and indexing for keyword searching is also a log management capability. Forwarding logs to centralized storage is a collection function that any basic logging solution can perform.

**Q5 — C.** Continuous improvement is the program element that uses lessons learned, metrics and audit findings to make iterative enhancements over time; without it, the program never gets stronger. Monitoring collects and observes data but does not itself change the program, risk management identifies and treats risks, and security awareness training educates users. The scenario stresses the missing feedback loop of improvement, so continuous improvement is the BEST fit.

**Q6 — C.** Zero trust operates on the principle of 'never trust, always verify,' meaning every request must be explicitly authenticated and authorized regardless of where it originates. This eliminates the assumption that being on a trusted network grants implicit access. Trusting all users once connected to the corporate network is the opposite of zero trust, which assumes breach and requires continuous verification. Requiring authentication only for external access still relies on perimeter-based trust, which zero trust explicitly rejects. Granting broad access to administrators contradicts the least privilege principle that underpins zero trust.

**Q7 — B.** A worm is a self-replicating malware that spreads autonomously across networks without user action or file modification, distinguishing it from other malware types. A virus attaches to host files and requires user action to propagate. A Trojan horse disguises itself as legitimate software and relies on social engineering for execution. Ransomware encrypts data and demands payment, not network self-replication.

**Q8 — B.** Microsegmentation enforces security policies at the individual workload or host level, which directly limits lateral movement within a network by preventing a compromised system from communicating with unrelated workloads. Creating VLANs to separate finance, HR, and engineering subnets provides zone-level isolation but still allows lateral movement within a zone. Implementing a DMZ with firewalls separating tiers protects external-facing resources but does not address internal lateral movement between workloads. Using a single flat network with a perimeter firewall provides the weakest security posture because all systems can reach one another once the perimeter is breached.

**Q9 — B.** Testing in staging first allows verification that the patch does not break production systems while still addressing the critical vulnerability promptly. Deploying immediately to production risks system instability. Skipping the patch leaves a critical vulnerability unaddressed. Deploying to a single server is a partial canary approach but still risks production impact without prior validation in a controlled environment.

**Q10 — A.** During vendor due diligence, a standardized security questionnaire (such as one aligned with SOC 2, ISO 27001, or a custom framework) is the most appropriate tool because it systematically gathers information about the vendor's controls, policies, and practices. A penetration test against the vendor's production environment without authorization would be illegal and inappropriate. A vulnerability scan of the vendor's public IPs without consent also raises legal and contractual concerns. A pen test performed by the vendor's own team and shared is self-reported and may lack independent validation, but it is not the primary due diligence instrument.

## More practice

- Free 10-question sample (PDF, $0+): https://shinnam.gumroad.com/l/comptia-sec-plus-practice-tests-2027-free-sample
- Full workbook *CompTIA Security+ (SY0-701) Practice Tests 2027: 200 Exam-Style Questions with Detailed Explanations* ($3.99): https://payhip.com/b/WdG2Q
- CompTIA Security+ & Network+ Dual Bundle ($5.99): https://payhip.com/b/iSMk7
- All workbooks in the series: https://payhip.com/namhoshin

*I am the author of the workbook linked above. Independent study material — all questions are original.*