# Amazon Redshift — Interview Preparation

**Target:** Principal Data Engineer (17+ years experience)
**Coverage:** Architecture, Distribution Styles, Sort Keys, VACUUM/ANALYZE, WLM, Concurrency Scaling, RA3, Super, Data Loading, Query Optimization, Security, and Real-World Patterns

## Files

| File | Questions | Topics |
|---|---|---|
| [01-Theory-Questions.md](01-Theory-Questions.md) | Q1–Q30 | Architecture, storage, distribution, sort keys, WLM, RA3, Super, compression, VACUUM/ANALYZE, loading, security, cost, migration |
| [02-Practical-Questions.md](02-Practical-Questions.md) | Q1–Q30 | SQL patterns, distribution/sort key design, CTAS/MERGE, JSON, window functions, deduplication, CDC, performance tuning, Redshift ML, WLM contention, incremental CDC, CLV, compression tuning, monitoring dashboard |

## Theory Topics (30)

1. Redshift Architecture (MPP, Leader Node, Compute Nodes)
2. Storage: DC2 vs RA3 vs Super Nodes
3. Distribution Styles (KEY, ALL, EVEN)
4. Sort Keys (Compound vs Interleaved)
5. VACUUM — How It Works and When to Run
6. ANALYZE — Statistics and Query Planning
7. Query Execution Model (Slices, Steps, Operators)
8. Workload Management (WLM): Query Slots, Queues, Concurrency Scaling
9. Redshift Spectrum (External Tables, S3 Integration)
10. Compression Encodings (BYTEDICT, LZO, ZSTD, RUNLENGTH)
11. Data Loading: COPY Command and Best Practices
12. Data Unloading: UNLOAD Command Patterns
13. Schema Design: Star vs Snowflake, Columnar Storage
14. Redshift vs Redshift Serverless (Super)
15. Enhanced VPC Routing and Network Architecture
16. IAM Roles vs Database Credentials for S3 Access
17. Query Performance Tuning Strategies
18. Table Design for Streaming / High-Insert Workloads
19. Redshift Materialized Views
20. Temporary Tables, CTEs, and Query Optimization
21. Security: Encryption, IAM, VPC, Row-Level Security
22. Backup and Recovery (Snapshots, PITR, Cross-Region Snapshots)
23. Monitoring and Troubleshooting (SVV Views, STL Logs)
24. Cost Optimization Strategies
25. Redshift ML (Built-in ML Predictions)
26. Data Sharing (Cross-Database, Cross-Account, Lake Formation)
27. Migration from Other DWs (Snowflake, BigQuery, Oracle)
28. Session Variables, Temp Tables, and Procedural Extensions (DO blocks)
29. CDC and Change Data Capture Patterns
30. Modern Data Lake Integration (Athena, Glue, AWS Lake Formation)

## Practical Topics (30)

1. Distribution Key Design
2. Sort Key Selection
3. Partitioning Alternatives (Date-Based Table Design)
4. CTAS with Distribution/Sort Key Preservation
5. MERGE / UPSERT Patterns
6. SCD Type 2 Implementation
7. JSON / Semi-Structured Data Processing
8. Window Functions and Ranking
9. Array and Aggregation Patterns
10. Data Quality Checks and Deduplication
11. Incremental Load Patterns
12. Handling Skewed Joins
13. Compression Encoding Selection
14. Temporary Table Management
15. Pivot / Unpivot Operations
16. Hierarchical / Recursive Data (CTE)
17. Date/Time Analytics and Cohort Analysis
18. String Processing and Data Cleaning
19. INFORMATION_SCHEMA / System Tables for Metadata
20. Cost and Performance Monitoring Queries
21. External Table (Spectrum) Queries
22. Cross-Database Queries with Federated Query
23. Streaming Ingestion Patterns (Kinesis Firehose → Redshift)
24. Redshift ML Prediction Queries
25. Redshift ML Churn Prediction Model
26. WLM Queue Contention Analysis
27. Incremental CDC Pipeline with COPY + MERGE
28. Customer Lifetime Value (CLV) Window Functions
29. Compression and Sort Key Performance Optimization
30. Comprehensive Monitoring Dashboard

## Quick Reference

- **Key System Tables:** `SVV_TABLE_INFO`, `STV_TBL_PERF`, `SVV_DISKUSAGE`, `STL_QUERY`, `SVL_QUERY_SUMMARY`
- **Key Commands:** `COPY`, `UNLOAD`, `VACUUM`, `ANALYZE`, `VACUUM FULL`, `ANALYZE COMPRESSION`
- **Key Views:** `SVV_VIEW_INFO`, `SVV_REDSHIFT_ML_MODELS`, `SVV_EXTERNAL_TABLES`
