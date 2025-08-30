# Database Performance Optimization

## Table of Contents
1. [Query Execution Plans](#query-execution-plans)
2. [Index Strategies](#index-strategies)
3. [Partitioning Techniques](#partitioning-techniques)
4. [Query Optimization](#query-optimization)
5. [Database Tuning](#database-tuning)
6. [Performance Monitoring](#performance-monitoring)
7. [Caching Strategies](#caching-strategies)
8. [Hardware Optimization](#hardware-optimization)
9. [Interview Questions](#interview-questions)

---

## Query Execution Plans

### Understanding Execution Plans

#### Reading PostgreSQL EXPLAIN
```sql
-- Basic execution plan
EXPLAIN SELECT customer_id, order_date, total_amount 
FROM orders 
WHERE order_date >= '2024-01-01' 
AND total_amount > 1000;

-- Detailed execution plan with costs
EXPLAIN (ANALYZE, BUFFERS) 
SELECT c.customer_name, COUNT(*) as order_count, SUM(o.total_amount) as total_spent
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_date >= '2024-01-01'
GROUP BY c.customer_id, c.customer_name
ORDER BY total_spent DESC;

-- Sample output analysis:
/*
Nested Loop  (cost=0.29..85.17 rows=10 width=36) (actual time=0.034..0.087 rows=5 loops=1)
  ->  Index Scan using idx_orders_date on orders o  (cost=0.14..31.37 rows=10 width=16)
        Index Cond: (order_date >= '2024-01-01'::date)
  ->  Index Scan using customers_pkey on customers c  (cost=0.15..5.37 rows=1 width=24)
        Index Cond: (customer_id = o.customer_id)
*/
```

#### MySQL EXPLAIN Analysis
```sql
-- MySQL execution plan
EXPLAIN FORMAT=JSON 
SELECT 
    p.product_name,
    AVG(oi.unit_price) as avg_price,
    SUM(oi.quantity) as total_sold
FROM products p
JOIN order_items oi ON p.product_id = oi.product_id
JOIN orders o ON oi.order_id = o.order_id
WHERE o.order_date BETWEEN '2024-01-01' AND '2024-03-31'
GROUP BY p.product_id, p.product_name
HAVING total_sold > 100;

-- Check index usage
SHOW INDEX FROM orders WHERE Key_name = 'idx_order_date';

-- Profile query performance
SET profiling = 1;
-- Run your query
SHOW PROFILES;
SHOW PROFILE FOR QUERY 1;
```

### Execution Plan Operators

#### Common Operators and Their Implications
```sql
-- Sequential Scan (Table Scan) - Usually bad for large tables
-- Solution: Add appropriate indexes
CREATE INDEX idx_orders_date_amount ON orders (order_date, total_amount);

-- Index Scan vs Index Seek
-- Index Scan: Reads entire index
-- Index Seek: Uses index condition to find specific rows

-- Nested Loop Join - Good for small result sets
-- Hash Join - Good for larger datasets
-- Merge Join - Good when both inputs are sorted

-- Sort operations - Expensive, try to avoid with proper indexing
-- GroupAggregate vs HashAggregate
```

---

## Index Strategies

### Index Types and Use Cases

#### B-Tree Indexes (Most Common)
```sql
-- Single column index
CREATE INDEX idx_customer_email ON customers (email);

-- Composite index (order matters!)
CREATE INDEX idx_orders_customer_date ON orders (customer_id, order_date);

-- Covering index (includes additional columns)
CREATE INDEX idx_orders_covering ON orders (customer_id, order_date) 
INCLUDE (total_amount, status);

-- Partial index (with WHERE clause)
CREATE INDEX idx_orders_active ON orders (customer_id, order_date) 
WHERE status IN ('pending', 'processing');

-- Function-based index
CREATE INDEX idx_customer_upper_email ON customers (UPPER(email));
```

#### Specialized Index Types
```sql
-- Hash indexes (for equality operations only)
CREATE INDEX idx_product_code_hash ON products USING HASH (product_code);

-- GIN (Generalized Inverted) indexes for full-text search
CREATE INDEX idx_product_fulltext ON products 
USING GIN (to_tsvector('english', product_name || ' ' || description));

-- GIST indexes for geometric data
CREATE INDEX idx_store_location ON stores USING GIST (location);

-- BRIN indexes for large tables with natural ordering
CREATE INDEX idx_sales_date_brin ON sales USING BRIN (sale_date);
```

### Index Design Best Practices

#### Composite Index Guidelines
```sql
-- Rule 1: Most selective column first (for range queries)
-- Good for: WHERE customer_id = ? AND order_date BETWEEN ? AND ?
CREATE INDEX idx_orders_customer_date ON orders (customer_id, order_date);

-- Rule 2: Equality before range conditions
-- Good for: WHERE status = ? AND order_date BETWEEN ? AND ?
CREATE INDEX idx_orders_status_date ON orders (status, order_date);

-- Rule 3: Include ORDER BY columns
-- Good for: ORDER BY customer_id, order_date
CREATE INDEX idx_orders_customer_date_total ON orders (customer_id, order_date, total_amount);

-- Index usage examples
EXPLAIN (ANALYZE, BUFFERS)
SELECT order_id, total_amount
FROM orders 
WHERE customer_id = 123 
AND order_date >= '2024-01-01'
ORDER BY order_date DESC
LIMIT 10;
```

#### Index Maintenance
```sql
-- Monitor index usage
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
WHERE idx_scan = 0;  -- Unused indexes

-- Rebuild fragmented indexes
REINDEX INDEX idx_orders_customer_date;

-- Update table statistics
ANALYZE orders;

-- Check index bloat
SELECT 
    schemaname,
    tablename,
    indexname,
    pg_size_pretty(pg_total_relation_size(indexrelid)) as index_size,
    round((100 * (pg_relation_size(indexrelid) - pg_relation_size(indexrelid, 'main'))) / 
          NULLIF(pg_relation_size(indexrelid), 0), 1) as bloat_pct
FROM pg_stat_user_indexes;
```

---

## Partitioning Techniques

### Horizontal Partitioning

#### Range Partitioning by Date
```sql
-- PostgreSQL declarative partitioning
CREATE TABLE sales (
    sale_id BIGINT,
    sale_date DATE NOT NULL,
    customer_id INT,
    product_id INT,
    amount DECIMAL(10,2)
) PARTITION BY RANGE (sale_date);

-- Create monthly partitions
CREATE TABLE sales_2024_01 PARTITION OF sales
FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE TABLE sales_2024_02 PARTITION OF sales
FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');

CREATE TABLE sales_2024_03 PARTITION OF sales
FOR VALUES FROM ('2024-03-01') TO ('2024-04-01');

-- Automatic partition creation function
CREATE OR REPLACE FUNCTION create_monthly_partition(table_name text, start_date date)
RETURNS void AS $$
DECLARE
    partition_name text;
    end_date date;
BEGIN
    partition_name := table_name || '_' || to_char(start_date, 'YYYY_MM');
    end_date := start_date + interval '1 month';
    
    EXECUTE format('CREATE TABLE %I PARTITION OF %I 
                    FOR VALUES FROM (%L) TO (%L)',
                   partition_name, table_name, start_date, end_date);
END;
$$ LANGUAGE plpgsql;
```

#### Hash Partitioning
```sql
-- Distribute data evenly across partitions
CREATE TABLE user_activity (
    user_id BIGINT,
    activity_date DATE,
    activity_type VARCHAR(50),
    activity_data JSONB
) PARTITION BY HASH (user_id);

-- Create hash partitions
CREATE TABLE user_activity_0 PARTITION OF user_activity
FOR VALUES WITH (modulus 4, remainder 0);

CREATE TABLE user_activity_1 PARTITION OF user_activity
FOR VALUES WITH (modulus 4, remainder 1);

CREATE TABLE user_activity_2 PARTITION OF user_activity
FOR VALUES WITH (modulus 4, remainder 2);

CREATE TABLE user_activity_3 PARTITION OF user_activity
FOR VALUES WITH (modulus 4, remainder 3);
```

#### List Partitioning
```sql
-- Partition by specific values
CREATE TABLE sales_by_region (
    sale_id BIGINT,
    region VARCHAR(20),
    sale_date DATE,
    amount DECIMAL(10,2)
) PARTITION BY LIST (region);

CREATE TABLE sales_north PARTITION OF sales_by_region
FOR VALUES IN ('North', 'Northeast', 'Northwest');

CREATE TABLE sales_south PARTITION OF sales_by_region
FOR VALUES IN ('South', 'Southeast', 'Southwest');

CREATE TABLE sales_other PARTITION OF sales_by_region
DEFAULT;
```

### Vertical Partitioning

```sql
-- Split table by column usage patterns
-- Hot data (frequently accessed)
CREATE TABLE customer_active (
    customer_id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    email VARCHAR(100),
    phone VARCHAR(20),
    status VARCHAR(20),
    last_login TIMESTAMP
);

-- Cold data (rarely accessed)
CREATE TABLE customer_archive (
    customer_id INT PRIMARY KEY,
    address TEXT,
    date_of_birth DATE,
    registration_date DATE,
    notes TEXT,
    preferences JSONB,
    FOREIGN KEY (customer_id) REFERENCES customer_active(customer_id)
);

-- Query optimization with vertical partitioning
SELECT ca.first_name, ca.last_name, ca.email
FROM customer_active ca
WHERE ca.status = 'active' 
AND ca.last_login >= CURRENT_DATE - INTERVAL '30 days';
```

---

## Query Optimization

### Join Optimization

#### Join Order and Algorithms
```sql
-- Force join order (when optimizer chooses poorly)
SELECT /*+ LEADING(c o oi p) USE_NL(o c) USE_HASH(oi o) */
    c.customer_name,
    p.product_name,
    SUM(oi.quantity * oi.unit_price) as total
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id
WHERE c.registration_date >= '2024-01-01'
GROUP BY c.customer_id, c.customer_name, p.product_id, p.product_name;

-- Optimize with EXISTS instead of IN for large subqueries
-- Slow: IN with large subquery
SELECT customer_id, customer_name
FROM customers
WHERE customer_id IN (
    SELECT DISTINCT customer_id 
    FROM orders 
    WHERE order_date >= '2024-01-01'
);

-- Faster: EXISTS
SELECT customer_id, customer_name
FROM customers c
WHERE EXISTS (
    SELECT 1 
    FROM orders o 
    WHERE o.customer_id = c.customer_id 
    AND o.order_date >= '2024-01-01'
);
```

#### CTE vs Subquery Optimization
```sql
-- CTE that can be optimized
WITH high_value_customers AS (
    SELECT customer_id, SUM(total_amount) as total_spent
    FROM orders
    WHERE order_date >= '2024-01-01'
    GROUP BY customer_id
    HAVING SUM(total_amount) > 10000
)
SELECT c.customer_name, hvc.total_spent
FROM customers c
JOIN high_value_customers hvc ON c.customer_id = hvc.customer_id;

-- Sometimes better as correlated subquery
SELECT c.customer_name,
    (SELECT SUM(total_amount) 
     FROM orders o 
     WHERE o.customer_id = c.customer_id 
     AND o.order_date >= '2024-01-01') as total_spent
FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o 
    WHERE o.customer_id = c.customer_id 
    AND o.order_date >= '2024-01-01'
    HAVING SUM(o.total_amount) > 10000
);
```

### Window Function Optimization

```sql
-- Efficient window function usage
-- Instead of multiple window functions with same PARTITION BY
SELECT 
    customer_id,
    order_date,
    total_amount,
    ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date) as order_sequence,
    LAG(total_amount) OVER (PARTITION BY customer_id ORDER BY order_date) as prev_amount,
    SUM(total_amount) OVER (PARTITION BY customer_id ORDER BY order_date 
                           ROWS UNBOUNDED PRECEDING) as running_total
FROM orders
WHERE order_date >= '2024-01-01';

-- Use appropriate frame clauses
-- ROWS vs RANGE
SELECT 
    sale_date,
    daily_sales,
    -- Moving average over last 7 days (including current day)
    AVG(daily_sales) OVER (ORDER BY sale_date 
                          ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) as moving_avg_7d,
    -- Year-to-date total
    SUM(daily_sales) OVER (PARTITION BY EXTRACT(YEAR FROM sale_date) 
                          ORDER BY sale_date 
                          RANGE UNBOUNDED PRECEDING) as ytd_total
FROM daily_sales_summary;
```

### Aggregate Optimization

```sql
-- Pre-aggregated tables for common queries
CREATE TABLE daily_sales_summary (
    sale_date DATE PRIMARY KEY,
    total_sales DECIMAL(12,2),
    total_orders INT,
    unique_customers INT,
    avg_order_value DECIMAL(10,2)
);

-- Materialized view for complex aggregations
CREATE MATERIALIZED VIEW monthly_customer_metrics AS
SELECT 
    DATE_TRUNC('month', order_date) as month,
    customer_id,
    COUNT(*) as order_count,
    SUM(total_amount) as total_spent,
    AVG(total_amount) as avg_order_value,
    MIN(order_date) as first_order_date,
    MAX(order_date) as last_order_date
FROM orders
GROUP BY DATE_TRUNC('month', order_date), customer_id;

-- Refresh strategy
CREATE INDEX idx_monthly_metrics_month ON monthly_customer_metrics (month);
REFRESH MATERIALIZED VIEW CONCURRENTLY monthly_customer_metrics;
```

---

## Database Tuning

### Connection and Memory Tuning

#### PostgreSQL Configuration
```sql
-- postgresql.conf optimizations
/*
# Memory settings
shared_buffers = 256MB                # 25% of RAM for dedicated server
effective_cache_size = 1GB            # OS cache + shared_buffers
work_mem = 4MB                        # Per operation memory
maintenance_work_mem = 64MB           # For VACUUM, CREATE INDEX

# Connection settings
max_connections = 100                 # Adjust based on workload
shared_preload_libraries = 'pg_stat_statements'

# Query planner
random_page_cost = 1.1               # For SSDs
seq_page_cost = 1.0
effective_io_concurrency = 200       # For SSDs

# Checkpoints and WAL
checkpoint_completion_target = 0.9
wal_buffers = 16MB
*/

-- Monitor long-running queries
SELECT 
    pid,
    now() - pg_stat_activity.query_start AS duration,
    query,
    state
FROM pg_stat_activity
WHERE (now() - pg_stat_activity.query_start) > interval '5 minutes'
AND state = 'active';
```

#### MySQL Configuration
```sql
-- my.cnf optimizations
/*
[mysqld]
# Memory settings
innodb_buffer_pool_size = 256M       # 70-80% of RAM for dedicated server
innodb_log_file_size = 64M
innodb_log_buffer_size = 16M
key_buffer_size = 32M                # For MyISAM tables

# Connection settings
max_connections = 150
connect_timeout = 10
wait_timeout = 28800

# Query cache (MySQL 5.7 and earlier)
query_cache_type = 1
query_cache_size = 32M

# InnoDB settings
innodb_file_per_table = 1
innodb_flush_log_at_trx_commit = 2
innodb_io_capacity = 200             # For SSDs
*/

-- Monitor performance
SHOW GLOBAL STATUS LIKE 'Slow_queries';
SHOW FULL PROCESSLIST;

-- Enable slow query log
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 2;
```

### Lock Optimization

```sql
-- Minimize lock contention
-- Use shorter transactions
BEGIN;
UPDATE inventory 
SET quantity = quantity - 5 
WHERE product_id = 123 AND quantity >= 5;

-- Check if update succeeded
IF (ROW_COUNT() = 0) THEN
    ROLLBACK;
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Insufficient inventory';
END IF;

COMMIT;

-- Use appropriate isolation levels
-- READ COMMITTED for most OLTP operations
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- Use advisory locks for application-level coordination
SELECT pg_advisory_lock(12345);
-- Critical section
SELECT pg_advisory_unlock(12345);

-- Monitor locks
SELECT 
    l.mode,
    l.granted,
    d.datname,
    c.relname,
    l.pid,
    a.query
FROM pg_locks l
JOIN pg_database d ON l.database = d.oid
JOIN pg_class c ON l.relation = c.oid
JOIN pg_stat_activity a ON l.pid = a.pid
WHERE NOT l.granted;
```

---

## Performance Monitoring

### Key Metrics to Track

#### Database Performance Metrics
```sql
-- PostgreSQL performance monitoring
CREATE VIEW db_performance_summary AS
SELECT 
    'connections' as metric,
    COUNT(*) as current_value,
    setting::int as max_value
FROM pg_stat_activity, pg_settings 
WHERE name = 'max_connections'
GROUP BY setting

UNION ALL

SELECT 
    'cache_hit_ratio',
    ROUND(100.0 * sum(blks_hit) / (sum(blks_hit) + sum(blks_read)), 2),
    95.0  -- Target minimum
FROM pg_stat_database

UNION ALL

SELECT 
    'active_queries',
    COUNT(*),
    NULL
FROM pg_stat_activity 
WHERE state = 'active' AND query != '<IDLE>';

-- Table-level statistics
SELECT 
    schemaname,
    tablename,
    n_tup_ins as inserts,
    n_tup_upd as updates,
    n_tup_del as deletes,
    n_live_tup as live_rows,
    n_dead_tup as dead_rows,
    last_vacuum,
    last_autovacuum,
    last_analyze,
    last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;
```

#### Query Performance Analysis
```sql
-- Most expensive queries (requires pg_stat_statements)
SELECT 
    query,
    calls,
    total_time,
    mean_time,
    rows,
    100.0 * shared_blks_hit / nullif(shared_blks_hit + shared_blks_read, 0) AS hit_percent
FROM pg_stat_statements
ORDER BY total_time DESC
LIMIT 10;

-- Identify missing indexes
SELECT 
    schemaname,
    tablename,
    seq_scan,
    seq_tup_read,
    idx_scan,
    seq_tup_read / seq_scan as avg_seq_tup_read
FROM pg_stat_user_tables
WHERE seq_scan > 0
ORDER BY seq_tup_read DESC;

-- Index usage statistics
SELECT 
    indexrelname as index_name,
    relname as table_name,
    idx_scan as index_scans,
    idx_tup_read as tuples_read,
    idx_tup_fetch as tuples_fetched
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;
```

### Automated Monitoring Setup

```sql
-- Performance monitoring table
CREATE TABLE performance_log (
    log_id BIGSERIAL PRIMARY KEY,
    metric_name VARCHAR(50),
    metric_value DECIMAL(12,2),
    threshold_value DECIMAL(12,2),
    status VARCHAR(10),
    logged_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Automated performance check function
CREATE OR REPLACE FUNCTION check_database_performance()
RETURNS void AS $$
DECLARE
    cache_hit_ratio DECIMAL(5,2);
    active_connections INT;
    long_running_queries INT;
BEGIN
    -- Check cache hit ratio
    SELECT 
        ROUND(100.0 * sum(blks_hit) / (sum(blks_hit) + sum(blks_read)), 2)
    INTO cache_hit_ratio
    FROM pg_stat_database;
    
    INSERT INTO performance_log (metric_name, metric_value, threshold_value, status)
    VALUES ('cache_hit_ratio', cache_hit_ratio, 95.0, 
            CASE WHEN cache_hit_ratio >= 95.0 THEN 'OK' ELSE 'WARNING' END);
    
    -- Check active connections
    SELECT COUNT(*) INTO active_connections
    FROM pg_stat_activity WHERE state = 'active';
    
    INSERT INTO performance_log (metric_name, metric_value, threshold_value, status)
    VALUES ('active_connections', active_connections, 80, 
            CASE WHEN active_connections <= 80 THEN 'OK' ELSE 'WARNING' END);
    
    -- Check long-running queries
    SELECT COUNT(*) INTO long_running_queries
    FROM pg_stat_activity
    WHERE state = 'active' 
    AND now() - query_start > interval '5 minutes';
    
    INSERT INTO performance_log (metric_name, metric_value, threshold_value, status)
    VALUES ('long_running_queries', long_running_queries, 5, 
            CASE WHEN long_running_queries <= 5 THEN 'OK' ELSE 'CRITICAL' END);
END;
$$ LANGUAGE plpgsql;

-- Schedule monitoring (using pg_cron extension)
SELECT cron.schedule('performance-check', '*/5 * * * *', 'SELECT check_database_performance();');
```

---

## Caching Strategies

### Query Result Caching

```sql
-- Application-level caching with cache keys
CREATE TABLE query_cache (
    cache_key VARCHAR(255) PRIMARY KEY,
    query_result JSONB,
    expires_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_query_cache_expires ON query_cache (expires_at);

-- Cache management functions
CREATE OR REPLACE FUNCTION get_cached_result(key VARCHAR(255))
RETURNS JSONB AS $$
DECLARE
    result JSONB;
BEGIN
    SELECT query_result INTO result
    FROM query_cache
    WHERE cache_key = key 
    AND expires_at > CURRENT_TIMESTAMP;
    
    RETURN result;
END;
$$ LANGUAGE plpgsql;

CREATE OR REPLACE FUNCTION set_cache_result(key VARCHAR(255), data JSONB, ttl_seconds INT)
RETURNS void AS $$
BEGIN
    INSERT INTO query_cache (cache_key, query_result, expires_at)
    VALUES (key, data, CURRENT_TIMESTAMP + (ttl_seconds || ' seconds')::INTERVAL)
    ON CONFLICT (cache_key) 
    DO UPDATE SET 
        query_result = EXCLUDED.query_result,
        expires_at = EXCLUDED.expires_at,
        created_at = CURRENT_TIMESTAMP;
END;
$$ LANGUAGE plpgsql;
```

### Materialized Views for Caching

```sql
-- Complex aggregation materialized view
CREATE MATERIALIZED VIEW customer_metrics_cache AS
SELECT 
    c.customer_id,
    c.customer_name,
    c.registration_date,
    COUNT(o.order_id) as total_orders,
    COALESCE(SUM(o.total_amount), 0) as lifetime_value,
    COALESCE(AVG(o.total_amount), 0) as avg_order_value,
    MAX(o.order_date) as last_order_date,
    CASE 
        WHEN MAX(o.order_date) >= CURRENT_DATE - INTERVAL '30 days' THEN 'Active'
        WHEN MAX(o.order_date) >= CURRENT_DATE - INTERVAL '90 days' THEN 'At Risk'
        ELSE 'Inactive'
    END as customer_status
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.customer_name, c.registration_date;

-- Create indexes on materialized view
CREATE INDEX idx_customer_metrics_status ON customer_metrics_cache (customer_status);
CREATE INDEX idx_customer_metrics_value ON customer_metrics_cache (lifetime_value DESC);

-- Incremental refresh strategy
CREATE OR REPLACE FUNCTION refresh_customer_metrics()
RETURNS void AS $$
BEGIN
    -- Check if concurrent refresh is needed
    IF NOT EXISTS (
        SELECT 1 FROM pg_locks 
        WHERE locktype = 'advisory' 
        AND objid = 12345
    ) THEN
        PERFORM pg_advisory_lock(12345);
        REFRESH MATERIALIZED VIEW CONCURRENTLY customer_metrics_cache;
        PERFORM pg_advisory_unlock(12345);
    END IF;
END;
$$ LANGUAGE plpgsql;
```

---

## Hardware Optimization

### Storage Optimization

```sql
-- Monitor table and index sizes
SELECT 
    schemaname,
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as total_size,
    pg_size_pretty(pg_relation_size(schemaname||'.'||tablename)) as table_size,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename) - 
                   pg_relation_size(schemaname||'.'||tablename)) as index_size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;

-- Tablespace management for different storage tiers
CREATE TABLESPACE fast_ssd LOCATION '/mnt/fast_ssd';
CREATE TABLESPACE slow_hdd LOCATION '/mnt/slow_hdd';

-- Place frequently accessed tables on fast storage
ALTER TABLE orders SET TABLESPACE fast_ssd;
ALTER TABLE customers SET TABLESPACE fast_ssd;

-- Place archive tables on slower storage
ALTER TABLE orders_archive SET TABLESPACE slow_hdd;
```

### Memory and CPU Optimization

```sql
-- VACUUM and ANALYZE scheduling
-- Daily VACUUM on high-activity tables
DO $$
DECLARE
    table_record RECORD;
BEGIN
    FOR table_record IN 
        SELECT schemaname, tablename 
        FROM pg_stat_user_tables 
        WHERE n_tup_ins + n_tup_upd + n_tup_del > 10000
    LOOP
        EXECUTE 'VACUUM ANALYZE ' || quote_ident(table_record.schemaname) || 
                '.' || quote_ident(table_record.tablename);
    END LOOP;
END $$;

-- Parallel query configuration
SET max_parallel_workers_per_gather = 4;
SET max_parallel_workers = 8;
SET parallel_setup_cost = 1000;
SET parallel_tuple_cost = 0.1;

-- Force parallel execution for large scans
EXPLAIN (ANALYZE, BUFFERS)
SELECT /*+ Parallel(orders 4) */
    customer_id,
    COUNT(*) as order_count,
    SUM(total_amount) as total_spent
FROM orders
WHERE order_date >= '2024-01-01'
GROUP BY customer_id;
```

---

## Interview Questions

### Execution Plan Analysis

**Q1: How would you optimize this slow query?**

```sql
-- Given query (slow)
SELECT c.customer_name, o.order_date, o.total_amount
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_date >= '2024-01-01'
AND o.total_amount > 1000
ORDER BY o.order_date DESC;
```

**Answer:**
1. **Analyze execution plan**: `EXPLAIN (ANALYZE, BUFFERS)`
2. **Check indexes**: Ensure indexes on `orders(order_date, total_amount)` and `orders(customer_id)`
3. **Consider composite index**: `orders(order_date, total_amount, customer_id)` for covering index
4. **Optimize join**: If result set is small, nested loop might be efficient

```sql
-- Optimized version
CREATE INDEX idx_orders_date_amount_customer ON orders (order_date, total_amount, customer_id);
CREATE INDEX idx_customers_id_name ON customers (customer_id) INCLUDE (customer_name);
```

**Q2: A query that was fast yesterday is now slow. What could be the reasons?**

**Answer:**
- **Statistics outdated**: Run `ANALYZE` on affected tables
- **Index bloat**: Check for index fragmentation, consider `REINDEX`
- **Parameter sniffing**: Query plan cached with different parameters
- **Lock contention**: Check for blocking queries
- **Hardware issues**: Disk I/O, memory pressure
- **Data growth**: Table size increased significantly

### Index Strategy Questions

**Q3: Design indexes for this query workload:**

```sql
-- Query patterns:
-- 1. SELECT * FROM orders WHERE customer_id = ? AND status = ?
-- 2. SELECT * FROM orders WHERE order_date BETWEEN ? AND ? ORDER BY order_date
-- 3. SELECT customer_id, SUM(total_amount) FROM orders WHERE order_date >= ? GROUP BY customer_id
```

**Answer:**
```sql
-- Index 1: For customer + status queries
CREATE INDEX idx_orders_customer_status ON orders (customer_id, status);

-- Index 2: For date range queries with ordering
CREATE INDEX idx_orders_date ON orders (order_date);

-- Index 3: Covering index for aggregation queries
CREATE INDEX idx_orders_date_customer_amount ON orders (order_date, customer_id, total_amount);
```

**Q4: When would you choose a partial index over a full index?**

**Answer:**
- **Selective conditions**: When queries frequently filter on specific values
- **Storage savings**: Reduce index size for large tables
- **Performance**: Faster index scans on smaller indexes

```sql
-- Example: Most queries only care about active customers
CREATE INDEX idx_customers_active_email ON customers (email) 
WHERE status = 'active';
```

### Partitioning Questions

**Q5: You have a 500GB table that's becoming slow. How would you approach partitioning?**

**Answer:**
1. **Analyze query patterns**: What columns are most frequently used in WHERE clauses?
2. **Choose partitioning strategy**:
   - Range: For time-series data
   - Hash: For even distribution
   - List: For categorical data
3. **Plan migration**: Online or offline approach
4. **Consider maintenance**: Automatic partition creation/dropping

```sql
-- Example: Time-based partitioning
CREATE TABLE large_table_new (
    id BIGINT,
    created_date DATE NOT NULL,
    data JSONB
) PARTITION BY RANGE (created_date);

-- Create partitions for each month
-- Plan migration strategy
```

**Q6: Explain partition pruning and how to ensure it works.**

**Answer:**
- **Partition pruning**: Query planner eliminates unnecessary partitions
- **Requirements**: WHERE clause must match partition key
- **Verification**: Check execution plan for partition elimination

```sql
-- Good: Will use partition pruning
SELECT * FROM sales WHERE sale_date = '2024-01-15';

-- Bad: Cannot prune partitions
SELECT * FROM sales WHERE EXTRACT(month FROM sale_date) = 1;
```

### Performance Tuning Scenarios

**Q7: Your database is running out of memory. How do you diagnose and fix it?**

**Answer:**
1. **Check memory usage**:
   ```sql
   -- PostgreSQL
   SELECT * FROM pg_stat_database;
   SELECT * FROM pg_stat_bgwriter;
   ```
2. **Identify memory consumers**: Large queries, connections, shared buffers
3. **Tune configuration**: Adjust `shared_buffers`, `work_mem`, `effective_cache_size`
4. **Optimize queries**: Reduce memory-intensive operations
5. **Consider scaling**: Add more RAM or distribute load

**Q8: How would you handle a scenario where SELECT queries are blocking INSERT operations?**

**Answer:**
1. **Check lock contention**:
   ```sql
   SELECT * FROM pg_locks WHERE NOT granted;
   ```
2. **Identify long-running queries**: `pg_stat_activity`
3. **Solutions**:
   - Use appropriate isolation levels
   - Implement query timeout
   - Consider read replicas for SELECT queries
   - Optimize indexes to reduce lock duration
   - Use connection pooling

**Q9: Design a monitoring strategy for a high-traffic e-commerce database.**

**Answer:**
```sql
-- Key metrics to monitor:
-- 1. Connection count and active queries
-- 2. Cache hit ratio (target: >95%)
-- 3. Query performance (slow query log)
-- 4. Lock contention and deadlocks
-- 5. Table and index bloat
-- 6. Disk I/O and space usage

-- Automated alerts for:
-- - Cache hit ratio < 95%
-- - Queries running > 5 minutes
-- - Connection count > 80% of max
-- - Disk space > 80% full
-- - Deadlock count > 10/hour
```

### Optimization Trade-offs

**Q10: When would you choose denormalization for performance, and what are the trade-offs?**

**Answer:**
**When to denormalize:**
- Read-heavy workloads with complex joins
- Reporting and analytics queries
- When join performance is consistently poor

**Trade-offs:**
- **Pros**: Faster reads, simpler queries, reduced join overhead
- **Cons**: Data redundancy, update complexity, potential inconsistency

```sql
-- Example: Denormalized order summary
CREATE TABLE order_summary_denorm (
    order_id INT PRIMARY KEY,
    customer_id INT,
    customer_name VARCHAR(100),    -- Denormalized
    customer_email VARCHAR(100),   -- Denormalized
    order_date DATE,
    total_amount DECIMAL(12,2),
    item_count INT,                -- Denormalized aggregate
    product_names TEXT             -- Denormalized list
);

-- Maintain consistency with triggers or ETL processes
```

---

## Key Performance Principles

1. **Measure first**: Always profile before optimizing
2. **Index strategically**: Create indexes based on query patterns
3. **Partition large tables**: Use appropriate partitioning strategy
4. **Monitor continuously**: Set up automated performance monitoring
5. **Optimize queries**: Understand execution plans and join algorithms
6. **Cache wisely**: Use materialized views and query caching effectively
7. **Scale appropriately**: Consider read replicas and sharding when needed
8. **Maintain regularly**: Keep statistics updated and indexes healthy

Remember: Performance optimization is an iterative process. Start with the biggest bottlenecks and measure the impact of each change.
