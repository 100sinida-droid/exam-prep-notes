# Microsoft Azure Data Fundamentals (DP-900) — Free 10-Question Sample (2027)

> Independent study material by Namho Shin. Not affiliated with or endorsed by Microsoft. Microsoft and Azure are trademarks of Microsoft Corporation. All practice questions are original. Always confirm current exam details on the official Microsoft Learn website.

10 questions picked from the workbook *The Azure Data Fundamentals: 100 Questions on Core Data Concepts, Relational, Non-Relational and Analytics Workloads on Azure (DP-900)* — the opening Q1–Q10 (Part 1: Describe Core Data Concepts). Answer them first, then check the answer key and the explanations below.

- Areas: Describe Core Data Concepts (20) / Relational Data in Azure (20) / Non-Relational Data in Azure (20) / Analytics Workloads in Azure (20) / Data Security, Governance and Management (20)

## Questions

### Q1 · Data formats

A data engineer needs to store billions of rows of structured telemetry data in Azure Data Lake Storage Gen2 for cost-efficient analytical queries. Which file format should be chosen?

- **A.** Parquet, because it is a columnar format optimized for analytical queries and compression
- **B.** CSV, because it is the most universally readable plain-text format
- **C.** JSON, because it supports nested structures and is widely used in APIs
- **D.** XML, because it provides rich metadata and schema validation

### Q2 · Semi-structured data

A web application exchanges product catalog data between microservices. The team wants a lightweight, human-readable format with flexible schema support. Which format is most appropriate?

- **A.** XML, because it enforces strict schema validation through XSD
- **B.** CSV, because it provides a simple tabular structure
- **C.** Parquet, because it offers efficient columnar storage for nested data
- **D.** JSON, because it is lightweight, human-readable and widely used in REST APIs

### Q3 · Data type mapping

A database table stores customer records with an INTEGER age column and a DATETIME registration_date column. When exporting to a data lake for analytics, which file format characteristic best preserves data types for downstream processing?

- **A.** CSV, because it stores all values as plain text without type information
- **B.** Parquet, because it embeds schema metadata that preserves column data types
- **C.** JSON, because it uses type inference to automatically detect column types
- **D.** XML, because it requires explicit type declarations in every element

### Q4 · Database models

A startup is building an application that stores social media posts with flexible, evolving attributes and plans to scale across many partitions. Which database model best fits this requirement?

- **A.** A relational database with a fixed schema and normalized third-form tables
- **B.** A relational database using views to simulate flexible attributes
- **C.** A non-relational database with a fixed schema and vertical partitioning
- **D.** A non-relational database with a flexible schema and horizontal partitioning

### Q5 · OLTP workloads

A bank processes thousands of customer deposit and withdrawal transactions per second, each updating a single customer account balance. Which workload type describes this scenario?

- **A.** OLAP, because it handles high-volume data aggregation
- **B.** Batch processing, because it processes data in scheduled intervals
- **C.** OLTP, because it handles short, fast transactions with frequent updates
- **D.** Streaming processing, because it ingests continuous event data

### Q6 · OLAP workloads

A retail company wants to analyze sales trends across regions, product categories and time periods using complex multi-dimensional queries that scan millions of historical records. Which workload type is most suitable?

- **A.** OLAP, because it supports complex aggregations and multi-dimensional analysis
- **B.** OLTP, because it supports fast point queries on transactional data
- **C.** Streaming processing, because it handles real-time data feeds
- **D.** Batch processing, because it processes data on a fixed schedule

### Q7 · Batch processing

An organization runs a nightly job that extracts all new orders from its transactional database, transforms them, and loads them into a reporting system every morning at 2:00 AM. Which processing pattern does this represent?

- **A.** Streaming processing, because it continuously ingests order events
- **B.** OLTP processing, because it handles individual order transactions
- **C.** Batch processing, because it runs on a fixed schedule to load data in bulk
- **D.** Interactive processing, because it responds to user queries in real time

### Q8 · Streaming processing

A logistics company needs to ingest sensor data from thousands of delivery vehicles and update vehicle positions every few seconds for real-time tracking dashboards. Which processing approach should be used?

- **A.** Batch processing, because it aggregates data at scheduled intervals
- **B.** Streaming processing, because it ingests and processes events in real time
- **C.** OLTP processing, because it updates individual records quickly
- **D.** OLAP processing, because it supports multi-dimensional analysis of sensor data

### Q9 · Data warehouse

A financial services firm wants to provide business analysts with consistent, integrated reporting across multiple source systems including loans, deposits and customer data. Which Azure service type best fits this need?

- **A.** A data lake, because it stores raw data in native format for exploration
- **B.** A data mart, because it serves a single department with limited scope
- **C.** A data warehouse, because it integrates data from multiple sources for enterprise-wide analytics
- **D.** An operational database, because it supports transactional processing across departments

### Q10 · Data lake

