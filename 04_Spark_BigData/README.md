# Week 7: Apache Spark & Big Data (Days 43-49)

## 🎯 Learning Objectives
- Master Spark architecture and core concepts
- Learn RDD, DataFrame, and Dataset APIs
- Understand Spark performance optimization
- Practice real-world data processing scenarios
- Design scalable big data solutions

## 📅 Daily Schedule

### **Day 43-44: Spark Fundamentals**
**Time**: 2 hours/day
- Spark architecture, cluster modes
- RDD basics, transformations, actions
- Lazy evaluation, lineage, fault tolerance

### **Day 45-46: DataFrames & Spark SQL**
**Time**: 2 hours/day
- DataFrame API and operations
- Spark SQL syntax and optimization
- Catalyst optimizer, code generation

### **Day 47: Performance Optimization**
**Time**: 4 hours (weekend)
- Partitioning strategies
- Caching and persistence
- Broadcast variables, accumulators

### **Day 48-49: Real-world Applications**
**Time**: 2 hours/day
- Streaming with Structured Streaming
- Integration with external systems
- Production best practices

## 📚 Study Materials

### **Books & Documentation**
- "Learning Spark" by Holden Karau
- "High Performance Spark" by Holden Karau
- Apache Spark official documentation
- "Spark: The Definitive Guide" by Bill Chambers

### **Online Resources**
- Databricks Academy
- Spark documentation and tutorials
- Cloudera Spark tutorials
- DataBricks blog posts

### **Practice Platforms**
- Databricks Community Edition
- AWS EMR with Spark
- Google Colab with PySpark
- Local Spark installation

## 💻 Practice Problems

### **Day 43-44: Spark Fundamentals** (8 problems)

#### Problem 1: RDD Basics
**Question**: Create RDD and perform basic operations
```python
from pyspark import SparkContext, SparkConf

# Initialize Spark
conf = SparkConf().setAppName("RDD_Basics").setMaster("local[*]")
sc = SparkContext(conf=conf)

# Create RDD from list
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
numbers_rdd = sc.parallelize(numbers, 3)  # 3 partitions

# Transformations
even_numbers = numbers_rdd.filter(lambda x: x % 2 == 0)
squared_numbers = even_numbers.map(lambda x: x ** 2)

# Actions
result = squared_numbers.collect()
count = squared_numbers.count()
sum_result = squared_numbers.reduce(lambda a, b: a + b)

print(f"Even squares: {result}")
print(f"Count: {count}")
print(f"Sum: {sum_result}")

sc.stop()
```

#### Problem 2: Word Count with RDD
**Question**: Implement classic word count
```python
def word_count(sc, text_file_path):
    # Read text file
    text_rdd = sc.textFile(text_file_path)
    
    # Split into words and count
    word_counts = (text_rdd
                   .flatMap(lambda line: line.split())
                   .map(lambda word: word.lower().strip('.,!?'))
                   .filter(lambda word: word != '')
                   .map(lambda word: (word, 1))
                   .reduceByKey(lambda a, b: a + b)
                   .sortBy(lambda x: x[1], ascending=False))
    
    return word_counts.take(10)  # Top 10 words

# Usage
# top_words = word_count(sc, "hdfs://path/to/text/file.txt")
```

#### Problem 3: RDD Joins
**Question**: Join customer and order data
```python
def join_customer_orders(sc):
    # Sample data
    customers = [("1", "John"), ("2", "Jane"), ("3", "Bob")]
    orders = [("101", "1", 100), ("102", "2", 200), ("103", "1", 150)]
    
    # Create RDDs
    customer_rdd = sc.parallelize(customers)
    order_rdd = sc.parallelize(orders).map(lambda x: (x[1], (x[0], x[2])))  # (customer_id, (order_id, amount))
    
    # Join operations
    joined = customer_rdd.join(order_rdd)  # Inner join
    left_joined = customer_rdd.leftOuterJoin(order_rdd)  # Left outer join
    
    # Aggregate orders per customer
    customer_totals = (order_rdd
                       .mapValues(lambda x: x[1])  # Extract amount
                       .reduceByKey(lambda a, b: a + b)
                       .join(customer_rdd)
                       .map(lambda x: (x[1][1], x[1][0])))  # (name, total_amount)
    
    return customer_totals.collect()
```

### **Day 45-46: DataFrames & Spark SQL** (8 problems)

