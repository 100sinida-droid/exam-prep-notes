# CompTIA A+ Core 1 (220-1201) — Free 10-Question Sample (2027)

> Independent study material by Namho Shin. Not affiliated with or endorsed by CompTIA. All practice questions are original.

10 questions picked from the workbook *CompTIA A+ Core 1 (220-1201) Practice Tests 2027: 100 Exam-Style Questions with Detailed Explanations* — covering Mobile Devices, Networking, Hardware, Virtualization & Cloud, and Troubleshooting. Answer them first, then check the answer key and the explanations below.

- Areas: Mobile Devices (10) / Networking (20) / Hardware (30) / Virtualization and Cloud Computing (10) / Hardware and Network Troubleshooting (30)

## Questions

### Q1 · Laptop display components

A technician is troubleshooting a laptop whose screen appears completely black but still shows a faint, dim outline of the desktop icons when examined closely in a dark room. Which component is most likely to have failed?

- **A.** The digitizer (touch layer)
- **B.** The LCD panel itself
- **C.** The backlight (or its inverter/power circuit)
- **D.** The GPU video output cable

### Q2 · IPv4 addressing basics

A technician is configuring a workstation on a small office network. The workstation currently receives an IP address of 192.168.1.50 with a subnet mask of 255.255.255.0 from DHCP. The technician wants to assign the address manually on the workstation itself so that it never changes, without relying on the DHCP server. What should the technician do?

- **A.** Assign a static IP address to the workstation
- **B.** Enable DHCP on the workstation and reserve the address on the DHCP server
- **C.** Change the subnet mask to 255.255.255.255
- **D.** Disable the DHCP relay agent on the router

### Q3 · RAM

A technician is installing memory in a desktop motherboard that supports dual-channel DDR4. The user wants maximum memory bandwidth. Which RAM configuration should the technician use?

- **A.** One 16 GB DIMM in any single slot
- **B.** Two 8 GB DIMMs in one DIMM per channel, using matched slots
- **C.** Two 8 GB DIMMs in two slots of the same channel
- **D.** Four 4 GB DIMMs of different speeds

### Q4 · Virtualization concepts

Which hypervisor type runs directly on the host's hardware without requiring a base operating system?

- **A.** Bare-metal hypervisor
- **B.** Type 2 hypervisor
- **C.** Hosted hypervisor
- **D.** Emulator

### Q5 · Boot errors

A technician is troubleshooting a laptop that displays the error message 'No bootable device found' after a recent BIOS update. The hard drive is detected in the BIOS setup. Which is the most likely cause of this issue?

- **A.** The SATA cable is damaged and needs replacement
- **B.** The boot order in the BIOS is set to boot from a nonexistent device
- **C.** The Secure Boot feature is enabled and blocking the operating system from loading
- **D.** The operating system has a corrupted boot sector

### Q6 · Laptop keyboards and touchpads

A user cannot type numbers using the top row of keys on a laptop because those keys are producing different characters. The user sees a small indicator light near the F1 key. What is the most likely cause?

- **A.** The Num Lock (function lock) feature is enabled, remapping the number row
- **B.** The keyboard cable is loose or disconnected
- **C.** The touchpad driver has been corrupted
- **D.** The BIOS has a setting that disables the keyboard entirely

### Q7 · DNS records

A system administrator wants to ensure that email sent to users at example.com is routed to the correct mail servers. Which DNS record type should be configured for this purpose?

- **A.** A record
- **B.** MX record
- **C.** CNAME record
- **D.** TXT record

### Q8 · Cooling

A technician is building a high-end gaming PC and wants to cool the CPU with an all-in-one (AIO) liquid cooler. Where should the radiator fans be connected to ensure proper fan control based on CPU temperature?

- **A.** To the case fan header labeled SYS_FAN
- **B.** To a power supply fan connector
- **C.** To the CPU fan header labeled CPU_FAN
- **D.** To a Molex adapter directly from the PSU

### Q9 · Cloud deployment models

A company that wants to maintain strict control over its data while still benefiting from some cloud scalability should consider which deployment model?

- **A.** Public cloud
- **B.** Hybrid cloud
- **C.** Private cloud
- **D.** Community cloud

### Q10 · Peripheral issues

A user connects a new USB-C external SSD to a Windows 10 laptop, but Windows does not recognize the device. The SSD works on another laptop. The technician has already confirmed the SSD is not defective. What is the most likely cause?

- **A.** The USB-C port on the laptop is damaged or has a loose connection
- **B.** The SSD requires a separate power adapter that is not included
- **C.** The SSD is formatted with a file system incompatible with Windows
- **D.** The laptop's USB controller drivers need to be updated from the manufacturer's website

## Answer key