A research organization needs to store raw sensor data, log files, images and other unstructured data in its original format for future machine learning experiments. Which Azure service is designed for this purpose?

- **A.** Azure SQL Database, because it provides managed relational storage
- **B.** Azure Synapse Analytics, because it integrates querying across data stores
- **C.** Azure Data Lake Storage Gen2, because it stores raw data in native format at scale
- **D.** Azure Cosmos DB, because it offers globally distributed non-relational data

## Answer key

| Question | Answer |
| --- | --- |
| Q1 | A |
| Q2 | D |
| Q3 | B |
| Q4 | D |
| Q5 | C |
| Q6 | A |
| Q7 | C |
| Q8 | B |
| Q9 | C |
| Q10 | C |

## Explanations

**Q1 — A.** Parquet is a columnar file format designed for efficient compression and fast analytical queries, making it ideal for large-scale structured data in data lakes. CSV is a row-oriented plain-text format that lacks schema and compression benefits for analytics. JSON is a semi-structured interchange format better suited for API payloads than bulk analytical storage. XML provides schema validation but is verbose and inefficient for storing billions of rows in a data lake.

**Q2 — D.** JSON is lightweight, human-readable, and the de facto standard for REST API data interchange, making it ideal for microservice communication. XML does enforce schema validation but is verbose and less suited to lightweight API payloads. CSV is a flat tabular format that cannot represent nested structures needed for product catalogs. Parquet is a binary columnar format designed for analytics storage, not for real-time API interchange.

**Q3 — B.** Parquet embeds schema metadata including column data types, so INTEGER and DATETIME types are preserved during export and correctly interpreted on import. CSV stores everything as plain text with no type information, requiring manual type inference on read. JSON relies on runtime type inference rather than explicit schema preservation, which can lead to ambiguity. XML requires verbose type declarations but is not designed for bulk analytical data export.

**Q4 — D.** Non-relational databases offer flexible schemas that accommodate evolving attributes and support horizontal (sharded) partitioning for scale, making them ideal for social media data. A relational database with a fixed schema and normalized tables cannot easily adapt to changing post attributes. Using views to simulate flexibility in a relational database adds complexity without solving the schema rigidity problem. A non-relational database with a fixed schema contradicts the core benefit of schema flexibility.

**Q5 — C.** OLTP (Online Transactional Processing) workloads are characterized by frequent, short transactions with immediate updates to individual records, exactly matching bank deposit and withdrawal operations. OLAP workloads focus on complex aggregations and historical analysis, not individual transaction processing. Batch processing implies scheduled intervals rather than real-time per-transaction handling. Streaming processing ingests continuous event streams but does not describe the transactional integrity model of banking operations.

**Q6 — A.** OLAP (Online Analytical Processing) workloads are designed for complex aggregations, multi-dimensional analysis, and scanning large volumes of historical data, which matches the retail company's trend analysis needs. OLTP workloads handle fast point queries and frequent small transactions, not complex multi-dimensional scans. Streaming processing focuses on real-time event ingestion rather than historical analytical queries. Batch processing describes a scheduling pattern, not an analytical query workload type.

**Q7 — C.** Batch processing is defined by scheduled execution at fixed intervals to load data in bulk, which exactly describes the nightly 2:00 AM job. Streaming processing continuously ingests events as they arrive, not on a fixed nightly schedule. OLTP processing handles individual real-time transactions, not bulk scheduled loads. Interactive processing implies real-time user-driven responses, not automated scheduled data movement.

**Q8 — B.** Streaming processing ingests and processes events continuously as they arrive, enabling real-time updates to tracking dashboards every few seconds. Batch processing aggregates data at scheduled intervals, which would introduce unacceptable latency for real-time tracking. OLTP processing handles individual transactional updates but is not designed for continuous high-volume event ingestion from thousands of sources. OLAP processing focuses on analytical queries over historical data, not real-time event streaming.

**Q9 — C.** A data warehouse integrates data from multiple source systems into a centralized store optimized for enterprise-wide analytical reporting and business intelligence. A data lake stores raw data in native format but is not designed for integrated analytical reporting. A data mart serves a single department or business unit, not the entire enterprise. An operational database supports transactional processing, not cross-system analytical reporting.

**Q10 — C.** Azure Data Lake Storage Gen2 is designed to store vast amounts of raw data in its native format, supporting unstructured data like sensor logs and images for future analytics and ML. Azure SQL Database is a relational service unsuitable for raw unstructured data. Azure Synapse Analytics is an analytics service that can query data lakes but is not itself a raw data repository. Azure Cosmos DB is a non-relational database for operational workloads, not a raw data lake.

## More practice

- Full workbook *The Azure Data Fundamentals: 100 Questions on Core Data Concepts, Relational, Non-Relational and Analytics Workloads on Azure (DP-900)* ($3.99): https://payhip.com/b/ckgTW
- All workbooks in the series: https://payhip.com/namhoshin

*I am the author of the workbook linked above. Independent study material — all questions are original.*