#### Problem 4: DataFrame Operations
**Question**: Process sales data with DataFrames
```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import *
from pyspark.sql.types import *

# Initialize Spark Session
spark = SparkSession.builder \
    .appName("DataFrame_Operations") \
    .config("spark.sql.adaptive.enabled", "true") \
    .getOrCreate()

# Sample sales data
sales_data = [
    ("2024-01-01", "Electronics", "Laptop", 1200, 2),
    ("2024-01-01", "Electronics", "Phone", 800, 3),
    ("2024-01-02", "Clothing", "Shirt", 50, 10),
    ("2024-01-02", "Electronics", "Tablet", 400, 1),
    ("2024-01-03", "Clothing", "Jeans", 80, 5)
]

schema = StructType([
    StructField("date", StringType(), True),
    StructField("category", StringType(), True),
    StructField("product", StringType(), True),
    StructField("price", IntegerType(), True),
    StructField("quantity", IntegerType(), True)
])

df = spark.createDataFrame(sales_data, schema)

# DataFrame operations
df_with_total = df.withColumn("total_amount", col("price") * col("quantity"))
df_with_date = df_with_total.withColumn("date", to_date(col("date"), "yyyy-MM-dd"))

# Aggregations
category_sales = (df_with_total
                  .groupBy("category")
                  .agg(
                      sum("total_amount").alias("total_sales"),
                      avg("price").alias("avg_price"),
                      count("*").alias("num_transactions")
                  )
                  .orderBy(desc("total_sales")))

category_sales.show()
```

#### Problem 5: Window Functions
**Question**: Calculate running totals and rankings
```python
from pyspark.sql.window import Window

# Window specifications
date_window = Window.orderBy("date")
category_window = Window.partitionBy("category").orderBy("date")

# Add window functions
result_df = (df_with_total
             .withColumn("running_total", 
                        sum("total_amount").over(date_window))
             .withColumn("category_rank", 
                        row_number().over(
                            Window.partitionBy("category")
                            .orderBy(desc("total_amount"))
                        ))
             .withColumn("prev_day_sales", 
                        lag("total_amount", 1).over(category_window))
             .withColumn("sales_growth", 
                        when(col("prev_day_sales").isNotNull(),
                             (col("total_amount") - col("prev_day_sales")) / col("prev_day_sales") * 100)
                        .otherwise(0)))

result_df.show(truncate=False)
```

#### Problem 6: Complex Joins and Aggregations
**Question**: Analyze customer purchase patterns
```python
def analyze_customer_patterns(spark):
    # Sample data
    customers = [("1", "John", "Premium"), ("2", "Jane", "Standard"), ("3", "Bob", "Premium")]
    orders = [("101", "1", "2024-01-01", 1200), ("102", "2", "2024-01-02", 800), 
              ("103", "1", "2024-01-15", 400), ("104", "3", "2024-01-20", 600)]
    
    customers_df = spark.createDataFrame(customers, ["customer_id", "name", "tier"])
    orders_df = spark.createDataFrame(orders, ["order_id", "customer_id", "order_date", "amount"])
    
    # Convert date column
    orders_df = orders_df.withColumn("order_date", to_date(col("order_date"), "yyyy-MM-dd"))
    
    # Customer analytics
    customer_analytics = (orders_df
                          .groupBy("customer_id")
                          .agg(
                              count("order_id").alias("total_orders"),
                              sum("amount").alias("total_spent"),
                              avg("amount").alias("avg_order_value"),
                              max("order_date").alias("last_order_date"),
                              min("order_date").alias("first_order_date")
                          )
                          .join(customers_df, "customer_id")
                          .withColumn("days_since_last_order", 
                                     datediff(current_date(), col("last_order_date")))
                          .withColumn("customer_lifetime_days",
                                     datediff(col("last_order_date"), col("first_order_date"))))
    
    return customer_analytics.orderBy(desc("total_spent"))
```

### **Day 47: Performance Optimization** (6 problems)