| Question | Answer |
| --- | --- |
| Q1 | C |
| Q2 | A |
| Q3 | B |
| Q4 | A |
| Q5 | C |
| Q6 | A |
| Q7 | B |
| Q8 | C |
| Q9 | B |
| Q10 | A |

## Explanations

**Q1 — C.** When a laptop screen shows a faint image with no illumination, the LCD panel is still rendering data but the backlight has failed. The backlight is powered by an inverter (older designs) or a dedicated LED driver circuit (newer designs). A digitizer failure would cause touch to stop working, not a dark screen. If the LCD panel itself failed, no image at all would be visible, even faintly. A GPU or cable issue would typically cause no image, garbled colors, or artifacts—not a dim but legible display.

**Q2 — A.** Assigning a static IP address of 192.168.1.50 directly on the workstation gives it a fixed address that does not depend on the DHCP server or on reboots. A DHCP reservation would also keep the address fixed, but it is configured on the server, not manually on the workstation, so it does not match the requirement. Changing the subnet mask to 255.255.255.255 would leave the host unable to reach the rest of the network. A DHCP relay agent forwards requests between subnets and has nothing to do with fixing a workstation address.

**Q3 — B.** Dual-channel mode activates when one DIMM is installed in each of the two memory channels, using the motherboard's designated slots (usually color-coded or marked). This configuration doubles the memory bus width from 64-bit to 128-bit, increasing bandwidth. A single DIMM runs in single-channel mode. Two DIMMs in the same channel do not enable dual-channel operation. Four DIMMs of mixed speeds may force the system to run at the slowest speed and can also cause instability. Thus, placing one matched DIMM per channel is correct.

**Q4 — A.** A bare-metal hypervisor, also known as a Type 1 hypervisor, executes directly on the physical hardware to create and run virtual machines. Because it has no underlying operating system, it offers better performance and security. In contrast, a Type 2 or hosted hypervisor runs as an application within an existing OS, which introduces overhead and potential security vulnerabilities. Snapshots capture the state of a virtual machine at a specific point in time, allowing for quick restoration, but the hypervisor type determines how those snapshots are stored and accessed.

**Q5 — C.** When a BIOS update resets settings to defaults, Secure Boot may be re-enabled. If the installed operating system does not have a Secure Boot-compatible bootloader, the system will report no bootable device even though the drive is detected. The drive being detected in BIOS rules out cable or connection issues. Checking boot order is reasonable but the scenario specifically points to a BIOS update, making Secure Boot the most likely culprit. A corrupted boot sector would still allow the BIOS to attempt booting.

**Q6 — A.** Many laptop keyboards include a Num Lock (function lock) key that, when enabled, causes the number row to produce alternate characters or functions. The indicator light near the F1 key typically signals this mode. A loose keyboard cable would cause all keys to fail, not just the number row. Touchpad driver corruption would affect the touchpad, not the keyboard. A BIOS keyboard-disable setting would prevent all keyboard input, not just specific keys.

**Q7 — B.** MX (Mail Exchange) records specify the mail servers responsible for receiving email on behalf of a domain, which is exactly what is needed to route email to the correct mail servers. An A record maps a hostname to an IPv4 address but does not handle email routing. A CNAME record creates an alias for another hostname but does not direct email traffic. A TXT record holds text information such as SPF or DKIM data but does not specify mail servers for routing.

**Q8 — C.** The CPU fan header on the motherboard is designed to provide PWM or DC control based on the CPU temperature sensor. Connecting the AIO radiator fans to this header allows the system to ramp fan speed up or down with CPU load. The SYS_FAN header typically monitors case temperature, not CPU temperature, so it would not react as accurately to CPU heat. Power supply fan connectors and Molex adapters run fans at a fixed speed, with no temperature-based control. Therefore, CPU_FAN is the correct connection for optimal cooling behavior.

**Q9 — B.** A hybrid cloud combines public and private cloud environments, allowing sensitive data and critical workloads to remain on the private infrastructure while less sensitive applications leverage the scalability of the public cloud. This model provides a balance between control and flexibility. Public clouds offer maximum scalability but less control, private clouds provide full control but higher costs, and community clouds serve specific groups with shared concerns.

**Q10 — A.** Since the SSD works on another laptop, the drive and its file system are confirmed functional. USB-C external SSDs draw power from the port and do not need separate adapters. The most likely cause is a damaged or faulty USB-C port on the specific laptop, which is a common hardware issue with USB-C connectors. Updating drivers could help but is less likely than a physical port issue when the device is completely unrecognized. The file system is ruled out since the drive works elsewhere.

## More practice

- Full workbook *CompTIA A+ Core 1 (220-1201) Practice Tests 2027: 100 Exam-Style Questions with Detailed Explanations* ($3.99): https://payhip.com/b/QCSqf
- All workbooks in the series: https://payhip.com/namhoshin

*I am the author of the workbook linked above. Independent study material — all questions are original.*