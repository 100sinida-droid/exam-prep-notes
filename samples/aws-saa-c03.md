# AWS Certified Solutions Architect – Associate (SAA-C03) — Free 10-Question Sample (2027)

> Independent study material by Namho Shin. Not affiliated with or endorsed by Amazon Web Services. All practice questions are original.

10 questions picked from the workbook *AWS Certified Solutions Architect – Associate (SAA-C03) Practice Tests 2027: 100 Exam-Style Questions with Detailed Explanations* — spread across the four SAA-C03 domains. Answer them first, then check the answer key and the explanations below.

- Areas: Design Secure Architectures (30) / Design Resilient Architectures (30) / Design High-Performing Architectures (20) / Design Cost-Optimized Architectures (20)

## Questions

### Q1 · IAM Roles and Trust Policies

A company needs to grant an application running on Amazon EC2 in account A permissions to write to an Amazon S3 bucket in account B. Which approach should the Solutions Architect recommend?

- **A.** Create an IAM user in account A and share the access key with the application
- **B.** Create an IAM role in account A with a trust policy allowing account B to assume it
- **C.** Use AWS Resource Access Manager to share the S3 bucket directly with the EC2 instance
- **D.** Create an IAM role in account B with a trust policy allowing account A to assume it, and attach an S3 write policy to the role

### Q2 · SQS Standard vs FIFO

A financial application requires that orders be processed in the exact sequence they are received, and that no order is processed more than once. Which Amazon SQS queue type should the team use?

- **A.** Standard queue with a message group ID to enforce ordering
- **B.** Standard queue with deduplication enabled via a message attribute
- **C.** FIFO queue with a message group ID to enforce ordering within groups
- **D.** FIFO queue with exactly-once delivery guarantees across all messages regardless of grouping

### Q3 · Amazon EFS Performance Modes

A startup is building a shared file system for a small team of developers who need to store and access source code and build artifacts. The team expects fewer than 10 concurrent clients and does not require high throughput.

- **A.** EFS General Purpose performance mode with bursting enabled
- **B.** Provisioned Throughput mode with a throughput cap of 1 MiB/s
- **C.** EFS Max I/O performance mode with a throughput cap of 100 MiB/s
- **D.** EFS General Purpose performance mode with Provisioned Throughput enabled

### Q4 · EC2 Savings Plans

A company has a baseline of EC2 usage that it plans to run continuously. It occasionally uses Spot Instances for batch processing but wants to ensure its steady-state workloads receive the best available discount. How do EC2 Instance Savings Plans apply to the company's usage?

- **A.** They apply automatically to any EC2 usage in the account regardless of instance family or size
- **B.** They require manual assignment to specific EC2 instances before the billing period begins
- **C.** They apply to eligible EC2 usage within the same instance family and size in the same Region, and any remaining usage is billed at On-Demand rates
- **D.** They only apply to Dedicated Hosts and Dedicated Instances purchased in the same Region

### Q5 · KMS Key Management

A company wants to use AWS KMS to encrypt data in Amazon S3 and needs the ability to rotate encryption keys annually while maintaining the ability to decrypt data encrypted with previous key versions. Which KMS feature supports this requirement?

- **A.** Enable automatic key rotation on the customer managed key, which creates new key material while retaining the ability to decrypt with the original key material
- **B.** Use AWS managed keys and rely on AWS to handle key rotation transparently
- **C.** Create a new customer managed key each year and manually update all encryption references
- **D.** Use S3 bucket encryption with default SSE-S3, which handles key rotation automatically

### Q6 · Backup and Restore for EC2

A company needs to back up a production EC2 instance running a custom application. The backup must include the operating system configuration, installed software, and data on all attached EBS volumes, and should support rapid instance launch for disaster recovery. Which combination is appropriate?

- **A.** Take an EBS snapshot of each volume and manually relaunch instances from the AMI
- **B.** Use Amazon Machine Image creation to capture the instance configuration and rely on EBS snapshots for data protection
- **C.** Enable instance hibernation and store the hibernated state in Amazon S3
- **D.** Create an AMI from the instance and take EBS snapshots of the volumes on a schedule

