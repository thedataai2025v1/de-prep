---

## Q1. Redshift Architecture — MPP, Leader Node, Compute Nodes

### Answer

Amazon Redshift is a **Massively Parallel Processing (MPP)** data warehouse. Understanding its architecture is foundational to everything else.

**Core Components:**
```
                    ┌─────────────────────────────────┐
                    │          Leader Node            │
                    │  ── Parse, Plan, Coordinate ──  │
                    │  ── Single-threaded planner     │
                    │  ── Metadata / system tables    │
                    └──────┬──────┬──────┬──────┬─────┘
                           │      │      │      │
                    ┌──────┴──┐ ┌─┴────┐ ┌┴────┐ ┌┴────┐
                    │ Node 1  │ │Node 2│ │Node 3│ │Node N│
                    │ (MPP)   │ │(MPP) │ │(MPP)│ │(MPP)│
                    │ Slices: │ │Slices│ │Slices│ │Slices│
                    │ C1 C2   │ │C1 C2 │ │C1 C2 │ │C1 C2 │
                    └─────────┘ └──────┘ └──────┘ └──────┘
```

**Leader Node Responsibilities:**
1. **Query Parsing:** Accept SQL from clients, parse into an abstract syntax tree.
2. **Query Planning:** Generate the query execution plan (determine steps, operators, slices).
3. **Task Distribution:** Distribute work to compute nodes.
4. **Result Aggregation:** Collect partial results from compute nodes and return final results.
5. **Metadata Storage:** Hold `pg_catalog` system tables and query statistics.

**Key Limitation:** The leader node is **single-threaded** for query planning. Complex queries with many subqueries or large plans can bottleneck at the planner. This is why Principal-level engineers optimize query complexity, not just data layout.

**Compute Node Responsibilities:**
1. **Data Storage:** Each node stores a portion of the data.
2. **Parallel Execution:** Each node processes its slice of the query independently.
3. **Local Aggregation:** Perform partial aggregations before sending results back.
4. **Inter-Node Communication:** Exchange data between nodes for joins, redistributions, and shuffles.

**Data Distribution Across Nodes:**
- Redshift distributes table data across compute nodes using distribution styles (KEY, ALL, EVEN).
- Each node processes data that resides locally, minimizing network transfer.
- The efficiency of data distribution directly determines query performance.

**Scaling:**
- **Vertical:** Add more nodes (more slices = more parallelism).
- **Horizontal:** Not directly supported (requires resharding, which is expensive). Use RA3 storage for storage scaling without compute changes.

**Production Insight:** At scale (TB+), the leader node can become a bottleneck for complex query plans. Solutions include:
- Breaking complex queries into simpler steps (materialized views, staging tables).
- Avoiding deeply nested subqueries and complex CTEs.
- Using Workload Management (WLM) to control concurrent query load on the leader.
- For extreme concurrency, consider concurrency scaling or serverless.

### Follow-Up Q&A

**Q: What happens if the leader node fails?**
**A:** The cluster becomes unavailable for new queries. Redshift does not have a hot standby leader. You must failover to a new cluster (use cross-cluster replication or snapshots for DR). Redshift Super addresses this with managed scaling.

**Q: How does data get distributed across nodes?**
**A:** Based on the distribution style (KEY, ALL, or EVEN). KEY distributes by hash of the distkey column; EVEN round-robins rows; ALL replicates every row to every node.

**Q: Can the leader node process query data?**
**A:** No. The leader does not store table data (except system tables). All user data lives on compute nodes.

**Q: Why is the leader node single-threaded a problem?**
**A:** Complex query plans (100+ operators) require significant CPU time to generate. Under heavy concurrency, the leader becomes the bottleneck before compute nodes are saturated.

**Q: How many nodes can a Redshift cluster have?**
**A:** Provisioned: up to 128 nodes for RA3 (512 for DC2). Super: auto-scales up to 10,000 RPU.

---

## Q2. Storage — DC2 vs RA3 vs Super Nodes

### Answer

Redshift has evolved through three storage architectures, each with different trade-offs.

**DC2 (Dense Compute 2) — Legacy Storage:**
```
DC2 Node:
┌─────────────────────────────────┐
│  Local NVMe SSD (Storage)       │  ← Data stored on disk
│  ┌─────────┐  ┌──────────────┐  │
│  │ 1TB/2TB │  │ 16 vCPUs     │  │
│  │ Storage │  │ (Compute)    │  │
│  └─────────┘  └──────────────┘  │
└─────────────────────────────────┘
```
- **Storage:** Local NVMe SSD attached to each node.
- **Data lives on the compute node:** If a node fails, data on it is lost until recovered from backup.
- **Capacity:** Limited by node count × local disk size.
- **Scaling:** To get more storage, you need more compute nodes (costly).
- **Performance:** Fast local I/O, but storage is coupled to compute.

