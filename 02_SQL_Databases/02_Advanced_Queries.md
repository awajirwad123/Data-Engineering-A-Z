# Advanced SQL Queries for Data Engineering

## 🎯 Window Functions - The Power of Analytical SQL

### 1. Introduction to Window Functions

Window functions perform calculations across a set of rows related to the current row, without collapsing the result set like GROUP BY does.

**Syntax:**
```sql
function_name([arguments]) OVER (
    [PARTITION BY partition_expression]
    [ORDER BY sort_expression]
    [ROWS/RANGE frame_specification]
)
```

### 2. Ranking Functions

#### **ROW_NUMBER()**
```sql
-- Assign unique sequential numbers to rows
SELECT 
    employee_id,
    first_name,
    last_name,
    salary,
    department_id,
    ROW_NUMBER() OVER (ORDER BY salary DESC) as overall_rank,
    ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY salary DESC) as dept_rank
FROM employees;

-- Remove duplicates keeping first occurrence
WITH numbered_customers AS (
    SELECT 
        *,
        ROW_NUMBER() OVER (PARTITION BY email ORDER BY created_date) as rn
    FROM customers
)
SELECT *
FROM numbered_customers
WHERE rn = 1;
```

#### **RANK() and DENSE_RANK()**
```sql
-- Compare RANK vs DENSE_RANK
SELECT 
    student_id,
    student_name,
    score,
    RANK() OVER (ORDER BY score DESC) as rank_with_gaps,
    DENSE_RANK() OVER (ORDER BY score DESC) as dense_rank_no_gaps,
    ROW_NUMBER() OVER (ORDER BY score DESC) as row_number
FROM student_scores
ORDER BY score DESC;

-- Example result:
-- Score: 95, 95, 90, 90, 85
-- RANK:     1,  1,  3,  3,  5
-- DENSE_RANK: 1,  1,  2,  2,  3
-- ROW_NUMBER: 1,  2,  3,  4,  5

-- Find top 3 products by sales in each category
WITH product_rankings AS (
    SELECT 
        p.product_id,
        p.product_name,
        p.category_id,
        c.category_name,
        SUM(oi.quantity * oi.unit_price) as total_sales,
        DENSE_RANK() OVER (
            PARTITION BY p.category_id 
            ORDER BY SUM(oi.quantity * oi.unit_price) DESC
        ) as sales_rank
    FROM products p
    JOIN order_items oi ON p.product_id = oi.product_id
    JOIN categories c ON p.category_id = c.category_id
    GROUP BY p.product_id, p.product_name, p.category_id, c.category_name
)
SELECT *
FROM product_rankings
WHERE sales_rank <= 3
ORDER BY category_name, sales_rank;
```

#### **NTILE()**
```sql
-- Divide data into quartiles
SELECT 
    customer_id,
    customer_name,
    total_purchases,
    NTILE(4) OVER (ORDER BY total_purchases DESC) as customer_quartile,
    CASE 
        WHEN NTILE(4) OVER (ORDER BY total_purchases DESC) = 1 THEN 'Top 25%'
        WHEN NTILE(4) OVER (ORDER BY total_purchases DESC) = 2 THEN 'Second 25%'
        WHEN NTILE(4) OVER (ORDER BY total_purchases DESC) = 3 THEN 'Third 25%'
        ELSE 'Bottom 25%'
    END as customer_segment
FROM (
    SELECT 
        c.customer_id,
        c.customer_name,
        SUM(o.total_amount) as total_purchases
    FROM customers c
    LEFT JOIN orders o ON c.customer_id = o.customer_id
    GROUP BY c.customer_id, c.customer_name
) customer_totals
ORDER BY total_purchases DESC;
```

### 3. Aggregate Window Functions

