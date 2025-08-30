# Week 3-4: SQL & Databases (Days 15-28)

## 🎯 Learning Objectives
- Master complex SQL queries and optimization
- Understand database design and normalization
- Learn window functions and advanced analytics
- Practice data modeling (star schema, snowflake schema)
- Handle real-world database scenarios

## 📅 Daily Schedule

### **Day 15-16: SQL Fundamentals Review**
**Time**: 2 hours/day
- JOINs, subqueries, CTEs
- Aggregate functions, GROUP BY, HAVING
- Data types, constraints, indexes

### **Day 17-18: Advanced SQL Queries**
**Time**: 2 hours/day
- Window functions (ROW_NUMBER, RANK, LAG/LEAD)
- Advanced JOINs and set operations
- Recursive queries, pivoting

### **Day 19-21: Database Design & Modeling**
**Time**: 2 hours/day (4 hours on weekend)
- Normalization (1NF, 2NF, 3NF, BCNF)
- Star schema vs Snowflake schema
- Dimensional modeling, fact/dimension tables

### **Day 22-24: Performance & Optimization**
**Time**: 2 hours/day
- Query execution plans
- Index strategies, partitioning
- Query optimization techniques

### **Day 25-26: NoSQL & Modern Databases**
**Time**: 2 hours/day
- MongoDB, Cassandra concepts
- ACID vs BASE properties
- CAP theorem, eventual consistency

### **Day 27-28: Practice & Mock Interview**
**Time**: 2-4 hours/day
- Complex SQL problems
- Database design scenarios
- Mock interview preparation

## 📚 Study Materials

### **Books & Documentation**
- "SQL Performance Explained" by Markus Winand
- "Database Design for Mere Mortals" by Michael Hernandez
- PostgreSQL/MySQL official documentation

### **Online Resources**
- LeetCode Database problems
- HackerRank SQL domain
- SQLZoo interactive tutorials
- Mode Analytics SQL Tutorial

### **Practice Platforms**
- SQLBolt
- W3Schools SQL
- DataCamp SQL courses
- Kaggle Learn SQL

## 💻 Practice Problems

### **Day 15-16: SQL Fundamentals** (8 problems)

#### Problem 1: Employee Salary Analysis
```sql
-- Find employees earning more than their department average
SELECT e.name, e.salary, d.department_name
FROM employees e
JOIN departments d ON e.department_id = d.id
WHERE e.salary > (
    SELECT AVG(salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

#### Problem 2: Customer Order History
```sql
-- Find customers with orders in last 30 days and their total spend
WITH recent_orders AS (
    SELECT customer_id, SUM(total_amount) as total_spend
    FROM orders
    WHERE order_date >= CURRENT_DATE - INTERVAL '30 days'
    GROUP BY customer_id
)
SELECT c.name, c.email, ro.total_spend
FROM customers c
JOIN recent_orders ro ON c.id = ro.customer_id
ORDER BY ro.total_spend DESC;
```

### **Day 17-18: Advanced Queries** (10 problems)

#### Problem 3: Running Totals with Window Functions
```sql
-- Calculate running total of sales by month
SELECT 
    date_trunc('month', order_date) as month,
    SUM(total_amount) as monthly_sales,
    SUM(SUM(total_amount)) OVER (
        ORDER BY date_trunc('month', order_date)
    ) as running_total
