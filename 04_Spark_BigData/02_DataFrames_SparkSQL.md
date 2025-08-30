# DataFrames & Spark SQL (Days 45-46)

## 🎯 Learning Objectives
- Master DataFrame API and operations
- Learn Spark SQL syntax and optimization
- Understand Catalyst optimizer and code generation
- Practice window functions and complex queries
- Compare DataFrames vs RDDs performance

## 📊 Introduction to DataFrames

### What are DataFrames?

```python
"""
DataFrames are:
1. Structured data abstraction built on RDDs
2. Organized into named columns (like SQL tables)
3. Optimized through Catalyst optimizer
4. Support both Python/Scala API and SQL
5. Provide schema validation and type safety
"""

from pyspark.sql import SparkSession
from pyspark.sql.types import *
from pyspark.sql.functions import *

# Initialize Spark Session
spark = SparkSession.builder \
    .appName("DataFrames_Fundamentals") \
    .config("spark.sql.adaptive.enabled", "true") \
    .config("spark.sql.adaptive.coalescePartitions.enabled", "true") \
    .getOrCreate()
```

### Creating DataFrames

```python
def create_dataframes_examples(spark):
    """Different ways to create DataFrames"""
    
    # 1. From Python collections
    data = [("Alice", 25, "Engineer"), ("Bob", 30, "Manager"), ("Charlie", 35, "Director")]
    columns = ["name", "age", "job"]
    df_from_list = spark.createDataFrame(data, columns)
    
    # 2. With explicit schema
    schema = StructType([
        StructField("name", StringType(), True),
        StructField("age", IntegerType(), True),
        StructField("job", StringType(), True)
    ])
    df_with_schema = spark.createDataFrame(data, schema)
    
    # 3. From file sources
    df_csv = spark.read.option("header", "true").csv("/path/to/file.csv")
    df_json = spark.read.json("/path/to/file.json")
    df_parquet = spark.read.parquet("/path/to/file.parquet")
    
    # 4. From RDD
    rdd = spark.sparkContext.parallelize(data)
    df_from_rdd = rdd.toDF(columns)
    
    # 5. From SQL query
    df_from_list.createOrReplaceTempView("employees")
    df_from_sql = spark.sql("SELECT * FROM employees WHERE age > 25")
    
    return {
        'from_list': df_from_list,
        'with_schema': df_with_schema,
        'from_sql': df_from_sql
    }
```

### DataFrame Schema Operations

```python
def schema_operations(spark):
    """Working with DataFrame schemas"""
    
    # Sample data with complex types
    complex_data = [
        ("John", 25, {"street": "123 Main St", "city": "NYC"}, ["Python", "Spark"]),
        ("Jane", 30, {"street": "456 Oak Ave", "city": "SF"}, ["Java", "SQL", "Scala"])
    ]
    
    # Define complex schema
    address_schema = StructType([
        StructField("street", StringType(), True),
        StructField("city", StringType(), True)
    ])
    
    schema = StructType([
        StructField("name", StringType(), True),
        StructField("age", IntegerType(), True),
        StructField("address", address_schema, True),
        StructField("skills", ArrayType(StringType()), True)
    ])
    
    df = spark.createDataFrame(complex_data, schema)
    
    # Schema operations
    print("Schema:")
    df.printSchema()
    
    print("\nColumn names:", df.columns)
    print("Data types:", df.dtypes)
    
    # Access nested fields
    df_with_city = df.select("name", "age", col("address.city").alias("city"))
    
    # Work with arrays
    df_with_skills = df.select("name", explode(col("skills")).alias("skill"))
    
    return df, df_with_city, df_with_skills
```

## 🔧 DataFrame Operations

### Basic Operations

```python
def basic_dataframe_operations(spark):
    """Essential DataFrame operations"""
    
    # Sample sales data
    sales_data = [
        ("2024-01-01", "Electronics", "Laptop", 1200, 2, "Store1"),
        ("2024-01-01", "Electronics", "Phone", 800, 3, "Store1"),
        ("2024-01-02", "Clothing", "Shirt", 50, 10, "Store2"),
        ("2024-01-02", "Electronics", "Tablet", 400, 1, "Store1"),
        ("2024-01-03", "Clothing", "Jeans", 80, 5, "Store2"),
        ("2024-01-03", "Books", "Novel", 20, 8, "Store3")
    ]
    
    columns = ["date", "category", "product", "price", "quantity", "store"]
    df = spark.createDataFrame(sales_data, columns)
    
    # Selection operations
    df_select = df.select("product", "price", "quantity")
    df_select_expr = df.selectExpr("product", "price * quantity as total")
    
    # Filtering
    df_expensive = df.filter(col("price") > 100)
    df_electronics = df.where(col("category") == "Electronics")
    
    # Adding columns
    df_with_total = df.withColumn("total_amount", col("price") * col("quantity"))
    df_with_date = df.withColumn("date_parsed", to_date(col("date"), "yyyy-MM-dd"))
    
    # Renaming columns
    df_renamed = df.withColumnRenamed("price", "unit_price")
    
    # Dropping columns
    df_dropped = df.drop("store")
    
    # Sorting
    df_sorted = df.orderBy(desc("price"), asc("quantity"))
    
    # Distinct values
    df_distinct_categories = df.select("category").distinct()
    
    return {
        'original': df,
        'with_total': df_with_total,
        'filtered': df_expensive,
        'sorted': df_sorted,
        'distinct_categories': df_distinct_categories
    }
```

