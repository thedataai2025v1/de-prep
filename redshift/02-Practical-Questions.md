# Redshift — 30 Practical Questions (with Solutions)

> **Purpose:** Hands-on SQL and architecture scenarios for Principal Data Engineer interviews.
> **Format:** Each question includes a realistic scenario, the SQL/code solution, and principal-level insights.
> **Level:** Senior → Principal (production-scale, multi-terabyte workloads)

---

## Q1. Design a Fact Table with Optimal Distribution and Sort Keys

**Scenario:** You're building a fact table `orders` for an e-commerce analytics workload. The table has:
- `order_id` (BIGINT)
- `customer_id` (BIGINT)
- `order_date` (DATE)
- `product_id` (BIGINT)
- `quantity` (INTEGER)
- `amount` (DECIMAL(18,2))
- `store_id` (INTEGER)
- `created_at` (TIMESTAMP)

The table will be 50B+ rows. The main query pattern is: filter by `order_date` ranges, join with `customers` on `customer_id`, and aggregate by `store_id` and `product_id`.

**Write the DDL.**

### Solution

```sql
CREATE TABLE orders (
    order_id     BIGINT     NOT NULL,
    customer_id  BIGINT     NOT NULL,
    order_date   DATE       NOT NULL,
    product_id   BIGINT     NOT NULL,
    quantity     INTEGER    NOT NULL,
    amount       DECIMAL(18,2) NOT NULL,
    store_id     INTEGER    NOT NULL,
    created_at   TIMESTAMP  NOT NULL DEFAULT GETDATE()
)
DISTKEY(customer_id)          -- Join with customers on this key
SORTKEY(order_date, store_id); -- Filter on date, aggregate on store

-- Explain the reasoning:
-- 1. DISTKEY(customer_id): Most queries join orders with customers.
--    Colocating matching rows on the same node avoids network shuffle
--    during joins. This is the #1 performance decision.
-- 2. SORTKEY(order_date, store_id): Most queries filter on date ranges
--    (e.g., last 30 days, last quarter). Sort key ordering enables
--    zone map pruning — Redshift skips entire blocks of data outside
--    the date range. Secondary sort on store_id helps aggregations
--    that group by store.
```

**Why not KEY DISTKEY on `store_id`?**
- Joins on `customer_id` are more frequent and produce larger shuffles.
- The `store_id` aggregation benefits from being in the sort key (better scan order).
- For 50B rows, a customer join shuffle could move terabytes of data; colocating it saves hours of query time.

### Principal-Level Insight

At scale, distribution key choice dominates query performance more than any other design decision. At 50B rows:
- **EVEN distribution**: Every query that joins with `customers` becomes a full data shuffle — potentially hours.
- **KEY on `customer_id`**: The join is eliminated as a network operation. Each node processes its local data only.
- **Skew check:** Always verify after loading:
  ```sql
  -- Check distribution skew
  SELECT 
      COUNT(*) AS row_count,
      MIN(slitotal) AS min_slice,
      MAX(slitotal) AS max_slice,
      MAX(slitotal) - MIN(slitotal) AS skew
  FROM STV_BLOCKLIST
  WHERE tbl = (SELECT tbl FROM SVV_TABLE_INFO WHERE table_name = 'orders');
  ```

### Interviewer Follow-Up

**Q: What if customer_id has severe data skew?**
**A:** If a few customers dominate the data, KEY DISTKEY causes some nodes to hold most of the data. Solutions:
1. Use a hash of `customer_id` with a salt to redistribute: `DISTKEY(md5(customer_id::TEXT || 'salt'))`
2. Use EVEN distribution and accept the join cost (sometimes better than severe skew)
3. Create a composite distribution: use `store_id` if customer skew is extreme but store distribution is even

**Q: How do you choose between compound and interleaved sort keys here?**
**A:** Compound is the default and works for 95% of cases. Interleaved would be useful if you have multiple equally important query patterns (e.g., 50% query by date, 50% query by product_id). But at 50B rows, interleaved sort keys add complexity with marginal benefit. Stick with compound unless you have measured evidence otherwise.

---

## Q2. Write a Query to Identify Skewed Tables

**Scenario:** After loading data into a Redshift cluster, queries are running slower than expected. Write a query to identify which tables have the most data skew and by how much.

### Solution

```sql
-- Table skew analysis: compare max vs min row count per slice
SELECT
    ti.schema_name,
    ti.table_name,
    ti.table_id,
    bl.slice_cnt,
    MAX(bl.slitotal) AS max_rows_on_slice,
    MIN(bl.slitotal) AS min_rows_on_slice,
    AVG(bl.slitotal) AS avg_rows_per_slice,
    ROUND(1.0 * MAX(bl.slitotal) / NULLIF(AVG(bl.slitotal), 0), 2) AS max_to_avg_ratio,
    CASE
        WHEN MAX(bl.slitotal) > AVG(bl.slitotal) * 1.5 THEN 'SKewed'
        WHEN MAX(bl.slitotal) > AVG(bl.slitotal) * 2.0 THEN 'SEVERELY SKEWED'
        ELSE 'OK'
    END AS skew_status
FROM SVV_TABLE_INFO ti
JOIN STV_BLOCKLIST bl ON ti.table_id = bl.tbl
GROUP BY ti.schema_name, ti.table_name, ti.table_id, bl.slice_cnt
HAVING MAX(bl.slitotal) > AVG(bl.slitotal) * 1.2
ORDER BY max_to_avg_ratio DESC;
```

**Expected output for a skewed `orders` table:**
```
 schema   | table_name | slice_cnt | max_rows  | min_rows  | ratio | status
----------|------------|-----------|-----------|-----------|-------|------------------
 analytics| orders     | 128       | 5,234,112 | 123,456   | 3.21  | SEVERELY SKEWED
 analytics| products   | 128       | 12,345    | 10,234    | 1.15  | SKewed
```

### Principal-Level Insight

At production scale:
1. **Acceptable skew ratio:** <1.2x (20% difference). Above 1.5x means you should investigate. Above 2x means your dist key is wrong.
2. **Fixing skew options:**
   - Change dist key to a more evenly distributed column
   - Use `DISTSTYLE AUTO` (Redshift picks the best option)
   - For legacy systems, use `ALTER TABLE ... DISTKEY (new_column)` (requires full table reload)
3. **When skew is acceptable:** Dimension tables with naturally uneven data (e.g., one customer has 10M orders) can have skew without hurting overall performance if that skewed data isn't in the hot query path.

### Interviewer Follow-Up

**Q: Can you fix skew without reloading the table?**
**A:** No. Changing distribution style or dist key requires a full table rewrite. The typical approach:
1. Create new table with correct distkey
2. INSERT ... SELECT from old table
3. RENAME old → _old, new → current
4. DROP _old after validation

---

## Q3. Optimize a Slow Join Query

**Scenario:** This query runs in 45 minutes on your cluster. Diagnose and optimize it.

```sql
SELECT
    c.customer_name,
    c.region,
    COUNT(o.order_id) AS total_orders,
    SUM(o.amount) AS total_amount,
    AVG(o.amount) AS avg_order_value
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
WHERE o.order_date BETWEEN '2024-01-01' AND '2024-12-31'
  AND c.region = 'US-WEST'
GROUP BY c.customer_name, c.region
ORDER BY total_amount DESC
LIMIT 100;
```

Table stats:
- `orders`: 50B rows, DISTKEY(customer_id), SORTKEY(order_date, store_id)
- `customers`: 50M rows, DISTKEY(customer_id)

### Solution

**Step 1: Check the query plan**
```sql
EXPLAIN
SELECT c.customer_name, c.region,
    COUNT(o.order_id) AS total_orders,
    SUM(o.amount) AS total_amount,
    AVG(o.amount) AS avg_order_value
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
WHERE o.order_date BETWEEN '2024-01-01' AND '2024-12-31'
  AND c.region = 'US-WEST'
GROUP BY c.customer_name, c.region
ORDER BY total_amount DESC
LIMIT 100;
```

**Diagnosis:**
- The join is already collocated (both DISTKEY(customer_id)) — good, no shuffle needed.
- But scanning 50B rows even with date filtering is expensive.
- The `region = 'US-WEST'` filter on customers can prune early if `region` is in the sort key.

**Step 2: Add missing statistics on region**
```sql
-- Ensure statistics are up to date
ANALYZE customers;
ANALYZE orders;
```

**Step 3: Create a materialized view for this query pattern**
```sql
CREATE MATERIALIZED VIEW mv_us_west_orders_daily AS
SELECT
    c.customer_name,
    c.region,
    DATE_TRUNC('day', o.order_date)::DATE AS order_day,
    COUNT(o.order_id) AS daily_orders,
    SUM(o.amount) AS daily_amount
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
WHERE c.region = 'US-WEST'
GROUP BY c.customer_name, c.region, DATE_TRUNC('day', o.order_date)::DATE;
```

**Step 4: Rewrite the query to use the materialized view**
```sql
-- Now the query aggregates pre-computed daily data instead of 50B rows
SELECT
    customer_name,
    region,
    SUM(daily_orders) AS total_orders,
    SUM(daily_amount) AS total_amount,
    SUM(daily_amount) * 1.0 / SUM(daily_orders) AS avg_order_value
FROM mv_us_west_orders_daily
WHERE order_day BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY customer_name, region
ORDER BY total_amount DESC
LIMIT 100;
```

**Expected improvement:** 45 minutes → 2-5 seconds (aggregating ~365 days × N customers instead of 50B rows).

### Principal-Level Insight

The key insight: **pre-aggregation at the right granularity**. At 50B rows, even with perfect zone map pruning, scanning a full year of data is expensive. Materialized views that aggregate to daily or monthly granularity reduce the scan from billions to thousands of rows.

Trade-offs:
1. **Storage cost:** The MV stores pre-computed results. For daily granularity with 10M customers, this is ~3.65B rows — still large but manageable.
2. **Refresh overhead:** Auto-refresh on INSERT triggers after every COPY. For large batch loads, this adds processing time. Consider manual refresh for batch workloads.
3. **Query rewrite limitation:** Redshift only rewrites queries that exactly match the MV's aggregation pattern. Semi-automated rewriting may require the query to be rewritten explicitly (as done in Step 4).

### Interviewer Follow-Up

**Q: Why not just filter on order_date more narrowly?**
**A:** The business needs a full-year comparison. Narrowing the filter doesn't help when the business question requires a large date range. This is exactly when pre-aggregation shines.

**Q: What if the join produces data skew?**
**A:** Check the MV's distribution after creation. If one node holds most of the US-WEST customers, consider adding a secondary aggregation (e.g., by customer_id hash bucket) to redistribute.

---

## Q4. Design a COPY Command for Production Data Loading

**Scenario:** You need to load data from S3 into Redshift. The data:
- Lives in `s3://company-data/orders/` in Parquet format
- Contains ~100 files per day, each ~500MB (50GB/day total)
- Has IAM role `arn:aws:iam::123456789:role/RedshiftS3Access`
- Needs to go into the `orders` table (from Q1)
- Must handle errors gracefully and not abort on bad rows

**Write the COPY command with all production-grade options.**

### Solution

```sql
COPY orders (order_id, customer_id, order_date, product_id, quantity, amount, store_id, created_at)
FROM 's3://company-data/orders/'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftS3Access'
FORMAT AS PARQUET
COMPROWSIZE 1048576
MAXERROR 1000
STATUPDATE ON
CONTINUE
-- Optional: for time-partitioned data
-- DATEFORMAT 'auto'
-- TIMEFORMAT 'auto'
;
```

**Production-grade additions for a loading pipeline:**

```sql
-- 1. First, load into a staging table with looser constraints
COPY orders_staging
FROM 's3://company-data/orders/'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftS3Access'
FORMAT AS PARQUET
MAXERROR 10000     -- Allow more errors in staging
STATUPDATE ON
;

-- 2. Validate data quality before merging into production
-- Count errors
SELECT COUNT(*) AS bad_rows
FROM svl_load_errors
WHERE query = (SELECT MAX(query) FROM stl_copy WHERE tbl = (SELECT table_id FROM svv_table_info WHERE table_name = 'orders_staging'));

-- 3. Merge clean data into production table
INSERT INTO orders
SELECT * FROM orders_staging
WHERE data_quality_check = 'PASS';  -- Your validation logic

-- 4. Clean up staging
TRUNCATE orders_staging;
```

### Principal-Level Insight

**Production loading pattern — never load directly into production tables:**
1. **Staging table:** Load into a staging table first (no constraints, MAXERROR set high)
2. **Validate:** Run data quality checks (NULL checks, range checks, referential integrity)
3. **Merge:** Only insert validated data into the production table
4. **Track:** Log load metadata (file count, row count, error count) for monitoring

**Why not load directly into production?**
- A bad file can corrupt your production data
- Error handling during COPY halts the load; staging lets you inspect errors
- You can run business validation (e.g., "no order with negative amount") before committing

**S3 performance tips:**
- Use multiple small files (500MB-1GB each) for parallel loading
- Redshift automatically parallelizes across nodes for S3 access with Enhanced VPC Routing
- Use S3 Select for pre-filtering data before loading

### Interviewer Follow-Up

**Q: How do you handle late-arriving data?**
**A:** Use a staging approach with upsert logic. Late-arriving data goes to staging, gets validated, and uses MERGE to update existing rows or insert new ones.

**Q: What about idempotent loading (re-runnable pipeline)?**
**A:** Use a load manifest with file-level tracking. Before COPY, check which files were already loaded. Use a manifest file:
```sql
COPY orders_staging
FROM 's3://company-data/manifest/orders_20240101.json'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftS3Access'
FORMAT AS PARQUET
MANIFEST;
```

---

## Q5. Write a Query Using Redshift Spectrum to Analyze Data in S3

**Scenario:** Historical data is stored in S3 in Parquet format at `s3://company-data/archive/sales/`. You need to join this with data in Redshift. The S3 data has columns: `sale_id`, `product_id`, `sale_date`, `amount`, `region`.

**Create the external schema, table, and write a join query.**

### Solution

```sql
-- 1. Create external schema pointing to S3
CREATE EXTERNAL SCHEMA sales_archive
FROM DATA CATALOG
DATABASE 'sales_archive_db'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftS3Access'
CREATE EXTERNAL DATABASE IF NOT EXISTS;

-- 2. Create external table (data lives in S3, not in Redshift)
CREATE EXTERNAL TABLE sales_archive.historical_sales (
    sale_id   BIGINT,
    product_id BIGINT,
    sale_date DATE,
    amount    DECIMAL(18,2),
    region    VARCHAR(50)
)
STORED AS PARQUET
LOCATION 's3://company-data/archive/sales/';

-- 3. Join external table with Redshift table
SELECT
    h.region,
    h.sale_date,
    COUNT(h.sale_id) AS historical_count,
    SUM(h.amount) AS historical_total,
    COUNT(r.order_id) AS recent_count,
    SUM(r.amount) AS recent_total
FROM sales_archive.historical_sales h
LEFT JOIN orders r
    ON h.product_id = r.product_id
    AND h.sale_date = r.order_date
WHERE h.sale_date BETWEEN '2020-01-01' AND '2022-12-31'
GROUP BY h.region, h.sale_date
ORDER BY h.region, h.sale_date;
```

### Principal-Level Insight