### Q7 · DynamoDB Read/Write Capacity

A social media application uses a DynamoDB table with a user_id partition key. During peak hours, certain users become 'hot keys' because they generate disproportionate traffic, causing throttling.

- **A.** Enable DynamoDB Accelerator (DAX) to cache read operations for hot keys
- **B.** Add a composite partition key using user_id and a timestamp to distribute writes
- **C.** Increase the table's provisioned write capacity units to handle bursts
- **D.** Switch the table to on-demand capacity mode to absorb traffic spikes

### Q8 · EBS Volume Types and Cost

A company needs a cost-effective EBS volume for a development environment that requires moderate I/O performance (approximately 3,000 IOPS and 100 MiB/s) but does not need the highest performance. The data on this volume can be rebuilt from source if lost. Which volume type provides the best balance of cost and performance?

- **A.** io2 Block Express
- **B.** gp3
- **C.** st1 HDD
- **D.** sc1 HDD

### Q9 · Envelope Encryption with KMS

A development team needs to encrypt sensitive files before storing them in Amazon S3. They want to avoid sending the plaintext encryption key over the network. Which AWS KMS feature should they use to accomplish this?

- **A.** Use KMS Encrypt to encrypt each file directly within the KMS service without any local processing
- **B.** Use KMS GenerateDataKey to retrieve a plaintext data key and a ciphertext blob, encrypt locally with the plaintext key, then store the ciphertext blob alongside the encrypted data
- **C.** Use KMS GenerateDataKeyPair to produce an asymmetric key pair and encrypt files with the public key
- **D.** Use an AWS CloudHSM cluster to generate and store all encryption keys, then encrypt files locally

### Q10 · Disaster Recovery Strategies

A media streaming company requires a disaster recovery solution that can handle a full production traffic spike during a regional failure, but the company wants to minimize steady-state infrastructure costs. The company has a budget that allows it to maintain a scaled-down version of its production environment at all times. Which disaster recovery strategy best fits these requirements?

- **A.** Warm standby, maintaining a partially scaled environment that can absorb production traffic during a failover
- **B.** Backup and restore, using AWS Backup to snapshot resources daily and restoring them into a new environment during a disaster
- **C.** Pilot light, maintaining a minimal core environment that is scaled up during a disaster
- **D.** Multi-site active-active, running full production workloads in two Regions simultaneously

## Answer key

| Question | Answer |
| --- | --- |
| Q1 | D |
| Q2 | C |
| Q3 | A |
| Q4 | C |
| Q5 | A |
| Q6 | D |
| Q7 | B |
| Q8 | B |
| Q9 | B |
| Q10 | A |

## Explanations

**Q1 — D.** For cross-account access, the standard pattern is to create an IAM role in the destination account with a trust policy that allows the source account to assume it. The EC2 instance profile in account A then calls sts:AssumeRole to obtain temporary credentials for the S3 bucket in account B. Creating an IAM user and sharing access keys is insecure and not scalable. A role in account A with a trust policy for account B reverses the trust direction and does not grant access to account B's bucket. Resource Access Manager shares resources like subnets, not S3 buckets, and cannot grant access to an EC2 instance.

**Q2 — C.** A FIFO queue provides exactly-once processing and first-in-first-out ordering. Within a FIFO queue, ordering is guaranteed only among messages that share the same message group ID, so setting a message group ID per order type or customer ensures sequential processing. Standard queues provide at-least-once delivery and do not guarantee ordering, so they cannot meet the requirement. A FIFO queue guarantees exactly-once processing across all messages only when no message group ID is used, but without grouping, ordering across unrelated orders is not meaningful. Standard queues do not have built-in deduplication that provides exactly-once semantics.

**Q3 — A.** EFS General Purpose mode is designed for workloads with moderate throughput needs and typical client patterns, including bursting to handle short-term spikes. For a small team with fewer than 10 clients, this mode provides the best balance of performance and cost. Max I/O mode is built for larger, more demanding workloads with many concurrent clients and would add unnecessary cost. Provisioned Throughput mode is a feature within General Purpose mode for workloads with sustained high throughput needs, which is not required here.

