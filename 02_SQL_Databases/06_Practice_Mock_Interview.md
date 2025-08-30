# Practice Problems & Mock Interview Prep

## Table of Contents
1. [SQL Practice Problems](#sql-practice-problems)
2. [Database Design Scenarios](#database-design-scenarios)
3. [Performance Optimization Cases](#performance-optimization-cases)
4. [NoSQL Implementation Challenges](#nosql-implementation-challenges)
5. [System Design Database Questions](#system-design-database-questions)
6. [Mock Interview Scenarios](#mock-interview-scenarios)
7. [Common Gotchas and Edge Cases](#common-gotchas-and-edge-cases)
8. [Interview Checklists](#interview-checklists)

---

## SQL Practice Problems

### Problem 1: Complex Analytics Query
**Scenario:** E-commerce platform needs customer lifetime value analysis

```sql
-- Sample Data Structure
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(100),
    registration_date DATE,
    country VARCHAR(50)
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    order_date DATE,
    total_amount DECIMAL(10,2),
    status VARCHAR(20)
);

CREATE TABLE order_items (
    order_item_id INT PRIMARY KEY,
    order_id INT,
    product_id INT,
    quantity INT,
    unit_price DECIMAL(10,2)
);

CREATE TABLE products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100),
    category VARCHAR(50),
    cost_price DECIMAL(10,2)
);

-- Problem: Calculate customer lifetime value with the following metrics:
-- 1. Total revenue per customer
-- 2. Average order value
-- 3. Order frequency (orders per month since registration)
-- 4. Customer lifetime (months since registration)
-- 5. Predicted CLV (revenue / lifetime * expected remaining months)
```

**Solution:**
```sql
WITH customer_metrics AS (
    SELECT 
        c.customer_id,
        c.customer_name,
        c.registration_date,
        COUNT(DISTINCT o.order_id) as total_orders,
        COALESCE(SUM(o.total_amount), 0) as total_revenue,
        COALESCE(AVG(o.total_amount), 0) as avg_order_value,
        MIN(o.order_date) as first_order_date,
        MAX(o.order_date) as last_order_date,
        DATEDIFF(MONTH, c.registration_date, CURRENT_DATE) as customer_lifetime_months,
        CASE 
            WHEN COUNT(DISTINCT o.order_id) > 0 
            THEN DATEDIFF(MONTH, c.registration_date, MAX(o.order_date))
            ELSE 0 
        END as active_months
    FROM customers c
    LEFT JOIN orders o ON c.customer_id = o.customer_id 
                      AND o.status = 'completed'
    GROUP BY c.customer_id, c.customer_name, c.registration_date
),
customer_clv AS (
    SELECT 
        *,
        CASE 
            WHEN active_months > 0 
            THEN total_revenue / NULLIF(active_months, 0)
            ELSE 0 
        END as monthly_revenue,
        CASE 
            WHEN customer_lifetime_months > 0 
            THEN total_orders / NULLIF(customer_lifetime_months, 0)
            ELSE 0 
        END as order_frequency_per_month,
        -- Predicted CLV assuming 24 month expected lifetime
        CASE 
            WHEN active_months > 0 AND customer_lifetime_months > 0
            THEN (total_revenue / NULLIF(active_months, 0)) * 
                 GREATEST(24 - customer_lifetime_months, 0)
            ELSE 0 
        END as predicted_clv
    FROM customer_metrics
)
SELECT 
    customer_id,
    customer_name,
    registration_date,
    total_orders,
    total_revenue,
    ROUND(avg_order_value, 2) as avg_order_value,
    ROUND(order_frequency_per_month, 3) as orders_per_month,
    customer_lifetime_months,
    ROUND(monthly_revenue, 2) as monthly_revenue,
    ROUND(predicted_clv, 2) as predicted_clv,
    CASE 
        WHEN predicted_clv > 1000 THEN 'High Value'
        WHEN predicted_clv > 500 THEN 'Medium Value'
        WHEN predicted_clv > 100 THEN 'Low Value'
        ELSE 'At Risk'
    END as customer_segment
FROM customer_clv
ORDER BY predicted_clv DESC;
```

### Problem 2: Time-Series Gap Analysis
**Scenario:** Identify missing data points in time-series sensor data

```sql
-- Sample Data
CREATE TABLE sensor_readings (
    sensor_id VARCHAR(20),
    reading_time TIMESTAMP,
    temperature DECIMAL(5,2),
    humidity DECIMAL(5,2)
);

-- Problem: Find gaps in sensor data where readings are missing for more than 1 hour
-- Expected readings every 15 minutes
```

**Solution:**
```sql
WITH time_series AS (
    -- Generate expected time series (every 15 minutes)
    SELECT 
        sensor_id,
        reading_time,
        LAG(reading_time) OVER (
            PARTITION BY sensor_id 
            ORDER BY reading_time
        ) as prev_reading_time
    FROM sensor_readings
    WHERE reading_time >= CURRENT_DATE - INTERVAL '7 days'
),
gaps AS (
    SELECT 
        sensor_id,
        prev_reading_time as gap_start,
        reading_time as gap_end,
        TIMESTAMPDIFF(MINUTE, prev_reading_time, reading_time) as gap_minutes
    FROM time_series
    WHERE prev_reading_time IS NOT NULL
    AND TIMESTAMPDIFF(MINUTE, prev_reading_time, reading_time) > 60
),
gap_analysis AS (
    SELECT 
        sensor_id,
        gap_start,
        gap_end,
        gap_minutes,
        gap_minutes / 15 as missed_readings,
        CASE 
            WHEN gap_minutes > 240 THEN 'Critical'
            WHEN gap_minutes > 120 THEN 'Major'
            ELSE 'Minor'
        END as gap_severity
    FROM gaps
)
SELECT 
    sensor_id,
    COUNT(*) as total_gaps,
    SUM(missed_readings) as total_missed_readings,
    AVG(gap_minutes) as avg_gap_minutes,
    MAX(gap_minutes) as max_gap_minutes,
    SUM(CASE WHEN gap_severity = 'Critical' THEN 1 ELSE 0 END) as critical_gaps,
    SUM(CASE WHEN gap_severity = 'Major' THEN 1 ELSE 0 END) as major_gaps,
    SUM(CASE WHEN gap_severity = 'Minor' THEN 1 ELSE 0 END) as minor_gaps
FROM gap_analysis
GROUP BY sensor_id
ORDER BY total_missed_readings DESC;
```

### Problem 3: Hierarchical Data Processing
**Scenario:** Process organizational hierarchy with recursive CTE

```sql
-- Sample Data
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100),
    manager_id INT,
    department VARCHAR(50),
    salary DECIMAL(10,2),
    hire_date DATE
);

-- Problem: Calculate total team size and budget for each manager
-- including all direct and indirect reports
```

**Solution:**
```sql
WITH RECURSIVE employee_hierarchy AS (
    -- Base case: All employees
    SELECT 
        employee_id,
        employee_name,
        manager_id,
        department,
        salary,
        hire_date,
        employee_id as top_manager_id,
        0 as level,
        CAST(employee_name AS VARCHAR(500)) as hierarchy_path
    FROM employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- Recursive case: Add direct reports
    SELECT 
        e.employee_id,
        e.employee_name,
        e.manager_id,
        e.department,
        e.salary,
        e.hire_date,
        eh.top_manager_id,
        eh.level + 1,
        CONCAT(eh.hierarchy_path, ' -> ', e.employee_name)
    FROM employees e
    JOIN employee_hierarchy eh ON e.manager_id = eh.employee_id
),
manager_teams AS (
    SELECT 
        manager_id,
        COUNT(*) as direct_reports,
        SUM(salary) as direct_reports_budget
    FROM employees
    WHERE manager_id IS NOT NULL
    GROUP BY manager_id
),
full_hierarchy_stats AS (
    SELECT 
        eh.employee_id,
        eh.employee_name,
        eh.department,
        eh.salary,
        eh.level,
        eh.hierarchy_path,
        COUNT(subordinate.employee_id) as total_subordinates,
        COALESCE(SUM(subordinate.salary), 0) as total_team_budget,
        COALESCE(mt.direct_reports, 0) as direct_reports,
        COALESCE(mt.direct_reports_budget, 0) as direct_budget
    FROM employee_hierarchy eh
    LEFT JOIN employee_hierarchy subordinate 
        ON subordinate.hierarchy_path LIKE CONCAT(eh.hierarchy_path, '%')
        AND subordinate.employee_id != eh.employee_id
    LEFT JOIN manager_teams mt ON eh.employee_id = mt.manager_id
    GROUP BY eh.employee_id, eh.employee_name, eh.department, 
             eh.salary, eh.level, eh.hierarchy_path, 
             mt.direct_reports, mt.direct_reports_budget
)
SELECT 
    employee_id,
    employee_name,
    department,
    salary,
    level,
    direct_reports,
    total_subordinates,
    ROUND(direct_budget, 2) as direct_budget,
    ROUND(total_team_budget, 2) as total_team_budget,
    ROUND((salary + total_team_budget), 2) as total_cost_center,
    hierarchy_path
FROM full_hierarchy_stats
WHERE total_subordinates > 0  -- Only managers
ORDER BY total_cost_center DESC;
```

---

## Database Design Scenarios

### Scenario 1: Multi-Tenant SaaS Platform

**Requirements:**
- Support thousands of tenants
- Data isolation between tenants
- Scalable architecture
- Cost-effective storage

**Design Options and Trade-offs:**

#### Option 1: Shared Database, Shared Schema
```sql
-- All tables include tenant_id
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    tenant_id INT NOT NULL,
    username VARCHAR(50),
    email VARCHAR(100),
    created_at TIMESTAMP,
    
    INDEX idx_tenant_user (tenant_id, user_id),
    CONSTRAINT fk_tenant FOREIGN KEY (tenant_id) REFERENCES tenants(tenant_id)
);

CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    tenant_id INT NOT NULL,
    user_id BIGINT,
    order_date DATE,
    total_amount DECIMAL(10,2),
    
    INDEX idx_tenant_order (tenant_id, order_date),
    CONSTRAINT fk_tenant_order FOREIGN KEY (tenant_id) REFERENCES tenants(tenant_id)
);

-- Row-level security policy
CREATE POLICY tenant_isolation ON users
FOR ALL TO application_role
USING (tenant_id = current_setting('app.current_tenant_id')::INT);

-- Pros: Cost-effective, easy maintenance, efficient resource usage
-- Cons: Risk of data leakage, complex queries, noisy neighbor issues
```

#### Option 2: Shared Database, Separate Schemas
```sql
-- Dynamic schema creation per tenant
CREATE SCHEMA tenant_1;
CREATE SCHEMA tenant_2;

-- Tables in each schema
CREATE TABLE tenant_1.users (
    user_id BIGINT PRIMARY KEY,
    username VARCHAR(50),
    email VARCHAR(100)
);

CREATE TABLE tenant_2.users (
    user_id BIGINT PRIMARY KEY,
    username VARCHAR(50),
    email VARCHAR(100)
);

-- Application layer handles schema routing
-- Pros: Better isolation, simpler queries per tenant
-- Cons: Schema management complexity, migration challenges
```

#### Option 3: Separate Databases
```sql
-- Separate database per tenant
CREATE DATABASE tenant_1_db;
CREATE DATABASE tenant_2_db;

-- Connection routing in application
class DatabaseRouter:
    def get_connection(self, tenant_id):
        db_name = f"tenant_{tenant_id}_db"
        return get_database_connection(db_name)

-- Pros: Complete isolation, easier compliance, independent scaling
-- Cons: Higher costs, complex backup/maintenance
```

### Scenario 2: Event-Driven Architecture Database Design

**Requirements:**
- Support event sourcing
- CQRS implementation
- High-throughput event processing
- Event replay capabilities

```sql
-- Event Store Design
CREATE TABLE events (
    event_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    aggregate_id VARCHAR(100) NOT NULL,
    aggregate_type VARCHAR(50) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    event_version INT NOT NULL,
    event_data JSON NOT NULL,
    metadata JSON,
    occurred_at TIMESTAMP(6) DEFAULT CURRENT_TIMESTAMP(6),
    
    INDEX idx_aggregate (aggregate_id, event_version),
    INDEX idx_occurred_at (occurred_at),
    INDEX idx_event_type (event_type),
    UNIQUE KEY uk_aggregate_version (aggregate_id, event_version)
);

-- Snapshots for performance
CREATE TABLE snapshots (
    aggregate_id VARCHAR(100) PRIMARY KEY,
    aggregate_type VARCHAR(50) NOT NULL,
    snapshot_data JSON NOT NULL,
    snapshot_version INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_created_at (created_at)
);

-- Read model projections
CREATE TABLE order_projections (
    order_id VARCHAR(100) PRIMARY KEY,
    customer_id VARCHAR(100),
    customer_name VARCHAR(200),  -- Denormalized
    order_status VARCHAR(50),
    total_amount DECIMAL(12,2),
    item_count INT,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    version INT,
    
    INDEX idx_customer (customer_id),
    INDEX idx_status (order_status),
    INDEX idx_created_at (created_at)
);

-- Event processing tracking
CREATE TABLE event_processing_checkpoints (
    processor_name VARCHAR(100) PRIMARY KEY,
    last_processed_event_id BIGINT,
    last_processed_at TIMESTAMP,
    processing_lag_seconds INT GENERATED ALWAYS AS (
        TIMESTAMPDIFF(SECOND, last_processed_at, CURRENT_TIMESTAMP)
    ) STORED,
    
    FOREIGN KEY (last_processed_event_id) REFERENCES events(event_id)
);
```

---

## Performance Optimization Cases

### Case 1: Slow Dashboard Query Optimization

**Problem:** Dashboard showing monthly sales trends is timing out

**Original Query (Slow):**
```sql
SELECT 
    DATE_FORMAT(o.order_date, '%Y-%m') as month,
    COUNT(*) as total_orders,
    SUM(o.total_amount) as total_revenue,
    AVG(o.total_amount) as avg_order_value,
    COUNT(DISTINCT o.customer_id) as unique_customers,
    (SELECT COUNT(*) FROM customers c WHERE c.registration_date <= LAST_DAY(o.order_date)) as total_customers_to_date
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id
WHERE o.order_date >= '2023-01-01'
AND o.status = 'completed'
GROUP BY DATE_FORMAT(o.order_date, '%Y-%m')
ORDER BY month;
```

**Optimization Steps:**

1. **Create Materialized Aggregates:**
```sql
-- Pre-aggregated monthly statistics
CREATE TABLE monthly_sales_summary (
    year_month DATE PRIMARY KEY,
    total_orders INT,
    total_revenue DECIMAL(15,2),
    avg_order_value DECIMAL(10,2),
    unique_customers INT,
    total_customers_to_date INT,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- Optimized indexes
CREATE INDEX idx_orders_date_status ON orders (order_date, status);
CREATE INDEX idx_orders_customer_date ON orders (customer_id, order_date);
```

2. **Incremental Update Process:**
```sql
-- Procedure to update monthly summaries
DELIMITER //
CREATE PROCEDURE UpdateMonthlySummary(IN target_month DATE)
BEGIN
    DECLARE month_start DATE DEFAULT DATE_FORMAT(target_month, '%Y-%m-01');
    DECLARE month_end DATE DEFAULT LAST_DAY(target_month);
    
    INSERT INTO monthly_sales_summary (
        year_month, total_orders, total_revenue, 
        avg_order_value, unique_customers, total_customers_to_date
    )
    SELECT 
        month_start,
        COUNT(*),
        SUM(total_amount),
        AVG(total_amount),
        COUNT(DISTINCT customer_id),
        (SELECT COUNT(*) FROM customers WHERE registration_date <= month_end)
    FROM orders
    WHERE order_date BETWEEN month_start AND month_end
    AND status = 'completed'
    ON DUPLICATE KEY UPDATE
        total_orders = VALUES(total_orders),
        total_revenue = VALUES(total_revenue),
        avg_order_value = VALUES(avg_order_value),
        unique_customers = VALUES(unique_customers),
        total_customers_to_date = VALUES(total_customers_to_date),
        last_updated = CURRENT_TIMESTAMP;
END //
DELIMITER ;
```

3. **Optimized Dashboard Query:**
```sql
-- Fast query using pre-aggregated data
SELECT 
    DATE_FORMAT(year_month, '%Y-%m') as month,
    total_orders,
    total_revenue,
    ROUND(avg_order_value, 2) as avg_order_value,
    unique_customers,
    total_customers_to_date,
    ROUND(total_revenue / total_customers_to_date, 2) as revenue_per_customer
FROM monthly_sales_summary
WHERE year_month >= '2023-01-01'
ORDER BY year_month;
```

### Case 2: High-Frequency Insert Optimization

**Problem:** Order processing system can't keep up with peak traffic

**Optimization Strategies:**

1. **Batch Insert Implementation:**
```sql
-- Instead of individual inserts
INSERT INTO orders (customer_id, order_date, total_amount, status) 
VALUES (123, '2024-01-15', 99.99, 'pending');

-- Use batch inserts
INSERT INTO orders (customer_id, order_date, total_amount, status) 
VALUES 
(123, '2024-01-15', 99.99, 'pending'),
(124, '2024-01-15', 149.99, 'pending'),
(125, '2024-01-15', 79.99, 'pending'),
-- ... up to 1000 rows at once
;
```

2. **Partitioned Tables:**
```sql
-- Partition by date for better insert performance
CREATE TABLE orders (
    order_id BIGINT AUTO_INCREMENT,
    customer_id INT,
    order_date DATE NOT NULL,
    total_amount DECIMAL(10,2),
    status VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (order_id, order_date)
) PARTITION BY RANGE (YEAR(order_date)) (
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p_future VALUES LESS THAN MAXVALUE
);
```

3. **Async Processing Pattern:**
```python
# Queue-based order processing
import asyncio
import aioredis
import aiomysql

class OrderProcessor:
    def __init__(self):
        self.redis = aioredis.from_url("redis://localhost")
        self.db_pool = None
    
    async def queue_order(self, order_data):
        """Queue order for async processing"""
        await self.redis.lpush("order_queue", json.dumps(order_data))
        return {"status": "queued", "order_id": order_data["order_id"]}
    
    async def process_order_batch(self, batch_size=100):
        """Process orders in batches"""
        orders = []
        
        for _ in range(batch_size):
            order_data = await self.redis.brpop("order_queue", timeout=1)
            if order_data:
                orders.append(json.loads(order_data[1]))
            else:
                break
        
        if orders:
            await self.batch_insert_orders(orders)
    
    async def batch_insert_orders(self, orders):
        """Insert orders in batch"""
        async with self.db_pool.acquire() as conn:
            async with conn.cursor() as cursor:
                values = [(o["customer_id"], o["order_date"], 
                          o["total_amount"], o["status"]) for o in orders]
                
                await cursor.executemany(
                    "INSERT INTO orders (customer_id, order_date, total_amount, status) VALUES (%s, %s, %s, %s)",
                    values
                )
                await conn.commit()
```

---

## NoSQL Implementation Challenges

### Challenge 1: MongoDB Schema Migration

**Scenario:** Need to migrate from embedded to referenced document structure for scalability

**Current Schema (Embedded):**
```javascript
// Orders with embedded items (becoming too large)
{
  "_id": ObjectId("..."),
  "customer_id": "CUST123",
  "order_date": ISODate("2024-01-15"),
  "items": [
    {
      "product_id": "PROD001",
      "product_name": "Laptop",
      "quantity": 1,
      "price": 999.99,
      "specifications": { /* large nested object */ }
    },
    // ... potentially hundreds of items
  ],
  "total_amount": 1999.98
}
```

**Migration Strategy:**
```javascript
// 1. Create new collections
db.createCollection("order_items");

// 2. Migration script with versioning
db.orders.find({schema_version: {$exists: false}}).forEach(function(order) {
    // Extract items to separate collection
    if (order.items && order.items.length > 0) {
        var orderItems = order.items.map(function(item) {
            return {
                order_id: order._id,
                product_id: item.product_id,
                product_name: item.product_name,
                quantity: item.quantity,
                price: item.price,
                specifications: item.specifications,
                created_at: new Date()
            };
        });
        
        // Insert items into new collection
        db.order_items.insertMany(orderItems);
    }
    
    // Update order document
    db.orders.updateOne(
        {_id: order._id},
        {
            $unset: {items: ""},
            $set: {
                schema_version: 2,
                item_count: order.items ? order.items.length : 0,
                migrated_at: new Date()
            }
        }
    );
});

// 3. Create indexes for new structure
db.order_items.createIndex({"order_id": 1});
db.order_items.createIndex({"product_id": 1});
db.orders.createIndex({"schema_version": 1});
```

### Challenge 2: Cassandra Data Modeling for Time-Series

**Requirement:** Store IoT sensor data with efficient time-range queries and hot/cold data separation

```sql
-- Hot data table (last 30 days)
CREATE TABLE sensor_data_hot (
    sensor_id UUID,
    bucket_hour TIMESTAMP,  -- Hour-based bucketing
    measurement_time TIMESTAMP,
    temperature DOUBLE,
    humidity DOUBLE,
    pressure DOUBLE,
    PRIMARY KEY ((sensor_id, bucket_hour), measurement_time)
) WITH CLUSTERING ORDER BY (measurement_time DESC)
AND default_time_to_live = 2592000;  -- 30 days TTL

-- Cold data table (historical archive)
CREATE TABLE sensor_data_cold (
    sensor_id UUID,
    bucket_day DATE,        -- Day-based bucketing
    measurement_time TIMESTAMP,
    temperature DOUBLE,
    humidity DOUBLE,
    pressure DOUBLE,
    PRIMARY KEY ((sensor_id, bucket_day), measurement_time)
) WITH CLUSTERING ORDER BY (measurement_time DESC)
AND compaction = {
    'class': 'TimeWindowCompactionStrategy',
    'compaction_window_unit': 'DAYS',
    'compaction_window_size': 1
};

-- Aggregated hourly summaries
CREATE TABLE sensor_hourly_stats (
    sensor_id UUID,
    stat_hour TIMESTAMP,
    avg_temperature DOUBLE,
    min_temperature DOUBLE,
    max_temperature DOUBLE,
    avg_humidity DOUBLE,
    reading_count COUNTER,
    PRIMARY KEY (sensor_id, stat_hour)
) WITH CLUSTERING ORDER BY (stat_hour DESC);

-- Query patterns
-- Recent data (hot table)
SELECT * FROM sensor_data_hot
WHERE sensor_id = ? AND bucket_hour = ?
AND measurement_time >= ? AND measurement_time <= ?;

-- Historical data (cold table)
SELECT * FROM sensor_data_cold
WHERE sensor_id = ? AND bucket_day = ?
AND measurement_time >= ? AND measurement_time <= ?;

-- Aggregated analytics
SELECT * FROM sensor_hourly_stats
WHERE sensor_id = ?
AND stat_hour >= ? AND stat_hour <= ?;
```

---

## System Design Database Questions

### Question 1: Design Database for a Chat Application

**Requirements:**
- Support 100M users
- Real-time messaging
- Message history
- Group chats
- Online presence

**Database Design:**

```sql
-- User management
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    username VARCHAR(50) UNIQUE,
    email VARCHAR(100) UNIQUE,
    password_hash VARCHAR(256),
    display_name VARCHAR(100),
    avatar_url VARCHAR(500),
    last_seen TIMESTAMP,
    status ENUM('online', 'away', 'offline'),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Chat rooms/conversations
CREATE TABLE conversations (
    conversation_id BIGINT PRIMARY KEY,
    conversation_type ENUM('direct', 'group'),
    name VARCHAR(100),  -- For group chats
    description TEXT,
    created_by BIGINT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (created_by) REFERENCES users(user_id)
);

-- Conversation participants
CREATE TABLE conversation_participants (
    conversation_id BIGINT,
    user_id BIGINT,
    joined_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    role ENUM('admin', 'member') DEFAULT 'member',
    last_read_message_id BIGINT,
    is_active BOOLEAN DEFAULT TRUE,
    
    PRIMARY KEY (conversation_id, user_id),
    FOREIGN KEY (conversation_id) REFERENCES conversations(conversation_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);

-- Messages (partitioned by conversation for scalability)
CREATE TABLE messages (
    message_id BIGINT AUTO_INCREMENT,
    conversation_id BIGINT,
    sender_id BIGINT,
    message_type ENUM('text', 'image', 'file', 'system'),
    content TEXT,
    metadata JSON,  -- For attachments, reactions, etc.
    reply_to_message_id BIGINT,
    is_edited BOOLEAN DEFAULT FALSE,
    is_deleted BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    PRIMARY KEY (conversation_id, message_id),
    FOREIGN KEY (conversation_id) REFERENCES conversations(conversation_id),
    FOREIGN KEY (sender_id) REFERENCES users(user_id),
    INDEX idx_created_at (created_at),
    INDEX idx_sender (sender_id)
) PARTITION BY HASH(conversation_id) PARTITIONS 16;
```

**Scaling Considerations:**

```python
# Redis for real-time features
class ChatRedisManager:
    def __init__(self):
        self.redis = redis.Redis()
    
    # Online presence
    def set_user_online(self, user_id):
        self.redis.setex(f"online:{user_id}", 300, "true")  # 5-minute TTL
        self.redis.zadd("online_users", {user_id: time.time()})
    
    # Real-time message delivery
    def publish_message(self, conversation_id, message_data):
        self.redis.publish(f"chat:{conversation_id}", json.dumps(message_data))
    
    # Unread message counts
    def increment_unread(self, user_id, conversation_id):
        self.redis.hincrby(f"unread:{user_id}", conversation_id, 1)
    
    # Message caching for recent messages
    def cache_recent_messages(self, conversation_id, messages):
        key = f"recent_messages:{conversation_id}"
        pipe = self.redis.pipeline()
        pipe.delete(key)
        for msg in messages:
            pipe.lpush(key, json.dumps(msg))
        pipe.expire(key, 3600)  # 1 hour
        pipe.execute()
```

### Question 2: Design Database for a Content Delivery Network (CDN)

**Requirements:**
- Global edge locations
- Cache metadata
- Content popularity tracking
- Geographic routing

```sql
-- Edge locations
CREATE TABLE edge_locations (
    location_id VARCHAR(20) PRIMARY KEY,
    city VARCHAR(100),
    country VARCHAR(50),
    region VARCHAR(50),
    latitude DECIMAL(10,8),
    longitude DECIMAL(11,8),
    capacity_gb BIGINT,
    is_active BOOLEAN DEFAULT TRUE
);

-- Content metadata
CREATE TABLE content_items (
    content_id VARCHAR(100) PRIMARY KEY,
    content_type ENUM('image', 'video', 'document', 'application'),
    original_url VARCHAR(500),
    file_size BIGINT,
    mime_type VARCHAR(100),
    checksum VARCHAR(64),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP,
    cache_control VARCHAR(200)
);

-- Cache entries across edge locations
CREATE TABLE cache_entries (
    content_id VARCHAR(100),
    location_id VARCHAR(20),
    cache_status ENUM('cached', 'caching', 'expired', 'evicted'),
    cached_at TIMESTAMP,
    last_accessed TIMESTAMP,
    access_count BIGINT DEFAULT 0,
    hit_ratio DECIMAL(5,4),
    
    PRIMARY KEY (content_id, location_id),
    FOREIGN KEY (content_id) REFERENCES content_items(content_id),
    FOREIGN KEY (location_id) REFERENCES edge_locations(location_id),
    INDEX idx_last_accessed (location_id, last_accessed),
    INDEX idx_access_count (location_id, access_count DESC)
);

-- Request analytics
CREATE TABLE request_logs (
    log_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    content_id VARCHAR(100),
    location_id VARCHAR(20),
    client_ip INET,
    user_agent VARCHAR(500),
    referer VARCHAR(500),
    cache_hit BOOLEAN,
    response_time_ms INT,
    bytes_served BIGINT,
    request_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_content_time (content_id, request_time),
    INDEX idx_location_time (location_id, request_time)
) PARTITION BY RANGE (UNIX_TIMESTAMP(request_time)) (
    PARTITION p202401 VALUES LESS THAN (UNIX_TIMESTAMP('2024-02-01')),
    PARTITION p202402 VALUES LESS THAN (UNIX_TIMESTAMP('2024-03-01')),
    -- ... monthly partitions
);
```

---

## Mock Interview Scenarios

### Scenario 1: Senior Data Engineer Interview

**Interviewer:** "We have a data pipeline that processes 10TB of data daily. The pipeline is currently taking 8 hours to complete, but we need it to finish in 4 hours. The data comes from multiple sources: database changes via CDC, file uploads, and API streams. How would you approach optimizing this?"

**Expected Discussion Points:**

1. **Current Architecture Analysis:**
   - "First, I'd analyze the current pipeline to identify bottlenecks"
   - "Profile each stage: ingestion, transformation, loading"
   - "Check resource utilization: CPU, memory, I/O, network"

2. **Optimization Strategies:**
```sql
-- Incremental processing instead of full loads
CREATE TABLE processing_checkpoints (
    source_name VARCHAR(100) PRIMARY KEY,
    last_processed_timestamp TIMESTAMP,
    last_processed_offset BIGINT,
    status VARCHAR(20)
);

-- Partitioned staging tables for parallel processing
CREATE TABLE staging_data (
    partition_key DATE,
    data_id BIGINT,
    source_system VARCHAR(50),
    raw_data JSON,
    processed_at TIMESTAMP
) PARTITION BY RANGE (partition_key);
```

3. **Parallel Processing Design:**
```python
# Spark job optimization example
def optimize_data_pipeline():
    spark = SparkSession.builder \
        .appName("OptimizedPipeline") \
        .config("spark.sql.adaptive.enabled", "true") \
        .config("spark.sql.adaptive.coalescePartitions.enabled", "true") \
        .config("spark.sql.adaptive.skewJoin.enabled", "true") \
        .getOrCreate()
    
    # Read with optimal partitioning
    df = spark.read \
        .option("partitionColumn", "date_partition") \
        .option("numPartitions", "100") \
        .jdbc(url, table, properties)
    
    # Cache frequently used datasets
    df.cache()
    
    # Use broadcast joins for small lookup tables
    broadcast_df = spark.read.table("lookup_table")
    result = df.join(broadcast(broadcast_df), "key")
    
    return result
```

### Scenario 2: Database Architect Interview

**Interviewer:** "Design a database system for a global e-commerce platform that needs to handle Black Friday traffic (100x normal load) while maintaining ACID properties for financial transactions."

**Expected Approach:**

1. **Architecture Overview:**
```sql
-- Multi-region setup with read replicas
-- Primary region: US-East (writes)
-- Read replicas: US-West, Europe, Asia

-- Core transactional tables
CREATE TABLE accounts (
    account_id BIGINT PRIMARY KEY,
    user_id BIGINT,
    balance DECIMAL(15,2),
    currency VARCHAR(3),
    version BIGINT,  -- Optimistic locking
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- Event sourcing for audit trail
CREATE TABLE financial_events (
    event_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    account_id BIGINT,
    event_type VARCHAR(50),
    amount DECIMAL(15,2),
    reference_id VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_account_time (account_id, created_at)
);
```

2. **Scaling Strategy:**
```python
# Database sharding strategy
class DatabaseSharding:
    def __init__(self):
        self.shard_count = 16
        self.connection_pools = {}
    
    def get_shard_id(self, user_id):
        return user_id % self.shard_count
    
    def get_connection(self, user_id):
        shard_id = self.get_shard_id(user_id)
        return self.connection_pools[f"shard_{shard_id}"]
    
    # Distributed transaction handling
    def transfer_money(self, from_user_id, to_user_id, amount):
        from_shard = self.get_shard_id(from_user_id)
        to_shard = self.get_shard_id(to_user_id)
        
        if from_shard == to_shard:
            # Same shard - use local transaction
            return self.local_transfer(from_user_id, to_user_id, amount)
        else:
            # Cross-shard - use distributed transaction
            return self.distributed_transfer(from_user_id, to_user_id, amount)
```

3. **Performance Optimizations:**
```sql
-- Connection pooling configuration
SET GLOBAL max_connections = 2000;
SET GLOBAL thread_cache_size = 100;
SET GLOBAL query_cache_size = 256M;

-- Read/write splitting
-- Writes go to primary
INSERT INTO orders (user_id, total_amount) VALUES (?, ?);

-- Reads from nearest replica
SELECT /*+ READ_FROM_STORAGE(TIFLASH) */ 
    order_id, user_id, total_amount 
FROM orders 
WHERE user_id = ?;

-- Caching strategy
CREATE TABLE hot_data_cache (
    cache_key VARCHAR(255) PRIMARY KEY,
    cache_value JSON,
    expires_at TIMESTAMP,
    
    INDEX idx_expires (expires_at)
);
```

---

## Common Gotchas and Edge Cases

### SQL Gotchas

1. **NULL Handling:**
```sql
-- WRONG: NULL comparisons
SELECT * FROM users WHERE age = NULL;  -- Returns no rows

-- CORRECT: Use IS NULL
SELECT * FROM users WHERE age IS NULL;

-- WRONG: Aggregations with NULLs
SELECT AVG(rating) FROM products;  -- Ignores NULL values

-- CORRECT: Handle NULLs explicitly
SELECT AVG(COALESCE(rating, 0)) FROM products;
```

2. **Date/Time Pitfalls:**
```sql
-- WRONG: Date range with time components
SELECT * FROM orders WHERE order_date = '2024-01-15';  -- Misses times other than 00:00:00

-- CORRECT: Use date ranges
SELECT * FROM orders 
WHERE order_date >= '2024-01-15' 
AND order_date < '2024-01-16';

-- WRONG: Timezone assumptions
SELECT * FROM events WHERE created_at > NOW();

-- CORRECT: Explicit timezone handling
SELECT * FROM events WHERE created_at > UTC_TIMESTAMP();
```

3. **Index Usage Issues:**
```sql
-- WRONG: Function on indexed column prevents index usage
SELECT * FROM users WHERE UPPER(email) = 'JOHN@EXAMPLE.COM';

-- CORRECT: Function-based index or application logic
CREATE INDEX idx_users_email_upper ON users ((UPPER(email)));
-- OR
SELECT * FROM users WHERE email = 'john@example.com';
```

### NoSQL Gotchas

1. **MongoDB Reference Handling:**
```javascript
// WRONG: N+1 query problem
const orders = await Order.find({customer_id: customerId});
for (const order of orders) {
    const customer = await Customer.findById(order.customer_id);  // N+1!
}

// CORRECT: Use aggregation pipeline
const ordersWithCustomers = await Order.aggregate([
    {$match: {customer_id: customerId}},
    {$lookup: {
        from: 'customers',
        localField: 'customer_id',
        foreignField: '_id',
        as: 'customer'
    }}
]);
```

2. **Cassandra Partition Key Design:**
```sql
-- WRONG: Hot partitioning
CREATE TABLE user_events (
    event_date DATE,  -- All today's events in one partition!
    user_id UUID,
    event_time TIMESTAMP,
    event_data TEXT,
    PRIMARY KEY (event_date, user_id, event_time)
);

-- CORRECT: Better distribution
CREATE TABLE user_events (
    user_id UUID,
    event_bucket TEXT,  -- e.g., '2024-01-15-00' (hour buckets)
    event_time TIMESTAMP,
    event_data TEXT,
    PRIMARY KEY ((user_id, event_bucket), event_time)
);
```

---

## Interview Checklists

### Technical Preparation Checklist

#### SQL Skills
- [ ] Complex joins (inner, outer, cross, self-joins)
- [ ] Window functions (ROW_NUMBER, RANK, LAG/LEAD, running totals)
- [ ] CTEs and recursive queries
- [ ] Query optimization and execution plans
- [ ] Index design and usage
- [ ] Transaction isolation levels
- [ ] Stored procedures and functions

#### Database Design
- [ ] Normalization (1NF, 2NF, 3NF, BCNF)
- [ ] Denormalization strategies
- [ ] Star vs snowflake schema
- [ ] Dimensional modeling
- [ ] Data modeling best practices
- [ ] Schema evolution strategies

#### Performance & Scaling
- [ ] Index optimization
- [ ] Query tuning
- [ ] Partitioning strategies
- [ ] Replication and sharding
- [ ] Caching strategies
- [ ] Connection pooling

#### NoSQL Knowledge
- [ ] Document databases (MongoDB)
- [ ] Key-value stores (Redis, DynamoDB)
- [ ] Column-family (Cassandra)
- [ ] Graph databases (Neo4j)
- [ ] CAP theorem implications
- [ ] Consistency models

### Behavioral Preparation

#### System Design Questions
- [ ] Start with requirements gathering
- [ ] Consider scalability from the beginning
- [ ] Discuss trade-offs explicitly
- [ ] Address data consistency needs
- [ ] Plan for monitoring and maintenance

#### Problem-Solving Approach
- [ ] Clarify requirements before coding
- [ ] Start with simple solution, then optimize
- [ ] Explain your thought process
- [ ] Consider edge cases
- [ ] Discuss testing strategies

#### Communication Tips
- [ ] Use diagrams when explaining architecture
- [ ] Explain trade-offs clearly
- [ ] Admit when you don't know something
- [ ] Ask clarifying questions
- [ ] Walk through examples step by step

### Day-of-Interview Checklist

#### Before the Interview
- [ ] Review the company's tech stack
- [ ] Prepare questions about their data architecture
- [ ] Have examples ready from your experience
- [ ] Practice whiteboarding/screen sharing

#### During Technical Portions
- [ ] Think out loud
- [ ] Start with clarifying questions
- [ ] Consider multiple approaches
- [ ] Test your solution with examples
- [ ] Discuss complexity and optimization

#### Questions to Ask Interviewers
- [ ] "What are your biggest data challenges?"
- [ ] "How do you handle schema migrations?"
- [ ] "What's your data consistency strategy?"
- [ ] "How do you monitor database performance?"
- [ ] "What does your disaster recovery plan look like?"

---

## Key Success Strategies

1. **Practice Regularly**: Work through problems daily, not just before interviews
2. **Understand Fundamentals**: Don't just memorize - understand the why behind design decisions
3. **Real-World Experience**: Relate solutions to actual projects you've worked on
4. **Stay Current**: Keep up with modern database technologies and patterns
5. **Think Like an Architect**: Consider scalability, maintenance, and operational concerns
6. **Communicate Clearly**: Your ability to explain complex concepts is as important as knowing them

Remember: Interviews are conversations about solving real problems. Focus on demonstrating your problem-solving approach and ability to make thoughtful engineering trade-offs.