**Spectrum performance considerations:**
1. **Data format:** Parquet is strongly recommended (columnar, compressed). Text/CSV files require full file scans.
2. **File size:** Aim for 128MB-1GB per file. Too many small files create metadata overhead; too few large files limit parallelism.
3. **Partitioning:** Use `PARTITIONED BY (sale_date DATE)` on the external table to enable partition pruning.
4. **Cost:** Spectrum charges $5/TB scanned. Use WHERE clauses to minimize data scanned.
5. **Query rewrite:** Redshift can automatically rewrite queries to use Spectrum external tables if the data is in the right format, but this is less reliable than explicit joins.

### Interviewer Follow-Up

**Q: When would you use Spectrum vs just loading everything into Redshift?**
**A:** Spectrum for:
- Historical data accessed infrequently
- Data that doesn't fit in Redshift storage
- Ad-hoc queries on raw data
- Cross-platform data access (Athena + Redshift sharing the same S3 data)

Load into Redshift for:
- Frequently queried data
- Data that participates in joins with other Redshift tables
- Real-time or near-real-time analytics

---

## Q6. Implement Row-Level Security (RLS)

**Scenario:** Your Redshift cluster serves multiple teams. You need to ensure:
- The `US-SALES` team can only see rows where `region = 'US'`
- The `EU-SALES` team can only see rows where `region = 'EU'`
- The `GLOBAL-ANALYTICS` team can see all data
- The `finance` team can see `amount` but NOT `customer_name`

**Implement this using Redshift's security features.**

### Solution

```sql
-- 1. Create groups for each team
CREATE GROUP us_sales;
CREATE GROUP eu_sales;
CREATE GROUP global_analytics;
CREATE GROUP finance;

-- 2. Add users to groups
ALTER GROUP us_sales ADD USER user_john, user_jane;
ALTER GROUP eu_sales ADD USER user_marie, user_hans;
ALTER GROUP global_analytics ADD USER user_analyst1, user_analyst2;
ALTER GROUP finance ADD USER user_cfo, user_accountant1;

-- 3. Create security policy for region-based filtering
CREATE SECURITY POLICY region_filter
AS (region = current_user)          -- Simplified: user name maps to region
FOR SELECT ON orders;

-- Better approach: use a mapping table
CREATE TABLE user_region_map (
    username VARCHAR(128),
    allowed_regions VARCHAR(128)[]   -- Array of allowed regions
);

INSERT INTO user_region_map VALUES
    ('user_john', ARRAY['US']),
    ('user_jane', ARRAY['US']),
    ('user_marie', ARRAY['EU']),
    ('user_hans', ARRAY['EU']),
    ('user_analyst1', ARRAY['US', 'EU', 'APAC']),
    ('user_analyst2', ARRAY['US', 'EU', 'APAC']);

-- 4. Use a view with dynamic filtering
CREATE VIEW orders_view AS
SELECT o.*
FROM orders o
JOIN user_region_map urm ON urm.username = CURRENT_USER
WHERE o.region = ANY(urm.allowed_regions);

-- 5. Grant access to views (not direct table access)
GRANT SELECT ON orders_view TO GROUP us_sales;
GRANT SELECT ON orders_view TO GROUP eu_sales;
GRANT SELECT ON orders_view TO GROUP global_analytics;

-- 6. For finance: create a view that excludes sensitive columns
CREATE VIEW orders_finance_view AS
SELECT order_id, order_date, amount, store_id, region
FROM orders;  -- No customer_name, no customer_id

GRANT SELECT ON orders_finance_view TO GROUP finance;

-- 7. Revoke direct table access
REVOKE SELECT ON orders FROM PUBLIC;
REVOKE SELECT ON orders FROM GROUP us_sales;
REVOKE SELECT ON orders FROM GROUP eu_sales;
REVOKE SELECT ON orders FROM GROUP global_analytics;
REVOKE SELECT ON orders FROM GROUP finance;
```

### Principal-Level Insight

**Security architecture at scale:**
1. **Never grant direct table access:** Always use views. This way you control exactly what data each team sees.
2. **Use views for column-level security:** The finance view excludes PII columns entirely.
3. **Use views for row-level security:** The region-aware view filters based on `CURRENT_USER`.
4. **Automate user provisioning:** In production, use an automation tool (e.g., Lambda + Redshift Data API) to manage user → group → permissions based on your IAM/AD directory.
5. **Audit access:** Regularly query system tables to verify who has what permissions:
   ```sql
   -- Check all grants on sensitive tables
   SELECT * FROM pg_user_grants WHERE grantee != grantor;
   SELECT * FROM pg_group_members;
   ```

### Interviewer Follow-Up

**Q: What about ABAC (Attribute-Based Access Control)?**
**A:** Redshift supports ABAC through session variables. Set attributes on connection:
```sql
-- Application sets session variable on connection
SET SESSION user_region = 'US';

-- Policy uses session variable
CREATE SECURITY POLICY region_rls
USING (region = current_setting('user_region'))
FOR SELECT ON orders;
```

**Q: How do you handle ad-hoc queries from BI tools?**
**A:** BI tools connect with specific credentials. Create dedicated BI service accounts with appropriate group memberships. Use view-based access so even BI tools cannot bypass row/column restrictions.

---
## Q7. Write a Query to Monitor Long-Running Queries and Identify the Top Resource Consumers

**Scenario:** Your cluster has slow queries. Write queries to identify the top resource-consuming queries, their status, and the users running them.

### Solution

```sql
-- 1. Top 20 queries by elapsed time (from the last 7 days)
SELECT
    u.usename,
    q.query,
    q.pid,
    q.xid,
    q.aborted_in_transaction,
    q.starttime,
    q.endtime,
    date_diff('s', q.starttime, q.endtime) AS duration_seconds,
    q.command,
    q.label
FROM svl_query_report q
JOIN pg_user u ON q.userid = u.usesysid
WHERE q.endtime >= SYSDATE - INTERVAL '7 days'
ORDER BY date_diff('s', q.starttime, q.endtime) DESC
LIMIT 20;

-- 2. Currently running queries with their duration
SELECT
    u.usename,
    w.pid,
    w.xid,
    w.query,
    w.queue,
    w.queue_order,
    w.state,
    date_diff('s', w.start_time, SYSDATE) AS running_seconds,
    w.wlm_query_id
FROM svl_wlm_query_state w
JOIN pg_user u ON w.userid = u.usesysid
WHERE w.state IN ('Running', 'Executing')
ORDER BY running_seconds DESC;

-- 3. Queries waiting on locks
SELECT
    l.grantee,
    l.requester,
    l.relation,
    l.grantee_state,
    l.requester_state,
    l.requestor_query,
    l.grantee_query,
    date_diff('s', l.requester_start_time, SYSDATE) AS wait_seconds
FROM svl_lockwait l
ORDER BY wait_seconds DESC;

-- 4. Disk usage trend (identify tables growing too large)
SELECT
    trim(schema) AS schema_name,
    trim(name) AS table_name,
    sum(mbytes) AS total_mb,
    count(*) AS num_slices
FROM stv_diskusage d
JOIN svv_table_info t ON d.tbl = t.table_id
GROUP BY trim(schema), trim(name)
ORDER BY total_mb DESC
LIMIT 20;
```

### Principal-Level Insight

**Key system tables and views for monitoring:**
| View/Table | Purpose |
|---|---|
| `STL_QUERY` | Historical query log (persistent) |
| `SVL_QUERY_REPORT` | Formatted query report (includes query text) |
| `STV_WLM_QUERY_STATE` | Current WLM queue state |
| `SVL_WLM_QUERY_STATE` | Same, with query text |
| `STL_LOCKWAIT` / `SVL_LOCKWAIT` | Lock contention |
| `STV_DISKUSAGE` | Per-table disk usage per slice |
| `STL_RECLAIM_SPACE` | VACUUM progress |

**Principal-level monitoring strategy:**
1. **Automate monitoring:** Schedule queries to dump these system views into monitoring tables every hour
2. **Set thresholds:** Alert on queries >30 minutes, locks >5 minutes, disk >80%
3. **Capacity planning:** Track query volume, avg duration, and disk growth trends over time
4. **Use CloudWatch:** Redshift pushes metrics to CloudWatch (CPU, queries queued, disk, WLM queues)

### Interviewer Follow-Up

**Q: What's the difference between STL_ and STV_ tables?**
**A:** `STL_` tables are persistent system tables (like regular tables, stored on disk). `STV_` tables are system views that show current state (like memory views). STL tables survive cluster restarts; STV tables don't.

**Q: How do you track query performance trends over time?**
**A:** Create a materialized or regular monitoring table that captures query metrics periodically:
```sql
CREATE TABLE query_performance_history (
    capture_time TIMESTAMP DEFAULT GETDATE(),
    query_id INTEGER,
    user_name VARCHAR(128),
    duration_seconds INTEGER,
    rows_processed BIGINT,
    bytes_processed BIGINT
);

-- Run this hourly via a Lambda function or Airflow
INSERT INTO query_performance_history
SELECT 
    GETDATE(),
    q.query,
    u.usename,
    date_diff('s', q.starttime, q.endtime),
    q.rows,
    q.blocks_read * 8192
FROM svl_query_report q
JOIN pg_user u ON q.userid = u.usesysid
WHERE q.endtime >= SYSDATE - INTERVAL '1 hour';
```

---

## Q8. Implement a MERGE (Upsert) Pattern

**Scenario:** You have a dimension table `dim_customers` that needs to be updated from a staging table `staging_customers`. New customers should be inserted, and existing ones should be updated. The natural key is `customer_id`.

**Write the MERGE statement and explain its behavior.**

### Solution

```sql
MERGE INTO dim_customers AS target
USING staging_customers AS source
    ON target.customer_id = source.customer_id
WHEN MATCHED THEN
    UPDATE SET
        customer_name = source.customer_name,
        email = source.email,
        region = source.region,
        updated_at = GETDATE()
WHEN NOT MATCHED THEN
    INSERT (customer_id, customer_name, email, region, created_at, updated_at)
    VALUES (
        source.customer_id,
        source.customer_name,
        source.email,
        source.region,
        source.created_at,
        GETDATE()
    );
```

**Performance considerations for MERGE:**

```sql
-- For large tables, MERGE can be slow. Consider this batch approach:

-- 1. Find records to update
UPDATE dim_customers
SET customer_name = s.customer_name,
    email = s.email,
    region = s.region,
    updated_at = GETDATE()
FROM staging_customers s
WHERE dim_customers.customer_id = s.customer_id
  AND (dim_customers.customer_name != s.customer_name
       OR dim_customers.email != s.email
       OR dim_customers.region != s.region);

-- 2. Find records to insert
INSERT INTO dim_customers (customer_id, customer_name, email, region, created_at, updated_at)
SELECT s.customer_id, s.customer_name, s.email, s.region, s.created_at, GETDATE()
FROM staging_customers s
LEFT JOIN dim_customers d ON s.customer_id = d.customer_id
WHERE d.customer_id IS NULL;
```

### Principal-Level Insight

**MERGE vs. separate UPDATE + INSERT:**
1. **MERGE is atomic** — it's a single statement, reducing the chance of partial updates.
2. **MERGE can be slower** for very large tables because it locks the target table for the entire operation.
3. **The batch approach** (separate UPDATE + INSERT) gives you more control and can be optimized independently.
4. **For CDC pipelines:** Use MERGE with a staging table that receives incremental changes. The staging table is truncated after each merge.

**At scale (billions of rows):**
- MERGE on a 1B+ row table can take hours. Consider partitioning by update frequency.
- Use a CDC pipeline (Debezium → Kafka → Redshift) for real-time upserts instead of batch MERGE.
- For dimension tables, consider SCD Type 2 (slowly changing dimensions) with effective date ranges instead of overwriting.

### Interviewer Follow-Up

**Q: How do you handle SCD Type 2 in Redshift?**
**A:**
```sql
-- SCD Type 2 pattern: close out old records, insert new ones
-- 1. Mark existing records as inactive
UPDATE dim_customers
SET end_date = GETDATE(),
    is_current = FALSE
WHERE customer_id IN (
    SELECT s.customer_id
    FROM staging_customers s
    JOIN dim_customers d ON s.customer_id = d.customer_id
    WHERE d.is_current = TRUE
      AND (d.customer_name != s.customer_name
           OR d.email != s.email
           OR d.region != s.region)
);

-- 2. Insert new current records
INSERT INTO dim_customers (customer_id, customer_name, email, region, start_date, end_date, is_current, created_at)
SELECT s.customer_id, s.customer_name, s.email, s.region,
       GETDATE(), NULL, TRUE, GETDATE()
FROM staging_customers s
WHERE s.customer_id IN (
    SELECT s2.customer_id
    FROM staging_customers s2
    JOIN dim_customers d ON s2.customer_id = d.customer_id
    WHERE d.is_current = TRUE
      AND (d.customer_name != s2.customer_name
           OR d.email != s2.email
           OR d.region != s2.region)
);
```

---

## Q9. Design a VACUUM Strategy for a High-Write Workload

**Scenario:** Your `orders` table receives 1M new rows every minute through streaming ingestion. The table is 50B+ rows. VACUUM is running slowly and disk usage is high. Design a strategy to manage this.

### Solution

```sql
-- 1. Check current VACUUM status
SELECT 
    t.table_name,
    t.pct_used,
    t.empty_slots,
    t.total_slots,
    t.dead_tuples,
    t.live_tuples,
    t.sort_key_skew,
    t.dist_key_skew
FROM svv_table_info t
WHERE t.table_name = 'orders';

-- 2. Run VACUUM REINDEX to also rebuild sort key statistics
VACUUM FULL REINDEX orders;

-- 3. For high-write tables, use incremental VACUUM
VACUUM orders;  -- Without FULL, it only processes modified blocks
```

**Automated VACUUM strategy:**

```sql
-- Create a table to track VACUUM progress
CREATE TABLE vacuum_log (
    log_time TIMESTAMP DEFAULT GETDATE(),
    table_schema VARCHAR(128),
    table_name VARCHAR(128),
    dead_tuples INTEGER,
    live_tuples INTEGER,
    empty_slots BIGINT,
    total_slots BIGINT,
    pct_used DECIMAL(5,2)
);

-- Capture pre-vacuum state
INSERT INTO vacuum_log (table_schema, table_name, dead_tuples, live_tuples, empty_slots, total_slots, pct_used)
SELECT 
    schema_name, table_name, dead_tuples, live_tuples, 
    empty_slots, total_slots, pct_used
FROM svv_table_info
WHERE table_name = 'orders';

-- Run vacuum (via Lambda/Python script)
-- VACUUM orders;

-- Capture post-vacuum state
INSERT INTO vacuum_log (table_schema, table_name, dead_tuples, live_tuples, empty_slots, total_slots, pct_used)
SELECT 
    schema_name, table_name, dead_tuples, live_tuples, 
    empty_slots, total_slots, pct_used
FROM svv_table_info
WHERE table_name = 'orders';
```

**Production automation via Airflow/Python:**
```python
# Pseudocode for automated VACUUM scheduling
import redshift_connector

def should_vacuum(cursor):
    cursor.execute("""
        SELECT pct_used, dead_tuples, live_tuples
        FROM svv_table_info WHERE table_name = 'orders'
    """)
    row = cursor.fetchone()
    pct_used, dead, live = row
    
    # Vacuum if dead tuples > 10% of live tuples
    # or if disk usage is above threshold
    return (dead / max(live, 1)) > 0.10 or pct_used < 85

def run_vacuum_if_needed(conn):
    with conn.cursor() as cursor:
        if should_vacuum(cursor):
            cursor.execute("VACUUM orders")
            conn.commit()
```