**RA3 (Rapid Analytics 3) — Decoupled Storage (Current Standard):**
```
RA3 Node:
┌─────────────────────────────────┐
│  NVMe Cache (Read Buffer)       │  ← Hot data cached locally
│  ┌─────────┐  ┌──────────────┐  │
│  │ 80GB    │  │ 8 vCPUs      │  │
│  │ Cache   │  │ (Compute)    │  │
│  └─────────┘  └──────────────┘  │
└──────┬────────────┬─────────────┘
       │            │
       │   S3 (Storage)              │  ← All data persisted in S3
       └────────────┴────────────────┘
```
- **Storage:** Data stored in S3 (Super storage layer), cached locally in NVMe.
- **Decoupled:** Storage scales independently from compute.
- **80GB NVMe cache per node:** Hot data is cached; cold data is fetched from S3.
- **Storage pricing:** $0.03/GB/month (significantly cheaper than DC2's bundled compute+storage).
- **Cache management:** Automatic — Redshift decides what to cache based on access patterns.

**Redshift Super (Serverless Storage):**
```
Super Architecture:
┌─────────────────────────────────┐
│  Ephemeral Compute (RPU-based)  │
│  ┌─────────┐  ┌──────────────┐  │
│  │ Cache   │  │ Scalable     │  │
│  │         │  │ CPU/Memory   │  │
│  └─────────┘  └──────────────┘  │
└──────┬────────────┬─────────────┘
       │            │
       │   S3 (Super Storage)          │  ← All data in S3
       └────────────┴──────────────────┘
```
- **Storage:** S3-based, same as RA3.
- **Compute:** Elastic (20–10,000 RPU), auto-scaled.
- **No persistent nodes:** Compute is ephemeral; scaling happens continuously.

**Comparison:**

| Feature | DC2 | RA3 | Super |
|---------|-----|-----|-------|
| Storage | Local NVMe | S3 + NVMe cache | S3 + cache |
| Compute/Storage | Coupled | Decoupled | Decoupled + elastic |
| Min nodes | 2 | 2 | N/A (RPU-based) |
| Max scale | 128–512 nodes | 128 nodes | 10,000 RPU |
| Storage cost | Bundled | $0.03/GB/month | Per TB processed |
| Scaling speed | Hours (reshard) | Minutes (add nodes) | Seconds (auto) |
| Use case | Legacy | Production DW | Variable workloads |

**Production Insight:** RA3 is the standard choice for production. The decoupled storage model means you can:
- Scale compute up/down for ETL bursts without moving data.
- Keep large historical datasets cheaply in S3.
- Use concurrency scaling for ad-hoc spikes without provisioning extra nodes.
- Migrate to serverless for non-production workloads to save costs.

### Follow-Up Q&A

**Q: When would you still use DC2?**
**A:** Rarely in new deployments. Only if you have legacy clusters that are performing well and the migration cost outweighs the benefit. DC2 is still supported but not the default.

**Q: How does the RA3 cache work?**
**A:** Each RA3 node has 80GB of NVMe cache. Frequently accessed data blocks are cached automatically. When you scale down, the cache is preserved on remaining nodes where possible. Cold starts (first query after scale-up) will have slower performance as data loads into cache.

**Q: What is the impact of cache misses on RA3?**
**A:** Cache misses require fetching data from S3. For large tables, initial queries after cache eviction will be slower. Warm-up queries (or scheduled jobs before business hours) can pre-warm the cache.

**Q: Can you choose which data goes into the cache?**
**A:** Not directly. Redshift manages the cache automatically based on access patterns. You can influence it by ensuring hot tables are frequently queried.

**Q: What happens to data if you scale down an RA3 cluster?**
**A:** Data remains in S3. Cache on removed nodes is lost, but the next queries will re-populate the cache on remaining nodes from S3.

---

## Q3. Distribution Styles — KEY, ALL, EVEN

### Answer

Distribution style determines **how table data is spread across compute nodes**. It is the single most important design decision for query performance.

**KEY Distribution (`DISTSTYLE KEY`):**
```sql
CREATE TABLE orders (
    order_id BIGINT,
    user_id INTEGER DISTKEY,
    amount DECIMAL(10,2),
    order_date DATE
) DISTSTYLE KEY;
```
- Data is distributed based on the **hash of the distkey column**.
- Rows with the same distkey value go to the same node.
- **Best for:** Joining large fact tables on a common key.
- **Use when:** Both tables in a join share the same distkey column.

**ALL Distribution (`DISTSTYLE ALL`):**
```sql
CREATE TABLE dim_date (
    date DATE DISTKEY,
    day_of_week VARCHAR(10),
    is_weekend BOOLEAN
) DISTSTYLE ALL;
```
- Every row is **replicated to every node**.
- **Best for:** Small dimension tables (< 15–20 million rows).
- **Use when:** Joining a small dimension with a large fact table.
- **Eliminates data redistribution** for joins.

**EVEN Distribution (`DISTSTYLE EVEN`):**
```sql
CREATE TABLE events (
    event_id BIGINT,
    event_type VARCHAR(50),
    event_timestamp TIMESTAMP
) DISTSTYLE EVEN;
```
- Rows are **round-robin distributed** across nodes.
- **Default** if no distribution style is specified.
- **Best for:** Tables that are rarely joined, or where you cannot predict join patterns.
- **Risk:** Can cause `DS_DIST_ALL` (all-to-all redistribution) during joins.

**How Distribution Affects Joins:**

| Join Tables | Best Distribution | Why |
|---|---|---|
| Large Fact + Large Fact | KEY on join column | Co-locate matching rows on same node |
| Large Fact + Small Dimension | EVEN + ALL | Broadcast dimension to all nodes |
| Large Fact + Large Dimension | KEY on join column | Co-locate matching rows |
| Multiple facts joined on different keys | EVEN (compromise) | No single key works for all joins |

**Data Skew — The Silent Killer:**
```sql
-- Check for skew
SELECT dist_key, COUNT(*) as row_count
FROM large_fact
GROUP BY dist_key
ORDER BY row_count DESC
LIMIT 10;

-- If top value has 10x more rows than average, you have skew
```

**Impact of Skew:**
- One node holds disproportionately more data.
- That node becomes a bottleneck (the query is as slow as the slowest slice).
- Other nodes finish early and wait (resource waste).

**Fixing Skew:**
1. Choose a different distkey with higher cardinality.
2. Use a composite approach: hash of multiple columns.
3. For extreme skew, consider partitioning the table (date-based tables).
4. Use `DISTSTYLE EVEN` as a compromise if no good key exists.

**Production Insight:** At a Principal level, distribution strategy is not per-table but per-query-pattern:
1. Identify the top 20% of queries that consume 80% of resources.
2. Design distribution around those join patterns.
3. Use `SVV_TABLE_INFO` and `STV_TBL_PERF` to measure actual skew.
4. Monitor skew ratio: `max_slice_size / avg_slice_size`. A ratio > 1.5 indicates problematic skew.
5. Re-evaluate distribution quarterly as data patterns evolve.

### Follow-Up Q&A

**Q: What is the maximum size for a DISTSTYLE ALL table?**
**A:** Rule of thumb: 15–20 million rows, or < 10% of available memory per node. Monitor `SVV_DISKUSAGE` to verify. When in doubt, use KEY distribution.

**Q: Can you change the distribution style of an existing table?**
**A:** Yes, using `ALTER TABLE ... DISTSTYLE KEY DISTKEY (column)` or `DISTSTYLE ALL/EVEN`. This triggers a full table redistribution (expensive for large tables).

**Q: What happens if you don't specify a distribution style?**
**A:** Default is `DISTSTYLE EVEN`, which round-robins rows.

**Q: How do you detect skew after the fact?**
**A:** Query `STV_BLOCKLIST` and `STV_SLICE` to compare block counts across slices. Large differences indicate skew.

**Q: Can you have different distribution styles on tables joined together?**
**A:** Yes, but Redshift will need to redistribute data. KEY+KEY (same key) is optimal; everything else involves some redistribution.

---

## Q4. Sort Keys — Compound vs Interleaved

### Answer

Sort keys determine the **physical order** of data on disk. They are critical for query performance through zone map elimination.

**Compound Sort Key (Recommended in 95% of cases):**
```sql
CREATE TABLE events (
    event_id BIGINT,
    event_date DATE,
    user_id INTEGER,
    event_type VARCHAR(50)
)
DISTSTYLE EVEN
SORTKEY (event_date, user_id);
```
- Sorts by the **first column first**, then by the second, etc. (lexicographic order).
- **Best for:** Queries that filter on the first column (or first + second).
- **Zone Map:** Enables efficient block elimination for range queries on the first column.

**Interleaved Sort Key:**
```sql
CREATE TABLE events (
    event_id BIGINT,
    event_date DATE,
    user_id INTEGER,
    event_type VARCHAR(50)
)
DISTSTYLE EVEN
SORTKEY INTERLEAVED (event_date, user_id);
```
- Sorts by **each column independently** (maintains separate sorted order for each).
- **Best for:** When queries filter on different columns unpredictably.
- **Drawback:** Slower writes (more reorganization needed), and zone maps are less effective.
- **Rarely used** in production — compound is almost always better.

**How Zone Maps Work:**
```
Block 1: event_date [2024-01-01, 2024-01-05]  (min, max stored in zone map)
Block 2: event_date [2024-01-06, 2024-01-10]
Block 3: event_date [2024-01-11, 2024-01-15]

Query: WHERE event_date = '2024-01-08'
→ Zone map eliminates Block 1 and Block 3
→ Only Block 2 is scanned
```

**Zone Map Effectiveness:**
- Works on the **first column** of compound sort key (primary benefit).
- Works on subsequent columns only when the preceding columns have equality predicates.
- `WHERE event_date = '2024-01-08' AND user_id = 123` → both columns benefit.
- `WHERE user_id = 123` → only user_id benefits (if event_date is not filtered).

**VACUUM and Sort Order:**
- VACUUM reclaims space AND **re-sorts** data to maintain sort order.
- Without VACUUM, the sort order degrades as data is inserted (new rows go at the end).
- Sort order degradation → zone maps become less effective → more blocks scanned → slower queries.

**Compound Sort Key — Best Practices:**
1. **First column:** The most commonly filtered column (usually a date).
2. **Second column:** The second most common filter (e.g., user_id, category_id).
3. **Up to 4 columns:** Redshift supports more, but benefits diminish sharply after 4.
4. **Order matters:** Most selective / most frequently filtered first.

**Interleaved Sort Key — When to Use:**
- You genuinely need efficient filtering on multiple independent columns.
- The table is large enough that the write overhead is acceptable.
- You have diverse query patterns with no dominant access pattern.
- **In practice:** Rarely needed. Compound sort key with the top 2–3 filter columns is sufficient for most cases.

**Production Insight:** For time-series data (the most common Redshift workload):
```sql
-- Optimal pattern for event/fact tables
SORTKEY (event_date, event_type)

-- This optimizes:
-- 1. Date range filters (most common)
-- 2. Date + type filters (second most common)
-- 3. Type-only filters (works but scans more blocks)
```

### Follow-Up Q&A

**Q: What is the maximum number of sort key columns?**
**A:** Up to 4 for compound (recommended max). Interleaved supports more but with diminishing returns.

**Q: How does VACUUM relate to sort keys?**
**A:** VACUUM re-sorts data to maintain the physical sort order. Without regular VACUUM, new data accumulates at the end, degrading zone map effectiveness.

**Q: Can you change sort keys on an existing table?**
**A:** Not directly. You must recreate the table (CTAS) and reload the data.

**Q: Does ANALYZE affect sort keys?**
**A:** No. ANALYZE updates statistics for the query planner. VACUUM maintains physical sort order. They are independent operations.

**Q: What is "sort ratio" and why does it matter?**
**A:** The percentage of rows in sorted order. Below 10%, zone maps are significantly degraded. Monitor via `STV_TBL_PERF.sort_key_skew`.

---

## Q5. VACUUM — How It Works and When to Run

### Answer

VACUUM is one of the most misunderstood Redshift operations. It serves two purposes: **reclaiming deleted space** and **re-sorting data**.

**What VACUUM Does:**
1. **Reclaim Space:** Removes dead rows (from DELETE and UPDATE operations).
2. **Re-sort Data:** Restores the physical sort order of the table.
3. **Compact Blocks:** Consolidates partial blocks into full blocks for better I/O.
4. **Update Metadata:** Updates statistics about block locations and sizes.

**Why Sort Order Degrades:**
```
Initial load: [sorted rows by date...]
After INSERT: [sorted rows... | new rows at end]
After DELETE: [sorted rows... | dead rows | new rows]
→ Zone maps become inaccurate
→ More blocks scanned per query
→ Performance degrades
```

**VACUUM Modes:**

| Mode | What It Does | When to Use |
|---|---|---|
| `VACUUM` | Reclaims space, re-sorts | General maintenance |
| `VACUUM FULL` | Rebuilds the entire table from scratch | Severe sort degradation (> 90% unsorted) |
| `VACUUM REINDEX` | Reclaims space only, no re-sort | Quick cleanup after large deletes |
| `VACUUM SORTONLY` | Re-sorts only, no space reclamation | When sort order is degraded but no deletes |

**When VACUUM Is Needed:**
- **After DELETE operations:** Dead rows occupy space and degrade performance.
- **After UPDATE operations:** UPDATE is implemented as DELETE + INSERT in Redshift.
- **After large INSERT operations:** New data is appended at the end (out of sort order).
- **When sort ratio drops below 10%:** Zone maps become ineffective.

**When VACUUM Is NOT Needed:**
- **Append-only tables:** If you only INSERT (no DELETE/UPDATE), VACUUM is only needed for sort order maintenance.
- **Tables with RA3 storage:** The decoupled storage reduces the urgency (but does not eliminate the need).

**Measuring VACUUM Need:**
```sql
-- Check tables that need vacuuming
SELECT
    schemaname,
    tablename,
    max_memoized_time,
    sort_key_skew,
    empty_percent,
    unsorted_percent
FROM svv_table_info
WHERE unsorted_percent > 10 OR empty_percent > 10
ORDER BY unsorted_percent DESC;
```

**Automatic VACUUM (Deep Compression / RA3):**
- Redshift now has **automatic VACUUM** enabled by default for RA3 nodes.
- Runs during idle periods when sort ratio falls below a threshold.
- **Still monitor it:** Automatic VACUUM may not run frequently enough for high-churn tables.

**Production VACUUM Strategy:**
```sql
-- For high-churn tables (CDC, streaming): VACUUM every 6-12 hours
-- For moderate-churn tables (daily loads): VACUUM once per day
-- For append-only tables (archive): VACUUM weekly or when sort ratio < 5%

-- Best practice: schedule VACUUM during off-peak hours
-- Use AUTOMATIC to let Redshift decide timing

VACUUM FULL table_name;  -- Only when sort ratio < 10%
VACUUM table_name;       -- Regular maintenance
```

**VACUUM FULL vs Regular VACUUM:**
- **Regular VACUUM:** Moves live rows, reclaims space. Fast for moderate churn.
- **VACUUM FULL:** Reads every block, writes new blocks in sorted order. Slow but thorough. Use only when sort ratio is critically low.

**Impact on Performance:**
- VACUUM is **I/O intensive** and locks the table (read-only lock during VACUUM, write lock during VACUUM FULL).
- Schedule during low-activity periods.
- Run on one table at a time (not the whole database at once).

**Production Insight:** At enterprise scale:
1. Use EventBridge + Lambda to schedule VACUUM based on `unsorted_percent` thresholds.
2. Run `VACUUM` (not FULL) daily for high-churn tables.
3. Monitor `svv_table_info.unsorted_percent` continuously.
4. For CDC/Streaming tables with high churn, consider partitioning (date-based tables) to avoid VACUUM on the entire table.
5. The automatic VACUUM feature handles most cases, but monitor it — don't set it and forget it.

### Follow-Up Q&A

**Q: Does COPY require VACUUM afterward?**
**A:** Not immediately. COPY loads data at the end of the table. VACUUM will re-sort during its next run. For new data, ANALYZE is more important than VACUUM right after COPY.

**Q: Can VACUUM run concurrently with queries?**
**A:** Regular VACUUM allows reads but blocks writes. VACUUM FULL blocks both reads and writes. Use `VACUUM REINDEX` for read-only cleanup.

**Q: How long does VACUUM take?**
**A:** Depends on table size and degree of unsorted data. A 100GB table with 30% unsorted data may take 10–30 minutes on a 4-node cluster.

**Q: What is the impact of skipping VACUUM?**
**A:** Degraded query performance (zone maps less effective), wasted storage, and potentially incorrect query plans (outdated statistics).

**Q: Should you VACUUM after every load?**
**A:** No. VACUUM after every load is excessive. Schedule based on churn rate and sort ratio. Automatic VACUUM handles most cases.

---

## Q6. ANALYZE — Statistics and Query Planning

### Answer

ANALYZE collects **column-level statistics** that the query planner uses to choose the optimal execution plan. It is arguably more important than VACUUM for query performance.

**What ANALYZE Collects:**
```
Column: event_date
├── Distinct values: 365
├── Min: 2024-01-01
├── Max: 2024-12-31
├── Null count: 0
├── Top values: 2024-06-15 (50000 rows), 2024-07-01 (45000 rows)...
└── Histogram: data distribution across range
```

**How the Query Planner Uses Statistics:**
1. **Cardinality Estimation:** Predicts how many rows a filter will return.
2. **Join Order Optimization:** Decides the best order to join tables.
3. **Join Algorithm Selection:** Chooses between hash join, merge join, or nested loop.
4. **Distribution Decision:** Determines if data needs to be redistributed.
5. **Parallelism Level:** Decides how many slices to use.

**Example — Impact of Missing Statistics:**
```sql
-- Without ANALYZE, planner assumes uniform distribution
-- If 90% of orders are from 2024, but planner doesn't know:
SELECT * FROM orders WHERE order_date > '2024-06-01';
-- Planner estimates 50% of rows → may choose wrong join order
-- With ANALYZE: planner knows the actual distribution → optimal plan
```

**When to Run ANALYZE:**
- **After every COPY / large INSERT:** New data changes column distributions.
- **After large DELETE / UPDATE operations:** Data distribution changes.
- **After VACUUM:** Statistics should reflect the current data layout.
- **Regularly:** At least once per day for high-churn tables.

**ANALYZE Options:**
```sql
-- Full analyze (all tables):
ANALYZE;

-- Single table:
ANALYZE orders;

-- Analyze specific columns (faster for wide tables):
ANALYZE orders (user_id, order_date);

-- Default (recommended for most cases):
ANALYZE VERBOSE table_name;
```

**Automatic ANALYZE:**
- Enabled by default on Redshift.
- Runs when statistics are stale (detected by row count changes).
- **Limitation:** May not trigger for all tables, especially with complex loading patterns.

**Production ANALYZE Strategy:**
```sql
-- After every load: ANALYZE the loaded tables
-- For CDC tables: ANALYZE after each load cycle
-- For static dimensions: ANALYZE once after load, then infrequently
-- For high-cardinality columns: ANALYZE more frequently

-- Automated approach:
-- 1. Schedule ANALYZE via EventBridge after ETL pipelines complete
-- 2. Use svv_table_info to check when_stats_stale
-- 3. Run ANALYZE on tables where when_stats_stale < current timestamp

SELECT
    schemaname, tablename,
    when_stats_stale,
    CASE
        WHEN when_stats_stale IS NOT NULL THEN 'STALE'
        ELSE 'CURRENT'
    END as stats_status
FROM svv_table_info
ORDER BY when_stats_stale ASC;
```

**ANALYZE vs VACUUM — Key Differences:**

| Aspect | ANALYZE | VACUUM |
|---|---|---|
| Purpose | Update planner statistics | Reclaim space, re-sort |
| When | After data changes (COPY/INSERT/DELETE) | After DELETE/UPDATE or sort degradation |
| Speed | Fast (reads samples) | Slow (rewrites blocks) |
| Locking | Read-only lock | Read lock (regular) or full lock (FULL) |
| Frequency | Every load | Periodic (based on churn) |

**Common Mistake:** Running VACUUM without ANALYZE. VACUUM re-sorts data but does not update statistics. Always run ANALYZE after VACUUM.

**Production Insight:** At scale, the order of operations matters:
1. `COPY` → loads data
2. `VACUUM` → re-sorts and reclaims space
3. `ANALYZE` → updates statistics based on sorted, compacted data

**The golden rule:** Run ANALYZE after every data load. Skip VACUUM if it's append-only data with low churn, but never skip ANALYZE.

### Follow-Up Q&A

**Q: How long does ANALYZE take?**
**A:** Minutes for most tables. It samples data rather than scanning everything. Wide tables with many columns take longer.

**Q: Can ANALYZE run concurrently with queries?**
**A:** Yes, ANALYZE uses a read-only lock and does not block queries.

**Q: What happens if you never run ANALYZE?**
**A:** The planner uses stale statistics, leading to suboptimal query plans. Joins may use wrong algorithms, cardinality estimates will be off, and performance can degrade by 5-10x.

**Q: Does automatic ANALYZE work well?**
**A:** It works for most cases but can miss tables with complex loading patterns. Monitor `when_stats_stale` in `svv_table_info` and run manual ANALYZE for critical tables after each load.

**Q: Should you ANALYZE after small INSERTs (single row)?**
**A:** No. Single-row inserts don't change the overall distribution. ANALYZE after batch loads (thousands of rows or more).

---

## Q7. Query Execution Model — Slices, Steps, and Operators

### Answer

Redshift decomposes every query into a **query plan** consisting of steps, operators, and slices.

**Key Concepts:**

- **Step:** A phase in the query plan (numbered 0, 1, 2…). Steps execute in parallel where possible.
- **Operator:** The basic unit of work within a step (e.g., DS_DIST_ALL, HS_HJ_BK, TS_SEQ_SCAN). Each operator does one type of operation.
- **Slice:** The parallelization unit. One slice per core per node. A `ra3.4xlarge` has 8 cores = 8 slices. A 4-node cluster = 32 slices total.

**Example — DS_DIST_ALL (All-to-All Reship):**
```sql
-- This query triggers DS_DIST_ALL because t2 has no distribution key
-- or uses EVEN distribution while t1 uses KEY distribution
SELECT t1.*, t2.category_name
FROM large_fact t1
JOIN dim_category t2 ON t1.category_id = t2.category_id;
```

**Common Operators:**
- `TS_SEQ_SCAN` – Sequential scan of a table
- `TS_INDEX_SCAN` – Index scan (on interleaved sort key)
- `HS_HJ_BK` – Hash Join (Build Key side – data is held in memory)
- `HS_HJ_PROBE` – Hash Join (Probe side – data is hashed and compared)
- `DS_DIST_ALL` – All-to-all data redistribution (reship every row to every node)
- `DS_BCAST_INNER` – Broadcast inner table to all nodes
- `EX_PARTIAL1_AGG` – Partial aggregation (on each node)
- `EX_FINAL2_AGG` – Final aggregation (on leader node)
- `LO_MARK` – Mark join (for correlated subqueries / EXISTS)

**Production Insight:** In a production cluster, a query plan showing `DS_DIST_ALL` on a large fact table joining to a dimension often means the dimension should use `DISTSTYLE ALL` or share a `DISTKEY` with the fact table.

### Follow-Up Q&A

**Q: How many slices does a ra3.xl-large 4-node cluster have?**
**A:** 4 nodes × 2 cores per node = 8 slices. A 4xlarge has 8 cores = 8 slices per node, so a 4-node cluster would have 32 slices.

**Q: What causes DS_DIST_ALL?**
**A:** When the distribution key of the join doesn't collocate the data on the same node for both tables, Redshift must redistribute all rows to all nodes.

**Q: Can you eliminate DS_DIST_ALL?**
**A:** Yes. Use KEY distribution (both tables share the same distkey), ALL distribution (for small dimension tables), or ensure the join column matches the distkey.

**Q: What does EX_PARTIAL1_AGG vs EX_FINAL2_AGG tell you?**
**A:** `EX_PARTIAL1_AGG` runs in parallel across slices (good for performance). `EX_FINAL2_AGG` runs on the leader node to combine partial results.

**Q: How do you read a query plan to find bottlenecks?**
**A:** Look for operators with the highest elapsed time, check for `DS_DIST_ALL` or `DS_BCAST_INNER` on large tables, and identify scans without filtering (missing zone map predicates).

---

## Q8. Workload Management (WLM) — Query Slots, Queues, Concurrency Scaling

### Answer

WLM determines how queries are scheduled, prioritized, and executed.

**WLM Queue Model:**

```
User Query ──► WLM Queue ──► Query Slot ──► Execute on Compute Nodes
                 (Short/Long/
                  Dev/Ephemeral)
```

**Key Concepts:**

1. **Query Slots:** Each node provides slots (e.g., ra3.xl-large = 2 slots/node, ra3.4xlarge = 8 slots/node). A queue gets a percentage of total slots.
2. **Query Concurrency:** Number of queries that can run simultaneously in a queue. More queries = fewer slots per query.
3. **WLM Queues:**
   - **Short Query Queue (default):** Queries estimated to complete in < 1 min. Gets 20% of slots, runs up to 5 queries concurrently.
   - **Long Query Queue:** Queries > 1 min. Gets 80% of slots, runs 1–3 queries concurrently.
   - **Development Queues (1–5):** Configurable for specific teams.
   - **Ephemeral Queues:** Created via `CREATE WORKLOAD QUEUE` for ad-hoc priority needs.

**Example — Custom WLM Configuration:**
```sql
ALTER WORKLOAD MANAGER
SET QUEUE SHORT QUERY LIMIT = 10 MINUTES,
    GROUPS = (
        SHORT (SLOTS = 30%, CONCURRENCY = 10, MEMORY = 80%),
        LONG (SLOTS = 70%, CONCURRENCY = 5, MEMORY = 80%),
        WORKLOAD QUEUE 'etl_queue' (SLOTS = 40%, CONCURRENCY = 5, MEMORY = 80%,
            WORKLOAD POLICY NAME = 'ETL_Priority'),
        WORKLOAD QUEUE 'ad_hoc_queue' (SLOTS = 20%, CONCURRENCY = 3, MEMORY = 80%)
    );
```

**Concurrency Scaling:**
- Automatically spins up temporary capacity (up to 8x) when WLM queues are backed up.
- Works with RA3 nodes (since compute and storage are separated).
- You only pay for the time the temporary capacity runs (per-second billing).

**Example — Enabling Concurrency Scaling:**
```sql
-- Enable concurrency scaling on a cluster
-- (done via AWS CLI or console)
aws redshift modify-cluster-scaling-properties \
    --cluster-identifier prod-analytics \
    --scaling-configuration '{"ConcurrencyScalingMode":"enabled"}'
```

**Advanced: Workload Identity & Policies:**
```sql
-- Tag queries from Airflow with a specific user/group
-- Then assign them to a specific WLM queue via IAM policies
-- This ensures ETL loads always get priority over ad-hoc queries
```

**Production Insight:** In high-concurrency environments, use a combination of:
- Separate queues for ETL (high priority, dedicated slots) and ad-hoc (lower priority)
- Concurrency scaling for burst capacity
- `PG_SLEEP()` or query throttling for heavy ad-hoc queries

### Follow-Up Q&A

**Q: What happens when all slots are busy?**
**A:** Queries wait in the queue until a slot becomes available. If the queue gets too full, Redshift returns an error (`Maximum number of concurrent queries exceeded`).

**Q: How does concurrency scaling know when to spin up?**
**A:** It monitors WLM queue depth. When queries are waiting longer than a threshold (configurable), it triggers scaling.

**Q: Can you limit a user's resource usage?**
**A:** Yes, via WLM queues and workload policies. You can also use `ALTER USER` to set resource limits.

**Q: What is the difference between WLM queues and concurrency scaling?**
**A:** WLM queues allocate existing cluster slots. Concurrency scaling adds temporary external capacity when all existing slots are busy.

**Q: How do you debug WLM issues?**
**A:** Query `SVL_WLM_QUERY_STATE` and `STL_WLM_QUERY` to see queue wait times, slot allocation, and execution time per query.

---

## Q9. Redshift Spectrum — External Tables, S3 Integration

### Answer

Redshift Spectrum queries data directly from Amazon S3 without loading it into Redshift tables.

**Architecture:**
```
Redshift Cluster (Leader Node) ──► S3 (Data Lake)
                    ▲                    ▲
                    │                    │
            Query Planning         Data Retrieval
            (no compute nodes)     (Spectrum nodes)
```

**Key Points:**
1. Only the **leader node** handles Spectrum queries (compute nodes are not used).
2. Spectrum has its own compute capacity (not the cluster's).
3. Data stays in S3; Redshift maintains only the metadata (table definitions) in the system tables.
4. You can query Parquet, ORC, Avro, JSON, CSV, JSON, Text, and other S3 data formats.

**Example — Creating an External Schema and Table:**
```sql
-- Create external schema pointing to S3
CREATE EXTERNAL SCHEMA spectrum_schema
FROM DATA CATALOG
DATABASE 'my_data_lake_db'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftSpectrumRole'
CREATE EXTERNAL DATABASE IF NOT EXISTS;

-- Create external table on S3
CREATE EXTERNAL TABLE spectrum_schema.events (
    event_id BIGINT,
    user_id BIGINT,
    event_type VARCHAR(50),
    event_timestamp TIMESTAMP,
    event_data VARCHAR(65535)
)
ROW FORMAT DELIMITED FIELDS TERMINATED BY '|'
STORED AS PARQUET
LOCATION 's3://my-data-lake/events/'
TABLE PROPERTIES ('compression'='snappy');
```

**Example — Querying External Tables:**
```sql
-- Simple Spectrum query
SELECT event_type, COUNT(*) as cnt
FROM spectrum_schema.events
WHERE event_timestamp >= '2024-01-01'
GROUP BY event_type;

-- Join Redshift table with Spectrum table
SELECT e.event_type, u.user_name, COUNT(*) as cnt
FROM spectrum_schema.events e
JOIN users u ON e.user_id = u.user_id
WHERE e.event_timestamp >= '2024-01-01'
GROUP BY e.event_type, u.user_name;
```

**Performance Tips:**
1. Use **Parquet** format for best performance and cost (columnar, compressed).
2. **Partition** data in S3 (e.g., `s3://bucket/events/year=2024/month=01/`).
3. Use **ORC** as an alternative (good for very wide tables).
4. **File size:** Aim for 128MB–1GB per Parquet file (too many small files = slow).
5. **Cost:** You pay for data scanned from S3 ($5/TB scanned).

**Limitations:**
- Spectrum queries are slower than queries on native Redshift tables.
- Only the leader node handles queries (bottleneck for many concurrent Spectrum queries).
- No transactions, no DML on external tables.
- No indexes on external tables.

### Follow-Up Q&A

**Q: Can you JOIN a Spectrum table with a native Redshift table?**
**A:** Yes. The join happens across the two storage systems. The data from Spectrum is pulled into the Redshift compute nodes for the join.

**Q: How do you improve Spectrum query performance?**
**A:** Use Parquet/ORC, partition your S3 data, increase file size to 128MB+, and filter early (push down predicates).

**Q: What is the cost model for Spectrum?**
**A:** $5 per TB of data scanned from S3. Plus standard Redshift cluster costs.

**Q: Can you use Spectrum with Hive/Athena?**
**A:** Yes. If both Redshift and Athena point to the same S3 location with compatible schemas, the data is shared. Use AWS Lake Formation for cross-service data sharing.

**Q: When should you use Spectrum vs native tables?**
**A:** Use Spectrum for infrequently accessed, large historical data, or data lake queries. Use native tables for hot data that needs fast queries.

---

## Q10. Compression Encodings — BYTEDICT, LZO, ZSTD, RUNLENGTH

### Answer

Redshift uses column-level compression. Choosing the right encoding affects storage space and query performance.

**Available Encodings:**

| Encoding | Best For | Compression Ratio | CPU Overhead |
|----------|----------|-------------------|--------------|
| RAW | No compression | 0% | None |
| BYTEDICT | Low cardinality (status, type) | High | Low |
| DELTA | Sequential integers, timestamps | High | Low |
| DELTA32K | Large sequential integers | High | Low |
| LZO | Text, mixed data | Medium | Medium |
| ZSTD | General purpose, good all-rounder | High | Medium |
| MOSTASKING | Frequently repeated values | High | Low |
| RUNLENGTH | Repeated values (logs, streaming) | High | Low |
| TEXT255 | Short text strings | Medium | Low |
| TEXT32K | Long text strings | Medium | Low |

**Example — Manual Encoding Selection:**
```sql
CREATE TABLE events (
    event_id BIGINT DISTKEY SORTKEY,
    user_id BIGINT,
    event_type VARCHAR(50) ENCODE BYTEDICT,    -- Low cardinality: HIGH compression
    event_timestamp TIMESTAMP ENCODE DELTA,      -- Sequential timestamps: HIGH compression
    event_data VARCHAR(65535) ENCODE ZSTD,       -- Mixed text: HIGH compression
    ip_address VARCHAR(45) ENCODE LZO,           -- Variable text: MEDIUM compression
    session_id VARCHAR(36) ENCODE LZO
)
DISTSTYLE KEY;
```

**Example — Auto Compression Analysis:**
```sql
-- Let Redshift recommend encodings after loading sample data
CREATE TEMP TABLE temp_events (LIKE events);

COPY temp_events FROM 's3://bucket/events/sample/'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftCopyRole'
COMPUPDATE YES;  -- Analyze and apply best encodings

-- Check recommendations
SELECT * FROM svv_table_info WHERE table_name = 'temp_events';
```

**Production Insight:** In practice, `ZSTD` is a great default for most text columns, `BYTEDICT` for low-cardinality strings, `DELTA` for sequential numbers/timestamps, and `RUNLENGTH` for streaming data with many repeated values. Let Redshift auto-analyze (`COMPUPDATE YES`) on a representative sample, then apply those encodings to the final table.

### Follow-Up Q&A

**Q: Does compression affect query performance?**
**A:** Yes, but usually positively. Compressed data means less I/O from disk to memory. The CPU decompression cost is typically much lower than the I/O savings.

**Q: When should you avoid compression?**
**A:** Rarely. Only for very small columns where the encoding overhead exceeds the data size (e.g., single-byte columns).

**Q: Can you change compression encoding after a table is created?**
**A:** Yes, via `ALTER TABLE ALTER COLUMN ENCODE`, but it requires a `VACUUM` to apply. Or use `ALTER TABLE ... REENCODE` to re-encode existing data.

**Q: What is the difference between LZO and ZSTD?**
**A:** ZSTD provides better compression ratios and faster decompression than LZO. LZO was the original choice; ZSTD is now preferred for most use cases.

**Q: How do you check current compression for a table?**
**A:** Query `STV_BLOCKLIST` or use `ANALYZE COMPRESSION` to see recommendations.

---

## Q11. Data Loading — COPY Command and Best Practices

### Answer

The `COPY` command is the fastest way to load data into Redshift. It loads data in parallel from S3 (or other sources).

**Key Parameters:**

```sql
COPY events
FROM 's3://my-bucket/events/'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftCopyRole'
FORMAT AS PARQUET
MAXERROR 1000        -- Allow up to 1000 bad rows
STATUPDATE ON        -- Update statistics after load
NOAUTOCOMPRESS       -- Don't compress during load (for PARQUET, which is already compressed)
TIMEFORMAT 'auto'    -- Auto-detect timestamp formats
PARALLEL ON          -- Load files in parallel (default)
COMPROWS 512         -- Number of rows to compress at once
```

**Best Practices:**

1. **File Size:** Use 1–15 MB (uncompressed) per file for optimal parallel loading. For Parquet, 64–500 MB per file.
2. **Many Small Files:** If you have thousands of tiny files, consider repartitioning or using S3 Multi-Object Get.
3. **FORMAT:** Always specify the format explicitly (`PARQUET`, `CSV`, `JSON`, `AVRO`).
4. **IAM Role:** Use an IAM role instead of embedded credentials (more secure).
5. **Error Handling:** Use `MAXERROR` to allow a threshold of bad rows. Check `STL_LOAD_errors` for details.
6. **Manifest Files:** Use a manifest file to control exactly which files are loaded.

**Example — Manifest File:**
```json
[
    {"URL": "s3://my-bucket/events/2024/01/file1.parquet"},
    {"URL": "s3://my-bucket/events/2024/01/file2.parquet"},
    {"URL": "s3://my-bucket/events/2024/02/file1.parquet"}
]
```

```sql
COPY events
FROM 's3://my-bucket/manifest-events.json'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftCopyRole'
FORMAT AS PARQUET
MANIFEST;
```

**COPY from Multiple Sources:**
```sql
-- Load from multiple S3 prefixes
COPY events
FROM 's3://my-bucket/events/raw/'
     's3://my-bucket/events/backup/'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftCopyRole'
FORMAT AS PARQUET;
```

**Production Insight:** For high-throughput loads at TB scale, combine:
- Parquet format with Snappy/ZSTD compression
- Parallel loading from many S3 prefixes
- IAM roles with least-privilege access
- Manifest files for precise control
- `STATUPDATE ON` to avoid running ANALYZE separately

### Follow-Up Q&A

**Q: What happens if COPY encounters bad data?**
**A:** Depending on `MAXERROR`, it either aborts the load (if errors exceed the limit) or continues, logging bad rows to `STL_LOAD_errors`.

**Q: Can you load from a local file?**
**A:** No. Redshift loads from S3, DynamoDB, or EMR. For local files, upload to S3 first.

**Q: How do you handle incremental loads?**
**A:** Load new data into a staging table, then use `MERGE` or `INSERT` to apply changes to the main table.

**Q: What is the difference between COPY and INSERT?**
**A:** `COPY` loads data in parallel from S3 (much faster). `INSERT` loads data row by row (slow, suitable for small amounts of data or transformations).

**Q: How do you monitor COPY progress?**
**A:** Query `SVL_LOAD_STATEMENT` and `STL_LOAD_errors`.

---

## Q12. Data Unloading — UNLOAD Command Patterns

### Answer

`UNLOAD` exports data from Redshift to S3 (or to a local system via SSH). It's the complement to `COPY`.

**Basic UNLOAD:**
```sql
UNLOAD ('SELECT * FROM events WHERE event_date >= ''2024-01-01''')
TO 's3://my-bucket/export/events/'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftUnloadRole'
FORMAT AS PARQUET
PARALLEL ON
MAXFILES 100
```

**Common Patterns:**

**Pattern 1: Full Table Export for Backup**
```sql
UNLOAD ('SELECT * FROM events')
TO 's3://my-bucket/backup/events-full/'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftUnloadRole'
FORMAT AS PARQUET
PARALLEL ON
OVERWRITE;
```

**Pattern 2: Partitioned Export for Data Lake Sync**
```sql
-- Export data partitioned by date for lakehouse sync
UNLOAD ('SELECT * FROM events')
TO 's3://my-data-lake/events/'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftUnloadRole'
FORMAT AS PARQUET
PARTITION BY (event_date)
PARALLEL ON
OVERWRITE;
```

**Pattern 3: Export for External Tooling**
```sql
-- Export to CSV for reporting tools
UNLOAD ('SELECT user_id, event_type, COUNT(*) as cnt
         FROM events
         GROUP BY user_id, event_type')
TO 's3://my-bucket/reports/user-events.csv'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftUnloadRole'
FORMAT AS CSV
DELIMITER ','
HEADER
PARALLEL ON;
```

**Pattern 4: Manifest Generation for Downstream Use**
```sql
UNLOAD ('SELECT * FROM curated_metrics')
TO 's3://my-bucket/curated/metrics/'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftUnloadRole'
FORMAT AS PARQUET
PARALLEL ON
MANIFEST;
-- Generates a manifest file listing all exported files
```

**Key Options:**
- `PARALLEL ON` (default): Multiple files in parallel (one per slice).
- `MAXFILES N`: Limit the number of output files.
- `OVERWRITE`: Replace existing files.
- `DECRYPT`: Encrypt data using the specified encryption method.
- `ENCRYPT`: Use SSE-S3, SSE-KMS, or SSE-AWS.

**Production Insight:** For data lakehouse sync, use `UNLOAD ... PARTITION BY (date_column)` to create S3 partitions that work seamlessly with Athena, Spectrum, or Spark.

### Follow-Up Q&A

**Q: Can UNLOAD write to a Redshift table?**
**A:** No. UNLOAD writes to S3 only. Use `CREATE TABLE ... AS` or `INSERT INTO ... SELECT` for table-to-table copies.

**Q: How do you ensure data consistency during export?**
**A:** Use a transaction or a specific snapshot point. For Redshift, run UNLOAD during a maintenance window or use a staging copy of the data.

**Q: What is the difference between UNLOAD and a snapshot?**
**A:** UNLOAD exports data to S3 (persistent, shareable). A snapshot is a Redshift backup (restorable only to Redshift).

**Q: Can you UNLOAD to a different AWS account?**
**A:** Yes, with cross-account S3 permissions (bucket policy + IAM role).

---

## Q13. Schema Design — Star vs Snowflake, Columnar Storage

### Answer

**Columnar Storage:** Redshift stores data column-by-column (not row-by-row). This means:
- Each column is stored in a separate file on disk.
- Queries selecting few columns read less data (I/O savings).
- Aggregations are fast (values in one column are contiguous in memory).

**Star Schema (Recommended for Redshift):**
```
            Fact: events (millions of rows)
           /    |    \
          /     |     \
    dim_user  dim_product  dim_date
```

**Snowflake Schema:**
```
            Fact: events
           /    |    \
          /     |     \
    dim_user  dim_product  dim_date
       |           |
   geo_region   product_category
```

**Star Schema Advantages in Redshift:**
1. **Fewer joins:** Denormalized dimensions reduce join complexity.
2. **Broadcast-friendly:** Small denormalized dimensions can use `DISTSTYLE ALL`.
3. **Faster queries:** Fewer table scans and joins.

**Snowflake Schema Disadvantages in Redshift:**
1. **More joins:** Each level of normalization adds a join.
2. **Storage not saved:** Columnar storage means wide tables don't cost much more.
3. **Complexity:** More tables to manage and maintain.

**Example — Star Schema Design:**
```sql
-- Fact table: large, high-volume
CREATE TABLE events (
    event_id BIGINT DISTKEY,
    user_id INTEGER SORTKEY,
    product_id INTEGER,
    event_date DATE,
    event_type VARCHAR(50) ENCODE BYTEDICT,
    amount DECIMAL(12, 2) ENCODE DELTA,
    event_timestamp TIMESTAMP ENCODE DELTA
)
DISTSTYLE KEY;

-- Dimension table: smaller, denormalized
CREATE TABLE dim_user (
    user_id INTEGER DISTKEY,
    user_name VARCHAR(100),
    email VARCHAR(255),
    country VARCHAR(50) ENCODE BYTEDICT,
    region VARCHAR(50) ENCODE BYTEDICT,
    city VARCHAR(100),
    created_date DATE
)
DISTSTYLE ALL;  -- Small enough to broadcast to all nodes
```

**Production Insight:** At scale, denormalize dimensions aggressively. In Redshift, columnar storage means wide tables are cheap. The query performance benefit of avoiding joins far outweighs any storage cost.

### Follow-Up Q&A

**Q: When would you use a Snowflake schema in Redshift?**
**A:** Rarely. Only if dimensions are very large (millions of rows) and highly normalized for storage savings.

**Q: How wide can a Redshift table be?**
**A:** Up to 1,600 columns. In practice, 100–200 columns is common for denormalized dimensions.

**Q: Should you denormalize fact tables?**
**A:** Generally no. Keep fact tables normalized with foreign keys to dimensions. Denormalize dimensions instead.

**Q: How does columnar storage affect INSERT performance?**
**A:** INSERT is slower in columnar storage (each column must be updated separately). Use COPY for bulk loads.

---

## Q14. Redshift vs Redshift Serverless (Super)

### Answer

**Provisioned (RA3/DC2) vs Serverless (Super):**

| Feature | Provisioned (RA3) | Serverless (Super) |
|---------|-------------------|-------------------|
| Capacity | Fixed nodes | Auto-scaled RPU (Redshift Processing Units) |
| Storage | RA3 = S3-backed, separate | Always S3-backed (Super) |
| Pricing | Per-node-hour + storage | Per RPU-second + storage + data processed |
| Scaling | Manual resize or concurrency scaling | Automatic (20–10,000 RPU) |
| Latency | Predictable | Variable (cold starts) |
| Use Case | Steady workloads, ETL, known patterns | Variable workloads, dev/test, analytics |

**Serverless (Super) Architecture:**
```
User Query ──► Leader Node (small) ──► S3 Storage (Super)
                              ▲
                     Compute (20–10,000 RPU)
                     (elastic, no persistent nodes)
```

**When to Use Serverless:**
1. **Unpredictable workloads:** Spiky query patterns.
2. **Development/Testing:** No need to manage clusters.
3. **Cost optimization for low usage:** Pay only for what you use.
4. **Ad-hoc analytics:** Quick setup, no provisioning time.

**When to Use Provisioned:**
1. **Steady high-volume workloads:** Predictable costs.
2. **Low-latency requirements:** No cold start.
3. **Complex WLM needs:** Fine-grained queue control.
4. **Mission-critical ETL:** Guaranteed capacity.

**Example — Creating a Serverless Workspace:**
```sql
-- Note: Serverless is configured via AWS CLI/Console, not SQL
-- AWS CLI example:
aws redshiftserverless create-workspace \
    --workspace-name analytics-workspace \
    --base-capacity 128 \
    --max-capacity 1000 \
    --backup- retention-period 7 \
    --endpoint-vpc-connections enabled \
    --endpoint-vpc-fallback enabled
```

**Cost Comparison:**
```
Provisioned: 4x ra3.xl-large @ $1.20/hr/node = $4.80/hr
Serverless: 256 RPU @ $0.0005/RPU-second ≈ $1.80/hr (when running)

For 24/7 usage:
  Provisioned: $4.80 × 24 = $115.20/day
  Serverless: $1.80 × 24 = $43.20/day (but only when active)
```

**Production Insight:** Use a hybrid approach: provisioned clusters for ETL and real-time pipelines, serverless for ad-hoc analytics and development. Migrate to serverless for workloads with variable patterns.

### Follow-Up Q&A

**Q: Can you migrate from provisioned to serverless?**
**A:** Yes. Use UNLOAD from provisioned to S3, then COPY into serverless. Or use DMS for migration.

**Q: What is an RPU?**
**A:** Redshift Processing Unit. 1 RPU = 1 GB memory + network throughput + CPU. Minimum 20 RPU, maximum 10,000 RPU.

**Q: Does concurrency scaling work with serverless?**
**A:** No. Serverless scales automatically. Concurrency scaling is for provisioned clusters only.

**Q: What features are not available in serverless?**
**A:** Limited WLM customization, no user-defined functions, limited cross-database sharing.

---

## Q15. Enhanced VPC Routing and Network Architecture

### Answer

**Network Architecture Options:**

```
Option 1: Public Subnet (Not Recommended)
Internet ──► Redshift (Public Subnet) ──► S3 (via Internet Gateway)

Option 2: Private Subnet + VPC Endpoint (Recommended)
VPC ──► Redshift (Private Subnet) ──► S3 VPC Endpoint ──► S3
```

**Enhanced VPC Routing:**
- Forces all data transfers (COPY, UNLOAD, Spectrum) to route through the VPC.
- Required when Redshift and S3 are in different VPCs or when using VPC endpoints.

**Example — Enabling Enhanced VPC Routing:**
```sql
ALTER DATABASE my_redshift_db ENABLE ENHANCED VPC ROUTING;

-- Or for a specific table:
ALTER TABLE events ENABLE ENHANCED VPC ROUTING;
```

**VPC Endpoints for S3:**
```
AWS CLI example:
aws ec2 create-vpc-endpoint \
    --vpc-id vpc-12345 \
    --vpc-endpoint-type Gateway \
    --service-name com.amazonaws.us-east-1.s3 \
    --route-table-ids rtb-12345

-- This ensures S3 traffic stays within the AWS network
```

**Security Group Configuration:**
```
Inbound Rules:
  - PostgreSQL (5439) from Application Subnets (Elastic Load Balancer, Airflow)
  - PostgreSQL (5439) from Analytics Subnets (BI tools, Jupyter)

Outbound Rules:
  - All traffic (for S3 access via VPC endpoint)
```

**Network Architecture Best Practices:**
1. **Private subnets only:** Never expose Redshift to the public internet.
2. **VPC Endpoints:** Use S3 VPC Gateway Endpoints for all S3 traffic.
3. **IAM Roles:** Use IAM roles for S3 access, not embedded credentials.
4. **SSL/TLS:** Enforce SSL connections from all clients.
5. **Enhanced VPC Routing:** Enable when using Spectrum or cross-VPC S3 access.

**Production Insight:** At enterprise scale, use:
- Private subnets in at least 2 AZs
- VPC endpoints for S3 (no internet gateway needed)
- Network ACLs for defense in depth
- IAM roles with least-privilege S3 access
- Enhanced VPC routing for Spectrum queries

### Follow-Up Q&A

**Q: What is the performance impact of Enhanced VPC Routing?**
**A:** Minimal. VPC endpoints are high-throughput, low-latency paths. The traffic stays within the AWS network.

**Q: Can you use Redshift with S3 in a different AWS account?**
**A:** Yes, with cross-account S3 permissions (bucket policy + IAM role). Enhanced VPC routing may be needed.

**Q: How do you restrict Redshift access to specific IPs?**
**A:** Use Security Groups to allow inbound traffic only from specific CIDR ranges or security groups.

**Q: What is the difference between a VPC Endpoint and a VPC Peering?**
**A:** A VPC Endpoint (Gateway) provides direct access to S3 within the VPC. VPC Peering connects two VPCs. For S3 access, VPC Endpoints are simpler and more secure.

---
## Q16. Workload Management: Legacy WLM vs. Enhanced WLM

### Answer

**Legacy WLM (Query Queue Mode):**
```
Queue Configuration:
  Queue 1: 1 slot, 30% memory, priority=2 (ad-hoc/BI)
  Queue 2: 2 slots, 50% memory, priority=1 (ETL/priority)
  Queue 3: 1 slot, 20% memory, priority=5 (background)

User ──► Label/Queue Assignment ──► Fixed Slots ──► Query Execution
```
- Static: fixed number of query queues with fixed slots.
- Memory allocated per slot is static (based on node type).
- Slots are shared resources across all queues.
- No queue concurrency scaling.

**Enhanced WLM (Queue-based, Dynamic):**
```
Queue Configuration:
  Queue 1: min_slots=1, max_slots=4, memory=30%, priority=2, queuing=true
  Queue 2: min_slots=2, max_slots=8, memory=50%, priority=1, queuing=true
  Queue 3: min_slots=0, max_slots=2, memory=20%, priority=5, queuing=true

User ──► Label ──► Queue ──► Dynamic Slots ──► Query Execution
```
- Dynamic: queues can scale from `min_slots` to `max_slots`.
- Memory allocation is dynamic per queue.
- Queuing is smarter — unused slots from other queues can be borrowed.
- Queue concurrency can be set independently.

**Key Differences:**

| Feature | Legacy WLM | Enhanced WLM |
|---------|-----------|--------------|
| Slot allocation | Fixed | Dynamic (min/max) |
| Memory per slot | Fixed by node type | Dynamic |
| Queue scaling | Manual | Automatic within min/max |
| Priority | Queue-level only | Queue + user labels |
| Concurrency control | Slots only | Slots + max_concurrency |
| User labels | No | Yes (pg_user_map) |

**Example — Enhanced WLM Configuration:**
```sql
CREATE USER LABEL analyst FOR alice, bob, charlie;
CREATE USER LABEL etl_engine FOR etl_user, spark_connector;

ALTER DATABASE my_db WLM_QUERY_MODE = FIXED;
ALTER DATABASE my_db WLM_CONFIG = '{
  "version": 1,
  "groups": [
    { "identifier": "etl_queue", "query_concurrency": 10,
      "min_slots": 4, "max_slots": 8, "priority": 1,
      "class": "custom", "user_labels": ["etl_engine"] },
    { "identifier": "ad_hoc_queue", "query_concurrency": 15,
      "min_slots": 2, "max_slots": 6, "priority": 2,
      "class": "custom", "user_labels": ["analyst"] }
  ]
}';
```

**Production Insight:** Enhanced WLM is the clear winner for production. Dynamic slot allocation means ETL queues can burst during loading, then release slots to ad-hoc queries during analysis hours. Use user labels instead of individual user assignments.

### Follow-Up Q&A

**Q: How do you migrate from Legacy to Enhanced WLM?**
**A:** Analyze current queue usage via `STV_WLM_QUERY_STATE` and `SVL_WLM_QUERY_STATE`, then design enhanced queues with appropriate min/max slots. Test thoroughly before switching in production.

**Q: What happens when all slots are busy?**
**A:** Queries queue in priority order. Higher priority (lower number) queues get slots first. Within a queue, FIFO order applies.

**Q: Can you change WLM config without downtime?**
**A:** Yes. `ALTER DATABASE ... WLM_CONFIG` applies immediately. Running queries complete under the old config; new queries use the new config.

**Q: How does concurrency scaling interact with WLM?**
**A:** Concurrency scaling adds a separate, ephemeral cluster for overflow. WLM config applies to both the base and scaled clusters.

---

## Q17. Data Streaming: Kinesis, Kafka, and Real-Time Ingestion

### Answer

**Streaming Ingestion Options:**

```
Option 1: Kinesis Data Streams → Redshift (Streaming Ingestion)
Option 2: Kafka + MSK → Kinesis Connector → Kinesis → Redshift
Option 3: Kafka + MSK → S3 (batch) → COPY → Redshift
Option 4: Kafka → Kinesis Firehose → S3 → EventBridge → Lambda → COPY
```

**Redshift Streaming Ingestion (Native, from Kinesis):**
```sql
CREATE TABLE page_views (
    user_id INTEGER,
    session_id VARCHAR(64),
    page_url VARCHAR(2048),
    event_time TIMESTAMP,
    referrer VARCHAR(512)
)
AUTO REFRESH YES
PARALLEL ON;

-- Configure via AWS CLI or console to connect to the Kinesis stream
-- aws redshift update-cluster-configuration ...
```

**How Streaming Ingestion Works:**
```
Kinesis Shard ──► Redshift (continuous micro-batch)
                 │
                 ├── Records buffered (60-300 seconds)
                 ├── Micro-batch loaded (every 1-5 minutes)
                 ├── Data visible immediately after loading
                 └── No manual COPY needed
```

**Key Parameters:**
| Parameter | Default | Range | Effect |
|-----------|---------|-------|--------|
| `AUTO REFRESH` | YES | YES/NO | Auto-load new data |
| `REFRESH_INTERVAL` | 60 | 60-300 sec | How often to poll Kinesis |
| `PARALLEL` | ON | ON/OFF | Multi-shard parallel loading |

**Performance:** Single shard = ~1,000 records/sec, 1 MB/sec. 10 shards = ~10,000 records/sec. Latency: 1-5 minutes (configurable).

**Production Insight:** At TB scale, streaming ingestion is great for real-time dashboards but expensive for bulk data. Use a hybrid approach: streaming for real-time tables (page views, clicks, sensor data) and batch COPY for historical/analytical tables. Consider Kafka → S3 (hourly batches) → COPY for cost-effective high-throughput loading.

### Follow-Up Q&A

**Q: What is the latency of streaming ingestion?**
**A:** Configurable: 60-300 seconds. Lower values mean more frequent micro-COPY operations, using more cluster resources.

**Q: Can you use streaming ingestion with RA3 nodes?**
**A:** Yes, but heavy streaming can impact other queries on RA3's small compute nodes.

**Q: How do you handle schema changes with streaming?**
**A:** Streaming ingestion does not support automatic schema evolution. You must alter the table schema manually and restart the streaming connection.

**Q: What happens if the Kinesis stream goes down?**
**A:** Redshift continues to poll and eventually fails the micro-COPY. When the stream is back, loading resumes from the last position.

---

## Q18. Materialized Views in Redshift

### Answer

**Materialized Views:** Pre-computed query results stored physically, automatically refreshed.

```
Regular View:                Materialized View:
  ┌─────────┐                  ┌─────────────────┐
  │ Query   │                  │ Stored Results  │
  │ JOIN    │ ──► Result       │ (Materialized)  │
  │ GROUP BY│                  │ Auto-refreshed  │
  └─────────┘                  └─────────────────┘
  (computed each time)        (refreshed on change)
```

**Creating Materialized Views:**
```sql
-- Basic materialized view with automatic refresh
CREATE MATERIALIZED VIEW mv_daily_sales AS
SELECT
    date_trunc('day', event_timestamp) AS sale_date,
    product_category,
    region,
    COUNT(*) AS event_count,
    SUM(amount) AS total_amount,
    AVG(amount) AS avg_amount
FROM events
GROUP BY 1, 2, 3
AUTO REFRESH YES;

-- With INCREMENTAL refresh (for time-based data)
CREATE MATERIALIZED VIEW mv_recent_events AS
SELECT
    event_id, user_id, event_type, event_timestamp
FROM events
WHERE event_timestamp >= GETDATE() - INTERVAL '7 days'
INCREMENTAL YES
BEYOND VALUE TIMESTAMP '2024-01-01'
AUTO REFRESH YES;
```

**Refresh Modes:**
| Mode | Trigger | Use Case |
|------|---------|----------|
| `AUTO REFRESH YES` | Automatic on base table change | Frequently changing data |
| `AUTO REFRESH NO` | Manual `REFRESH MATERIALIZED VIEW` | Static reference data |
| `INCREMENTAL YES` | Auto-refresh specific partitions | Large time-partitioned tables |
| INCREMENTAL YES | Auto-refresh specific partitions | Large time-partitioned tables |

**Key Concepts:**

- **Auto Refresh:** When `AUTO REFRESH YES` is set, the materialized view refreshes automatically after DML operations on base tables. This ensures freshness but adds overhead during bulk loads.
- **Incremental Refresh:** Only refreshes partitions that have changed. Redshift tracks which base table partitions changed and only re-aggregates those slices.
- **BEYOND VALUE:** Defines the "boundary" for incremental refresh — only data beyond this value is considered for incremental refresh. For a 7-day rolling window, set it to 7 days ago so only the new day's data is refreshed.

**Performance Impact:**
```
Full Refresh:
  - Scans entire base table
  - Re-computes all aggregations
  - Can take minutes to hours for large tables
  - Blocks the view from being stale-free

Incremental Refresh:
  - Only scans changed partitions (based on BEYOND VALUE)
  - Re-computes only affected aggregation buckets
  - Typically 10-100x faster than full refresh
  - Near-real-time freshness for time-based data
```

**Storage:** Materialized views consume storage. Each MV is a physical table stored in the same cluster. For RA3, managed storage applies (up to 400x node storage). For DC2, storage is limited to disk on the nodes.

**Query Rewriting:** Redshift can automatically use materialized views even when the query does not reference them explicitly. The query planner checks if the MV's pre-computed results can satisfy the query. This is called **automatic query rewriting** and can provide significant performance improvements without application changes.

**Principal-Level Consideration:** Materialized views are a powerful tool, but they introduce complexity:
1. **Refresh overhead** during ETL: if you load 1TB of data and 10 materialized views are set to `AUTO REFRESH YES`, each refresh happens after every load, multiplying the ETL time. Use `AUTO REFRESH NO` for ETL-heavy tables and manually refresh during maintenance windows.
2. **Storage cost:** each materialized view is a physical copy. 10 MVs on a 100GB base table could consume 500GB of storage.
3. **Query rewriting** is not guaranteed. Complex queries with many filters, window functions, or non-standard aggregations may not benefit.
4. **Monitoring:** track `SVV_MV_SUMMARY` and `STV_MV_STATS` to understand refresh times, staleness, and usage patterns.

### Follow-Up Q&A

**Q: How do you know if a materialized view is being used by queries?**
**A:** Check `SVV_MV_USAGE` which shows whether queries have been rewritten to use the materialized view.

**Q: Can you have materialized views on external tables?**
**A:** No. Materialized views can only be created on base tables in Redshift, not on external tables or S3 data.

**Q: What is the maximum number of materialized views per table?**
**A:** Up to 100 materialized views can reference a single base table.

**Q: Can you drop a base table that a materialized view depends on?**
**A:** No. You must drop the materialized view first, or use `CASCADE` to drop both.

---

## Q19. CTEs vs. Temporary Tables vs. Subqueries

### Answer

**Comparison:**

```
CTE (WITH clause):
  WITH recent_users AS (
    SELECT user_id, name FROM users WHERE created_at > '2024-01-01'
  )
  SELECT * FROM recent_users WHERE active = true;
  → Inline, not materialized, single query only

Temporary Table:
  CREATE TEMP TABLE tmp_users AS
  SELECT user_id, name FROM users WHERE created_at > '2024-01-01';
  → Materialized, session-scoped, reusable across queries

Subquery:
  SELECT * FROM (
    SELECT user_id, name FROM users WHERE created_at > '2024-01-01'
  ) sub WHERE active = true;
  → Inline, not materialized, single query only
```

| Feature | CTE | Temporary Table | Subquery |
|---------|-----|-----------------|----------|
| Materialized | No (inline) | Yes | No (inline) |
| Reusable | Single query | Session scope | Single query |
| Sort/Dist keys | No | Yes | No |
| Performance | Same as subquery | Better for repeated use | Same as CTE |
| Disk usage | None | Temporary storage | None |

**When to Use Each:**

**CTE (WITH):** Use for readability when the subquery is used once. Great for complex queries where breaking them into named parts improves maintainability.

**Temporary Tables:** Use when:
- The intermediate result is used multiple times in different queries
- You need to add sort/distribution keys for join optimization
- The result is large and you want to avoid re-computation
- You're doing multi-step ETL transformations

**Subqueries:** Use for simple one-time filtering or when the query is straightforward enough that readability is not an issue.

**Performance Note:** In Redshift, CTEs and subqueries are functionally equivalent — both are inlined and not materialized. The choice between them is primarily about readability.

**Principal-Level Consideration:** The biggest performance trap is using CTEs for large intermediate results that are referenced multiple times. Each reference means re-computation. Use temporary tables with proper distribution and sort keys when the intermediate result is large and reused. Also, temporary tables can be distributed and sorted, which CTEs cannot.

### Follow-Up Q&A

**Q: Are CTEs always inlined in Redshift?**
**A:** Yes. Redshift always inlines CTEs. They are never materialized automatically. If you need materialization, use a temporary table.

**Q: Can temporary tables be distributed across nodes?**
**A:** Yes. Temporary tables support `DISTKEY` and `DISTSTYLE` (ALL, KEY, EVEN, AUTO). Proper distribution is critical for join performance.

**Q: What happens to temporary tables when the session ends?**
**A:** They are automatically dropped. Use them for intermediate results that are only needed within a single session (e.g., a stored procedure or ETL script).

**Q: Can you create indexes on temporary tables?**
**A:** Redshift does not support traditional indexes. Use sort keys instead to optimize queries on temporary tables.

---

## Q20. Data Compression in Redshift

### Answer

**Redshift Compression Encodings:**

| Encoding | Data Type | Best For |
|----------|-----------|----------|
| BYTEDICT | VARCHAR, INTEGER, SMALLINT, DATE, TIMESTAMP | Low cardinality, repeated values |
| DELTA | INTEGER, BIGINT, SMALLINT, DATE, TIMESTAMP | Sequential or date ranges |
| DELTA32K | Same as DELTA | Larger sequential blocks |
| LZO | VARCHAR | High cardinality strings |
| RAW | Any | No compression (bypass) |
| RUNLENGTH | Any | Sequential/repeated values |
| TEXT255 | VARCHAR | Short text (up to 255 chars) |
| TEXT32K | VARCHAR | Long text (up to 32KB) |
| ZSTD | Any | Best overall compression (default in newer clusters) |

**Automatic vs Manual Compression:**
```sql
-- Automatic (COPY with AUTO) — Redshift picks the best encoding
COPY my_table FROM 's3://bucket/data/'
IAM_ROLE 'arn:aws:iam::123456:role/RedshiftRole'
COMPUPDATE AUTO;

-- Manual (specify encoding per column)
CREATE TABLE products (
    product_id INTEGER ENCODE DELTA,
    product_name VARCHAR(255) ENCODE LZO,
    category VARCHAR(50) ENCODE BYTEDICT,
    price NUMERIC(10,2) ENCODE RUNLENGTH,
    created_at TIMESTAMP ENCODE DELTA
);

-- Check compression statistics
SELECT * FROM SVV_TABLE_INFO WHERE table_name = 'products';
SELECT * FROM SVV_COLUMN_INFO WHERE table_name = 'products';
```

**Compression Rules of Thumb:**
- **BYTEDICT**: Low cardinality columns with many repeated values (status flags, categories)
- **DELTA/DELTA32K**: Sequential numbers (IDs, timestamps, date ranges)
- **LZO**: High cardinality VARCHAR columns (product names, descriptions)
- **RUNLENGTH**: Repeated values in sequence (same status for many rows)
- **ZSTD**: Default for new tables in modern clusters (best overall ratio)
- **RAW**: Already compressed data (gzip files) or when decompression cost outweighs storage savings

**How Compression Works:** Data is compressed at the column level within each block. Redshift reads data in blocks (1MB default), decompresses, processes, then discards. The compression ratio varies:
- BYTEDICT: 2-10x
- DELTA: 2-5x
- LZO: 2-5x
- ZSTD: 3-10x
- RUNLENGTH: 5-50x (for highly repetitive data)

**Principal-Level Consideration:**
1. **Compression is not free**: decompression adds CPU overhead. For frequently queried tables, choose encodings that balance compression ratio with decompression speed.
2. **Monitor compression ratios**: use `SVV_TABLE_INFO` and `SVV_COLUMN_INFO` to track actual compression. If ratios are poor, switch encodings.
3. **ZSTD is the new default**: on modern clusters (RA3, DC2), ZSTD provides the best overall compression. Use it unless you have a specific reason to choose another encoding.
4. **Re-compress existing data**: if you change the encoding, you need to VACUUM the table to apply the new encoding to existing blocks.

### Follow-Up Q&A

**Q: Can you change compression encoding after table creation?**
**A:** Yes, using `ALTER TABLE ... ALTER COLUMN ... ENCODE`. But you must run `VACUUM` to apply the new encoding to existing data blocks.

**Q: Does compression affect query performance?**
**A:** Compression reduces disk I/O but adds CPU overhead for decompression. Net effect depends on your workload: I/O-bound queries benefit, CPU-bound queries may slow down.

**Q: How do you find the best compression encoding for a column?**
**A:** Run `ANALYZE COMPRESSION table_name` — Redshift tests different encodings on a sample and recommends the best one.

**Q: What is the impact of RAW encoding?**
**A:** No compression means maximum I/O but zero decompression overhead. Use it only when data is already compressed (e.g., gzip files) or when decompression cost is prohibitive.
---

## Q21. Security — IAM, ABAC, Row-Level Security, Encryption

### Answer

**Security Layers in Redshift:**

```
1. Network Security (VPC, Security Groups, PrivateSubnets)
   → Control who can reach the cluster

2. Authentication (IAM, LDAP, Active Directory)
   → Control who can log in

3. Authorization (GRANT/REVOKE, Row-Level Security)
   → Control what data each user can access

4. Encryption (TLS, KMS, At Rest)
   → Protect data in transit and at rest

5. Audit Logging (CloudTrail, VACUUM/Query Logs)
   → Track who did what
```

**IAM Authentication:**
```sql
-- Enable IAM database authentication
ALTER DATABASE mydb ENABLE IAM_AUTHENTICATION;

-- IAM user gets temporary credentials via AWS SDK
-- Redshift validates the IAM policy, creates a session
-- Works with both IAM users and roles (via assumed role)
```

**IAM Policy for Redshift:**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "redshift-db:ConnectDb",
                "redshift-data:Select",
                "redshift-data:DescribeTable"
            ],
            "Resource": [
                "arn:aws:redshift:us-east-1:123456789012:db:mycluster/mydb/dbuser"
            ],
            "Condition": {
                "StringEquals": {
                    "redshift-db:dbname": "mydb"
                }
            }
        }
    ]
}
```

**Attribute-Based Access Control (ABAC):**
```sql
-- Create a security policy
CREATE SECURITY POLICY department_filter
AS (dept_name VARCHAR)
FOR SELECT
USING (current_user_department = dept_name);