#### Problem 7: Partitioning Strategies
**Question**: Optimize data partitioning for better performance
```python
def optimize_partitioning(spark, df):
    # Check current partitions
    print(f"Current partitions: {df.rdd.getNumPartitions()}")
    
    # Repartition by column for better join performance
    df_repartitioned = df.repartition(col("category"))
    
    # Coalesce to reduce small files
    df_coalesced = df.coalesce(4)
    
    # Custom partitioning for time-series data
    df_partitioned_by_date = (df
                              .withColumn("year", year(col("date")))
                              .withColumn("month", month(col("date")))
                              .repartition(col("year"), col("month")))
    
    # Write with partitioning
    (df_partitioned_by_date
     .write
     .mode("overwrite")
     .partitionBy("year", "month")
     .parquet("/path/to/partitioned/data"))
    
    return df_repartitioned

# Partition pruning example
def read_with_partition_pruning(spark):
    # Read only specific partitions
    df = (spark.read
          .parquet("/path/to/partitioned/data")
          .filter((col("year") == 2024) & (col("month") >= 6)))
    
    return df
```

#### Problem 8: Caching and Persistence
**Question**: Implement efficient caching strategies
```python
from pyspark import StorageLevel

def implement_caching(spark, df):
    # Cache frequently accessed data
    df_cached = df.cache()
    
    # Persist with specific storage level
    df_memory_and_disk = df.persist(StorageLevel.MEMORY_AND_DISK_SER)
    
    # Unpersist when no longer needed
    df_cached.unpersist()
    
    # Caching intermediate results in complex pipeline
    def complex_pipeline(df):
        # Expensive transformation
        intermediate = (df
                        .filter(col("amount") > 100)
                        .withColumn("processed_date", current_timestamp())
                        .cache())  # Cache intermediate result
        
        # Multiple operations on cached data
        result1 = intermediate.groupBy("category").sum("amount")
        result2 = intermediate.groupBy("customer_id").count()
        
        # Trigger caching
        intermediate.count()
        
        return result1, result2
    
    return complex_pipeline(df)
```

#### Problem 9: Broadcast Variables and Accumulators
**Question**: Use broadcast variables for lookup tables
```python
def use_broadcast_variables(spark, df):
    # Small lookup table
    category_mapping = {
        "Electronics": "ELEC",
        "Clothing": "CLOTH",
        "Books": "BOOK"
    }
    
    # Broadcast the lookup table
    broadcast_mapping = spark.sparkContext.broadcast(category_mapping)
    
    # Use broadcast variable in UDF
    def map_category(category):
        return broadcast_mapping.value.get(category, "OTHER")
    
    from pyspark.sql.functions import udf
    map_category_udf = udf(map_category, StringType())
    
    # Apply the mapping
    result_df = df.withColumn("category_code", map_category_udf(col("category")))
    
    # Accumulator example
    error_accumulator = spark.sparkContext.accumulator(0)
    
    def process_with_accumulator(row):
        try:
            # Some processing logic
            return row
        except:
            error_accumulator.add(1)
            return None
    
    # Use accumulator in processing
    processed_rdd = df.rdd.map(process_with_accumulator)
    processed_rdd.count()  # Trigger action
    
    print(f"Errors encountered: {error_accumulator.value}")
    
    return result_df
```

### **Day 48-49: Real-world Applications** (6 problems)

#### Problem 10: Structured Streaming
**Question**: Process streaming data
```python
def structured_streaming_example(spark):
    # Read from Kafka
    df = (spark
          .readStream
          .format("kafka")
          .option("kafka.bootstrap.servers", "localhost:9092")
          .option("subscribe", "user_events")
          .load())
    
    # Parse JSON data
    from pyspark.sql.functions import from_json
    
    schema = StructType([
        StructField("user_id", StringType(), True),
        StructField("event_type", StringType(), True),
        StructField("timestamp", TimestampType(), True),
        StructField("properties", MapType(StringType(), StringType()), True)
    ])
    
    parsed_df = (df
                 .select(from_json(col("value").cast("string"), schema).alias("data"))
                 .select("data.*")
                 .withWatermark("timestamp", "10 minutes"))
    
    # Windowed aggregations
    windowed_counts = (parsed_df
                       .groupBy(
                           window(col("timestamp"), "5 minutes"),
                           col("event_type")
                       )
                       .count()
                       .select(
                           col("window.start").alias("window_start"),
                           col("window.end").alias("window_end"),
                           col("event_type"),
                           col("count")
                       ))
    
    # Write to console (for testing)
    query = (windowed_counts
             .writeStream
             .outputMode("update")
             .format("console")
             .option("truncate", False)
             .start())
    
    return query

# ETL Pipeline Example
def etl_pipeline(spark):
    # Extract
    raw_df = spark.read.parquet("/data/raw/events/")
    
    # Transform
    cleaned_df = (raw_df
                  .filter(col("user_id").isNotNull())
                  .withColumn("event_hour", hour(col("timestamp")))
                  .withColumn("event_date", to_date(col("timestamp"))))
    
    # Aggregate
    hourly_stats = (cleaned_df
                    .groupBy("event_date", "event_hour", "event_type")
                    .agg(
                        count("*").alias("event_count"),
                        countDistinct("user_id").alias("unique_users")
                    ))
    
    # Load
    (hourly_stats
     .write
     .mode("overwrite")
     .partitionBy("event_date")
     .parquet("/data/processed/hourly_stats/"))
    
    return hourly_stats
```

