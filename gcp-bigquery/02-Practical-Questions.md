# 30 Practical Questions — GCP BigQuery

Real-world SQL and architecture exercises for Principal-level Data Engineer interviews.

---

## Q1. Partition Pruning — Query Only Specific Data

### Scenario
You have a large `events` table partitioned by `event_date` (INGESTION-time partitioning). Write a query to count events for a specific date range while ensuring partition pruning occurs.

### Solution

```sql
-- ✅ GOOD: Partition pruning kicks in — only 7 days scanned
SELECT
  DATE(_PARTITIONTIME) AS event_date,
  COUNT(*) AS event_count,
  COUNT(DISTINCT user_id) AS unique_users
FROM `project.dataset.events`
WHERE _PARTITIONTIME BETWEEN '2024-01-01' AND '2024-01-07'
GROUP BY DATE(_PARTITIONTIME)
ORDER BY event_date;
```

```sql
-- ❌ BAD: Full table scan — no partition pruning
SELECT
  COUNT(*) AS event_count
FROM `project.dataset.events`
WHERE event_date_column BETWEEN '2024-01-01' AND '2024-01-07';
-- If event_date_column is a regular column (not the partition column),
-- BigQuery scans ALL partitions. Only _PARTITIONTIME or the actual
```
partition column will prune partitions.

### Output
| event_date | event_count | unique_users |
|---|---|---|
| 2024-01-01 | 1,234,567 | 456,789 |
| 2024-01-02 | 1,345,678 | 467,890 |
| ... | ... | ... |

### Key Points
- **Bytes scanned:** ~7 days of data only (e.g., 7 × 100GB = 700GB vs. full 365 days = 36.5TB)
- **Cost savings:** 98% reduction in bytes billed
- Use `_PARTITIONTIME` filter or the actual partition column
- Verify with the **Query timeline** in the UI — only the relevant partitions appear

### Follow-up
**Q: What if I need to filter on a non-partition column?**
**A:** Add a `WHERE` clause on that column AFTER the partition filter. BigQuery still prunes partitions first, then applies the non-partition filter within the scanned partitions.

```sql
-- Partition prunes first, then filters on event_type
SELECT COUNT(*) AS event_count
FROM `project.dataset.events`
WHERE _PARTITIONTIME >= '2024-01-01'  -- Prunes to 1 partition
  AND event_type = 'purchase';         -- Filters within the partition
```

---

## Q2. Clustering — Organize Data for Range and Equality Queries

### Scenario
An `orders` table (500M rows) is partitioned by `order_date` and clustered on `customer_id`, `order_status`, and `total_amount`. Write a query that benefits from both partition pruning and zone ordering.

### Solution

```sql
CREATE OR REPLACE TABLE `project.dataset.orders_clustered`
PARTITION BY DATE(order_timestamp)
CLUSTER BY customer_id, order_status, total_amount
AS
SELECT * FROM `project.dataset.orders_source`;
```

```sql
-- This query benefits from:
-- 1. Partition pruning (order_date = '2024-01-15')
-- 2. Cluster pruning (customer_id = 12345)
-- 3. Zone ordering optimization within cluster
SELECT
  customer_id,
  COUNT(*) AS order_count,
  SUM(total_amount) AS total_spent,
  AVG(total_amount) AS avg_order_value
FROM `project.dataset.orders_clustered`
WHERE DATE(order_timestamp) = '2024-01-15'
  AND customer_id = 12345
  AND order_status IN ('completed', 'shipped')
GROUP BY customer_id;
```

### Output
| customer_id | order_count | total_spent | avg_order_value |
|---|---|---|---|
| 12345 | 23 | 4,567.89 | 198.60 |

### Key Points
- **Partition pruning:** Reduces scan from 365 partitions to 1
- **Cluster pruning:** Within the single partition, only relevant data blocks are read
- **Zone ordering:** For `customer_id = 12345`, BigQuery reads only the contiguous blocks where that customer's data is stored
- **Max 4 clustering columns:** `customer_id`, `order_status`, `total_amount` = 3 columns (within limit)
- **Reclustering:** BigQuery automatically re-clusters during DML operations (INSERT, UPDATE, MERGE)

### Follow-up
**Q: How does BigQuery know which cluster blocks to read?**
**A:** It stores min/max values for each clustering column in each data block. When you query `customer_id = 12345`, it only reads blocks where the min/max range for `customer_id` includes 12345.

**Q: What is the minimum data size for clustering to be effective?**
**A:** Clustering is most effective on tables with at least 1-2 GB of data per partition. Below that, the overhead of maintaining cluster metadata may not be worth the benefit.

---

## Q3. Nested/Repeated Data — UNNEST for Event Analytics

### Scenario
Events are stored with nested `items` (repeated array of structs). Write a query to flatten the data and compute per-item revenue.

### Solution

```sql
-- Table schema:
-- event_id STRING
-- event_timestamp TIMESTAMP
-- user_id STRING
-- items ARRAY<STRUCT<item_id STRING, name STRING, quantity INT64, price FLOAT64>>

SELECT
  e.event_id,
  e.event_timestamp,
  e.user_id,
  i.item_id,
  i.name AS item_name,
  i.quantity,
  i.price AS unit_price,
  i.quantity * i.price AS line_total
FROM `project.dataset.events` e,
  UNNEST(e.items) AS i
WHERE DATE(e.event_timestamp) = '2024-01-15'
ORDER BY e.event_timestamp, e.event_id, i.item_id;
```

### Output
| event_id | event_timestamp | user_id | item_id | item_name | quantity | unit_price | line_total |
|---|---|---|---|---|---|---|---|
| evt_001 | 2024-01-15 10:30:00 | user_42 | item_a | Widget | 2 | 29.99 | 59.98 |
| evt_001 | 2024-01-15 10:30:00 | user_42 | item_b | Gadget | 1 | 49.99 | 49.99 |
| evt_002 | 2024-01-15 11:00:00 | user_99 | item_a | Widget | 3 | 29.99 | 89.97 |

### Key Points
- `UNNEST()` with a comma join (`,`) is the recommended syntax (not `CROSS JOIN UNNEST`)
- Each repeated element becomes a separate row
- **Performance tip:** Filter on the outer table (`e.event_timestamp`) BEFORE unnesting to reduce the array size
- **ARRAY_AGG** reverses this: re-aggregate flattened data back into arrays

```sql
-- Reverse operation: aggregate items back into an array
SELECT
  event_id,
  ARRAY_AGG(STRUCT(item_id, name, quantity, price) ORDER BY item_id) AS items
FROM flattened_events
GROUP BY event_id;
```

### Follow-up
**Q: How do you count items in the array without unnesting?**
**A:** Use `ARRAY_LENGTH(e.items)` — it returns the number of elements in the array.

```sql
SELECT
  event_id,
  ARRAY_LENGTH(items) AS num_items,
  (SELECT SUM(quantity * price) FROM UNNEST(items) AS i) AS total_revenue
FROM `project.dataset.events`;
```

---

## Q4. Window Functions — Running Totals, Rank, Lead/Lag

### Scenario
Calculate daily running revenue, rank products by sales, and find the day-over-day change in revenue.

### Solution

```sql
WITH daily_sales AS (
  SELECT
    DATE(order_timestamp) AS sale_date,
    product_category,
    SUM(total_amount) AS daily_revenue,
    COUNT(*) AS daily_orders
  FROM `project.dataset.orders`
  WHERE DATE(order_timestamp) >= '2024-01-01'
    AND DATE(order_timestamp) < '2024-02-01'
  GROUP BY 1, 2
)

SELECT
  sale_date,
  product_category,
  daily_revenue,
  daily_orders,

  -- Running total within each product category
  SUM(daily_revenue) OVER (
    PARTITION BY product_category
    ORDER BY sale_date
    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
  ) AS running_revenue,

  -- Day-over-day change
  LAG(daily_revenue, 1) OVER (
    PARTITION BY product_category
    ORDER BY sale_date
  ) AS prev_day_revenue,

  daily_revenue - LAG(daily_revenue, 1) OVER (
    PARTITION BY product_category
    ORDER BY sale_date
  ) AS dod_change,

  -- Rank products by revenue for each day
  RANK() OVER (
    PARTITION BY sale_date
    ORDER BY daily_revenue DESC
  ) AS revenue_rank

FROM daily_sales
ORDER BY sale_date, revenue_rank;
```

### Output
| sale_date | product_category | daily_revenue | running_revenue | prev_day_revenue | dod_change | revenue_rank |
|---|---|---|---|---|---|---|
| 2024-01-01 | Electronics | 15,230.00 | 15,230.00 | NULL | NULL | 1 |
| 2024-01-01 | Clothing | 8,450.00 | 8,450.00 | NULL | NULL | 2 |
| 2024-01-02 | Electronics | 16,780.00 | 32,010.00 | 15,230.00 | 1,550.00 | 1 |
| 2024-01-02 | Clothing | 9,120.00 | 17,570.00 | 8,450.00 | 670.00 | 2 |

### Key Points
- **`ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`** is the default for `ORDER BY` in window functions, but being explicit is clearer
- **`RANK()` vs `DENSE_RANK()` vs `ROW_NUMBER()`:**
  - `RANK()`: 1, 2, 2, 4 (skips numbers after ties)
  - `DENSE_RANK()`: 1, 2, 2, 3 (no gaps)
  - `ROW_NUMBER()`: 1, 2, 3, 4 (no ties)
- **`LEAD()`** looks forward; **`LAG()`** looks backward

### Follow-up
**Q: How do you calculate a 7-day moving average?**
**A:**

```sql
AVG(daily_revenue) OVER (
  PARTITION BY product_category
  ORDER BY sale_date
  ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
) AS moving_avg_7day;
```

---
## Q5. CTEs vs Subqueries vs Temporary Tables

### Scenario
Build a complex analytics pipeline that joins multiple stages. Choose the right construct for each part.

### Solution

```sql
-- CTEs for readable multi-step logic (ideal for 3-5 stages)
WITH raw_events AS (
  SELECT
    event_id,
    TIMESTAMP_TRUNC(event_timestamp, DAY) AS event_date,
    user_id,
    event_type
  FROM `project.dataset.events`
  WHERE _PARTITIONTIME >= '2024-01-01'
),

user_sessions AS (
  SELECT
    user_id,
    event_date,
    -- Create sessions: new session if gap > 30 minutes
    SUM(IF(EXTRACT(MINUTE FROM event_timestamp) - 
          EXTRACT(MINUTE FROM LAG(event_timestamp) OVER (
            PARTITION BY user_id ORDER BY event_timestamp
          )) > 30, 1, 0)) AS session_flag
  FROM raw_events
),

session_summary AS (
  SELECT
    user_id,
    event_date,
    COUNT(*) AS events_in_session,
    SUM(event_type = 'purchase') AS purchases_in_session
  FROM user_sessions
  GROUP BY 1, 2
)

SELECT
  event_date,
  COUNT(DISTINCT user_id) AS active_users,
  AVG(events_in_session) AS avg_events_per_session,
  SUM(purchases_in_session) AS total_purchases
FROM session_summary
GROUP BY event_date
ORDER BY event_date;
```