### Principal-Level Insight

**VACUUM strategy for streaming workloads:**
1. **Frequency:** Run VACUUM more frequently for high-write tables (hourly or every few hours).
2. **Incremental vs Full:** Use incremental (no FULL keyword) for high-write tables. FULL VACUUM reorganizes the entire table and can take hours on 50B rows.
3. **Timing:** Schedule during low-usage periods. VACUUM shares cluster resources with queries.
4. **Streaming-specific:** Kinesis streaming ingestion creates dead tuples faster than batch loading. Consider a separate strategy:
   - Use a **write-heavy staging table** for streaming data
   - Batch commit to the main table less frequently (reduces dead tuples)
5. **Monitor `pct_used`:** Keep it above 80%. Below 80% means VACUUM needs to run.

**Alternative architecture for high-write scenarios:**
- **Kinesis Firehose → S3 → Periodic COPY to Redshift:** This reduces streaming dead tuples by batching inserts.
- **Partition the table by date:** VACUUM only affects partitions with changes.

### Interviewer Follow-Up

**Q: What's the impact of VACUUM on query performance?**
**A:** VACUUM acquires an ACCESS EXCLUSIVE lock during the re-index phase. Queries can still read during the delete phase. Plan VACUUM during maintenance windows. For high-availability, consider:
1. Run VACUUM on one node's data at a time (use `VACUUM` without `FULL`)
2. Use resize operations to temporarily add capacity during heavy VACUUM
3. Schedule VACUUM during off-peak hours

---

## Q10. Write a Query to Analyze Query Performance Using System Tables

**Scenario:** You need to identify the top 10 slowest queries from the last 24 hours, showing: query text, duration, rows processed, bytes processed, and the user who ran it.

### Solution

```sql
SELECT
    u.usename,
    q.query,
    q.pid,
    q.xid,
    q.starttime,
    q.endtime,
    date_diff('s', q.starttime, q.endtime) AS duration_seconds,
    q.rows AS rows_processed,
    q.blocks_read * 8192 AS bytes_read,
    q.command,
    q.error AS error_message,
    q.label
FROM stl_query q
JOIN pg_user u ON q.userid = u.usesysid
WHERE q.endtime >= SYSDATE - INTERVAL '24 hours'
  AND q.endtime IS NOT NULL    -- Only completed queries
  AND q.command NOT LIKE 'VACUUM%'  -- Exclude VACUUM queries
ORDER BY duration_seconds DESC
LIMIT 10;
```

**Enhanced analysis — query breakdown by step:**

```sql
-- Break down slow queries into their execution steps
SELECT
    q.query,
    qs.step,
    qs.operator,
    qs.nodes,
    qs.starttime,
    qs.endtime,
    date_diff('ms', qs.starttime, qs.endtime) AS duration_ms,
    qs.rows AS rows_processed
FROM stl_query q
JOIN stl_scan qs ON q.query = qs.query
WHERE q.query = 12345  -- Replace with the slow query ID
ORDER BY qs.step, qs.operator;
```

**Top tables by scan volume:**

```sql
-- Which tables are being scanned most (by bytes)?
SELECT
    t.schema_name,
    t.table_name,
    COUNT(*) AS scan_count,
    SUM(s.blocks) * 8192 AS total_bytes_scanned,
    SUM(s.rows) AS total_rows_scanned
FROM stl_scan s
JOIN svv_table_info t ON s.tbl = t.table_id
WHERE s.query IN (
    SELECT query FROM stl_query
    WHERE endtime >= SYSDATE - INTERVAL '24 hours'
      AND endtime IS NOT NULL
)
GROUP BY t.schema_name, t.table_name
ORDER BY total_bytes_scanned DESC
LIMIT 20;
```

### Principal-Level Insight

**System tables you MUST know for Principal interviews:**

| Category | Tables/Views | What to Query |
|---|---|---|
| Query history | `STL_QUERY` | Duration, status, user |
| Query details | `STL_SCAN` | Per-step breakdown, table scans |
| WLM | `STL_WLM_QUERY` | Queue time, service class |
| Locks | `STL_LOCKWAIT` | Lock contention |
| Disk | `STV_DISKUSAGE` | Per-table space usage |
| Compression | `SVV_TABLE_INFO` | Compression effectiveness |
| MV refresh | `SVV_MV_REFRESH`, `STV_MV_STATS` | Materialized view status |
| Connection log | `STL_CONNECTIONLOG` | Who connected when |

### Interviewer Follow-Up

**Q: STL_QUERY rows are truncated. How do you keep query history longer?**
**A:** Create a historical table and periodically dump `STL_QUERY` into it:
```sql
CREATE TABLE query_history AS
SELECT *, GETDATE() AS captured_at
FROM stl_query;

-- Run this daily to preserve history before STL_QUERY auto-truncates
INSERT INTO query_history
SELECT *, GETDATE() FROM stl_query
WHERE endtime >= SYSDATE - INTERVAL '1 day';
```

---

## Q11. Design a Data Sharing Solution Between Redshift Clusters

**Scenario:** Your company has two Redshift clusters: `analytics-prod` (producer) and `partner-analytics` (consumer). You need to share the `customer_metrics` table with the partner cluster without copying data. The shared data should be read-only and refreshed automatically when the producer updates the source table.

**Set up data sharing.**

### Solution

```sql
-- === ON THE PRODUCER CLUSTER (analytics-prod) ===

-- 1. Create a database to share
CREATE DATABASE shared_customer_metrics;

-- 2. Create a table in the shared database (or add an existing one)
CREATE TABLE shared_customer_metrics.customer_metrics AS
SELECT * FROM analytics.customer_metrics;

-- 3. Create a share
CREATE SHARE customer_metrics_share;

-- 4. Add the database to the share
ALTER SHARE customer_metrics_share ADD DATABASE shared_customer_metrics;

-- 5. Authorize the consumer account (AWS account ID of partner-analytics)
ALTER SHARE customer_metrics_share ADD ACCOUNTS ('987654321098');

-- === ON THE CONSUMER CLUSTER (partner-analytics) ===

-- 6. Create a database from the share
CREATE DATABASE partner_metrics FROM SHARE customer_metrics_share
OF ACCOUNT '123456789012';

-- 7. Query the shared data (it's read-only on the consumer side)
SELECT * FROM partner_metrics.shared_customer_metrics.customer_metrics
WHERE region = 'US'
LIMIT 100;
```

**For automatic refresh with upstream changes:**

```sql
-- On the producer: use a materialized view that auto-refreshes
CREATE MATERIALIZED VIEW shared_customer_metrics.customer_metrics_mv
AUTO REFRESH yes
AS SELECT * FROM analytics.customer_metrics;

-- Add the materialized view's database to the share
ALTER SHARE customer_metrics_share ADD DATABASE shared_customer_metrics;
```

### Principal-Level Insight

**Data Sharing considerations:**
1. **No data copying:** Data sharing uses pointer-based access. The consumer reads directly from the producer's storage layer. Zero data duplication.
2. **Performance:** Queries on shared data go through the producer's compute nodes. Query performance depends on the producer's cluster size.
3. **Security:** You control exactly which tables and which AWS accounts get access. The producer retains ownership.
4. **Cross-region:** Data sharing works across regions, but latency may be higher.
5. **Cost:** Producer pays for compute used by consumer queries. Consumer pays for their own compute.

**When to use data sharing vs. other options:**
| Scenario | Approach |
|---|---|
| Share with external partners | Data Sharing (recommended) |
| Share within same account | Cross-cluster queries or Spectrum |
| Share with on-prem systems | UNLOAD to S3 + Spectrum |
| Real-time sharing | Data Sharing with auto-refresh MV |

### Interviewer Follow-Up

**Q: What are the limitations of Redshift Data Sharing?**
**A:**
- Consumer queries run on the producer's cluster (consumes producer compute)
- No write access on consumer side (read-only)
- Shared data must be in a dedicated database
- Cannot share individual rows/columns — table-level granularity only
- Schema changes on producer (ALTER TABLE) require consumer to refresh the database connection

---

## Q12. Write a Query to Detect Anomalies in Data Quality

**Scenario:** You need to monitor data quality for the `orders` table. Write queries that detect:
1. Duplicate order IDs
2. Negative amounts
3. Orders with NULL required fields
4. Amounts that deviate significantly from the average (>5 standard deviations)
5. Missing foreign keys (order references non-existent customer)

### Solution

```sql
-- 1. Duplicate order IDs
SELECT order_id, COUNT(*) AS occurrences
FROM orders
GROUP BY order_id
HAVING COUNT(*) > 1;

-- 2. Negative or zero amounts
SELECT order_id, amount, order_date
FROM orders
WHERE amount <= 0;

-- 3. NULL in required fields
SELECT 
    order_id,
    CASE WHEN customer_id IS NULL THEN 'customer_id' END AS null_field,
    CASE WHEN order_date IS NULL THEN 'order_date' END AS null_field_2,
    CASE WHEN product_id IS NULL THEN 'product_id' END AS null_field_3,
    CASE WHEN quantity IS NULL THEN 'quantity' END AS null_field_4
FROM orders
WHERE customer_id IS NULL
   OR order_date IS NULL
   OR product_id IS NULL
   OR quantity IS NULL;

-- 4. Statistical anomalies (amounts > 5 standard deviations from mean)
WITH stats AS (
    SELECT 
        AVG(amount) AS mean_amount,
        STDDEV(amount) AS stddev_amount
    FROM orders
)
SELECT o.order_id, o.amount, s.mean_amount, s.stddev_amount,
       (o.amount - s.mean_amount) / s.stddev_amount AS z_score
FROM orders o, stats s
WHERE ABS((o.amount - s.mean_amount) / NULLIF(s.stddev_amount, 0)) > 5;

-- 5. Missing foreign keys (orphaned orders)
SELECT o.order_id, o.customer_id, o.order_date
FROM orders o
LEFT JOIN customers c ON o.customer_id = c.customer_id
WHERE c.customer_id IS NULL;
```

**Automated data quality dashboard:**

```sql
-- Create a view that aggregates all quality metrics
CREATE VIEW data_quality_report AS
SELECT
    'duplicate_order_ids' AS check_name,
    COUNT(*) AS issue_count,
    ROUND(100.0 * COUNT(*) / (SELECT COUNT(*) FROM orders), 2) AS pct_of_total
FROM (
    SELECT order_id FROM orders GROUP BY order_id HAVING COUNT(*) > 1
) d
UNION ALL
SELECT 'negative_amounts', COUNT(*),
       ROUND(100.0 * COUNT(*) / (SELECT COUNT(*) FROM orders), 2)
FROM orders WHERE amount <= 0
UNION ALL
SELECT 'null_required_fields', COUNT(*),
       ROUND(100.0 * COUNT(*) / (SELECT COUNT(*) FROM orders), 2)
FROM orders
WHERE customer_id IS NULL OR order_date IS NULL
   OR product_id IS NULL OR quantity IS NULL
UNION ALL
SELECT 'orphaned_orders', COUNT(*),
       ROUND(100.0 * COUNT(*) / (SELECT COUNT(*) FROM orders), 2)
FROM orders o
LEFT JOIN customers c ON o.customer_id = c.customer_id
WHERE c.customer_id IS NULL;

-- Query the dashboard
SELECT * FROM data_quality_report;
```

### Principal-Level Insight

**Production data quality strategy:**
1. **Run quality checks at ingestion time** (in the staging phase), not on production tables.
2. **Automate:** Schedule quality checks via Airflow/EventBridge → Lambda → Redshift Data API.
3. **Set thresholds:** Alert when issue count exceeds a threshold (e.g., >100 duplicates, >0.1% orphaned orders).
4. **Quarantine bad data:** Route failing rows to a quarantine table for manual review.
5. **Track trends:** Store daily quality metrics to detect degradation over time.

**At scale considerations:**
- Statistical anomaly detection (z-score) on 50B rows requires careful handling. Use approximate aggregations or sample-based approaches.
- Redshift's `APPROX_COUNT_DISTINCT` and `APPROX_PERCENTILE` can help with large-scale statistical analysis.
- For real-time quality monitoring on streaming data, use AWS Glue Data Quality or custom Lambda functions before data reaches Redshift.

### Interviewer Follow-Up

**Q: How do you handle data quality in a CDC pipeline?**
**A:** Implement quality checks at each layer:
1. **Source → Kafka:** Schema validation in the connector (e.g., Debezium schema enforcement)
2. **Kafka → Staging:** Record-level validation during COPY (use MAXERROR to capture bad records)
3. **Staging → Production:** Business rule validation before MERGE (referential integrity, range checks)
4. **Production:** Periodic spot checks for consistency

---
## Q13. Design a Materialized View Strategy for a Star Schema

**Scenario:** You have a star schema with:
- Fact: `order_items` (100B rows)
- Dimensions: `dim_customers` (50M rows), `dim_products` (1M rows), `dim_dates` (10K rows), `dim_stores` (10K rows)

Top query patterns:
1. Daily sales by store and product category
2. Monthly customer retention by region
3. Year-over-year revenue by product line

**Design materialized views to support these patterns.**

### Solution

```sql
-- MV 1: Daily sales by store and product category
CREATE MATERIALIZED VIEW mv_daily_sales_by_store_category
AUTO REFRESH yes
AS
SELECT
    d.sale_date,
    s.store_id,
    s.store_name,
    s.region,
    p.category_id,
    p.category_name,
    COUNT(oi.item_id) AS total_items,
    SUM(oi.quantity) AS total_quantity,
    SUM(oi.line_amount) AS total_revenue,
    AVG(oi.line_amount) AS avg_line_amount
FROM order_items oi
JOIN dim_dates d ON oi.date_id = d.date_id
JOIN dim_stores s ON oi.store_id = s.store_id
JOIN dim_products p ON oi.product_id = p.product_id
GROUP BY d.sale_date, s.store_id, s.store_name, s.region,
         p.category_id, p.category_name;

-- MV 2: Monthly customer retention by region
CREATE MATERIALIZED VIEW mv_monthly_customer_retention
AUTO REFRESH yes
AS
WITH customer_months AS (
    SELECT
        c.customer_id,
        c.region,
        DATE_TRUNC('month', o.order_date)::DATE AS order_month
    FROM orders o
    JOIN dim_customers c ON o.customer_id = c.customer_id
    GROUP BY c.customer_id, c.region, DATE_TRUNC('month', o.order_date)::DATE
)
SELECT
    region,
    order_month,
    COUNT(DISTINCT customer_id) AS active_customers,
    COUNT(DISTINCT CASE 
        WHEN customer_id IN (
            SELECT customer_id FROM customer_months cm2 
            WHERE cm2.order_month = order_month - INTERVAL '1 month'
        ) THEN customer_id 
    END) AS returning_customers
FROM customer_months
GROUP BY region, order_month;

-- MV 3: Year-over-year revenue by product line
CREATE MATERIALIZED VIEW mv_yoy_revenue_by_product_line
AUTO REFRESH yes
AS
SELECT
    p.product_line,
    EXTRACT(YEAR FROM d.sale_date) AS sale_year,
    EXTRACT(MONTH FROM d.sale_date) AS sale_month,
    COUNT(oi.item_id) AS total_items,
    SUM(oi.line_amount) AS total_revenue
FROM order_items oi
JOIN dim_dates d ON oi.date_id = d.date_id
JOIN dim_products p ON oi.product_id = p.product_id
GROUP BY p.product_line, EXTRACT(YEAR FROM d.sale_date), EXTRACT(MONTH FROM d.sale_date);
```