-- Attach to a table
ALTER TABLE employees ROW LEVEL SECURITY USING department_filter;

-- When user queries, they only see rows matching their department
-- Redshift injects the WHERE clause automatically
```

**Row-Level Security (RLS):**
```sql
-- Define the policy with a condition
CREATE SECURITY POLICY company_filter
AS (company_id INTEGER)
FOR SELECT
USING (company_id = current_setting('app.current_company_id')::INTEGER);

-- Enable on the table
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
ALTER TABLE orders ROW LEVEL SECURITY USING company_filter;

-- Query automatically filtered:
-- SELECT * FROM orders;
-- → Redshift adds: WHERE company_id = current_setting('app.current_company_id')::INTEGER
```

**Encryption:**
```sql
-- At-rest encryption (KMS) — default on new clusters
CREATE TABLE encrypted_table (id INT, data VARCHAR)
ENCRYPT;

-- View encryption status
SELECT * FROM SVV_TABLE_INFO WHERE encrypted = 'y';

-- TLS for data in transit (configure at cluster/network level)
-- Redshift supports TLS 1.2+
-- Enable in cluster settings or connection string:
-- jdbc:redshift://host:5439/db?ssl=true&sslmode=require
```

**Principal-Level Consideration:**
1. **RLS vs Views:** RLS is more maintainable than views when you have many tables. A single policy can be applied to many tables. But RLS can impact query performance because the filter is injected into every query.
2. **IAM vs Database Auth:** IAM is better for programmatic access (ETL, applications). Database auth is simpler for analysts. Use IAM for all automated access.
3. **ABAC scales better than role-based access:** As your organization grows, managing individual user permissions becomes unmanageable. ABAC based on department, team, or project scales much better.
4. **CloudTrail audit logging:** Enable this for compliance (SOC2, HIPAA, PCI-DSS). It captures every DDL and DML statement executed.

### Follow-Up Q&A

**Q: Can you have multiple security policies on one table?**
**A:** Yes. Multiple policies are combined with AND logic — all must be satisfied for a row to be visible.

**Q: How does RLS affect query performance?**
**A:** The injected WHERE clause adds a filter. If the filtered column is part of the sort key or has an index, the impact is minimal. Otherwise, it adds a scan-time filter.

**Q: Can IAM authentication be used with session variables?**
**A:** Yes. IAM authentication works with session variables set via connection parameters or within the session.

**Q: How do you audit who accessed what data?**
**A:** Use CloudTrail for API calls, and `STL_QUERY` / `SVL_QUERY_REPORT` for query-level auditing. Combine with row-level security to track which users saw which data.

---

## Q22. Backup and Recovery — Snapshots, Point-in-Time Recovery, Cross-Region

### Answer

**Backup Options:**

| Option | Type | RPO | RTO | Cost |
|--------|------|-----|-----|------|
| Automated Snapshots | Daily, up to 35 days | 24 hours | Minutes | Included in storage cost |
| Manual Snapshots | On-demand, indefinite | As needed | Minutes | Included in storage cost |
| Point-in-Time Recovery (PITR) | Continuous WAL backup | 5 minutes | Minutes | Extra cost for WAL storage |
| Cross-Region Snapshots | Manual copy to another region | As needed | Minutes | Extra cost for cross-region transfer |

**Automated Snapshots:**
```
- Automatically created daily
- Retained for 35 days by default (configurable 1-35)
- Include all data and schema
- Used for automated backups and manual restore
```

**Point-in-Time Recovery (PITR):**
```sql
-- Enable PITR on cluster creation
-- AWS CLI example:
aws redshift create-cluster \
    --cluster-identifier my-cluster \
    --node-type dc2.large \
    --cluster-type multi-node \
    --master-username admin \
    --master-user-password secret \
    --automated-snapshot-time 04:00 \
    --number-of-storage-nodes 4 \
    --enable-logging --db-log-retention-period 7 \
    --maintenance-track-name current \
    --snapshot-schedule redshift-schedule \
    --snapshot-schedule-identifier my-schedule