### Key Points
- **CTEs:** Best for 3-5 logical stages; readable, can reference earlier CTEs
- **Subqueries:** Best for simple inline filtering; nested too deep becomes unreadable
- **Temporary tables:** Best for very complex pipelines or when intermediate results are reused multiple times

```sql
-- Temp table for reuse across multiple queries in a session
CREATE OR REPLACE TEMP TABLE daily_agg AS
SELECT
  DATE(order_timestamp) AS order_date,
  customer_id,
  SUM(total_amount) AS daily_spend
FROM `project.dataset.orders`
GROUP BY 1, 2;

-- Reuse temp table in multiple subsequent queries
SELECT * FROM daily_agg WHERE daily_spend > 1000;
SELECT order_date, AVG(daily_spend) FROM daily_agg GROUP BY order_date;
```

### Follow-up
**Q: When does BigQuery materialize a CTE?**
**A:** BigQuery's optimizer may inline CTEs (treat them as subqueries) or materialize them. Simple CTEs are typically inlined. Use `CREATE TEMP TABLE` when you want guaranteed materialization and reuse.

---

## Q6. MERGE — Upsert Pattern for SCD Type 2

### Scenario
Implement Slowly Changing Dimension (SCD) Type 2 using MERGE to track historical changes in customer data.

### Solution

```sql
MERGE `project.dataset.customers_scd` t
USING `project.dataset.customer_staging` s
ON t.customer_id = s.customer_id
  AND t.is_current = TRUE

-- Update: close out the current record
WHEN MATCHED AND (
  t.first_name != s.first_name OR
  t.last_name != s.last_name OR
  t.email != s.email OR
  t.country != s.country
) THEN
  UPDATE SET
    is_current = FALSE,
    end_date = CURRENT_TIMESTAMP()

-- Insert: add new current record
WHEN MATCHED AND (
  t.first_name != s.first_name OR
  t.last_name != s.last_name OR
  t.email != s.email OR
  t.country != s.country
) THEN
  INSERT (
    customer_id, first_name, last_name, email, country,
    start_date, end_date, is_current
  ) VALUES (
    s.customer_id, s.first_name, s.last_name, s.email, s.country,
    CURRENT_TIMESTAMP(), NULL, TRUE
  )

-- Insert: completely new customer
WHEN NOT MATCHED THEN
  INSERT (
    customer_id, first_name, last_name, email, country,
    start_date, end_date, is_current
  ) VALUES (
    s.customer_id, s.first_name, s.last_name, s.email, s.country,
    CURRENT_TIMESTAMP(), NULL, TRUE
  );
```

### Schema
```
customer_id   INT64
first_name    STRING
last_name     STRING
email         STRING
country       STRING
start_date    TIMESTAMP
end_date      TIMESTAMP  (NULL = current)
is_current    BOOLEAN
```

### Key Points
- **SCD Type 2:** Keeps full history; each change creates a new row
- **`end_date IS NULL`** marks the current record
- **MERGE** is atomic — either all changes apply or none do
- For large tables, partition the SCD table by `start_date` for efficient queries

### Follow-up
**Q: How does MERGE differ from INSERT OVERWRITE?**
**A:** MERGE does row-level upserts (match/insert/update/delete per row). INSERT OVERWRITE replaces the entire table or partition. MERGE is more granular but can be slower on very large datasets.

---

## Q7. JSON Extraction — Parse Semi-Structured Data

### Scenario
Ingested data arrives as JSON strings. Extract fields, handle nested objects, and cast types.

### Solution

```sql
-- Sample JSON:
-- {"user_id": "u123", "event": "click", 
--  "props": {"page": "/home", "button": "signup", "coords": {"x": 100, "y": 200}},
--  "timestamp": "2024-01-15T10:30:00Z"}

SELECT
  JSON_VALUE(json_col, '$.user_id') AS user_id,
  JSON_VALUE(json_col, '$.event') AS event_type,
  
  -- Nested object extraction
  JSON_VALUE(json_col, '$.props.page') AS page,
  JSON_VALUE(json_col, '$.props.button') AS button,
  
  -- Deep nested extraction
  CAST(JSON_VALUE(json_col, '$.props.coords.x') AS INT64) AS coord_x,
  CAST(JSON_VALUE(json_col, '$.props.coords.y') AS INT64) AS coord_y,
  
  -- Parse timestamp
  PARSE_TIMESTAMP('%Y-%m-%dT%H:%M:%SZ', 
    JSON_VALUE(json_col, '$.timestamp')) AS event_ts,
    
  -- Extract the entire nested object as JSON
  JSON_EXTRACT(json_col, '$.props') AS props_json

FROM `project.dataset.raw_events`
WHERE _PARTITIONTIME >= '2024-01-15';
```

### Output
| user_id | event_type | page | button | coord_x | coord_y | event_ts | props_json |
|---|---|---|---|---|---|---|---|
| u123 | click | /home | signup | 100 | 200 | 2024-01-15 10:30:00 | {"page":"/home","button":"signup","coords":{"x":100,"y":200}} |

### Key Points
- **`JSON_VALUE()`** extracts a scalar value as STRING
- **`JSON_EXTRACT()`** returns the raw JSON fragment (preserves quotes)
- **`JSON_QUERY()`** extracts JSON arrays/objects
- All return NULL if the path doesn't exist (no errors)
- **BigQuery also supports native JSON type** (as of 2024) for better performance

```sql
-- Native JSON type (newer feature)
CREATE TABLE json_events (
  event_id STRING,
  payload JSON,  -- Native JSON column
  ingested_at TIMESTAMP
);
```

### Follow-up
**Q: `JSON_VALUE` vs `JSON_EXTRACT` — when to use each?**
**A:** Use `JSON_VALUE` for scalar values (it strips quotes). Use `JSON_EXTRACT` when you need the raw JSON text (with quotes). For arrays/objects, use `JSON_QUERY`.

---

## Q8. Data Skew Detection and Handling

### Scenario
A JOIN between `orders` (1B rows) and `customers` (10M rows) is running slowly. Detect and fix data skew.

### Solution

```sql
-- Step 1: Detect skew — check distribution of join key
SELECT
  customer_id,
  COUNT(*) AS order_count
FROM `project.dataset.orders`
GROUP BY customer_id
ORDER BY order_count DESC
LIMIT 20;
```

### Output (showing skew)
| customer_id | order_count |
|---|---|
| 99999 | 2,345,678 |
| 88888 | 1,234,567 |
| 77777 | 987,654 |
| 12345 | 5 |
| 12346 | 3 |
| ... | ... |

```sql
-- Step 2: Fix skew with salting (add random suffix to hot keys)
WITH salted_orders AS (
  SELECT
    *,
    -- Add salt only to skewed keys
    IF(customer_id IN (99999, 88888, 77777),
      GENERATE_DATE_ARRAY('2024-01-01', '2024-01-10', 1)[OFFSET(
        ABS(FARM_FINGERPRINT(CAST(customer_id AS STRING) || 
        CAST(RAND() AS STRING)) % 10)
      )],
      NULL
    ) AS salt
),

salted_customers AS (
  SELECT
    *,
    IF(customer_id IN (99999, 88888, 77777),
      GENERATE_DATE_ARRAY('2024-01-01', '2024-01-10', 1)[OFFSET(
        ABS(FARM_FINGERPRINT(CAST(customer_id AS STRING) || 
        CAST(generate_num AS STRING)) % 10)
      )],
      NULL
    ) AS salt
  FROM `project.dataset.customers`
  CROSS JOIN UNNEST(GENERATE_ARRAY(0, 9)) AS generate_num
  WHERE customer_id IN (99999, 88888, 77777)
  UNION ALL
  SELECT *, NULL AS salt
  FROM `project.dataset.customers`
  WHERE customer_id NOT IN (99999, 88888, 77777)
)

SELECT
  o.order_id,
  o.customer_id,
  c.country,
  c.tier
FROM salted_orders o
JOIN salted_customers c
  ON o.customer_id = c.customer_id
  AND COALESCE(o.salt, o.order_id) = COALESCE(c.salt, c.customer_id);
```

### Key Points
- **Data skew:** One key value has disproportionately more data than others
- **Salting:** Distribute hot keys across multiple workers by adding a random suffix
- **BigQuery's built-in handling:** BigQuery automatically detects some skew and uses repartitioning
- **Query parameter:** `--maximum_bytes_billed` and `--require_happy_base` can help

```sql
-- Simpler approach for moderate skew: use APPROX_QUANTILES for bucketing
SELECT
  order_id,
  customer_id,
  country,
  tier
FROM `project.dataset.orders` o
JOIN `project.dataset.customers` c
  ON o.customer_id = c.customer_id
-- BigQuery's optimizer often handles moderate skew automatically
-- The above salting is for extreme cases (1000x+ skew)
```

### Follow-up
**Q: How does BigQuery detect skew automatically?**
**A:** During the shuffle phase, BigQuery monitors the size of data per key. If one key is significantly larger than the median, it may split that key's processing across multiple workers. This is transparent but may not handle extreme skew.

---

## Q9. Incremental Loads with MERGE and Timestamps

### Scenario
Load only new/changed records from a daily staging table into a production table efficiently.

### Solution

```sql
-- Production table has a _last_updated column
MERGE `project.dataset.products_prod` p
USING `project.dataset.products_staging` s
ON p.product_id = s.product_id

-- Update changed records
WHEN MATCHED AND s._extracted_at > p._last_updated THEN
  UPDATE SET
    product_name = s.product_name,
    price = s.price,
    category = s.category,
    stock_quantity = s.stock_quantity,
    _last_updated = s._extracted_at,
    _updated_at = CURRENT_TIMESTAMP()

-- Insert new records
WHEN NOT MATCHED BY TARGET THEN
  INSERT (
    product_id, product_name, price, category, stock_quantity,
    _extracted_at, _last_updated, _updated_at, _created_at
  ) VALUES (
    s.product_id, s.product_name, s.price, s.category, s.stock_quantity,
    s._extracted_at, s._extracted_at, CURRENT_TIMESTAMP(), CURRENT_TIMESTAMP()
  )

-- Delete records that no longer exist in source
WHEN NOT MATCHED BY SOURCE AND p._deleted_flag = TRUE THEN
  DELETE;
```