#### **Running Totals and Cumulative Sums**
```sql
-- Calculate running totals
SELECT 
    order_date,
    daily_sales,
    SUM(daily_sales) OVER (ORDER BY order_date) as running_total,
    AVG(daily_sales) OVER (ORDER BY order_date) as running_average
FROM (
    SELECT 
        order_date,
        SUM(total_amount) as daily_sales
    FROM orders
    GROUP BY order_date
) daily_totals
ORDER BY order_date;

-- Monthly sales with year-to-date totals
WITH monthly_sales AS (
    SELECT 
        DATE_TRUNC('month', order_date) as month,
        SUM(total_amount) as monthly_total
    FROM orders
    WHERE EXTRACT(YEAR FROM order_date) = 2024
    GROUP BY DATE_TRUNC('month', order_date)
)
SELECT 
    month,
    monthly_total,
    SUM(monthly_total) OVER (ORDER BY month) as ytd_total,
    monthly_total / SUM(monthly_total) OVER (ORDER BY month) * 100 as percent_of_ytd
FROM monthly_sales
ORDER BY month;
```

#### **Moving Averages and Rolling Windows**
```sql
-- 7-day moving average of sales
SELECT 
    order_date,
    daily_sales,
    AVG(daily_sales) OVER (
        ORDER BY order_date 
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    ) as moving_avg_7_days,
    AVG(daily_sales) OVER (
        ORDER BY order_date 
        ROWS BETWEEN 29 PRECEDING AND CURRENT ROW
    ) as moving_avg_30_days
FROM daily_sales_summary
ORDER BY order_date;

-- Stock price analysis with various moving averages
SELECT 
    trade_date,
    close_price,
    AVG(close_price) OVER (
        ORDER BY trade_date 
        ROWS BETWEEN 4 PRECEDING AND CURRENT ROW
    ) as sma_5,
    AVG(close_price) OVER (
        ORDER BY trade_date 
        ROWS BETWEEN 19 PRECEDING AND CURRENT ROW
    ) as sma_20,
    close_price - AVG(close_price) OVER (
        ORDER BY trade_date 
        ROWS BETWEEN 19 PRECEDING AND CURRENT ROW
    ) as deviation_from_sma20
FROM stock_prices
WHERE symbol = 'AAPL'
ORDER BY trade_date;
```

### 4. Offset Functions (LAG/LEAD)

#### **LAG() - Previous Values**
```sql
-- Compare current month sales with previous month
WITH monthly_sales AS (
    SELECT 
        DATE_TRUNC('month', order_date) as month,
        SUM(total_amount) as sales
    FROM orders
    GROUP BY DATE_TRUNC('month', order_date)
)
SELECT 
    month,
    sales,
    LAG(sales, 1) OVER (ORDER BY month) as prev_month_sales,
    sales - LAG(sales, 1) OVER (ORDER BY month) as sales_change,
    ROUND(
        (sales - LAG(sales, 1) OVER (ORDER BY month)) / 
        LAG(sales, 1) OVER (ORDER BY month) * 100, 2
    ) as percent_change
FROM monthly_sales
ORDER BY month;

-- Customer behavior analysis
SELECT 
    customer_id,
    order_date,
    total_amount,
    LAG(order_date, 1) OVER (PARTITION BY customer_id ORDER BY order_date) as prev_order_date,
    order_date - LAG(order_date, 1) OVER (PARTITION BY customer_id ORDER BY order_date) as days_between_orders,
    total_amount - LAG(total_amount, 1) OVER (PARTITION BY customer_id ORDER BY order_date) as amount_change
FROM orders
WHERE customer_id IN (SELECT customer_id FROM customers WHERE segment = 'VIP')
ORDER BY customer_id, order_date;
```

#### **LEAD() - Future Values**
```sql
-- Predict next purchase based on patterns
SELECT 
    customer_id,
    order_date,
    total_amount,
    LEAD(order_date, 1) OVER (PARTITION BY customer_id ORDER BY order_date) as next_order_date,
    LEAD(order_date, 1) OVER (PARTITION BY customer_id ORDER BY order_date) - order_date as days_to_next_order
FROM orders
ORDER BY customer_id, order_date;

-- Sales forecasting with seasonal patterns
WITH daily_sales AS (
    SELECT 
        order_date,
        SUM(total_amount) as daily_total,
        EXTRACT(DOW FROM order_date) as day_of_week
    FROM orders
    GROUP BY order_date
)
SELECT 
    order_date,
    daily_total,
    LAG(daily_total, 7) OVER (ORDER BY order_date) as same_day_last_week,
    LEAD(daily_total, 7) OVER (ORDER BY order_date) as same_day_next_week,
    (daily_total + LAG(daily_total, 7) OVER (ORDER BY order_date)) / 2 as week_over_week_avg
FROM daily_sales
ORDER BY order_date;
```