### Aggregations and GroupBy

```python
def aggregation_operations(spark):
    """Advanced aggregation operations"""
    
    # Sample employee data
    employee_data = [
        ("Alice", "Engineering", 75000, "2020-01-15", "Senior"),
        ("Bob", "Engineering", 65000, "2021-03-20", "Junior"),
        ("Charlie", "Marketing", 55000, "2019-06-10", "Senior"),
        ("Diana", "Engineering", 80000, "2018-09-05", "Lead"),
        ("Eve", "Marketing", 60000, "2022-01-30", "Junior"),
        ("Frank", "Sales", 70000, "2020-11-15", "Senior")
    ]
    
    columns = ["name", "department", "salary", "hire_date", "level"]
    df = spark.createDataFrame(employee_data, columns)
    
    # Convert date column
    df = df.withColumn("hire_date", to_date(col("hire_date"), "yyyy-MM-dd"))
    
    # Basic aggregations
    total_employees = df.count()
    avg_salary = df.agg(avg("salary").alias("average_salary")).collect()[0][0]
    
    # Group by operations
    dept_stats = (df
                  .groupBy("department")
                  .agg(
                      count("*").alias("employee_count"),
                      avg("salary").alias("avg_salary"),
                      min("salary").alias("min_salary"),
                      max("salary").alias("max_salary"),
                      sum("salary").alias("total_salary")
                  )
                  .orderBy(desc("avg_salary")))
    
    # Multiple grouping columns
    dept_level_stats = (df
                        .groupBy("department", "level")
                        .agg(
                            count("*").alias("count"),
                            avg("salary").alias("avg_salary")
                        )
                        .orderBy("department", "level"))
    
    # Pivot operations
    pivot_stats = (df
                   .groupBy("department")
                   .pivot("level")
                   .agg(avg("salary"))
                   .fillna(0))
    
    # Custom aggregations
    from pyspark.sql.functions import collect_list, collect_set
    
    dept_employees = (df
                      .groupBy("department")
                      .agg(
                          collect_list("name").alias("employees"),
                          collect_set("level").alias("levels")
                      ))
    
    return {
        'dept_stats': dept_stats,
        'dept_level_stats': dept_level_stats,
        'pivot_stats': pivot_stats,
        'dept_employees': dept_employees
    }
```

### Window Functions

```python
def window_functions_examples(spark):
    """Advanced window function operations"""
    
    from pyspark.sql.window import Window
    
    # Sample data
    sales_data = [
        ("2024-01-01", "A", 100), ("2024-01-01", "B", 150), ("2024-01-01", "C", 120),
        ("2024-01-02", "A", 110), ("2024-01-02", "B", 140), ("2024-01-02", "C", 130),
        ("2024-01-03", "A", 105), ("2024-01-03", "B", 160), ("2024-01-03", "C", 125),
        ("2024-01-04", "A", 115), ("2024-01-04", "B", 155), ("2024-01-04", "C", 135)
    ]
    
    df = spark.createDataFrame(sales_data, ["date", "product", "sales"])
    df = df.withColumn("date", to_date(col("date"), "yyyy-MM-dd"))
    
    # Window specifications
    product_window = Window.partitionBy("product").orderBy("date")
    date_window = Window.orderBy("date")
    product_date_window = Window.partitionBy("product").orderBy("date").rowsBetween(-1, 1)
    
    # Ranking functions
    df_with_ranks = (df
                     .withColumn("row_number", row_number().over(product_window))
                     .withColumn("rank", rank().over(product_window))
                     .withColumn("dense_rank", dense_rank().over(product_window)))
    
    # Lag and Lead functions
    df_with_lag_lead = (df
                        .withColumn("prev_sales", lag("sales", 1).over(product_window))
                        .withColumn("next_sales", lead("sales", 1).over(product_window))
                        .withColumn("sales_change", 
                                   col("sales") - lag("sales", 1).over(product_window)))
    
    # Cumulative and moving aggregations
    df_with_cumulative = (df
                          .withColumn("cumulative_sales", 
                                     sum("sales").over(product_window))
                          .withColumn("moving_avg_3days", 
                                     avg("sales").over(product_date_window))
                          .withColumn("running_total", 
                                     sum("sales").over(date_window)))
    
    # Percentiles and quantiles
    df_with_percentiles = (df
                           .withColumn("sales_percentile", 
                                      percent_rank().over(product_window))
                           .withColumn("sales_ntile", 
                                      ntile(4).over(product_window)))
    
    # First and last values
    df_with_first_last = (df
                          .withColumn("first_sale", 
                                     first("sales").over(product_window))
                          .withColumn("last_sale", 
                                     last("sales").over(product_window)))
    
    return {
        'with_ranks': df_with_ranks,
        'with_lag_lead': df_with_lag_lead,
        'with_cumulative': df_with_cumulative,
        'with_percentiles': df_with_percentiles,
        'with_first_last': df_with_first_last
    }
```