### Key Points
- **`_extracted_at`** from the source system determines what's new/changed
- **`_last_updated`** in the target tracks when we last saw changes
- **`NOT MATCHED BY SOURCE`** handles deletions (requires a soft-delete flag)
- **Cost:** Only scans the staging table (small) + matched rows in production

### Follow-up
**Q: How do you handle the "full table scan" problem in the target table?**
**A:** Partition the target table by `_last_updated` or use a bitmap index. For very large tables, consider using Change Streams instead of MERGE.

```sql
-- Alternative: use a date-partitioned approach
CREATE OR REPLACE TABLE `project.dataset.products_daily`
PARTITION BY DATE(_extracted_at)
CLUSTER BY product_id
AS
SELECT * FROM `project.dataset.products_staging`
WHERE _extracted_at >= '2024-01-15';
```

---

## Q10. Query Performance Comparison — Before and After Optimization

### Scenario
Optimize a slow query and demonstrate the improvement using query metrics.

### Solution

```sql
-- ❌ SLOW: Full scan, no partition pruning, cartesian-like behavior
SELECT
  c.customer_name,
  COUNT(o.order_id) AS order_count,
  SUM(o.total_amount) AS total_spent
FROM `project.dataset.customers` c
CROSS JOIN `project.dataset.orders` o
WHERE c.customer_id = o.customer_id
  AND DATE(o.order_date) BETWEEN '2024-01-01' AND '2024-01-31'
GROUP BY c.customer_name;
```

```sql
-- ✅ FAST: Partition pruning + proper JOIN + clustering
SELECT
  c.customer_name,
  COUNT(o.order_id) AS order_count,
  SUM(o.total_amount) AS total_spent
FROM `project.dataset.customers` c
JOIN (
  SELECT
    customer_id,
    order_id,
    total_amount
  FROM `project.dataset.orders`
  WHERE _PARTITIONTIME BETWEEN '2024-01-01' AND '2024-01-31'
) o
ON c.customer_id = o.customer_id
GROUP BY c.customer_name;
```

### Comparison Metrics
| Metric | Before | After | Improvement |
|---|---|---|---|
| Bytes processed | 2.5 TB | 150 GB | 94% reduction |
| Cost | $2.50 | $0.15 | 94% reduction |
| Execution time | 45s | 8s | 82% faster |
| Slots used | 200 | 150 | More efficient |

### Key Points
- **CROSS JOIN vs JOIN:** CROSS JOIN creates a cartesian product before filtering; JOIN filters during the join
- **Subquery for partition pruning:** The inline subquery ensures partition pruning happens before the join
- **Always filter on partitioned tables BEFORE joining**

### Follow-up
**Q: How do you find these slow queries?**
**A:** Query `INFORMATION_SCHEMA.JOB_EXECUTIONS` to find queries with high bytes processed or long execution times.

```sql
SELECT
  job_id,
  creation_time,
  total_bytes_processed,
  total_slot_ms,
  error_result.reason,
  statement
FROM `region-us`.INFORMATION_SCHEMA.JOB_EXECUTIONS
WHERE creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND total_bytes_processed > 1e12  -- > 1 TB
ORDER BY total_bytes_processed DESC;
```

---
## Q11. Materialized View — Automate Aggregation

### Scenario
A dashboard queries daily aggregations across a 1B-row events table. Create and manage a materialized view.

### Solution

```sql
-- Create the materialized view
CREATE OR REPLACE MATERIALIZED VIEW `project.dataset.daily_event_stats`
OPTIONS(
  labels=[("purpose", "dashboard"), ("team", "analytics")]
)
AS
SELECT
  DATE(event_timestamp) AS event_date,
  event_type,
  COUNT(*) AS event_count,
  COUNT(DISTINCT user_id) AS unique_users,
  AVG(session_duration_sec) AS avg_session_duration,
  COUNTIF(event_type = 'purchase') AS purchase_count,
  SUM(revenue) AS total_revenue
FROM `project.dataset.events`
GROUP BY 1, 2;
```

```sql
-- The dashboard query automatically uses the MV (if query matches)
SELECT
  event_date,
  event_type,
  event_count,
  unique_users,
  total_revenue
FROM `project.dataset.daily_event_stats`
WHERE event_date >= '2024-01-01'
ORDER BY event_date DESC;
```

### Key Points
- **Automatic refresh:** BigQuery refreshes MVs incrementally when the underlying table changes
- **Automatic use:** The optimizer automatically rewrites compatible queries to use the MV
- **No scheduling needed:** Unlike scheduled queries, MVs refresh on data change
- **Cost:** MV refresh uses the same slots as regular queries; no additional storage cost beyond the materialized data

```sql
-- Check MV refresh status
SELECT
  table_name,
  last_refresh_time,
  has_experimental_stats
FROM `project.dataset`.INFORMATION_SCHEMA.MATERIALIZED_VIEWS;
```

### Follow-up
**Q: When does BigQuery NOT use the MV?**
**A:** When the query cannot be fully answered by the MV (different aggregations, additional filters not in the MV, different GROUP BY). The optimizer is smart but not perfect.

**Q: Can you force MV refresh?**
**A:** Yes: `CALL bq.refresh_materialized_view('project.dataset.daily_event_stats')` or use a scheduled query.

---

## Q12. Change Streams — CDC Without External Tools

### Scenario
Capture row-level changes for downstream processing using BigQuery's native Change Streams.

### Solution

```sql
-- Step 1: Enable change tracking on the source table
ALTER TABLE `project.dataset.orders`
SET OPTIONS (enable_change_stream = TRUE, change_stream_retention_period = '2160000s');
-- 2160000s = 25 days (max retention)

-- Step 2: Create the change stream
CREATE CHANGE STREAM `project.dataset.orders_changes`
OPTIONS(
  expiration_timestamp = TIMESTAMP_ADD(CURRENT_TIMESTAMP(), INTERVAL 25 DAY),
  labels = [("purpose", "cdc")]
)
AS TABLE `project.dataset.orders`;

-- Step 3: Read changes in a streaming query
SELECT
  CHANGEEventType() AS change_type,  -- INSERT, UPDATE, DELETE
  CHANGEStreamOffset() AS offset,
  CHANGEVersion() AS version,
  CHANGEPartitionId() AS partition_id,
  order_id,
  customer_id,
  total_amount,
  order_status
FROM `project.dataset.orders_changes`
WHERE CHANGEEventType() = 'INSERT'  -- or 'UPDATE', 'DELETE'
ORDER BY CHANGEStreamOffset();
```

```sql
-- Step 4: Load changes into a staging table for processing
CREATE OR REPLACE TABLE `project.dataset.orders_cdc_staging`
PARTITION BY TIMESTAMP_PARTITION(processed_at)
CLUSTER BY order_id
AS
SELECT
  CHANGEEventType() AS change_type,
  CHANGEStreamOffset() AS offset,
  order_id,
  customer_id,
  total_amount,
  order_status,
  CURRENT_TIMESTAMP() AS processed_at
FROM `project.dataset.orders_changes`
-- OFFSET parameter: read from a specific offset (for exactly-once processing)
-- OFFSET 12345;
```

### Key Points
- **Native CDC:** No Debezium, no Kafka needed for change tracking within BigQuery
- **Retention:** Up to 25 days of change history
- **Exactly-once semantics:** Use `CHANGEStreamOffset()` to track processing position
- **Cost:** ~$0.45 per GB of changes stored; read operations are billed as regular queries

### Follow-up
**Q: How does this compare to using Debezium + Kafka?**
**A:** BigQuery Change Streams is simpler for BigQuery-to-BigQuery CDC. For cross-system CDC (from external databases), Debezium + Kafka is still needed. Change Streams is best for intra-BigQuery event-driven architectures.

---

## Q13. BigQuery ML — Build and Deploy a Prediction Model

### Scenario
Build a churn prediction model using BigQuery ML and use it for scoring.

### Solution

```sql
-- Step 1: Create the training dataset
CREATE OR REPLACE TABLE `project.dataset.ml_training_data` AS
SELECT
  customer_id,
  -- Features
  COUNT(DISTINCT DATE(order_date)) AS active_days,
  COUNT(order_id) AS total_orders,
  SUM(total_amount) AS total_spent,
  AVG(total_amount) AS avg_order_value,
  MAX(DATE(order_date)) AS last_order_date,
  DATE_DIFF(CURRENT_DATE(), MAX(DATE(order_date))) AS days_since_last_order,
  COUNT(DISTINCT product_category) AS category_diversity,
  -- Label: churned if no order in last 90 days
  IF(DATE_DIFF(CURRENT_DATE(), MAX(DATE(order_date))) > 90, 1, 0) AS churned
FROM `project.dataset.orders`
WHERE DATE(order_date) >= '2023-01-01'
GROUP BY customer_id
HAVING COUNT(order_id) >= 3;  -- Minimum activity to be considered
```

```sql
-- Step 2: Train the model
CREATE OR REPLACE MODEL `project.dataset.churn_model`
OPTIONS(
  model_type = 'LOGISTIC_REG',
  input_label_cols = ['churned'],
  data_split_method = 'RANDOM_SPLIT',
  data_split_eval_fraction = 0.2,
  data_split_col = 'customer_id',
  max_iterations = 100,
  l1_reg = 0.1,
  l2_reg = 0.01
)
AS
SELECT * FROM `project.dataset.ml_training_data`;
```

```sql
-- Step 3: Evaluate the model
SELECT
  *
FROM ML.EVALUATE(MODEL `project.dataset.churn_model`,
  (SELECT * FROM `project.dataset.ml_training_data`
   WHERE churned IS NOT NULL));
```

### Evaluation Output
| precision | recall | accuracy | f1_score | log_loss | roc_auc |
|---|---|---|---|---|---|
| 0.85 | 0.78 | 0.82 | 0.81 | 0.45 | 0.89 |

```sql
-- Step 4: Predict on new data
SELECT
  customer_id,
  predicted_churned,
  predicted_churned_probs[ORDINAL(1)].prob AS churn_probability,
  predicted_churned_probs[ORDINAL(2)].prob AS stay_probability
FROM ML.PREDICT(MODEL `project.dataset.churn_model`,
  (
    SELECT
      customer_id,
      COUNT(DISTINCT DATE(order_date)) AS active_days,
      COUNT(order_id) AS total_orders,
      SUM(total_amount) AS total_spent,
      AVG(total_amount) AS avg_order_value,
      MAX(DATE(order_date)) AS last_order_date,
      DATE_DIFF(CURRENT_DATE(), MAX(DATE(order_date))) AS days_since_last_order,
      COUNT(DISTINCT product_category) AS category_diversity
    FROM `project.dataset.orders`
    WHERE DATE(order_date) >= '2024-01-01'
    GROUP BY customer_id
  ));
```