-- Restore to specific point in time
aws redshift restore-from-cluster-snapshot \
    --source-cluster-identifier my-cluster \
    --snapshot-identifier my-snapshot \
    --cluster-identifier my-restore
```

**Cross-Region Snapshots:**
```bash
# Copy snapshot to another region
aws redshift copy-cluster-snapshot \
    --source-region us-east-1 \
    --snapshot-identifier my-snapshot \
    --destination-region us-west-2 \
    --destination-snapshot-identifier my-snapshot-usw2
```

**Disaster Recovery Strategies:**
```
1. Multi-Region Redshift:
   - Primary cluster in us-east-1
   - Secondary cluster in us-west-2 with cross-region snapshots
   - Failover: restore snapshot to secondary region

2. Active-Passive:
   - Primary handles all writes
   - Secondary is warm standby (restored from latest snapshot)
   - DNS failover to secondary

3. Cross-Region Replication:
   - Use Kafka + Redshift Streaming Ingest to replicate data to secondary region
   - More complex but lower RPO (near real-time)

4. Data Sharing + Secondary Cluster:
   - Use Redshift Data Sharing for read-only secondary in another region
   - Not a full DR but useful for read-scale and reporting
```

**Principal-Level Consideration:**
1. **RPO vs RTO trade-off:** PITR gives 5-minute RPO but requires continuous WAL backup. Automated snapshots give 24-hour RPO. Choose based on your SLA.
2. **Cost of backups:** automated snapshots are free (included). PITR adds WAL storage cost (~$0.05/GB/month). Cross-region snapshots add cross-region data transfer cost.
3. **Test your recovery:** don't just have a backup — test the restore process regularly. A backup that cannot be restored is useless.
4. **Cross-region DR:** for critical workloads, maintain a warm standby in another region. Restore from cross-region snapshots is the cheapest approach.

### Follow-Up Q&A

**Q: What is the maximum RTO for restoring from a snapshot?**
**A:** For a 1TB cluster, typically 15-30 minutes. For 10TB, 1-2 hours. Depends on cluster size and node type.

**Q: Can you restore a single table from a snapshot?**
**A:** No. Snapshots restore the entire cluster. To recover a single table, restore the snapshot to a new cluster, then copy the table back.

**Q: Does PITR work with multi-AZ clusters?**
**A:** Yes. PITR works with all cluster types including multi-AZ.

**Q: How do you schedule snapshots outside normal hours?**
**A:** Use `automated-snapshot-time` in cluster settings, or create manual snapshots via EventBridge + Lambda on a schedule.

---

## Q23. Monitoring — System Tables, STL Views, Query Profiling, Performance Insights

### Answer

**Monitoring Layers:**

| Layer | Source | Purpose |
|-------|--------|---------|
| Query Performance | STL_QUERY, SVL_QUERY_REPORT | Which queries run, how long, who ran them |
| WLM Performance | STL_WLM_QUERY, SVL_WLM_QUERY_STATE | Queue times, concurrency scaling |
| Table Statistics | SVV_TABLE_INFO, SVV_TABLE_ANALYSIS | Data freshness, statistics staleness |
| Disk Usage | STL_DISKUSAGE, SVV_DISKUSAGE | Storage consumption, free space |
| Locks/Blocking | STL_LOCKWAIT, SVL_LOCKWAIT | Deadlocks, lock contention |
| Connection Health | STL_CONNECTIONLOG | Connection patterns, failures |
| Performance Insights | Amazon RDS Performance Insights | Query hotspot identification |

**Key System Tables and Views:**

```sql
-- Recent queries with runtime
SELECT query, user_name, pid, xid, elapsed,
       query_start_time, query_end_time,
       substring(text, 1, 100) AS query_text
