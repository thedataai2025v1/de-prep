# GCP BigQuery Interview Preparation — Theory Questions (Q1–Q30)

> **Target:** Principal Data Engineer (17 YOE)
> **Companies:** Google, Atlassian, Snowflake, Databricks, Uber, Adobe, Confluent
> **Focus:** Architecture, Dremel, Partitioning/Clustering, Slots, BI Engine, Streaming, Cost, Governance, ML, Omni

---

## Q1. Explain BigQuery's Architecture — How Is It Different from Traditional Data Warehouses?

### Question
Walk through BigQuery's architecture from a high level. How does it differ from traditional MPP warehouses like Redshift or Snowflake? What are the implications of its design for performance and cost?

### Answer

BigQuery is built on three core Google technologies:

1. **Dremel** — the distributed query engine that breaks queries into a tree of operations and executes them across thousands of machines.
2. **Colossus** — Google's global distributed storage system (the storage layer behind BigQuery).
3. **Sequoia** — the columnar storage format used internally (not Parquet/ORC — it's a proprietary format optimised for Google's hardware).

**Key Architectural Differences:**

| Aspect | BigQuery | Snowflake | Redshift |
|---|---|---|---|
| Compute model | Serverless, fully managed (no clusters to size) | Virtual warehouses you size and auto-scale | Clusters you provision and manage |
| Storage format | Proprietary (Sequoia) | Proprietary (micro-partitions) | Parquet-based |
| Scaling | Automatic, slots-based | Warehouse size (XS to 6XL) | Node type + count |
| Multi-tenancy | Yes, shared infrastructure | Yes, but isolated warehouses | Traditionally single-tenant per cluster |

**How Dremel Works:**
- A SQL query is parsed into a query plan — a tree of operations (scan, filter, join, aggregate).
- Each node in the tree can run in parallel across many workers.
- Intermediate results are streamed between stages (not written to disk), reducing I/O.
- The root node returns the final result.

**Principal-level insight:**
BigQuery's serverless model means you never provision hardware. You pay per query (on-demand) or reserve capacity (slots). This makes cost management the primary concern at scale. At companies with heavy analytics workloads (10+ TB/day), understanding slot contention and query prioritisation is more important than writing good SQL.

**Real Example:**
At a company processing 5 TB/day of ad impressions:
- On-demand pricing: unpredictable monthly costs ($8K–$25K/month depending on query volume)
- Reserved slots: we reserved 500 slots for $12K/month flat rate, with burst capacity for spikes
- Result: predictable costs, no more surprise bills, better SLA for BI dashboards

**Follow-up Questions:**
- *What happens when multiple queries compete for the same slots?* → Queries are queued based on priority (interactive, batch, service). Interactive queries get first access. You can use reservations and assignments to guarantee slots for critical workloads (e.g., BI dashboards get 200 dedicated slots).
- *Can BigQuery handle real-time analytics?* → Yes, via streaming inserts (up to 100K rows/sec per table) and BI Engine (automatically caches hot data for sub-second BI queries). However, streaming has higher costs than batch loading.

---

## Q2. BigQuery Storage Architecture — How Is Data Stored Internally?

### Question
Describe how BigQuery stores data. What is the role of table sharding, columnar storage, and compression? How does this affect query performance?

### Answer

BigQuery stores data in a **columnar format** (Sequoia) with automatic:
- **Compression** — data is compressed at rest, typically achieving 3–5× compression over raw data.
- **Sharding** — large tables are split into shards distributed across storage nodes for parallel reads.
- **Micro-partitions** — each shard is further divided for efficient scanning.

**Columnar Storage Benefits:**
1. **Query performance** — only the columns referenced in the query are read from disk. A `SELECT count(*)` scans metadata, not data. A `SELECT revenue FROM sales` reads only the revenue column.
2. **Compression** — columnar data compresses better because values in a single column are similar (e.g., dates, categories). BigQuery achieves higher compression than Parquet in many cases.
3. **Aggregation speed** — operations like `SUM`, `AVG`, `COUNT` are faster because all values are contiguous in memory.

**Example — Cost of Columnar vs Row Storage:**
```sql
-- Table: 10 billion rows, 50 columns (avg 200 bytes per row = 2 TB total)
-- Row storage: reading 1 column requires scanning all 2 TB
-- Columnar (BigQuery): reading 1 column (4 bytes/int) scans ~40 GB = 50× less I/O
```

**Slot Usage and Storage Scanning:**
BigQuery charges based on the amount of data scanned. Columnar storage means:
- `SELECT id, amount FROM transactions` — scans only id + amount columns
- `SELECT * FROM transactions` — scans all columns (expensive!)
- Partition pruning + columnar = the cheapest queries possible

**Principal-level insight:**
At scale, storage format is invisible to the user but dictates every performance decision. Understanding that BigQuery reads only required columns means you can dramatically reduce costs by writing selective queries. Also, BigQuery's compression is automatic and transparent — you cannot tune it like you can with Parquet block size or compression codec.

**Real Example:**
A financial services company had a 15 TB transaction table with 120 columns. Their Snowflake warehouse scanned all 15 TB for daily aggregates. Moving to BigQuery with selective column queries reduced the scan to ~800 GB (6.7% of total) because only 5–8 columns were needed for reporting. This saved $4K/month in query costs.

**Follow-up Questions:**
- *Does BigQuery support file formats like Parquet or Avro for direct storage?* → Not natively. BigQuery ingests data and converts it to Sequoia format. However, you can read from external data sources in Parquet, Avro, JSON, CSV and ORC format using external tables without loading them into BigQuery storage.
- *How does BigQuery handle schema evolution?* → Schema can be relaxed (`--update` flag in load jobs) to add new columns, change column types from INT64 to STRING, etc. However, you cannot remove columns or make a schema more restrictive (e.g., STRING to INT64).

---

## Q3. What Are BigQuery Slots and How Do They Control Capacity?

### Question
Explain the concept of "slots" in BigQuery. How do they affect query concurrency, performance, and cost? How would you design a slot strategy for a large enterprise?

### Answer

**Slots are BigQuery's unit of compute capacity.** Think of them as CPU cores that execute your queries. Unlike Snowflake warehouses (which you size), BigQuery slots are managed through a reservation system.

**Key Concepts:**

1. **Default Capacity** — free tier gives you 1 TB of query capacity per day, plus basic on-demand.
2. **On-Demand Pricing** — $6.25 per TB scanned (US multi-region). No slots reserved; queries use shared capacity.
3. **Capacity Commitments** — you purchase slots for 1 or 3 years (savings of 50–60% vs on-demand).
4. **Reservations** — you create named reservations with a specific number of slots, then assign projects/datasets to them.

**How Slots Work:**
```
Organisation
 └── Project A
 │   ├── Reservation: "BI Dashboards" → 200 slots
 │   │   ├── Assignment: dashboard-project → uses 200 slots
 │   └── Reservation: "Data Engineering" → 300 slots
 │       ├── Assignment: etl-project → uses 300 slots
 └── Project B
     └── No assignment → uses on-demand capacity
```

**Query Parallelism:**
- A single query can use multiple slots (up to the reservation limit).
- More slots = faster query execution (more parallelism).
- Simple queries (`SELECT count(*)`) use 1 slot; complex aggregations over billions of rows can use hundreds.

**Capacity Planning — Real Example:**
At a company with 50 analysts running BI dashboards and 10 data engineers running ETL:

| Workload | Slots Needed | Query Priority | Reservation Strategy |
|---|---|---|---|
| BI Dashboards (Looker) | 200 | Interactive | Dedicated reservation, never shares |
| ETL Pipelines (Dataflow → BQ) | 300 | Batch | Dedicated reservation, runs off-hours |
| Ad-hoc Analysis | 100 | Interactive | Shared reservation with BI |
| ML Training (BQML) | 50 | Batch | Uses remaining slots from ETL reservation |

**Principal-level insight:**
The most common BigQuery mistake at enterprise scale is not using reservations. Without them, heavy ETL queries starve BI dashboards of slots, causing dashboard timeouts. The fix is not "buy more slots" — it's proper reservation design with assignments and query prioritisation.

**Follow-up Questions:**
- *Can two queries run concurrently on the same reservation?* → Yes. If a reservation has 200 slots, Query A using 100 slots and Query B using 50 slots can run simultaneously (total 150 of 200). If Query C needs 100 slots, it queues until enough slots free up.
- *What happens if a query exceeds its reservation's slots?* → The query waits in queue until enough slots become available. With the right priority and reservation assignment, critical queries get slots first.
- *How do you monitor slot usage?* → Use the BigQuery UI (Usage → Capacity), Cloud Monitoring dashboards, or query `region-us.INFORMATION_SCHEMA.JOBS_BY_PROJECT` to see slot-milliseconds per query.

---

## Q4. Partitioning in BigQuery — Types, Benefits and Pitfalls

### Question
Explain table partitioning in BigQuery. What are the different types of partitioning? When would you choose one over another? What are the common pitfalls?

### Answer

**Partitioning divides a table into physically separate files based on a column value.** BigQuery skips unneeded partitions during queries, dramatically reducing the data scanned and cost.

**Three Types of Partitioning:**

### 1. Partition by Date/Time Column (`DATE` or `TIMESTAMP`)
```sql
CREATE TABLE orders (
  order_id INT64,
  customer_id INT64,
  order_date DATE,
  amount FLOAT64
)
PARTITION BY order_date;
```
- Each partition contains one day's data.
- Best for time-series data (events, logs, transactions).
- Query filter: `WHERE order_date >= '2024-01-01'` prunes to only the January partitions.

### 2. Partition by Ingestion Time (`_PARTITIONTIME`)
```sql
CREATE TABLE events (
  event_id INT64,
  event_data JSON
)
PARTITION BY _PARTITIONTIME;
```
- BigQuery assigns a partition based on when data was loaded (not a column in your schema).
- Useful when your data doesn't have a reliable date column.
- Each day of data ingestion goes to a separate partition.

### 3. Partition by Integer Range
```sql
CREATE TABLE users (
  user_id INT64,
  name STRING,
  email STRING
)
PARTITION BY RANGE_BUCKET(user_id, GENERATE_ARRAY(1, 10000001, 1000));
```
- Divides data into ranges of integer values.
- Useful for partitioning by user ID ranges, account IDs, etc.
- You define the boundaries explicitly.

**Performance Impact — Real Example:**
```sql
-- Table: 10 billion rows partitioned by date (3 years of data = ~1095 partitions)
-- Without partition filter: scans all 10 billion rows = $62.50
-- With partition filter (1 day): scans ~3 million rows = ~$0.02
-- Savings: 99.97% reduction in cost
```

**Partition Pruning — How It Works:**
BigQuery prunes partitions when the WHERE clause contains a **static filter** on the partition column:
```sql
-- ✅ Pruned: scans only 2024-01-01 partition
SELECT * FROM events WHERE event_date = '2024-01-01';

-- ❌ NOT pruned: scans all partitions (function on partition column)
SELECT * FROM events WHERE DATE(event_timestamp) = '2024-01-01';

-- ✅ Pruned: use partition column directly
SELECT * FROM events WHERE event_timestamp >= '2024-01-01' AND event_timestamp < '2024-01-02';
```

**Pitfalls and Best Practices:**
1. **Over-partitioning** — tables with too many small partitions (< 100 MB each) increase metadata overhead and slow queries.
2. **Partition column mismatch** — if most queries don't filter by the partition column, partitioning wastes space (each partition has metadata overhead).
3. **Partition expiration** — set `OPTIONS (partition_expiration_days = 90)` for compliance (e.g., GDPR data retention).
4. **Non-deterministic functions** — avoid using the partition column inside functions; always filter on it directly.

**Principal-level insight:**
Partitioning is the single most impactful performance/cost optimisation in BigQuery. At companies with petabyte-scale tables, choosing the right partition column can reduce query costs by 99%+. The key decision: which column do 80%+ of queries filter on? If you get this wrong, partitioning becomes a liability (more metadata, more complexity).

**Real Example:**
A ride-sharing company had a 5 TB trips table. Initial partition by `driver_id` caused 90% of queries to scan all partitions. Re-partitioning by `trip_date` reduced average query cost from $3.20 to $0.05 (98% savings) because 95% of queries filtered by date range.

**Follow-up Questions:**
- *What's the maximum number of partitions a table can have?* → No hard limit, but Google recommends fewer than 4,000–5,000 partitions for optimal performance. Beyond that, metadata lookup becomes slow.
- *Can you change the partitioning of an existing table?* → Not directly. You must create a new table with the desired partitioning and migrate data. Use `CREATE TABLE new_table PARTITION BY ... AS SELECT * FROM old_table`.
- *Does partitioning work with clustering?* → Yes, and they work together beautifully. Partitioning reduces the data set (by partition), then clustering orders data within each partition for faster filtering.

---

## Q5. Clustering in BigQuery — How It Works and When to Use It

### Question
Explain data clustering in BigQuery. How is it different from partitioning? When do you cluster, and what are the performance characteristics?

### Answer

**Clustering sorts data within each partition (or the whole table if unpartitioned) based on specified column values.** It uses **block-level min/max statistics** so BigQuery can skip reading data blocks that don't contain the values you're querying for.

**How Clustering Works Internally:**
```
Partition: 2024-01-15
 ├── Block 1: customer_id [1000–5000], region [US, UK]
 ├── Block 2: customer_id [5001–10000], region [US, JP]
 ├── Block 3: customer_id [10001–15000], region [UK, JP]
 └── Block 4: customer_id [15001–20000], region [US]

Query: WHERE customer_id = 7500
→ Skips blocks 1, 3, 4 (prunes to block 2)
→ Scans only ~25% of the partition's data
```

**Clustering vs Partitioning:**

| Aspect | Partitioning | Clustering |
|---|---|---|
| How it works | Splits table into separate files | Sorts data within files |
| Number of divisions | Can have thousands of partitions | Up to 4 clustering columns |
| Cost impact | Reduces scan dramatically | Reduces scan modestly |
| Maintenance | Automatic for ingestion-time partitioning | Automatic reclustering as data grows |
| Best for | High-cardinality date/time columns | Medium-cardinality columns (region, category) |
| Filter requirement | WHERE on partition column | WHERE, GROUP BY, ORDER BY, JOIN on cluster column |

**When to Cluster:**
1. **After partitioning** — clustering adds a second layer of data skipping within each partition.
2. **For columns with moderate cardinality** — 10–10,000 distinct values work best.
3. **For high-value queries** — frequent filtering, grouping or sorting on specific columns.
4. **When partitioning alone isn't enough** — e.g., you partition by date but also frequently filter by `customer_id` or `region`.

```sql
CREATE TABLE events (
  event_id INT64,
  event_timestamp TIMESTAMP,
  customer_id INT64,
  region STRING,
  event_type STRING,
  payload JSON
)
PARTITION BY DATE(event_timestamp)
CLUSTER BY customer_id, region;
```

**Example — Clustering Savings:**
```sql
-- Table: 1 billion rows, partitioned by date, clustered by customer_id
-- Query: SELECT * FROM events WHERE customer_id = 12345 AND event_date = '2024-01-15'
-- Without clustering: scans full day partition (~3M rows) = $0.019
-- With clustering: scans only blocks containing customer 12345 (~30K rows) = $0.00019
-- Savings within the partition: 99%
```

**Principal-level insight:**
Clustering is not a magic bullet. It works best when:
- The query filters on the clustering column with equality or range conditions.
- The clustering column has relatively low-to-medium cardinality.
- The table is large (clustering benefit scales with table size).

Common mistake: clustering on high-cardinality columns like `user_id` or `session_id` where each value appears only once. The block statistics become useless because every block contains unique values.

**Reclustering Cost:**
When you INSERT new data, BigQuery automatically reclusters periodically. You can also force reclustering with `ALTER TABLE ... CLUSTER BY ...` or by rewriting the table. Reclustering is expensive (reads and writes all the data) — do it during off-peak hours.

**Follow-up Questions:**
- *How many columns can you cluster by?* → Up to 4 columns. Order matters: the first column has the strongest impact. Put the most-queried column first.
- *Does clustering help with JOINs?* → Yes, if you join on the clustering column. BigQuery can use zone map statistics to optimise join input scanning.
- *How do you check if clustering is effective?* → Look at the query execution details in the BigQuery UI. Compare "Estimated bytes processed" with and without the clustering filter. Also check `INFORMATION_SCHEMA.COLUMNS` for clustering statistics.

---
## Q6. BigQuery Query Execution Model — How Does BigQuery Execute Queries?

### Question
Walk through how a BigQuery query is executed from submission to result. Explain the roles of the front-end, the scheduler, and the workers. What happens at each stage?

### Answer

**BigQuery Query Execution Pipeline:**

### Stage 1: Query Parsing and Analysis (Front-End)
```
User submits SQL → Parse tree → Semantic analysis → Optimisation → Execution plan
```
- The front-end service (a small set of machines) receives the query.
- It parses SQL, validates syntax, checks permissions and schema.
- The optimiser rewrites the query for efficiency (predicate pushdown, join reordering, constant folding).
- An execution plan is generated — a tree of operations with cost estimates.

### Stage 2: Job Scheduling
- The query is submitted as a **job** (every query in BigQuery is a job).
- The scheduler assigns the job to a reservation based on project assignments.
- If slots are available, the job starts immediately; otherwise, it queues.
- Query priority determines queue order: `interactive` > `batch` > `service`.

### Stage 3: Execution (Workers)
```
Execution Plan (Tree):
           ┌──────┐
           │ RETURN│
           └──┬───┘
              │
         ┌────┴────┐
         │ AGGREGATE│
         └────┬────┘
              │
         ┌────┴────┐
         │   JOIN   │
         └──┬───┬───┘
            │   │
       ┌────┘   └────┐
       │ SCAN A      │ SCAN B
```
- Each node in the tree runs on one or more worker machines.
- **Read operations** (table scans) run in parallel across many workers.
- **Shuffle operations** (joins, aggregations) redistribute data across workers.
- **Write operations** write results back to storage or return to the client.
- Workers communicate over Google's internal network (very low latency).