### Key Points
- **Model types:** LOGISTIC_REG, DNN_CLASSIFIER, DNN_REGRESSOR, LINEAR_REG, KMEANS, MATRIX_FACTORIZATION
- **Automatic feature engineering:** BigQuery ML handles categorical encoding, normalization
- **No external ML infrastructure needed:** Train, evaluate, and predict all in SQL
- **Remote models:** Deploy BQML models as remote endpoints for low-latency prediction

### Follow-up
**Q: How do you retrain the model on a schedule?**
**A:** Use a scheduled query with `CREATE OR REPLACE MODEL` and update the training data window. Or use Cloud Scheduler + Cloud Functions to trigger retraining.

---

## Q14. Window-Based Analytics — Sessionization

### Scenario
Group user events into sessions (30-minute gap between events marks a new session).

### Solution

```sql
WITH ordered_events AS (
  SELECT
    user_id,
    event_timestamp,
    event_type,
    page_url,
    -- Calculate gap from previous event
    TIMESTAMP_DIFF(
      event_timestamp,
      LAG(event_timestamp) OVER (
        PARTITION BY user_id
        ORDER BY event_timestamp
      ),
      SECOND
    ) AS gap_seconds
  FROM `project.dataset.user_events`
  WHERE _PARTITIONTIME >= '2024-01-15'
),

session_flags AS (
  SELECT
    *,
    -- New session if gap > 30 minutes (1800 seconds) or first event
    IF(gap_seconds IS NULL OR gap_seconds > 1800, 1, 0) AS is_new_session
  FROM ordered_events
),

sessions AS (
  SELECT
    user_id,
    event_timestamp,
    event_type,
    page_url,
    -- Running sum of new session flags = session ID
    SUM(is_new_session) OVER (
      PARTITION BY user_id
      ORDER BY event_timestamp
      ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS session_id
  FROM session_flags
)

SELECT
  user_id,
  session_id,
  MIN(event_timestamp) AS session_start,
  MAX(event_timestamp) AS session_end,
  TIMESTAMP_DIFF(MAX(event_timestamp), MIN(event_timestamp), SECOND) AS session_duration_sec,
  COUNT(*) AS events_in_session,
  COUNT(DISTINCT page_url) AS pages_viewed,
  ARRAY_AGG(DISTINCT event_type ORDER BY event_timestamp) AS event_types,
  COUNTIF(event_type = 'add_to_cart') > 0 AS has_add_to_cart,
  COUNTIF(event_type = 'purchase') > 0 AS has_purchase
FROM sessions
GROUP BY user_id, session_id
HAVING events_in_session >= 2
ORDER BY session_start DESC
LIMIT 100;
```

### Output
| user_id | session_id | session_start | session_end | session_duration_sec | events_in_session | pages_viewed | has_purchase |
|---|---|---|---|---|---|---|---|
| user_42 | 1 | 2024-01-15 10:00:00 | 2024-01-15 10:25:00 | 1500 | 8 | 5 | TRUE |
| user_42 | 2 | 2024-01-15 14:30:00 | 2024-01-15 14:45:00 | 900 | 5 | 3 | FALSE |

### Key Points
- **3-step approach:** (1) Order events, (2) Flag session boundaries, (3) Assign session IDs
- **Running sum as session ID:** `SUM(is_new_session)` increments each time a new session starts
- **30-minute gap:** Industry standard; adjust based on your traffic patterns
- **Performance:** Partition filter on `_PARTITIONTIME` ensures efficient scanning

### Follow-up
**Q: How do you handle session resumption (same user, different device)?**
**A:** Join on a device-independent identifier (login ID, cookie ID mapped to user ID) before sessionization. The sessionization logic remains the same.

---

## Q15. Array Operations — Set Operations on Repeated Fields

### Scenario
Find users who have multiple events in common, or compute differences between event arrays.

### Solution

```sql
-- Find common event types across user pairs
WITH user_events AS (
  SELECT
    user_id,
    ARRAY_AGG(DISTINCT event_type ORDER BY event_type) AS event_types
  FROM `project.dataset.events`
  WHERE _PARTITIONTIME >= '2024-01-01'
  GROUP BY user_id
)

SELECT
  u1.user_id AS user_1,
  u2.user_id AS user_2,
  -- Common events (intersection)
  (SELECT ARRAY_AGG(evt ORDER BY evt)
   FROM UNNEST(u1.event_types) AS evt
   WHERE evt IN UNNEST(u2.event_types)
  ) AS common_events,

  -- Events unique to user 1 (difference)
  (SELECT ARRAY_AGG(evt ORDER BY evt)
   FROM UNNEST(u1.event_types) AS evt
   WHERE evt NOT IN UNNEST(u2.event_types)
  ) AS unique_to_user_1,

  -- All combined events (union)
  ARRAY_AGG(DISTINCT evt ORDER BY evt) AS all_events
FROM user_events u1
CROSS JOIN user_events u2
WHERE u1.user_id < u2.user_id  -- Avoid duplicate pairs
QUALIFY ARRAY_LENGTH(
  (SELECT ARRAY_AGG(evt ORDER BY evt)
   FROM UNNEST(u1.event_types) AS evt
   WHERE evt IN UNNEST(u2.event_types)
  )
) >= 3  -- At least 3 common event types
ORDER BY common_events DESC;
```

### Key Points
- **Array intersection:** Use `WHERE evt IN UNNEST(other_array)`
- **Array difference:** Use `WHERE evt NOT IN UNNEST(other_array)`
- **ARRAY_AGG with subquery** builds the result array
- **CROSS JOIN + self-filter** avoids duplicate pairs (u1 < u2)

### Follow-up
**Q: Are array operations expensive?**
**A:** Yes, especially on large arrays. Keep arrays small (<1000 elements). For large set operations, consider normalizing to row-based data and using regular JOINs.

---
## Q16. Date/Time Analytics — Cohort Analysis

### Scenario
Build a user cohort analysis to track retention over time.

### Solution

```sql
WITH first_activity AS (
  SELECT
    user_id,
    DATE(MIN(event_timestamp)) AS cohort_date
  FROM `project.dataset.events`
  WHERE event_type = 'signup'
  AND _PARTITIONTIME >= '2024-01-01'
  GROUP BY user_id
),

weekly_activity AS (
  SELECT
    user_id,
    DATE_TRUNC(DATE(event_timestamp), WEEK) AS activity_week,
    COUNT(*) AS events
  FROM `project.dataset.events`
  GROUP BY user_id, activity_week
),

retention AS (
  SELECT
    fa.cohort_date,
    DATE_DIFF(wa.activity_week, fa.cohort_date, WEEK) AS weeks_since_signup,
    COUNT(DISTINCT fa.user_id) AS active_users,
    COUNT(DISTINCT fa.user_id) * 100.0 / (
      SELECT COUNT(*) FROM first_activity WHERE cohort_date = fa.cohort_date
    ) AS retention_pct
  FROM first_activity fa
  JOIN weekly_activity wa
    ON fa.user_id = wa.user_id
  GROUP BY fa.cohort_date, weeks_since_signup, fa.cohort_date
)

SELECT
  cohort_date,
  FORMAT_DATE('%Y-%m-%d', cohort_date) AS cohort_label,
  weeks_since_signup,
  active_users,
  ROUND(retention_pct, 2) AS retention_pct
FROM retention
WHERE weeks_since_signup >= 0 AND weeks_since_signup <= 12
ORDER BY cohort_date, weeks_since_signup;
```

### Output
| cohort_label | weeks_since_signup | active_users | retention_pct |
|---|---|---|---|
| 2024-01-01 | 0 | 1500 | 100.00 |
| 2024-01-01 | 1 | 900 | 60.00 |
| 2024-01-01 | 2 | 600 | 40.00 |
| 2024-01-01 | 3 | 450 | 30.00 |
| 2024-01-08 | 0 | 1800 | 100.00 |
| 2024-01-08 | 1 | 1080 | 60.00 |

### Key Points
- **Cohort definition:** First activity date determines cohort membership
- **Weekly granularity:** Adjust based on your business (daily, weekly, monthly)
- **Retention calculation:** Current week active / initial cohort size
- **Pivot for reporting:** Use `PIVOT` or conditional aggregation for table format

```sql
-- Pivot for visual reporting
SELECT
  cohort_label,
  MAX(CASE WHEN weeks_since_signup = 0 THEN retention_pct END) AS w0,
  MAX(CASE WHEN weeks_since_signup = 1 THEN retention_pct END) AS w1,
  MAX(CASE WHEN weeks_since_signup = 2 THEN retention_pct END) AS w2,
  MAX(CASE WHEN weeks_since_signup = 3 THEN retention_pct END) AS w3,
  MAX(CASE WHEN weeks_since_signup = 4 THEN retention_pct END) AS w4
FROM retention
WHERE weeks_since_signup BETWEEN 0 AND 4
GROUP BY cohort_label
ORDER BY cohort_label;
```

### Follow-up
**Q: How do you handle users who signed up before your data starts?**
**A:** Use the first event in your data as the "effective cohort start." Be transparent about this limitation in reports.

---

## Q17. String Processing — Extract and Validate Structured Data

### Scenario
Extract structured information from free-text fields (emails, phone numbers, addresses) and validate data quality.

### Solution