FROM STL_QUERY
WHERE endtime > dateadd(hour, -1, getdate())
ORDER BY elapsed DESC;

-- Query history with details
SELECT
    user_name,
    query,
    query_start_time,
    elapsed / 1000000.0 AS elapsed_sec,
       substring(text, 1, 200) AS query_text
FROM SVL_QUERY_REPORT
WHERE query_start_time > dateadd(hour, -1, getdate())
ORDER BY elapsed DESC
LIMIT 100;

-- Table statistics — identify stale stats
SELECT
    table_id,
    schema_name,
    table_name,
    stats_off,            -- 0 = fresh, >0 = stale
    max_mod_since_analyze, -- 0 = fresh
    estimated_visible_rows,
    sort_key_ratio,
    dist_sort_skew
FROM SVV_TABLE_INFO
WHERE stats_off > 5
ORDER BY stats_off DESC;

-- Lock waits and blocking queries
SELECT *
FROM STL_LOCKWAIT
WHERE time > dateadd(hour, -1, getdate())
AND relation = 0; -- 0 = table-level lock

-- Disk usage by table
SELECT
    tbl.schema_name,
    tbl.table_name,
    tbl.size,
    tbl.sort_key_ratio,
    tbl.dist_sort_skew
FROM SVV_TABLE_INFO tbl
ORDER BY tbl.size DESC;