## 📝 Spark SQL

### SQL Interface

```python
def spark_sql_examples(spark):
    """Using Spark SQL for data analysis"""
    
    # Create sample data
    employees = [
        (1, "Alice", "Engineering", 75000, "2020-01-15"),
        (2, "Bob", "Engineering", 65000, "2021-03-20"),
        (3, "Charlie", "Marketing", 55000, "2019-06-10"),
        (4, "Diana", "Engineering", 80000, "2018-09-05"),
        (5, "Eve", "Marketing", 60000, "2022-01-30")
    ]
    
    projects = [
        (1, "Project A", 1), (2, "Project B", 1), (3, "Project C", 2),
        (4, "Project D", 3), (5, "Project E", 4), (6, "Project F", 4)
    ]
    
    # Create DataFrames
    emp_df = spark.createDataFrame(employees, ["id", "name", "department", "salary", "hire_date"])
    proj_df = spark.createDataFrame(projects, ["proj_id", "proj_name", "emp_id"])
    
    # Register as temporary views
    emp_df.createOrReplaceTempView("employees")
    proj_df.createOrReplaceTempView("projects")
    
    # Basic SQL queries
    basic_query = spark.sql("""
        SELECT name, department, salary
        FROM employees
        WHERE salary > 60000
        ORDER BY salary DESC
    """)
    
    # Aggregation queries
    dept_summary = spark.sql("""
        SELECT 
            department,
            COUNT(*) as employee_count,
            AVG(salary) as avg_salary,
            MIN(salary) as min_salary,
            MAX(salary) as max_salary
        FROM employees
        GROUP BY department
        ORDER BY avg_salary DESC
    """)
    
    # Join queries
    emp_projects = spark.sql("""
        SELECT 
            e.name,
            e.department,
            p.proj_name,
            COUNT(p.proj_id) OVER (PARTITION BY e.id) as total_projects
        FROM employees e
        LEFT JOIN projects p ON e.id = p.emp_id
        ORDER BY e.name, p.proj_name
    """)
    
    # Window functions in SQL
    salary_analysis = spark.sql("""
        SELECT 
            name,
            department,
            salary,
            ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) as dept_rank,
            salary - LAG(salary) OVER (PARTITION BY department ORDER BY salary) as salary_diff,
            PERCENT_RANK() OVER (ORDER BY salary) as salary_percentile
        FROM employees
    """)
    
    # Common Table Expressions (CTEs)
    cte_query = spark.sql("""
        WITH dept_stats AS (
            SELECT 
                department,
                AVG(salary) as avg_dept_salary
            FROM employees
            GROUP BY department
        ),
        employee_analysis AS (
            SELECT 
                e.*,
                ds.avg_dept_salary,
                e.salary - ds.avg_dept_salary as salary_vs_dept_avg
            FROM employees e
            JOIN dept_stats ds ON e.department = ds.department
        )
        SELECT * FROM employee_analysis
        WHERE salary_vs_dept_avg > 0
    """)
    
    return {
        'basic_query': basic_query,
        'dept_summary': dept_summary,
        'emp_projects': emp_projects,
        'salary_analysis': salary_analysis,
        'cte_query': cte_query
    }
```

### Advanced SQL Features

