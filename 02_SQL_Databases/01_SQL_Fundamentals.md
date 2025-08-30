# SQL Fundamentals for Data Engineering

## 📚 Core SQL Concepts

### 1. Data Types & Basic Operations

#### **SQL Data Types**
```sql
-- Numeric Types
INTEGER / INT        -- Whole numbers
BIGINT              -- Large integers
DECIMAL(p,s)        -- Fixed-point numbers (precision, scale)
NUMERIC(p,s)        -- Same as DECIMAL
FLOAT / REAL        -- Floating-point numbers
DOUBLE PRECISION    -- Double-precision floating-point

-- String Types
CHAR(n)             -- Fixed-length string
VARCHAR(n)          -- Variable-length string
TEXT                -- Variable-length string (unlimited)

-- Date/Time Types
DATE                -- Date only (YYYY-MM-DD)
TIME                -- Time only (HH:MM:SS)
TIMESTAMP           -- Date and time
TIMESTAMPTZ         -- Timestamp with timezone
INTERVAL            -- Time interval

-- Boolean and Others
BOOLEAN             -- TRUE/FALSE/NULL
JSON / JSONB        -- JSON data (PostgreSQL)
UUID                -- Universally Unique Identifier
ARRAY               -- Array data type (PostgreSQL)
```

#### **Basic Operations**
```sql
-- Creating tables with proper data types
CREATE TABLE employees (
    employee_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    hire_date DATE NOT NULL,
    salary DECIMAL(10,2) CHECK (salary > 0),
    department_id INTEGER,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Basic CRUD operations
INSERT INTO employees (first_name, last_name, email, hire_date, salary, department_id)
VALUES ('John', 'Doe', 'john.doe@company.com', '2024-01-15', 75000.00, 1);

UPDATE employees 
SET salary = salary * 1.05 
WHERE hire_date < '2023-01-01';

DELETE FROM employees 
WHERE is_active = FALSE AND hire_date < '2020-01-01';
```

### 2. Joins - The Foundation of SQL

#### **Inner Join**
```sql
-- Find employees and their department information
SELECT 
    e.first_name,
    e.last_name,
    e.salary,
    d.department_name,
    d.location
FROM employees e
INNER JOIN departments d ON e.department_id = d.department_id;

-- Multiple table joins
SELECT 
    e.first_name,
    e.last_name,
    d.department_name,
    p.project_name,
    ep.role
FROM employees e
INNER JOIN departments d ON e.department_id = d.department_id
INNER JOIN employee_projects ep ON e.employee_id = ep.employee_id
INNER JOIN projects p ON ep.project_id = p.project_id;
```

#### **Left Join (Left Outer Join)**
```sql
-- Find all departments and their employees (including departments with no employees)
SELECT 
    d.department_name,
    e.first_name,
    e.last_name,
    e.salary
FROM departments d
LEFT JOIN employees e ON d.department_id = e.department_id
ORDER BY d.department_name, e.last_name;

-- Count employees per department (including departments with 0 employees)
SELECT 
    d.department_name,
    COUNT(e.employee_id) as employee_count
FROM departments d
LEFT JOIN employees e ON d.department_id = e.department_id
GROUP BY d.department_id, d.department_name;
```

#### **Right Join (Right Outer Join)**
```sql
-- Find all employees and their departments (including employees without departments)
SELECT 
    e.first_name,
    e.last_name,
    COALESCE(d.department_name, 'No Department') as department_name
FROM departments d
RIGHT JOIN employees e ON d.department_id = e.department_id;
```

#### **Full Outer Join**
```sql
-- Find all departments and employees (show orphaned records on both sides)
SELECT 
    COALESCE(d.department_name, 'Unknown Department') as department_name,
    COALESCE(e.first_name || ' ' || e.last_name, 'No Employee') as employee_name
FROM departments d
FULL OUTER JOIN employees e ON d.department_id = e.department_id;
```

#### **Self Join**
```sql
-- Find employees and their managers
SELECT 
    emp.first_name || ' ' || emp.last_name as employee_name,
    mgr.first_name || ' ' || mgr.last_name as manager_name
FROM employees emp
LEFT JOIN employees mgr ON emp.manager_id = mgr.employee_id;

-- Find employees in the same department
SELECT 
    e1.first_name || ' ' || e1.last_name as employee1,
    e2.first_name || ' ' || e2.last_name as employee2,
    d.department_name
FROM employees e1
INNER JOIN employees e2 ON e1.department_id = e2.department_id AND e1.employee_id < e2.employee_id
INNER JOIN departments d ON e1.department_id = d.department_id;
```

#### **Cross Join**
```sql
-- Generate all possible combinations (use with caution!)
SELECT 
    p.product_name,
    c.category_name
FROM products p
CROSS JOIN categories c
WHERE p.category_id IS NULL;  -- Only for products without category
```