-- WLM query history
SELECT
    query,
    user_name,
    queue_time,
    execution_time,
    total_time,
    wlm_query_slot_count,
    wlm_queue_id
FROM STL_WLM_QUERY
WHERE endtime > dateadd(hour, -1, getdate())
ORDER BY total_time DESC;
```

**Performance Insights Dashboard:**
```
- Available in AWS Console
- Shows query runtime by database and user
- Identifies top queries by runtime and frequency
- Highlights lock waits and I/O waits
- Integrates with Amazon CloudWatch
```

**Concurrency Scaling Monitoring:**
```sql
-- Check concurrency scaling activation history
SELECT
    query_start_time,
    concurrency_scaling_activation_time,
    query_end_time,
    elapsed
FROM STL_CS_ACTIVATION_HISTORY
WHERE query_start_time > dateadd(hour, -1, getdate());

-- Concurrency scaling read/write query breakdown
SELECT
    CASE
        WHEN write = 'y' THEN 'WRITE'
        ELSE 'READ'
    END AS query_type,
    count(*) AS query_count,
    avg(elapsed) / 1000000.0 AS avg_runtime_sec,
    max(elapsed) / 1000000.0 AS max_runtime_sec
FROM STL_WLM_QUERY
WHERE cs_cluster_active = 'y'
GROUP BY 1;
```

**Principal-Level Consideration:**
1. **Proactive monitoring > reactive debugging:** set up automated alerts on key metrics (disk usage > 80%, query runtime > threshold, lock waits > threshold).
2. **STL table retention:** STL tables are stored in temporary storage. They rotate and are lost when the cluster is stopped. Use `SVL_` views which are more stable but also limited in retention.
3. **Long-term monitoring:** export STL data to S3 (using `UNLOAD`) or use Amazon CloudWatch Logs for long-term retention.
4. **Performance Insights:** enable this for all production clusters. It provides the best overview of query performance trends.

### Follow-Up Q&A

**Q: How long does STL data persist?**
**A:** STL data is retained while the cluster is running. It is deleted when the cluster is stopped. SVL views are more persistent but also limited.

**Q: Can you export STL data to S3?**
**A:** Yes. Use `UNLOAD` on system tables/views to export query logs, lock information, etc.

**Q: What is the difference between STL and SVL tables?**
**A:** `STL_` tables are low-level, real-time system tables. `SVL_` views are higher-level, pre-aggregated views that are easier to query and more stable across cluster restarts.

**Q: How do you identify slow queries in production?**
**A:** Query `SVL_QUERY_REPORT` ordered by `elapsed` DESC, or use Performance Insights dashboard. Filter by `queue_time` to find queries stuck in WLM queues.

---

## Q24. Cost Optimization — Node Sizing, Concurrency Scaling, RA3 Managed Storage, Query Optimization

### Answer

**Cost Components:**

| Component | Cost Driver | Optimization |
|-----------|-------------|--------------|
| Compute (nodes) | Node type × number × hours | Right-size node type, scale down during off-hours |
| Storage (RA3) | Managed storage GB/month | Compression, archive old data, avoid duplication |
| Concurrency Scaling | Concurrency scaling hours | Enable only when needed, monitor usage |
| Data Transfer | Cross-AZ, cross-region, internet | Minimize cross-AZ traffic, use VPC endpoints |
| Snapshot Storage | Backup GB/month | Automate retention, delete old snapshots |
| PITR | WAL backup GB/month | Enable only for critical workloads |

**Node Type Comparison (DC2 vs RA3):**

| Instance Type | vCPU | Memory | Disk | Price/hour (us-east-1) |
|---------------|------|--------|------|----------------------|
| dc2.large | 4 | 15 GB | 500 GB | ~$0.90 |
| dc2.8xlarge | 64 | 244 GB | 4 TB | ~$14.40 |
| ra3.xlplus | 4 | 15 GB | 500 GB | ~$0.90 |
| ra3.4xlarge | 32 | 122 GB | 4 TB | ~$7.20 |

**RA3 Managed Storage:**
```
- Storage is decoupled from compute
- Scales independently from node storage
- Max managed storage: 400x node disk
- No need to monitor disk space as closely
- Faster snapshots and restores (only delta data transferred)
```

**Cost Optimization Strategies:**
```sql
-- 1. Right-size by analyzing actual usage
SELECT
    user_name,
    count(*) AS query_count,
    avg(elapsed) / 1000000.0 AS avg_runtime_sec,
    max(elapsed) / 1000000.0 AS max_runtime_sec