```python
def advanced_sql_features(spark):
    """Advanced Spark SQL features"""
    
    # Sample time-series data
    time_series_data = []
    from datetime import datetime, timedelta
    
    base_date = datetime(2024, 1, 1)
    for i in range(30):
        date = base_date + timedelta(days=i)
        time_series_data.extend([
            (date.strftime("%Y-%m-%d"), "ProductA", 100 + i * 2),
            (date.strftime("%Y-%m-%d"), "ProductB", 150 + i * 3),
            (date.strftime("%Y-%m-%d"), "ProductC", 80 + i * 1.5)
        ])
    
    ts_df = spark.createDataFrame(time_series_data, ["date", "product", "sales"])
    ts_df.createOrReplaceTempView("time_series")
    
    # Date/Time functions
    date_analysis = spark.sql("""
        SELECT 
            date,
            product,
            sales,
            YEAR(date) as year,
            MONTH(date) as month,
            DAYOFWEEK(date) as day_of_week,
            DATE_FORMAT(date, 'EEEE') as day_name,
            WEEKOFYEAR(date) as week_number
        FROM time_series
        WHERE product = 'ProductA'
        ORDER BY date
    """)
    
    # Array and Map functions
    array_data = [
        ("John", ["Python", "Spark", "SQL"]),
        ("Jane", ["Java", "Scala", "Spark"]),
        ("Bob", ["Python", "Java"])
    ]
    
    array_df = spark.createDataFrame(array_data, ["name", "skills"])
    array_df.createOrReplaceTempView("employees_skills")
    
    array_operations = spark.sql("""
        SELECT 
            name,
            skills,
            SIZE(skills) as skill_count,
            ARRAY_CONTAINS(skills, 'Python') as knows_python,
            EXPLODE(skills) as individual_skill
        FROM employees_skills
    """)
    
    # JSON functions
    json_data = [
        ('{"name": "John", "age": 30, "skills": ["Python", "Spark"]}',),
        ('{"name": "Jane", "age": 25, "skills": ["Java", "SQL"]}',)
    ]
    
    json_df = spark.createDataFrame(json_data, ["json_str"])
    json_df.createOrReplaceTempView("json_data")
    
    json_operations = spark.sql("""
        SELECT 
            json_str,
            GET_JSON_OBJECT(json_str, '$.name') as name,
            GET_JSON_OBJECT(json_str, '$.age') as age,
            JSON_TUPLE(json_str, 'name', 'age') as (name2, age2)
        FROM json_data
    """)
    
    return {
        'date_analysis': date_analysis,
        'array_operations': array_operations,
        'json_operations': json_operations
    }
```

## ⚡ Catalyst Optimizer

### Understanding Catalyst

```python
def catalyst_optimizer_examples(spark):
    """Understanding Catalyst optimizer behavior"""
    
    # Sample data
    large_df = spark.range(1000000).toDF("id")
    small_df = spark.range(100).toDF("lookup_id")
    
    # Predicate pushdown example
    def predicate_pushdown():
        # Catalyst automatically pushes filters down
        df = spark.read.parquet("/path/to/large/dataset")
        
        # This filter will be pushed to the data source
        filtered_df = df.filter(col("year") == 2024).filter(col("month") == 12)
        
        # Equivalent to reading only relevant partitions
        return filtered_df
    
    # Projection pushdown
    def projection_pushdown():
        df = spark.read.parquet("/path/to/wide/dataset")
        
        # Only necessary columns are read from storage
        selected_df = df.select("id", "name", "total")
        
        return selected_df
    
    # Join optimization
    def join_optimization():
        # Catalyst chooses optimal join strategy
        
        # Broadcast join for small table
        broadcast_join = large_df.join(broadcast(small_df), 
                                     large_df.id == small_df.lookup_id)
        
        # Sort-merge join for large tables
        large_df1 = spark.range(1000000).toDF("id")
        large_df2 = spark.range(1000000).toDF("id")
        sort_merge_join = large_df1.join(large_df2, "id")
        
        return broadcast_join, sort_merge_join
    
    # Code generation
    def code_generation_example():
        # Catalyst generates efficient Java bytecode
        
        # This complex expression will be code-generated
        complex_expr = (large_df
                       .withColumn("computed", 
                                  when(col("id") % 2 == 0, col("id") * 2)
                                  .when(col("id") % 3 == 0, col("id") * 3)
                                  .otherwise(col("id")))
                       .filter(col("computed") > 1000))
        
        return complex_expr
    
    # View execution plans
    def view_execution_plans():
        df = large_df.filter(col("id") > 500000).groupBy("id").count()
        
        # Logical plan
        print("=== Logical Plan ===")
        df.explain(mode="simple")
        
        # Physical plan with cost
        print("\n=== Physical Plan ===")
        df.explain(mode="cost")
        
        # Formatted plans
        print("\n=== Formatted Plan ===")
        df.explain(mode="formatted")
        
        return df
    
    return {
        'predicate_pushdown': predicate_pushdown,
        'projection_pushdown': projection_pushdown,
        'join_optimization': join_optimization,
        'code_generation': code_generation_example,
        'execution_plans': view_execution_plans
    }
```

## 💻 Practice Problems

### Problem 1: Sales Analysis with DataFrames