**Q4 — C.** EC2 Instance Savings Plans are scoped to a specific instance family and size within a Region, providing the deepest discount for that family while any usage outside the plan is billed at On-Demand rates. They do not apply across instance families or sizes, so they are not account-wide. They do not require manual assignment to individual instances; the plan automatically applies to matching usage. Dedicated Hosts and Dedicated Instances are not the target workloads for standard EC2 Instance Savings Plans.

**Q5 — A.** Customer managed keys (CMKs) in AWS KMS support automatic key rotation, which generates new key material while retaining the ability to decrypt data encrypted with the original key material. This satisfies the requirement for annual rotation without losing access to previously encrypted data. AWS managed keys rotate automatically but you cannot control the rotation schedule and have less control over key policies. Creating new keys annually and manually updating references is not scalable. SSE-S3 uses AWS managed keys and does not provide the control the company needs.

**Q6 — D.** Creating an AMI captures the instance's volume configuration, operating system, and installed software, enabling rapid launch of replacement instances. Scheduled EBS snapshots protect the data on the volumes. Together these two actions satisfy all stated requirements. Taking only EBS snapshots without an AMI requires manual instance configuration after launch, which does not support rapid disaster recovery. Instance hibernation preserves the running state in memory but cannot be stored in S3 and is not a backup strategy. The AMI and snapshot combination is the standard AWS-recommended approach for EC2 disaster recovery.

**Q7 — B.** Adding a composite partition key (e.g., user_id combined with a timestamp or content type) distributes writes across more partitions, directly addressing the hot key problem at its root cause. DAX caches reads but does not resolve write hot keys. Increasing provisioned write capacity helps with burst traffic but does not redistribute the load across partitions. Switching to on-demand mode removes capacity planning but does not solve the partition-level hot key issue.

**Q8 — B.** gp3 volumes allow you to independently provision IOPS and throughput up to 3,000 IOPS and 100 MiB/s at a lower cost per provisioned IOPS than gp2 or io2, making them the most cost-effective choice for this workload. io2 Block Express is designed for mission-critical, high-IOPS workloads and is significantly more expensive. st1 and sc1 are HDD-based volume types optimized for throughput-intensive, low-IOPS workloads and do not meet the IOPS requirement efficiently.

**Q9 — B.** Envelope encryption uses KMS GenerateDataKey, which returns a plaintext data key and a corresponding encrypted (ciphertext) copy. The application encrypts the data locally with the plaintext key, then discards the plaintext and stores only the encrypted data key alongside the ciphertext. KMS Encrypt sends data to KMS for encryption, which does not avoid transmitting data over the network. GenerateDataKeyPair produces asymmetric keys for signing, not bulk data encryption. CloudHSM is a hardware module, not the standard envelope encryption pattern with KMS.

**Q10 — A.** Warm standby provides a partially scaled environment that can handle production traffic during a disaster, which matches the requirement to absorb a traffic spike while keeping steady-state costs lower than full production. Backup and restore requires significant restoration time and may not handle a traffic spike immediately. Pilot light only maintains a minimal core environment that needs substantial scaling during a failover, which may not be fast enough for a traffic spike. Multi-site active-active runs full production in both Regions, which contradicts the goal of minimizing steady-state costs.

## More practice

- Free 10-question sample (PDF, $0+): https://shinnam.gumroad.com/l/aws-saa-c03-practice-tests-2027-free-sample
- Full workbook *AWS Certified Solutions Architect – Associate (SAA-C03) Practice Tests 2027: 100 Exam-Style Questions with Detailed Explanations* ($3.99): https://payhip.com/b/p4TmQ
- AWS Starter Bundle: CLF-C02 + DVA-C02 + SAA-C03 (2027) ($8.99): https://payhip.com/b/jJPks
- All workbooks in the series: https://payhip.com/namhoshin

*I am the author of the workbook linked above. Independent study material — all questions are original.*