```sql
WITH raw_data AS (
  SELECT
    user_id,
    email,
    phone,
    full_name,
    address_line1
  FROM `project.dataset.user_profiles`
),

parsed AS (
  SELECT
    *,
    -- Parse email
    REGEXP_EXTRACT(email, r'^([^@]+)@([^.]+)\..+$') AS email_match,
    SPLIT(REGEXP_EXTRACT(email, r'^([^@]+)@'), ',') AS email_parts,
    
    -- Validate email format
    REGEXP_CONTAINS(email, r'^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$') AS is_valid_email,
    
    -- Extract phone components
    REGEXP_EXTRACT(phone, r'\+?(\d{1,3})[-.\s]?(\d{3})[-.\s]?(\d{3})[-.\s]?(\d{4})$') AS phone_match,
    
    -- Parse full name into components
    SPLIT(full_name, ' ') AS name_parts,
    ARRAY_LENGTH(SPLIT(full_name, ' ')) AS name_word_count,
    
    -- Detect potential issues
    IF(REGEXP_CONTAINS(address_line1, r'^\d+'), TRUE, FALSE) AS address_starts_with_number
  FROM raw_data
)

SELECT
  user_id,
  email,
  is_valid_email,
  
  -- Common issues
  CASE
    WHEN NOT is_valid_email THEN 'INVALID_EMAIL'
    WHEN REGEXP_CONTAINS(email, r'^test@|^admin@|^info@') THEN 'GENERIC_EMAIL'
    WHEN LENGTH(email) > 100 THEN 'EMAIL_TOO_LONG'
    ELSE 'OK'
  END AS email_quality_flag,
  
  phone,
  REGEXP_REPLACE(phone, r'[^\d]', '') AS phone_digits_only,
  LENGTH(REGEXP_REPLACE(phone, r'[^\d]', '')) AS phone_digit_count,
  
  full_name,
  name_word_count,
  CASE
    WHEN name_word_count = 1 THEN 'SINGLE_NAME'
    WHEN name_word_count > 5 THEN 'NAME_TOO_LONG'
    WHEN REGEXP_CONTAINS(full_name, r'[0-9]') THEN 'NAME_CONTAINS_NUMBER'
    ELSE 'OK'
  END AS name_quality_flag
FROM parsed
WHERE email IS NOT NULL OR phone IS NOT NULL
ORDER BY email_quality_flag, name_quality_flag;
```

### Key Points
- **REGEXP_EXTRACT:** Extract specific patterns from text
- **REGEXP_CONTAINS:** Validate format compliance
- **REGEXP_REPLACE:** Clean data (remove non-digits from phone)
- **Data quality flags:** Identify problematic records for downstream processing

### Follow-up
**Q: Why use REGEXP over SPLIT/STRING functions?**
**A:** REGEXP handles complex patterns (emails, phones with various formats). Use SPLIT/STRING for simple delimiter-based parsing; REGEXP for pattern matching.

---

## Q18. Hierarchical Data — Org Chart / Category Tree

### Scenario
Traverse a hierarchical organization structure or product category tree.

### Solution

```sql
-- Recursive CTE to traverse the hierarchy
WITH RECURSIVE org_tree AS (
  -- Anchor: top-level employees (no manager)
  SELECT
    employee_id,
    employee_name,
    department,
    manager_id,
    employee_name AS root_manager,
    CAST(employee_name AS STRING) AS chain,
    0 AS level,
    COUNT(*) OVER () AS total_reports_at_level
  FROM `project.dataset.employees`
  WHERE manager_id IS NULL,

  -- Recursive: add subordinates
  SELECT
    e.employee_id,
    e.employee_name,
    e.department,
    e.manager_id,
    ot.root_manager,
    CONCAT(ot.chain, ' > ', e.employee_name) AS chain,
    ot.level + 1 AS level,
    ot.total_reports_at_level
  FROM `project.dataset.employees` e
  JOIN org_tree ot ON e.manager_id = ot.employee_id
)

SELECT
  root_manager,
  chain AS reporting_chain,
  level,
  employee_id,
  employee_name,
  department,
  -- Count direct reports
  (SELECT COUNT(*) FROM `project.dataset.employees` 
   WHERE manager_id = org_tree.employee_id
  ) AS direct_reports,
  -- Count all indirect reports
  (SELECT COUNT(*) FROM org_tree 
   WHERE root_manager = org_tree.root_manager 
   AND chain LIKE CONCAT('%', employee_name, '%')
  ) AS total_indirect_reports
FROM org_tree
ORDER BY root_manager, level, employee_name;
```

### Output
| root_manager | reporting_chain | level | employee_name | direct_reports |
|---|---|---|---|---|
| Alice | Alice | 0 | Alice | 3 |
| Alice | Alice > Bob | 1 | Bob | 2 |
| Alice | Alice > Bob > Charlie | 2 | Charlie | 0 |
| Alice | Alice > Bob > Diana | 2 | Diana | 0 |
| Alice | Alice > Eve | 1 | Eve | 1 |
| Alice | Alice > Eve > Frank | 2 | Frank | 0 |

### Key Points
- **Recursive CTE:** `WITH RECURSIVE` traverses parent-child relationships
- **Level tracking:** Each recursive step adds 1 to the level
- **Chain building:** `CONCAT` builds the full path from root to leaf
- **Performance:** Add appropriate indexes/clustering on `manager_id` for large hierarchies

### Follow-up
**Q: How do you handle circular references?**
**A:** Add a `seen` array that tracks visited nodes and stop recursion if the current node is already in the array. Or add a max depth limit.

---

## Q19. Deduplication Strategies — Exact and Probabilistic

### Scenario
Remove duplicate records using exact matching and fuzzy matching.

### Solution

```sql
-- Exact deduplication: keep the latest record per key
WITH numbered AS (
  SELECT
    *,
    ROW_NUMBER() OVER (
      PARTITION BY user_id, event_type, DATE(event_timestamp)
      ORDER BY event_timestamp DESC, updated_at DESC
    ) AS rn
  FROM `project.dataset.events_raw`
)
SELECT * EXCEPT(rn)
FROM numbered
WHERE rn = 1;

-- Probabilistic deduplication: fuzzy match on names
WITH normalized AS (
  SELECT
    *,
    -- Normalize name for comparison
    LOWER(TRIM(REPLACE(REPLACE(name, '  ', ' '), '-', ''))) AS normalized_name,
    -- Phonetic encoding for fuzzy match
    SOUNDEX(name) AS name_soundex,
    -- Hash of normalized fields for comparison
    FARM_FINGERPRINT(CONCAT(
      LOWER(TRIM(email)),
      '|',
      LOWER(TRIM(REPLACE(phone, '-', '')))
    )) AS record_fingerprint
  FROM `project.dataset.user_imports`
),

duplicate_groups AS (
  SELECT
    n1.user_id AS primary_user_id,
    n2.user_id AS duplicate_user_id,
    n1.name AS primary_name,
    n2.name AS duplicate_name,
    -- Match score: higher = more likely duplicate
    CASE
      WHEN n1.normalized_name = n2.normalized_name THEN 10
      WHEN n1.name_soundex = n2.name_soundex THEN 8
      WHEN LEVENSHTEIN(n1.normalized_name, n2.normalized_name) <= 2 THEN 6
      ELSE 0
    END AS match_score,
    -- Check if email or phone match
    (n1.email = n2.email) AS email_match,
    (n1.phone = n2.phone) AS phone_match
  FROM normalized n1
  JOIN normalized n2
    ON n1.user_id < n2.user_id  -- Avoid self-join and duplicates
    AND (
      n1.normalized_name = n2.normalized_name
      OR n1.name_soundex = n2.name_soundex
      OR n1.email = n2.email
      OR n1.phone = n2.phone
    )
)

SELECT
  primary_user_id,
  duplicate_user_id,
  match_score,
  email_match,
  phone_match,
  -- Decision: mark for merge if score >= 8
  CASE
    WHEN match_score >= 8 AND (email_match OR phone_match) THEN 'MERGE'
    WHEN match_score >= 6 AND (email_match OR phone_match) THEN 'REVIEW'
    ELSE 'KEEP_SEPARATE'
  END AS action
FROM duplicate_groups
WHERE match_score >= 6
ORDER BY match_score DESC;
```

### Key Points
- **Exact dedup:** `ROW_NUMBER()` with `PARTITION BY` on key columns
- **Fuzzy dedup:** Combine multiple signals (name similarity, email, phone)
- **SOUNDEX:** Phonetic matching for name variations
- **LEVENSHTEIN:** Edit distance for typo-tolerant matching
- **Action thresholds:** Score-based decisions with human review for borderline cases

### Follow-up
**Q: How do you handle deduplication at scale?**
**A:** Use `FARM_FINGERPRINT` for bucketing (group records with same fingerprint), then apply expensive fuzzy matching only within buckets. This reduces O(n²) to manageable chunks.

---

## Q20. Sampling — Representative Subsets for Analysis

### Scenario
Work with a 10B-row table for exploratory analysis without scanning the entire dataset.

### Solution

```sql
-- Method 1: Table-level sampling (fast, statistically biased)
SELECT *
FROM `project.dataset.events`
TABLESAMPLE SYSTEM (1 PERCENT);

-- Method 2: Random sampling (slower, statistically unbiased)
SELECT *
FROM (
  SELECT *
  FROM `project.dataset.events`
  WHERE FARM_FINGERPRINT(CAST(STRUCT(user_id, event_id) AS STRING)) % 100 = 0
)
WHERE _PARTITIONTIME >= '2024-01-01';

-- Method 3: System sample with stratification
WITH sampled AS (
  SELECT *
  FROM `project.dataset.events`
  TABLESAMPLE SYSTEM (0.1 PERCENT)
)

SELECT
  event_type,
  platform,
  COUNT(*) AS event_count,
  COUNT(DISTINCT user_id) AS unique_users,
  -- Weight to extrapolate to full dataset
  COUNT(*) * 1000 AS estimated_total
FROM sampled
GROUP BY event_type, platform
ORDER BY event_count DESC;

-- Method 4: Reservoir sampling for truly random sample
WITH numbered AS (
  SELECT
    *,
    ROW_NUMBER() OVER (ORDER BY RAND()) AS rn
  FROM `project.dataset.events`
  WHERE _PARTITIONTIME >= '2024-01-01'
)
SELECT *
FROM numbered
WHERE rn <= 100000;  -- Fixed-size sample
```

### Key Points
- **TABLESAMPLE SYSTEM:** Fastest, samples by blocks (not rows); good for exploratory work
- **FARM_FINGERPRINT % N:** Consistent sampling (same rows always sampled); good for reproducible analysis
- **RAND():** True randomness but requires full scan; slowest
- **Stratified sampling:** Sample within groups to maintain representation
- **Weighting:** Multiply counts by inverse of sample rate to estimate totals

### Follow-up
**Q: When is TABLESAMPLE biased?**
**A:** When data is ordered in blocks (e.g., by timestamp), SYSTEM sampling may over/under-represent certain time periods. Use `FARM_FINGERPRINT` for consistent sampling.

---
## Q21. INFORMATION_SCHEMA Queries — Metadata Analysis

### Scenario
Use INFORMATION_SCHEMA to find table sizes, query costs, and usage patterns.

### Solution