```python
def sales_analysis_practice(spark):
    """Comprehensive sales data analysis"""
    
    # Sample sales data
    sales_data = [
        ("2024-01-01", "Electronics", "Laptop", "Dell", 1200, 2, "John", "Premium"),
        ("2024-01-01", "Electronics", "Phone", "Apple", 800, 3, "Jane", "Standard"),
        ("2024-01-02", "Clothing", "Shirt", "Nike", 50, 10, "Bob", "Basic"),
        ("2024-01-02", "Electronics", "Tablet", "Samsung", 400, 1, "Alice", "Premium"),
        ("2024-01-03", "Clothing", "Jeans", "Levi", 80, 5, "Charlie", "Standard"),
        ("2024-01-03", "Books", "Novel", "Random", 20, 8, "Diana", "Basic"),
        ("2024-01-04", "Electronics", "Laptop", "HP", 1100, 1, "Eve", "Premium"),
        ("2024-01-04", "Clothing", "Jacket", "Adidas", 120, 3, "Frank", "Standard")
    ]
    
    columns = ["date", "category", "product", "brand", "price", "quantity", "customer", "tier"]
    df = spark.createDataFrame(sales_data, columns)
    
    # Convert date column
    df = df.withColumn("date", to_date(col("date"), "yyyy-MM-dd"))
    df = df.withColumn("total_amount", col("price") * col("quantity"))
    
    # Analysis 1: Daily sales summary
    daily_summary = (df
                     .groupBy("date")
                     .agg(
                         sum("total_amount").alias("daily_revenue"),
                         count("*").alias("transactions"),
                         countDistinct("customer").alias("unique_customers"),
                         avg("total_amount").alias("avg_transaction")
                     )
                     .orderBy("date"))
    
    # Analysis 2: Category performance
    category_performance = (df
                           .groupBy("category")
                           .agg(
                               sum("total_amount").alias("total_revenue"),
                               avg("price").alias("avg_price"),
                               sum("quantity").alias("total_units"),
                               countDistinct("brand").alias("brand_count")
                           )
                           .withColumn("revenue_per_unit", 
                                      col("total_revenue") / col("total_units"))
                           .orderBy(desc("total_revenue")))
    
    # Analysis 3: Customer tier analysis
    tier_analysis = (df
                     .groupBy("tier")
                     .agg(
                         sum("total_amount").alias("tier_revenue"),
                         avg("total_amount").alias("avg_purchase"),
                         count("*").alias("purchase_count")
                     )
                     .withColumn("revenue_per_purchase", 
                                col("tier_revenue") / col("purchase_count")))
    
    # Analysis 4: Product trends with window functions
    from pyspark.sql.window import Window
    
    product_window = Window.partitionBy("product").orderBy("date")
    
    product_trends = (df
                      .withColumn("prev_day_sales", 
                                 lag("total_amount").over(product_window))
                      .withColumn("sales_growth", 
                                 when(col("prev_day_sales").isNotNull(),
                                      ((col("total_amount") - col("prev_day_sales")) 
                                       / col("prev_day_sales") * 100))
                                 .otherwise(0))
                      .withColumn("cumulative_sales", 
                                 sum("total_amount").over(product_window))
                      .withColumn("product_rank", 
                                 rank().over(Window.orderBy(desc("total_amount")))))
    
    return {
        'daily_summary': daily_summary,
        'category_performance': category_performance,
        'tier_analysis': tier_analysis,
        'product_trends': product_trends
    }
```

### Problem 2: Complex Joins and Aggregations

