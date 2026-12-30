# CompTIA Network+ (N10-009) — Free 10-Question Sample (2027)

> Independent study material by Namho Shin. Not affiliated with or endorsed by CompTIA. CompTIA and Network+ are trademarks of CompTIA, Inc. All practice questions are original. Always confirm current exam details on the official CompTIA website.

10 questions picked from the workbook *CompTIA Network+ (N10-009) Practice Tests: 100 Exam-Style Questions & Explanations* — the opening Q1–Q10 (Part 1: Networking Concepts). Answer them first, then check the answer key and the explanations below.

- Areas: Networking Concepts (20) / Network Implementation (20) / Network Operations (20) / Network Security (10) / Network Troubleshooting (30)

## Questions

### Q1 · OSI Model Layers

A network engineer is troubleshooting an application that is sending data with incorrect routing headers. Which OSI layer is responsible for logical addressing and routing decisions?

- **A.** Network layer
- **B.** Transport layer
- **C.** Data link layer
- **D.** Session layer

### Q2 · Network Topologies

An organization requires maximum fault tolerance so that the network can continue operating even if multiple nodes fail simultaneously. Which topology best meets this requirement?

- **A.** Star topology
- **B.** Mesh topology
- **C.** Bus topology
- **D.** Ring topology

### Q3 · IPv4 Address Structure

A host has the IPv4 address 172.16.100.50 with a subnet mask of 255.255.255.0. Which portion of this address identifies the network?

- **A.** 172.16.100.50
- **B.** 172.16
- **C.** 172
- **D.** 172.16.100

### Q4 · IPv6 Address Types

A router needs to send a copy of a routing update to all devices on a specific IPv6 subnet simultaneously. Which IPv6 address type should it use?

- **A.** Unicast address
- **B.** Multicast address
- **C.** Anycast address
- **D.** Link-local address

### Q5 · Subnetting Fundamentals

A network administrator is given the CIDR block 192.168.1.0/26 to create a subnet. How many usable host addresses does this subnet support?

- **A.** 126
- **B.** 254
- **C.** 62
- **D.** 30

### Q6 · Port Number Ranges

A firewall rule must allow traffic to a web server's HTTPS service. Which port range should the rule reference for this well-known service?

- **A.** Ports 1024 through 49151
- **B.** Ports 49152 through 65535
- **C.** Ports 0 through 65535
- **D.** Ports 1 through 1023

### Q7 · Common Protocols

A system administrator needs to securely transfer files between two servers over a network. Which protocol and port combination should be used to ensure both authentication and encryption?

- **A.** FTP on port 21
- **B.** SFTP on port 22
- **C.** HTTP on port 80
- **D.** Telnet on port 23

### Q8 · Cloud Deployment Models

A startup wants to use cloud services without managing any servers or operating systems, focusing only on deploying and updating its own application code. Which cloud service model best fits this need?

- **A.** Platform as a Service (PaaS)
- **B.** Infrastructure as a Service (IaaS)
- **C.** Hardware as a Service (HaaS)
- **D.** Software as a Service (SaaS)

### Q9 · Virtualization Concepts

A network engineer is designing a secure environment where multiple virtual machines must run on a single physical host with complete isolation between each VM's network traffic. Which component enables this isolation?

- **A.** Virtual switch
- **B.** Type 1 hypervisor
- **C.** Type 2 hypervisor
- **D.** Virtual NIC

### Q10 · Network Architecture Models

A mid-size law firm needs centralized document management, user authentication, and consistent backup policies across 50 workstations. Which network architecture model is most appropriate?

- **A.** Peer-to-peer architecture
- **B.** Hybrid architecture
- **C.** Distributed architecture
- **D.** Client-server architecture

## Answer key

| Question | Answer |
| --- | --- |
| Q1 | A |
| Q2 | B |
| Q3 | D |
| Q4 | B |
| Q5 | C |
| Q6 | D |
| Q7 | B |
| Q8 | A |
| Q9 | A |
| Q10 | D |

## Explanations

