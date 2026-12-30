# Microsoft Azure Data Fundamentals (DP-900) — 30-Fact Cheat Sheet (2027)

> Independent study material by Namho Shin. Not affiliated with or endorsed by Microsoft. Microsoft and Azure are trademarks of Microsoft Corporation. All facts are original study notes. Always confirm current exam details on the official Microsoft Learn website.

30 high-yield facts from the workbook *The Azure Data Fundamentals: 100 Questions on Core Data Concepts, Relational, Non-Relational and Analytics Workloads on Azure (DP-900)* — cover the right column and say it out loud.

| # | Topic | What to remember |
| --- | --- | --- |
| 1 | DP-900 exam format (Microsoft) | Microsoft Certified: Azure Data Fundamentals — one exam, DP-900; beginner level, no prerequisites. About 45 minutes; typically 40–60 questions (Microsoft does not publish an exact count); multiple-choice and interactive questions. Passing score 700 or higher on a 1–1,000 scale. |
| 2 | Languages and delivery | Pearson VUE OnVUE online proctored or at a test center. Offered in 13 languages: English, Japanese, Chinese (Simplified and Traditional), Korean, French, German, Spanish, Portuguese (Brazil), Russian, Indonesian, Arabic (Saudi Arabia) and Italian. |
| 3 | Price, validity and retakes | $99 USD in the United States (price varies by country). Fundamentals certifications do not expire — no renewal needed. If you fail, you can retake the exam 24 hours after the first attempt. |
| 4 | Skills measured and weights | Core data concepts 25–30% · relational data on Azure 20–25% · non-relational data on Azure 15–20% · analytics workload on Azure 25–30%. The English skills-measured list updates on 15 January 2027 (minor changes; the four areas and weights stay the same). |
| 5 | Three kinds of data | Structured: rows and columns with a fixed schema (relational tables). Semi-structured: flexible tags or keys, e.g., JSON and XML. Unstructured: images, video, audio, documents, log files. |
| 6 | Common file formats | CSV: plain comma-separated text, no schema. JSON: key-value pairs, common in APIs. XML: tags with schema support. Parquet: columnar, compressed and optimized for analytical queries. |
| 7 | Data workloads | OLTP (online transactional processing): short, frequent reads and writes of individual records. OLAP (online analytical processing): complex aggregations and multi-dimensional analysis over large historical data. |
| 8 | Batch vs streaming | Batch processes data in chunks on a schedule (e.g., a nightly load). Streaming ingests and processes events continuously in near real time. |
| 9 | Data roles | Database administrator: availability, security, backup, performance. Data engineer: pipelines, data integration and storage. Data analyst: reports, visualizations and insights. |
| 10 | Relational concepts | Tables (rows and columns), primary key (uniquely identifies a row), foreign key (links tables), normalization (reduces redundancy and anomalies). |
| 11 | SQL statements | DDL defines objects: CREATE, ALTER, DROP. DML works with data: SELECT, INSERT, UPDATE, DELETE. |
| 12 | Database objects | Tables, views (saved queries), indexes (speed up lookups), stored procedures, functions, triggers and schemas. |
| 13 | Azure SQL family | Azure SQL Database: fully managed PaaS database. Azure SQL Managed Instance: near-full SQL Server compatibility in the cloud. SQL Server on Azure Virtual Machines: IaaS — you manage the OS and SQL Server. |
| 14 | Open-source databases on Azure | Azure Database for MySQL and Azure Database for PostgreSQL (managed, with Flexible Server deployment). Azure Database for MariaDB was retired on 19 September 2025. |
| 15 | Azure Storage services | Blob Storage: object storage for massive unstructured data. Azure Files: managed SMB/NFS file shares. Table Storage: NoSQL key-attribute store. Queue Storage: messages between components. Disks: VM disks. |
| 16 | Blob access tiers | Hot (frequent access, highest storage cost), Cool (minimum 30 days), Cold (minimum 90 days), Archive (offline, minimum 180 days, lowest storage cost, hours to rehydrate). Lifecycle management moves blobs between tiers automatically. |
| 17 | Azure Cosmos DB | Globally distributed, multi-model NoSQL database with low latency and elastic scale. APIs: NoSQL (core), MongoDB, Cassandra, Gremlin (graph) and Table. |
| 18 | Azure Data Lake Storage Gen2 | Blob Storage with a hierarchical namespace enabled — real directories, POSIX ACLs, Hadoop-compatible, built for large-scale analytics. It is a capability, not a separate service. |
| 19 | Analytics services | Azure Data Factory (data integration and pipelines), Azure Synapse Analytics (data warehouse and big-data analytics), Azure Databricks (Apache Spark), Microsoft Fabric (unified SaaS analytics platform), Azure Stream Analytics (stream processing), Azure Event Hubs (event ingestion). |
| 20 | Microsoft Fabric | A unified, SaaS analytics platform built around OneLake, with Data Factory, Data Engineering (Spark), Data Warehouse, Data Science, Real-Time Analytics and Power BI experiences. |
| 21 | Data warehouse vs data lake vs data mart | Data warehouse: structured, integrated data for enterprise reporting. Data lake: raw data stored in native format at scale. Data mart: a smaller subset serving one department. |
| 22 | Power BI | Desktop app for authoring reports and semantic models; Power BI service for publishing, sharing and dashboards; visuals turn data into charts; Power Query for data preparation. |
| 23 | Stream processing | Azure Event Hubs ingests event streams; Azure Stream Analytics runs SQL-like queries over streaming data using tumbling, hopping, sliding and session windows; results go to Power BI, storage or other outputs. |
| 24 | Data Factory concepts | Pipelines, activities, linked services, datasets and triggers; the Copy activity moves data between stores; orchestration schedules and monitors pipelines. |
| 25 | Data warehouse design | Star schema: fact tables (measures) and dimension tables (descriptive attributes). Denormalization is common; columnstore indexes and partitioning improve analytical query performance. |
| 26 | Data security | Identity and access with Microsoft Entra ID and role-based access control; encryption at rest and in transit (TLS); network isolation (private endpoints, firewalls); Microsoft Defender for Cloud for posture and threat protection. |
| 27 | Data governance | Microsoft Purview provides data cataloging, classification, lineage and sensitivity labels; governance covers data quality, privacy, retention and access policies. |
| 28 | Data management | Data quality, master data management, data lineage and documentation keep data trustworthy; backup and disaster recovery protect availability. |
| 29 | Real-time vs batch analytics | Real-time analytics handles data as it arrives (dashboards, alerts, fraud detection). Batch analytics runs on scheduled intervals for historical reporting. |
| 30 | Exam strategy | Microsoft's study guide lists exactly what is assessed; focus study time on the four weighted areas (core concepts and analytics are 50–60% together). Read each scenario for the service that fits best: OLTP → Azure SQL, global NoSQL → Cosmos DB, raw data lake → Data Lake Storage Gen2, pipelines → Data Factory, warehouse → Synapse, BI → Power BI. |

*I am the author of the workbook this cheat sheet summarizes. Independent study material — not affiliated with or endorsed by Microsoft. Microsoft and Azure are trademarks of Microsoft Corporation. All facts are original study notes. Exam format, price, languages and skills-measured weights checked against Microsoft Learn's DP-900 study guide (updated 16 December 2026; skills measured as of 15 January 2027) and the Azure Data Fundamentals certification page (December 2026).*