### 5. First/Last Value Functions

#### **FIRST_VALUE() and LAST_VALUE()**
```sql
-- Compare each sale to the first and last sales of the month
SELECT 
    order_id,
    order_date,
    total_amount,
    FIRST_VALUE(total_amount) OVER (
        PARTITION BY DATE_TRUNC('month', order_date)
        ORDER BY order_date
        ROWS UNBOUNDED PRECEDING
    ) as first_sale_of_month,
    LAST_VALUE(total_amount) OVER (
        PARTITION BY DATE_TRUNC('month', order_date)
        ORDER BY order_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) as last_sale_of_month
FROM orders
ORDER BY order_date;

-- Track highest and lowest prices in a date range
SELECT 
    product_id,
    price_date,
    price,
    FIRST_VALUE(price) OVER (
        PARTITION BY product_id
        ORDER BY price DESC
        ROWS UNBOUNDED PRECEDING
    ) as highest_price_ever,
    FIRST_VALUE(price) OVER (
        PARTITION BY product_id
        ORDER BY price ASC
        ROWS UNBOUNDED PRECEDING
    ) as lowest_price_ever
FROM product_price_history
ORDER BY product_id, price_date;
```

### 6. Advanced Window Function Techniques

#### **Multiple Window Specifications**
```sql
-- Comprehensive employee analysis
SELECT 
    employee_id,
    first_name,
    last_name,
    department_id,
    salary,
    hire_date,
    
    -- Overall rankings
    ROW_NUMBER() OVER w_salary_desc as overall_salary_rank,
    PERCENT_RANK() OVER w_salary_desc as salary_percentile,
    
    -- Department rankings
    ROW_NUMBER() OVER w_dept_salary as dept_salary_rank,
    COUNT(*) OVER w_dept as dept_employee_count,
    
    -- Salary statistics
    AVG(salary) OVER w_dept as dept_avg_salary,
    salary - AVG(salary) OVER w_dept as salary_deviation_from_dept_avg,
    
    -- Tenure analysis
    EXTRACT(DAYS FROM CURRENT_DATE - hire_date) as tenure_days,
    NTILE(4) OVER (ORDER BY hire_date) as tenure_quartile

FROM employees
WINDOW 
    w_salary_desc AS (ORDER BY salary DESC),
    w_dept AS (PARTITION BY department_id),
    w_dept_salary AS (PARTITION BY department_id ORDER BY salary DESC)
ORDER BY department_id, salary DESC;
```

#### **Conditional Window Functions**
```sql
-- Advanced customer segmentation
WITH customer_metrics AS (
    SELECT 
        c.customer_id,
        c.customer_name,
        c.registration_date,
        COUNT(o.order_id) as total_orders,
        COALESCE(SUM(o.total_amount), 0) as total_spent,
        COALESCE(AVG(o.total_amount), 0) as avg_order_value,
        MAX(o.order_date) as last_order_date
    FROM customers c
    LEFT JOIN orders o ON c.customer_id = o.customer_id
    GROUP BY c.customer_id, c.customer_name, c.registration_date
)
SELECT 
    *,
    -- Recency, Frequency, Monetary scoring
    NTILE(5) OVER (ORDER BY last_order_date DESC NULLS LAST) as recency_score,
    NTILE(5) OVER (ORDER BY total_orders) as frequency_score,
    NTILE(5) OVER (ORDER BY total_spent) as monetary_score,
    
    -- Customer lifetime value ranking
    PERCENT_RANK() OVER (ORDER BY total_spent) as clv_percentile,
    
    -- Customer segments
    CASE 
        WHEN NTILE(5) OVER (ORDER BY total_spent) >= 4 THEN 'High Value'
        WHEN NTILE(5) OVER (ORDER BY total_orders) >= 4 THEN 'High Frequency'
        WHEN EXTRACT(DAYS FROM CURRENT_DATE - last_order_date) <= 30 THEN 'Recent'
        WHEN last_order_date IS NULL THEN 'Never Purchased'
        ELSE 'Standard'
    END as customer_segment

FROM customer_metrics
ORDER BY total_spent DESC;
```

## 🔄 Recursive Queries