**Query against the MVs:**

```sql
-- Pattern 1: Daily sales for a specific store
SELECT sale_date, category_name, total_revenue
FROM mv_daily_sales_by_store_category
WHERE store_id = 1234 AND sale_date >= '2024-01-01'
ORDER BY sale_date;

-- Pattern 3: YoY comparison
SELECT 
    product_line,
    sale_year,
    SUM(total_revenue) AS yearly_revenue
FROM mv_yoy_revenue_by_product_line
WHERE sale_year IN (2023, 2024)
GROUP BY product_line, sale_year
ORDER BY product_line, sale_year;
```

### Principal-Level Insight

**MV strategy at scale:**
1. **Granularity choice:** The MV aggregation level determines both performance and storage. Daily granularity is a good balance for most operational dashboards.
2. **Auto-refresh cost:** With 100B rows in `order_items`, every INSERT/COPY triggers MV refresh. For high-volume batch loads, consider:
   - Disabling auto-refresh during large batch loads
   - Running manual refresh after the load completes
   - Using incremental refresh where supported
3. **Query rewrite:** Redshift automatically rewrites matching queries to use MVs. Use `SVV_MV_SUMMARY` to check which queries are being rewritten:
   ```sql
   SELECT mv_name, query_count, rewritten_query_count
   FROM svv_mv_summary;
   ```
4. **MV size vs benefit:** At 100B rows, a fully aggregated MV at daily granularity with 10K stores and 100 categories = ~3.65B rows/year. Still large but much smaller than the source.

### Interviewer Follow-Up

**Q: How do you know if an MV is being used?**
**A:**
```sql
-- Check MV usage statistics
SELECT mv_name, query_count, rewritten_query_count, 
       rewritten_query_count * 100.0 / NULLIF(query_count, 0) AS rewrite_pct
FROM svv_mv_summary
ORDER BY query_count DESC;

-- Check MV refresh status
SELECT mv_name, refresh_status, last_refresh, next_refresh,
       refresh_type, refresh_start_time, refresh_end_time
FROM svv_mv_refresh;
```

---

## Q14. Implement Column-Level Encryption with IAM Authentication

**Scenario:** You need to:
1. Enable IAM authentication for Redshift
2. Encrypt a sensitive column (`ssn`) in the `employees` table using column-level encryption
3. Restrict access so only the `hr_admin` group can see the SSN

**Implement this security architecture.**

### Solution

```sql
-- 1. Enable IAM authentication on the cluster (via AWS Console or CLI)
-- aws redshift modify-cluster-configuration \
--     --cluster-identifier my-cluster \
--     --iam-database-auth-enable

-- 2. Create a master key in KMS (AWS CLI)
-- aws kms create-key --description "Redshift Column Encryption Key"

-- 3. Enable encryption on the table with a KMS key
ALTER TABLE employees ENCRYPT;

-- Note: Redshift does not support true "column-level encryption" like some databases.
-- Instead, use encryption at rest + view-based access control:

-- 4. Create a view that excludes sensitive columns for non-HR users
CREATE VIEW employees_public AS
SELECT employee_id, first_name, last_name, department, hire_date
FROM employees;  -- No SSN, no salary

-- 5. Create a view that includes sensitive columns for HR
CREATE VIEW employees_hr AS
SELECT * FROM employees;

-- 6. Set up IAM-based authentication
-- Create IAM policy for Redshift access
-- {
--     "Version": "2012-10-17",
--     "Statement": [
--         {
--             "Effect": "Allow",
--             "Action": [
--                 "redshift:GetClusterCredentials"
--             ],
--             "Resource": "arn:aws:redshift:us-east-1:123456789:db:my-cluster/dbmasteruser"
--         }
--     ]
-- }

-- 7. Use IAM DB auth in your connection string
-- postgresql://aws-temp-user:token@my-cluster.amazonaws.com:5439/dev

-- 8. Grant permissions
CREATE GROUP hr_admin;
GRANT SELECT ON employees TO GROUP hr_admin;
GRANT SELECT ON employees_hr TO GROUP hr_admin;
GRANT SELECT ON employees_public TO PUBLIC;
REVOKE SELECT ON employees FROM PUBLIC;
```

### Principal-Level Insight

**Important distinction:** Redshift does NOT support column-level encryption (like TDE with column-level keys). Instead:
1. **Encryption at rest** applies to the entire table (using KMS)
2. **Column-level security** is achieved through views + grants
3. **IAM authentication** provides temporary credentials instead of permanent passwords

**Security layers for sensitive data:**
| Layer | Mechanism | Purpose |
|---|---|---|
| Network | VPC, security groups | Restrict network access |
| Authentication | IAM DB auth, LDAP | Control who can connect |
| Authorization | Grants on views | Control what data is visible |
| Encryption at rest | KMS | Encrypt all data on disk |
| Audit | STL_CONNECTIONLOG, CloudTrail | Track access patterns |

### Interviewer Follow-Up

**Q: Can you encrypt just one column in Redshift?**
**A:** No. Redshift encryption is table-level (encryption at rest using KMS). For true column-level encryption, you must encrypt the data in the application layer before inserting, or store it in a separate encrypted table and join via view.

---

## Q15. Design a CDC Pipeline from PostgreSQL to Redshift

**Scenario:** A PostgreSQL database with an `orders` table needs real-time changes replicated to Redshift. Changes must be captured within seconds and applied as upserts. Design the architecture and write the Redshift-side logic.

### Solution

**Architecture:**
```
PostgreSQL → Debezium (CDC) → Kafka → Kafka Connect → S3 → Redshift COPY
                                                                    ↓
                                                              Staging Table
                                                                    ↓
                                                               MERGE into Production
```

**Redshift-side implementation:**

```sql
-- 1. Create staging table (matches CDC payload structure)
CREATE TABLE staging_orders_cdc (
    _op CHAR(1) NOT NULL,          -- 'c' create, 'u' update, 'd' delete
    _ts_ts BIGINT NOT NULL,        -- timestamp from CDC
    order_id BIGINT,
    customer_id BIGINT,
    order_date DATE,
    product_id BIGINT,
    quantity INTEGER,
    amount DECIMAL(18,2),
    store_id INTEGER,
    created_at TIMESTAMP
);

-- 2. Production table (from Q1)
CREATE TABLE orders (
    order_id     BIGINT     NOT NULL,
    customer_id  BIGINT     NOT NULL,
    order_date   DATE       NOT NULL,
    product_id   BIGINT     NOT NULL,
    quantity     INTEGER    NOT NULL,
    amount       DECIMAL(18,2) NOT NULL,
    store_id     INTEGER    NOT NULL,
    created_at   TIMESTAMP  NOT NULL DEFAULT GETDATE(),
    updated_at   TIMESTAMP  NOT NULL DEFAULT GETDATE(),
    is_deleted   BOOLEAN    DEFAULT FALSE
)
DISTKEY(customer_id)
SORTKEY(order_date, store_id);

-- 3. Apply CDC changes (run this after each COPY from S3)
-- Process deletes first
UPDATE orders
SET is_deleted = TRUE, updated_at = GETDATE()
WHERE order_id IN (
    SELECT order_id FROM staging_orders_cdc WHERE _op = 'd'
);

-- Process updates
UPDATE orders
SET customer_id = s.customer_id,
    order_date = s.order_date,
    product_id = s.product_id,
    quantity = s.quantity,
    amount = s.amount,
    store_id = s.store_id,
    updated_at = GETDATE()
FROM staging_orders_cdc s
WHERE orders.order_id = s.order_id AND s._op = 'u';

-- Process inserts
INSERT INTO orders (order_id, customer_id, order_date, product_id, quantity, amount, store_id, created_at, updated_at)
SELECT order_id, customer_id, order_date, product_id, quantity, amount, store_id, 
       COALESCE(created_at, GETDATE()), GETDATE()
FROM staging_orders_cdc
WHERE _op = 'c';

-- 4. Track CDC processing
CREATE TABLE cdc_processing_log (
    batch_id BIGINT GENERATED BY DEFAULT AS IDENTITY,
    processed_at TIMESTAMP DEFAULT GETDATE(),
    records_inserted INTEGER,
    records_updated INTEGER,
    records_deleted INTEGER,
    source_max_ts BIGINT
);

-- 5. Clean up staging
TRUNCATE staging_orders_cdc;
```

### Principal-Level Insight

**CDC at scale — production considerations:**
1. **Latency:** Debezium → Kafka provides sub-second change detection. The Kafka → S3 → Redshift path adds 1-5 minutes depending on batch size.
2. **Exactly-once semantics:** Use idempotent MERGE logic. Re-running the same batch should produce the same result.
3. **Ordering:** CDC events must be applied in order. Use the `_ts_ts` timestamp and process events in chronological order.
4. **Schema evolution:** Debezium handles schema changes in Kafka. Ensure the staging table schema matches the latest CDC payload.
5. **Backpressure:** If Redshift is slow to apply CDC, the staging table accumulates. Monitor staging table size and apply frequency.

**Alternative CDC patterns:**
| Pattern | Latency | Complexity | Cost |
|---|---|---|---|
| Debezium → Kafka → Redshift (direct) | Seconds | Medium | High (Kafka + Redshift) |
| Debezium → Kafka → S3 → Redshift | Minutes | Low | Low |
| AWS DMS → Redshift | Minutes | Low | Medium |
| Fivetran / Airbyte | Minutes | Very Low | High (SaaS) |

### Interviewer Follow-Up

**Q: How do you handle CDC for tables with no primary key?**
**A:** Without a primary key, Debezium cannot distinguish updates from inserts/deletes reliably. Options:
1. Add a surrogate key to the source table
2. Use `relational` key configuration in Debezium to use all columns as the key (inefficient)
3. Use full table snapshot + diff approach instead of CDC

---

## Q16. Optimize a Complex Window Function Query

**Scenario:** You need to calculate running totals, moving averages, and rank orders by amount within each customer, partitioned by month.

```sql
-- Original slow query (30+ minutes on 50B rows)
SELECT
    customer_id,
    order_date,
    amount,
    SUM(amount) OVER (PARTITION BY customer_id, DATE_TRUNC('month', order_date) ORDER BY order_date) AS monthly_running_total,
    AVG(amount) OVER (PARTITION BY customer_id ORDER BY order_date ROWS BETWEEN 29 PRECEDING AND CURRENT ROW) AS moving_avg_30,
    RANK() OVER (PARTITION BY customer_id, DATE_TRUNC('month', order_date) ORDER BY amount DESC) AS amount_rank
FROM orders
WHERE order_date >= '2024-01-01'
ORDER BY customer_id, order_date;
```

**Optimize this query.**

### Solution

**Step 1: Materialize the aggregation at a coarser level first**

```sql
-- Create a monthly aggregation materialized view
CREATE MATERIALIZED VIEW mv_customer_monthly_orders
AUTO REFRESH yes
AS
SELECT
    customer_id,
    DATE_TRUNC('month', order_date)::DATE AS order_month,
    order_date,
    amount,
    COUNT(*) OVER (PARTITION BY customer_id, DATE_TRUNC('month', order_date)::DATE) AS monthly_order_count
FROM orders
WHERE order_date >= '2024-01-01';
```

**Step 2: Rewrite the query to use pre-aggregated data**

```sql
-- Optimized query using a CTE with pre-aggregated monthly data
WITH customer_monthly AS (
    SELECT
        customer_id,
        order_month,
        order_date,
        amount,
        SUM(amount) OVER (
            PARTITION BY customer_id, order_month 
            ORDER BY order_date
            ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
        ) AS monthly_running_total,
        RANK() OVER (
            PARTITION BY customer_id, order_month 
            ORDER BY amount DESC
        ) AS amount_rank
    FROM orders
    WHERE order_date >= '2024-01-01'
),
moving_avg_calc AS (
    SELECT
        customer_id,
        order_date,
        amount,
        monthly_running_total,
        amount_rank,
        AVG(amount) OVER (
            PARTITION BY customer_id 
            ORDER BY order_date 
            ROWS BETWEEN 29 PRECEDING AND CURRENT ROW
        ) AS moving_avg_30
    FROM customer_monthly
)
SELECT
    customer_id,
    order_date,
    amount,
    monthly_running_total,
    moving_avg_30,
    amount_rank
FROM moving_avg_calc
ORDER BY customer_id, order_date;
```

**Step 3: Ensure proper distribution and sorting**

```sql
-- The query benefits from DISTKEY(customer_id) because:
-- 1. Window functions partition by customer_id → data is already on the right node
-- 2. SORTKEY(order_date) → window frames are in order, no sort needed

-- Verify with EXPLAIN
EXPLAIN
-- (the above query)
-- Look for: NO SORT steps indicate data is already in the right order
```

### Principal-Level Insight

**Window function optimization in Redshift:**
1. **Distribution key alignment:** If the window function's PARTITION BY column matches the DISTKEY, the computation happens locally on each node. Otherwise, data must be redistributed.
2. **Sort key alignment:** If the ORDER BY in the window matches the table's sort key, Redshift avoids an extra sort step. This is critical for large tables.
3. **Frame size:** `ROWS BETWEEN 29 PRECEDING AND CURRENT ROW` is more efficient than `RANGE` for fixed-size moving windows.
4. **Materialize intermediate results:** For complex window queries, use CTEs or temporary tables to materialize intermediate aggregations.
5. **Consider approximation:** For very large datasets, `APPROX_PERCENTILE` and `APPROX_COUNT_DISTINCT` can replace exact calculations.

**Performance comparison:**
| Approach | Estimated time (50B rows, 1 year data) |
|---|---|
| Original query | 30+ minutes |
| With aligned DISTKEY/SORTKEY | 15-20 minutes |
| With pre-aggregated MV | 2-5 minutes |
| With materialized monthly data | Seconds |

### Interviewer Follow-Up

**Q: What's the difference between RANGE and ROWS in window functions?**
**A:** `ROWS` refers to physical row offsets (e.g., 29 preceding rows). `RANGE` refers to logical value ranges (e.g., all rows within 30 days before the current row). `ROWS` is faster and more predictable. `RANGE` can produce varying frame sizes depending on data distribution.

---

## Q17. Write a Query to Compare Compression Efficiency Across Tables

**Scenario:** You have 50+ tables in your analytics schema. Write a query to identify tables where compression is suboptimal and could be improved.

### Solution

```sql
-- Compression efficiency analysis
SELECT
    ti.schema_name,
    ti.table_name,
    ti.mbytes AS total_mb,
    ti.numrows AS total_rows,
    ROUND(ti.mbytes * 1024.0 / NULLIF(ti.numrows, 0), 2) AS bytes_per_row,
    COUNT(*) AS num_columns,
    SUM(CASE WHEN ci.encoding != 'raw' THEN 1 ELSE 0 END) AS encoded_columns,
    ROUND(100.0 * SUM(CASE WHEN ci.encoding != 'raw' THEN 1 ELSE 0 END) / NULLIF(COUNT(*), 0), 1) AS pct_encoded
FROM svv_table_info ti
JOIN svv_column_info ci ON ti.table_id = ci.table_id
WHERE ti.schema_name = 'analytics'
GROUP BY ti.schema_name, ti.table_name, ti.mbytes, ti.numrows
ORDER BY bytes_per_row DESC;
```