```python
def complex_joins_practice(spark):
    """Practice complex join scenarios"""
    
    # Sample data for e-commerce scenario
    customers = [
        (1, "John", "Premium", "2023-01-15", "New York"),
        (2, "Jane", "Standard", "2023-03-20", "Los Angeles"),
        (3, "Bob", "Basic", "2023-06-10", "Chicago"),
        (4, "Alice", "Premium", "2023-08-05", "Houston"),
        (5, "Charlie", "Standard", "2023-10-12", "Phoenix")
    ]
    
    orders = [
        (101, 1, "2024-01-01", 1200, "Completed"),
        (102, 2, "2024-01-02", 800, "Completed"),
        (103, 1, "2024-01-03", 400, "Pending"),
        (104, 3, "2024-01-04", 600, "Completed"),
        (105, 4, "2024-01-05", 1500, "Completed"),
        (106, 2, "2024-01-06", 300, "Cancelled")
    ]
    
    order_items = [
        (101, "P001", 2, 600), (101, "P002", 1, 600),
        (102, "P002", 1, 800), (103, "P003", 2, 200),
        (104, "P001", 1, 600), (105, "P004", 1, 1500),
        (106, "P003", 3, 100)
    ]
    
    products = [
        ("P001", "Laptop", "Electronics", 600),
        ("P002", "Phone", "Electronics", 800),
        ("P003", "Shirt", "Clothing", 100),
        ("P004", "Tablet", "Electronics", 1500)
    ]
    
    # Create DataFrames
    customers_df = spark.createDataFrame(customers, 
                                       ["customer_id", "name", "tier", "join_date", "city"])
    orders_df = spark.createDataFrame(orders, 
                                    ["order_id", "customer_id", "order_date", "amount", "status"])
    order_items_df = spark.createDataFrame(order_items, 
                                         ["order_id", "product_id", "quantity", "price"])
    products_df = spark.createDataFrame(products, 
                                      ["product_id", "product_name", "category", "unit_price"])
    
    # Convert date columns
    customers_df = customers_df.withColumn("join_date", to_date(col("join_date"), "yyyy-MM-dd"))
    orders_df = orders_df.withColumn("order_date", to_date(col("order_date"), "yyyy-MM-dd"))
    
    # Complex join 1: Customer order summary
    customer_summary = (customers_df
                       .join(orders_df.filter(col("status") == "Completed"), "customer_id", "left")
                       .groupBy("customer_id", "name", "tier", "city")
                       .agg(
                           count("order_id").alias("total_orders"),
                           coalesce(sum("amount"), lit(0)).alias("total_spent"),
                           coalesce(avg("amount"), lit(0)).alias("avg_order_value"),
                           coalesce(max("order_date"), lit(None)).alias("last_order_date")
                       )
                       .withColumn("customer_value_segment",
                                  when(col("total_spent") > 1000, "High Value")
                                  .when(col("total_spent") > 500, "Medium Value")
                                  .otherwise("Low Value")))
    
    # Complex join 2: Product performance analysis
    product_performance = (order_items_df
                          .join(orders_df.filter(col("status") == "Completed"), "order_id")
                          .join(products_df, "product_id")
                          .join(customers_df, "customer_id")
                          .groupBy("product_id", "product_name", "category")
                          .agg(
                              sum("quantity").alias("total_quantity_sold"),
                              sum(col("quantity") * col("price")).alias("total_revenue"),
                              countDistinct("customer_id").alias("unique_customers"),
                              count("order_id").alias("order_frequency")
                          )
                          .withColumn("revenue_per_customer",
                                     col("total_revenue") / col("unique_customers"))
                          .orderBy(desc("total_revenue")))
    
    # Complex join 3: Monthly cohort analysis
    monthly_cohorts = (customers_df
                      .withColumn("join_month", date_format(col("join_date"), "yyyy-MM"))
                      .join(orders_df.filter(col("status") == "Completed"), "customer_id")
                      .withColumn("order_month", date_format(col("order_date"), "yyyy-MM"))
                      .groupBy("join_month", "order_month")
                      .agg(
                          countDistinct("customer_id").alias("active_customers"),
                          sum("amount").alias("cohort_revenue")
                      )
                      .orderBy("join_month", "order_month"))
    
    return {
        'customer_summary': customer_summary,
        'product_performance': product_performance,
        'monthly_cohorts': monthly_cohorts
    }
```

### Problem 3: Real-time Dashboard Queries