### 3. Subqueries - Queries Within Queries

#### **Scalar Subqueries (Return Single Value)**
```sql
-- Find employees earning more than the average salary
SELECT 
    first_name,
    last_name,
    salary,
    (SELECT AVG(salary) FROM employees) as avg_salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- Find the employee with the highest salary in each department
SELECT 
    first_name,
    last_name,
    salary,
    department_id
FROM employees e1
WHERE salary = (
    SELECT MAX(salary) 
    FROM employees e2 
    WHERE e2.department_id = e1.department_id
);
```

#### **Multi-row Subqueries**
```sql
-- Using IN
SELECT first_name, last_name, department_id
FROM employees
WHERE department_id IN (
    SELECT department_id 
    FROM departments 
    WHERE location = 'New York'
);

-- Using EXISTS (often more efficient than IN)
SELECT first_name, last_name, salary
FROM employees e
WHERE EXISTS (
    SELECT 1 
    FROM orders o 
    WHERE o.sales_rep_id = e.employee_id 
    AND o.order_date >= '2024-01-01'
);

-- Using ANY/ALL
SELECT product_name, price
FROM products
WHERE price > ALL (
    SELECT price 
    FROM products 
    WHERE category_id = 1
);
```

#### **Correlated Subqueries**
```sql
-- Find employees earning more than average in their department
SELECT 
    first_name,
    last_name,
    salary,
    department_id
FROM employees e1
WHERE salary > (
    SELECT AVG(salary)
    FROM employees e2
    WHERE e2.department_id = e1.department_id
);

-- Find customers with above-average order amounts
SELECT 
    customer_id,
    customer_name
FROM customers c
WHERE (
    SELECT AVG(total_amount)
    FROM orders o
    WHERE o.customer_id = c.customer_id
) > (
    SELECT AVG(total_amount)
    FROM orders
);
```

### 4. Common Table Expressions (CTEs)

#### **Basic CTE**
```sql
-- Calculate department statistics
WITH dept_stats AS (
    SELECT 
        department_id,
        COUNT(*) as employee_count,
        AVG(salary) as avg_salary,
        MAX(salary) as max_salary,
        MIN(salary) as min_salary
    FROM employees
    GROUP BY department_id
)
SELECT 
    d.department_name,
    ds.employee_count,
    ROUND(ds.avg_salary, 2) as avg_salary,
    ds.max_salary,
    ds.min_salary
FROM dept_stats ds
JOIN departments d ON ds.department_id = d.department_id
ORDER BY ds.avg_salary DESC;
```

#### **Multiple CTEs**
```sql
-- Analyze sales performance
WITH monthly_sales AS (
    SELECT 
        DATE_TRUNC('month', order_date) as month,
        SUM(total_amount) as total_sales,
        COUNT(*) as order_count
    FROM orders
    WHERE order_date >= '2024-01-01'
    GROUP BY DATE_TRUNC('month', order_date)
),
sales_growth AS (
    SELECT 
        month,
        total_sales,
        LAG(total_sales) OVER (ORDER BY month) as prev_month_sales,
        total_sales - LAG(total_sales) OVER (ORDER BY month) as sales_growth
    FROM monthly_sales
)
SELECT 
    month,
    total_sales,
    prev_month_sales,
    sales_growth,
    CASE 
        WHEN prev_month_sales IS NULL THEN 0
        ELSE ROUND((sales_growth / prev_month_sales) * 100, 2)
    END as growth_percentage
FROM sales_growth
ORDER BY month;
```

#### **Recursive CTE**
```sql
-- Find employee hierarchy (manager-subordinate relationships)
WITH RECURSIVE employee_hierarchy AS (
    -- Base case: top-level managers
    SELECT 
        employee_id,
        first_name,
        last_name,
        manager_id,
        first_name || ' ' || last_name as full_name,
        0 as level,
        ARRAY[employee_id] as path
    FROM employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- Recursive case: employees with managers
    SELECT 
        e.employee_id,
        e.first_name,
        e.last_name,
        e.manager_id,
        e.first_name || ' ' || e.last_name as full_name,
        eh.level + 1,
        eh.path || e.employee_id
    FROM employees e
    INNER JOIN employee_hierarchy eh ON e.manager_id = eh.employee_id
    WHERE NOT (e.employee_id = ANY(eh.path))  -- Prevent cycles
)
SELECT 
    REPEAT('  ', level) || full_name as hierarchy,
    level,
    array_to_string(path, ' -> ') as reporting_path
FROM employee_hierarchy
ORDER BY path;

-- Find all subordinates of a specific manager
WITH RECURSIVE subordinates AS (
    SELECT employee_id, first_name, last_name, manager_id, 0 as level
    FROM employees
    WHERE employee_id = 100  -- Specific manager ID
    
    UNION ALL
    
    SELECT e.employee_id, e.first_name, e.last_name, e.manager_id, s.level + 1
    FROM employees e
    INNER JOIN subordinates s ON e.manager_id = s.employee_id
)
SELECT 
    REPEAT('  ', level) || first_name || ' ' || last_name as hierarchy,
    level
FROM subordinates
ORDER BY level, last_name;
```