**Drill into individual column compression:**

```sql
-- Check compression for a specific table
SELECT
    column_name,
    column_type,
    encoding,
    max_varlena,
    avg_compression_ratio,
    numbytes
FROM pg_table_def
WHERE tablename = 'orders'
ORDER BY numbytes DESC;
```

**Automate compression analysis with ALTER TABLE:**

```sql
-- For columns still using 'raw' encoding, suggest compression
-- Redshift's ALTER TABLE ... ALTER COLUMN ... ENCODE AUTO 
-- can automatically choose the best encoding

-- Example: change raw encoding to auto
ALTER TABLE orders ALTER COLUMN customer_name ENCODE BYTE2;
ALTER TABLE orders ALTER COLUMN created_at ENCODE LZO;
```

### Principal-Level Insight

**Compression matters at scale:**
- At 50B rows, a 2x compression improvement saves terabytes of storage and significantly speeds up queries (less data to scan).
- Redshift auto-selects compression during COPY with `AUTO` encoding, but you can fine-tune:
  - **BYTEDICT / BYTE2:** Good for low-cardinality strings (regions, status codes)
  - **DELTA:** Good for sequential integers or timestamps
  - **DELTA32K:** Good for sequential data with larger ranges
  - **LZO:** General purpose, works well for most data
  - **ZSTD:** Best compression ratio, more CPU overhead (newer clusters)
  - **RUNLENGTH:** Good for repeated values

### Interviewer Follow-Up

**Q: How do you change compression on a large table without downtime?**
**A:** You can use `ALTER TABLE ... ALTER COLUMN ... ENCODE` without downtime. Redshift processes this in the background. For very large tables, do it during off-peak hours and one column at a time.

---

## Q18. Implement a Backup and Point-in-Time Recovery Strategy

**Scenario:** Your production Redshift cluster must support point-in-time recovery to any point in the last 35 days. Write the AWS CLI commands and SQL queries to set this up and verify it works.

### Solution

**AWS CLI setup:**

```bash
# 1. Enable automated backups with 35-day retention
aws redshift modify-cluster-parameter-group \
    --cluster-identifier my-analytic-cluster \
    --node-type dc2.large \
    --automated-snapshot-schedule "cron(0 2 ? * MON-FRI *)" \
    --snapshot-schedule-identifier "daily-backup-schedule"

# 2. Create a snapshot schedule (daily at 2 AM UTC)
aws redshift create-scheduled-action \
    --scheduled-action-name "daily-snapshot" \
    --schedule "cron(0 2 ? * MON-FRI *)" \
    --scheduled-action-target '{
        "SnapshotClusterConfiguration": {
            "SourceClusterIdentifier": "my-analytic-cluster",
            "TargetSnapshotIdentifier": "automated-snapshot-{timestamp}"
        }
    }'

# 3. Take a manual snapshot (for before-major-changes)
aws redshift create-cluster-snapshot \
    --cluster-identifier my-analytic-cluster \
    --snapshot-identifier "pre-migration-$(date +%Y%m%d)"

# 4. Verify backup retention period
aws redshift describe-clusters \
    --cluster-identifier my-analytic-cluster \
    --query "Clusters[0].BackupRetentionPeriod"
```

**SQL-side verification and recovery:**

```sql
-- 1. Check when the last snapshot was taken
SELECT * FROM svl_snapshot_info;

-- 2. List all snapshots for this cluster (AWS CLI)
-- aws redshift describe-cluster-snapshots --cluster-identifier my-analytic-cluster

-- 3. Point-in-time recovery (AWS CLI, not SQL)
-- aws redshift restore-from-cluster-snapshot \
--     --source-cluster-identifier my-analytic-cluster \
--     --target-cluster-identifier my-analytic-cluster-restored \
--     --snapshot-identifier "automated-snapshot-20240101" \
--     --node-type dc2.large \
--     --master-username admin \
--     --master-user-password ***** \
--     --cluster-type multi-node \
--     --number-of-nodes 4

-- 4. Verify restored data
SELECT COUNT(*) FROM orders;
SELECT MAX(order_date) FROM orders;
```

**Automated backup testing (monthly):**

```python
# Pseudocode: automated recovery test
import boto3

def test_recovery():
    redshift = boto3.client('redshift')
    
    # Create a temporary cluster from the latest snapshot
    response = redshift.restore_from_cluster_snapshot(
        SourceClusterIdentifier='my-analytic-cluster',
        TargetClusterIdentifier='recovery-test-cluster',
        SnapshotIdentifier='latest-snapshot',
        NodeType='dc2.large',
        MasterUsername='admin',
        MasterUserPassword='***',
        ClusterType='single-node',  # Use single node for testing
        Tags=[{'Key': 'purpose', 'Value': 'recovery-test'}]
    )
    
    # Wait for cluster to be available
    # Connect and verify data integrity
    # Drop test cluster when done
    redshift.delete_cluster(ClusterIdentifier='recovery-test-cluster', SkipFinalClusterSnapshot=True)
```

### Principal-Level Insight

**Backup strategy for Principal-level:**
1. **Automated snapshots:** Enable with appropriate retention (35 days max for automated).
2. **Manual snapshots:** Take before any schema change, data migration, or major configuration change.
3. **Cross-region backup:** Use snapshot copy to another region for disaster recovery:
   ```bash
   aws redshift modify-cluster-snapshot-copy-status \
       --cluster-identifier my-analytic-cluster \
       --snapshot-copy-grant-name "cross-region-copy" \
       --destination-region us-west-2 \
       --enable
   ```
4. **Test recovery regularly:** Run a recovery test monthly. Unverified backups are not backups.
5. **Encryption:** Ensure cluster encryption is enabled. Snapshots of encrypted clusters are automatically encrypted.

**RTO/RPO considerations:**
| Strategy | RTO | RPO |
|---|---|---|
| Automated snapshots (hourly) | ~30 min restore | 1 hour |
| Manual snapshots | ~30 min restore | Since last manual snapshot |
| Cross-region snapshots | 1-2 hours (cross-region) | Since last snapshot |
| Continuous backup (DC2) | Minutes | Near-zero |

### Interviewer Follow-Up

**Q: What's the difference between a snapshot and a clone?**
**A:** A snapshot is a point-in-time copy stored in S3. A clone is an instantaneous, read-write copy of a cluster that shares the same underlying storage until diverged. Clones are for testing/development; snapshots are for backup/recovery.

---
## Q19. Design a Cost Optimization Strategy for a Redshift Cluster

**Scenario:** Your Redshift cluster costs $15K/month but utilization is low during off-peak hours. The cluster is a 16-node RA3.8xlarge. Analyze costs and propose an optimization plan.

### Solution

**Step 1: Analyze current usage patterns**
```sql
-- Query volume by hour of day
SELECT
    EXTRACT(HOUR FROM starttime) AS hour_of_day,
    COUNT(*) AS query_count,
    AVG(date_diff('s', starttime, endtime)) AS avg_duration_seconds,
    SUM(blocks_read) * 8192 AS total_bytes_scanned
FROM stl_query
WHERE starttime >= SYSDATE - INTERVAL '30 days'
  AND command NOT LIKE 'VACUUM%'
GROUP BY EXTRACT(HOUR FROM starttime)
ORDER BY hour_of_day;

-- WLM queue depth by hour
SELECT
    EXTRACT(HOUR FROM start_time) AS hour_of_day,
    COUNT(*) AS queued_queries,
    AVG(date_diff('s', start_time, run_time)) AS avg_queue_time_seconds
FROM svl_wlm_query_state
WHERE start_time >= SYSDATE - INTERVAL '30 days'
GROUP BY EXTRACT(HOUR FROM start_time)
ORDER BY hour_of_day;
```

**Step 2: Identify optimization opportunities**

```sql
-- Top 20 queries by bytes scanned (inefficient queries)
SELECT
    u.usename,
    q.query,
    q.blocks_read * 8192 AS bytes_scanned,
    q.rows AS rows_returned,
    (q.blocks_read * 8192) * 1.0 / NULLIF(q.rows, 0) AS bytes_per_row
FROM stl_query q
JOIN pg_user u ON q.userid = u.usesysid
WHERE q.endtime >= SYSDATE - INTERVAL '7 days'
ORDER BY bytes_scanned DESC
LIMIT 20;

-- Tables with poor compression efficiency
SELECT
    schema_name,
    table_name,
    pct_used,
    total_bytes,
    used_bytes,
    compression_ratio
FROM svv_table_info
ORDER BY compression_ratio ASC;
```

**Step 3: Optimization plan**

```
1. RIGHT-SIZE:
   - If avg CPU < 30% during peak hours, downsize from 8xlarge to 4xlarge
   - If peak hours are 10AM-6PM only, use resize during off-peak
   - Consider Concurrency Scaling for bursty workloads

2. CONURRENCY SCALING:
   - Enable for ad-hoc BI queries (auto-scales up for queued queries)
   - Cost: ~$1.50/node-hour for scaling reads (cheaper than idle nodes)
   - Keeps base cluster small; scales up on demand

3. SCHEDULED RESIZE:
   - 16 nodes during peak (9AM-6PM Mon-Fri)
   - 4 nodes during off-peak (6PM-9AM, weekends)
   - Save: 75% reduction in off-peak costs

4. STORAGE OPTIMIZATION:
   - Use RA3 nodes (decoupled storage) to keep data cheaper
   - Delete unused tables, archive old data to S3 + Spectrum
   - Compress data with optimal encoding

5. QUERY OPTIMIZATION:
   - Fix top 20 inefficient queries (can reduce need for larger nodes)
   - Add materialized views for common aggregations
   - Optimize distribution/sort keys to reduce data shuffle
```

### Principal-Level Insight

**Redshift cost model:**
1. **Compute cost:** Per-node-hour based on node type (RA3.8xlarge ~$2.53/hr/node)
2. **Storage cost:** $0.023/GB-month for RA3 decoupled storage
3. **Concurrency Scaling:** ~$1.50/node-hour for read replicas (auto-scaled)
4. **Spectrum:** $5/TB scanned from S3

**Real savings calculation for the scenario:**
- Current: 16 × RA3.8xlarge × 24hr × 30 days × $2.53 = ~$29K/month (if fully on)
- With off-peak downsizing (4 nodes): (16 × 9 + 4 × 15) × 30 × $2.53 = ~$14K/month
- With Concurrency Scaling for bursts: Base 8 nodes + scaling = ~$10K/month
- **Potential savings: 50-65% with right combination**

**When NOT to downsize:**
- Real-time dashboards with unpredictable query patterns
- SLA requirements with sub-minute query response times
- Heavy concurrent user access (200+ concurrent queries)

### Interviewer Follow-Up

**Q: How does Concurrency Scaling differ from WLM?**
**A:** WLM manages query queuing and execution on the base cluster. Concurrency Scaling creates temporary read replicas on larger node sets when queries queue up. WLM = software-based optimization; Concurrency Scaling = hardware-based scaling.

**Q: What about Redshift Serverless?**
**A:** Serverless charges per TB scanned ($5/TB) + provisioned capacity (RPH). It's ideal for:
- Development/testing environments
- Unpredictable workloads
- Teams that don't want to manage clusters
- Mixed workload patterns (analytics + ad-hoc)

For predictable workloads with stable patterns, provisioned clusters are usually cheaper.

---

## Q20. Implement Automated Table Compression Optimization

**Scenario:** Some tables in your Redshift cluster have suboptimal compression encoding, wasting storage and slowing queries. Write a process to analyze and fix compression encoding.

### Solution

**Step 1: Check current compression encoding**
```sql
-- View compression for all columns in a table
SELECT
    tablename,
    columnname,
    encoding,
    bytes,
    notnull
FROM pg_table_def
WHERE schemaname = 'analytics' AND tablename = 'orders'
ORDER BY ordinal;

-- Compare compression ratios across tables
SELECT
    schema_name,
    table_name,
    total_bytes,
    used_bytes,
    CASE WHEN total_bytes > 0
        THEN ROUND(used_bytes * 100.0 / total_bytes, 2)
        ELSE 0
    END AS compression_pct
FROM svv_table_info
WHERE schema_name = 'analytics'
ORDER BY compression_pct DESC;
```

**Step 2: Get automated compression recommendations**
```sql
-- ANALYZE COMPRESSION examines a sample and recommends encoding
ANALYZE COMPRESSION orders;

-- This populates pg_analyze_compression with recommendations
SELECT
    col_name,
    type,
    encode,
    unencoded_byte,
    encoded_byte,
    ratio
FROM pg_analyze_compression
WHERE tablename = 'orders';
```

**Step 3: Apply recommended encoding (automated script)**

```sql
-- Generate ALTER TABLE statements from ANALYZE COMPRESSION results
-- This is typically done via a script (Python/PLpgSQL):

DO $$
DECLARE
    rec RECORD;
    alter_sql TEXT;
BEGIN
    FOR rec IN
        SELECT
            a.col_name,
            a.encode,
            c.atttypid,
            t.typname
        FROM pg_analyze_compression a
        JOIN pg_class cl ON cl.relname = a.tablename
        JOIN pg_namespace ns ON ns.oid = cl.relnamespace AND ns.nspname = 'analytics'
        JOIN pg_attribute c ON c.attrelid = cl.oid AND c.attname = a.col_name
        JOIN pg_type t ON t.oid = c.atttypid
        WHERE a.tablename = 'orders'
          AND a.encode != 'raw'  -- Don't change to raw
    LOOP
        -- Map type oid to SQL type name
        alter_sql := format(
            'ALTER TABLE analytics.orders ALTER COLUMN %I TYPE %s ENCODE %s',
            rec.col_name,
            rec.typname,
            rec.encode
        );
        EXECUTE alter_sql;
    END LOOP;
END $$;
```

**Step 4: Verify improvement after encoding change**
```sql
SELECT
    total_bytes,
    used_bytes,
    ROUND(used_bytes * 100.0 / NULLIF(total_bytes, 0), 2) AS compression_pct
FROM svv_table_info
WHERE table_name = 'orders';
```

**Note:** Changing encoding requires a full table rewrite. For large tables, this is expensive. Consider doing it during maintenance windows.

### Principal-Level Insight

**Common encoding types and when to use them:**
| Encoding | Best For | Example |
|---|---|---|
| BYTEDICT | Low-cardinality strings, integers | region, status |
| LZO | General purpose compression, high-cardinality data | order_id |
| DELTA | Sequential integers, timestamps | created_at |
| DELTA32K | Large sequential integers | big row IDs |
| RUNLENGTH | Repeated values in sorted columns | date columns in sorted data |
| TEXT255/TEXT32K | Variable-length text | product_name |
| MOSTELY_NULL | Columns with >50% NULLs | optional fields |
| RAW | No compression (fallback) | - |

**Key rules:**
1. **Run ANALYZE COMPRESSION after loading a representative sample** (at least 1M rows).
2. **Don't over-optimize:** LZO works well for most columns. Only use specialized encodings when they give significantly better compression.
3. **Compression affects both storage AND query speed:** Better compression = less I/O = faster queries.
4. **Re-run periodically:** Data distribution changes over time.

### Interviewer Follow-Up