### 1. Basic Recursive CTE Structure

```sql
-- Template for recursive queries
WITH RECURSIVE recursive_cte AS (
    -- Base case (anchor)
    SELECT initial_columns
    FROM initial_table
    WHERE base_condition
    
    UNION ALL
    
    -- Recursive case
    SELECT modified_columns
    FROM recursive_cte rc
    JOIN table_name t ON join_condition
    WHERE termination_condition
)
SELECT * FROM recursive_cte;
```

### 2. Organizational Hierarchy

```sql
-- Complete employee hierarchy
WITH RECURSIVE org_chart AS (
    -- CEOs and top-level managers (no manager)
    SELECT 
        employee_id,
        first_name,
        last_name,
        manager_id,
        first_name || ' ' || last_name as full_name,
        job_title,
        0 as level,
        ARRAY[employee_id] as path,
        first_name || ' ' || last_name as hierarchy_path
    FROM employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- All other employees
    SELECT 
        e.employee_id,
        e.first_name,
        e.last_name,
        e.manager_id,
        e.first_name || ' ' || e.last_name as full_name,
        e.job_title,
        oc.level + 1,
        oc.path || e.employee_id,
        oc.hierarchy_path || ' > ' || e.first_name || ' ' || e.last_name
    FROM employees e
    INNER JOIN org_chart oc ON e.manager_id = oc.employee_id
    WHERE NOT (e.employee_id = ANY(oc.path))  -- Prevent infinite loops
)
SELECT 
    REPEAT('  ', level) || full_name as org_structure,
    job_title,
    level,
    hierarchy_path
FROM org_chart
ORDER BY path;

-- Find all subordinates of a specific manager
WITH RECURSIVE subordinates AS (
    SELECT 
        employee_id, 
        first_name, 
        last_name, 
        manager_id, 
        job_title,
        0 as level
    FROM employees
    WHERE employee_id = 100  -- Manager's ID
    
    UNION ALL
    
    SELECT 
        e.employee_id, 
        e.first_name, 
        e.last_name, 
        e.manager_id, 
        e.job_title,
        s.level + 1
    FROM employees e
    INNER JOIN subordinates s ON e.manager_id = s.employee_id
)
SELECT 
    level,
    REPEAT('  ', level) || first_name || ' ' || last_name as name,
    job_title
FROM subordinates
ORDER BY level, last_name;
```

### 3. Category Hierarchies

```sql
-- Product category tree
WITH RECURSIVE category_tree AS (
    -- Root categories
    SELECT 
        category_id,
        category_name,
        parent_category_id,
        0 as level,
        category_name as full_path,
        ARRAY[category_id] as path
    FROM categories
    WHERE parent_category_id IS NULL
    
    UNION ALL
    
    -- Subcategories
    SELECT 
        c.category_id,
        c.category_name,
        c.parent_category_id,
        ct.level + 1,
        ct.full_path || ' > ' || c.category_name,
        ct.path || c.category_id
    FROM categories c
    INNER JOIN category_tree ct ON c.parent_category_id = ct.category_id
)
SELECT 
    REPEAT('  ', level) || category_name as category_hierarchy,
    full_path,
    level,
    (SELECT COUNT(*) FROM products p WHERE p.category_id = ct.category_id) as product_count
FROM category_tree ct
ORDER BY path;
```

### 4. Time Series Generation

```sql
-- Generate date series
WITH RECURSIVE date_series AS (
    SELECT DATE '2024-01-01' as date_value
    
    UNION ALL
    
    SELECT date_value + INTERVAL '1 day'
    FROM date_series
    WHERE date_value < DATE '2024-12-31'
)
SELECT 
    date_value,
    EXTRACT(DOW FROM date_value) as day_of_week,
    TO_CHAR(date_value, 'Day') as day_name,
    EXTRACT(WEEK FROM date_value) as week_number,
    EXTRACT(MONTH FROM date_value) as month_number,
    EXTRACT(QUARTER FROM date_value) as quarter
FROM date_series
ORDER BY date_value;

-- Fill gaps in time series data
WITH RECURSIVE complete_dates AS (
    SELECT 
        (SELECT MIN(order_date) FROM orders) as date_value
    
    UNION ALL
    
    SELECT date_value + INTERVAL '1 day'
    FROM complete_dates
    WHERE date_value < (SELECT MAX(order_date) FROM orders)
),
daily_sales AS (
    SELECT 
        order_date,
        SUM(total_amount) as daily_total
    FROM orders
    GROUP BY order_date
)
SELECT 
    cd.date_value as date,
    COALESCE(ds.daily_total, 0) as sales_amount,
    CASE WHEN ds.daily_total IS NULL THEN 'No Sales' ELSE 'Has Sales' END as sales_status
FROM complete_dates cd
LEFT JOIN daily_sales ds ON cd.date_value = ds.order_date
ORDER BY cd.date_value;
```