### 5. Aggregate Functions & GROUP BY

#### **Basic Aggregations**
```sql
-- Basic aggregate functions
SELECT 
    COUNT(*) as total_employees,
    COUNT(DISTINCT department_id) as unique_departments,
    AVG(salary) as average_salary,
    MEDIAN(salary) as median_salary,  -- PostgreSQL
    SUM(salary) as total_salary,
    MIN(salary) as minimum_salary,
    MAX(salary) as maximum_salary,
    STDDEV(salary) as salary_stddev
FROM employees;

-- String aggregations
SELECT 
    department_id,
    STRING_AGG(first_name || ' ' || last_name, ', ' ORDER BY last_name) as employees,
    ARRAY_AGG(salary ORDER BY salary DESC) as salaries  -- PostgreSQL
FROM employees
GROUP BY department_id;
```

#### **GROUP BY with Complex Conditions**
```sql
-- Sales analysis by quarter and product category
SELECT 
    EXTRACT(YEAR FROM order_date) as year,
    EXTRACT(QUARTER FROM order_date) as quarter,
    c.category_name,
    COUNT(*) as order_count,
    SUM(oi.quantity) as total_quantity,
    SUM(oi.quantity * oi.unit_price) as total_revenue,
    AVG(oi.quantity * oi.unit_price) as avg_order_value
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id
JOIN categories c ON p.category_id = c.category_id
WHERE o.order_date >= '2023-01-01'
GROUP BY 
    EXTRACT(YEAR FROM order_date),
    EXTRACT(QUARTER FROM order_date),
    c.category_id,
    c.category_name
HAVING SUM(oi.quantity * oi.unit_price) > 10000
ORDER BY year, quarter, total_revenue DESC;
```

#### **HAVING vs WHERE**
```sql
-- WHERE filters rows before grouping, HAVING filters groups after aggregation
SELECT 
    department_id,
    COUNT(*) as employee_count,
    AVG(salary) as avg_salary
FROM employees
WHERE hire_date >= '2020-01-01'  -- Filter individual rows
GROUP BY department_id
HAVING COUNT(*) > 5              -- Filter groups
   AND AVG(salary) > 60000
ORDER BY avg_salary DESC;
```

#### **ROLLUP, CUBE, and GROUPING SETS**
```sql
-- ROLLUP: Creates subtotals and grand totals
SELECT 
    COALESCE(region, 'All Regions') as region,
    COALESCE(category, 'All Categories') as category,
    SUM(sales_amount) as total_sales
FROM sales_data
GROUP BY ROLLUP(region, category)
ORDER BY region NULLS LAST, category NULLS LAST;

-- CUBE: Creates all possible combinations
SELECT 
    region,
    category,
    sales_quarter,
    SUM(sales_amount) as total_sales
FROM sales_data
GROUP BY CUBE(region, category, sales_quarter);

-- GROUPING SETS: Custom grouping combinations
SELECT 
    region,
    category,
    product_type,
    SUM(sales_amount) as total_sales
FROM sales_data
GROUP BY GROUPING SETS (
    (region),
    (category),
    (region, category),
    ()  -- Grand total
);
```

### 6. Advanced Filtering & Conditions

#### **Complex WHERE Clauses**
```sql
-- Multiple conditions with proper precedence
SELECT *
FROM products
WHERE (category_id = 1 OR category_id = 2)
  AND price BETWEEN 100 AND 500
  AND (stock_quantity > 0 OR is_preorder = TRUE)
  AND product_name ILIKE '%premium%'  -- Case-insensitive LIKE
  AND created_date >= CURRENT_DATE - INTERVAL '1 year';

-- Pattern matching
SELECT *
FROM customers
WHERE phone ~ '^[0-9]{3}-[0-9]{3}-[0-9]{4}$'  -- Regex in PostgreSQL
   OR email SIMILAR TO '%@(gmail|yahoo|hotmail).com'  -- SQL standard
   AND first_name NOT LIKE 'Test%';
```