```python
def dashboard_queries(spark):
    """SQL queries for real-time dashboard"""
    
    # Sample real-time data
    user_sessions = [
        ("2024-01-01 10:00:00", "user1", "login", "mobile", "USA"),
        ("2024-01-01 10:05:00", "user1", "view_product", "mobile", "USA"),
        ("2024-01-01 10:10:00", "user1", "add_to_cart", "mobile", "USA"),
        ("2024-01-01 10:15:00", "user2", "login", "desktop", "UK"),
        ("2024-01-01 10:20:00", "user2", "view_product", "desktop", "UK"),
        ("2024-01-01 10:25:00", "user1", "purchase", "mobile", "USA"),
        ("2024-01-01 10:30:00", "user3", "login", "tablet", "Canada")
    ]
    
    df = spark.createDataFrame(user_sessions, 
                              ["timestamp", "user_id", "event", "device", "country"])
    df = df.withColumn("timestamp", to_timestamp(col("timestamp"), "yyyy-MM-dd HH:mm:ss"))
    df.createOrReplaceTempView("user_events")
    
    # Query 1: Real-time KPIs
    real_time_kpis = spark.sql("""
        SELECT 
            COUNT(DISTINCT user_id) as active_users,
            COUNT(*) as total_events,
            COUNT(DISTINCT CASE WHEN event = 'login' THEN user_id END) as logins,
            COUNT(CASE WHEN event = 'purchase' THEN 1 END) as purchases,
            ROUND(COUNT(CASE WHEN event = 'purchase' THEN 1 END) * 100.0 / 
                  COUNT(DISTINCT CASE WHEN event = 'login' THEN user_id END), 2) as conversion_rate
        FROM user_events
        WHERE timestamp >= CURRENT_TIMESTAMP - INTERVAL 1 HOUR
    """)
    
    # Query 2: User funnel analysis
    user_funnel = spark.sql("""
        WITH user_actions AS (
            SELECT 
                user_id,
                MAX(CASE WHEN event = 'login' THEN 1 ELSE 0 END) as logged_in,
                MAX(CASE WHEN event = 'view_product' THEN 1 ELSE 0 END) as viewed_product,
                MAX(CASE WHEN event = 'add_to_cart' THEN 1 ELSE 0 END) as added_to_cart,
                MAX(CASE WHEN event = 'purchase' THEN 1 ELSE 0 END) as purchased
            FROM user_events
            GROUP BY user_id
        )
        SELECT 
            SUM(logged_in) as users_logged_in,
            SUM(viewed_product) as users_viewed_product,
            SUM(added_to_cart) as users_added_to_cart,
            SUM(purchased) as users_purchased,
            ROUND(SUM(viewed_product) * 100.0 / SUM(logged_in), 2) as login_to_view_rate,
            ROUND(SUM(added_to_cart) * 100.0 / SUM(viewed_product), 2) as view_to_cart_rate,
            ROUND(SUM(purchased) * 100.0 / SUM(added_to_cart), 2) as cart_to_purchase_rate
        FROM user_actions
    """)
    
    # Query 3: Geographic and device breakdown
    geographic_breakdown = spark.sql("""
        SELECT 
            country,
            device,
            COUNT(DISTINCT user_id) as unique_users,
            COUNT(*) as total_events,
            COUNT(CASE WHEN event = 'purchase' THEN 1 END) as purchases,
            ROUND(AVG(CASE WHEN event = 'purchase' THEN 1.0 ELSE 0.0 END) * 100, 2) as purchase_rate
        FROM user_events
        GROUP BY country, device
        ORDER BY unique_users DESC
    """)
    
    # Query 4: Time-based activity patterns
    hourly_patterns = spark.sql("""
        SELECT 
            HOUR(timestamp) as hour,
            COUNT(DISTINCT user_id) as active_users,
            COUNT(*) as total_events,
            AVG(COUNT(*)) OVER (ORDER BY HOUR(timestamp) 
                               ROWS BETWEEN 2 PRECEDING AND 2 FOLLOWING) as moving_avg_events
        FROM user_events
        GROUP BY HOUR(timestamp)
        ORDER BY hour
    """)
    
    return {
        'real_time_kpis': real_time_kpis,
        'user_funnel': user_funnel,
        'geographic_breakdown': geographic_breakdown,
        'hourly_patterns': hourly_patterns
    }
```

## 🎯 Interview Questions

### DataFrame vs RDD Questions

**Q1: When would you choose DataFrames over RDDs?**

**Answer:**
```python
def dataframe_vs_rdd_comparison():
    """
    Choose DataFrames when:
    1. Working with structured/semi-structured data
    2. Need SQL-like operations
    3. Want automatic optimization (Catalyst)
    4. Need better performance for complex queries
    5. Working with non-JVM languages (Python, R)
    
    Choose RDDs when:
    1. Working with unstructured data
    2. Need low-level transformations
    3. Manipulating data at partition level
    4. Working with complex data types not supported by DataFrames
    5. Need precise control over data distribution
    """
    
    # Example: Complex unstructured data processing (RDD better)
    def complex_text_processing(sc):
        text_rdd = sc.textFile("/path/to/unstructured/text")
        processed = (text_rdd
                    .map(lambda line: complex_nlp_processing(line))
                    .filter(lambda result: result.confidence > 0.8)
                    .mapPartitions(lambda partition: custom_aggregation(partition)))
        return processed
    
    # Example: Structured analytics (DataFrame better)
    def structured_analytics(spark):
        df = spark.read.parquet("/path/to/structured/data")
        result = (df
                 .filter(col("amount") > 1000)
                 .groupBy("category")
                 .agg(avg("amount"), count("*"))
                 .orderBy(desc("avg(amount)")))
        return result
```

**Q2: Explain how Catalyst optimizer improves DataFrame performance.**