## 🔄 Pivot and Unpivot Operations

### 1. Manual Pivot with CASE

```sql
-- Pivot sales data by quarter
SELECT 
    product_category,
    SUM(CASE WHEN quarter = 1 THEN sales_amount ELSE 0 END) as Q1_sales,
    SUM(CASE WHEN quarter = 2 THEN sales_amount ELSE 0 END) as Q2_sales,
    SUM(CASE WHEN quarter = 3 THEN sales_amount ELSE 0 END) as Q3_sales,
    SUM(CASE WHEN quarter = 4 THEN sales_amount ELSE 0 END) as Q4_sales,
    SUM(sales_amount) as total_annual_sales
FROM (
    SELECT 
        p.category_name as product_category,
        EXTRACT(QUARTER FROM o.order_date) as quarter,
        SUM(oi.quantity * oi.unit_price) as sales_amount
    FROM orders o
    JOIN order_items oi ON o.order_id = oi.order_id
    JOIN products pr ON oi.product_id = pr.product_id
    JOIN categories p ON pr.category_id = p.category_id
    WHERE EXTRACT(YEAR FROM o.order_date) = 2024
    GROUP BY p.category_name, EXTRACT(QUARTER FROM o.order_date)
) quarterly_sales
GROUP BY product_category
ORDER BY total_annual_sales DESC;
```

### 2. Dynamic Pivot (PostgreSQL)

```sql
-- Create dynamic pivot for monthly sales
DO $$
DECLARE
    query text;
    month_cols text;
BEGIN
    -- Generate column names for each month
    SELECT string_agg(
        format('SUM(CASE WHEN month = %s THEN sales_amount ELSE 0 END) as "%s"',
               month_num, 
               TO_CHAR(DATE '2024-01-01' + (month_num - 1) * INTERVAL '1 month', 'Mon-YYYY')),
        ', '
        ORDER BY month_num
    ) INTO month_cols
    FROM generate_series(1, 12) as month_num;
    
    -- Build and execute the query
    query := format('
        SELECT 
            product_category,
            %s,
            SUM(sales_amount) as total_annual_sales
        FROM (
            SELECT 
                c.category_name as product_category,
                EXTRACT(MONTH FROM o.order_date) as month,
                SUM(oi.quantity * oi.unit_price) as sales_amount
            FROM orders o
            JOIN order_items oi ON o.order_id = oi.order_id
            JOIN products p ON oi.product_id = p.product_id
            JOIN categories c ON p.category_id = c.category_id
            WHERE EXTRACT(YEAR FROM o.order_date) = 2024
            GROUP BY c.category_name, EXTRACT(MONTH FROM o.order_date)
        ) monthly_data
        GROUP BY product_category
        ORDER BY total_annual_sales DESC',
        month_cols
    );
    
    EXECUTE query;
END $$;
```

### 3. Unpivot Operations

```sql
-- Unpivot quarterly sales data
WITH quarterly_sales AS (
    SELECT 
        'Electronics' as category, 100000 as Q1, 120000 as Q2, 110000 as Q3, 130000 as Q4
    UNION ALL SELECT 'Clothing', 80000, 85000, 75000, 95000
    UNION ALL SELECT 'Books', 30000, 32000, 28000, 35000
)
SELECT 
    category,
    quarter,
    sales_amount
FROM quarterly_sales
UNPIVOT (
    sales_amount FOR quarter IN (Q1, Q2, Q3, Q4)
) as unpivoted_data
ORDER BY category, quarter;

-- Manual unpivot using UNION ALL
WITH quarterly_sales AS (
    SELECT 'Electronics' as category, 100000 as Q1, 120000 as Q2, 110000 as Q3, 130000 as Q4
    UNION ALL SELECT 'Clothing', 80000, 85000, 75000, 95000
    UNION ALL SELECT 'Books', 30000, 32000, 28000, 35000
)
SELECT category, 'Q1' as quarter, Q1 as sales_amount FROM quarterly_sales
UNION ALL SELECT category, 'Q2', Q2 FROM quarterly_sales
UNION ALL SELECT category, 'Q3', Q3 FROM quarterly_sales  
UNION ALL SELECT category, 'Q4', Q4 FROM quarterly_sales
ORDER BY category, quarter;
```