FROM orders
GROUP BY date_trunc('month', order_date)
ORDER BY month;
```

#### Problem 4: Top N per Group
```sql
-- Find top 3 products by sales in each category
WITH ranked_products AS (
    SELECT 
        p.category_id,
        p.name,
        SUM(oi.quantity * oi.price) as total_sales,
        ROW_NUMBER() OVER (
            PARTITION BY p.category_id 
            ORDER BY SUM(oi.quantity * oi.price) DESC
        ) as rank
    FROM products p
    JOIN order_items oi ON p.id = oi.product_id
    GROUP BY p.category_id, p.name
)
SELECT * FROM ranked_products WHERE rank <= 3;
```

### **Day 19-21: Database Design** (6 problems)

#### Problem 5: E-commerce Schema Design
Design normalized schema for:
- Customers, Orders, Products, Categories
- Order Items, Inventory, Suppliers
- Reviews, Ratings, Wishlists

```sql
-- Star Schema for Sales Analytics
CREATE TABLE fact_sales (
    sale_id BIGINT PRIMARY KEY,
    customer_key INT REFERENCES dim_customer(customer_key),
    product_key INT REFERENCES dim_product(product_key),
    date_key INT REFERENCES dim_date(date_key),
    store_key INT REFERENCES dim_store(store_key),
    quantity INT,
    unit_price DECIMAL(10,2),
    total_amount DECIMAL(10,2),
    discount_amount DECIMAL(10,2)
);

CREATE TABLE dim_customer (
    customer_key INT PRIMARY KEY,
    customer_id INT,
    name VARCHAR(100),
    email VARCHAR(100),
    segment VARCHAR(50),
    registration_date DATE
);
```

### **Day 22-24: Performance Optimization** (8 problems)

#### Problem 6: Query Optimization
```sql
-- Before: Slow query
SELECT * FROM orders o
JOIN customers c ON o.customer_id = c.id
WHERE o.order_date BETWEEN '2024-01-01' AND '2024-12-31'
AND c.country = 'USA';

-- After: Optimized with proper indexing
CREATE INDEX idx_orders_date_customer ON orders(order_date, customer_id);
CREATE INDEX idx_customers_country ON customers(country);

