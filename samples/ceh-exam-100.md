# Certified Ethical Hacker (CEH) — Free 10-Question Sample (2027)

> Independent study material by Namho Shin. Not affiliated with or endorsed by EC-Council. CEH is a trademark of EC-Council. All practice questions are original; the techniques described are for authorized security testing and education only.

10 questions picked from the workbook *The Ethical Hacker: 100 Questions on Reconnaissance, Scanning, Attacks and Countermeasures (CEH)* — the opening Q1–Q10 (Part 1: Ethical Hacking Fundamentals and Footprinting). Answer them first, then check the answer key and the explanations below.

- Areas: Ethical Hacking Fundamentals and Footprinting (20) / Scanning Networks and Enumeration (20) / System Hacking, Malware and Sniffing (20) / Web, Wireless, Mobile and Cloud Attacks (20) / Cryptography, PKI, Incident Response and Countermeasures (20)

## Questions

### Q1 · CIA triad

An attacker gains unauthorized write access to a corporate database and alters salary figures in employee records. Which element of the CIA triad has been directly compromised?

- **A.** Confidentiality
- **B.** Integrity
- **C.** Availability
- **D.** Authenticity

### Q2 · Hacking methodology phases

A penetration tester has just completed identifying live hosts and open ports on a target network. According to the CEH hacking methodology, which phase comes next?

- **A.** Covering Tracks
- **B.** Reconnaissance
- **C.** Maintaining Access
- **D.** Gaining Access

### Q3 · White hat vs black hat

A security consultant signs a contract with a corporation, performs authorized penetration testing within the defined scope, and reports findings to management. How is this individual classified?

- **A.** Gray hat hacker
- **B.** White hat hacker
- **C.** Black hat hacker
- **D.** Script kiddie

### Q4 · Gray hat hacker

A security researcher discovers a critical vulnerability in a company's web application without having authorization to test it, then sends a responsible disclosure notice to the vendor. Which category best describes this individual?

- **A.** Black hat hacker
- **B.** White hat hacker
- **C.** Gray hat hacker
- **D.** Ethical hacker

### Q5 · Penetration testing types

A penetration testing firm is hired to evaluate a company's external network security. The testers are given no network diagrams, no system documentation, and no credentials. Which type of testing is being performed?

- **A.** White-box testing
- **B.** Gray-box testing
- **C.** Targeted testing
- **D.** Black-box testing

### Q6 · Risk assessment formula

An organization identifies two vulnerabilities. Vulnerability A has a likelihood of 0.3 and an impact of 8. Vulnerability B has a likelihood of 0.6 and an impact of 5. Using the formula Risk = Likelihood x Impact, which statement is correct?

- **A.** Vulnerability A has a higher risk score than Vulnerability B.
- **B.** Both vulnerabilities present an identical risk score.
- **C.** Risk cannot be ranked without a standardized likelihood and impact scale.
- **D.** Vulnerability B has a higher risk score than Vulnerability A.

### Q7 · Security policy hierarchy

In a four-tier information security policy hierarchy, which document level provides high-level statements of management objectives and commitment to security?

- **A.** Procedure
- **B.** Policy
- **C.** Standard
- **D.** Guideline

### Q8 · Responsible disclosure

A security researcher discovers a zero-day vulnerability in a widely deployed product. According to responsible disclosure norms, what should the researcher do before publishing the vulnerability details publicly?

- **A.** Immediately publish the details to pressure the vendor into a rapid fix.
- **B.** Notify the vendor privately and allow a reasonable remediation window before disclosure.
- **C.** Exploit the vulnerability privately to demonstrate its severity to the vendor.
- **D.** Sell the vulnerability information on the black market to the highest bidder.

### Q9 · CFAA and GDPR

A penetration tester needs to understand the legal frameworks governing unauthorized computer access in the United States and personal data breach notification in the European Union. Which pair correctly matches these jurisdictions to their respective laws?

- **A.** Computer Fraud and Abuse Act (CFAA) governs EU data breaches; General Data Protection Regulation (GDPR) governs U.S. computer crimes.
- **B.** General Data Protection Regulation (GDPR) governs U.S. computer crimes; Computer Fraud and Abuse Act (CFAA) governs EU data breaches.
- **C.** Health Insurance Portability and Accountability Act (HIPAA) governs U.S. computer crimes; Computer Fraud and Abuse Act (CFAA) governs EU data breaches.
- **D.** Computer Fraud and Abuse Act (CFAA) governs unauthorized access to protected computers in the U.S.; General Data Protection Regulation (GDPR) governs personal data breach notification in the EU.

### Q10 · OSINT passive collection

A passive OSINT analyst is tasked with gathering intelligence about a target organization. Which technique would qualify as passive collection?

- **A.** Sending crafted packets to the target's firewall to analyze its responses.
- **B.** Performing a port scan against the target's public-facing web server.
- **C.** Deploying a network sniffer on the target's local network to capture traffic.
- **D.** Collecting publicly available information from search engines, social media, and public records.