## 🎯 Advanced Join Techniques

### 1. Self-Joins for Comparisons

```sql
-- Find products with price increases
SELECT 
    p1.product_id,
    p1.product_name,
    p1.effective_date as old_date,
    p1.price as old_price,
    p2.effective_date as new_date,
    p2.price as new_price,
    p2.price - p1.price as price_increase,
    ROUND((p2.price - p1.price) / p1.price * 100, 2) as percent_increase
FROM product_price_history p1
JOIN product_price_history p2 ON p1.product_id = p2.product_id
WHERE p2.effective_date = (
    SELECT MIN(effective_date)
    FROM product_price_history p3
    WHERE p3.product_id = p1.product_id
    AND p3.effective_date > p1.effective_date
)
AND p2.price > p1.price
ORDER BY percent_increase DESC;
```

### 2. Advanced Join Conditions

```sql
-- Range joins for time-based analysis
SELECT 
    o.order_id,
    o.order_date,
    o.total_amount,
    p.promotion_name,
    p.discount_percentage
FROM orders o
LEFT JOIN promotions p ON o.order_date BETWEEN p.start_date AND p.end_date
    AND o.total_amount >= p.minimum_order_amount
WHERE o.order_date >= '2024-01-01'
ORDER BY o.order_date;

-- Inequality joins for finding pairs
SELECT 
    e1.first_name || ' ' || e1.last_name as employee1,
    e2.first_name || ' ' || e2.last_name as employee2,
    ABS(e1.salary - e2.salary) as salary_difference
FROM employees e1
JOIN employees e2 ON e1.department_id = e2.department_id
    AND e1.employee_id < e2.employee_id  -- Avoid duplicates
    AND ABS(e1.salary - e2.salary) < 5000
ORDER BY salary_difference;
```

## 📊 Complex Analytical Queries

### 1. Cohort Analysis

```sql
-- Customer cohort analysis
WITH customer_cohorts AS (
    -- First purchase month for each customer
    SELECT 
        customer_id,
        DATE_TRUNC('month', MIN(order_date)) as cohort_month
    FROM orders
    GROUP BY customer_id
),
customer_activities AS (
    -- All customer activities with cohort information
    SELECT 
        cc.customer_id,
        cc.cohort_month,
        DATE_TRUNC('month', o.order_date) as activity_month,
        EXTRACT(YEAR FROM AGE(o.order_date, cc.cohort_month)) * 12 + 
        EXTRACT(MONTH FROM AGE(o.order_date, cc.cohort_month)) as period_number
    FROM customer_cohorts cc
    JOIN orders o ON cc.customer_id = o.customer_id
),
cohort_data AS (
    -- Cohort sizes and retention
    SELECT 
        cohort_month,
        period_number,
        COUNT(DISTINCT customer_id) as customers
    FROM customer_activities
    GROUP BY cohort_month, period_number
),
cohort_sizes AS (
    -- Initial cohort sizes
    SELECT 
        cohort_month,
        customers as cohort_size
    FROM cohort_data
    WHERE period_number = 0
)
SELECT 
    cd.cohort_month,
    cs.cohort_size,
    cd.period_number,
    cd.customers,
    ROUND(cd.customers::numeric / cs.cohort_size * 100, 2) as retention_rate
FROM cohort_data cd
JOIN cohort_sizes cs ON cd.cohort_month = cs.cohort_month
ORDER BY cd.cohort_month, cd.period_number;
```

### 2. RFM Analysis (Recency, Frequency, Monetary)

