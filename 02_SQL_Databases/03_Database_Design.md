# Database Design & Data Modeling

## Table of Contents
1. [Database Normalization](#database-normalization)
2. [Schema Design Principles](#schema-design-principles)
3. [Data Warehouse Design](#data-warehouse-design)
4. [Dimensional Modeling](#dimensional-modeling)
5. [Fact and Dimension Tables](#fact-and-dimension-tables)
6. [Star vs Snowflake Schema](#star-vs-snowflake-schema)
7. [Data Modeling Best Practices](#data-modeling-best-practices)
8. [Design Patterns for Data Engineering](#design-patterns-for-data-engineering)
9. [Interview Questions](#interview-questions)

---

## Database Normalization

### Normal Forms Explained

#### First Normal Form (1NF)
- **Definition**: Eliminate duplicate columns and ensure atomic values
- **Rules**: 
  - Each column contains atomic (indivisible) values
  - No repeating groups or arrays
  - Each row is unique

```sql
-- BAD: Not in 1NF (multiple phone numbers in one column)
CREATE TABLE customers_bad (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    phones VARCHAR(200)  -- '555-1234, 555-5678, 555-9012'
);

-- GOOD: 1NF compliant
CREATE TABLE customers (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE customer_phones (
    customer_id INT,
    phone VARCHAR(20),
    phone_type VARCHAR(10),
    PRIMARY KEY (customer_id, phone),
    FOREIGN KEY (customer_id) REFERENCES customers(id)
);
```

#### Second Normal Form (2NF)
- **Definition**: Meet 1NF + eliminate partial dependencies
- **Rule**: All non-key columns must depend on the entire primary key

```sql
-- BAD: Not in 2NF (supplier_name depends only on supplier_id, not on both parts of the composite key)
CREATE TABLE order_items_bad (
    order_id INT,
    product_id INT,
    supplier_id INT,
    supplier_name VARCHAR(100),  -- Partial dependency
    quantity INT,
    price DECIMAL(10,2),
    PRIMARY KEY (order_id, product_id)
);

-- GOOD: 2NF compliant
CREATE TABLE suppliers (
    supplier_id INT PRIMARY KEY,
    supplier_name VARCHAR(100)
);

CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    supplier_id INT,
    quantity INT,
    price DECIMAL(10,2),
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (supplier_id) REFERENCES suppliers(supplier_id)
);
```

#### Third Normal Form (3NF)
- **Definition**: Meet 2NF + eliminate transitive dependencies
- **Rule**: Non-key columns must not depend on other non-key columns

```sql
-- BAD: Not in 3NF (city and state depend on zip_code, not directly on customer_id)
CREATE TABLE customers_bad (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100),
    zip_code VARCHAR(10),
    city VARCHAR(50),      -- Transitive dependency
    state VARCHAR(2)       -- Transitive dependency
);

-- GOOD: 3NF compliant
CREATE TABLE zip_codes (
    zip_code VARCHAR(10) PRIMARY KEY,
    city VARCHAR(50),
    state VARCHAR(2)
);

CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100),
    zip_code VARCHAR(10),
    FOREIGN KEY (zip_code) REFERENCES zip_codes(zip_code)
);
```

### When to Denormalize

```sql
-- Example: Denormalization for performance in reporting
CREATE TABLE order_summary (
    order_id INT PRIMARY KEY,
    customer_id INT,
    customer_name VARCHAR(100),    -- Denormalized
    customer_email VARCHAR(100),   -- Denormalized
    order_date DATE,
    total_amount DECIMAL(12,2),
    item_count INT,                -- Denormalized aggregate
    status VARCHAR(20)
);

-- Triggers to maintain denormalized data
DELIMITER //
CREATE TRIGGER update_order_summary
    AFTER UPDATE ON orders
    FOR EACH ROW
BEGIN
    UPDATE order_summary 
    SET total_amount = NEW.total_amount,
        status = NEW.status
    WHERE order_id = NEW.order_id;
END//
DELIMITER ;
```

---

## Schema Design Principles

### OLTP vs OLAP Design

#### OLTP (Online Transaction Processing)
```sql
-- Normalized for transactional efficiency
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status ENUM('pending', 'processing', 'shipped', 'delivered'),
    INDEX idx_customer_date (customer_id, order_date),
    INDEX idx_status (status)
);

CREATE TABLE order_items (
    order_item_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    UNIQUE KEY uk_order_product (order_id, product_id)
);
```

#### OLAP (Online Analytical Processing)
```sql
-- Denormalized for analytical queries
CREATE TABLE sales_fact (
    sale_id BIGINT PRIMARY KEY,
    date_key INT NOT NULL,
    customer_key INT NOT NULL,
    product_key INT NOT NULL,
    store_key INT NOT NULL,
    
    -- Measures
    quantity DECIMAL(10,2),
    unit_price DECIMAL(10,2),
    total_amount DECIMAL(12,2),
    cost DECIMAL(12,2),
    profit DECIMAL(12,2),
    
    -- Pre-calculated aggregates
    daily_customer_total DECIMAL(12,2),
    monthly_product_total DECIMAL(12,2),
    
    INDEX idx_date (date_key),
    INDEX idx_customer (customer_key),
    INDEX idx_product (product_key)
);
```

### Schema Evolution Strategies

```sql
-- Versioned schema approach
CREATE TABLE schema_versions (
    version VARCHAR(10) PRIMARY KEY,
    applied_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    description TEXT
);

-- Backward compatible column addition
ALTER TABLE customers 
ADD COLUMN middle_name VARCHAR(50) DEFAULT NULL,
ADD COLUMN created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP;

-- Non-breaking changes with views
CREATE VIEW customer_full_info AS
SELECT 
    customer_id,
    CONCAT(first_name, 
           CASE WHEN middle_name IS NOT NULL 
                THEN CONCAT(' ', middle_name, ' ') 
                ELSE ' ' END,
           last_name) as full_name,
    email,
    created_at
FROM customers;
```

---

## Data Warehouse Design

### Kimball vs Inmon Approaches

#### Kimball (Bottom-Up Dimensional Modeling)
```sql
-- Start with individual data marts
CREATE TABLE sales_fact (
    date_key INT,
    product_key INT,
    customer_key INT,
    store_key INT,
    sales_amount DECIMAL(12,2),
    units_sold INT,
    PRIMARY KEY (date_key, product_key, customer_key, store_key)
);

CREATE TABLE dim_date (
    date_key INT PRIMARY KEY,
    full_date DATE,
    day_of_week VARCHAR(10),
    month_name VARCHAR(10),
    quarter VARCHAR(2),
    year INT,
    is_weekend BOOLEAN,
    is_holiday BOOLEAN
);
```

#### Inmon (Top-Down Enterprise Data Warehouse)
```sql
-- Normalized enterprise data warehouse
CREATE TABLE enterprise_customers (
    customer_id INT PRIMARY KEY,
    customer_natural_key VARCHAR(50),
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    email VARCHAR(100),
    registration_date DATE,
    source_system VARCHAR(20),
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);

CREATE TABLE enterprise_orders (
    order_id BIGINT PRIMARY KEY,
    order_natural_key VARCHAR(50),
    customer_id INT,
    order_date DATE,
    total_amount DECIMAL(12,2),
    source_system VARCHAR(20),
    FOREIGN KEY (customer_id) REFERENCES enterprise_customers(customer_id)
);
```

### Data Vault Modeling

```sql
-- Hub: Core business entities
CREATE TABLE hub_customer (
    customer_hub_key CHAR(32) PRIMARY KEY,  -- Hash key
    customer_business_key VARCHAR(50) NOT NULL UNIQUE,
    load_date TIMESTAMP NOT NULL,
    record_source VARCHAR(50) NOT NULL
);

-- Link: Relationships between hubs
CREATE TABLE link_customer_order (
    customer_order_link_key CHAR(32) PRIMARY KEY,
    customer_hub_key CHAR(32) NOT NULL,
    order_hub_key CHAR(32) NOT NULL,
    load_date TIMESTAMP NOT NULL,
    record_source VARCHAR(50) NOT NULL,
    FOREIGN KEY (customer_hub_key) REFERENCES hub_customer(customer_hub_key),
    FOREIGN KEY (order_hub_key) REFERENCES hub_order(order_hub_key)
);

-- Satellite: Descriptive attributes
CREATE TABLE sat_customer_details (
    customer_hub_key CHAR(32),
    load_date TIMESTAMP,
    load_end_date TIMESTAMP,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    email VARCHAR(100),
    phone VARCHAR(20),
    record_source VARCHAR(50),
    PRIMARY KEY (customer_hub_key, load_date),
    FOREIGN KEY (customer_hub_key) REFERENCES hub_customer(customer_hub_key)
);
```

---

## Dimensional Modeling

### Star Schema Implementation

```sql
-- Central Fact Table
CREATE TABLE fact_sales (
    -- Foreign Keys (Dimensions)
    date_key INT NOT NULL,
    product_key INT NOT NULL,
    customer_key INT NOT NULL,
    store_key INT NOT NULL,
    promotion_key INT DEFAULT 0,  -- Default for no promotion
    
    -- Measures
    quantity_sold DECIMAL(10,2) NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    sales_amount DECIMAL(12,2) NOT NULL,
    cost_amount DECIMAL(12,2) NOT NULL,
    profit_amount DECIMAL(12,2) NOT NULL,
    discount_amount DECIMAL(10,2) DEFAULT 0,
    
    -- Degenerate Dimensions (Transaction-level attributes)
    transaction_id VARCHAR(50),
    
    PRIMARY KEY (date_key, product_key, customer_key, store_key),
    
    -- Foreign Key Constraints
    FOREIGN KEY (date_key) REFERENCES dim_date(date_key),
    FOREIGN KEY (product_key) REFERENCES dim_product(product_key),
    FOREIGN KEY (customer_key) REFERENCES dim_customer(customer_key),
    FOREIGN KEY (store_key) REFERENCES dim_store(store_key),
    FOREIGN KEY (promotion_key) REFERENCES dim_promotion(promotion_key)
);

-- Product Dimension with Hierarchy
CREATE TABLE dim_product (
    product_key INT PRIMARY KEY AUTO_INCREMENT,
    product_id VARCHAR(50) NOT NULL UNIQUE,  -- Natural key
    product_name VARCHAR(100) NOT NULL,
    brand VARCHAR(50),
    category VARCHAR(50),
    subcategory VARCHAR(50),
    department VARCHAR(50),
    unit_of_measure VARCHAR(20),
    package_size VARCHAR(20),
    
    -- Slowly Changing Dimension fields
    effective_date DATE NOT NULL,
    expiry_date DATE DEFAULT '9999-12-31',
    is_current BOOLEAN DEFAULT TRUE,
    
    -- Audit fields
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX idx_product_id (product_id),
    INDEX idx_category (category, subcategory),
    INDEX idx_effective_date (effective_date, expiry_date)
);
```

### Slowly Changing Dimensions (SCD)

#### Type 1: Overwrite
```sql
-- Update existing record
UPDATE dim_customer 
SET 
    email = 'new.email@example.com',
    updated_date = CURRENT_TIMESTAMP
WHERE customer_id = 'CUST001';
```

#### Type 2: Add New Record
```sql
-- Expire current record
UPDATE dim_customer 
SET 
    expiry_date = CURRENT_DATE - INTERVAL 1 DAY,
    is_current = FALSE
WHERE customer_id = 'CUST001' AND is_current = TRUE;

-- Insert new record
INSERT INTO dim_customer (
    customer_id, first_name, last_name, email, phone,
    effective_date, expiry_date, is_current
) VALUES (
    'CUST001', 'John', 'Doe', 'john.doe.new@email.com', '555-1234',
    CURRENT_DATE, '9999-12-31', TRUE
);
```

#### Type 3: Add New Attribute
```sql
-- Add columns for previous values
ALTER TABLE dim_customer 
ADD COLUMN previous_email VARCHAR(100),
ADD COLUMN email_change_date DATE;

-- Update with change tracking
UPDATE dim_customer 
SET 
    previous_email = email,
    email = 'new.email@example.com',
    email_change_date = CURRENT_DATE
WHERE customer_id = 'CUST001';
```

---

## Fact and Dimension Tables

### Fact Table Design Patterns

#### Transaction Fact Table
```sql
CREATE TABLE fact_order_transactions (
    transaction_date_key INT,
    order_date_key INT,
    customer_key INT,
    product_key INT,
    payment_method_key INT,
    
    -- Additive measures
    order_amount DECIMAL(12,2),
    tax_amount DECIMAL(10,2),
    shipping_amount DECIMAL(10,2),
    discount_amount DECIMAL(10,2),
    
    -- Semi-additive measures
    account_balance DECIMAL(12,2),
    
    -- Non-additive measures (ratios, percentages)
    profit_margin_percent DECIMAL(5,2),
    
    -- Factless fact (for tracking events)
    promotion_applied_flag BOOLEAN,
    
    PRIMARY KEY (transaction_date_key, customer_key, product_key)
);
```

#### Periodic Snapshot Fact Table
```sql
CREATE TABLE fact_account_monthly_snapshot (
    snapshot_date_key INT,
    account_key INT,
    customer_key INT,
    product_key INT,
    
    -- Semi-additive measures (balance at point in time)
    beginning_balance DECIMAL(12,2),
    ending_balance DECIMAL(12,2),
    average_daily_balance DECIMAL(12,2),
    
    -- Additive measures (activity for the period)
    total_deposits DECIMAL(12,2),
    total_withdrawals DECIMAL(12,2),
    total_fees DECIMAL(10,2),
    transaction_count INT,
    
    PRIMARY KEY (snapshot_date_key, account_key)
);
```

#### Accumulating Snapshot Fact Table
```sql
CREATE TABLE fact_order_fulfillment (
    order_key INT PRIMARY KEY,
    customer_key INT,
    product_key INT,
    
    -- Multiple date foreign keys for process milestones
    order_date_key INT,
    payment_date_key INT,
    shipment_date_key INT,
    delivery_date_key INT,
    
    -- Measures for each milestone
    order_amount DECIMAL(12,2),
    payment_amount DECIMAL(12,2),
    shipping_cost DECIMAL(10,2),
    
    -- Process duration measures
    order_to_payment_days INT,
    payment_to_shipment_days INT,
    shipment_to_delivery_days INT,
    total_fulfillment_days INT,
    
    -- Status flags
    is_paid BOOLEAN DEFAULT FALSE,
    is_shipped BOOLEAN DEFAULT FALSE,
    is_delivered BOOLEAN DEFAULT FALSE
);
```

### Dimension Design Patterns

#### Conformed Dimensions
```sql
-- Shared across multiple fact tables
CREATE TABLE dim_date (
    date_key INT PRIMARY KEY,
    full_date DATE UNIQUE NOT NULL,
    
    -- Date attributes
    day_number_in_month TINYINT,
    day_number_in_year SMALLINT,
    day_name VARCHAR(10),
    day_abbreviation CHAR(3),
    
    -- Week attributes
    week_number_in_year TINYINT,
    week_beginning_date DATE,
    
    -- Month attributes
    month_number TINYINT,
    month_name VARCHAR(10),
    month_abbreviation CHAR(3),
    
    -- Quarter attributes
    quarter_number TINYINT,
    quarter_name CHAR(2),
    
    -- Year attributes
    year_number SMALLINT,
    
    -- Business calendar
    is_weekday BOOLEAN,
    is_weekend BOOLEAN,
    is_holiday BOOLEAN,
    holiday_name VARCHAR(50),
    
    -- Fiscal calendar
    fiscal_year SMALLINT,
    fiscal_quarter TINYINT,
    fiscal_month TINYINT
);
```

#### Junk Dimensions
```sql
-- Combine low-cardinality flags and indicators
CREATE TABLE dim_order_status (
    order_status_key INT PRIMARY KEY AUTO_INCREMENT,
    
    -- Multiple boolean/small varchar attributes
    payment_method VARCHAR(20),
    shipping_method VARCHAR(20),
    is_gift_wrap BOOLEAN,
    is_expedited BOOLEAN,
    is_international BOOLEAN,
    has_discount BOOLEAN,
    customer_type VARCHAR(15),
    
    UNIQUE KEY uk_status_combination (
        payment_method, shipping_method, is_gift_wrap, 
        is_expedited, is_international, has_discount, customer_type
    )
);
```

#### Role-Playing Dimensions
```sql
-- Same dimension used in multiple roles
CREATE TABLE fact_orders (
    order_date_key INT,      -- Role: Order Date
    ship_date_key INT,       -- Role: Ship Date  
    due_date_key INT,        -- Role: Due Date
    customer_key INT,
    product_key INT,
    
    order_amount DECIMAL(12,2),
    
    FOREIGN KEY (order_date_key) REFERENCES dim_date(date_key),
    FOREIGN KEY (ship_date_key) REFERENCES dim_date(date_key),
    FOREIGN KEY (due_date_key) REFERENCES dim_date(date_key)
);
```

---

## Star vs Snowflake Schema

### Star Schema Benefits

```sql
-- Simple joins, better performance
SELECT 
    d.year_number,
    d.quarter_name,
    p.category,
    p.brand,
    c.customer_segment,
    SUM(f.sales_amount) as total_sales,
    AVG(f.profit_margin_percent) as avg_margin
FROM fact_sales f
JOIN dim_date d ON f.date_key = d.date_key
JOIN dim_product p ON f.product_key = p.product_key
JOIN dim_customer c ON f.customer_key = c.customer_key
WHERE d.year_number = 2024
GROUP BY d.year_number, d.quarter_name, p.category, p.brand, c.customer_segment;
```

### Snowflake Schema Implementation

```sql
-- Normalized product dimension
CREATE TABLE dim_product (
    product_key INT PRIMARY KEY,
    product_id VARCHAR(50),
    product_name VARCHAR(100),
    brand_key INT,
    category_key INT,
    FOREIGN KEY (brand_key) REFERENCES dim_brand(brand_key),
    FOREIGN KEY (category_key) REFERENCES dim_category(category_key)
);

CREATE TABLE dim_brand (
    brand_key INT PRIMARY KEY,
    brand_name VARCHAR(50),
    brand_manager VARCHAR(50),
    brand_country VARCHAR(50)
);

CREATE TABLE dim_category (
    category_key INT PRIMARY KEY,
    category_name VARCHAR(50),
    department_key INT,
    FOREIGN KEY (department_key) REFERENCES dim_department(department_key)
);

CREATE TABLE dim_department (
    department_key INT PRIMARY KEY,
    department_name VARCHAR(50),
    department_manager VARCHAR(50)
);

-- More complex queries but normalized storage
SELECT 
    d.year_number,
    dept.department_name,
    cat.category_name,
    br.brand_name,
    SUM(f.sales_amount) as total_sales
FROM fact_sales f
JOIN dim_date d ON f.date_key = d.date_key
JOIN dim_product p ON f.product_key = p.product_key
JOIN dim_brand br ON p.brand_key = br.brand_key
JOIN dim_category cat ON p.category_key = cat.category_key
JOIN dim_department dept ON cat.department_key = dept.department_key
GROUP BY d.year_number, dept.department_name, cat.category_name, br.brand_name;
```

---

## Data Modeling Best Practices

### Naming Conventions

```sql
-- Consistent naming standards
-- Tables: prefix + descriptive name
-- fact_sales, dim_customer, bridge_account_customer

-- Columns: descriptive + suffix for type
-- customer_key (surrogate key)
-- customer_id (natural key)  
-- sales_amount (measure)
-- is_active (boolean flag)
-- created_date (date)
-- updated_timestamp (timestamp)

-- Indexes: purpose + table + columns
-- idx_sales_customer_date
-- uk_customer_email (unique key)
-- fk_orders_customer (foreign key)
```

### Data Quality Design

```sql
-- Built-in data quality constraints
CREATE TABLE fact_sales (
    date_key INT NOT NULL,
    product_key INT NOT NULL,
    customer_key INT NOT NULL,
    
    -- Data quality constraints
    sales_amount DECIMAL(12,2) NOT NULL CHECK (sales_amount >= 0),
    quantity_sold INT NOT NULL CHECK (quantity_sold > 0),
    unit_price DECIMAL(10,2) NOT NULL CHECK (unit_price > 0),
    
    -- Derived fields with constraints
    total_cost DECIMAL(12,2) GENERATED ALWAYS AS (quantity_sold * unit_price) STORED,
    
    -- Ensure logical consistency
    CONSTRAINT chk_sales_logic CHECK (sales_amount = quantity_sold * unit_price)
);

-- Data quality monitoring
CREATE TABLE data_quality_metrics (
    table_name VARCHAR(50),
    metric_name VARCHAR(50),
    metric_value DECIMAL(10,2),
    threshold_value DECIMAL(10,2),
    status ENUM('PASS', 'WARN', 'FAIL'),
    check_date DATE,
    PRIMARY KEY (table_name, metric_name, check_date)
);
```

### Audit and Lineage

```sql
-- Audit trail table
CREATE TABLE audit_log (
    audit_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    table_name VARCHAR(50) NOT NULL,
    operation_type ENUM('INSERT', 'UPDATE', 'DELETE') NOT NULL,
    record_id VARCHAR(50) NOT NULL,
    old_values JSON,
    new_values JSON,
    changed_by VARCHAR(50) NOT NULL,
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    source_system VARCHAR(50),
    
    INDEX idx_table_date (table_name, changed_at),
    INDEX idx_record (table_name, record_id)
);

-- Data lineage tracking
CREATE TABLE data_lineage (
    lineage_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    source_table VARCHAR(50),
    source_column VARCHAR(50),
    target_table VARCHAR(50),
    target_column VARCHAR(50),
    transformation_rule TEXT,
    dependency_level INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## Design Patterns for Data Engineering

### Event Sourcing Pattern

```sql
-- Event store
CREATE TABLE events (
    event_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    aggregate_id VARCHAR(50) NOT NULL,
    event_type VARCHAR(50) NOT NULL,
    event_data JSON NOT NULL,
    event_version INT NOT NULL,
    occurred_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_aggregate (aggregate_id, event_version)
);

-- Materialized views from events
CREATE TABLE customer_snapshot (
    customer_id VARCHAR(50) PRIMARY KEY,
    current_version INT,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    email VARCHAR(100),
    status VARCHAR(20),
    last_updated TIMESTAMP,
    
    INDEX idx_status (status),
    INDEX idx_updated (last_updated)
);
```

### CQRS (Command Query Responsibility Segregation)

```sql
-- Write model (normalized for transactions)
CREATE TABLE orders_write (
    order_id INT PRIMARY KEY,
    customer_id INT,
    order_date TIMESTAMP,
    status VARCHAR(20),
    
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE order_items_write (
    order_item_id INT PRIMARY KEY,
    order_id INT,
    product_id INT,
    quantity INT,
    price DECIMAL(10,2),
    
    FOREIGN KEY (order_id) REFERENCES orders_write(order_id)
);

-- Read model (denormalized for queries)
CREATE TABLE orders_read (
    order_id INT PRIMARY KEY,
    customer_id INT,
    customer_name VARCHAR(100),
    customer_email VARCHAR(100),
    order_date TIMESTAMP,
    status VARCHAR(20),
    total_amount DECIMAL(12,2),
    item_count INT,
    
    INDEX idx_customer (customer_id),
    INDEX idx_date_status (order_date, status)
);
```

### Temporal Tables

```sql
-- System-versioned temporal table
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    email VARCHAR(100),
    
    -- System time columns
    valid_from TIMESTAMP(6) GENERATED ALWAYS AS ROW START,
    valid_to TIMESTAMP(6) GENERATED ALWAYS AS ROW END,
    
    PERIOD FOR SYSTEM_TIME (valid_from, valid_to)
) WITH SYSTEM VERSIONING;

-- Query historical data
SELECT * FROM customers
FOR SYSTEM_TIME AS OF '2024-01-01 12:00:00'
WHERE customer_id = 123;

-- Query changes over time
SELECT * FROM customers
FOR SYSTEM_TIME FROM '2024-01-01' TO '2024-01-31'
WHERE customer_id = 123;
```

---

## Interview Questions

### Conceptual Questions

**Q1: Explain the difference between OLTP and OLAP database design. When would you use each?**

**Answer:**
- **OLTP (Online Transaction Processing):**
  - Optimized for transactional operations (INSERT, UPDATE, DELETE)
  - Highly normalized (3NF) to reduce redundancy
  - Fast response times for individual transactions
  - High concurrency support
  - Example: E-commerce order processing system

- **OLAP (Online Analytical Processing):**
  - Optimized for complex queries and data analysis
  - Denormalized for read performance
  - Handles large data volumes
  - Supports complex aggregations and reporting
  - Example: Data warehouse for business intelligence

**Q2: What are the pros and cons of Star vs Snowflake schema?**

**Answer:**
- **Star Schema:**
  - Pros: Simple joins, better query performance, easier maintenance
  - Cons: Some data redundancy, larger dimension tables
  
- **Snowflake Schema:**
  - Pros: Normalized storage, reduced redundancy, smaller storage footprint
  - Cons: More complex queries, more joins required, potentially slower performance

**Q3: Explain Slowly Changing Dimensions and their types.**

**Answer:**
- **Type 1 (Overwrite):** Replace old value with new value
  - Use when: Historical values not important
  - Example: Correcting data entry errors
  
- **Type 2 (Add New Record):** Keep history by creating new records
  - Use when: Need to track historical changes
  - Example: Customer address changes
  
- **Type 3 (Add New Attribute):** Store both current and previous values
  - Use when: Need limited history (usually just previous value)
  - Example: Product category changes

### Design Problems

**Q4: Design a database schema for an e-commerce platform that needs to support both transactional operations and analytical reporting.**

**Answer Structure:**
```sql
-- OLTP Schema (Operational)
-- Customers, Orders, Products, Order_Items, Inventory, Payments

-- OLAP Schema (Analytical) 
-- Fact_Sales, Dim_Date, Dim_Customer, Dim_Product, Dim_Store
-- Star schema with appropriate measures and dimensions
```

**Q5: How would you handle a situation where a dimension table has millions of records and is causing performance issues?**

**Answer:**
- **Partitioning:** Partition by date or category
- **Indexing:** Proper indexing on frequently queried columns
- **Mini-dimensions:** Split large dimensions into smaller, more focused ones
- **Junk dimensions:** Combine low-cardinality attributes
- **Caching:** Implement dimension caching strategies

**Q6: Design a data model for tracking customer behavior across multiple touchpoints (web, mobile, email, social media).**

**Answer:**
```sql
-- Event-driven design
CREATE TABLE customer_events (
    event_id BIGINT PRIMARY KEY,
    customer_id VARCHAR(50),
    session_id VARCHAR(50),
    touchpoint VARCHAR(20),
    event_type VARCHAR(50),
    event_timestamp TIMESTAMP,
    event_properties JSON,
    
    INDEX idx_customer_time (customer_id, event_timestamp),
    INDEX idx_touchpoint (touchpoint, event_timestamp)
);

-- Aggregated customer journey
CREATE TABLE customer_journey_summary (
    customer_id VARCHAR(50),
    journey_start TIMESTAMP,
    journey_end TIMESTAMP,
    touchpoint_sequence TEXT,
    conversion_flag BOOLEAN,
    total_interactions INT
);
```

### Performance and Optimization

**Q7: You have a fact table with 100 million records. Queries are becoming slow. What optimization strategies would you consider?**

**Answer:**
1. **Partitioning:** By date, product category, or geography
2. **Indexing:** Composite indexes on frequently filtered columns
3. **Compression:** Column-store compression for analytical workloads
4. **Aggregation tables:** Pre-calculated summary tables
5. **Query optimization:** Analyze execution plans and optimize joins
6. **Hardware:** Consider columnar databases or in-memory solutions

**Q8: How would you design a real-time analytics system that can handle both batch and streaming data?**

**Answer:**
```sql
-- Lambda architecture approach
-- Batch layer: Traditional ETL to data warehouse
-- Speed layer: Real-time stream processing
-- Serving layer: Merge batch and real-time results

-- Unified schema for both batch and streaming
CREATE TABLE unified_events (
    event_id VARCHAR(50) PRIMARY KEY,
    event_time TIMESTAMP,
    processing_time TIMESTAMP,
    source_type ENUM('batch', 'stream'),
    event_data JSON,
    
    -- Deduplication support
    dedup_key VARCHAR(100),
    is_late_arriving BOOLEAN DEFAULT FALSE,
    
    INDEX idx_event_time (event_time),
    INDEX idx_dedup (dedup_key)
);
```

### Data Quality and Governance

**Q9: How would you implement data lineage tracking in your database design?**

**Answer:**
```sql
-- Comprehensive lineage tracking
CREATE TABLE data_lineage (
    lineage_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    source_system VARCHAR(50),
    source_table VARCHAR(50),
    source_column VARCHAR(50),
    target_system VARCHAR(50),
    target_table VARCHAR(50),
    target_column VARCHAR(50),
    transformation_logic TEXT,
    data_flow_type ENUM('ETL', 'ELT', 'Streaming', 'API'),
    dependency_level INT,
    created_by VARCHAR(50),
    created_at TIMESTAMP
);

-- Impact analysis queries
-- Find all downstream dependencies of a source change
-- Track data quality issues back to source
```

**Q10: Design a system to handle data from multiple source systems with different update frequencies and data quality levels.**

**Answer:**
```sql
-- Staging layer with data quality metrics
CREATE TABLE staging_customer_data (
    record_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    source_system VARCHAR(50),
    customer_external_id VARCHAR(50),
    raw_data JSON,
    data_quality_score DECIMAL(3,2),
    validation_errors JSON,
    processing_status ENUM('pending', 'validated', 'rejected', 'processed'),
    received_at TIMESTAMP,
    processed_at TIMESTAMP,
    
    INDEX idx_source_status (source_system, processing_status),
    INDEX idx_received (received_at)
);

-- Master data with conflict resolution
CREATE TABLE master_customers (
    master_customer_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    golden_record JSON,
    confidence_score DECIMAL(3,2),
    last_updated TIMESTAMP,
    source_priority_order JSON,
    
    -- Track contributing sources
    contributing_sources JSON,
    conflict_resolution_rules JSON
);
```

---

## Key Takeaways

1. **Choose the right approach**: OLTP for transactions, OLAP for analytics
2. **Normalization balance**: Normalize for data integrity, denormalize for performance
3. **Dimensional modeling**: Star schema for simplicity, snowflake for storage efficiency
4. **Handle change**: Plan for slowly changing dimensions and schema evolution
5. **Think holistically**: Consider data lineage, quality, and governance from the start
6. **Performance first**: Design with query patterns and performance requirements in mind
7. **Future-proof**: Build flexibility for changing business requirements

Remember: Good database design is about understanding your use cases, data patterns, and performance requirements before choosing specific design patterns and technologies.