FROM STL_WLM_QUERY
WHERE endtime > dateadd(day, -30, getdate())
GROUP BY user_name;

-- 2. Identify expensive queries
SELECT
    query,
    count(*) AS execution_count,
    sum(elapsed) / 1000000.0 AS total_runtime_sec,
    avg(elapsed) / 1000000.0 AS avg_runtime_sec,
    substring(text, 1, 200) AS query_text
FROM STL_QUERY
WHERE endtime > dateadd(day, -30, getdate())
AND elapsed > 60000000 -- 60 seconds
GROUP BY query, text
ORDER BY total_runtime_sec DESC
LIMIT 20;

-- 3. Identify tables that can be archived
SELECT
    schema_name,
    table_name,
    size,
    last_analyze,
    last_vacuum
FROM SVV_TABLE_INFO
WHERE last_analyze < dateadd(month, -6, getdate())
ORDER BY size DESC;
```

**Scaling Strategies:**
```
1. Scale Up/Down (compute):
   - Increase/decrease node count or type
   - Takes minutes (no data loss)
   - Best for predictable workloads

2. Concurrency Scaling (read-only):
   - Automatically scales for read-heavy bursts
   - Best for ad-hoc query spikes
   - Additional cost for scaling hours

3. RA3 Managed Storage:
   - Add storage without scaling compute
   - Best for data growth scenarios

4. Multi-Cluster (read-only):
   - Multiple clusters pointing to same S3 data
   - Best for heavy concurrent reads
```

**Principal-Level Consideration:**
1. **The biggest cost savings come from query optimization, not infrastructure.** A poorly written query running on a large cluster is the most expensive mistake.
2. **RA3 is almost always the right choice** for new deployments. DC2 is only useful for very specific performance-sensitive workloads where local storage is needed.
3. **Schedule-based scaling:** scale down during off-hours (e.g., 2 AM - 6 AM) and scale up before business hours. Use AWS Auto Scaling or custom Lambda functions.
4. **Archive cold data:** use `UNLOAD` to archive old data to S3 and replace with external tables. This is cheaper than keeping it in Redshift.
5. **Monitor concurrency scaling usage:** if it activates frequently, you may need to increase the base cluster size rather than relying on concurrency scaling.

### Follow-Up Q&A

**Q: When should you use Concurrency Scaling vs. increasing cluster size?**
**A:** Concurrency Scaling for infrequent read bursts. Increase cluster size for consistently high workload. Concurrency Scaling is more expensive per-hour than base cluster.

**Q: How much does RA3 managed storage cost?**
**A:** ~$0.023/GB/month for storage + $0.03/GB/month for I/O. Compare this to DC2 where storage is included in the node cost.

**Q: Can you scale a Redshift cluster to zero?**
**A:** No. The minimum is 1 node. For cost optimization during off-hours, use `pause-cluster` to stop compute while keeping data.

**Q: How do you identify underutilized clusters?**
**A:** Monitor CPU utilization, query count, and concurrency scaling activation rate. Low utilization across all metrics suggests over-provisioning.

---

## Q25. CDC with Debezium — Change Data Capture to Redshift, S3, Kafka

### Answer

**CDC Pipeline Architecture:**

```
Source DB → Debezium (CDC) → Kafka → 
  → (Path A) Redshift Streaming Ingest (real-time)
  → (Path B) S3 (batch) → COPY into Redshift
```

**Debezium Configuration for Redshift:**
```
1. Debezium connector reads DB binary logs (binlog/WAL)
2. Publishes changes to Kafka topics (per-table)
3. Downstream consumer writes to:
   a) Redshift Streaming Ingest (real-time)
   b) S3 → COPY (batch with compression)
```

**Streaming Ingest with CDC:**
```sql
-- Enable streaming ingestion on table
ALTER TABLE orders
ENABLE AUTO REFRESH;

-- Debezium publishes to Kafka → Redshift Streaming Ingest
-- Each change (INSERT/UPDATE/DELETE) appears as a row
-- Redshift handles deduplication and merge automatically

-- View streaming ingestion status
SELECT *
FROM SVV_TABLE_INFO
WHERE auto_refresh = 'y';
```

**CDC to S3 then COPY:**
```
1. Debezium → Kafka → S3 (via MSK Connect / Kinesis Firehose)
2. Files land in S3 in Parquet/JSON format
3. Lambda or Airflow triggers COPY on new files
4. COPY loads into staging table
5. MERGE statement applies changes to target table

Example MERGE:
MERGE INTO orders AS target
USING staging_orders AS source
ON target.order_id = source.order_id
WHEN MATCHED AND source._op = 'UPDATE' THEN
    UPDATE SET total_amount = source.total_amount,
               updated_at = source.updated_at
WHEN MATCHED AND source._op = 'DELETE' THEN
    DELETE
WHEN NOT MATCHED AND source._op IN ('INSERT', 'UPDATE') THEN
    INSERT (order_id, customer_id, total_amount, created_at)
    VALUES (source.order_id, source.customer_id,
            source.total_amount, source.created_at);
```

**Debezium Change Event Format:**
```
{
    "before": { ... },    // state before change (null for INSERT)
    "after": { ... },     // state after change (null for DELETE)
    "source": {
        "db": "mydb",
        "table": "orders",
        "ts_ms": 1700000000000
    },
    "op": "c",           // c=create, u=update, d=delete, r=read
    "ts_ms": 1700000000000
}
```

**Principal-Level Consideration:**
1. **Streaming Ingest vs Batch COPY:** Streaming gives near-real-time but costs more. Batch COPY is cheaper but has higher latency (minutes to hours). Choose based on your RPO requirements.
2. **Handling duplicates:** CDC can produce duplicate events. Redshift Streaming Ingest handles deduplication automatically. For batch COPY, implement idempotent MERGE logic.
3. **Schema evolution:** when source schema changes, Debezium needs to handle new columns. Plan for schema evolution in both Kafka and Redshift.
4. **Backpressure:** if CDC cannot keep up with source changes, lag grows. Monitor CDC lag and scale consumers accordingly.
5. **Exactly-once vs at-least-once:** Debezium provides at-least-once delivery. Implement idempotent processing for exactly-once semantics.

### Follow-Up Q&A

**Q: What is the typical CDC latency to Redshift?**
**A:** Streaming Ingest: seconds. Batch COPY (S3): minutes to hours depending on batch size and scheduling.

**Q: How do you handle large UPDATE operations from CDC?**
**A:** Use MERGE with proper sort key ordering. For very large tables, consider partitioning by update date to limit the merge scope.

**Q: Can Debezium capture DDL changes?**
**A:** Standard Debezium does not capture DDL. Use a separate DDL capture mechanism (e.g., custom listener or AWS DMS).

**Q: What happens if CDC fails mid-stream?**
**A:** Debezium tracks offsets in Kafka. On restart, it resumes from the last committed offset. No data is lost as long as Kafka retention is sufficient.

---

## Q26. Redshift ML (RDSML) — In-Database ML, AutoML, Model Management

### Answer

**What is Redshift ML?**

```
- Train machine learning models directly in Redshift using SQL
- No data export to S3, no Python code needed
- Uses SageMaker under the hood (AutoML)
- Trained models are stored in Redshift as functions
- Models can be used in SQL queries for predictions
```

**How It Works:**
```sql
-- 1. Train a model
CREATE MODEL forecast_sales
FROM (
    SELECT order_date, product_category, region, total_amount
    FROM orders
    WHERE order_date > '2020-01-01'
)
TARGET total_amount
FUNCTION predict_sales()
PROBLEM REGRESSION
COMPONENTS 'default'
AUTO BRUTE;

-- 2. Use the model for predictions
SELECT
    product_category,
    region,
    predict_sales(order_date, product_category, region) AS predicted_amount
FROM future_orders
WHERE order_date > '2025-01-01';
```

**Supported Problem Types:**
| Problem Type | Use Case | Example |
|--------------|----------|---------|
| REGRESSION | Predict continuous values | Sales forecast, demand prediction |
| CLASSIFICATION | Predict categories | Churn prediction, sentiment analysis |
| FORECAST | Time-series forecasting | Stock prediction, demand planning |

**AutoML Components:**
```
1. DATA PREPARATION:
   - Automatic handling of missing values
   - Feature encoding (categorical to numeric)
   - Normalization/standardization
   - Dimensionality reduction (PCA)

2. MODEL TRAINING:
   - Linear models (linear regression, logistic regression)
   - Tree-based models (XGBoost, Random Forest)
   - Neural networks (DeepAR for forecasting)

3. MODEL SELECTION:
   - Automatic hyperparameter tuning
   - Cross-validation
   - Model ranking by performance

4. DEPLOYMENT:
   - Model stored as SQL function
   - Used directly in SELECT statements
```

**Model Evaluation:**
```sql
-- View model training results
SELECT * FROM SVV_MODEL_TRAINING_HISTORY;

-- View model details
SELECT * FROM SVV_MODELS;