**Q: Does changing encoding require a VACUUM?**
**A:** Yes. After ALTER TABLE to change encoding, the data is rewritten. Run VACUUM afterward to clean up dead tuples and update statistics.

**Q: Can you change encoding on a subset of rows?**
**A:** No. Encoding is at the column level for the entire table. If different partitions have different data characteristics, consider table partitioning or separate tables.

---

## Q21. Write an UNLOAD Command to Export Data to S3

**Scenario:** You need to export the results of a complex query to S3 for use by another system (e.g., a machine learning pipeline). The query joins 5 tables and returns 10M rows.

**Write the UNLOAD command with production-grade options.**

### Solution

```sql
UNLOAD (
    SELECT
        o.order_id,
        o.customer_id,
        o.order_date,
        o.amount,
        p.product_name,
        p.category,
        c.customer_name,
        c.region,
        s.store_name
    FROM orders o
    JOIN products p ON o.product_id = p.product_id
    JOIN customers c ON o.customer_id = c.customer_id
    JOIN stores s ON o.store_id = s.store_id
    WHERE o.order_date >= '2024-01-01'
)
TO 's3://company-data/exports/ml_features/orders_20240101/'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftS3Access'
FORMAT AS PARQUET
PARALLEL ON
MAXFILESIZE 512 MB
DECRYPT
-- ENCRYPT (if S3 bucket has SSE enabled)
;
```

**For CSV export (for non-technical consumers):**

```sql
UNLOAD (
    SELECT * FROM analytics.customer_summary
)
TO 's3://company-data/exports/reports/customer_summary/'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftS3Access'
FORMAT AS CSV
DELIMITER ','
ADDQUOTES
HEADER
PARALLEL ON
MAXFILESIZE 512 MB
;
```

### Principal-Level Insight

**UNLOAD best practices:**
1. **Use PARQUET for downstream data pipelines:** Columnar format enables efficient scanning by Spark, Athena, etc.
2. **PARALLEL ON** is essential: Redshift distributes the export across all nodes for maximum throughput.
3. **MAXFILESIZE:** Keep files between 128MB-1GB. Too large = slow downstream processing. Too small = metadata overhead.
4. **Add manifest file** for downstream systems that need to know which files were produced:
   ```sql
   UNLOAD (...)
   TO 's3://bucket/path/'
   IAM_ROLE '...'
   FORMAT AS PARQUET
   MANIFEST  -- Generates a manifest file listing all output files
   ;
   ```
5. **Overwrite vs append:** UNLOAD creates new files each time. Use `ALLOWOVERWRITE` to replace previous files in the same prefix.

**Automation pattern:**
```python
# Python/Airflow DAG snippet
from redshift_connector import connect
import boto3

def export_to_s3():
    conn = connect(
        host='your-cluster.redshift.amazonaws.com',
        database='analytics',
        user='etl_user',
        password='...'
    )
    cursor = conn.cursor()
    cursor.execute("""
        UNLOAD (SELECT * FROM daily_customer_metrics)
        TO 's3://company-data/exports/metrics/$(date)/'
        IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftS3Access'
        FORMAT AS PARQUET
        PARALLEL ON
        MAXFILESIZE 512 MB
    """)
    conn.commit()
    
    # Trigger downstream Lambda/Glue job via S3 event notification
```

### Interviewer Follow-Up

**Q: How do you handle incremental UNLOAD (only new data)?**
**A:** Add a WHERE clause with a high-water mark:
```sql
UNLOAD (
    SELECT * FROM orders
    WHERE order_date >= '2024-01-01'
      AND order_date < '2024-02-01'
)
TO 's3://company-data/exports/incremental/orders/2024-01/'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftS3Access'
FORMAT AS PARQUET
PARALLEL ON
;
```

**Q: What about data security during UNLOAD?**
**A:** Use `ENCRYPT` option for SSE-S3 encryption, or `ENCRYPT AES256` for customer-provided keys. Ensure the IAM role has least-privilege access to only the target S3 prefix.

---

## Q22. Build a Real-Time Streaming Pipeline with Kinesis

**Scenario:** You need to ingest real-time order data from your e-commerce app into Redshift. The data comes as JSON events via Kinesis Data Streams. Design the end-to-end pipeline.

### Solution

**Step 1: Create the streaming subscription**
```sql
-- Create the target table for streaming data
CREATE TABLE orders_realtime (
    order_id     BIGINT     DISTKEY,
    customer_id  BIGINT,
    order_date   DATE       SORTKEY,
    product_id   BIGINT,
    quantity     INTEGER,
    amount       DECIMAL(18,2),
    store_id     INTEGER,
    created_at   TIMESTAMP DEFAULT SYSDATE,
    event_id     VARCHAR(128),
    event_time   TIMESTAMP
)
DISTSTYLE KEY;

-- Subscribe to the Kinesis stream
CREATE STREAM SUBSCRIPTION orders_stream
FROM KINESIS STREAM 'arn:aws:kinesis:us-east-1:123456789:stream/orders-events'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftKinesisAccess'
DESTINATION analytics.orders_realtime
FORMAT JSON;

-- Start the subscription
ALTER STREAM SUBSCRIPTION orders_stream START;
```

**Step 2: Configure Kinesis producer (application side)**
```json
// Sample event format sent to Kinesis
{
    "order_id": 12345678,
    "customer_id": 98765,
    "order_date": "2024-01-15",
    "product_id": 45678,
    "quantity": 2,
    "amount": 99.99,
    "store_id": 101,
    "event_id": "evt-abc123",
    "event_time": "2024-01-15T10:30:00Z"
}
```

**Step 3: Periodically move streaming data to the main table**
```sql
-- Every 5 minutes, merge streaming data into the main orders table
INSERT INTO orders (order_id, customer_id, order_date, product_id, quantity, amount, store_id, created_at)
SELECT order_id, customer_id, order_date, product_id, quantity, amount, store_id, created_at
FROM orders_realtime
WHERE created_at >= SYSDATE - INTERVAL '5 minutes'
  AND order_id NOT IN (SELECT order_id FROM orders);

-- Optionally: archive old streaming data
DELETE FROM orders_realtime
WHERE created_at < SYSDATE - INTERVAL '1 hour';
```

**Step 4: Monitor streaming ingestion**
```sql
-- Check subscription status
SELECT * FROM svv_stream_subscriptions
WHERE subscription_name = 'orders_stream';

-- Check data freshness
SELECT MAX(event_time) AS latest_event,
       date_diff('s', MAX(event_time), SYSDATE) AS seconds_behind
FROM orders_realtime;
```

### Principal-Level Insight

**Streaming vs batch trade-offs:**
1. **Latency:** Streaming subscription delivers data within 60-90 seconds of arrival in Kinesis.
2. **Cost:** Streaming ingestion uses compute resources on the cluster. High-volume streams can consume significant capacity.
3. **Reliability:** Kinesis provides at-least-once delivery. Handle duplicates in the destination table.
4. **Schema evolution:** Redshift streaming subscriptions don't handle schema changes automatically. Plan for schema management.

**Architecture at scale:**
```
App → Kinesis Data Streams → Redshift Streaming Subscription → orders_realtime
                                                          → (periodic merge)
                                                          → orders (main table)
```

**Alternative: Kinesis Firehose → S3 → COPY:**
- Better for very high throughput (100K+ events/sec)
- Cheaper (Firehose charges per GB, not per cluster compute)
- Slightly higher latency (1-5 minutes vs 60-90 seconds)
- More reliable (Firehose handles retries, batching)

### Interviewer Follow-Up

**Q: How do you handle schema changes in streaming data?**
**A:**
1. Define a superset schema in the destination table that covers all expected fields
2. Use JSON columns for evolving fields: `payload JSONB`
3. Implement a schema registry (e.g., AWS Glue Schema Registry) with Kinesis
4. Use FORMAT JSON with explicit column mapping; unknown fields are silently dropped

**Q: What happens to streaming data if the cluster goes down?**
**A:** Kinesis retains data for up to 365 days (configurable). When the cluster comes back, the subscription resumes from the last committed position. No data loss.

---

## Q23. Design a Redshift Cluster Migration from DC2 to RA3

**Scenario:** Your company runs a 32-node DC2.8xlarge cluster. You want to migrate to RA3.8xlarge for cost savings and better storage efficiency. Plan the migration.

### Solution

```sql
-- STEP 1: Pre-migration assessment

-- 1. Document current cluster configuration
SELECT * FROM svv_table_info;          -- All tables and their properties
SELECT * FROM pg_user;                  -- All users
SELECT * FROM pg_group;                 -- All groups
SELECT * FROM pg_hba_file_rules;        -- Access rules
SELECT * FROM svv_view_info;            -- All views
SELECT * FROM svv_monitoring;           -- Current WLM config

-- 2. Check for features not supported on RA3 (minimal differences)
-- DC2 and RA3 are largely compatible; main difference is storage architecture

-- STEP 2: Create the new RA3 cluster
-- (via AWS Console, CLI or CloudFormation/Terraform)
-- aws redshift create-cluster \
--   --cluster-identifier analytics-ra3 \
--   --node-type ra3.8xlarge \
--   --number-of-nodes 32 \
--   --database analytics \
--   --master-username admin \
--   --master-user-password '...' \
--   --cluster-type multi-node \
--   --encrypted true \
--   --database-name analytics

-- STEP 3: Migrate data using SNAPSHOTS (preferred method)

-- Create a snapshot of the DC2 cluster
-- aws redshift create-cluster-snapshot \
--   --cluster-identifier analytics-dc2 \
--   --snapshot-identifier pre-migration-snapshot

-- Restore snapshot to new RA3 cluster
-- aws redshift restore-from-cluster-snapshot \
--   --cluster-identifier analytics-ra3 \
--   --snapshot-identifier pre-migration-snapshot \
--   --source-cluster-identifier analytics-dc2 \
--   --node-type ra3.8xlarge \
--   --number-of-nodes 32

-- STEP 4: Post-migration validation

-- 1. Verify table counts match
SELECT COUNT(*) AS table_count FROM svv_table_info;

-- 2. Verify row counts for critical tables
SELECT 'orders' AS tbl, COUNT(*) FROM orders
UNION ALL
SELECT 'customers', COUNT(*) FROM customers
UNION ALL
SELECT 'products', COUNT(*) FROM products;

-- 3. Run representative queries and compare performance
-- 4. Verify all users and groups exist
SELECT COUNT(*) AS user_count FROM pg_user;
SELECT COUNT(*) AS group_count FROM pg_group;

-- 5. Verify WLM configuration
SELECT * FROM svl_wlm_configuration;
```

### Principal-Level Insight

**Migration strategies comparison:**

| Method | Downtime | Data Volume | Complexity | Best For |
|---|---|---|---|---|
| Snapshot restore | Minimal (DNS switch) | Any | Low | Same-region migration |
| UNLOAD/COPY | Higher | Small-medium | Medium | Cross-region migration |
| Data Pipeline (Flink/Kinesis) | Zero (dual-write) | Any | High | Zero-downtime migration |
| DMS (Data Migration Service) | Minimal | Any | Medium | Heterogeneous migration |

**Snapshot-based migration (recommended):**
1. Create snapshot of source cluster
2. Restore to new cluster type
3. Update DNS/CNAME to point to new cluster
4. Validate data and performance
5. Decommission old cluster

**Zero-downtime migration (for production):**
1. Set up dual-write: write to both DC2 and RA3
2. Use a change data capture pipeline to sync incremental changes
3. Switch read traffic to RA3 gradually (canary → 50% → 100%)
4. Cut over write traffic
5. Decommission DC2

**RA3 advantages over DC2:**
- Decoupled storage (data persists independently of compute)
- Faster resize operations (no data movement needed)
- Lower storage costs
- Better for Concurrency Scaling

### Interviewer Follow-Up

**Q: What about cross-region migration?**
**A:** Snapshot restore doesn't work cross-region. Use:
1. UNLOAD to S3 in source region
2. Copy S3 data to target region (S3 Cross-Region Replication or manual copy)
3. COPY into new cluster in target region
4. Or use AWS DMS for continuous replication

**Q: How do you handle WLM configuration during migration?**
**A:** Document the current WLM config before migration:
```sql
SELECT * FROM svl_wlm_configuration;
```
Then reconfigure on the new cluster. RA3 may benefit from different WLM settings due to different performance characteristics.

---

## Q24. Build a Lakehouse Architecture with Redshift and Iceberg

**Scenario:** Your company wants a lakehouse architecture where data lives in S3 as Apache Iceberg tables, and Redshift queries it directly. Design the architecture and write the setup commands.

### Solution

**Step 1: Create Iceberg tables in S3 (using AWS Glue or Spark)**
```python
# Using PySpark to create Iceberg tables in S3
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("IcebergWriter") \
    .config("spark.sql.catalog.spark_catalog", 
            "org.apache.iceberg.spark.SparkSessionCatalog") \
    .config("spark.sql.catalog.spark_catalog.type", "hive") \
    .config("spark.sql.catalog.spark_catalog.uri", 
            "thrift://glueEndpoint:9083") \
    .getOrCreate()

# Write orders data as Iceberg
orders_df.write \
    .format("iceberg") \
    .mode("overwrite") \
    .save("s3://company-data/iceberg/orders/")

# Register in Glue Data Catalog
spark.sql("CREATE DATABASE IF NOT EXISTS lakehouse")
spark.sql("""
    CREATE TABLE IF NOT EXISTS lakehouse.orders (
        order_id BIGINT,
        customer_id BIGINT,
        order_date DATE,
        product_id BIGINT,
        quantity INT,
        amount DECIMAL(18,2),
        store_id INT,
        created_at TIMESTAMP
    )
    USING iceberg
    LOCATION 's3://company-data/iceberg/orders/'
""")
```

**Step 2: Query Iceberg tables from Redshift via Spectrum**
```sql
-- Create external schema linked to Glue Data Catalog
CREATE EXTERNAL SCHEMA lakehouse
FROM DATA CATALOG
DATABASE 'lakehouse'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftGlueAccess'
CREATE EXTERNAL DATABASE IF NOT EXISTS;

-- Query Iceberg table directly from Redshift
SELECT
    region,
    DATE_TRUNC('month', order_date)::DATE AS order_month,
    COUNT(order_id) AS total_orders,
    SUM(amount) AS total_revenue,
    AVG(amount) AS avg_order_value
FROM lakehouse.orders o
JOIN analytics.dim_customers c ON o.customer_id = c.customer_id
WHERE o.order_date >= '2024-01-01'
GROUP BY region, DATE_TRUNC('month', order_date)::DATE
ORDER BY order_month, total_revenue DESC;
```

**Step 3: Set up CDC from Redshift to Iceberg (bidirectional sync)**
```sql
-- Use UNLOAD to periodically push Redshift data to Iceberg
UNLOAD (
    SELECT * FROM analytics.orders
    WHERE updated_at >= :last_sync_time
)
TO 's3://company-data/staging/orders_incremental/'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftS3Access'
FORMAT AS PARQUET
PARALLEL ON;

-- Then use a Lambda/Glue job to merge into Iceberg table
-- (This runs outside Redshift)
```

### Principal-Level Insight