## Answer key

| Question | Answer |
| --- | --- |
| Q1 | B |
| Q2 | D |
| Q3 | B |
| Q4 | C |
| Q5 | D |
| Q6 | D |
| Q7 | B |
| Q8 | B |
| Q9 | D |
| Q10 | D |

## Explanations

**Q1 — B.** Unauthorized modification of data directly violates Integrity, which ensures that information is accurate, complete, and unaltered without authorization. Confidentiality concerns unauthorized disclosure or exposure of data, not unauthorized changes. Availability refers to ensuring systems and resources are accessible when needed, which is not affected here. Authenticity is not one of the three core CIA triad components; it is sometimes discussed separately but is not the attribute violated when records are altered.

**Q2 — D.** Identifying live hosts and open ports falls within the Scanning phase. The CEH methodology dictates that after Scanning, the next phase is Gaining Access, where the attacker exploits identified vulnerabilities to enter the target system. Covering Tracks comes last, after the attacker has established persistence. Reconnaissance precedes Scanning and involves passive information gathering. Maintaining Access follows Gaining Access and involves establishing backdoors or persistence mechanisms to retain control.

**Q3 — B.** A white hat hacker operates with explicit authorization, uses skills for defensive or security-improvement purposes, and follows ethical guidelines. The consultant in this scenario acts under contract with proper authorization, fitting the white hat definition. A gray hat hacker finds vulnerabilities without permission but may disclose responsibly; this consultant has explicit authorization. A black hat hacker exploits flaws for personal gain without authorization. A script kiddie uses pre-existing tools without deep technical understanding, which does not describe a professional consultant.

**Q4 — C.** A gray hat hacker operates without authorization but acts ethically, often disclosing vulnerabilities responsibly to the affected organization. The researcher lacked permission (unlike a white hat or ethical hacker who works under contract) but disclosed responsibly rather than exploiting the flaw. A black hat hacker exploits vulnerabilities for personal gain without disclosure. A white hat hacker requires explicit authorization before testing. An ethical hacker is essentially synonymous with white hat, which does not apply without authorization.

**Q5 — D.** Black-box testing simulates an attack by someone with no prior knowledge of the target system. Testers receive no documentation, diagrams, or credentials, mirroring a real external attacker's perspective. White-box testing provides full internal documentation and access, simulating an insider threat. Gray-box testing provides partial knowledge, such as some network information but not full documentation. Targeted testing focuses on a specific system or application, not on the level of knowledge provided.

**Q6 — D.** Applying Risk = Likelihood x Impact: Vulnerability A yields 0.3 x 8 = 2.4, while Vulnerability B yields 0.6 x 5 = 3.0. Vulnerability B has a higher risk score despite lower impact because its likelihood is double that of Vulnerability A. The claim that both scores are identical is incorrect since 2.4 does not equal 3.0. The assertion that ranking requires a standardized scale is misleading because the formula itself produces a relative ranking regardless of scale conventions.

**Q7 — B.** In the four-tier hierarchy, the Policy sits at the top, providing high-level management objectives, scope, and commitment to security. Standards sit below policies and define specific technical or operational requirements that must be met. Procedures provide detailed step-by-step instructions for performing tasks. Guidelines are advisory documents that suggest best practices without mandating compliance. Procedure is the most detailed level, not the highest-level document expressing management objectives.

**Q8 — B.** Responsible disclosure requires notifying the affected vendor privately and allowing them a reasonable window to develop and deploy a patch before public disclosure. This protects users while giving the vendor time to respond. Publishing immediately would expose users before a fix exists. Exploiting the vulnerability privately demonstrates poor ethics and potentially violates laws. Selling to the highest bidder is black hat behavior, the opposite of responsible disclosure.

**Q9 — D.** The CFAA is the primary U.S. federal law criminalizing unauthorized access to protected computers, while GDPR is the EU regulation that mandates personal data breach notification within 72 hours. The first pairing reverses the jurisdictions, assigning each law to the wrong region. The second pairing also reverses the jurisdictions. HIPAA governs U.S. health information privacy, not computer crimes, and the CFAA is a U.S. statute, not an EU regulation.

**Q10 — D.** Passive OSINT involves gathering information from publicly available sources without directly interacting with the target's systems. Search engines, social media, and public records are classic passive collection sources. Sending crafted packets to a firewall involves active interaction with the target's infrastructure. Performing a port scan is an active technique that sends probes to the target. Deploying a sniffer on the target's network requires active access and is not passive OSINT.

## More practice

- Full workbook *The Ethical Hacker: 100 Questions on Reconnaissance, Scanning, Attacks and Countermeasures (CEH)* ($3.99): https://payhip.com/b/Zo8us
- All workbooks in the series: https://payhip.com/namhoshin

*I am the author of the workbook linked above. Independent study material — all questions are original.*