-- Evaluate model performance
SELECT * FROM SVV_MODEL_PREDICTIONS
WHERE model_name = 'forecast_sales';
```

**Principal-Level Consideration:**
1. **Redshift ML is for quick prototypes and simple models.** For complex ML workflows (custom architectures, large-scale training, real-time inference at scale), use SageMaker directly.
2. **The data stays in Redshift.** This is the main advantage — no data export, no ETL pipeline for ML. But it means the model is limited to what SageMaker AutoML can do.
3. **Cost:** training uses SageMaker compute hours. Small datasets are cheap. Large datasets with BRUTE mode can be expensive.
4. **Model refresh:** use `CREATE MODEL` with `AUTO REBUILD` to automatically retrain when new data arrives.
5. **Security:** model functions inherit the permissions of the database user who created them. Control access through standard GRANT/REVOKE.

### Follow-Up Q&A

**Q: Can you use Redshift ML models in production?**
**A:** For simple use cases (sales forecasting, churn prediction), yes. For complex, high-stakes models, use SageMaker for full control.

**Q: How does Redshift ML handle large datasets?**
**A:** It exports data to S3 temporarily for SageMaker training. Large datasets may require sampling or feature selection to reduce training time.

**Q: Can you customize the AutoML algorithms?**
**A:** Limited customization through `COMPONENTS` and `AUTO` parameters. For full customization, use SageMaker directly.

**Q: How often should you retrain models?**
**A:** Depends on data drift. Use `AUTO REBUILD` for automatic retraining, or schedule manual retraining based on monitoring model performance.

---

## Q27. Data Sharing — Producer/Consumer, Cross-Account, Cross-Region

### Answer

**What is Redshift Data Sharing?**

```
- Share queryable data between Redshift clusters without copying
- Zero ETL: consumers query the producer's data directly
- Works across accounts and regions (with limitations)
- Producer controls access, not consumer
- Data is always fresh (queries run against producer's current data)
```

**How It Works:**

```sql
-- PRODUCER side:
-- 1. Create a share
CREATE SHARE my_share;

-- 2. Add schemas/tables to the share
GRANT USAGE ON SCHEMA public TO SHARE my_share;
GRANT SELECT ON TABLE orders TO SHARE my_share;
GRANT SELECT ON TABLE customers TO SHARE my_share;

-- 3. Authorize a consumer account
ALTER SHARE my_share ADD ACCOUNT '123456789012';

-- CONSUMER side:
-- 1. Create a namespace from the share
CREATE NAMESPACE my_namespace FROM SHARE my_share
OF ACCOUNT '098765432109';

-- 2. Create a database from the namespace
CREATE DATABASE my_consumer_db FROM NAMESPACE my_namespace;

-- 3. Query the shared data
SELECT * FROM my_consumer_db.public.orders;
```

**Data Sharing Limitations:**
| Feature | Supported |
|---------|-----------|
| Cross-Account (same region) | Yes |
| Cross-Region | Yes (with latency) |
| SELECT on shared tables | Yes |
| INSERT/UPDATE/DELETE on shared tables | No |
| DDL on shared tables | No |
| Views on shared tables | Yes (on consumer side) |
| Materialized views on shared tables | Yes (on consumer side) |
| Row-Level Security | Consumer's own RLS applies |

**Query Performance with Data Sharing:**
```
- Queries against shared data execute on the producer cluster
- Results are returned to the consumer cluster
- Network latency between clusters affects performance
- Large result sets (millions of rows) can be slow
- Best for aggregated queries, not raw row-by-row scans
```

**Cross-Region Data Sharing:**
```sql
-- Consumer in us-west-2 queries producer in us-east-1
CREATE NAMESPACE my_namespace FROM SHARE my_share
OF ACCOUNT '098765432109'
IN REGION 'us-east-1';

-- Note: cross-region sharing adds latency and data transfer costs
```

**Principal-Level Consideration:**
1. **Data Sharing vs. External Tables:** Data Sharing is better when you need real-time access to another cluster's data. External tables (S3/Iceberg) are better for static data or when you want to avoid query dependencies on another cluster.
2. **Query offloading:** when consumers run queries against shared data, the query executes on the producer's cluster. This can impact producer performance. Use `WLM` to manage query priority.
3. **Governance:** the producer controls what is shared. This is important for compliance — the consumer cannot access data the producer hasn't explicitly shared.
4. **Cost:** data sharing itself is free. But cross-region data transfer incurs standard AWS data transfer charges.

### Follow-Up Q&A

**Q: Can consumers modify shared data?**
**A:** No. Data sharing is read-only. Consumers can only SELECT from shared tables.

**Q: Can you share views?**
**A:** Yes. Views defined on the producer are available to consumers. But the view is executed on the producer's cluster.

**Q: How does data sharing affect producer performance?**
**A:** Consumer queries execute on the producer's cluster, competing for resources. Use WLM to prioritize producer's own queries.

**Q: Can you use data sharing for disaster recovery?**
**A:** Partially. It provides read-only access to a standby cluster, but it is not a full DR solution since consumers cannot write.

---

## Q28. Migration Strategies — Schema Conversion Tool, CDC, Parallel Load, Cutover

### Answer

**Migration Scenarios:**

| Source | Target | Best Tool | Complexity |
|--------|--------|-----------|------------|
| Oracle/SQL Server → Redshift | SMT + custom scripts | Medium |
| Postgres → Redshift | pg_dump + custom scripts | Low |
| MySQL → Redshift | mysqldump + custom scripts | Low |
| Snowflake → Redshift | SMT + manual | Medium |
| On-prem → Redshift | SMT + Data Pipeline | High |

**Schema Conversion Tool (SCT):**
```
1. Install SCT on your local machine
2. Connect to source database
3. SCT analyzes schema and generates Redshift DDL
4. Review and fix any conversion issues
5. Execute the generated DDL on Redshift
```

**Migration Steps:**
```
Phase 1: Assessment
- Use SCT to analyze source schema
- Identify data types that need conversion
- Estimate data volume and migration time

Phase 2: Schema Migration
- Create Redshift cluster
- Run SCT-generated DDL
- Fix any conversion issues manually

Phase 3: Data Migration
- Initial load (full data transfer)
- Use COPY for bulk load from S3
- Or use Data Pipeline for continuous sync

Phase 4: Validation
- Row count comparison
- Checksum validation
- Query equivalence testing

Phase 5: Cutover
- Final CDC sync
- Switch applications to Redshift
- Monitor performance and errors
```

**Data Migration with COPY:**
```sql
-- Load data from S3 (exported from source)
COPY orders FROM 's3://my-bucket/migration/orders/'
IAM_ROLE 'arn:aws:iam::123456789012:role/RedshiftCopyRole'
CSV
REGION 'us-east-1';

-- Load with custom settings for performance
COPY orders FROM 's3://my-bucket/migration/orders/'
IAM_ROLE 'arn:aws:iam::123456789012:role/RedshiftCopyRole'
CSV
MAXERROR 0
STATUPDATE ON
PARALLEL ON;
```

**CDC for Cutover:**
```
1. Export source data to S3 (full load)
2. Load into Redshift with COPY
3. Start CDC (Debezium/Kafka) for incremental changes
4. CDC writes to S3 or Redshift Streaming Ingest
5. When catch-up is complete:
   - Pause writes to source
   - Apply final CDC batch
   - Switch reads/writes to Redshift
6. RPO: seconds to minutes (depending on CDC lag)
```

**Parallel Load for Performance:**
```sql
-- Load multiple tables in parallel (different sessions)
-- Session 1:
COPY orders FROM 's3://my-bucket/migration/orders/' IAM_ROLE '...';

-- Session 2:
COPY customers FROM 's3://my-bucket/migration/customers/' IAM_ROLE '...';

-- Session 3:
COPY products FROM 's3://my-bucket/migration/products/' IAM_ROLE '...';

-- Each table loads independently in parallel
```

**Principal-Level Consideration:**
1. **Test the migration first.** Run the full migration process at least twice before the production cutover.
2. **Plan for data type conversions.** Redshift has different data types than other databases. Test all data types thoroughly.
3. **CDC is critical for low RPO.** Without CDC, you need downtime for the final sync. With CDC, downtime can be minutes.
4. **Validate everything.** Row counts, checksums, query results. Don't assume the data is correct.
5. **Rollback plan.** Keep the source system running until you are confident the migration is successful.

### Follow-Up Q&A

**Q: How long does a 1TB migration take?**
**A:** Schema: minutes. Data: 1-4 hours depending on network speed, compression, and parallelism.

**Q: Can you migrate while the source system is still running?**
**A:** Yes. Use CDC for incremental changes during the migration window.

**Q: What is the biggest risk in migration?**
**A:** Data loss or corruption during transfer. Mitigate with validation, checksums, and multiple migration passes.

**Q: Can SCT convert stored procedures?**
**A:** Partially. SCT can convert simple procedures. Complex ones need manual rewriting.

---

## Q29. Session Variables, Configuration, Workload Management (WLM) — Deep Dive

### Answer

**Session Variables:**

```sql
-- Set session-level query options
SET query_group TO 'my_query_group';
SET statement_timeout TO 3600000; -- 1 hour in milliseconds
SET lock_timeout TO 30000; -- 30 seconds

-- View current session settings
SELECT current_setting('query_group');
SELECT current_setting('statement_timeout');

-- Query flags (affect query planning)
SET enable_query_motion TO 'off';  -- disable join pushdown
SET max_query_memory TO 512;       -- limit query memory (MB)
```

**WLM Configuration:**

```sql
-- View current WLM configuration
SELECT * FROM SVL_WLM_CONFIGURATION;

-- Configure query concurrency
ALTER CLUSTER my-cluster
SET wlm_query_slot_count = 20;

-- Configure WLM queues
ALTER CLALLEL my-cluster
SET wlm_configuration = '{
    "concurrency_scaling_config": {
        "enabled": true
    },
    "query_concurrency": {
        "default": {
            "max_concurrency": 10,
            "min_slots": 1,
            "max_execution_time": 3600
        }
    }
}';
```

**WLM Query Queues:**
```
Queue 1: High Priority (Analytics)
- Max concurrency: 5
- Memory slices: 4
- Used for: dashboard queries, ad-hoc analytics

Queue 2: Medium Priority (Reporting)
- Max concurrency: 10
- Memory slices: 2
- Used for: scheduled reports, batch processing

Queue 3: Low Priority (ETL)
- Max concurrency: 5
- Memory slices: 1
- Used for: data loading, maintenance
```

**Query Groups and WLM:**
```sql
-- Assign queries to WLM queues using query groups
SET query_group TO 'analytics';

-- WLM configuration maps query groups to queues
-- Queue assignment:
-- query_group = 'analytics' → Queue 1
-- query_group = 'reporting' → Queue 2
-- query_group = 'etl' → Queue 3
```

**Principal-Level Consideration:**
1. **WLM is critical for multi-tenant clusters.** Without proper WLM configuration, one user's heavy query can starve all other users.
2. **Concurrency scaling is for read bursts, not WLM replacement.** WLM manages concurrent queries on the base cluster. Concurrency scaling handles overflow.
3. **Query timeout is essential.** Always set `statement_timeout` to prevent runaway queries from consuming resources indefinitely.
4. **Monitor WLM queue times.** Long queue times indicate over-subscription. Either increase cluster size or reduce concurrency.

### Follow-Up Q&A

**Q: How do you set different timeouts for different users?**
**A:** Use `SET statement_timeout` with query groups, or use IAM policies to restrict query runtime.

**Q: Can WLM be changed without stopping the cluster?**
**A:** Yes. WLM configuration changes take effect immediately for new queries.

**Q: What is the maximum number of WLM queues?**
**A:** Up to 8 queues per cluster.

**Q: How does Concurrency Scaling interact with WLM?**
**A:** Concurrency scaling handles read queries that overflow WLM queues. Write queries always run on the base cluster.

---

## Q30. Lake House Architecture with Redshift — Iceberg, S3, External Tables, Federated Queries

### Answer

**Lake House with Redshift:**

```
Redshift can work as part of a lake house architecture:
┌─────────────────────────────────────────────────┐
│              Data Lake (S3 / Iceberg)           │
│                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐ │
│  │ Parquet  │  │ Iceberg  │  │ Delta Lake   │ │
│  │ (Raw)    │  │ (Curated)│  │ (Streaming)  │ │
│  └──────────┘  └──────────┘  └──────────────┘ │
└─────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────┐
│           Redshift (High-Performance Query)     │
│                                                 │
│  ┌──────────────┐  ┌────────────────────────┐ │
│  │ Native Tables│  │ External Tables (S3)   │ │
│  │ (Hot Data)   │  │ (Warm/Cold Data)       │ │
│  └──────────────┘  └────────────────────────┘ │
└─────────────────────────────────────────────────┘
```

**External Tables (S3):**
```sql
-- Create external table pointing to S3
CREATE EXTERNAL TABLE orders_ext (
    order_id INT,
    customer_id INT,
    order_date DATE,
    total_amount DECIMAL(10,2)
)
STORED AS PARQUET
LOCATION 's3://my-bucket/data/orders/'
IAM_ROLE 'arn:aws:iam::123456789012:role/RedshiftS3Role';

-- Query external table like a regular table
SELECT * FROM orders_ext WHERE order_date > '2025-01-01';

-- Join external and native tables
SELECT o.order_id, c.customer_name, o.total_amount
FROM orders_ext o
JOIN customers c ON o.customer_id = c.customer_id;
```

**Iceberg Integration:**
```sql
-- Enable Iceberg in Redshift
-- (Requires Redshift 1.1+ or Serverless)

-- Create Iceberg table
CREATE TABLE iceberg_orders (
    order_id INT,
    customer_id INT,
    order_date DATE,
    total_amount DECIMAL(10,2)
)
ICEBERG;

-- Iceberg tables support:
-- ACID transactions
-- Time travel (query historical versions)
-- Schema evolution
-- Partition evolution
```

**Spectrum Queries:**
```sql
-- Query data in S3 without loading into Redshift
CREATE EXTERNAL SCHEMA raw_data
FROM DATA CATALOG
DATABASE 'my_database'
IAM_ROLE 'arn:aws:iam::123456789012:role/RedshiftS3Role'
CREATE EXTERNAL DATABASE IF NOT EXISTS;

-- Query data directly from S3
SELECT * FROM raw_data.orders
WHERE order_date > '2025-01-01';
```

**Federated Queries:**
```sql
-- Query other data sources from Redshift
-- (Requires federated query role)

CREATE LIBRARY Python LANGUAGE PYTHON
FROM 's3://my-bucket/libs/python_lib.tar.gz'
IAM_ROLE 'arn:aws:iam::123456789012:role/RedshiftPythonRole';

-- Use federated query to access other databases
SELECT * FROM federation.my_db.my_table;
```

**Lake House Data Flow:**
```
1. Ingest raw data to S3 (Parquet)
2. Curate data in S3 (Iceberg / Delta Lake)
3. Create external tables in Redshift
4. Use Redshift for high-performance queries
5. Archive cold data to S3 Glacier

This pattern gives:
- Low storage cost (S3 is cheap)
- High query performance (Redshift)
- Data governance (Iceberg ACID)
- Flexibility (query any data source)
```

**Principal-Level Consideration:**
1. **External table performance vs native table performance.** External tables read from S3 on every query. For frequently accessed data, load into native tables for better performance.
2. **Iceberg in Redshift is relatively new.** It provides ACID transactions and time travel, but performance may not match native tables. Use it for data that benefits from Iceberg features (time travel, schema evolution).
3. **Cost of Spectrum queries:** Spectrum charges are based on the amount of data scanned. Optimize your S3 data layout (partitioning, compression) to minimize scanned data.
4. **Data lifecycle management:** use Redshift for hot data, S3/Iceberg for warm data, and S3 Glacier for cold data. Automate the movement between tiers.

### Follow-Up Q&A

**Q: When should you use external tables vs native tables?**
**A:** External tables for rarely accessed data, large tables that don't fit in Redshift, or data that is frequently refreshed. Native tables for frequently queried, performance-critical data.

**Q: Can you write to Iceberg tables from Redshift?**
**A:** Yes. Redshift supports INSERT, UPDATE, DELETE on Iceberg tables with ACID guarantees.

**Q: How do external tables perform compared to native tables?**
**A:** External tables are slower because they read from S3 on every query. For large scans, native tables are significantly faster.

**Q: Can you use Iceberg for streaming data?**
**A:** Yes. Iceberg supports streaming ingestion. Combine with Kafka or other streaming sources for real-time data.