**Lakehouse with Redshift architecture:**
```
                    ┌─────────────────┐
                    │   Apache Iceberg │
                    │   (in S3)        │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
        ┌─────▼─────┐ ┌─────▼─────┐ ┌─────▼─────┐
        │  Redshift  │ │   Spark   │ │  Athena   │
        │  (Spectrum)│ │ (Write)   │ │ (Query)   │
        └────────────┘ └───────────┘ └───────────┘
              │
              │ COPY/UNLOAD
              │
        ┌─────▼─────┐
        │ Redshift   │
        │ Tables     │
        └────────────┘
```

**Key benefits:**
1. **Single source of truth:** Iceberg in S3 is the canonical data store
2. **Multiple compute engines:** Redshift, Spark, Athena all query the same data
3. **Time travel:** Iceberg supports querying historical snapshots
4. **Schema evolution:** Iceberg handles schema changes gracefully
5. **ACID transactions:** Iceberg provides transactional guarantees on S3

**When to use lakehouse vs. pure Redshift:**
| Factor | Lakehouse | Pure Redshift |
|---|---|---|
| Cost for large data | $ (S3 storage) | $$ (Redshift storage) |
| Query performance | $$ (Spectrum I/O) | $ (local storage) |
| Schema evolution | Excellent | Limited |
| Multiple consumers | Excellent (any engine) | Redshift only |
| Real-time analytics | Good (with streaming) | Excellent |

### Interviewer Follow-Up