#### **NULL Handling**
```sql
-- Proper NULL handling
SELECT 
    customer_id,
    COALESCE(middle_name, '') as middle_name,
    NULLIF(phone, '') as phone,  -- Convert empty string to NULL
    CASE 
        WHEN email IS NULL THEN 'No Email'
        WHEN email = '' THEN 'Empty Email'
        ELSE email
    END as email_status
FROM customers
WHERE phone IS NOT NULL
   OR email IS NOT NULL;

-- Using CASE for complex logic
SELECT 
    product_id,
    product_name,
    price,
    CASE 
        WHEN price < 50 THEN 'Budget'
        WHEN price BETWEEN 50 AND 200 THEN 'Mid-range'
        WHEN price BETWEEN 200 AND 500 THEN 'Premium'
        ELSE 'Luxury'
    END as price_category,
    CASE 
        WHEN stock_quantity = 0 THEN 'Out of Stock'
        WHEN stock_quantity < 10 THEN 'Low Stock'
        ELSE 'In Stock'
    END as stock_status
FROM products;
```

## 🎯 Common Interview Problems

### **Problem 1: Second Highest Salary**
```sql
-- Method 1: Using OFFSET
SELECT salary
FROM employees
ORDER BY salary DESC
OFFSET 1
LIMIT 1;

-- Method 2: Using subquery
SELECT MAX(salary) as second_highest_salary
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

-- Method 3: Using window functions
WITH ranked_salaries AS (
    SELECT 
        salary,
        DENSE_RANK() OVER (ORDER BY salary DESC) as rank
    FROM employees
)
SELECT salary
FROM ranked_salaries
WHERE rank = 2;
```

### **Problem 2: Department Top Earners**
```sql
-- Find top 3 earners in each department
WITH ranked_employees AS (
    SELECT 
        employee_id,
        first_name,
        last_name,
        salary,
        department_id,
        ROW_NUMBER() OVER (
            PARTITION BY department_id 
            ORDER BY salary DESC
        ) as rank
    FROM employees
)
SELECT 
    re.first_name,
    re.last_name,
    re.salary,
    d.department_name
FROM ranked_employees re
JOIN departments d ON re.department_id = d.department_id
WHERE re.rank <= 3
ORDER BY d.department_name, re.rank;
```

### **Problem 3: Consecutive Login Days**
```sql
-- Find users with at least 3 consecutive login days
WITH login_groups AS (
    SELECT 
        user_id,
        login_date,
        login_date - ROW_NUMBER() OVER (
            PARTITION BY user_id 
            ORDER BY login_date
        ) * INTERVAL '1 day' as group_id
    FROM user_logins
    GROUP BY user_id, login_date  -- Remove duplicate logins on same day
),
consecutive_counts AS (
    SELECT 
        user_id,
        group_id,
        COUNT(*) as consecutive_days,
        MIN(login_date) as start_date,
        MAX(login_date) as end_date
    FROM login_groups
    GROUP BY user_id, group_id
)
SELECT 
    user_id,
    consecutive_days,
    start_date,
    end_date
FROM consecutive_counts
WHERE consecutive_days >= 3
ORDER BY user_id, start_date;
```

## 📚 Performance Tips

### **Indexing Guidelines**
```sql
-- Create indexes on frequently queried columns
CREATE INDEX idx_employees_department_id ON employees(department_id);
CREATE INDEX idx_orders_customer_date ON orders(customer_id, order_date);
CREATE INDEX idx_products_category_price ON products(category_id, price);

-- Partial indexes for filtered queries
CREATE INDEX idx_active_employees ON employees(department_id) 
WHERE is_active = TRUE;

-- Covering indexes (include additional columns)
CREATE INDEX idx_orders_covering ON orders(customer_id, order_date) 
INCLUDE (total_amount, status);
```

### **Query Optimization**
```sql
-- Use EXISTS instead of IN for subqueries
-- Good
SELECT * FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o 
    WHERE o.customer_id = c.customer_id
);

-- Avoid
SELECT * FROM customers c
WHERE c.customer_id IN (
    SELECT customer_id FROM orders
);

-- Use LIMIT for large result sets
SELECT * FROM products
ORDER BY created_date DESC
LIMIT 100;

-- Avoid SELECT * in production
SELECT product_id, product_name, price  -- Specify needed columns
FROM products
WHERE category_id = 1;
```

## 🔍 Data Quality Checks

```sql
-- Check for duplicates
SELECT email, COUNT(*)
FROM customers
GROUP BY email
HAVING COUNT(*) > 1;

-- Identify data quality issues
SELECT 
    'Missing Email' as issue,
    COUNT(*) as count
FROM customers
WHERE email IS NULL OR email = ''
UNION ALL
SELECT 
    'Invalid Phone Format' as issue,
    COUNT(*) as count
FROM customers
WHERE phone !~ '^\([0-9]{3}\) [0-9]{3}-[0-9]{4}$'
UNION ALL
SELECT 
    'Future Birth Date' as issue,
    COUNT(*) as count
FROM customers
WHERE birth_date > CURRENT_DATE;
```

---

**Next**: Move to `02_Advanced_Queries.md` for window functions and complex analytical queries.