```sql
-- RFM customer segmentation
WITH customer_rfm AS (
    SELECT 
        c.customer_id,
        c.customer_name,
        -- Recency (days since last order)
        COALESCE(CURRENT_DATE - MAX(o.order_date), 9999) as recency_days,
        -- Frequency (number of orders)
        COUNT(o.order_id) as frequency,
        -- Monetary (total spent)
        COALESCE(SUM(o.total_amount), 0) as monetary
    FROM customers c
    LEFT JOIN orders o ON c.customer_id = o.customer_id
    GROUP BY c.customer_id, c.customer_name
),
rfm_scores AS (
    SELECT 
        *,
        -- RFM scores (1-5 scale, 5 being best)
        CASE 
            WHEN recency_days <= 30 THEN 5
            WHEN recency_days <= 60 THEN 4
            WHEN recency_days <= 90 THEN 3
            WHEN recency_days <= 180 THEN 2
            ELSE 1
        END as recency_score,
        
        CASE 
            WHEN frequency >= 10 THEN 5
            WHEN frequency >= 7 THEN 4
            WHEN frequency >= 4 THEN 3
            WHEN frequency >= 2 THEN 2
            ELSE 1
        END as frequency_score,
        
        NTILE(5) OVER (ORDER BY monetary) as monetary_score
    FROM customer_rfm
)
SELECT 
    *,
    recency_score || frequency_score || monetary_score as rfm_segment,
    CASE 
        WHEN recency_score >= 4 AND frequency_score >= 4 AND monetary_score >= 4 THEN 'Champions'
        WHEN recency_score >= 4 AND frequency_score >= 3 THEN 'Loyal Customers'
        WHEN recency_score >= 4 AND monetary_score >= 4 THEN 'Big Spenders'
        WHEN recency_score >= 3 AND frequency_score >= 3 AND monetary_score >= 3 THEN 'Potential Loyalists'
        WHEN recency_score >= 3 AND monetary_score >= 3 THEN 'New Customers'
        WHEN frequency_score >= 3 THEN 'At Risk'
        WHEN recency_score <= 2 AND frequency_score <= 2 THEN 'Hibernating'
        ELSE 'Others'
    END as customer_segment
FROM rfm_scores
ORDER BY monetary DESC;
```

## 🎯 Common Interview Questions

### **Question 1: Find Consecutive Records**
```sql
-- Find users who logged in on consecutive days
WITH login_with_prev AS (
    SELECT 
        user_id,
        login_date,
        LAG(login_date) OVER (PARTITION BY user_id ORDER BY login_date) as prev_login_date
    FROM user_logins
    WHERE login_date >= '2024-01-01'
),
consecutive_logins AS (
    SELECT 
        user_id,
        login_date,
        prev_login_date,
        CASE 
            WHEN login_date = prev_login_date + INTERVAL '1 day' THEN 1
            ELSE 0
        END as is_consecutive
    FROM login_with_prev
)
SELECT 
    user_id,
    COUNT(*) as consecutive_login_days
FROM consecutive_logins
WHERE is_consecutive = 1
GROUP BY user_id
HAVING COUNT(*) >= 3  -- At least 3 consecutive days
ORDER BY consecutive_login_days DESC;
```

### **Question 2: Calculate Moving Metrics**
```sql
-- Calculate 3-month moving average of sales
WITH monthly_sales AS (
    SELECT 
        DATE_TRUNC('month', order_date) as month,
        SUM(total_amount) as monthly_total
    FROM orders
    GROUP BY DATE_TRUNC('month', order_date)
)
SELECT 
    month,
    monthly_total,
    AVG(monthly_total) OVER (
        ORDER BY month 
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) as three_month_moving_avg,
    LAG(monthly_total, 12) OVER (ORDER BY month) as same_month_last_year,
    CASE 
        WHEN LAG(monthly_total, 12) OVER (ORDER BY month) IS NOT NULL THEN
            ROUND((monthly_total - LAG(monthly_total, 12) OVER (ORDER BY month)) / 
                  LAG(monthly_total, 12) OVER (ORDER BY month) * 100, 2)
        ELSE NULL
    END as yoy_growth_percent
FROM monthly_sales
ORDER BY month;
```

---

**Next**: Move to `03_Database_Design.md` for normalization, schema design, and data modeling concepts.