**Answer:**
```python
def catalyst_optimization_explanation():
    """
    Catalyst Optimizer phases:
    
    1. Logical Plan Creation:
       - Parse SQL/DataFrame API to logical plan
       - Apply rule-based optimizations
    
    2. Physical Plan Generation:
       - Convert logical plan to physical plan
       - Choose join algorithms, scan methods
    
    3. Code Generation:
       - Generate efficient Java bytecode
       - Eliminate virtual function calls
    
    4. Runtime Optimizations:
       - Adaptive query execution
       - Dynamic partition pruning
    """
    
    # Example showing optimization
    def show_optimization_example(spark):
        # Create large DataFrame
        large_df = spark.range(10000000).toDF("id")
        
        # Complex query that benefits from optimization
        result = (large_df
                 .filter(col("id") > 1000000)  # Pushed down to scan
                 .filter(col("id") < 5000000)  # Combined with above
                 .select(col("id") * 2)        # Projected early
                 .groupBy((col("id") / 1000).cast("int"))
                 .count())
        
        # View the optimized plan
        result.explain(True)  # Shows all optimization phases
        
        return result
```

**Q3: How do window functions work in Spark SQL?**

**Answer:**
```python
def window_functions_explanation():
    """
    Window Functions in Spark:
    
    1. Partition: Divide data into groups
    2. Order: Sort within each partition
    3. Frame: Define calculation window
    4. Function: Apply aggregate/ranking function
    """
    
    # Example implementation
    def window_example(spark):
        from pyspark.sql.window import Window
        
        # Sample sales data
        sales = spark.createDataFrame([
            ("2024-01-01", "A", 100),
            ("2024-01-02", "A", 150),
            ("2024-01-01", "B", 200),
            ("2024-01-02", "B", 180)
        ], ["date", "product", "sales"])
        
        # Define window specifications
        product_window = Window.partitionBy("product").orderBy("date")
        
        # Apply various window functions
        result = (sales
                 .withColumn("running_total", 
                            sum("sales").over(product_window))
                 .withColumn("previous_sales", 
                            lag("sales", 1).over(product_window))
                 .withColumn("sales_rank", 
                            rank().over(product_window.orderBy(desc("sales"))))
                 .withColumn("moving_avg", 
                            avg("sales").over(product_window.rowsBetween(-1, 1))))
        
        return result
```

### Performance and Optimization

**Q4: How would you optimize a slow DataFrame query?**

**Answer:**
```python
def query_optimization_strategies():
    """
    Query Optimization Strategies:
    
    1. Analyze execution plan
    2. Check data skew
    3. Optimize joins
    4. Use appropriate file formats
    5. Partition data correctly
    6. Cache intermediate results
    7. Use broadcast for small tables
    """
    
    def optimization_example(spark):
        # Before optimization
        def slow_query():
            large_df = spark.read.parquet("/path/to/large/data")
            small_df = spark.read.parquet("/path/to/small/data")
            
            # Problematic join
            result = large_df.join(small_df, "key")
            return result
        
        # After optimization
        def optimized_query():
            large_df = (spark.read.parquet("/path/to/large/data")
                       .filter(col("year") == 2024)  # Early filtering
                       .select("key", "value1", "value2"))  # Projection pushdown
            
            small_df = spark.read.parquet("/path/to/small/data")
            
            # Broadcast join for small table
            result = large_df.join(broadcast(small_df), "key")
            
            # Cache if used multiple times
            result.cache()
            
            return result
        
        return slow_query, optimized_query
```

## ✅ Daily Practice Checklist

### Day 45
- [ ] Study DataFrame fundamentals and schema operations
- [ ] Practice basic DataFrame transformations
- [ ] Learn Spark SQL syntax and operations
- [ ] Complete 3 DataFrame problems
- [ ] Understand Catalyst optimizer basics

### Day 46
- [ ] Master window functions and advanced operations
- [ ] Practice complex joins and aggregations
- [ ] Learn advanced SQL features (JSON, arrays, CTEs)
- [ ] Complete 5 advanced problems
- [ ] Compare DataFrame vs RDD performance

## 🚀 Next Steps

After mastering DataFrames and Spark SQL, you'll move on to:
1. **Performance Optimization** - Tuning and caching strategies
2. **Real-world Applications** - Streaming and production systems

## 📖 Additional Resources

### Essential Reading
- [DataFrame API Guide](https://spark.apache.org/docs/latest/sql-programming-guide.html)
- [Spark SQL Functions](https://spark.apache.org/docs/latest/api/sql/index.html)
- [Catalyst Optimizer](https://databricks.com/blog/2015/04/13/deep-dive-into-spark-sqls-catalyst-optimizer.html)

### Practice Datasets
- [TPC-H Benchmark](http://www.tpc.org/tpch/) - Standard SQL benchmark
- [NYC Taxi Data](https://www1.nyc.gov/site/tlc/about/tlc-trip-record-data.page) - Large-scale real data
- [Databricks Datasets](https://docs.databricks.com/data/databricks-datasets.html) - Ready-to-use datasets

---
**Next Topic:** [Performance Optimization](03_Performance_Optimization.md)