**Q1 — A.** The network layer (Layer 3) is responsible for logical addressing (IP addresses) and routing decisions that determine how packets are forwarded between networks. The transport layer handles end-to-end communication and reliability via TCP/UDP but does not deal with routing. The data link layer operates at Layer 2 and handles physical addressing (MAC) and frame delivery on a single link. The session layer manages application sessions but does not perform routing functions.

**Q2 — B.** A mesh topology provides multiple redundant paths between nodes, allowing the network to reroute traffic around failed links or devices, which gives the highest fault tolerance. A star topology depends on a single central device, so if that hub fails the entire network goes down. A bus topology shares a single backbone cable, and a break in that cable can isolate segments. A ring topology can handle a single node failure but still has limited redundancy compared to mesh.

**Q3 — D.** With a subnet mask of 255.255.255.0, the first three octets (172.16.100) represent the network portion, and the last octet (.50) identifies the host. The address 172.16 alone would only be correct for a /16 mask (255.255.0.0). Using the full address 172.16.100.50 includes the host portion. Using just 172 would apply only to a /8 mask. The /24 mask clearly defines the first three octets as the network identifier.

**Q4 — B.** Multicast addresses in IPv6 are designed to send the same packet to multiple destinations simultaneously, making them ideal for routing updates and discovery messages. A unicast address targets a single specific device. An anycast address delivers a packet to one of several interfaces that share the same address, not to all of them. A link-local address is used only for communication within a single link and cannot be routed across subnets.

**Q5 — C.** A /26 prefix leaves 6 bits for host addresses (32 - 26 = 6). The total number of addresses is 2^6 = 64. Subtracting the network address and broadcast address gives 64 - 2 = 62 usable host addresses. The value 126 corresponds to a /25 subnet. The value 254 corresponds to a /24 subnet. The value 30 would correspond to a /27 subnet, not /26.

**Q6 — D.** HTTPS uses port 443, which falls within the well-known port range of 1 through 1023. Ports 1024 through 49151 are the registered port range used for specific application services. Ports 49152 through 65535 are the dynamic or ephemeral port range used for temporary client connections. The range 0 through 65535 covers all ports and would not be specific enough for a targeted firewall rule.

**Q7 — B.** SFTP (Secure File Transfer Protocol) operates over the SSH protocol on port 22, providing both authentication and encryption for file transfers. FTP on port 21 transfers files in plaintext without encryption. HTTP on port 80 is unencrypted and designed for web content, not file transfer security. Telnet on port 23 provides remote terminal access but sends all data including credentials in plaintext.

**Q8 — A.** Platform as a Service (PaaS) provides a development environment where the startup manages only its application code while the provider handles servers, operating systems, and runtime infrastructure. Infrastructure as a Service requires the startup to manage virtual machines and operating systems themselves. Hardware as a Service is not a recognized cloud service model. Software as a Service provides complete applications that users consume directly, not a platform for deploying custom code.

**Q9 — A.** A virtual switch is the component that logically connects virtual machines to the network and enforces isolation by controlling which VMs can communicate with each other and with external networks. A Type 1 hypervisor runs directly on hardware and manages VMs but does not itself provide network segmentation. A Type 2 hypervisor runs on top of a host OS and also manages VMs but is not the isolation mechanism for network traffic. A virtual NIC provides a VM's interface to the network but does not enforce segmentation policies.

**Q10 — D.** Client-server architecture centralizes resources and management on dedicated servers, making it ideal for environments that need centralized authentication, document management, and consistent backup policies. Peer-to-peer architecture distributes resources among all nodes, which makes centralized management difficult. Hybrid architecture mixes both models but adds complexity without clear benefit for this scenario. Distributed architecture spreads data across many nodes and is better suited for large-scale systems rather than a 50-workstation firm.

## More practice

- Full workbook *CompTIA Network+ (N10-009) Practice Tests: 100 Exam-Style Questions & Explanations* ($3.99): https://payhip.com/b/opk1z
- All workbooks in the series: https://payhip.com/namhoshin

*I am the author of the workbook linked above. Independent study material — all questions are original.*