## 🎤 Interview Questions

### **Spark Architecture**
1. Explain Spark's architecture and cluster modes
2. What's the difference between RDD, DataFrame, and Dataset?
3. How does Spark achieve fault tolerance?
4. Explain lazy evaluation in Spark
5. What are transformations vs actions?

### **Performance Optimization**
1. How would you optimize a slow Spark job?
2. Explain different types of Spark joins and their performance
3. When would you use broadcast joins?
4. How do you handle data skew in Spark?
5. Explain Spark's memory management

### **Real-world Scenarios**
1. **Data Pipeline Design**: "Design a batch processing pipeline for 1TB daily data"
2. **Streaming Analytics**: "Process real-time clickstream data with Spark Streaming"
3. **Performance Tuning**: "A Spark job takes 4 hours, optimize to under 1 hour"
4. **Resource Management**: "Configure Spark cluster for mixed workloads"
5. **Error Handling**: "Handle corrupted data in production pipeline"

### **Coding Questions**
1. Implement distinct count using RDD operations
2. Find top N products by sales in each category
3. Calculate moving averages using window functions
4. Join multiple large datasets efficiently
5. Handle slowly changing dimensions in Spark

## ✅ Daily Checklist

### Day 43
- [ ] Spark architecture study (2 hours)
- [ ] Complete 3 RDD problems
- [ ] Read: Cluster modes and deployment
- [ ] Practice: Basic transformations

### Day 44
- [ ] Advanced RDD operations (2 hours)
- [ ] Complete 5 RDD problems
- [ ] Read: Lazy evaluation and lineage
- [ ] Practice: Complex transformations

### Day 45
- [ ] DataFrame fundamentals (2 hours)
- [ ] Complete 3 DataFrame problems
- [ ] Read: Catalyst optimizer
- [ ] Practice: SQL operations

### Day 46
- [ ] Advanced DataFrame operations (2 hours)
- [ ] Complete 5 DataFrame problems
- [ ] Read: Window functions
- [ ] Practice: Complex aggregations

### Day 47 (Weekend)
- [ ] Performance optimization (4 hours)
- [ ] Complete 6 optimization problems
- [ ] Read: Tuning guide
- [ ] Practice: Caching strategies

### Day 48
- [ ] Structured Streaming (2 hours)
- [ ] Complete streaming problems
- [ ] Read: Real-time processing
- [ ] Practice: Event processing

### Day 49
- [ ] Production best practices (2 hours)
- [ ] Complete ETL problems
- [ ] Read: Deployment patterns
- [ ] Prepare: Next week's topics

## 🚀 Spark Performance Tips

### Optimization Checklist
1. **Choose appropriate file formats** (Parquet, Delta)
2. **Partition data** properly for query patterns
3. **Use appropriate cluster sizing** and configurations
4. **Cache intermediate results** strategically
5. **Avoid shuffles** when possible
6. **Use broadcast joins** for small tables
7. **Handle data skew** with salting techniques
8. **Monitor and tune** garbage collection

### Common Performance Issues
1. **Small files problem** → Use coalesce/repartition
2. **Data skew** → Use salting or custom partitioning
3. **Excessive shuffling** → Optimize join strategies
4. **Memory issues** → Tune executor memory settings
5. **Slow aggregations** → Pre-aggregate when possible

## 🎯 Week 7 Success Metrics
- [ ] Mastered Spark architecture and APIs
- [ ] Completed 25+ Spark problems
- [ ] Understood performance optimization
- [ ] Built real-world data pipelines
- [ ] Ready for big data processing interviews

---
**Next**: Week 8 ETL & System Design