-- Rewritten query
SELECT o.id, o.total_amount, c.name
FROM orders o
JOIN customers c ON o.customer_id = c.id
WHERE c.country = 'USA'
AND o.order_date >= '2024-01-01'
AND o.order_date < '2025-01-01';
```

### **Day 25-26: NoSQL Concepts** (4 problems)

#### Problem 7: MongoDB Query Design
```javascript
// Find customers with orders > $1000 in last month
db.orders.aggregate([
    {
        $match: {
            order_date: {
                $gte: new Date(new Date().setMonth(new Date().getMonth() - 1))
            },
            total_amount: { $gt: 1000 }
        }
    },
    {
        $group: {
            _id: "$customer_id",
            total_orders: { $sum: 1 },
            total_spent: { $sum: "$total_amount" }
        }
    },
    {
        $lookup: {
            from: "customers",
            localField: "_id",
            foreignField: "_id",
            as: "customer_info"
        }
    }
]);
```

## 🎤 Interview Questions

### **SQL Coding Questions**
1. **Second Highest Salary**: Find the second highest salary from employees table
2. **Consecutive Numbers**: Find all numbers that appear at least 3 times consecutively
3. **Department Top Salaries**: Find employees who earn top 3 salaries in each department
4. **Trip Cancellation Rate**: Calculate cancellation rate for trips by date
5. **Rising Temperature**: Find dates with higher temperature than previous day

### **Database Design Questions**
1. Design a database schema for a social media platform (Facebook-like)
2. How would you design a database for an e-commerce platform?
3. Design tables for a ride-sharing application (Uber-like)
4. Create a schema for a music streaming service (Spotify-like)
5. Design database for an online learning platform

### **Performance & Optimization**
1. How would you optimize a slow-running query?
2. Explain different types of database indexes and when to use each
3. What's the difference between clustered and non-clustered indexes?
4. How do you handle database partitioning?
5. Explain query execution plans and how to read them

### **Conceptual Questions**
1. Explain ACID properties with examples
2. What's the difference between OLTP and OLAP?
3. Compare star schema vs snowflake schema
4. When would you use NoSQL over SQL databases?
5. Explain CAP theorem and its implications
6. What's database sharding and when is it needed?
7. Explain different isolation levels in databases
8. How do you handle database migrations in production?

### **Scenario-Based Questions**
1. **Data Warehouse Design**: "Design a data warehouse for retail analytics"
2. **Scalability**: "How would you scale a database for 1M concurrent users?"
3. **Data Migration**: "Plan migration from MySQL to PostgreSQL with zero downtime"
4. **Performance Issue**: "A query that used to run in 2 seconds now takes 2 minutes. How do you troubleshoot?"
5. **Data Consistency**: "Ensure data consistency across multiple microservices"

## ✅ Daily Checklist

### Day 15
- [ ] Review SQL fundamentals (2 hours)
- [ ] Complete 3 JOIN problems
- [ ] Read: Advanced SQL patterns
- [ ] Practice: Subqueries and CTEs

### Day 16
- [ ] Advanced SQL queries (2 hours)
- [ ] Complete 5 aggregation problems
- [ ] Read: Window functions basics
- [ ] Practice: GROUP BY variations

### Day 17
- [ ] Window functions (2 hours)
- [ ] Complete 4 window function problems
- [ ] Read: RANK, ROW_NUMBER, LAG/LEAD
- [ ] Practice: Running totals

### Day 18
- [ ] Advanced analytics (2 hours)
- [ ] Complete 6 advanced problems
- [ ] Read: Recursive queries, pivoting
- [ ] Practice: Complex transformations

### Day 19
- [ ] Database design basics (2 hours)
- [ ] Complete 2 design problems
- [ ] Read: Normalization rules
- [ ] Practice: ER diagrams

### Day 20
- [ ] Schema design patterns (2 hours)
- [ ] Complete 2 schema problems
- [ ] Read: Star vs snowflake schema
- [ ] Practice: Dimensional modeling

### Day 21 (Weekend)
- [ ] Design practice (4 hours)
- [ ] Complete 2 complex designs
- [ ] Read: Data warehouse concepts
- [ ] Practice: Real-world scenarios

### Day 22
- [ ] Query optimization (2 hours)
- [ ] Complete 3 optimization problems
- [ ] Read: Execution plans
- [ ] Practice: Index strategies

### Day 23
- [ ] Performance tuning (2 hours)
- [ ] Complete 3 tuning problems
- [ ] Read: Partitioning strategies
- [ ] Practice: Query analysis

### Day 24
- [ ] Advanced optimization (2 hours)
- [ ] Complete 2 complex problems
- [ ] Read: Database internals
- [ ] Practice: Performance testing

### Day 25
- [ ] NoSQL concepts (2 hours)
- [ ] Complete 2 NoSQL problems
- [ ] Read: MongoDB, Cassandra
- [ ] Practice: Document modeling

### Day 26
- [ ] Modern databases (2 hours)
- [ ] Complete 2 modern DB problems
- [ ] Read: CAP theorem, ACID vs BASE
- [ ] Practice: Consistency models

### Day 27
- [ ] Practice session (2 hours)
- [ ] Complete 5 mixed problems
- [ ] Review: All SQL concepts
- [ ] Prepare: Mock interview

### Day 28 (Weekend)
- [ ] Mock interview (2 hours)
- [ ] Review session (2 hours)
- [ ] Complete: SQL assessment
- [ ] Plan: Next week's AWS topics

## 📊 Common SQL Patterns

### Window Functions
```sql
-- Running totals
SUM(amount) OVER (ORDER BY date)

-- Moving averages
AVG(price) OVER (ORDER BY date ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)

-- Ranking
ROW_NUMBER() OVER (PARTITION BY category ORDER BY sales DESC)

-- Previous/Next values
LAG(price, 1) OVER (ORDER BY date)
LEAD(price, 1) OVER (ORDER BY date)
```

### Performance Tips
1. **Use indexes** on frequently queried columns
2. **Avoid SELECT \*** in production queries
3. **Use LIMIT** for large result sets
4. **Optimize JOIN order** in complex queries
5. **Use EXISTS** instead of IN for subqueries

## 🎯 Week 3-4 Success Metrics
- [ ] Completed 50+ SQL problems
- [ ] Mastered window functions and CTEs
- [ ] Designed 3+ database schemas
- [ ] Understood optimization techniques
- [ ] Ready for database design interviews

---
**Next**: Week 5-6 AWS & Cloud Services