**Q: How does Iceberg performance compare to regular Spectrum on Parquet?**
**A:** Iceberg adds metadata overhead (manifest files) but enables:
- Partition evolution without rewriting data
- Hidden partitioning (queries don't need to know partition columns)
- Better file-level pruning (only scan files with relevant data)
- Time travel and easy rollback

For read-heavy workloads with frequent schema changes, Iceberg outperforms plain Parquet. For simple read-only data, Parquet is faster and cheaper.

**Q: How do you handle writes to Iceberg from Redshift?**
**A:** Redshift can only READ Iceberg via Spectrum (not write). Writes go through:
1. UNLOAD from Redshift → S3 (Parquet)
2. Lambda/Glue job merges Parquet into Iceberg
3. Alternatively, use Kafka + Flink to write directly to Iceberg

---
## Q25. Implement a Redshift ML Model for Churn Prediction

**Scenario:** You need to build a customer churn prediction model directly in Redshift using Redshift ML. The training data is in the `customer_activity` table with columns: `customer_id`, `days_since_last_order`, `total_orders_ly`, `avg_order_value`, `support_tickets`, `email_bounce_rate`, `churned` (0/1 label). 5M rows.

**Write the SQL to create the model and make predictions.**

### Solution

```sql
-- 1. Create the model (Redshift ML does the training behind the scenes on SageMaker)
CREATE MODEL churn_predictor
FROM (
    SELECT
        days_since_last_order,
        total_orders_ly,
        avg_order_value,
        support_tickets,
        email_bounce_rate,
        churned
    FROM customer_activity
    WHERE customer_id % 10 != 0  -- 90% for training
)
TARGET churned
FUNCTION predict_churn
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftML'
PROBLEM_TYPE BINARY_CLASSIFICATION
OBJECTIVE 'F1'
SETTINGS (
    S3_BUCKET 's3://company-data/ml-models/',
    MAX_RUNTIME 3600
);

-- 2. Check model training status
SHOW MODEL churn_predictor;

-- 3. Make predictions on the remaining 10%
SELECT
    customer_id,
    predict_churn(
        days_since_last_order,
        total_orders_ly,
        avg_order_value,
        support_tickets,
        email_bounce_rate
    ) AS churn_prediction
FROM customer_activity
WHERE customer_id % 10 = 0
  AND churn_prediction > 0  -- Flag high-risk customers
ORDER BY churn_prediction DESC;

-- 4. Operationalize: create a view that updates daily
CREATE VIEW v_high_risk_customers AS
SELECT
    customer_id,
    predict_churn(
        days_since_last_order,
        total_orders_ly,
        avg_order_value,
        support_tickets,
        email_bounce_rate
    ) AS churn_score
FROM customer_activity
WHERE days_since_last_order > 7  -- Active customers only
  AND predict_churn(
        days_since_last_order,
        total_orders_ly,
        avg_order_value,
        support_tickets,
        email_bounce_rate
    ) > 0.7  -- High threshold for action
ORDER BY churn_score DESC;
```

### Principal-Level Insight

**Redshift ML architecture:**
1. **Training:** Redshift ML automatically exports data to S3, triggers SageMaker Autopilot for model training, and registers the model in Redshift.
2. **Inference:** The generated `predict_churn()` function runs locally on the Redshift cluster (no network calls to SageMaker for inference). This is critical for performance at scale.
3. **Supported model types:**
   - `BINARY_CLASSIFICATION` (churn, fraud)
   - `MULTICLASS_CLASSIFICATION` (segment prediction)
   - `REGRESSION` (forecasting)
4. **Cost:** Training costs SageMaker compute time ($). Inference is free (runs on Redshift nodes).

**Principal considerations:**
- **Data volume:** Best for 1K-100M rows. Larger datasets should use SageMaker directly.
- **Feature engineering:** Pre-compute features in Redshift before passing to the model.
- **Model refresh:** Schedule model retraining (monthly/quarterly) as data distributions shift.
- **Governance:** Track model versions and performance. `SHOW MODEL` gives accuracy metrics.

### Interviewer Follow-Up

**Q: When would you use SageMaker instead of Redshift ML?**
**A:** Redshift ML is for simple tabular models (XGBoost, Linear Learner). Use SageMaker directly for:
- Deep learning (NLP, image, time-series LSTM)
- Custom preprocessing pipelines
- Ensembles or complex multi-model reasoning
- Data that cannot fit in Redshift (e.g., raw clickstream logs in S3)

---

## Q26. Design a Query for Analyzing WLM Query Queueing and Resolving Contention

**Scenario:** Users report that queries are taking too long to start (high queue wait time). Your cluster has 4 WLM queues: `critical` (1 slot), `reporting` (5 slots), `ad-hoc` (10 slots), and `admin` (2 slots). Queries are backing up in the `ad-hoc` queue.

**Write queries to diagnose the WLM contention and propose a fix.**

### Solution

```sql
-- 1. Check current WLM query distribution
SELECT
    qws.service_class,
    qws.service_class_name,
    qws.queue_name,
    COUNT(qws.query) AS currently_running,
    COUNT(CASE WHEN qws.state = 'Waiting' THEN 1 END) AS waiting,
    COUNT(CASE WHEN qws.state = 'Executing' THEN 1 END) AS executing,
    MIN(CASE WHEN qws.state = 'Waiting' THEN qws.queue_start_time END) AS oldest_waiting_since
FROM stv_wlm_query_state qws
GROUP BY qws.service_class, qws.service_class_name, qws.queue_name
ORDER BY qws.service_class;

-- 2. Historical analysis: which queues had the most wait time in the last hour?
SELECT
    q.service_class,
    wqm.queue_name,
    COUNT(*) AS total_queries,
    AVG(q.total_queue_time::NUMERIC / 1000000) AS avg_queue_seconds,
    MAX(q.total_queue_time::NUMERIC / 1000000) AS max_queue_seconds,
    SUM(CASE WHEN q.total_queue_time > 300000000 THEN 1 END) AS queries_queued_over_5_min,
    ROUND(100.0 * SUM(CASE WHEN q.total_queue_time > 300000000 THEN 1 END) /
          NULLIF(COUNT(*), 0), 2) AS pct_slow_start
FROM stl_wlm_query q
JOIN stv_wlm_service_class_config wqm
    ON q.service_class = wqm.service_class
WHERE q.start_time >= SYSDATE - INTERVAL '1 hour'
GROUP BY q.service_class, wqm.queue_name
ORDER BY pct_slow_start DESC;

-- 3. Which users/queues are dominating concurrency?
SELECT
    u.usename,
    w.queue_name,
    COUNT(*) AS query_count,
    ROUND(AVG(w.total_queue_time::NUMERIC / 1000000), 2) AS avg_queue_seconds
FROM stl_wlm_query w
JOIN pg_user u ON w.userid = u.usesysid
WHERE w.start_time >= SYSDATE - INTERVAL '24 hours'
GROUP BY u.usename, w.queue_name
ORDER BY avg_queue_seconds DESC;
```

**Proposed WLM configuration fix:**

```json
{
    "WLM": [
        {
            "name": "critical",
            "concurrency": 2,
            "memory_percent": 30,
            "query_group": ["critical_query"]
        },
        {
            "name": "reporting",
            "concurrency": 8,
            "memory_percent": 40,
            "user_group": ["reporting_user", "analyst_user"]
        },
        {
            "name": "ad-hoc",
            "concurrency": 5,
            "memory_percent": 20,
            "query_group": ["ad_hoc"]
        },
        {
            "name": "admin",
            "concurrency": 2,
            "memory_percent": 10,
            "user_group": ["admin"]
        }
    ]
}
```

**Key changes:**
1. Increase critical to 2 slots (1 was too restrictive for production)
2. Reduce ad-hoc from 10 to 5 slots (was too permissive, causing resource contention)
3. Increase reporting from 5 to 8 slots (power users get more resources)
4. Add `query_group` routing for better queuing control

### Principal-Level Insight

**WLM tuning at scale:**
1. **Monitor queue wait time:** If avg queue wait > 5 seconds, adjust concurrency.
2. **Rule of thumb:** Total concurrency across all queues should not exceed your node count × (CPU cores / slice count). For RA3.8xlarge: 16 nodes × 4 slices = 64 max concurrent queries.
3. **Memory allocation:** Don't allocate 100% of memory. Leave headroom for swap and system operations.
4. **Use query groups instead of user groups** for finer-grained routing (you can set query groups per session).
5. **Enable WLM monitoring:** Query `stv_wlm_query_state` every minute to track queue depth.

### Interviewer Follow-Up

**Q: What is WLM query slotting and how does it differ from concurrency?**
**A:** WLM slotting reserves a minimum memory per query within a queue. If a query needs more memory than its slot provides, it spills to disk. WLM tuning is about balancing concurrency vs. memory per slot. More slots = less memory per query = more disk spills = slower queries.

**Q: How do you handle bursty workloads?**
**A:** Use short query acceleration (SQA) for short-running queries and configure WLM to route long-running ELT queries to a separate queue with lower concurrency but higher memory per slot.

---

## Q27. Build an Incremental CDC Pipeline Using COPY, Staging Tables, and MERGE

**Scenario:** You need to build a near-real-time pipeline that captures changes from a MySQL database and loads them into Redshift every 5 minutes. The MySQL tables are: `orders`, `customers`, and `products`.

**Design the full pipeline architecture and the Redshift loading SQL.**

### Solution

**Architecture:**
```
MySQL (source) → Debezium (CDC) → Kafka → Kafka Connect S3 Sink
    → S3 (JSON/Parquet files, partitioned by table/hour)
    → Lambda (triggered on each file upload)
    → Redshift (staging → MERGE into production)
```

**Step 1: External table for the CDC files in S3**
```sql
CREATE EXTERNAL TABLE cdc_landing.orders_changes (
    before STRUCT<...>,
    after STRUCT<...>,
    op VARCHAR(1),  -- 'c' create, 'u' update, 'd' delete
    ts_ms BIGINT,
    source STRUCT<db VARCHAR(128), table VARCHAR(128), ...>
)
STORED AS PARQUET
LOCATION 's3://company-data/cdc/orders/';
```

**Step 2: Staging table with raw changes**
```sql
CREATE TABLE staging.orders_cdc (
    op CHAR(1),
    change_ts TIMESTAMP,
    order_id BIGINT,
    customer_id BIGINT,
    order_date DATE,
    product_id BIGINT,
    quantity INTEGER,
    amount DECIMAL(18,2),
    store_id INTEGER,
    ingested_at TIMESTAMP DEFAULT GETDATE()
);
```

**Step 3: Load the latest CDC data into staging**
```sql
COPY staging.orders_cdc (op, change_ts, order_id, customer_id, order_date, product_id, quantity, amount, store_id)
FROM 's3://company-data/cdc/orders/latest/'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftS3Access'
FORMAT AS PARQUET;

-- Update manifest to mark processed files
```

**Step 4: Apply CDC operations (MERGE for upserts)**
```sql
-- Delete records that were deleted in MySQL
DELETE FROM orders
WHERE order_id IN (
    SELECT order_id
    FROM staging.orders_cdc
    WHERE op = 'd'
);

-- Upsert records that were created or updated
MERGE INTO orders
USING (
    SELECT DISTINCT ON (order_id) *
    FROM staging.orders_cdc
    WHERE op IN ('c', 'u')
    ORDER BY order_id, change_ts DESC  -- Take the latest change
) s
ON orders.order_id = s.order_id
WHEN MATCHED THEN
    UPDATE SET
        customer_id = s.customer_id,
        order_date = s.order_date,
        product_id = s.product_id,
        quantity = s.quantity,
        amount = s.amount,
        store_id = s.store_id
WHEN NOT MATCHED THEN
    INSERT (order_id, customer_id, order_date, product_id, quantity, amount, store_id)
    VALUES (s.order_id, s.customer_id, s.order_date, s.product_id, s.quantity, s.amount, s.store_id);

-- Clean up processed records
TRUNCATE staging.orders_cdc;
```

### Principal-Level Insight

**Production CDC considerations:**
1. **Idempotency:** The pipeline should handle duplicate files. Use the CDC's `ts_ms` and a processed-files manifest to avoid re-processing.
2. **Latency vs. throughput:** 5-minute batches are achievable. For sub-minute latency, use Kinesis Data Analytics + Redshift Streaming Ingestion.
3. **Schema evolution:** CDC may add columns. Handle with:
   - A schema registry (e.g., Confluent Schema Registry)
   - Redshift external tables with flexible column definitions
   - A Lambda that checks and applies ALTER TABLE statements
4. **Ordering:** CDC events for the same row must be applied in order. Use Kafka partitioning by `order_id` to guarantee order.

**Streaming alternative (KDS → Redshift):**
```sql
-- Create a materialized view that streams from Kinesis
CREATE MATERIALIZED VIEW mv_orders_stream
AUTO REFRESH YES
AS
SELECT kafka_consumer_data('orders_stream')
FROM stv_kinesis_ingest_stream;
```

### Interviewer Follow-Up

**Q: How do you handle late-arriving CDC events?**
**A:** Use upsert semantics that always take the latest change based on `change_ts`. Late-arriving events will overwrite existing data — this is acceptable for most use cases. For order-of-magnitude requirements, implement a time-travel mechanism with snapshot reconciliation every 24 hours.

---

## Q28. Write a Query Using Window Functions for Customer Lifetime Value (CLV) Calculation

**Scenario:** Calculate customer lifetime value (CLV) for your top customers. For each customer, compute:
- Total spend over the customer's lifetime
- Rolling 90-day spend average
- Month-over-month spend change
- Customer rank in their region by spend
- Whether the customer is in the top 10% of spenders globally

The table is `orders` (columns: `customer_id`, `order_date`, `amount`) with 5B rows.

### Solution

```sql
WITH customer_monthly AS (
    SELECT
        customer_id,
        DATE_TRUNC('month', order_date)::DATE AS month,
        SUM(amount) AS monthly_spend,
        COUNT(DISTINCT order_id) AS monthly_orders
    FROM orders
    WHERE order_date >= '2020-01-01'  -- Business-defined lifetime
    GROUP BY customer_id, DATE_TRUNC('month', order_date)::DATE
),
customer_metrics AS (
    SELECT
        c.name AS customer_name,
        c.region,
        cm.customer_id,
        cm.month,
        cm.monthly_spend,
        cm.monthly_orders,
        -- Lifetime total
        SUM(cm.monthly_spend) OVER (
            PARTITION BY cm.customer_id
            ORDER BY cm.month
            ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
        ) AS lifetime_spend_to_date,
        -- Rolling 90-day spend (monthly approximation)
        AVG(cm.monthly_spend) OVER (
            PARTITION BY cm.customer_id
            ORDER BY cm.month
            ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
        ) AS rolling_3mo_avg_spend,
        -- Month-over-month change
        LAG(cm.monthly_spend, 1) OVER (
            PARTITION BY cm.customer_id
            ORDER BY cm.month
        ) AS prev_month_spend,
        -- Rank within region
        RANK() OVER (
            PARTITION BY c.region
            ORDER BY cm.monthly_spend DESC
        ) AS rank_in_region,
        -- Percentile globally (top 10%)
        NTILE(10) OVER (
            ORDER BY cm.monthly_spend DESC
        ) AS spend_decile
    FROM customer_monthly cm
    JOIN customers c ON cm.customer_id = c.customer_id
)
SELECT
    customer_name,
    region,
    month,
    monthly_spend,
    lifetime_spend_to_date,
    ROUND(rolling_3mo_avg_spend, 2) AS rolling_90d_avg_spend,
    ROUND(
        100.0 * (monthly_spend - COALESCE(prev_month_spend, 0)) /
        NULLIF(prev_month_spend, 0),
        2
    ) AS mom_change_pct,
    rank_in_region,
    CASE WHEN spend_decile = 1 THEN 'Top 10%' WHEN spend_decile = 2 THEN 'Top 20%' ELSE 'Standard' END AS customer_tier
FROM customer_metrics
WHERE month = DATE_TRUNC('month', CURRENT_DATE)::DATE - INTERVAL '1 month'
ORDER BY monthly_spend DESC
LIMIT 100;
```

### Principal-Level Insight

**Window function performance for 5B rows:**
1. **Partitioning by customer_id** distributes the work across nodes if `customer_id` is your dist key.
2. **Adding an ORDER BY** inside the window forces Redshift to sort within each partition. This works well with `customer_id` as the sort key.
3. **Avoid large partitions:** If a single customer has 10M+ months of data (unlikely), break into quarterly aggregates before computing CLV.

**CLV architecture considerations:**
- For 5B orders, compute monthly aggregates first (`customer_monthly` CTE) to reduce the dataset.
- The final window functions operate on at most `#customers × #months` rows (~50M × 48 = 2.4B). Still large but manageable.
- For truly massive CLV computations, use a pre-aggregated MV.

### Interviewer Follow-Up

**Q: What's the difference between `ROWS BETWEEN` and `RANGE BETWEEN` in window frames?**
**A:** `ROWS BETWEEN` counts physical rows; `RANGE BETWEEN` counts rows within a value range. For CLV, use `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` for a fixed 3-month window. Use `RANGE BETWEEN INTERVAL '90 days' PRECEDING AND CURRENT ROW` if your partition has irregular spacing (e.g., missing months).

---

## Q29. Optimize a Table with Poor Compression and Sort Key Performance

**Scenario:** A legacy table `transactions` is 800GB but queries are slow. Analysis shows:
- Compression is default (none applied)
- Sort key is on `transaction_id` (never used in WHERE clauses)
- Distribution style is EVEN
- The table is 40% unsorted (zone maps are ineffective)

**Write the steps to redesign and reload this table.**

### Solution

```sql
-- Step 1: Analyze current table statistics
SELECT
    name AS table_name,
    pct_used,
    unsorted_pct,
    diststyle,
    sortkey1,
    interleaved_skew,
    compression_type,
    size_in_meg
FROM svv_table_info
WHERE table_name = 'transactions';

-- Step 2: Recommend optimal sort keys and compression from examples
-- Redshift can suggest optimal column encodings:
ANALYZE COMPRESSION transactions;

-- Step 3: Create the new table with optimal design
CREATE TABLE transactions_new (
    transaction_id   BIGINT ENCODE ZSTD,
    order_id         BIGINT ENCODE ZSTD,
    customer_id      BIGINT ENCODE ZSTD,
    product_id       BIGINT ENCODE ZSTD,
    transaction_date DATE   ENCODE DELTA,
    amount           DECIMAL(18,2) ENCODE BYTEDICT,
    tax              DECIMAL(18,2) ENCODE ZSTD,
    store_id         INTEGER ENCODE ZSTD,
    created_at       TIMESTAMP ENCODE ZSTD
)
DISTKEY(customer_id)
SORTKEY(transaction_date, store_id);

-- Step 4: Insert data from old table (applies sort order)
INSERT INTO transactions_new
SELECT * FROM transactions
ORDER BY transaction_date, store_id;

-- Step 5: Verify data
SELECT COUNT(*) FROM transactions_new;

-- Step 6: Swap tables
ALTER TABLE transactions RENAME TO transactions_old;
ALTER TABLE transactions_new RENAME TO transactions;

-- Step 7: Drop old table (after validation)
-- DROP TABLE transactions_old;

-- Step 8: Run ANALYZE and VACUUM on the new table
ANALYZE transactions;
VACUUM FULL transactions;

-- Step 9: Recreate dependent objects
-- CREATE INDEXES, VIEWS, REFERENCES as needed
```

**Compression encoding guidelines used:**

| Column | Encoding | Why |
|---|---|---|
| `transaction_id` | ZSTD | High-cardinality columns benefit from dictionary-based compression |
| `order_id` | ZSTD | Same as transaction_id |
| `customer_id` | ZSTD | Can be compressed; moderate cardinality |
| `transaction_date` | DELTA | Date values compress well with delta encoding (store differences) |
| `amount` | BYTEDICT | Low-cardinality numeric values (e.g., typical prices) |
| `created_at` | ZSTD | Timestamp with high cardinality |

### Principal-Level Insight

**Compression strategy at scale:**
1. **Use `ANALYZE COMPRESSION`** before creating the table. It samples data and recommends optimal encodings.
2. **ZSTD is the default** for new tables (Redshift auto-encodes with ZSTD). It's a strong all-rounder.
3. **DELTA** is ideal for sorted date/time columns.
4. **BYTEDICT** works well for columns with <10K distinct values.
5. **RAW** is rarely needed — only for columns that will never benefit from compression (e.g., hash values).
6. **Compression ratio expectation:** Good compression on 800GB should reduce to 150-300GB (3-5x compression). Poor compression (current state) explains the large size.

### Interviewer Follow-Up

**Q: What happens to the sort order during an INSERT?**
**A:** INSERT does NOT maintain sort order unless you explicitly `ORDER BY` in the SELECT. The `INSERT ... SELECT ... ORDER BY` pattern (Step 4) ensures data is written in sort key order. Without the ORDER BY, the table will immediately be unsorted and VACUUM will be needed to restore sort order.

**Q: How does compression affect query performance beyond storage?**
**A:** Better compression means:
- Less I/O (fewer blocks to read from disk)
- More data per node (less nodes needed, or more data in memory)
- Faster scans (columnar compression means zone maps are more effective per block)

---

## Q30. Build a Comprehensive Redshift Monitoring Dashboard

**Scenario:** You need a monitoring solution that provides a single-pane view of your Redshift cluster health. Design the queries that power a monitoring dashboard covering: cluster health, query performance, queue depth, disk usage, connection count, and top slow queries.

### Solution

```sql
-- =============================================
-- DASHBOARD QUERY 1: Cluster Health Overview
-- =============================================
SELECT
    (SELECT COUNT(*) FROM svv_table_info) AS total_tables,
    (SELECT SUM(size_in_meg) FROM svv_table_info) / 1024.0 AS total_size_gb,
    (SELECT COUNT(*) FROM stv_sessions WHERE state = 'active') AS active_sessions,
    (SELECT COUNT(*) FROM stv_sessions WHERE state = 'idle') AS idle_sessions,
    (SELECT COUNT(*) FROM stl_connectionlog WHERE event = 'initiated'
     AND recordtime >= SYSDATE - INTERVAL '1 hour') AS connections_last_hour,
    (SELECT COUNT(*) FROM stl_wlm_query WHERE total_queue_time > 0
     AND start_time >= SYSDATE - INTERVAL '1 hour') AS queries_queued,
    (SELECT COUNT(*) FROM stl_query WHERE endtime >= SYSDATE - INTERVAL '1 hour'
     AND command NOT IN ('COMMIT', 'BEGIN')) AS queries_executed_last_hour,
    (SELECT COUNT(*) FROM stl_load_errors WHERE starttime >= SYSDATE - INTERVAL '24 hours') AS load_errors_24h;

-- =============================================
-- DASHBOARD QUERY 2: Query Performance Summary
-- =============================================
SELECT
    u.usename AS user_name,
    COUNT(*) AS query_count,
    ROUND(AVG(date_diff('s', q.starttime, q.endtime)), 2) AS avg_duration_seconds,
    ROUND(MAX(date_diff('s', q.starttime, q.endtime)), 2) AS max_duration_seconds,
    ROUND(AVG(q.rows), 2) AS avg_rows_processed,
    ROUND(AVG(q.blocks_read * 8192 / 1048576.0), 2) AS avg_mb_scanned,
    ROUND(
        SUM(CASE WHEN date_diff('s', q.starttime, q.endtime) > 30 THEN 1 ELSE 0 END)
        * 100.0 / NULLIF(COUNT(*), 0), 2
    ) AS pct_slow_queries
FROM stl_query q
JOIN pg_user u ON q.userid = u.usesysid
WHERE q.endtime >= SYSDATE - INTERVAL '24 hours'
  AND q.command NOT IN ('COMMIT', 'BEGIN', 'ROLLBACK')
GROUP BY u.usename
ORDER BY avg_duration_seconds DESC;

-- =============================================
-- DASHBOARD QUERY 3: WLM Queue Status
-- =============================================
SELECT
    qws.service_class,
    scfg.name AS queue_name,
    COUNT(*) FILTER(WHERE qws.state = 'Executing') AS executing,
    COUNT(*) FILTER(WHERE qws.state = 'Waiting') AS waiting,
    COUNT(*) FILTER(WHERE qws.state = 'Returned') AS returned,
    MIN(CASE WHEN qws.state = 'Waiting' THEN qws.queue_start_time END) AS oldest_waiting,
    scfg.query_concurrency AS max_concurrency,
    CASE
        WHEN COUNT(*) FILTER(WHERE qws.state = 'Waiting') >= scfg.query_concurrency THEN 'FULL'
        WHEN COUNT(*) FILTER(WHERE qws.state = 'Waiting') > 0 THEN 'QUEUED'
        ELSE 'OK'
    END AS queue_health
FROM stv_wlm_query_state qws
JOIN stv_wlm_service_class_config scfg
    ON qws.service_class = scfg.service_class
GROUP BY qws.service_class, scfg.name, scfg.query_concurrency
ORDER BY qws.service_class;

-- =============================================
-- DASHBOARD QUERY 4: Disk Usage by Schema
-- =============================================
SELECT
    ti.schema_name,
    COUNT(DISTINCT ti.table_id) AS table_count,
    ROUND(SUM(ti.size_in_meg) / 1024.0, 2) AS total_gb,
    ROUND(AVG(ti.pct_used)::NUMERIC, 1) AS avg_pct_used,
    ROUND(SUM(ti.size_in_meg) / (SELECT SUM(size_in_meg) FROM svv_table_info) * 100, 1) AS pct_of_cluster
FROM svv_table_info ti
GROUP BY ti.schema_name
ORDER BY total_gb DESC;

-- =============================================
-- DASHBOARD QUERY 5: Top 20 Slowest Queries (Real-time)
-- =============================================
SELECT
    u.usename AS user_name,
    q.query,
    q.label,
    date_diff('s', q.starttime, q.endtime) AS duration_seconds,
    q.rows AS rows_processed,
    q.blocks_read * 8192 / 1048576.0 AS mb_read,
    LEFT(q.querytxt, 200) AS query_text
FROM stl_query q
JOIN pg_user u ON q.userid = u.usesysid
LEFT JOIN svl_compress_compressions cc ON q.query = cc.query  -- Not a real join, just example
WHERE q.endtime >= SYSDATE - INTERVAL '24 hours'
  AND q.endtime IS NOT NULL
  AND q.command NOT IN ('COMMIT', 'BEGIN')
ORDER BY duration_seconds DESC
LIMIT 20;

-- =============================================
-- DASHBOARD QUERY 6: Connection Details
-- =============================================
SELECT
    usename,
    COUNT(*) AS connections,
    state,
    MIN(starttime) AS oldest_connection,
    MAX(last_end) AS most_recent_activity
FROM stv_sessions
WHERE state != 'idle in transaction'
GROUP BY usename, state
ORDER BY connections DESC;
```

**Sample dashboard output (JSON format for visualization):**
```json
{
  "cluster_health": {
    "total_tables": 145,
    "total_size_gb": 15234.5,
    "active_sessions": 23,
    "idle_sessions": 12,
    "connections_per_hour": 450,
    "queries_queued_last_hour": 3,
    "queries_executed_last_hour": 1520,
    "load_errors_24h": 12
  },
  "wlm_queues": [
    {"queue": "critical", "executing": 1, "waiting": 0, "health": "OK"},
    {"queue": "reporting", "executing": 6, "waiting": 2, "health": "QUEUED"},
    {"queue": "ad-hoc", "executing": 8, "waiting": 4, "health": "QUEUED"},
    {"queue": "admin", "executing": 0, "waiting": 0, "health": "OK"}
  ],
  "disk_usage": [
    {"schema": "analytics", "tables": 45, "gb": 8420, "pct_of_cluster": 55.3},
    {"schema": "staging", "tables": 60, "gb": 3400, "pct_of_cluster": 22.3},
    {"schema": "dimension", "tables": 40, "gb": 3415, "pct_of_cluster": 22.4}
  ]
}
```

### Principal-Level Insight

**Production monitoring strategy:**
1. **Automate data collection:** Run these queries every 5 minutes and store results in a monitoring table.
2. **Alert thresholds:**
   - Queue wait > 30 seconds
   - Disk usage > 80%
   - Active sessions > 80% of cluster capacity
   - Load errors > 0.1% of total loads
   - Any query > 60 minutes
3. **Visualize:** Use Grafana (with Redshift data source) or QuickSight for dashboards.
4. **Capacity planning:** Track monthly trends in disk usage, query volume, and concurrency.
5. **Audit trail:** Retain STL_QUERY snapshots for 90+ days for forensic analysis.

### Interviewer Follow-Up

**Q: How do you set up automated alerting for Redshift?**
**A:** Two approaches:
1. **CloudWatch Events + Lambda:** Redshift sends metrics to CloudWatch. Set CloudWatch alarms → SNS → email/Slack/PagerDuty.
2. **Custom solution:** Run monitoring queries from a Lambda cron job → evaluate thresholds → send alerts.

**Q: What metrics would you track for capacity planning?**
**A:** Critical metrics:
- Disk growth per week (trendline slope)
- Peak query concurrency per hour
- Average query duration trend (degrading performance = need to scale)
- WLM queue wait times (growing trend = need more slots)
- S3 scan volume (Spectrum costs)

---