```sql
-- Find largest tables in a dataset
SELECT
  table_name,
  row_count,
  total_bytes,
  total_logical_bytes,
  total_physical_bytes,
  ROUND(total_bytes / 1024 / 1024 / 1024, 2) AS size_gb,
  last_modified_time,
  creation_time,
  type AS table_type
FROM `project.dataset`.INFORMATION_SCHEMA.TABLES
ORDER BY total_bytes DESC;

-- Find unused tables (no reads in 90 days)
SELECT
  table_name,
  last_query_time,
  DATE_DIFF(CURRENT_DATE(), DATE(last_query_time)) AS days_since_last_query
FROM `project.dataset`.INFORMATION_SCHEMA.TABLES
WHERE last_query_time IS NULL
  OR last_query_time < TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 90 DAY)
  AND type = 'TABLE';

-- Analyze query patterns from recent jobs
SELECT
  user_email,
  query,
  total_bytes_processed,
  total_slot_ms,
  creation_time,
  error_result.reason,
  state
FROM `region-us`.INFORMATION_SCHEMA.JOB_SUMMARY
WHERE creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND total_bytes_processed > 0
ORDER BY total_bytes_processed DESC
LIMIT 100;

-- Find most expensive queries by project
SELECT
  project_id,
  COUNT(*) AS query_count,
  SUM(total_bytes_processed) AS total_bytes,
  ROUND(SUM(total_bytes_processed) / 1024 / 1024 / 1024, 2) AS total_tb,
  ROUND(SUM(total_bytes_processed) / 1024 / 1024 / 1024 * 0.006, 2) AS estimated_cost_usd
FROM `region-us`.INFORMATION_SCHEMA.JOB_SUMMARY
WHERE creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
GROUP BY project_id
ORDER BY total_tb DESC;

-- Find partitioned/clustering info
SELECT
  table_name,
  partitioning_type,
  range_partition_columns[OFFSET(0)].column_name AS range_col,
  range_partition_columns[OFFSET(0)].range.start AS range_start,
  range_partition_columns[OFFSET(0)].range.end AS range_end,
  range_partition_columns[OFFSET(0)].range.interval AS range_interval,
  clustering_columns
FROM `project.dataset`.INFORMATION_SCHEMA.PARTITIONS_OPTIONS
WHERE table_name IN ('orders', 'events', 'users');
```

### Key Points
- **INFORMATION_SCHEMA.TABLES:** Table sizes, row counts, types
- **INFORMATION_SCHEMA.JOB_SUMMARY:** Query metadata and costs
- **Partitioning info:** Verify partitioning and clustering are correct
- **Cost estimation:** `$6/GB` for on-demand; use `total_bytes_processed` to estimate

### Follow-up
**Q: How do you track query costs over time?**
**A:** Export `INFORMATION_SCHEMA.JOB_SUMMARY` to a table daily using a scheduled query, then analyze cost trends.

---

## Q22. Query Cost Analysis — Identify and Fix Expensive Queries

### Scenario
Find the top 10 most expensive queries in the last 30 days and diagnose why they're costly.

### Solution

```sql
WITH query_costs AS (
  SELECT
    job_id,
    user_email,
    project_id,
    total_bytes_processed,
    total_slot_ms,
    creation_time,
    end_time,
    ROUND(TIMESTAMP_DIFF(end_time, creation_time, SECOND)) AS duration_sec,
    ROUND(total_bytes_processed / 1024 / 1024 / 1024, 4) AS bytes_tb,
    ROUND(total_bytes_processed / 1024 / 1024 / 1024 * 0.006, 4) AS cost_usd,
    statement_type,
    query,
    error_result.reason AS error_reason,
    total_partitions_processed,
    total_slot_ms / GREATEST(TIMESTAMP_DIFF(end_time, creation_time, MILLISECOND), 1) AS avg_concurrent_slots
  FROM `region-us`.INFORMATION_SCHEMA.JOB_SUMMARY
  WHERE creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
    AND total_bytes_processed > 0
    AND statement_type = 'SELECT'
),

ranked AS (
  SELECT
    *,
    RANK() OVER (ORDER BY bytes_tb DESC) AS cost_rank,
    PERCENT_RANK() OVER (ORDER BY bytes_tb) AS cost_percentile
  FROM query_costs
)

SELECT
  cost_rank,
  job_id,
  user_email,
  project_id,
  creation_time,
  bytes_tb,
  cost_usd,
  duration_sec,
  avg_concurrent_slots,
  total_partitions_processed,
  statement_type,
  error_reason,
  -- Extract key operations from query
  REGEXP_EXTRACT(query, r'FROM\s+([^\s]+)') AS source_table,
  CASE
    WHEN REGEXP_CONTAINS(query, r'JOIN') THEN 'JOIN'
    WHEN REGEXP_CONTAINS(query, r'UNNEST') THEN 'UNNEST'
    WHEN REGEXP_CONTAINS(query, r'GROUP BY') THEN 'AGGREGATION'
    ELSE 'OTHER'
  END AS query_pattern,
  cost_percentile,
  query
FROM ranked
WHERE cost_rank <= 10
ORDER BY cost_rank;
```

### Key Points
- **Bytes processed vs. cost:** `$6/GB` on-demand; reserved slots are fixed cost
- **Partition scanning:** High `total_partitions_processed` indicates missing partition filters
- **Slot utilization:** Low `avg_concurrent_slots` means the query is under-utilizing resources
- **Query patterns:** JOINs, UNNEST, and aggregations are common cost drivers

### Follow-up
**Q: How do you reduce query costs systematically?**
**A:** (1) Add partition filters, (2) Use clustering, (3) Materialize expensive aggregations, (4) Implement query budgets, (5) Use reserved slots for predictable workloads.

---

## Q23. Data Export — Prepare and Export Data for External Use

### Scenario
Export processed data from BigQuery to external systems (GCS, Cloud Storage, other databases).

### Solution

```sql
-- Export to CSV on GCS
EXPORT OPTIONS (
  uri = 'gs://my-bucket/exports/daily_report_*.csv',
  format = 'CSV',
  header = TRUE,
  field_delimiter = ',',
  compression = 'GZIP'
)
AS
SELECT
  DATE(order_date) AS order_date,
  customer_id,
  region,
  product_category,
  SUM(total_amount) AS daily_revenue,
  COUNT(order_id) AS order_count,
  ROUND(AVG(total_amount), 2) AS avg_order_value
FROM `project.dataset.orders`
WHERE DATE(order_date) = '2024-01-15'
GROUP BY 1, 2, 3, 4;

-- Export to JSON on GCS
EXPORT OPTIONS (
  uri = 'gs://my-bucket/exports/events_*.json',
  format = 'JSON',
  compression = 'GZIP'
)
AS
SELECT
  event_id,
  user_id,
  event_type,
  event_properties,
  event_timestamp,
  metadata
FROM `project.dataset.events`
WHERE _PARTITIONTIME >= '2024-01-15';

-- Export to PARQUET on GCS (for analytics tools)
EXPORT OPTIONS (
  uri = 'gs://my-bucket/exports/dataset_*.parquet',
  format = 'PARQUET',
  compression = 'SNAPPY'
)
AS
SELECT * FROM `project.dataset.ml_features`;

-- Use bqx for programmatic export (Cloud Storage)
-- bq extract --destination_format CSV --field_delimiter ',' 'project.dataset.table' 'gs://bucket/exports/.*'
```

### Key Points
- **CSV:** Best for BI tools, human-readable
- **JSON:** Best for API consumers, preserves nested structures
- **PARQUET:** Best for analytics (Spark, Databricks), columnar format
- **Compression:** GZIP for CSV/JSON, SNAPPY for PARQUET (faster decompression)
- **Wildcards in URI:** BigQuery creates multiple files for large exports

### Follow-up
**Q: How do you handle incremental exports?**
**A:** Use a `last_export_timestamp` parameter or watermark column. Export only records where `updated_at > last_export_timestamp`.

---

## Q24. Streaming Ingestion Patterns — Real-Time Data

### Scenario
Handle high-volume streaming data with proper deduplication and late-arrival handling.

### Solution

```sql
-- Create a streaming-optimized table
CREATE OR REPLACE TABLE `project.dataset.events_streaming`
PARTITION BY TIMESTAMP_TRUNC(event_timestamp, DAY)
CLUSTER BY user_id, event_type
OPTIONS(
  expiration_timestamp = TIMESTAMP_ADD(CURRENT_TIMESTAMP(), INTERVAL 365 DAY),
  labels = [("ingestion", "streaming"), ("team", "platform")]
);

-- Streaming insert (via API, not SQL)
-- POST https://bigquery.googleapis.com/bigquery/v2/projects/project/datasets/dataset/tables/events_streaming/insertAll
-- {
--   "rows": [
--     {
--       "insertId": "unique_event_id_123",
--       "json": {
--         "event_id": "evt_123",
--         "user_id": "user_42",
--         "event_type": "page_view",
--         "event_timestamp": "2024-01-15T10:30:00Z",
--         "properties": {"page": "/home", "referrer": "google"}
--       }
--     }
--   ]
-- }

-- Deduplicate streaming data (buffer time approach)
WITH deduplicated AS (
  SELECT
    *,
    ROW_NUMBER() OVER (
      PARTITION BY event_id
      ORDER BY
        -- Prefer non-buffered records (loaded_at = event_timestamp means direct streaming)
        CASE WHEN loaded_at = event_timestamp THEN 0 ELSE 1 END,
        loaded_at DESC
    ) AS rn
  FROM `project.dataset.events_streaming`
  WHERE event_timestamp >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 DAY)
    AND loaded_at >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 HOUR)
)

SELECT * EXCEPT(rn)
FROM deduplicated
WHERE rn = 1;

-- Handle late-arriving data with window
SELECT
  TIMESTAMP_TRUNC(event_timestamp, HOUR) AS hour_bucket,
  event_type,
  COUNT(DISTINCT event_id) AS unique_events,
  COUNT(DISTINCT user_id) AS unique_users,
  -- Late arrival detection
  MAX(TIMESTAMP_DIFF(loaded_at, event_timestamp, MINUTE)) AS max_latency_minutes,
  COUNTIF(TIMESTAMP_DIFF(loaded_at, event_timestamp, MINUTE) > 30) AS late_events
FROM `project.dataset.events_streaming`
WHERE event_timestamp >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 24 HOUR)
GROUP BY 1, 2
ORDER BY 1 DESC;
```

### Key Points
- **Streaming inserts:** Up to 100K rows/sec per table, ~$0.015 per 10K rows
- **Buffer time:** ~40 seconds before data is queryable
- **Deduplication:** Use `insertId` (unique per insert request) and `event_id` (business key)
- **Late data:** Track `loaded_at` vs `event_timestamp` to detect latency
- **Streaming decorators:** Read unbuffered data with `@timeline` and `@expired`

