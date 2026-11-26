# GCP BigQuery Interview Preparation

> **Target:** Principal Data Engineer (17 YOE)
> **Companies:** Google, Atlassian, Snowflake, Databricks, Uber, Adobe, Confluent
> **Focus:** Architecture, Performance Tuning, Partitioning, Clustering, Cost Optimization, BI Engine, Data Governance, ML, Streaming Ingestion, Federated Queries, Migration Strategies

---

## Overview

BigQuery is Google's fully managed, serverless enterprise data warehouse. It is the default analytics engine on GCP and competes directly with Snowflake and Databricks SQL Warehouses. At Principal level, you need to understand:

- **Architecture**: multi-tenant, serverless, storage/compute separation, Dremel
- **Performance**: partitioning, clustering, materialized views, query optimization
- **Cost**: on-demand vs reserved capacity, slot management, query cost anomalies
- **Data Ingestion**: batch loads, streaming inserts, Dataflow/CDC, change streams
- **Data Governance**: IAM, row/column-level security, CMEK, data lineage
- **Advanced Features**: BI Engine, ML, federated queries, Omni, reservations
- **Migration**: how to move from Snowflake/Redshift/BigQuery to other platforms

## Files

| File | Content |
|---|---|
| [01-Theory-Questions.md](01-Theory-Questions.md) | 30 theory questions with deep explanations, examples and follow-ups |
| [02-Practical-Questions.md](02-Practical-Questions.md) | 30 practical/SQL questions with code, output and real scenarios |

## Key Topics Covered

- BigQuery architecture (Dremel, Colossus, storage format)
- Partitioning (time-based, integer range, ingestion-time) and clustering
- Slot management, capacity planning, reservations, assignments
- Query execution model, EXPLAIN, query prioritization
- BI Engine (caching layer, auto vs manual)
- Streaming inserts, change streams, stream buffering
- Materialized views, clustering views, view pushdown
- Data types, nested/repeated fields, arrays, structs
- JSON handling, REGEXP, string functions
- Cost optimization strategies and query cost analysis
- Data loading (load jobs, insert jobs, copy jobs, table wildcards)
- ML in BigQuery (linear, logistic, K-means, DNN, XGBoost, forecasting)
- Federated queries (Cloud SQL, Dataproc, external tables)
- Data governance (CMEK, row-level security, column masking, data lineage)
- BigQuery Omni (multi-cloud), remote functions, JavaScript UDFs
- Migration from other warehouses to BigQuery
- Performance troubleshooting and query optimization patterns
- Data quality, schema evolution, slot-based concurrency control
- Incremental load patterns, MERGE statements
- Data sharing across projects and organizations

---

*Prepared for Principal-level interviews. Every question includes production examples and follow-up scenarios.*