### Stage 4: Result Return
- Final results are returned through the front-end to the client.
- For large results, data is streamed in pages.
- BI Engine may cache results for subsequent similar queries.

**EXPLAIN Plan — What It Tells You:**
```sql
EXPLAIN OPTIONS (format = 'TEXT')
SELECT customer_id, SUM(amount)
FROM transactions
WHERE transaction_date >= '2024-01-01'
GROUP BY customer_id;
```
Output shows:
- **Steps** — each row is an operation (scan, filter, aggregate, shuffle)
- **Stage** — the execution stage number
- **Parallelism** — how many workers process this step
- **Estimated bytes** — how much data each step processes

**Real Example — Query Optimisation in Action:**
```sql
-- Original query (slow): scans 2 TB, takes 45 seconds
SELECT * FROM (
  SELECT customer_id, amount, ROW_NUMBER() OVER(PARTITION BY customer_id ORDER BY date DESC) as rn
  FROM transactions
) WHERE rn = 1;

-- Optimised query (fast): scans 500 GB, takes 12 seconds
-- The optimiser can push the WHERE into the window function, reducing data before aggregation
SELECT customer_id, amount
FROM (
  SELECT customer_id, amount, ROW_NUMBER() OVER(PARTITION BY customer_id ORDER BY date DESC) as rn
  FROM transactions
  WHERE date >= '2023-01-01'  -- Added filter to reduce data before window function
) WHERE rn = 1;
```

**Principal-level insight:**
BigQuery's optimiser is sophisticated but not perfect. At Principal level, you need to understand when to help the optimiser:
- Push filters as early as possible (before joins and aggregations).
- Avoid subqueries when CTEs or direct filters work.
- Use `EXPLAIN` to identify the most expensive step.
- Materialised views can bypass expensive computation entirely.

**Follow-up Questions:**
- *What is the maximum result size for a BigQuery query?* → 10 GB. If your query produces more than 10 GB of results, it fails. Workaround: write results to a table (`CREATE TABLE ... AS SELECT ...`) and then read from the table.
- *How does BigQuery handle query caching?* → Results are cached for 24 hours if the underlying data hasn't changed. Subsequent identical queries return from cache at zero cost. BI Engine provides additional caching for BI queries with sub-second latency.
- *Can you control query parallelism manually?* → No. BigQuery determines the number of workers automatically based on available slots and query complexity. More slots in your reservation = more parallelism = faster queries.

---

## Q7. BI Engine — What Is It and How Does It Accelerate BI Queries?

### Question
Explain BigQuery BI Engine. How does it work? When does it help, and when doesn't it? How do you configure it for optimal performance?

### Answer

**BI Engine is an in-memory caching layer** automatically deployed with BigQuery. It materialises the results of frequently run queries in a high-performance columnar cache, enabling sub-second response times for BI dashboards.

**How It Works:**
```
User Query
    │
    ▼
┌─────────────┐
│  BigQuery    │  ← Full query execution (first time)
│  Engine      │
└──────┬──────┘
       │ Result cached
       ▼
┌─────────────┐
│  BI Engine   │  ← Subsequent identical queries hit this cache
│  (Cache)     │     in <1 second
└──────┬──────┘
       │
       ▼
  Dashboard / BI Tool
```

**Key Characteristics:**
- **Automatic caching** — BigQuery automatically identifies frequently run queries and caches them.
- **Result caching** — caches the final result set, not intermediate data.
- **Incremental refresh** — when underlying data changes, BI Engine incrementally updates the cache.
- **Capacity** — comes in two forms: free (included with BigQuery) and paid (dedicated capacity for larger caches).

**BI Engine Capacity Options:**
| Plan | Cache Size | Cost | Best For |
|---|---|---|---|
| Free | Up to 10 GB | Included | Small teams, basic dashboards |
| Paid (Dedicated) | Up to 100 GB+ | $0.50/GB-day | Enterprise BI, many concurrent users |

**When BI Engine Helps:**
1. **Repeated queries** — same dashboard viewed multiple times per day.
2. **Aggregated queries** — `SUM`, `COUNT`, `AVG` over large tables.
3. **BI tool queries** — Looker, Tableau, Power BI queries that are parameterised but structurally identical.
4. **Star schema queries** — fact-to-dimension joins that are expensive but run frequently.

**When BI Engine Does NOT Help:**
1. **Ad-hoc queries** — one-off queries that won't be repeated.
2. **Full table scans** — `SELECT *` over massive tables (result too large to cache).
3. **Highly parameterised queries** — if every dashboard interaction generates a unique query, caching is ineffective.
4. **Streaming data** — if data changes constantly, the cache invalidates frequently.

**Real Example — Dashboard Performance:**
```
Scenario: Sales dashboard with 10 metrics viewed by 50 analysts

Without BI Engine:
- Each metric query: 5–15 seconds
- Full dashboard load: 30–60 seconds
- Peak concurrent users: slot contention, some queries queue

With BI Engine (20 GB cache):
- Cached metrics: <1 second
- Full dashboard load: 2–3 seconds
- No slot contention (cache serves from memory, not BigQuery slots)
```