### Follow-up
**Q: What happens to streaming data during a BigQuery outage?**
**A:** Streaming inserts are stored in a buffer and applied when BigQuery recovers. Data is not lost but there may be delays.

---

## Q25. BigQuery ML Predictions — Operationalize ML Models

### Scenario
Score new data using a trained BQML model and integrate predictions into downstream workflows.

### Solution

```sql
-- Score new data (batch prediction)
SELECT
  o.order_id,
  o.customer_id,
  o.total_amount,
  o.order_date,
  p.predicted_churned,
  p.predicted_churned_probs[ORDINAL(1)].prob AS churn_probability,
  p.predicted_churned_probs[ORDINAL(2)].prob AS stay_probability
FROM `project.dataset.new_orders` o
JOIN ML.PREDICT(MODEL `project.dataset.churn_model_v3`,
  (
    SELECT
      customer_id,
      COUNT(DISTINCT DATE(order_date)) AS active_days,
      COUNT(order_id) AS total_orders,
      SUM(total_amount) AS total_spent,
      AVG(total_amount) AS avg_order_value,
      MAX(DATE(order_date)) AS last_order_date,
      DATE_DIFF(CURRENT_DATE(), MAX(DATE(order_date))) AS days_since_last_order,
      COUNT(DISTINCT product_category) AS category_diversity
    FROM `project.dataset.orders_history`
    WHERE customer_id IN (SELECT customer_id FROM `project.dataset.new_orders`)
    GROUP BY customer_id
  )
) p
ON o.customer_id = p.customer_id
WHERE p.predicted_churned = 1
  AND p.churn_probability > 0.7;

-- Feature importance analysis
SELECT
  *
FROM ML.FEATURE_IMPORTANCE(MODEL `project.dataset.churn_model_v3`);

-- Explain individual predictions (SHAP-like)
SELECT
  customer_id,
  predicted_churned,
  predicted_churned_probs,
  -- Feature contributions (available for some model types)
  * EXCEPT(predicted_churned, predicted_churned_probs)
FROM ML.EXPLAIN_PREDICT(MODEL `project.dataset.churn_model_v3`,
  (
    SELECT
      customer_id,
      45 AS active_days,
      12 AS total_orders,
      2500 AS total_spent,
      208.33 AS avg_order_value,
      '2024-01-10' AS last_order_date,
      5 AS days_since_last_order,
      4 AS category_diversity
  ),
  OPTIONS(method = 'INTROWISE'))
```

### Key Points
- **Batch prediction:** `ML.PREDICT` on tables for batch scoring
- **Feature importance:** `ML.FEATURE_IMPORTANCE` shows which features drive predictions
- **Explainability:** `ML.EXPLAIN_PREDICT` provides per-feature contributions (INTROWISE)
- **Model versioning:** Use naming conventions (`churn_model_v3`) and `ML.EVALUATE` to compare versions

### Follow-up
**Q: How do you monitor model drift?**
**A:** Compare prediction distributions over time using `ML.EVALUATE` on recent data. Track feature distributions using `INFORMATION_SCHEMA.COLUMN_FIELD_PATHS` or custom monitoring queries.

---

## Q26. Federated Query Patterns — Cross-Source Analysis

### Scenario
Query data across BigQuery and external data sources (GCS, Cloud SQL, external HTTP).

### Solution

```sql
-- Query GCS data directly (no load)
SELECT
  customer_id,
  order_id,
  total_amount,
  order_date
FROM EXTERNAL_QUERY("us", "SELECT * FROM `my-bucket/orders/*.csv`")
WHERE total_amount > 100;

-- Join BigQuery data with external GCS data
WITH external_orders AS (
  SELECT
    customer_id,
    order_id,
    total_amount,
    order_date
  FROM EXTERNAL_QUERY("us", "SELECT * FROM `my-bucket/orders/*.csv`")
)

SELECT
  b.customer_id,
  b.customer_name,
  b.registration_date,
  COUNT(eo.order_id) AS order_count,
  SUM(eo.total_amount) AS total_revenue
FROM `project.dataset.customers` b
JOIN external_orders eo
  ON b.customer_id = eo.customer_id
GROUP BY 1, 2, 3;

-- Query external tables with schema
CREATE EXTERNAL TABLE `project.dataset.gcs_orders`
WITH CONNECTION `project.us.my_connection`
OPTIONS(
  format = 'CSV',
  uris = ['gs://my-bucket/orders/*.csv'],
  skip_leading_rows = 1,
  max_bad_rows = 100,
  schema_auto_detect = TRUE
);

SELECT
  *,
  -- Use standard functions on external data
  SAFE_CAST(total_amount AS FLOAT64) AS amount_float
FROM `project.dataset.gcs_orders`
WHERE order_date >= '2024-01-01';
```

### Key Points
- **EXTERNAL_QUERY:** Query GCS data without loading into BigQuery
- **External tables:** Persistent reference to external data with schema
- **Cost:** External table reads are billed at $5/GB for CSV, $2.50/GB for JSON/Avro
- **Performance:** External queries scan all files; consider loading data into BigQuery for repeated access

### Follow-up
**Q: When should you load vs. query externally?**
**A:** Load for repeated access, complex joins, and performance. Query externally for one-off analysis, infrequent access, or when data freshness is critical.

---

## Q27. Remote Function Calls — Serverless Compute Integration

### Scenario
Call external ML models or complex logic via BigQuery Remote Functions.

### Solution

```sql
-- Create a remote function that calls Cloud Function / Cloud Run
CREATE OR REPLACE FUNCTION `project.dataset.predict_sentiment`(
  text STRING
)
RETURNS STRING
REMOTE WITH CONNECTION `project.us.my_cloudfunction_connection`
OPTIONS(
  endpoint = 'https://us-central1-project.cloudfunctions.net/sentiment',
  max_batch_bytes = 1000000,
  max_batch_row_count = 100,
  batch_wait_interval = '1s'
);

-- Use the remote function in a query
SELECT
  review_id,
  review_text,
  `project.dataset.predict_sentiment`(review_text) AS sentiment,
  rating
FROM `project.dataset.product_reviews`
WHERE rating IS NOT NULL
ORDER BY rating;

-- Batch prediction with multiple features
CREATE OR REPLACE FUNCTION `project.dataset.predict_churn_remote`(
  active_days INT64,
  total_orders INT64,
  total_spent FLOAT64,
  avg_order_value FLOAT64,
  days_since_last_order INT64,
  category_diversity INT64
)
RETURNS FLOAT64
REMOTE WITH CONNECTION `project.us.my_model_endpoint`
OPTIONS(
  endpoint = 'https://us-central1-project.cloudfunctions.net/churn-model',
  max_batch_bytes = 500000,
  max_batch_row_count = 50,
  batch_wait_interval = '2s'
);

-- Use in analytical query
SELECT
  customer_id,
  active_days,
  total_orders,
  total_spent,
  `project.dataset.predict_churn_remote`(
    active_days,
    total_orders,
    total_spent,
    avg_order_value,
    days_since_last_order,
    category_diversity
  ) AS churn_probability
FROM `project.dataset.customer_features`
WHERE churn_probability > 0.8;
```

### Key Points
- **Bidding:** BigQuery batches rows and sends them to the remote endpoint
- **Batch settings:** Tune `max_batch_bytes`, `max_batch_row_count`, `batch_wait_interval` for performance
- **Connection:** Requires a BigQuery Connection resource to Cloud Functions/Cloud Run
- **Cost:** BigQuery charges for the query + Cloud Function/Cloud Run execution cost

### Follow-up
**Q: What happens if the remote function fails?**
**A:** The row returns NULL. Use `IFNULL()` or `SAFE_CAST()` to handle failures gracefully.

---

## Q28. Data Lineage — Track Data Flow and Dependencies

### Scenario
Build a data lineage system to track where data comes from and where it goes.

### Solution

```sql
-- Create a lineage tracking table
CREATE OR REPLACE TABLE `project.dataset.data_lineage`
PARTITION BY TIMESTAMP_TRUNC(timestamp, DAY)
CLUSTER BY source_table, target_table
AS
SELECT
  CURRENT_TIMESTAMP() AS timestamp,
  'events_raw' AS source_table,
  'events_cleaned' AS target_table,
  'etl_daily_events' AS transformation_name,
  'Daily ETL: clean, deduplicate, enrich events' AS description,
  CURRENT_USER() AS created_by,
  GENERATE_UUID() AS lineage_id;

-- Track automated transformations
CREATE OR REPLACE TABLE `project.dataset.query_lineage`
PARTITION BY TIMESTAMP_TRUNC(execution_time, DAY)
CLUSTER BY source_tables, target_table
AS
SELECT
  execution_time,
  job_id,
  user_email,
  -- Extract source tables from query
  (SELECT ARRAY_AGG(table_name ORDER BY table_name)
   FROM UNNEST(REGEXP_EXTRACT_ALL(query, r'FROM\s+([a-zA-Z0-9_.-]+)')) AS table_name
  ) AS source_tables,
  -- Extract target table from CREATE/INSERT
  REGEXP_EXTRACT(query, r'(?:CREATE|INSERT\s+INTO)\s+([a-zA-Z0-9_.-]+)') AS target_table,
  query,
  total_bytes_processed,
  state AS execution_state
FROM `region-us`.INFORMATION_SCHEMA.JOB_SUMMARY
WHERE creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND REGEXP_CONTAINS(query, r'(CREATE|INSERT)\s+(INTO\s+)?[a-zA-Z0-9_.-]+');

-- Visualize lineage paths
WITH RECURSIVE lineage_path AS (
  SELECT
    lineage_id,
    source_table,
    target_table,
    transformation_name,
    target_table AS current_table,
    CAST(source_table AS STRING) AS upstream_chain,
    1 AS depth
  FROM `project.dataset.data_lineage`
  WHERE target_table = 'final_dashboard_data',

  SELECT
    dl.lineage_id,
    dl.source_table,
    dl.target_table,
    dl.transformation_name,
    lp.current_table,
    CONCAT(lp.upstream_chain, ' <- ', dl.source_table) AS upstream_chain,
    lp.depth + 1 AS depth
  FROM `project.dataset.data_lineage` dl
  JOIN lineage_path lp
    ON dl.target_table = lp.upstream_chain
    AND lp.depth < 10
)

SELECT
  upstream_chain,
  depth,
  source_table,
  target_table,
  transformation_name
FROM lineage_path
ORDER BY depth, source_table;
```

### Key Points
- **Manual lineage:** Track transformations explicitly for critical data
- **Automated lineage:** Parse queries from `INFORMATION_SCHEMA.JOB_SUMMARY`
- **Recursive tracing:** Follow the full upstream chain from any table
- **Governance:** Use Cloud Data Catalog for automated lineage in production

### Follow-up
**Q: How does Cloud Data Catalog compare to manual lineage?**
**A:** Cloud Data Catalog provides automated, centralized metadata management with API access. Manual lineage is more flexible but requires maintenance. Use both: Data Catalog for discovery, manual lineage for critical transformations.

---

## Q29. Row-Level Security Queries — Dynamic Data Filtering

### Scenario
Implement row-level security so users only see data they're authorized to access.

### Solution

```sql
-- Create a view with row-level security
CREATE OR REPLACE VIEW `project.dataset.orders_by_region`
OPTIONS(
  description = 'Orders filtered by user region access',
  labels = [("security", "rls")]
)
AS
SELECT
  o.*
FROM `project.dataset.orders` o
JOIN `project.dataset.user_region_access` ura
  ON SUBSTR(USER_REGION(), 1, 2) = ura.region_code  -- Get user's region
  AND o.region = ura.allowed_region
WHERE ura.user_email = SESSION_USER();

-- Alternative: Use BigQuery's built-in row access policy
CREATE ROW ACCESS POLICY `project.dataset.region_access_policy`
ON `project.dataset.orders`
GRANT TO (`roles/bigquery-dataViewer`)
FILTER USING (
  region IN (
    SELECT allowed_region
    FROM `project.dataset.user_region_access`
    WHERE user_email = SESSION_USER()
  )
);

-- Multi-tenant access control
CREATE ROW ACCESS POLICY `project.dataset.tenant_isolation`
ON `project.dataset.multi_tenant_data`
GRANT TO (`roles/bigquery-dataViewer`)
FILTER USING (
  tenant_id IN (
    SELECT tenant_id
    FROM `project.dataset.user_tenant_mapping`
    WHERE user_email = SESSION_USER()
  )
);

-- Test the policy
-- As user in US region:
SELECT * FROM `project.dataset.orders_by_region`;
-- Returns only US orders

-- As user in EU region:
SELECT * FROM `project.dataset.orders_by_region`;
-- Returns only EU orders
```

### Key Points
- **Row Access Policies:** BigQuery-native, enforced at query time, no view needed
- **SESSION_USER():** Returns the authenticated user's email
- **USER_REGION():** Returns the user's geographic region
- **Performance:** Policies add a subquery; test with large datasets
- **Granularity:** Can be as fine-grained as needed (tenant, region, department)

### Follow-up
**Q: Do row access policies affect query cost?**
**A:** Yes, slightly, as they add a subquery. The cost is proportional to the access control table size, not the filtered table. Keep access control tables small.

---

## Q30. End-to-End Pipeline — Complete Data Platform Pattern

### Scenario
Build a complete ETL pipeline: ingest → clean → transform → serve, with monitoring.

### Solution

```sql
-- Step 1: Raw ingestion layer (landing zone)
CREATE OR REPLACE TABLE `project.dataset.raw_orders`
PARTITION BY TIMESTAMP_TRUNC(ingested_at, DAY)
CLUSTER BY source_system, batch_id
OPTIONS(
  expiration_timestamp = TIMESTAMP_ADD(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
);

-- Step 2: Clean and standardize
CREATE OR REPLACE TABLE `project.dataset.clean_orders`
PARTITION BY TIMESTAMP_TRUNC(order_date, DAY)
CLUSTER BY customer_id, region
OPTIONS(
  expiration_timestamp = TIMESTAMP_ADD(CURRENT_TIMESTAMP(), INTERVAL 365 DAY)
)
AS
SELECT
  GENERATE_UUID() AS order_uuid,
  source_system,
  batch_id,
  ingested_at,
  -- Standardize fields
  LOWER(TRIM(order_id)) AS order_id,
  LOWER(TRIM(customer_id)) AS customer_id,
  SAFE_CAST(total_amount AS FLOAT64) AS total_amount,
  SAFE_CAST(order_date AS DATE) AS order_date,
  SAFE_CAST(shipping_date AS DATE) AS shipping_date,
  UPPER(TRIM(region)) AS region,
  UPPER(TRIM(status)) AS status,
  -- Data quality flags
  CASE
    WHEN total_amount IS NULL THEN 'MISSING_AMOUNT'
    WHEN order_date IS NULL THEN 'MISSING_DATE'
    WHEN total_amount < 0 THEN 'NEGATIVE_AMOUNT'
    WHEN order_date > CURRENT_DATE() THEN 'FUTURE_DATE'
    ELSE 'VALID'
  END AS quality_flag,
  CURRENT_TIMESTAMP() AS processed_at
FROM `project.dataset.raw_orders`
WHERE quality_flag != 'MISSING_AMOUNT';

-- Step 3: Enrich with reference data
CREATE OR REPLACE TABLE `project.dataset.enriched_orders`
PARTITION BY TIMESTAMP_TRUNC(order_date, DAY)
CLUSTER BY customer_id, region, product_category
AS
SELECT
  co.*,
  c.customer_name,
  c.customer_segment,
  c.lifetime_value,
  p.product_name,
  p.product_category,
  p.product_subcategory,
  p.unit_cost,
  co.total_amount - p.unit_cost AS gross_margin,
  -- Add derived metrics
  CASE
    WHEN co.total_amount > 1000 THEN 'high_value'
    WHEN co.total_amount > 500 THEN 'medium_value'
    ELSE 'standard_value'
  END AS order_value_tier,
  DATE_DIFF(CURRENT_DATE(), co.order_date) AS days_since_order
FROM `project.dataset.clean_orders` co
JOIN `project.dataset.customers` c
  ON co.customer_id = c.customer_id
JOIN `project.dataset.products` p
  ON co.product_id = p.product_id;

-- Step 4: Aggregations for dashboard
CREATE OR REPLACE MATERIALIZED VIEW `project.dataset.dashboard_sales_summary`
OPTIONS(
  labels = [("purpose", "dashboard"), ("team", "analytics")]
)
AS
SELECT
  DATE_TRUNC(order_date, MONTH) AS month,
  region,
  product_category,
  customer_segment,
  COUNT(DISTINCT order_id) AS order_count,
  COUNT(DISTINCT customer_id) AS unique_customers,
  SUM(total_amount) AS total_revenue,
  SUM(gross_margin) AS total_gross_margin,
  ROUND(AVG(total_amount), 2) AS avg_order_value,
  ROUND(SUM(gross_margin) / NULLIF(SUM(total_amount), 0) * 100, 2) AS margin_pct
FROM `project.dataset.enriched_orders`
GROUP BY 1, 2, 3, 4;

-- Step 5: Monitoring and alerts
CREATE OR REPLACE TABLE `project.dataset.pipeline_monitoring`
PARTITION BY TIMESTAMP_TRUNC(check_time, DAY)
AS
SELECT
  CURRENT_TIMESTAMP() AS check_time,
  'daily_orders' AS pipeline_name,
  (SELECT COUNT(*) FROM `project.dataset.raw_orders`
   WHERE ingested_at >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 24 HOUR)
  ) AS raw_records_ingested,
  (SELECT COUNT(*) FROM `project.dataset.clean_orders`
   WHERE processed_at >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 24 HOUR)
  ) AS clean_records_processed,
  (SELECT COUNT(*) FROM `project.dataset.clean_orders`
   WHERE quality_flag != 'VALID'
     AND processed_at >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 24 HOUR)
  ) AS quality_issues,
  (SELECT MAX(processed_at) FROM `project.dataset.clean_orders`) AS last_processed,
  -- Alert if no data in 24 hours
  CASE
    WHEN (SELECT COUNT(*) FROM `project.dataset.raw_orders`
          WHERE ingested_at >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 24 HOUR)) = 0
    THEN 'ALERT: No data ingested in 24 hours'
    WHEN (SELECT COUNT(*) FROM `project.dataset.clean_orders`
          WHERE quality_flag != 'VALID'
            AND processed_at >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 24 HOUR)) > 100
    THEN 'WARNING: High number of quality issues'
    ELSE 'OK'
  END AS alert_status;

-- Step 6: Automated refresh via scheduled query
-- Schedule: every day at 2 AM
-- Query:
-- CREATE OR REPLACE TABLE `project.dataset.clean_orders` AS ... (Step 2)
-- CREATE OR REPLACE TABLE `project.dataset.enriched_orders` AS ... (Step 3)
```

### Key Points
- **Layered architecture:** raw → clean → enriched → aggregated
- **Partitioning strategy:** Time-based partitioning for each layer
- **Data quality:** Built-in validation with flags
- **Monitoring:** Automated checks for data freshness and quality
- **Automation:** Scheduled queries for daily refresh
- **Cost management:** Partition expiration prevents unbounded growth

### Pipeline Architecture
```
Source Systems (API, Files, CDC)
         ↓
  ┌─────────────┐
  │ Raw Layer    │  (30-day retention, partitioned by ingestion time)
  └─────────────┘
         ↓
  ┌─────────────┐
  │ Clean Layer  │  (365-day retention, standardized, quality-flagged)
  └─────────────┘
         ↓
  ┌─────────────┐
  │ Enriched     │  (joined with reference data, derived metrics)
  └─────────────┘
         ↓
  ┌─────────────┐
  │ Dashboard    │  (materialized views for fast BI queries)
  └─────────────┘
         ↓
  Monitoring & Alerts
```

### Follow-up
**Q: How do you handle schema changes in the source data?**
**A:** Use a schema registry or schema-on-read approach. In BigQuery, use `SCHEMA_OPTIONS` with `mode = 'READ_OPTIMIZED'` for external tables, or handle schema evolution in the clean layer with `IFNULL()` and type casting.

---

## Summary

This guide covers 30 practical BigQuery questions spanning:

| # | Topic | Key Concepts |
|---|---|---|
| 1-10 | Core Operations | Partitioning, Clustering, UNNEST, Window Functions, CTEs, MERGE/SCD2, JSON, Data Skew, Incremental Loads, Query Optimization |
| 11-20 | Advanced Patterns | Materialized Views, Change Streams, BQML, Sessionization, Array Operations, Cohort Analysis, String Processing, Hierarchical Data, Deduplication, Sampling |
| 21-30 | Platform Engineering | INFORMATION_SCHEMA, Cost Analysis, Data Export, Streaming, BQML Operations, Federated Queries, Remote Functions, Data Lineage, Row-Level Security, End-to-End Pipelines |

Each question includes production-ready SQL code, real-world scenarios, key points for Principal-level discussions, and follow-up questions with answers. Use these as conversation starters in interviews, adapting the depth based on the interviewer's focus.