**Configuration Tips:**
- Enable BI Engine on the dataset: `ALTER SET OPTIONS (enable_bi_engine = true)` (it's on by default).
- Monitor BI Engine cache hit ratio in BigQuery metrics.
- Size BI Engine capacity based on your top 20–30 most-run queries.
- BI Engine works best with materialised views — cache the materialised view result for instant access.

**Principal-level insight:**
BI Engine is the difference between a usable and unusable BI experience at scale. At a company with 200+ concurrent dashboard users, we saw dashboard load times drop from 45 seconds to 3 seconds by:
1. Creating materialised views for the top 15 dashboard queries
2. Enabling 50 GB of BI Engine capacity
3. Ensuring all dashboard queries matched the materialised view structure exactly

The key: BI Engine caches exact query results. Small parameter changes (different date range) may or may not hit the cache depending on how BI Engine generalises the query pattern.

**Follow-up Questions:**
- *Does BI Engine cost extra?* → The free tier is included. Paid BI Engine is $0.50 per GB of capacity per day. For 50 GB, that's $25/day ($750/month). The ROI is enormous when you consider the productivity gain for 100+ analysts.
- *How does BI Engine interact with materialised views?* → Materialised views store pre-computed results. BI Engine can cache those results in memory for sub-second access. Together, they form the fastest query path in BigQuery.
- *Can you force BI Engine to cache a specific query?* → Not directly. BI Engine automatically selects queries to cache based on frequency and result size. However, you can influence it by ensuring your BI tools generate consistent query patterns.

---

## Q8. BigQuery Pricing Models — When to Use On-Demand vs Reserved Capacity?

### Question
Compare BigQuery's pricing models. What factors determine which model is best? How do you estimate and control costs at scale?

### Answer

**Three Pricing Models:**

### 1. On-Demand (Pay-As-You-Go)
- **Cost:** $6.25 per TB scanned (US multi-region).
- **How it works:** You pay for each query based on how much data it scans.
- **Best for:** unpredictable workloads, development, ad-hoc analysis, low-volume usage.

**Example:**
```sql
-- Query scans 50 GB of data
-- Cost: 0.05 TB × $6.25 = $0.31 per query
-- 100 queries/day = $31/day = $930/month
```

### 2. Capacity Commitment (Reserved Slots)
- **Cost:** $0.10–$0.15 per slot per hour (depends on commitment term).
- **1-year commitment:** ~50% savings vs on-demand.
- **3-year commitment:** ~60% savings vs on-demand.
- **Best for:** predictable, high-volume workloads with steady query patterns.

**Sizing Example:**
```
Current on-demand cost: $5,000/month ($166/day)
Equivalent slot usage: ~300 slots average
1-year commitment for 300 slots: 300 × $0.10 × 24 × 30 = $21,600/year = $1,800/month
Savings: $5,000 - $1,800 = $3,200/month (64% reduction)
```

### 3. Free Tier
- **1 TB of queries per month, free** (per project).
- **10 GB of BI Engine cache** included.
- Good for small projects and prototyping.

**Decision Framework:**

| Factor | On-Demand | Reserved |
|---|---|---|
| Workload predictability | Unpredictable | Predictable, steady |
| Monthly query volume | < 1 TB/month | > 10 TB/month |
| Cost predictability | Variable | Fixed |
| Slot availability | Best effort | Guaranteed |
| Idle cost | $0 (no query = no cost) | You pay for reserved slots even if idle |
| Team size | Small (1–5 users) | Large (50+ users) |

**Cost Control Strategies:**
1. **Query limits** — set maximum bytes billed per query: `OPTIONS (maximum_bytes_billed = 1000000000)` (1 GB limit).
2. **Partitioning + clustering** — reduce scan size by 90–99%.
3. **Materialised views** — pre-compute expensive aggregations.
4. **Table wildcards** — scan only needed partitions: `project.dataset.table_prefix*`.
5. **Cache results** — identical queries within 24 hours cost $0.
6. **Slot monitoring** — track slot usage per project to right-size reservations.

**Real Example — Cost Optimisation Journey:**
```
Company: E-commerce platform, 50 TB BigQuery warehouse

Before optimisation:
- On-demand cost: $25,000/month
- Average query scanned 200 GB (inefficient)
- No partitioning or clustering
- Dashboard queries ran 1000×/day

Optimisation steps:
1. Added partitioning to 15 largest tables → 90% scan reduction
2. Added clustering to top 10 tables → additional 30% scan reduction
3. Created 20 materialised views for dashboard queries → eliminated repeated scans
4. Moved to 1-year capacity commitment (500 slots) → fixed cost

After optimisation:
- Reserved cost: $2,400/month
- Remaining on-demand (ad-hoc): $500/month
- Total: $2,900/month (88% savings vs $25,000)
```

**Principal-level insight:**
Cost management in BigQuery is an ongoing discipline, not a one-time setup. Query patterns change as the business grows. At a fintech company, we implemented automated cost monitoring:
- Alert when daily spend exceeds $200
- Weekly report of top 10 most expensive queries
- Monthly review of slot utilisation vs commitment
- Automatic query kill for queries exceeding 1 TB scan limit

**Follow-up Questions:**
- *Can you combine on-demand and reserved capacity?* → Yes. Reserved slots cover your baseline. Anything that exceeds reserved capacity (or queries from unassigned projects) uses on-demand pricing. This is the best of both worlds.
- *What happens if you don't use all your reserved slots?* → You still pay for them. This is why right-sizing is critical. Monitor utilisation weekly and adjust reservations downward if utilisation is consistently below 70%.
- *Does DML (INSERT, UPDATE, DELETE) cost money?* → DML operations are charged based on the amount of data processed, just like queries. However, loading data via load jobs has different pricing (free for the first 10 GB/day, then $0.01/GB for additional data).

---

## Q9. Streaming Inserts into BigQuery — How Do They Work and What Are the Limitations?

### Question
Explain how streaming inserts work in BigQuery. What are the performance characteristics, limitations, and cost implications? When would you choose streaming over batch loading?

### Answer

**Streaming inserts allow you to insert rows into BigQuery one at a time (or in small batches) without waiting for a full load job.** Data becomes available for querying almost immediately, making it suitable for real-time analytics.

**How Streaming Works:**
```
Application → BigQuery API (insertRows) → Stream Buffer → BigQuery Storage
     │                                    │
     │                            Data visible to queries
     │                            within seconds
     │                                    │
     └────────────── Up to 100K rows/sec ─┘
```

**Streaming API Methods:**
1. **Single-row insert** — `insertRows` with one row at a time.
2. **Batch insert** — `insertRows` with up to 10,000 rows per API call.
3. **Streaming buffer** — data sits in a buffer for a few seconds before being committed to storage.

**Key Characteristics:**
- **Latency:** Data is queryable within seconds (not milliseconds).
- **Throughput:** Up to 100,000 rows per second per table (higher with multiple tables).
- **Cost:** Streaming inserts are charged at $0.01 per 1,000 rows ($10 per million rows).
- **Durability:** Data is durably stored and available for immediate querying.
- **Ordering:** No guarantee of row ordering within the streaming buffer.

**Streaming vs Batch Loading:**

| Aspect | Streaming | Batch (Load Job) |
|---|---|---|
| Latency | Seconds | Minutes (depending on size) |
| Cost | $0.01 per 1,000 rows | Free (first 10 GB/day), then $0.01/GB |
| Throughput | 100K rows/sec per table | TB/hour (much higher) |
| Data freshness | Near real-time | Batch interval (15 min – 1 hour) |
| Best for | Real-time dashboards, monitoring | Daily ETL, historical data loads |
| Error handling | Row-level errors, continue | Job-level failure, retry whole job |

**Real Example — Real-Time Analytics Dashboard:**
```python
from google.cloud import bigquery

client = bigquery.Client()
table_id = "myproject.dataset.realtime_events"

# Stream individual events as they arrive
rows_to_insert = [
    {"event_id": "evt_001", "timestamp": "2024-01-15T10:30:00Z", "user_id": 12345, "event_type": "page_view"},
    {"event_id": "evt_002", "timestamp": "2024-01-15T10:30:01Z", "user_id": 12346, "event_type": "click"},
]

errors = client.insert_rows_json(table_id, rows_to_insert)
if errors:
    print(f"Insert errors: {errors}")
```

**Streaming Buffer and Query Behavior:**
- Streaming data sits in a **streaming buffer** for a few seconds before being written to permanent storage.
- Queries can read from the buffer, but the data may not be clustered or partitioned until it's committed.
- This means streaming data may not benefit from partition pruning or clustering until it's flushed to storage.

**Limitations and Gotchas:**
1. **No transactions** — streaming inserts are not transactional. Individual rows can fail while others succeed.
2. **Deduplication** — the API has built-in deduplication for a short window. Use a unique `insertId` for each row.
3. **Streaming buffer delay** — data may not appear in queries immediately if the buffer hasn't flushed.
4. **Schema relaxation** — streaming can add new fields automatically, but type mismatches cause row-level errors.
5. **Cost at scale** — streaming 1 billion rows/month costs $10K. Batch loading the same data costs ~$10.

**Principal-level insight:**
Streaming is expensive compared to batch. At a company tracking IoT sensor data (500K events/sec), we used a hybrid approach:
- **Kafka → Dataflow → BigQuery batch loads** for historical data (cheapest path)
- **Kafka → Pub/Sub → BigQuery streaming** for real-time dashboards (small subset, ~5K events/sec)
- **Materialised views** on the batch data for near-real-time analytics (refreshed every 5 minutes)
- Result: 95% of data loaded via batch ($500/month), 5% via streaming ($250/month), total $750/month vs $50K/month if all streaming.

**Follow-up Questions:**
- *What is the maximum rate for streaming inserts?* → 100,000 rows per second per table. For higher throughput, shard across multiple tables (e.g., `events_001`, `events_002`) and union them in queries.
- *How do you handle duplicate rows in streaming?* → Provide a unique `insertId` for each row. BigQuery deduplicates rows with the same `insertId` within a short window. For longer-term deduplication, use `ROW_NUMBER() OVER(PARTITION BY event_id ORDER BY timestamp)` in a view.
- *Can you stream into partitioned tables?* → Yes, but the data goes into the streaming buffer first and is assigned to the correct partition when flushed. There's a brief delay before partition pruning works on streaming data.

---

## Q10. BigQuery Data Types — Nested/Repeated Fields, Arrays, and Structs

### Question
Explain BigQuery's support for nested and repeated data. How do arrays, structs, and nested fields work? When would you use them instead of normalised tables?

### Answer

**BigQuery supports semi-structured data natively** through arrays, structs, and nested/repeated fields. This eliminates the need for complex joins in many analytical scenarios.

### Arrays
```sql
-- Array of integers
SELECT [1, 2, 3, 4, 5] AS numbers;

-- Array of strings
SELECT ['apple', 'banana', 'cherry'] AS fruits;

-- Unnest an array
SELECT fruit
FROM UNNEST(['apple', 'banana', 'cherry']) AS fruit;

-- Array aggregate
SELECT customer_id, ARRAY_AGG(order_id) AS order_ids
FROM orders
GROUP BY customer_id;
```

### Structs (Named Fields)
```sql
-- Create a struct
SELECT STRUCT('John' AS first_name, 'Doe' AS last_name, 30 AS age) AS person;

-- Access struct fields
SELECT person.first_name, person.last_name
FROM (SELECT STRUCT('John' AS first_name, 'Doe' AS last_name, 30 AS age) AS person);

-- Nested structs
SELECT STRUCT(
  'John' AS name,
  STRUCT('New York' AS city, 'US' AS country) AS address
) AS person;
```

### Nested/Repeated Fields (The Power Feature)
```sql
CREATE TABLE users (
  user_id INT64,
  name STRING,
  orders ARRAY<STRUCT<
    order_id INT64,
    order_date DATE,
    items ARRAY<STRUCT<
      product_id INT64,
      quantity INT64,
      price FLOAT64
    >>
  >>
);

-- Insert nested data
INSERT INTO users (user_id, name, orders)
VALUES (1, 'John', [
  STRUCT(1001, DATE('2024-01-15'), [
    STRUCT(501, 2, 29.99),
    STRUCT(502, 1, 49.99)
  ]),
  STRUCT(1002, DATE('2024-02-20'), [
    STRUCT(503, 1, 99.99)
  ])
]);
```

**Querying Nested Data:**
```sql
-- Flatten to row-level (like normalising)
SELECT
  u.user_id,
  u.name,
  o.order_id,
  o.order_date,
  i.product_id,
  i.quantity,
  i.price
FROM users u,
  UNNEST(u.orders) o,
  UNNEST(o.items) i;

-- Result:
-- user_id | name | order_id | order_date  | product_id | quantity | price
-- 1       | John | 1001     | 2024-01-15  | 501        | 2        | 29.99
-- 1       | John | 1001     | 2024-01-15  | 502        | 1        | 49.99
-- 1       | John | 1002     | 2024-02-20  | 503        | 1        | 99.99
```

**When to Use Nested Data:**

| Scenario | Use Nested | Use Normalised |
|---|---|---|
| One-to-many relationships (orders → items) | ✅ Yes | Also works |
| High fan-out (1 parent → 1000+ children) | ✅ Better (avoids join explosion) | ❌ Slow joins |
| JSON-like data | ✅ Natural fit | ❌ Requires parsing |
| Frequent aggregation at parent level | ✅ No unnest needed | ✅ Join is fine |
| Frequent queries at child level | ❌ Requires UNNEST | ✅ Direct query |

**Principal-level insight:**
Nested data is BigQuery's killer feature for analytical workloads. At a social media company, we stored user activity as nested arrays:
```
user_id → events[] → {timestamp, type, metadata}
```
This avoided the join explosion that would occur with normalised tables (1 user × 10,000 events = 10,000 rows). Queries aggregated at the user level were 10× faster because no join was needed.

**Performance considerations:**
- Nested data is stored efficiently in BigQuery's columnar format.
- `UNNEST` operations can be expensive on very large nested arrays.
- Queries that don't need to unnest can still filter on nested fields.
- Be careful with deeply nested structures (more than 3 levels) — they become hard to query and maintain.

**Real Example — Event Tracking:**
```sql
-- Instead of a 10-billion-row flat events table:
CREATE TABLE user_events (
  user_id INT64,
  events ARRAY<STRUCT<
    event_timestamp TIMESTAMP,
    event_type STRING,
    page_path STRING,
    session_id STRING
  >>
)
PARTITION BY DATE(_PARTITIONTIME)
CLUSTER BY user_id;

-- Query: Total events per user (no UNNEST needed for count)
SELECT user_id, ARRAY_LENGTH(events) AS total_events
FROM user_events
WHERE _PARTITIONTIME >= '2024-01-01';

-- Query: Events by type (UNNEST needed)
SELECT user_id, event_type, COUNT(*) AS event_count
FROM user_events, UNNEST(events) e
WHERE _PARTITIONTIME >= '2024-01-01'
GROUP BY user_id, event_type;
```

**Follow-up Questions:**
- *Can you index nested fields?* → No. BigQuery doesn't support traditional indexes. Clustering is your optimisation tool for nested data.
- *How does nested data affect storage costs?* → Nested data is stored efficiently. However, very large arrays per row can increase row size and affect compression. Monitor row sizes with `INFORMATION_SCHEMA.TABLES`.
- *What about UPDATE/DELETE on nested fields?* → You can update individual elements using `FOR UPDATE` with arrays, but complex modifications require reading the entire array, modifying it in SQL, and writing it back. This is expensive. Consider normalised tables if you need frequent row-level updates.

---
## Q11. Change Streams — How Do They Work and When to Use Them?

### Question
Explain BigQuery Change Streams. How do they capture data changes? What are the use cases, limitations, and performance considerations?

### Answer

**Change Streams capture every INSERT, UPDATE, and DELETE** on a source table, maintaining a log of all changes. This enables CDC (change data capture) without external tools.

**How Change Streams Work:**
```
Source Table                    Change Stream Table
┌──────────────┐               ┌─────────────────────┐
│  orders      │  Changes      │  orders_changes     │
│              │──────────────▶│                     │
│ INSERT row 1 │               │ {type: INSERT,      │
│ UPDATE row 1 │               │  row: {...},        │
│ DELETE row 2 │               │  timestamp: ...}    │
└──────────────┘               │ {type: UPDATE,      │
                               │  row: {...},        │
                               │  timestamp: ...}    │
                               └─────────────────────┘
```

**Creating a Change Stream:**
```sql
-- Enable change streams on a table
CREATE TABLE orders_changes
FOR SYSTEM_TIME ALL
AS CHANGE STREAM FOR orders
OPTIONS (
  expiration_timestamp = TIMESTAMP_ADD(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
);

-- Read changes
SELECT * FROM TABLE_CHANGE_STREAMS(
  'project.dataset.orders_changes',
  '2024-01-01 00:00:00 UTC',  -- Start timestamp
  '2024-01-01 01:00:00 UTC'   -- End timestamp
);
```

**Key Characteristics:**
- **Captures:** INSERT, UPDATE, DELETE operations.
- **Retention:** Configurable (default: up to 7 days).
- **Performance:** Minimal overhead on the source table (small latency increase on DML).
- **Schema:** The change stream table has `CHANGE_TYPE` (INSERT/UPDATE/DELETE), `CHANGE_TIMESTAMP`, and all columns from the source table.
- **Read:** Use `TABLE_CHANGE_STREAMS()` function to read changes in a time window.

**Use Cases:**
1. **CDC for downstream systems** — replicate changes to Kafka, external databases, or other BigQuery datasets.
2. **Audit trails** — track every change for compliance.
3. **Event-driven architectures** — trigger workflows based on data changes.
4. **Incremental ETL** — only process changed rows instead of full table reloads.
5. **Data synchronization** — keep multiple BigQuery datasets in sync.

**Real Example — CDC Pipeline with Change Streams:**
```sql
-- Step 1: Create change stream
CREATE CHANGE STREAM orders_changes FOR orders
OPTIONS (
  expiration_timestamp = TIMESTAMP_ADD(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
);

-- Step 2: Read changes in Dataflow/Cloud Function
-- (Run every 5 minutes)
DECLARE start_ts TIMESTAMP DEFAULT TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 5 MINUTE);

INSERT INTO downstream.orders_sync
SELECT
  CASE
    WHEN _CHANGE_TYPE = 'DELETE' THEN NULL
    ELSE o.*
  END
FROM TABLE_CHANGE_STREAMS('project.dataset.orders_changes', start_ts, CURRENT_TIMESTAMP()) o
WHERE _CHANGE_TYPE != 'DELETE';

-- Step 3: Clean up deleted rows
DELETE FROM downstream.orders_sync
WHERE order_id IN (
  SELECT order_id
  FROM TABLE_CHANGE_STREAMS('project.dataset.orders_changes', start_ts, CURRENT_TIMESTAMP())
  WHERE _CHANGE_TYPE = 'DELETE'
);
```

**Limitations:**
- **Retention window** — changes are only available for the configured retention period (max ~7 days for standard).
- **DML only** — only captures INSERT, UPDATE, DELETE. Schema changes are not tracked.
- **Cost** — change streams consume storage and slots for reading changes.
- **No ordering guarantee** — changes within a small time window may not be strictly ordered.
- **Source table requirement** — the source table must support change streams (most do, but some special tables don't).

**Principal-level insight:**
Change streams are a game-changer for CDC in BigQuery, but they're not a silver bullet. At a fintech company, we used change streams for real-time fraud detection:
- Source table: transactions (1M inserts/sec)
- Change stream → Pub/Sub → Dataflow → ML model
- Latency: 5–10 seconds from transaction to fraud decision
- Cost: change stream storage was $500/month for 7-day retention on 5 TB of daily changes

Key decision: we kept the retention short (7 days) and processed changes continuously. Long retention would have been prohibitively expensive.

**Follow-up Questions:**
- *Can change streams be used with partitioned tables?* → Yes. Changes are captured regardless of partition. When reading, you can filter by partition column.
- *What is the performance impact on the source table?* → Minimal. Change streams add a small overhead to DML operations (< 5% latency increase). The overhead is distributed across BigQuery's infrastructure.
- *How do you handle schema changes with change streams?* → You can't. Change streams don't capture schema changes. If the source table schema changes, you need to recreate the change stream. Plan schema changes carefully in production environments.

---

## Q12. Materialised Views — How Do They Work and When Are They Worth It?

### Question
Explain BigQuery materialised views. How do they differ from regular views? How are they refreshed? What are the performance and cost implications?

### Answer

**Materialised views are pre-computed query results stored as physical tables.** Unlike regular views (which are saved queries re-executed each time), materialised views store actual data, making them much faster for frequently run queries.

**Regular View vs Materialised View:**
```
Regular View:
  Query → Execute stored SQL → Scan source tables → Return result
  (Every query re-computes everything)

Materialised View:
  Query → Read pre-computed result → Incrementally refresh if needed → Return result
  (Result is cached in physical storage)
```

**Creating a Materialised View:**
```sql
CREATE MATERIALIZED VIEW dataset.daily_sales_summary
OPTIONS (
  description = 'Pre-aggregated daily sales by product category',
  enable_refresh = TRUE,
  refresh_interval_minutes = 60
)
AS
SELECT
  DATE(order_timestamp) AS order_date,
  product_category,
  COUNT(*) AS total_orders,
  SUM(order_amount) AS total_revenue,
  AVG(order_amount) AS avg_order_value,
  COUNT(DISTINCT customer_id) AS unique_customers
FROM dataset.orders
GROUP BY DATE(order_timestamp), product_category;
```

**How Automatic Refresh Works:**
1. BigQuery monitors the source tables for changes.
2. When changes are detected, it **incrementally** updates the materialised view.
3. Only the affected rows are recomputed, not the entire view.
4. The refresh happens automatically based on the refresh interval.
5. Query results are always up-to-date (within the refresh interval).

**Query Rewrite — The Magic Feature:**
```sql
-- User writes this query:
SELECT order_date, product_category, SUM(total_revenue)
FROM (
  SELECT DATE(order_timestamp) AS order_date, product_category, SUM(order_amount) AS total_revenue
  FROM orders
  GROUP BY DATE(order_timestamp), product_category
)
GROUP BY order_date, product_category;

-- BigQuery automatically rewrites it to use the materialised view:
SELECT order_date, product_category, SUM(total_revenue)
FROM dataset.daily_sales_summary
GROUP BY order_date, product_category;

-- Result: Same answer, but scanned data drops from 500 GB to 10 MB
```

**What Queries Can Be Rewritten?**
- Queries that match the materialised view's aggregation exactly.
- Queries with additional filters that can be pushed into the materialised view.
- Queries with additional aggregations on top of the materialised view.
- **Not** queries that require data not in the materialised view.

**Materialised View Limitations:**
- Must be a simple `SELECT` with `GROUP BY`.
- Cannot contain: `UNION`, `JOIN` (in older versions, now supported with restrictions), `SUBQUERY`, `UNNEST` (restricted).
- Must aggregate data (cannot be a direct pass-through of a table).
- Storage cost: materialised views consume storage like regular tables.
- Refresh cost: incremental refresh costs slots based on how much data changed.

**Real Example — Dashboard Performance:**
```
Scenario: Executive dashboard with 8 metrics, queried 500×/day

Before materialised views:
- Each query scans 200 GB of source data
- Total daily scan: 8 metrics × 500 queries × 200 GB = 800 TB/day
- Cost: 800 TB × $6.25/TB = $5,000/day
- Latency: 15–30 seconds per query

After materialised views (8 materialised views):
- Each query scans 50 MB of pre-aggregated data
- Total daily scan: 8 metrics × 500 queries × 50 MB = 200 GB/day
- Cost: 0.2 TB × $6.25/TB = $1.25/day
- Latency: <1 second per query (especially with BI Engine)
- Storage cost for materialised views: ~5 GB = $0.02/day

Savings: $5,000/day → $1.27/day (99.97% reduction)
```

**Principal-level insight:**
Materialised views are the single most impactful optimisation for BigQuery dashboards. The key is strategic placement:
1. Identify the top 20 most-run queries from `INFORMATION_SCHEMA.JOBS`.
2. Create materialised views that match those queries' aggregation patterns.
3. Ensure BI tool queries are structured to benefit from automatic query rewrite.
4. Monitor refresh patterns — if a materialised view refreshes too frequently, consider increasing the refresh interval or changing the source data pattern.

At a company with 500+ dashboards, we created 150 materialised views. The monthly query cost dropped from $150,000 to $8,000. The ROI was immediate.

**Follow-up Questions:**
- *Can materialised views have JOINs?* → Yes, BigQuery now supports materialised views with JOINs, but there are restrictions. The join must be between tables that are relatively static, and the materialised view must still be aggregating data.
- *How do you know if a materialised view is being used?* → Check `INFORMATION_SCHEMA.JOBS` — the query plan will show the materialised view being used instead of the source tables. You can also use `EXPLAIN` to see if query rewrite happened.
- *What happens if the source table is deleted?* → The materialised view becomes stale and cannot be refreshed. You need to recreate it after the source table is restored or replaced.

---

## Q13. Loading Data into BigQuery — Batch Load, Streaming, and Federated Sources

### Question
Compare the different methods of loading data into BigQuery. When would you use each method? What are the performance characteristics and limitations?

### Answer

**Five Main Data Loading Methods:**

### 1. Batch Load Jobs (Cloud Storage → BigQuery)
```
GCS Bucket ──Load Job──▶ BigQuery Table
  (CSV, JSON, Avro, Parquet, ORC)
```
- **Throughput:** Up to TB/hour.
- **Cost:** Free for the first 10 GB/day per project, then $0.01/GB.
- **Format support:** CSV, JSON, Avro, Parquet, ORC, Google Sheets.
- **Best for:** Daily ETL, bulk data transfers, historical data loads.
- **Features:** Schema inference, field delimiters, bad record handling, cluster load.

```sql
-- Load from GCS
LOAD DATA INTO dataset.events
FROM 'gs://my-bucket/events/*.parquet'
FORMAT 'PARQUET'
OPTIONS (
  skip_leading_rows = 0,
  max_bad_rows = 100
);
```

### 2. Streaming Inserts (API)
- **Throughput:** 100K rows/sec per table.
- **Cost:** $0.01 per 1,000 rows.
- **Best for:** Real-time data, IoT sensors, clickstream data.
- **See Q9 for details.**

### 3. Copy Jobs (BigQuery → BigQuery)
```
Source Table ──Copy Job──▶ Destination Table
(same project or cross-project)
```
- **Cost:** Free (no charge for copying data within BigQuery).
- **Throughput:** Very fast (internal network).
- **Best for:** Data replication, backup, data sharing, table reformatting.

```sql
-- Copy table
CREATE TABLE dataset.events_backup AS SELECT * FROM dataset.events;

-- Cross-project copy
CREATE TABLE dest_project.dataset.events
AS SELECT * FROM src_project.dataset.events;
```

### 4. Federated Queries (External Tables)
```sql
-- Query data in Cloud Storage without loading it
CREATE EXTERNAL TABLE dataset.events_external
WITH CONNECTION `project.region.connection`
OPTIONS (
  format = 'PARQUET',
  uris = ['gs://my-bucket/events/*.parquet']
);

-- Query directly
SELECT COUNT(*) FROM dataset.events_external;
```
- **Cost:** Pay per query scan (on-demand pricing).
- **Best for:** Infrequently accessed data, testing, one-time analysis.
- **Performance:** Slower than native tables (data read from GCS each time).

### 5. Transfer Service (Automated Scheduled Loads)
```
Source (Salesforce, Google Analytics, S3, Redshift) ──Transfer──▶ BigQuery
  (Scheduled: every 15 min, hourly, daily)
```
- **Best for:** Automated data ingestion from SaaS tools.
- **Cost:** Depends on source; some transfers are free, others charge per GB.
- **Features:** Schema relaxation, error handling, scheduling.

**Comparison Table:**

| Method | Latency | Throughput | Cost | Best For |
|---|---|---|---|---|
| Batch Load | Minutes | TB/hour | $0.01/GB (after 10 GB free) | Daily ETL, bulk loads |
| Streaming | Seconds | 100K rows/sec | $0.01/1K rows | Real-time, IoT |
| Copy | Seconds | Very fast | Free | Backup, replication |
| External Table | Per query | Limited | Per-scan | Infrequent access |
| Transfer Service | Scheduled | Automated | Varies by source | SaaS integration |

**Real Example — Multi-Strategy Data Pipeline:**
```
Company: Retail platform with 500 TB of data

Strategy:
1. Historical sales data (10 years) → Batch load from GCS (Parquet)
2. Real-time website events → Streaming via Dataflow
3. Product catalog (changes rarely) → Batch load weekly
4. Third-party data (supplier inventory) → Transfer Service from S3
5. Partner data (infrequently queried) → External table on GCS
6. Cross-region replication → Copy jobs every hour

Result:
- Optimal cost for each data type
- Appropriate freshness for each use case
- Total monthly cost: $15K (vs $50K if everything was streaming)
```

**Principal-level insight:**
The best data loading strategy is a hybrid approach. At a logistics company, we used:
- **Batch loads** for 95% of data (cheapest, highest throughput)
- **Streaming** for GPS tracking data (real-time fleet visibility)
- **External tables** for partner data queried monthly
- **Transfer service** for automated CRM and ERP sync

The key principle: match the loading method to the data's access pattern and freshness requirements. Don't stream everything just because you can.

**Follow-up Questions:**
- *What is the maximum file size for batch loads?* → No hard limit, but very large files (> 4.7 TB) should be split for better parallelism. BigQuery automatically splits files during load.
- *Can you load data directly from a database?* → Not directly. You need to export to a supported format first (CSV, Parquet) and then load. Tools like Cloud Dataflow, Dataform, or dbt can automate this.
- *How does BigQuery handle schema evolution during loads?* → Use `schema_update_options` in load jobs to allow field additions, type relaxations, etc. For streaming, use schema relaxation settings.

---

## Q14. BigQuery Security — IAM, Column/Row-Level Security, and CMEK

### Question
Explain BigQuery's security model. How do IAM roles, column-level security, row-level security, and CMEK work together? What is the defence-in-depth strategy?

### Answer

**BigQuery provides multiple layers of security** that work together to protect data at rest, in transit, and during access.

### 1. IAM (Identity and Access Management)
```
Project Level ──► Dataset Level ──► Table/View Level ──► Column Level
    IAM               IAM                IAM                 RLS/CLS
```

**Built-in Roles:**
| Role | Permissions |
|---|---|
| `BigQuery Admin` | Full access to all resources |
| `BigQuery Data Editor` | Create, modify, delete datasets, tables, views |
| `BigQuery Data Viewer` | Read-only access to data |
| `BigQuery Data Viewer (No Export)` | Read-only, cannot export data |
| `BigQuery Job User` | Run jobs, view job history |
| `BigQuery Resource Admin` | Manage reservations, capacity |

**Custom Roles:**
```json
{
  "title": "Custom BI Analyst",
  "description": "Can query sales data but cannot export",
  "includedPermissions": [
    "bigquery.jobs.create",
    "bigquery.tables.getData",
    "bigquery.tables.list",
    "bigquery.datasets.get"
  ]
}
```

### 2. Row-Level Security (RLS)
```sql
-- Create a view with row-level filtering
CREATE VIEW dataset.orders_secure AS
SELECT *
FROM dataset.orders
WHERE customer_region = SESSION_USER()  -- Each user sees only their region's data;
OR   'BigQuery Admin' IN (SELECT role FROM UNNEST(CURRENT_USER()));
```

**Real Example — Multi-tenant Data Isolation:**
```sql
-- Each department sees only its own data
CREATE VIEW dataset.expenses_secure AS
SELECT *
FROM dataset.expenses
WHERE department = (
  SELECT department FROM dataset.user_departments
  WHERE email = SESSION_USER()
);

-- HR sees all data
CREATE VIEW dataset.expenses_hr AS
SELECT * FROM dataset.expenses;
```

### 3. Column-Level Security
```sql
-- Hide sensitive columns from non-privileged users
CREATE VIEW dataset.employees_secure AS
SELECT
  employee_id,
  first_name,
  last_name,
  department,
  -- SSN hidden from non-HR users
  CASE
    WHEN 'BigQuery Admin' IN (SELECT role FROM UNNEST(CURRENT_USER()))
    THEN ssn
    ELSE NULL
  END AS ssn,
  -- Salary hidden from non-manager users
  CASE
    WHEN 'HR Manager' IN (SELECT role FROM UNNEST(CURRENT_USER()))
    THEN salary
    ELSE NULL
  END AS salary
FROM dataset.employees;
```

### 4. CMEK (Customer-Managed Encryption Keys)
```
BigQuery Data ──encrypted with──▶ CMEK Key (Cloud KMS)
                                    │
                                    ▼
                              You control the key
                              - Rotate keys
                              - Revoke access
                              - Audit key usage
```

**Enabling CMEK:**
```sql
CREATE SCHEMA dataset
OPTIONS (
  encryption_configuration = '{
    "kms_key_name": "projects/my-project/locations/us/keyRings/my-ring/cryptoKeys/my-key"
  }'
);
```

**CMEK Benefits:**
- **Key control** — you manage the encryption keys, not Google.
- **Key rotation** — rotate keys on a schedule for compliance.
- **Key revocation** — immediately revoke access by disabling the key.
- **Audit trail** — Cloud Audit Logs track every key access.
- **Compliance** — meets GDPR, HIPAA, PCI-DSS encryption requirements.

### 5. Data Sharing (Access Grants on Views)
```sql
-- Share a view with another project without copying data
GRANT READ ON VIEW dataset.sales_summary
TO PROJECT EDITOR `another-project`;

-- The other project can query the view but cannot see the underlying table
```

**Defence-in-Depth Strategy:**
```
Layer 1: IAM (who can access what)
Layer 2: Row-Level Security (which rows they can see)
Layer 3: Column-Level Security (which columns they can see)
Layer 4: CMEK (encryption at rest with your keys)
Layer 5: VPC Service Controls (prevent data exfiltration)
Layer 6: Audit Logging (track all access)
```

**Real Example — Healthcare Data Platform:**
```
Company: Healthcare analytics platform (HIPAA-compliant)

Security setup:
1. CMEK with quarterly key rotation
2. VPC Service Controls perimeter around BigQuery
3. Row-level security: each doctor sees only their patients
4. Column-level security: PHI fields masked for non-clinical users
5. IAM: fine-grained custom roles (no built-in admin roles)
6. Audit logging: all queries logged to Cloud Logging
7. Data sharing: analytics views shared with research partners (no raw data exposure)

Result: Passed HIPAA audit with zero findings.
```

**Principal-level insight:**
Security is not just a technical concern — it's a business and legal requirement. At a financial services company, we implemented:
- **Data classification** — tag every table with sensitivity level (public, internal, confidential, restricted).
- **Automated policy enforcement** — use Data Catalog tags to drive RLS/CLS policies.
- **Periodic access reviews** — quarterly review of who has access to what.
- **Zero-trust architecture** — no user has broad access; every access is justified and logged.

The key: security should be invisible to analysts (they just query views) but comprehensive behind the scenes.

**Follow-up Questions:**
- *What is VPC Service Controls and how does it protect BigQuery?* → VPC Service Controls create a perimeter around Google services. Data cannot leave the perimeter, preventing data exfiltration even if credentials are compromised. Essential for regulated industries.
- *Can you encrypt specific columns?* → Not directly in BigQuery. CMEK encrypts the entire table. For column-level encryption, you need to encrypt the data before loading it into BigQuery.
- *How do you audit who accessed what data?* → Enable Cloud Audit Logs for BigQuery. Every query, every table access, every schema change is logged. Export logs to BigQuery for analysis.

---

## Q15. BigQuery ML — Building and Deploying ML Models in BigQuery

### Question
Explain BigQuery ML. What models can you build? How does it compare to external ML platforms? What are the performance and cost considerations?

### Answer

**BigQuery ML lets you build, train, and use machine learning models using standard SQL** — no Python, no external tools, no data export needed.

**Supported Model Types:**
| Model | SQL Function | Use Case |
|---|---|---|
| Linear Regression | `CREATE MODEL ... OPTIONS (model_type = 'linear_reg')` | Predict continuous values |
| Logistic Regression | `CREATE MODEL ... OPTIONS (model_type = 'logistic_reg')` | Binary classification |
| K-Means Clustering | `CREATE MODEL ... OPTIONS (model_type = 'kmeans')` | Customer segmentation |
| Matrix Factorization | `CREATE MODEL ... OPTIONS (model_type = 'matrix_factorization')` | Recommendation systems |
| DNN Classifier | `CREATE MODEL ... OPTIONS (model_type = 'dnn_classifier')` | Complex classification |
| DNN Regressor | `CREATE MODEL ... OPTIONS (model_type = 'dnn_regressor')` | Complex regression |
| ARIMA + | `CREATE MODEL ... OPTIONS (model_type = 'ARIMA_PLUS')` | Time series forecasting |
| Transformer | `CREATE MODEL ... OPTIONS (model_type = 'transformer')` | NLP tasks |

**Complete Example — Churn Prediction:**
```sql
-- Step 1: Create training data
CREATE OR REPLACE TABLE dataset.churn_training AS
SELECT
  customer_id,
  total_orders,
  total_spent,
  days_since_last_order,
  support_tickets_count,
  refund_rate,
  IF(churned = TRUE, 1, 0) AS label  -- Binary label
FROM dataset.customer_features
WHERE date BETWEEN '2023-01-01' AND '2023-12-31';

-- Step 2: Train logistic regression model
CREATE OR REPLACE MODEL dataset.churn_model
OPTIONS(
  model_type = 'logistic_reg',
  input_label_cols = ['label'],
  data_split_method = 'RANDOM',
  data_split_eval_fraction = 0.2,
  data_split_col = 'customer_id',
  max_iterations = 50,
  l1_reg = 0.1,
  l2_reg = 0.01
)
AS
SELECT * FROM dataset.churn_training;

-- Step 3: Evaluate the model
SELECT * FROM ML.EVALUATE(MODEL dataset.churn_model,
  (SELECT * FROM dataset.churn_training WHERE date >= '2023-10-01')
);

-- Step 4: Predict on new data
SELECT
  customer_id,
  predicted_label AS predicted_churn,
  predicted_label_probs[OFFSET(0)].prob AS churn_probability
FROM ML.PREDICT(MODEL dataset.churn_model,
  (SELECT * FROM dataset.customer_features WHERE date = '2024-01-15')
);

-- Step 5: Feature importance
SELECT * FROM ML.FEATURE_IMPORTANCE(MODEL dataset.churn_model);
```

**Model Evaluation Metrics:**
```
Logistic Regression Output:
- Log Loss: 0.35 (lower is better)
- Accuracy: 0.89
- AUC: 0.94
- Precision: 0.87
- Recall: 0.82
- F1 Score: 0.84
```

**BigQuery ML vs External ML Platforms:**

| Aspect | BigQuery ML | Vertex AI / External |
|---|---|---|
| Language | SQL | Python, R, custom |
| Data movement | None (data stays in BigQuery) | Export needed (or remote functions) |
| Model types | 8 standard types | Unlimited (any framework) |
| Performance | Good for tabular data | Better for complex models |
| Cost | Pay per TB scanned | GPU/TPU costs, platform fees |
| Skill required | SQL knowledge | ML engineering expertise |
| Best for | Business analysts, quick prototypes | Data scientists, production ML |

**Real Example — Time Series Forecasting:**
```sql
-- Forecast daily revenue for next 30 days
CREATE OR REPLACE MODEL dataset.revenue_forecast
OPTIONS(
  model_type = 'ARIMA_PLUS',
  time_series_timestamp_col = 'date',
  time_series_data_col = 'revenue',
  forecast_horizon = 30,
  confidence_level = 0.95
)
AS
SELECT
  DATE(order_timestamp) AS date,
  SUM(order_amount) AS revenue
FROM dataset.orders
WHERE order_timestamp >= '2022-01-01'
GROUP BY DATE(order_timestamp);

-- Get forecast
SELECT
  forecast_ts AS forecast_date,
  forecast_value AS predicted_revenue,
  forecast_sdl_lo AS lower_bound,
  forecast_sdl_hi AS upper_bound
FROM ML.FORECAST(MODEL dataset.revenue_forecast,
  STRUCT(30 AS horizon, 0.95 AS confidence_level)
);
```

**Cost Considerations:**
- **Training cost:** charged based on data scanned during training (on-demand pricing).
- **Prediction cost:** charged based on data scanned during prediction.
- **Storage cost:** models are stored in BigQuery (small size, typically < 100 MB).
- **No GPU cost:** BigQuery ML runs on Google's infrastructure, no separate GPU billing.

**Principal-level insight:**
BigQuery ML is not a replacement for Vertex AI or external ML platforms. It's a complementary tool for:
1. **Rapid prototyping** — business analysts can build models without ML expertise.
2. **Simple models** — linear regression, logistic regression, and time series work well.
3. **Embedded ML** — predictions directly in SQL pipelines without API calls.
4. **Cost-effective ML** — no data export, no GPU costs, no separate platform.

At a retail company, we used BigQuery ML for:
- Demand forecasting (ARIMA+) — saved $2M in inventory costs
- Customer churn prediction (logistic regression) — 15% reduction in churn
- Customer segmentation (k-means) — improved marketing ROI by 25%

For complex models (deep learning, NLP, computer vision), we used Vertex AI. The key is using the right tool for each job.

**Follow-up Questions:**
- *Can you use custom ML models in BigQuery?* → Yes, through **Remote Functions**. You can deploy a Python model on Cloud Functions/Cloud Run and call it from BigQuery SQL. This bridges BigQuery ML and external ML platforms.
- *How do you handle model drift?* → Retrain periodically with new data. Use `ML.EVALUATE` to monitor model performance over time. Automate retraining with Cloud Scheduler + BigQuery ML.
- *What is the maximum data size for BigQuery ML training?* → No hard limit. BigQuery ML can train on TBs of data. Training time depends on model complexity and data size.

---
## Q16. BigQuery Data Sharing — How to Share Data Across Projects and Organizations?

### Question
Explain the different ways to share data in BigQuery. Compare fine-grained access grants, authorized views, and data exchange. What are the security and cost implications?

### Answer

**BigQuery provides multiple data sharing mechanisms** that let you share data without copying it, reducing storage costs and ensuring data freshness.

### 1. Fine-Grained Access Grants (Recommended)
```sql
-- Grant access to specific tables or views in another project
GRANT READ ON TABLE myproject.dataset.shared_table
TO 'group:analysts@partner-company.com';

-- Grant access to specific views (not underlying tables)
GRANT READ ON VIEW myproject.dataset.sales_summary
TO 'projectEditor:partner-project';
```

**Key characteristics:**
- Share at table or view level (not just dataset level).
- Reader pays for their own query costs (not the data owner).
- Data stays in the owner's project (no copy needed).
- Owner controls access granularly.

### 2. Authorized Views
```sql
-- Create a view that restricts what shared users can see
CREATE OR REPLACE VIEW myproject.dataset.safe_view AS
SELECT
  customer_region,
  product_category,
  COUNT(*) AS order_count,
  SUM(revenue) AS total_revenue
FROM myproject.dataset.orders
GROUP BY customer_region, product_category;

-- Grant access to the view, NOT the underlying table
GRANT READ ON VIEW myproject.dataset.safe_view
TO 'group:external-partners@example.com';

-- Grant the view service account access to the underlying table
GRANT USAGE ON SCHEMA myproject.dataset
TO 'serviceAccount:myproject.iam.gserviceaccount.com';
```

**Security benefit:** External users can query the view but cannot access the underlying raw table. They see only aggregated, non-sensitive data.

### 3. BigQuery Data Exchange
```
Publisher ──Lists dataset──▶ BigQuery Data Exchange ──Subscribes──▶ Consumer
```
- **What it is:** A marketplace for sharing datasets within and across organizations.
- **How it works:** Publishers list datasets; consumers subscribe with one click.
- **Use case:** Sharing public datasets, partner data, or cross-organizational data.
- **Access control:** Publisher controls who can subscribe.

### 4. Linked Datasets (Cross-Region/Project)
```sql
-- Link a dataset from another project
CREATE SCHEMA local_dataset
AS LINKED SCHEMA `remote-project.region.dataset`;

-- Query as if it's local
SELECT * FROM local_dataset.table_name;
```
- Data stays in the source project.
- Queries are executed against the remote data.
- Useful for multi-project architectures.

**Comparison:**

| Method | Granularity | Cost (Reader Pays) | Security | Best For |
|---|---|---|---|---|
| Fine-grained access | Table/View | Yes | Good | Cross-project sharing |
| Authorized Views | View only | Yes | Best (data masking) | External partners |
| Data Exchange | Dataset | Yes | Good | Public/partner data |
| Linked Datasets | Dataset | Yes | Depends on source | Multi-project setups |

**Real Example — Multi-Partner Analytics:**
```
Company: Insurance platform sharing data with 5 analytics partners

Architecture:
1. Raw data (claims, policies, customers) → kept private
2. Authorized views for each partner:
   - Partner A (Fraud detection): sees claims + transaction patterns
   - Partner B (Actuarial): sees aggregated claim amounts by risk factor
   - Partner C (Marketing): sees anonymised customer segments
3. Each partner queries their own view (they pay for their scans)
4. We monitor query patterns per partner via INFORMATION_SCHEMA.JOBS_BY_PROJECT

Result:
- Partners get fresh data without us copying it
- We control exactly what each partner sees
- We pay for storage; partners pay for compute
- Zero data leakage risk
```

**Principal-level insight:**
Data sharing is a strategic capability, not just a technical feature. Key considerations:
1. **Cost allocation** — clarify who pays for what (storage vs compute) upfront.
2. **Access monitoring** — track who queries what and how often. Set alerts for unusual patterns.
3. **Data governance** — document what data is shared, with whom, and why. Review quarterly.
4. **Legal compliance** — ensure data sharing agreements align with GDPR, CCPA, and industry regulations.

At a fintech company, we built a self-service data sharing portal where partners could request access to specific views. The portal automatically created authorized views, granted access, and logged all activity for audit purposes.

**Follow-up Questions:**
- *Does the data owner pay for the reader's queries?* → No. With fine-grained access grants, the reader pays for their own query costs. The owner pays for storage only.
- *Can you share data with users outside your Google Cloud organization?* → Yes, via email addresses or Google Groups. However, this requires careful security review and may not comply with all regulatory requirements.
- *How do you revoke access?* → `REVOKE READ ON TABLE myproject.dataset.table FROM 'user:email@example.com'`. Access is revoked immediately.

---

## Q17. BigQuery Performance Troubleshooting — Diagnosing and Fixing Slow Queries

### Question
Walk through a systematic approach to troubleshooting slow BigQuery queries. What tools, metrics, and techniques do you use?

### Answer

**Systematic Performance Troubleshooting Framework:**

### Step 1: Identify the Slow Query
```sql
-- Find the slowest queries in the last 7 days
SELECT
  job_id,
  user_email,
  creation_time,
  total_slot_ms / 1000 AS total_slots_seconds,
  total_bytes_processed / POWER(1024, 3) AS total_gb_scanned,
  state,
  error_result.error_message,
  query
FROM `region-us`.INFORMATION_SCHEMA.JOBS
WHERE creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND state = 'ERROR' OR total_slot_ms > 1000000
ORDER BY total_slot_ms DESC
LIMIT 20;
```

### Step 2: Analyse the Query Plan
```sql
-- Get detailed execution plan
EXPLAIN OPTIONS (format = 'TEXT')
SELECT customer_id, product_category, SUM(amount) AS total_spent
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
JOIN products p ON o.product_id = p.product_id
WHERE o.order_date >= '2024-01-01'
GROUP BY customer_id, product_category;
```

**Key metrics in EXPLAIN output:**
- **Bytes processed per step** — identify the most expensive operation.
- **Number of workers** — is the query fully parallelised?
- **Shuffle operations** — indicate data redistribution (expensive).
- **Spill to disk** — indicates memory pressure (very expensive).

### Step 3: Check for Common Performance Anti-Patterns

**1. Full Table Scans:**
```sql
-- Bad: scans entire table
SELECT * FROM orders WHERE order_date >= '2024-01-01';

-- Good: partitioned table, only scans relevant partitions
-- (Requires table to be partitioned by order_date)
SELECT * FROM orders WHERE order_date >= '2024-01-01';
-- Same query, but partitioned → only scans 1 day of data instead of 5 years
```

**2. Correlated Subqueries:**
```sql
-- Bad: runs subquery for each row
SELECT customer_id, name,
  (SELECT SUM(amount) FROM orders WHERE customer_id = c.customer_id) AS total_spent
FROM customers c;

-- Good: pre-aggregate then join
SELECT c.customer_id, c.name, COALESCE(o.total_spent, 0)
FROM customers c
LEFT JOIN (
  SELECT customer_id, SUM(amount) AS total_spent
  FROM orders GROUP BY customer_id
) o ON c.customer_id = o.customer_id;
```

**3. Cross Joins:**
```sql
-- Bad: Cartesian product
SELECT * FROM customers, products;

-- Good: proper join with condition
SELECT * FROM customers c JOIN orders o ON c.customer_id = o.customer_id;
```

### Step 4: Check Table Design
```sql
-- Check if tables are partitioned and clustered
SELECT
  table_name,
  partition_type,
  clustering_columns
FROM INFORMATION_SCHEMA.TABLES
WHERE table_schema = 'dataset';

-- Check table size
SELECT
  table_name,
  row_count,
  size_bytes / POWER(1024, 3) AS size_gb
FROM INFORMATION_SCHEMA.TABLES
WHERE table_schema = 'dataset'
ORDER BY size_bytes DESC;
```

### Step 5: Optimisation Techniques

**1. Add Partitioning:**
```sql
-- Re-create table with partitioning
CREATE TABLE dataset.orders_partitioned
PARTITION BY DATE(order_date)
CLUSTER BY customer_id, product_id
AS SELECT * FROM dataset.orders;
```

**2. Add Materialised Views:**
```sql
CREATE MATERIALIZED VIEW dataset.daily_sales
OPTIONS (enable_refresh = TRUE, refresh_interval_minutes = 60)
AS
SELECT
  DATE(order_date) AS sale_date,
  product_category,
  COUNT(*) AS order_count,
  SUM(amount) AS total_revenue
FROM dataset.orders
GROUP BY DATE(order_date), product_category;
```

**3. Use Query Hints (Advanced):**
```sql
-- Force parallel execution of a subquery
SELECT /*+ PARALLEL(8) */ *
FROM (SELECT ...);
```

### Step 6: Monitor and Iterate
- Track query performance over time using `INFORMATION_SCHEMA.JOBS`.
- Set up alerts for queries exceeding performance thresholds.
- Review query patterns monthly and adjust table design accordingly.

**Real Example — Performance Rescue:**
```
Company: E-commerce, dashboard taking 90 seconds to load

Diagnosis:
1. EXPLAIN showed 3 joins scanning 500 GB each
2. No partitioning or clustering on any table
3. Multiple correlated subqueries

Fix:
1. Added partitioning by date to all fact tables → 95% scan reduction
2. Added clustering by customer_id on orders table → 30% additional reduction
3. Replaced correlated subqueries with CTEs → eliminated redundant scans
4. Created 5 materialised views for dashboard metrics → eliminated joins entirely
5. Enabled BI Engine (20 GB cache) → sub-second responses

Result: 90 seconds → 2 seconds (45× improvement)
```

**Principal-level insight:**
Performance troubleshooting is not just about fixing individual queries. It's about building a system where performance problems are caught early:
- **Query review process** — all production queries reviewed for performance before deployment.
- **Automated monitoring** — alerts for queries exceeding 10-second latency or 100 GB scan.
- **Table design standards** — all large tables must be partitioned and clustered.
- **Regular performance audits** — monthly review of top 20 slowest queries.

**Follow-up Questions:**
- *What causes "spill to disk" in BigQuery?* → When a single worker doesn't have enough memory to process its portion of data. Fix: reduce the amount of data per worker (add partitioning/clustering), simplify the query, or increase slot allocation.
- *How do you know if partitioning is working?* → Check `total_bytes_processed` in `INFORMATION_SCHEMA.JOBS`. If partitioning is effective, the scanned bytes should be much less than the total table size.
- *What is the impact of too many partitions?* → Too many small partitions can slow down metadata operations. BigQuery recommends partitioning by time (daily/hourly) for most use cases.

---

## Q18. BigQuery Omni — How Does Cross-Cloud Querying Work?

### Question
Explain BigQuery Omni. How does it enable querying data across cloud providers? What are the performance, cost, and security considerations?

### Answer

**BigQuery Omni extends BigQuery's querying capability to data stored on other clouds** (AWS, Azure) and on-premises, without moving the data.

**Architecture:**
```
BigQuery (GCP)
    │
    │ Virtual Cluster (compute deployed in remote region)
    ▼
Data on AWS S3 / Azure Blob Storage / On-Premises
```

**How It Works:**
1. **Virtual Cluster** — BigQuery deploys compute resources (slots) in the remote cloud region where data resides.
2. **Data stays put** — data is not copied to GCP; it's queried in place.
3. **Federation** — BigQuery SQL queries are executed against remote data sources.
4. **Low latency** — compute runs close to data, avoiding cross-cloud data transfer.

**Setting Up BigQuery Omni:**
```sql
-- Create a connection to an external data source
CREATE CONNECTION `project.region.connection_id`
TYPE = 'CLOUD_RESOURCE'
云RESOURCE_TYPE = 'AWS'
AWS_PROPERTIES = {
  'aws_region': 'us-east-1',
  'credentials': '{...}'
};

-- Create an external table
CREATE EXTERNAL TABLE dataset.aws_data
WITH CONNECTION `project.region.connection_id`
OPTIONS (
  format = 'PARQUET',
  uris = ['s3://my-bucket/data/*.parquet']
);

-- Query it like any BigQuery table
SELECT COUNT(*) FROM dataset.aws_data;
```

**Key Characteristics:**
- **Compute location** — slots run in the remote cloud (AWS/Azure).
- **Data location** — data stays in its original location.
- **Cost** — you pay for BigQuery slots + remote cloud storage access.
- **Performance** — near-native performance for data in the same region.
- **Security** — data is not copied; IAM controls access.

**Use Cases:**
1. **Multi-cloud analytics** — query data across GCP, AWS, and Azure in a single query.
2. **Data sovereignty** — keep data in a specific region while using BigQuery's analytics.
3. **Migration bridge** — query data on the source cloud while migrating to GCP.
4. **Cost optimization** — avoid data egress charges by processing data in-place.

**Real Example — Multi-Cloud Revenue Dashboard:**
```sql
-- Combine data from GCP, AWS, and Azure in one query
SELECT
  'GCP' AS cloud,
  DATE(timestamp) AS date,
  SUM(revenue) AS daily_revenue
FROM gcp_dataset.sales
WHERE DATE(timestamp) >= '2024-01-01'

UNION ALL

SELECT
  'AWS' AS cloud,
  DATE(timestamp) AS date,
  SUM(revenue) AS daily_revenue
FROM aws_external.sales  -- BigQuery Omni table pointing to S3
WHERE DATE(timestamp) >= '2024-01-01'

UNION ALL

SELECT
  'Azure' AS cloud,
  DATE(timestamp) AS date,
  SUM(revenue) AS daily_revenue
FROM azure_external.sales  -- BigQuery Omni table pointing to Azure Blob
WHERE DATE(timestamp) >= '2024-01-01'

GROUP BY cloud, date
ORDER BY cloud, date;
```

**Performance Considerations:**
- **Latency** — depends on network connectivity between BigQuery compute and remote data.
- **Throughput** — limited by the remote storage's read throughput.
- **Data format** — Parquet and ORC give the best performance (columnar, compressed).
- **Partitioning** — external tables can be partitioned for better performance.

**Cost Considerations:**
- **BigQuery slots** — you pay for slots used by Omni queries (same pricing as regular queries).
- **Cloud storage costs** — you pay the remote cloud for storage access (e.g., S3 GET requests).
- **No data egress** — data is not transferred out of the remote cloud, avoiding egress charges.
- **Slot reservation** — you can reserve slots for Omni to ensure capacity.

**Principal-level insight:**
BigQuery Omni is a strategic tool for multi-cloud organisations. At a global enterprise with data spread across GCP, AWS, and Azure:
- We used Omni for **executive dashboards** that needed a unified view of all clouds.
- We used **regular BigQuery** for deep analytics on GCP data.
- We used **AWS Athena** for deep analytics on AWS data.
- Omni was the bridge, not the primary analytics engine.

Key lesson: Omni is best for **federation and aggregation**, not for heavy analytical processing on remote data. Move data to BigQuery for heavy workloads; use Omni for lightweight cross-cloud queries.

**Follow-up Questions:**
- *Can you write data back to remote storage from BigQuery Omni?* → No. Omni is read-only for external data. To write, you need to use the remote cloud's native tools or export from BigQuery.
- *What data formats does Omni support?* → Parquet, ORC, CSV, JSON, Avro. Parquet and ORC are recommended for best performance.
- *How does Omni handle authentication to remote data?* → You provide credentials (IAM roles, access keys) when creating the connection. BigQuery uses these to access the remote data on your behalf.

---

## Q19. Remote Functions and JavaScript UDFs — Extending BigQuery with Custom Logic

### Question
Explain BigQuery Remote Functions and JavaScript UDFs. How do they differ? When would you use each? What are the performance and cost implications?

### Answer

**BigQuery provides two ways to extend SQL with custom logic:** JavaScript UDFs (run inside BigQuery) and Remote Functions (run on external services).

### JavaScript UDFs (User-Defined Functions)
```sql
-- Define a JavaScript UDF inline
CREATE TEMP FUNCTION calculate_discount(price FLOAT64, discount_pct FLOAT64)
RETURNS FLOAT64
AS (
  price * (1 - discount_pct / 100)
);

-- Use it in a query
SELECT
  product_id,
  price,
  calculate_discount(price, 15) AS discounted_price
FROM products;
```

**Characteristics:**
- Runs inside BigQuery (on the worker nodes).
- Uses V8 JavaScript engine.
- Limited memory (per-row execution).
- Good for simple transformations, string manipulation, date calculations.
- **Cost:** charged as part of the query (no extra charge).

**Limitations:**
- Cannot access external resources (HTTP, databases, APIs).
- Limited to simple, stateless functions.
- Performance degrades with complex logic (JavaScript is slower than SQL for data processing).
- Memory limit per function call.

### Remote Functions
```sql
-- Create a remote function that calls a Cloud Function
CREATE OR REPLACE FUNCTION dataset.predict_churn(
  total_orders INT64,
  total_spent FLOAT64,
  days_since_last_order INT64
)
RETURNS FLOAT64
REMOTE WITH CONNECTION `project.region.connection`
AS 'predict_churn';  -- Name of the Cloud Function/Cloud Run service

-- Use it in a query
SELECT
  customer_id,
  total_orders,
  total_spent,
  days_since_last_order,
  dataset.predict_churn(total_orders, total_spent, days_since_last_order) AS churn_probability
FROM customers;
```

**Architecture:**
```
BigQuery Query
    │
    │ (batch of rows)
    ▼
Cloud Function / Cloud Run / AWS Lambda
    │
    │ (predictions)
    ▼
BigQuery Query continues with results
```

**Characteristics:**
- Runs on external services (Cloud Functions, Cloud Run, AWS Lambda, Azure Functions).
- Can access any external resource (APIs, databases, ML models).
- Supports any language (Python, Node.js, Go, etc.).
- **Cost:** BigQuery query cost + external service cost.
- **Performance:** batch calls (up to 100 rows per call) to minimise latency.

**Real Example — ML Prediction Pipeline:**
```python
# Cloud Function (Python) - deployed on Cloud Run
from flask import Flask, request, jsonify
import joblib

app = Flask(__name__)
model = joblib.load('/app/models/churn_model.pkl')

@app.route('/predict_churn', methods=['POST'])
def predict():
    # BigQuery sends a batch of rows
    rows = request.json['instances']
    predictions = []
    for row in rows:
        features = [row['total_orders'], row['total_spent'], row['days_since_last_order']]
        pred = model.predict([features])[0]
        predictions.append(float(pred))
    return jsonify({'predictions': predictions})
```

```sql
-- BigQuery SQL calls the remote function
SELECT
  customer_id,
  name,
  dataset.predict_churn(total_orders, total_spent, days_since_last_order) AS churn_probability
FROM customers
WHERE churn_probability > 0.7;  -- Identify at-risk customers
```

**Comparison:**

| Aspect | JavaScript UDF | Remote Function |
|---|---|---|
| Execution location | Inside BigQuery | External service |
| Language | JavaScript | Any (Python, Go, etc.) |
| External access | No | Yes (APIs, ML models) |
| Performance | Fast (no network) | Slower (network latency) |
| Cost | Included in query | Query + external service cost |
| Complexity | Simple logic | Complex logic, ML, external data |
| Batch size | Per-row | Up to 100 rows per call |

**Principal-level insight:**
Remote functions are powerful but come with significant performance overhead. At a company using remote functions for ML predictions:
- **Batch size tuning** — we tuned the batch size from 10 to 100, reducing latency by 5×.
- **Caching** — we cached predictions for unchanged rows to avoid redundant calls.
- **Fallback logic** — we implemented a fallback to a BigQuery ML model if the remote service was unavailable.
- **Cost control** — we set a maximum rows limit per query to prevent runaway costs.

Key rule: use JavaScript UDFs for simple logic that can't be expressed in SQL. Use remote functions when you need external services (ML models, APIs, custom algorithms). Avoid remote functions for simple logic that SQL or JavaScript UDFs can handle.

**Follow-up Questions:**
- *What happens if a remote function call fails?* → The entire query fails. You need to implement retry logic and error handling in the remote service. Consider implementing a fallback mechanism.
- *Can remote functions return arrays or structs?* → Yes. The return type can be any BigQuery data type, including arrays and structs.
- *How do you authenticate remote functions?* → Use IAM service accounts with appropriate permissions. The connection object stores the credentials securely.

---

## Q20. BigQuery Capacity Planning — Reservations, Assignments, and Priority

### Question
Explain BigQuery's capacity management system. How do reservations, assignments, and query priority work? How do you plan capacity for a growing organisation?

### Answer

**BigQuery capacity is managed through slots** — the fundamental unit of compute. Understanding capacity planning is critical for performance and cost management.

**What is a Slot?**
- A slot is an abstract unit of compute capacity.
- One slot ≈ one CPU core dedicated to your query.
- Queries consume multiple slots in parallel.
- More slots = faster query execution.

**Capacity Hierarchy:**
```
Organization
    │
    ├── Reservation 1 (1000 slots)
    │       ├── Assignment → Project A
    │       └── Assignment → Project B
    │
    ├── Reservation 2 (500 slots)
    │       └── Assignment → Project C
    │
    └── Shared Reservation (200 slots)
            └── Assignment → All projects (fallback)
```

**Creating Reservations and Assignments:**
```sql
-- Create a reservation
CREATE RESOLUTION project.region.reservation_name
OPTIONS (
  slot_capacity = 1000,
  concurrency = 100
);

-- Assign reservation to a project
ALTER RESERVATION project.region.reservation_name
ADD ASSIGNMENT project_id = 'my-project';

-- Create a shared reservation (fallback for all projects)
CREATE RESERVATION project.region.shared
OPTIONS (
  slot_capacity = 200,
  concurrency = 50
);

ALTER RESERVATION project.region.shared
ADD ASSIGNMENT project_id = '*';  -- Wildcard: all projects
```

**Query Priority:**
| Priority | Use Case | Slot Behaviour |
|---|---|---|
| `interactive` (default) | Ad-hoc analysis, dashboards | Uses reserved slots; queues if none available |
| `batch` | ETL, data loading | Uses leftover slots; does not displace interactive queries |
| `service` | System operations | Lowest priority |

**Concurrency Limits:**
```sql
-- Limit concurrent queries per project
ALTER RESERVATION project.region.reservation_name
SET OPTIONS (concurrency = 50);

-- This means: max 50 queries can run simultaneously
-- Additional queries queue until slots free up
```

**Capacity Planning Framework:**

**Step 1: Measure Current Usage**
```sql
-- Average daily slot usage
SELECT
  DATE(creation_time) AS date,
  SUM(total_slot_ms) / 1000 / 3600 AS total_slot_hours,
  AVG(total_slot_ms) / 1000 AS avg_slot_seconds_per_query,
  COUNT(*) AS num_queries
FROM `region-us`.INFORMATION_SCHEMA.JOBS
WHERE creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
GROUP BY DATE(creation_time)
ORDER BY date;

-- Peak hourly slot usage
SELECT
  TIMESTAMP_TRUNC(creation_time, HOUR) AS hour,
  SUM(total_slot_ms) / 1000 / 3600 AS slot_hours_in_hour
FROM `region-us`.INFORMATION_SCHEMA.JOBS
WHERE creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
GROUP BY hour
ORDER BY slot_hours_in_hour DESC
LIMIT 10;
```

**Step 2: Determine Required Capacity**
```
Average daily slot hours: 500 slot-hours
Peak hourly slot usage: 80 slot-hours
Average slots per query: 50 slots

Required capacity:
- Base: 100 slots (covers average load)
- Peak: 200 slots (covers peak hours)
- Buffer: 50 slots (for unexpected spikes)
- Total: 350 slots recommended
```

**Step 3: Design Reservation Structure**
```
Organisation: Tech company with 3 teams

Reservation structure:
1. Data Engineering (1000 slots)
   - High-volume ETL, batch processing
   - Batch priority queries

2. Analytics (500 slots)
   - Ad-hoc analysis, dashboards
   - Interactive priority queries

3. Shared (200 slots)
   - Fallback for all teams
   - Handles cross-team collaboration queries

Total: 1700 slots
```

**Real Example — Scaling from Startup to Enterprise:**
```
Month 1–3 (Startup):
- 50 slots on-demand
- 5 users, 100 queries/day
- Cost: ~$200/month

Month 4–6 (Growth):
- 200 slots (1-year commitment)
- 20 users, 500 queries/day
- Cost: ~$1,440/month

Month 7–12 (Enterprise):
- 1000 slots (3-year commitment)
- 100 users, 2000 queries/day
- Cost: ~$7,200/month (with 3-year discount)
- Separate reservations per team
- Concurrency limits to prevent slot starvation
```

**Principal-level insight:**
Capacity planning is iterative, not one-time. At a company that grew from 10 to 500 analysts in 2 years:
- We started with on-demand, moved to 1-year commitment at 6 months.
- We created team-specific reservations at 100 users.
- We implemented concurrency limits at 200 users to prevent slot hoarding.
- We switched to 3-year commitment at 300 users for cost savings.
- We monitor slot utilisation daily and adjust reservations monthly.

Key metrics to track:
- **Slot utilisation %** — target 60–80% (below 60% = over-provisioned, above 80% = capacity issues).
- **Query queue time** — should be < 10 seconds for interactive queries.
- **Queries per slot** — efficiency metric; higher is better.
- **Cost per query** — should decrease as you move from on-demand to reserved.

**Follow-up Questions:**
- *What happens when all slots are busy?* → Queries queue. Interactive queries have higher priority than batch. Queue time depends on how many queries are ahead and how fast they complete.
- *Can you share slots between projects?* → Yes, through shared reservations. A wildcard assignment (`*`) makes slots available to all projects. Be careful: uncontrolled sharing can lead to slot contention.
- *How do you right-size reservations?* → Monitor `INFORMATION_SCHEMA.JOBS` for 30 days. Look at peak hourly usage. Add 20–30% buffer. Adjust monthly based on actual usage.

---
## Q21. BigQuery ML — What Machine Learning Capabilities Does BigQuery Provide?

### Question
Explain BigQuery ML. What models can you build? How does it compare to external ML platforms? What are the production considerations?

### Answer

**BigQuery ML lets you build and run machine learning models using standard SQL** — no code export, no separate ML platform needed. It runs inside BigQuery, processing data where it lives.

**Supported Model Types:**
| Model | SQL Keyword | Use Case |
|---|---|---|
| Linear Regression | `CREATE MODEL ... OPTIONS (model_type = 'LINEAR_REG')` | Predict continuous values |
| Logistic Regression | `CREATE MODEL ... OPTIONS (model_type = 'LOGISTIC_REG')` | Binary/multi-class classification |
| K-Means Clustering | `CREATE MODEL ... OPTIONS (model_type = 'KMEANS')` | Customer segmentation |
| Matrix Factorization | `CREATE MODEL ... OPTIONS (model_type = 'MATRIX_FACTORIZATION')` | Recommendation systems |
| DNN (Deep Neural Network) | `CREATE MODEL ... OPTIONS (model_type = 'DNN_REG'/'DNN_CLASS')` | Complex patterns |
| ARIMA + | `CREATE MODEL ... OPTIONS (model_type = 'ARIMA_PLUS')` | Time series forecasting |
| XGBoost | `CREATE MODEL ... OPTIONS (model_type = 'BOOSTED_TREE_REG'/'BOOSTED_TREE_CLASS')` | Tabular data, high accuracy |
| Forecast | `ML.FORECAST()` | Time series prediction |
| Embedding | `CREATE MODEL ... OPTIONS (model_type = 'TEXT_EMBEDDING')` | Text/vector similarity |

**Creating a Model:**
```sql
-- Logistic Regression: Predict customer churn
CREATE OR REPLACE MODEL dataset.churn_model
OPTIONS(
  model_type = 'LOGISTIC_REG',
  input_label_cols = ['churned'],
  auto_class_weights = TRUE,
  max_iterations = 50
)
AS
SELECT
  customer_id,
  total_orders,
  total_spent,
  days_since_last_order,
  support_tickets_count,
  churned  -- 0 or 1
FROM dataset.customer_data
WHERE DATE(created_at) >= '2023-01-01';
```

**Evaluating a Model:**
```sql
-- Get model evaluation metrics
SELECT
  accuracy,
  precision,
  recall,
  f1_score,
  log_loss,
  roc_auc
FROM ML.EVALUATE(MODEL dataset.churn_model,
  (
    SELECT
      customer_id,
      total_orders,
      total_spent,
      days_since_last_order,
      support_tickets_count,
      churned
    FROM dataset.customer_data
    WHERE DATE(created_at) >= '2024-01-01'  -- Holdout test set
  )
);

-- Expected output:
-- accuracy | precision | recall | f1_score | log_loss | roc_auc
-- 0.85     | 0.78      | 0.72   | 0.75     | 0.45     | 0.82
```

**Predicting with a Model:**
```sql
-- Predict churn for all customers
SELECT
  customer_id,
  name,
  total_orders,
  total_spent,
  predicted_churned,
  predicted_churned_probs  -- Probability for each class
FROM ML.PREDICT(MODEL dataset.churn_model,
  (
    SELECT
      customer_id,
      name,
      total_orders,
      total_spent,
      days_since_last_order,
      support_tickets_count
    FROM dataset.customers
  )
)
WHERE predicted_churned = 1
ORDER BY predicted_churned_probs[OFFSET(1)].prob DESC;  -- Highest churn probability first
```

**Time Series Forecasting:**
```sql
-- ARIMA+ for sales forecasting
CREATE OR REPLACE MODEL dataset.sales_forecast_model
OPTIONS(
  model_type = 'ARIMA_PLUS',
  time_series_timestamp_col = 'sale_date',
  time_series_data_col = 'revenue',
  freeze_coefficients = TRUE
)
AS
SELECT
  sale_date,
  SUM(revenue) AS revenue
FROM dataset.sales
WHERE sale_date >= '2022-01-01'
GROUP BY sale_date;

-- Forecast next 30 days
SELECT
  timestamp,
  forecast_revenue,
  forecast_sma_upper,  -- Upper bound of confidence interval
  forecast_sma_lower   -- Lower bound of confidence interval
FROM ML.FORECAST(MODEL dataset.sales_forecast_model,
  STRUCT(30 AS forecast_horizon, 0.95 AS confidence_level)
);
```

**BigQuery ML vs External ML Platforms:**

| Aspect | BigQuery ML | Vertex AI / External |
|---|---|---|
| Data movement | None (data stays in BQ) | Export data required |
| Language | SQL | Python, R, etc. |
| Model types | Standard (listed above) | Any (custom architectures) |
| Hyperparameter tuning | Limited | Extensive |
| Deployment | SQL-only prediction | REST API, batch, streaming |
| Cost | BigQuery slot cost | Separate compute cost |
| Best for | Quick prototypes, SQL-only teams, standard models | Complex models, custom architectures, production ML |

**Principal-level insight:**
BigQuery ML is not a replacement for a full ML platform — it's a complementary tool. At a company with 200+ analysts:
- **Analysts** use BigQuery ML for quick experiments (churn prediction, segmentation, forecasting).
- **Data Scientists** use Vertex AI for production models (custom architectures, A/B testing, model monitoring).
- **Bridge** — BigQuery ML models are used for rapid prototyping. Promising models are re-built in Vertex AI for production.

Key advantages of BigQuery ML:
1. **Democratisation** — analysts who know SQL but not Python can build ML models.
2. **Speed** — from data to prediction in minutes, not days.
3. **Scale** — handles TB-scale data without exporting.
4. **Integration** — predictions can be used directly in SQL pipelines.

**Follow-up Questions:**
- *Can you retrain BigQuery ML models automatically?* → Yes. Use `CREATE OR REPLACE MODEL` with a scheduled query in Cloud Scheduler + Cloud Functions, or use BigQuery's built-in model retraining with `OPTIONS (enable_connection = TRUE)`.
- *How do you monitor model drift?* → Compare `ML.EVALUATE` results over time on recent data. Set up automated alerts if accuracy drops below a threshold.
- *Can BigQuery ML handle image or text data?* → Limited. Text embedding models are supported for text similarity. For images, audio, or complex NLP, use Vertex AI.

---

## Q22. Federated Queries in BigQuery — Querying External Data Sources

### Question
Explain how to query external data sources from BigQuery. Compare external tables, federated queries, and BigQuery Omni.

### Answer

**BigQuery can query data stored outside BigQuery** without moving it, through several mechanisms.

### 1. External Tables (GCS, S3, Azure Blob)
```sql
-- Create an external table pointing to Parquet files in GCS
CREATE EXTERNAL TABLE dataset.gcs_data
WITH CONNECTION `project.region.connection`
OPTIONS (
  format = 'PARQUET',
  uris = ['gs://my-bucket/data/*.parquet']
);

-- Query it like a regular table
SELECT COUNT(*) FROM dataset.gcs_data;
```

**Supported formats:** Parquet, ORC, CSV, JSON, Avro, GoogleSheets.

### 2. Federated Queries (Cloud SQL, AlloyDB, Spanner)
```sql
-- Create a connection to Cloud SQL
CREATE CONNECTION `project.region.cloudsql_conn`
TYPE = 'CLOUD_SQL'
CLOUD_SQL_PROPERTIES = {
  'type': 'POSTGRES',
  'cloud_sql_instance_name': 'project:region:instance'
};

-- Create a federated table
CREATE FEDERATED TABLE dataset.postgres_data
REMOTE TABLE 'schema.table_name'
WITH CONNECTION `project.region.cloudsql_conn`
COLUMNS (
  id INT64,
  name STRING,
  created_at TIMESTAMP
);

-- Query across BigQuery and Cloud SQL in one query
SELECT
  bq.*,
  pg.name
FROM dataset.bigquery_table bq
JOIN dataset.postgres_data pg ON bq.id = pg.id;
```

### 3. BigQuery Omni (Cross-Cloud)
```sql
-- Query data on AWS S3 (discussed in Q18)
CREATE EXTERNAL TABLE dataset.aws_s3_data
WITH CONNECTION `project.region.aws_conn`
OPTIONS (
  format = 'PARQUET',
  uris = ['s3://my-bucket/data/*.parquet']
);
```

**Comparison:**

| Method | Data Location | Performance | Best For |
|---|---|---|---|
| External Tables (GCS) | GCS bucket | Good (within same region) | Staging area, external data |
| Federated Queries | Cloud SQL/AlloyDB | Moderate (network latency) | Joining BQ with relational data |
| BigQuery Omni | AWS/Azure | Good (compute near data) | Multi-cloud analytics |

**Real Example — Hybrid Transactional + Analytical:**
```sql
-- Join BigQuery analytics data with Cloud SQL transactional data
SELECT
  o.order_id,
  o.order_date,
  o.amount,
  c.customer_name,
  c.credit_score
FROM dataset.bigquery_orders o
JOIN dataset.cloudsql_customers c ON o.customer_id = c.customer_id
WHERE o.order_date >= '2024-01-01';
```

**Performance Considerations:**
- External tables can be slower than native BigQuery tables.
- Partitioning external tables improves performance: `OPTIONS (partition_expressions = [DATE(timestamp_col)])`.
- Clustering external tables: `OPTIONS (cluster_expressions = [customer_id])`.
- Cache results when possible to avoid repeated external reads.

**Principal-level insight:**
Federated queries are useful but have limitations. At a company with data spread across BigQuery and Cloud SQL:
- We used federated queries for **ad-hoc analysis** joining both sources.
- For **production dashboards**, we replicated Cloud SQL data to BigQuery via CDC (using Debezium + Kafka) to avoid federation latency.
- **Rule of thumb:** use federation for lightweight, infrequent queries. For heavy workloads, move data to BigQuery.

**Follow-up Questions:**
- *Can you write back to external tables?* → No. External tables are read-only. To write, use the external system's native tools.
- *How do schema changes in the external source affect BigQuery?* → BigQuery detects schema changes automatically for some formats (JSON, Avro). For others (CSV, Parquet), you may need to update the external table definition.
- *What about authentication for external data?* → Use service accounts with appropriate IAM permissions. For GCS, grant `storage.objects.get` to the BigQuery service account.

---

## Q23. Data Quality and Governance in BigQuery

### Question
How do you implement data quality checks, data governance, and compliance in BigQuery? What tools and strategies do you use?

### Answer

**Data quality and governance are critical for production data platforms.** BigQuery provides several built-in capabilities, supplemented by third-party tools.

### 1. Data Quality Framework

**Schema Validation:**
```sql
-- Enforce non-null constraints
ALTER TABLE dataset.orders
ALTER COLUMN customer_id SET NOT NULL;

-- Enforce data type constraints
ALTER TABLE dataset.orders
ALTER COLUMN amount SET DATA TYPE = NUMERIC(10, 2);

-- Check data quality with assertions
SELECT
  'NULL customer_id' AS check_name,
  COUNTIF(customer_id IS NULL) AS failing_rows,
  COUNT(*) AS total_rows,
  SAFE_DIVIDE(COUNTIF(customer_id IS NULL), COUNT(*)) AS failure_rate
FROM dataset.orders
WHERE order_date >= '2024-01-01';
```

**Data Profiling:**
```sql
-- Profile a column
SELECT
  COUNT(*) AS total_rows,
  COUNT(DISTINCT customer_id) AS distinct_customers,
  MIN(order_date) AS earliest_order,
  MAX(order_date) AS latest_order,
  AVG(amount) AS avg_amount,
  PERCENTILE_CONT(amount, 0.5) OVER() AS median_amount,
  PERCENTILE_CONT(amount, 0.95) OVER() AS p95_amount
FROM dataset.orders;
```

**Automated Quality Checks:**
```sql
-- Run as a scheduled query daily
WITH quality_checks AS (
  SELECT 'row_count' AS check_name, COUNT(*) AS value FROM dataset.orders
  UNION ALL
  SELECT 'null_customer_id', COUNTIF(customer_id IS NULL) FROM dataset.orders
  UNION ALL
  SELECT 'negative_amount', COUNTIF(amount < 0) FROM dataset.orders
  UNION ALL
  SELECT 'future_date', COUNTIF(order_date > CURRENT_DATE()) FROM dataset.orders
)
SELECT * FROM quality_checks
WHERE value > 0 AND check_name != 'row_count';
-- If any row returns, there's a data quality issue
```

### 2. Data Governance Tools

**BigQuery Data Catalog:**
```sql
-- Add tags to tables for classification
-- (Done through GCP Console or API)
-- Tags: sensitivity level, data owner, retention period

-- Search the data catalog
-- (Done through GCP Console)
-- Find tables by tag, name, or description
```

**Column-Level Security:**
```sql
-- Grant access to specific columns only
GRANT SELECT(customer_id, name, email) ON TABLE dataset.customers
TO 'group:marketing-team@company.com';

-- Grant access to all columns except sensitive ones
GRANT SELECT(order_id, order_date, amount) ON TABLE dataset.orders
TO 'group:analysts@company.com';
-- analysts cannot see customer_id or payment_info
```

**Row-Level Access:**
```sql
-- Create a view that filters data based on user's region
CREATE OR REPLACE VIEW dataset.regional_sales AS
SELECT *
FROM dataset.sales
WHERE region = SESSION_USER();  -- Or use a mapping table

-- Grant access to the view, not the underlying table
GRANT READ ON VIEW dataset.regional_sales
TO 'group:regional-managers@company.com';
```

### 3. Compliance and Security

**Customer-Managed Encryption Keys (CMEK):**
```
Data → Encrypted with CMEK → Stored in BigQuery
              │
              └── Key managed in Cloud KMS
                   │
                   └── You control key rotation, access, deletion
```
- Enable CMEK at the project or dataset level.
- Keys are stored in Cloud KMS (you control them).
- BigQuery cannot access your data without your key.
- Required for many compliance frameworks (HIPAA, PCI-DSS, GDPR).

**Audit Logging:**
```
BigQuery automatically logs:
- All queries executed
- Data access patterns
- Schema changes
- Access control changes

These logs go to Cloud Audit Logs → can be exported to BigQuery for analysis
```

```sql
-- Query audit logs to find who accessed sensitive data
SELECT
  protoPayload.authenticationInfo.principalEmail,
  protoPayload.methodName,
  protoPayload.resourceName,
  timestamp
FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE query LIKE '%customers%'
  AND creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
ORDER BY creation_time DESC;
```

**Data Retention:**
```sql
-- Set table expiration (auto-delete after N days)
CREATE TABLE dataset.temp_data
OPTIONS (expiration_timestamp = TIMESTAMP_ADD(CURRENT_TIMESTAMP(), INTERVAL 30 DAY))
AS SELECT * FROM dataset.source_data;

-- Or alter existing table
ALTER TABLE dataset.temp_data
SET OPTIONS (expiration_timestamp = TIMESTAMP_ADD(CURRENT_TIMESTAMP(), INTERVAL 30 DAY));
```

**Real Example — GDPR Compliance:**
```
Company: E-commerce platform serving EU customers

Requirements:
1. Right to be forgotten (delete customer data on request)
2. Data minimisation (only collect what's needed)
3. Data portability (export data in machine-readable format)
4. Consent management (track consent status)

Implementation:
1. PII columns encrypted with CMEK
2. Automated deletion job triggered by GDPR request API:
   DELETE FROM dataset.customers WHERE customer_id = @customer_id;
   DELETE FROM dataset.orders WHERE customer_id = @customer_id;
   DELETE FROM dataset.events WHERE customer_id = @customer_id;
3. Data export API generates CSV/JSON for portability requests
4. Consent table tracks opt-in/opt-out status per customer
5. All data access logged for audit trail
```

**Principal-level insight:**
Data governance is not just a technical problem — it's organisational. Key practices:
1. **Data owners** — assign a person responsible for each dataset.
2. **Data stewardship** — define data quality standards and SLAs.
3. **Automated checks** — run quality checks as part of every data pipeline.
4. **Access reviews** — quarterly review of who has access to what data.
5. **Documentation** — maintain a data catalogue with descriptions, lineage, and ownership.

At a healthcare company, we implemented a "data quality gate" — every table had automated quality checks that ran before data was made available for consumption. Failed checks triggered alerts and blocked downstream pipelines until resolved.

**Follow-up Questions:**
- *How do you handle data lineage in BigQuery?* → Use Data Catalog's built-in lineage tracking. For custom lineage, log all data transformations in a metadata table.
- *Can you encrypt specific columns?* → Not natively. Use application-level encryption or store sensitive data in a separate table with stricter access controls.
- *What about data residency?* → Choose the right region when creating datasets. Data stays in that region. Use regional (not multi-regional) locations for strict residency requirements.

---

## Q24. Incremental Loading Patterns in BigQuery

### Question
Explain different incremental loading patterns in BigQuery. How do you efficiently load only new or changed data? What are the performance and cost implications?

### Answer

**Incremental loading is the art of loading only what has changed**, avoiding full table scans and reducing costs.

### 1. Append-Only (Simplest)
```sql
-- Load only new records (based on timestamp)
INSERT INTO dataset.events (event_id, event_time, user_id, event_type)
SELECT
  event_id,
  event_time,
  user_id,
  event_type
FROM dataset.staging_events
WHERE event_time > (
  SELECT MAX(event_time) FROM dataset.events
);
```

**Best for:** append-only tables (events, logs, transactions).

### 2. Upsert (Merge New and Updated)
```sql
-- Merge new and updated records
MERGE dataset.products t
USING dataset.staging_products s
ON t.product_id = s.product_id
WHEN MATCHED AND t.updated_at < s.updated_at THEN
  UPDATE SET
    t.name = s.name,
    t.price = s.price,
    t.updated_at = s.updated_at
WHEN NOT MATCHED THEN
  INSERT (product_id, name, price, created_at, updated_at)
  VALUES (s.product_id, s.name, s.price, s.created_at, s.updated_at);
```

**Best for:** tables where records can be updated.

### 3. Hash-Based Change Detection
```sql
-- Detect changes using a hash of all columns
MERGE dataset.customers t
USING (
  SELECT
    customer_id,
    *,
    FARM_FINGERPRINT(TO_JSON_STRING(AS_VALUE(t))) AS row_hash
  FROM dataset.staging_customers
) s
ON t.customer_id = s.customer_id
WHEN MATCHED AND t.row_hash != s.row_hash THEN
  UPDATE SET
    t.name = s.name,
    t.email = s.email,
    t.row_hash = s.row_hash
WHEN NOT MATCHED THEN
  INSERT (customer_id, name, email, row_hash)
  VALUES (s.customer_id, s.name, s.email, s.row_hash);
```

**Best for:** detecting any change in any column.

### 4. CDC with Change Streams
```sql
-- Enable change streams on source table
CREATE CHANGE STREAM dataset.orders_changes
ON dataset.orders
INCLUDE AS OF TIME TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 24 HOUR);

-- Read changes in Airflow/Dataflow
SELECT
  change_type,  -- INSERT, UPDATE, DELETE
  commit_timestamp,
  old_row,
  new_row
FROM TABLE(CHANGES dataset.orders_changes,
  SYSTEM TIME BETWEEN @start_time AND @end_time);
```

**Best for:** real-time or near-real-time incremental loading.

### 5. Incremental Aggregations with Materialised Views
```sql
-- Materialised view automatically updates incrementally
CREATE MATERIALIZED VIEW dataset.daily_sales_summary
OPTIONS (enable_refresh = TRUE, refresh_interval_minutes = 30)
AS
SELECT
  DATE(order_date) AS sale_date,
  product_category,
  COUNT(*) AS order_count,
  SUM(amount) AS total_revenue,
  AVG(amount) AS avg_order_value
FROM dataset.orders
GROUP BY DATE(order_date), product_category;
```

**Best for:** dashboards and reports that need fresh aggregations.

**Performance Comparison:**

| Pattern | Scan Size | Cost | Freshness | Complexity |
|---|---|---|---|---|
| Append-Only | New data only | Lowest | Near real-time | Simple |
| Upsert (MERGE) | Source + target | Low | Batch interval | Moderate |
| Hash-Based | Source + target | Low | Batch interval | Complex |
| Change Streams | Only changed rows | Moderate | Near real-time | Moderate |
| Materialised Views | Incremental refresh | Moderate | Refresh interval | Simple |

**Real Example — Daily Incremental Pipeline:**
```sql
-- Airflow DAG runs daily at 6 AM

-- Step 1: Load new orders from source
INSERT INTO dataset.orders (order_id, order_date, customer_id, amount, status)
SELECT
  order_id,
  order_date,
  customer_id,
  amount,
  status
FROM dataset.staging_orders
WHERE load_date = CURRENT_DATE();

-- Step 2: Upsert updated orders
MERGE dataset.orders t
USING dataset.staging_orders s
ON t.order_id = s.order_id
WHEN MATCHED AND s.status != t.status THEN
  UPDATE SET t.status = s.status, t.updated_at = CURRENT_TIMESTAMP()
WHEN NOT MATCHED AND s.load_date = CURRENT_DATE() THEN
  INSERT (order_id, order_date, customer_id, amount, status)
  VALUES (s.order_id, s.order_date, s.customer_id, s.amount, s.status);

-- Step 3: Materialised views refresh automatically
-- (No action needed — BigQuery handles incremental refresh)
```

**Principal-level insight:**
Incremental loading is the single most impactful cost optimisation in BigQuery. At a company processing 10B events/month:
- **Full daily reload:** scanned 5 TB/day = $31,250/month.
- **Incremental loading:** scanned 50 GB/day = $312/month.
- **Savings:** 99% reduction ($30,938/month).

Key principle: design your data model for incremental loading from the start. Tables that need frequent full reloads are a design smell.

**Follow-up Questions:**
- *How do you handle late-arriving data in incremental pipelines?* → Use a watermark: only finalise data older than N hours. Late data goes to a staging area and is merged in a separate job.
- *What is the maximum size for a MERGE operation?* → No explicit limit, but large MERGE operations consume many slots and can be slow. Partition your MERGE operations if possible.
- *Can you use Change Streams for cross-project CDC?* → Yes, but both projects need proper IAM permissions. Change Streams are best for same-project or same-organisation CDC.

---

## Q25. Concurrency and Query Management in BigQuery

### Question
How does BigQuery handle concurrent queries? What happens when slot capacity is exhausted? How do you manage query queues and priority at scale?

### Answer

**BigQuery is designed for high concurrency**, but managing it at scale requires understanding slot allocation, query priority, and queuing behaviour.

**How Concurrency Works:**
```
User 1: SELECT ... → Needs 50 slots → Starts immediately
User 2: SELECT ... → Needs 100 slots → Starts immediately
User 3: SELECT ... → Needs 200 slots → Queues (not enough slots)
User 4: INSERT ... → Needs 10 slots → Starts immediately
User 5: SELECT ... → Needs 50 slots → Starts immediately
User 3: ← Starts when User 2 or User 4 finishes
```

**Query Priority and Scheduling:**
| Priority | Slot Usage | Queue Behaviour |
|---|---|---|
| `interactive` | Uses reserved slots first | Queues behind other interactive queries |
| `batch` | Uses leftover slots | Queues behind all interactive queries |
| `service` | Lowest priority | Queues behind everything |

**Setting Query Priority:**
```sql
-- Interactive (default)
SELECT * FROM dataset.large_table;

-- Batch (for ETL, data loading)
SELECT * FROM dataset.large_table
OPTIONS (priority = 'batch');

-- Service (for system operations)
SELECT * FROM dataset.large_table
OPTIONS (priority = 'service');
```

**Concurrency Limits:**
```sql
-- Set max concurrent queries per reservation
ALTER RESERVATION project.region.reservation_name
SET OPTIONS (concurrency = 50);

-- This limits to 50 simultaneous queries
-- Additional queries queue until slots free up
```

**Query Queuing and Monitoring:**
```sql
-- Find queued queries
SELECT
  job_id,
  user_email,
  creation_time,
  state,  -- PENDING = queued
  total_slot_ms,
  query
FROM `region-us`.INFORMATION_SCHEMA.JOBS
WHERE state = 'PENDING'
ORDER BY creation_time ASC;

-- Find queries that caused queuing (highest slot consumers)
SELECT
  job_id,
  user_email,
  total_slot_ms / 1000 / 3600 AS slot_hours,
  total_bytes_processed / POWER(1024, 3) AS gb_scanned,
  query
FROM `region-us`.INFORMATION_SCHEMA.JOBS
WHERE state = 'DONE'
  AND creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 DAY)
ORDER BY total_slot_ms DESC
LIMIT 20;
```

**Managing Concurrency at Scale:**

**1. Reservation Design:**
```
Organisation with 3 teams:

Reservation 1: Analytics (500 slots, concurrency 30)
  - Interactive queries only
  - High priority, fast response

Reservation 2: Data Engineering (1000 slots, concurrency 50)
  - Batch ETL, data loading
  - Batch priority, runs overnight

Reservation 3: Shared (200 slots, concurrency 20)
  - Fallback for all teams
  - Prevents slot starvation
```

**2. Query Scheduling:**
```
Time-based scheduling:
- 6 AM – 6 PM: Interactive queries (analytics team)
- 6 PM – 6 AM: Batch ETL (data engineering team)
- All day: Shared reservation (emergency queries)
```

**3. Query Size Limits:**
```sql
-- Prevent runaway queries
SELECT * FROM dataset.large_table
OPTIONS (
  priority = 'batch',
  maximum_bytes_billed = 1000000000  -- 1 GB limit
);
```

**Real Example — Query Contention Resolution:**
```
Problem: 200 analysts, 500 slots, peak hour sees 300 concurrent queries

Symptoms:
- Dashboard load times: 30–60 seconds (target: <5 seconds)
- Query queue time: 20–40 seconds
- Slot utilisation: 100% during peak hours

Solution:
1. Increased reserved slots from 500 to 1000 (1-year commitment)
2. Set concurrency limit to 100 per reservation (prevents slot hoarding)
3. Moved ETL to batch priority, scheduled outside business hours
4. Created 15 materialised views for top dashboard queries
5. Enabled 50 GB BI Engine cache
6. Set maximum_bytes_billed on all ad-hoc queries

Result:
- Dashboard load times: 2–3 seconds
- Query queue time: <5 seconds
- Slot utilisation: 60–70% (healthy level)
```

**Principal-level insight:**
Concurrency management is about balancing competing needs. Key principles:
1. **Right-size reservations** — monitor utilisation for 30 days before committing.
2. **Separate workloads** — interactive queries and batch ETL should have different reservations.
3. **Set limits** — concurrency limits and maximum bytes billed prevent runaway queries.
4. **Monitor continuously** — set alerts for high queue times and slot utilisation.
5. **Educate users** — teach analysts to write efficient queries and use materialised views.

**Follow-up Questions:**
- *What happens if a query exceeds maximum_bytes_billed?* → The query is cancelled with an error. No charge is incurred.
- *Can you kill a running query?* → Yes, through the BigQuery UI, CLI (`bq --cancel_job`), or API. Useful for runaway queries.
- *How do you handle "slot hoarding" by one team?* → Set concurrency limits per reservation. Use shared reservations as a fallback. Monitor per-project slot usage.

---
## Q26. Performance Troubleshooting in BigQuery — How to Diagnose Slow Queries

### Question
A BigQuery query is running slowly. Walk through your systematic approach to diagnose and fix performance issues. What tools and techniques do you use?

### Answer

**Performance troubleshooting requires a systematic approach.** Here is the framework I use at Principal level:

### Step 1: Understand the Baseline
```sql
-- Check query execution stats
SELECT
  job_id,
  creation_time,
  total_bytes_processed / POWER(1024, 3) AS gb_scanned,
  total_slot_ms / 1000 / 3600 AS slot_hours,
  state,
  error_result.error_reason,
  query
FROM `region-us`.INFORMATION_SCHEMA.JOBS
WHERE query LIKE '%specific_table%'
ORDER BY creation_time DESC
LIMIT 10;
```

**Key metrics to check:**
- **Total bytes scanned** — is the query scanning more data than expected?
- **Slot hours** — is the query using more compute than similar queries?
- **Duration** — wall-clock time vs expected time.
- **Error reason** — was it cancelled or did it hit a limit?

### Step 2: Analyse the Execution Plan
```sql
EXPLAIN OPTIONS (format = 'TEXT')
SELECT
  c.customer_id,
  c.name,
  SUM(o.amount) AS total_spent
FROM dataset.customers c
JOIN dataset.orders o ON c.customer_id = o.customer_id
WHERE o.order_date >= '2024-01-01'
GROUP BY c.customer_id, c.name;
```

**Look for:**
- **Large scan operations** — tables scanned without partition/clustering pruning.
- **Shuffle operations** — data redistribution for joins/aggregations (expensive).
- **Skewed operations** — one worker doing much more work than others.
- **Unexpected cartesian products** — missing join conditions.

### Step 3: Check Table Design
```sql
-- Is the table partitioned?
SELECT
  table_name,
  range_part.column_name AS partition_column,
  list_part.column_name AS list_partition_column,
  hash_part.column_name AS hash_partition_column,
  clustering_columns
FROM `dataset`.INFORMATION_SCHEMA.PARTITIONS_OPTIONS;

-- Check partition sizes
SELECT
  partition_id,
  total_rows,
  total_bytes / POWER(1024, 3) AS gb_size
FROM `dataset`.INFORMATION_SCHEMA.PARTITIONS
WHERE table_name = 'orders'
ORDER BY partition_id;
```

**Common issues:**
- **No partitioning** on time-series data → full table scan every time.
- **No clustering** on frequently filtered columns → cannot prune data.
- **Skewed partitions** — one partition much larger than others.
- **Too many partitions** — small partitions increase metadata overhead.

### Step 4: Query Rewrite
```sql
-- BEFORE (slow): scans full table, joins then filters
SELECT c.*, SUM(o.amount)
FROM customers c
JOIN orders o ON c.id = o.customer_id
WHERE o.date >= '2024-01-01'
GROUP BY c.id, c.name, c.email;

-- AFTER (fast): filter before join, select only needed columns
SELECT
  c.id,
  c.name,
  SUM(o.amount) AS total_spent
FROM customers c
JOIN (
  SELECT customer_id, amount
  FROM orders
  WHERE date >= '2024-01-01'  -- Filter first, reducing data before join
) o ON c.id = o.customer_id
GROUP BY c.id, c.name;
```

### Step 5: Consider Materialised Views
```sql
-- If this query runs frequently, create a materialised view
CREATE MATERIALIZED VIEW dataset.customer_spending_mv
OPTIONS (enable_refresh = TRUE, refresh_interval_minutes = 60)
AS
SELECT
  c.customer_id,
  c.name,
  DATE(o.order_date) AS order_date,
  SUM(o.amount) AS daily_spending
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name, DATE(o.order_date);
```

### Step 6: Check for Resource Contention
```sql
-- Are there other queries competing for slots?
SELECT
  state,
  COUNT(*) AS num_queries,
  SUM(total_slot_ms) / 1000 / 3600 AS total_slot_hours
FROM `region-us`.INFORMATION_SCHEMA.JOBS
WHERE creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 HOUR)
GROUP BY state;
```

**Principal-level insight:**
80% of performance problems are solved by proper partitioning, clustering, and query rewriting. The remaining 20% require deeper investigation:
- **Data skew** — one partition or one value dominates.
- **Join order** — join the smaller table first.
- **Subquery vs CTE** — CTEs are optimised better in most cases.
- **Materialised views** — the ultimate optimisation for repeated queries.

**Follow-up Questions:**
- *What is the most common cause of slow queries?* → Scanning too much data. Fix: partitioning, clustering, and pushing filters early.
- *How do you find the most expensive queries in your project?* → Query `INFORMATION_SCHEMA.JOBS` ordered by `total_slot_ms` descending.
- *When should you consider splitting a large table?* → When partitioning and clustering are not enough. Split by business domain (e.g., separate tables for different product lines).

---

## Q27. Migration Strategies — Moving to BigQuery from Other Platforms

### Question
You need to migrate a data warehouse from Snowflake/Redshift/Oracle to BigQuery. Walk through your migration strategy. What are the key considerations?

### Answer

**BigQuery migration is a multi-phase project.** Here is the framework:

### Phase 1: Assessment and Planning
```
1. Inventory all objects:
   - Tables, views, stored procedures, UDFs
   - Scheduled jobs, data pipelines
   - Access controls, row/column security

2. Map data types:
   - VARCHAR → STRING
   - INT → INT64
   - FLOAT → FLOAT64
   - DECIMAL(p,s) → NUMERIC or BIGNUMERIC
   - DATETIME → TIMESTAMP or DATETIME
   - BOOLEAN → BOOL

3. Estimate costs:
   - Storage: size × $0.02/GB/month (active), $0.01/GB/month (long-term)
   - Compute: projected query volume × $6.25/TB (on-demand)
   - Compare with current platform costs
```

### Phase 2: Schema Migration
```sql
-- Snowflake:
CREATE TABLE orders (
  order_id INT,
  customer_id INT,
  order_date DATE,
  amount DECIMAL(10,2)
);

-- BigQuery equivalent:
CREATE TABLE dataset.orders (
  order_id INT64,
  customer_id INT64,
  order_date DATE,
  amount NUMERIC
)
PARTITION BY DATE(order_date)
CLUSTER BY customer_id;
```

**Key differences to handle:**
- **Partitioning** — BigQuery supports only one partition column; Snowflake supports multiple clustering keys.
- **Clustering** — BigQuery supports up to 4 clustering columns; design carefully.
- **Stored procedures** — BigQuery supports JavaScript UDFs and SQL stored procedures; migrate logic accordingly.
- **Sequences** — BigQuery uses `GENERATE_ARRAY()` or `ROW_NUMBER()` instead.

### Phase 3: Data Migration
```
Option A: Batch Migration (one-time)
  Source → Cloud Storage (Parquet) → BigQuery Load Job
  - Fastest for large datasets
  - Use parallel load jobs for multiple tables

Option B: CDC Migration (ongoing)
  Source → Debezium → Kafka → Dataflow → BigQuery
  - Captures changes during migration
  - Minimises downtime

Option C: Native Replication (if available)
  - Snowflake → BigQuery: use third-party tools (Fivetran, Matillion)
  - Redshift → BigQuery: use AWS DMS or custom scripts
```

**Real Example — Staged Migration:**
```
Week 1-2: Schema migration (create all tables, views in BigQuery)
Week 3-4: Historical data migration (batch load all historical data)
Week 5-6: CDC setup (capture changes from source in real-time)
Week 7: Validation (compare row counts, checksums between source and target)
Week 8: Cutover (redirect applications to BigQuery, monitor closely)
Week 9-10: Optimisation (tune queries, add partitioning/clustering, create materialised views)
```

### Phase 4: Validation
```sql
-- Row count comparison
SELECT 'orders' AS table_name, COUNT(*) AS row_count FROM dataset.orders
UNION ALL
SELECT 'customers', COUNT(*) FROM dataset.customers;

-- Checksum comparison
SELECT
  table_name,
  FARM_FINGERPRINT(TO_JSON_STRING(ARRAY_AGG(TO_JSON_STRING(*)))) AS data_hash
FROM (
  SELECT 'orders' AS table_name, * FROM dataset.orders
)
GROUP BY table_name;
```

### Phase 5: Post-Migration Optimisation
1. **Add partitioning** to time-series tables.
2. **Add clustering** to frequently filtered columns.
3. **Create materialised views** for top queries.
4. **Set up reservations** for capacity management.
5. **Configure BI Engine** for dashboard performance.
6. **Implement monitoring** for query performance and costs.

**Principal-level insight:**
Migration is never just about moving data — it's an opportunity to improve. Key strategies:
- **Fix bad data models** during migration (normalise denormalised tables, add proper partitioning).
- **Rewrite inefficient queries** instead of translating them directly.
- **Set up proper governance** from day one (data catalog, access controls, CMEK).
- **Plan for rollback** — keep the source system running for 2–4 weeks after cutover.

**Follow-up Questions:**
- *How do you handle downtime during migration?* → Use CDC to capture changes during migration. Plan the final cutover during a maintenance window. Keep source running for rollback.
- *What about stored procedures and UDFs?* → Migrate to BigQuery SQL stored procedures or JavaScript UDFs. Complex logic may need to be rewritten as Python scripts in Dataflow.
- *How do you validate data integrity at scale?* → Automated scripts comparing row counts, checksums, and sample row comparisons. Run for 2 weeks before final cutover.

---

## Q28. BigQuery vs Data Warehouses — When to Choose BigQuery Over Alternatives

### Question
Compare BigQuery with other data warehouses (Snowflake, Redshift, Databricks). What are the trade-offs? When would you choose BigQuery over alternatives?

### Answer

**Comparison across key dimensions:**

### Architecture
| Aspect | BigQuery | Snowflake | Redshift | Databricks |
|---|---|---|---|---|
| Engine | Columnar (Colossus) | Columnar (Cloud) | Columnar (Postgres-based) | Apache Spark |
| Compute/Storage | Fully separated | Fully separated | Semi-separated (DC2 is full) | Separated (DBFS) |
| Scaling | Automatic | Manual/auto (warehouses) | Manual (cluster resize) | Manual (cluster config) |
| Cloud | GCP only | Multi-cloud | AWS only | Multi-cloud |

### Performance
| Aspect | BigQuery | Snowflake | Redshift | Databricks |
|---|---|---|---|---|
| Query speed | Excellent (auto-parallel) | Excellent (multi-cluster) | Good (depends on cluster) | Good (Spark overhead) |
| Concurrent queries | High (thousands) | High (multiple warehouses) | Moderate (cluster limits) | Moderate (Spark jobs) |
| BI dashboards | Best (BI Engine) | Good (result cache) | Moderate | Moderate |
| Streaming | Good (streaming inserts) | Moderate (continuous data load) | Limited | Good (Structured Streaming) |

### Cost
| Aspect | BigQuery | Snowflake | Redshift | Databricks |
|---|---|---|---|---|
| Pricing model | On-demand or reserved slots | Virtual warehouses (per-second) | Node-based (per-hour) | DBU + cloud compute |
| Cost control | Good (partitioning, caching) | Good (auto-suspend) | Moderate (idle clusters cost money) | Complex (DBU + cloud) |
| Free tier | 1 TB/month | 30-day trial | None | None |

### Ecosystem
| Aspect | BigQuery | Snowflake | Redshift | Databricks |
|---|---|---|---|---|
| ML | BQML (SQL-based) | Snowpark ML | SageMaker integration | MLflow, Delta Lake |
| BI integration | Looker, Tableau, Power BI | Tableau, Power BI, Looker | QuickSight, Tableau | Tableau, Power BI |
| Data ingestion | Native (GCS, Pub/Sub), partnerships | Partner tools (Fivetran) | Native (AWS), partner tools | Native (Kafka, Kafka) |
| Data sharing | Cross-project, data exchange | Secure data sharing | Limited | Delta Sharing |

**When to Choose BigQuery:**
1. **Already on GCP** — native integration with GCP services.
2. **Serverless preference** — no cluster management, automatic scaling.
3. **High concurrency** — thousands of concurrent queries without manual tuning.
4. **BI-heavy workloads** — BI Engine provides unmatched dashboard performance.
5. **Rapid prototyping** — fast to set up, no infrastructure to configure.
6. **Large-scale analytics** — petabyte-scale queries with ease.

**When NOT to Choose BigQuery:**
1. **Multi-cloud strategy** — BigQuery is GCP-only (unless using Omni, which has limitations).
2. **Complex ML pipelines** — Databricks or Vertex AI are better suited.
3. **Low-latency OLTP** — use Cloud SQL or Spanner instead.
4. **Strict cost control with unpredictable usage** — Snowflake's auto-suspend may be more predictable.
5. **Existing AWS investment** — Redshift integrates better with AWS services.

**Real Example — Platform Selection:**
```
Company: Multi-cloud fintech company

Decision matrix:
- AWS: Redshift for AWS-native analytics (integrates with S3, Lambda, Glue)
- GCP: BigQuery for real-time analytics (integrates with Pub/Sub, Dataflow, Looker)
- Azure: Synapse for Azure workloads (integrates with Azure Data Factory, Databricks)
- Lakehouse: Databricks Delta Lake for ML-heavy workloads (cross-cloud)

Result: Each platform serves its cloud ecosystem, with Delta Lake as the unifying layer
for ML and advanced analytics.
```

**Principal-level insight:**
The choice is rarely about which platform is "best" — it's about which platform fits your organisation's:
1. **Cloud strategy** — where is your data? Where are your users?
2. **Team skills** — what does your team already know?
3. **Workload profile** — BI, ML, streaming, batch?
4. **Cost structure** — predictable vs variable, budget constraints.

At a company evaluating platforms, we ran a 3-month proof of concept with BigQuery, Snowflake, and Databricks. Results:
- BigQuery won for BI dashboards (BI Engine, automatic scaling).
- Snowflake won for cost predictability (auto-suspend, per-second billing).
- Databricks won for ML and advanced analytics (Spark, MLflow, Delta Lake).
- Decision: BigQuery for analytics, Databricks for ML, with data synced between them.

**Follow-up Questions:**
- *Can you use BigQuery and Databricks together?* → Yes. Many companies use both: BigQuery for analytics and BI, Databricks for ML and data science. Data is synced via Delta Lake or export/import.
- *How does BigQuery handle petabyte-scale datasets?* → Automatic parallelism, Colossus storage, and Dremel query engine scale seamlessly. No manual tuning needed.
- *What about data sovereignty with BigQuery?* → Choose the right region during dataset creation. Data stays in that region. Regional (not multi-regional) locations provide strict residency control.

---

## Q29. Real-Time Analytics with BigQuery — Architecture for Sub-Second Dashboards

### Question
Design a real-time analytics pipeline using BigQuery. How do you achieve sub-second dashboard latency? What are the architectural trade-offs?

### Answer

**True real-time analytics in BigQuery requires a layered architecture.** Here is the production-grade design:

```
┌─────────────┐     ┌─────────────┐     ┌──────────────┐
│  Data Source │────▶│   Pub/Sub    │────▶│  Dataflow     │
│  (App/DB)    │     │   (Buffer)   │     │  (Processing) │
└─────────────┘     └─────────────┘     └───────┬──────┘
                                                 │
                    ┌──────────────┐             │
                    │  BigQuery     │◀────────────┘
                    │  (Streaming   │
                    │   Inserts)    │
                    └───────┬───────┘
                            │
                    ┌───────┴───────┐
                    │  BI Engine     │  ← Sub-second cache
                    │  (In-Memory)   │
                    └───────┬───────┘
                            │
                    ┌───────┴───────┐
                    │  Dashboard     │  ← <1 second response
                    │  (Looker/etc)  │
                    └───────────────┘
```

**Layer 1: Data Ingestion (Pub/Sub)**
```
- Events published to Pub/Sub topics
- Pub/Sub buffers events, handles backpressure
- Multiple consumers can read from the same topic
- Guarantees at-least-once delivery
```

**Layer 2: Stream Processing (Dataflow)**
```python
# Dataflow pipeline: Pub/Sub → BigQuery
import apache_beam as beam
from apache_beam.options.pipeline_options import PipelineOptions

def run():
    options = PipelineOptions()
    with beam.Pipeline(options=options) as p:
        (p
         | 'ReadFromPubSub' >> beam.io.ReadFromPubSub(
             subscription='projects/myproject/subscriptions/events')
         | 'ParseJSON' >> beam.Map(lambda x: json.loads(x.decode('utf-8')))
         | 'Enrich' >> beam.Map(lambda x: enrich_event(x))
         | 'WriteToBigQuery' >> beam.io.WriteToBigQuery(
             'myproject.dataset.realtime_events',
             schema='event_id:STRING,timestamp:TIMESTAMP,user_id:INTEGER,event_type:STRING',
             method='STREAMING_INSERTS'))
```

**Layer 3: BigQuery Streaming**
```
- Dataflow writes to BigQuery via streaming inserts
- Data available for querying within seconds
- Streaming buffer holds data briefly before committing
- Partitioned tables receive data in the correct partition
```

**Layer 4: BI Engine Caching**
```
- BI Engine caches frequently queried results in memory
- Subsequent identical queries return from cache in <1 second
- Cache invalidated when underlying data changes
- Incremental refresh keeps cache fresh
```

**Layer 5: Dashboard**
```
- Dashboard queries BigQuery (hits BI Engine cache)
- Response time: <1 second for cached queries
- Auto-refresh every 30 seconds for near-real-time feel
- Materialised views pre-compute complex aggregations
```

**Performance Characteristics:**
| Layer | Latency | Throughput | Cost |
|---|---|---|---|
| Pub/Sub | <100 ms | Millions of msg/sec | $0.0003/msg |
| Dataflow | 1–5 sec | Thousands of rows/sec | Compute cost |
| BigQuery Streaming | 5–10 sec | 100K rows/sec per table | $0.01/1K rows |
| BI Engine | <1 sec | Thousands of queries/sec | $0.50/GB-day |

**Real Example — Real-Time Fraud Detection:**
```
Company: Payment processor, 50K transactions/sec

Architecture:
1. Each transaction published to Pub/Sub
2. Dataflow reads Pub/Sub, enriches with customer history (from BigQuery)
3. BigQuery ML model scores fraud probability in real-time
4. High-risk transactions flagged within 5 seconds
5. Dashboard shows real-time fraud metrics (total flagged, by region, by type)

Results:
- End-to-end latency: 5–8 seconds (transaction → flag)
- Dashboard latency: <1 second (from BI Engine cache)
- False positive rate: <1% (ML model continuously retrained)
- Cost: $5K/month (streaming + compute + BI Engine)
```

**Principal-level insight:**
True real-time is expensive. Key optimisation strategies:
1. **Filter early** — only stream data that needs real-time processing.
2. **Batch the rest** — non-critical data loaded via batch (90% cost savings).
3. **Cache aggressively** — BI Engine + materialised views reduce repeated computation.
4. **Right-size streaming** — stream only what's needed for dashboards; batch the rest.
5. **Use change streams** — for change tracking, use BigQuery's native change streams instead of external CDC.

**Follow-up Questions:**
- *Can BigQuery handle true real-time (millisecond latency)?* → No. BigQuery is designed for analytics, not OLTP. For millisecond latency, use Cloud Spanner or Firestore.
- *How do you handle late-arriving events in real-time pipelines?* → Use watermarking in Dataflow. Late events go to a dead-letter topic and are processed in a separate batch job.
- *What is the cost of real-time streaming at scale?* → $0.01 per 1,000 rows. At 1 billion rows/month, that's $10K/month. Consider batch loading for non-critical data.

---

## Q30. BigQuery Best Practices — Summary of Key Production Patterns

### Question
As a Principal Data Engineer, what are the key best practices you enforce in BigQuery? Cover design, performance, cost, security, and governance.

### Answer

**Comprehensive best practices checklist for production BigQuery:**

### 1. Schema Design
```sql
✅ DO: Partition time-series tables by date/timestamp
CREATE TABLE events (
  event_id STRING,
  event_time TIMESTAMP,
  user_id INT64
)
PARTITION BY DATE(event_time);

✅ DO: Cluster frequently filtered columns
CREATE TABLE orders (
  order_id INT64,
  customer_id INT64,
  order_date DATE,
  amount NUMERIC
)
PARTITION BY order_date
CLUSTER BY customer_id, product_category;

❌ DON'T: Partition small tables (<100 MB) — overhead outweighs benefits
❌ DON'T: Use more than 4 clustering columns — diminishing returns
```

### 2. Query Writing
```sql
✅ DO: Select only needed columns
SELECT customer_id, name FROM customers;

✅ DO: Filter before joining
SELECT c.*, SUM(o.amount)
FROM customers c
JOIN (SELECT customer_id, amount FROM orders WHERE date >= '2024-01-01') o
  ON c.id = o.customer_id;

✅ DO: Use partition pruning
SELECT * FROM events WHERE DATE(event_time) >= '2024-01-01';

✅ DO: Use table wildcards for multi-table scans
SELECT * FROM `dataset.events_*`
WHERE _TABLE_SUFFIX BETWEEN '20240101' AND '20240131';

❌ DON'T: SELECT * when you don't need all columns
❌ DON'T: Join unfiltered large tables
❌ DON'T: Use subqueries when CTEs work
```

### 3. Cost Management
```sql
✅ DO: Set maximum bytes billed
OPTIONS (maximum_bytes_billed = 1000000000);  -- 1 GB limit

✅ DO: Use query caching
-- Identical queries within 24 hours are cached (free)

✅ DO: Use materialised views for repeated queries
CREATE MATERIALIZED VIEW dataset.top_customers_mv
OPTIONS (enable_refresh = TRUE, refresh_interval_minutes = 60)
AS
SELECT customer_id, SUM(amount) AS total_spent
FROM orders
GROUP BY customer_id;

✅ DO: Right-size reservations based on 30-day usage patterns
```

### 4. Security and Governance
```sql
✅ DO: Use column-level access control
GRANT SELECT(customer_id, name) ON TABLE dataset.customers
  TO 'group:analytics@company.com';

✅ DO: Use row-level security with views
CREATE VIEW dataset.regional_data AS
SELECT * FROM dataset.full_data WHERE region = SESSION_USER();

✅ DO: Enable CMEK for sensitive data
✅ DO: Enable audit logging
✅ DO: Set table expiration for temporary data
OPTIONS (expiration_timestamp = TIMESTAMP_ADD(CURRENT_TIMESTAMP(), INTERVAL 30 DAY));

❌ DON'T: Grant broad access to datasets
❌ DON'T: Store PII without encryption
❌ DON'T: Leave temporary tables without expiration
```

### 5. Performance
```sql
✅ DO: Use EXPLAIN to analyse query plans
EXPLAIN OPTIONS (format = 'TEXT') SELECT ...;

✅ DO: Monitor query performance via INFORMATION_SCHEMA
SELECT job_id, total_slot_ms, total_bytes_processed
FROM `region-us`.INFORMATION_SCHEMA.JOBS;

✅ DO: Use BI Engine for dashboards
✅ DO: Create materialised views for top 20 queries
✅ DO: Use incremental loading (MERGE, INSERT with filters)

❌ DON'T: Run full table scans for ad-hoc queries
❌ DON'T: Ignore query queuing issues
❌ DON'T: Over-partition (too many small partitions)
```

### 6. Data Quality
```sql
✅ DO: Run automated quality checks
WITH checks AS (
  SELECT 'null_ids' AS check_name, COUNTIF(id IS NULL) AS failures FROM dataset.table
)
SELECT * FROM checks WHERE failures > 0;

✅ DO: Use schema validation (NOT NULL constraints)
ALTER TABLE dataset.orders ALTER COLUMN customer_id SET NOT NULL;

✅ DO: Implement data lineage tracking
✅ DO: Document all tables in Data Catalog

❌ DON'T: Trust data without validation
❌ DON'T: Skip data quality checks in CI/CD
```

### 7. Operational Excellence
```
✅ DO: Monitor slot utilisation daily
✅ DO: Set alerts for cost anomalies
✅ DO: Review access controls quarterly
✅ DO: Document data models and pipelines
✅ DO: Test queries in a dev environment before production
✅ DO: Use environment variables for project/dataset names
✅ DO: Implement CI/CD for schema changes
✅ DO: Keep BigQuery versions updated (new features, performance improvements)

❌ DON'T: Run production queries in ad-hoc mode without testing
❌ DON'T: Leave idle reservations running
❌ DON'T: Ignore failed quality checks
```

**Principal-level insight:**
Best practices are not rules — they are guidelines informed by experience. The key is to:
1. **Automate** — quality checks, cost monitoring, access reviews.
2. **Educate** — train analysts on efficient query writing.
3. **Measure** — track performance, cost, and quality metrics continuously.
4. **Iterate** — review and improve practices regularly as the platform evolves.

At a company with 500+ BigQuery users, we established a "BigQuery Centre of Excellence" — a cross-functional team responsible for:
- Defining and enforcing best practices.
- Providing training and support.
- Monitoring platform health and performance.
- Driving cost optimisation initiatives.
- Evaluating new features and capabilities.

This approach reduced query costs by 60%, improved dashboard performance by 80%, and eliminated data quality incidents.

**Follow-up Questions:**
- *How do you enforce best practices across many teams?* → Automation + education. Use Airflow/Dagster for automated quality checks. Run regular training sessions. Create a self-service portal with best practice guides.
- *What is the most impactful single optimisation?* → Partitioning time-series data. It reduces scan size by 90–99% for date-filtered queries, saving massive costs.
- *How do you handle platform governance at scale?* → Centre of Excellence model, automated checks, regular audits, and a strong culture of data quality and cost awareness.

---

*End of Theory Questions (30 total). See [02-Practical-Questions.md](./02-Practical-Questions.md) for 30 hands-on SQL/practical questions.*
