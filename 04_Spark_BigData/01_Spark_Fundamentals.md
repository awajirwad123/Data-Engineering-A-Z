# Spark Fundamentals (Days 43-44)

## 🎯 Learning Objectives
- Understand Apache Spark architecture and components
- Master RDD concepts and operations
- Learn about cluster modes and deployment options
- Understand lazy evaluation, lineage, and fault tolerance
- Practice transformations and actions

## 🏗️ Apache Spark Architecture

### Core Components

#### 1. **Driver Program**
```python
# The main program that creates SparkContext
from pyspark import SparkContext, SparkConf

# Driver creates and manages SparkContext
conf = SparkConf().setAppName("MyApp").setMaster("local[*]")
sc = SparkContext(conf=conf)

# Driver defines transformations and actions
rdd = sc.parallelize([1, 2, 3, 4, 5])
result = rdd.map(lambda x: x * 2).collect()  # Driver coordinates execution

sc.stop()
```

#### 2. **Cluster Manager**
- **Standalone**: Spark's built-in cluster manager
- **YARN**: Hadoop's resource manager
- **Mesos**: General cluster manager
- **Kubernetes**: Container orchestration

#### 3. **Executors**
```python
# Executor configuration example
conf = SparkConf() \
    .setAppName("ExecutorConfig") \
    .set("spark.executor.cores", "4") \
    .set("spark.executor.memory", "8g") \
    .set("spark.executor.instances", "10")

# Each executor runs tasks and stores data
```

#### 4. **Tasks**
```python
# Tasks are the smallest unit of work
# One task per partition per stage

# Example: 3 partitions = 3 tasks
rdd = sc.parallelize([1, 2, 3, 4, 5, 6], 3)  # 3 partitions
squared = rdd.map(lambda x: x * x)  # 3 tasks created
```

### Spark Application Lifecycle

```python
def spark_application_lifecycle():
    """
    1. Driver starts and creates SparkContext
    2. SparkContext connects to cluster manager
    3. Cluster manager allocates executors
    4. Driver sends application code to executors
    5. Driver schedules and monitors tasks
    6. Tasks execute on executor nodes
    7. Results sent back to driver
    8. SparkContext stops, resources released
    """
    pass
```

## 📊 RDD (Resilient Distributed Datasets)

### What are RDDs?

```python
"""
RDD Characteristics:
1. Resilient: Fault-tolerant through lineage
2. Distributed: Data spread across cluster
3. Dataset: Collection of objects
4. Immutable: Cannot be changed after creation
5. Lazy: Evaluated only when action is called
"""

# Creating RDDs
from pyspark import SparkContext

sc = SparkContext("local[*]", "RDD_Fundamentals")

# From Python collection
numbers_rdd = sc.parallelize([1, 2, 3, 4, 5], 2)  # 2 partitions

# From external data source
text_rdd = sc.textFile("hdfs://path/to/file.txt")

# From another RDD
doubled_rdd = numbers_rdd.map(lambda x: x * 2)
```

### RDD Properties

```python
def explore_rdd_properties(sc):
    """Explore RDD internal properties"""
    
    rdd = sc.parallelize([1, 2, 3, 4, 5, 6, 7, 8], 4)
    
    # Check partitions
    print(f"Number of partitions: {rdd.getNumPartitions()}")
    
    # Check data distribution
    print(f"Partitions content: {rdd.glom().collect()}")
    
    # Check preferred locations (for HDFS)
    print(f"Preferred locations: {rdd.preferredLocations()}")
    
    # Check dependencies (lineage)
    print(f"Dependencies: {rdd.dependencies}")
    
    return rdd
```

## 🔄 Transformations vs Actions

### Transformations (Lazy)

```python
def transformation_examples(sc):
    """Examples of RDD transformations"""
    
    numbers = sc.parallelize([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])
    
    # Narrow transformations (no shuffle)
    evens = numbers.filter(lambda x: x % 2 == 0)
    squared = evens.map(lambda x: x ** 2)
    
    # Wide transformations (require shuffle)
    grouped = numbers.groupBy(lambda x: x % 3)
    sorted_rdd = numbers.sortBy(lambda x: x, ascending=False)
    
    # Union (narrow if same partitioning)
    odds = numbers.filter(lambda x: x % 2 == 1)
    combined = evens.union(odds)
    
    return {
        'evens': evens,
        'squared': squared,
        'grouped': grouped,
        'sorted': sorted_rdd,
        'combined': combined
    }

# Key transformations
def key_transformations():
    """Most important RDD transformations"""
    
    transformations = {
        'map': 'Apply function to each element',
        'filter': 'Select elements matching condition',
        'flatMap': 'Apply function, flatten results',
        'mapPartitions': 'Apply function to each partition',
        'union': 'Combine two RDDs',
        'distinct': 'Remove duplicates',
        'groupByKey': 'Group by key (wide)',
        'reduceByKey': 'Reduce by key (wide)',
        'sortBy': 'Sort elements (wide)',
        'join': 'Join two RDDs by key (wide)'
    }
    
    return transformations
```

### Actions (Eager)

```python
def action_examples(sc):
    """Examples of RDD actions"""
    
    numbers = sc.parallelize([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])
    
    # Basic actions
    all_data = numbers.collect()  # Bring all data to driver
    first_element = numbers.first()  # Get first element
    sample_data = numbers.take(3)  # Get first 3 elements
    
    # Reduction actions
    total = numbers.reduce(lambda a, b: a + b)  # Sum all elements
    count = numbers.count()  # Count elements
    
    # Statistical actions
    min_val = numbers.min()
    max_val = numbers.max()
    mean_val = numbers.mean()
    variance = numbers.variance()
    
    # Sampling actions
    sample = numbers.sample(False, 0.5, seed=42)  # Random sample
    
    # Save actions
    numbers.saveAsTextFile("/path/to/output")
    
    return {
        'all_data': all_data,
        'first': first_element,
        'sample': sample_data,
        'total': total,
        'count': count,
        'statistics': (min_val, max_val, mean_val, variance)
    }
```

## 🔗 RDD Lineage and Fault Tolerance

### Understanding Lineage

```python
def demonstrate_lineage(sc):
    """Show how RDD lineage works"""
    
    # Create initial RDD
    original = sc.parallelize([1, 2, 3, 4, 5])
    print(f"Original RDD: {original.toDebugString()}")
    
    # Apply transformations
    filtered = original.filter(lambda x: x > 2)
    print(f"After filter: {filtered.toDebugString()}")
    
    mapped = filtered.map(lambda x: x * 2)
    print(f"After map: {mapped.toDebugString()}")
    
    # Complex lineage
    grouped = mapped.groupBy(lambda x: x % 3)
    print(f"After groupBy: {grouped.toDebugString()}")
    
    return mapped

def fault_tolerance_example(sc):
    """Demonstrate fault tolerance through lineage"""
    
    # RDD with complex lineage
    data = sc.parallelize(range(1000))
    processed = (data
                .filter(lambda x: x % 2 == 0)
                .map(lambda x: x * 2)
                .filter(lambda x: x > 100))
    
    # If partition is lost, Spark can recompute using lineage
    # No need to checkpoint for simple lineages
    
    # For complex lineages, use checkpoint
    sc.setCheckpointDir("/tmp/spark-checkpoint")
    processed.checkpoint()  # Materialize and save lineage
    
    return processed
```

### Persistence and Caching

```python
from pyspark import StorageLevel

def persistence_strategies(sc):
    """Different persistence strategies"""
    
    expensive_rdd = sc.parallelize(range(1000)).map(lambda x: expensive_computation(x))
    
    # Basic caching (MEMORY_ONLY)
    cached_rdd = expensive_rdd.cache()
    
    # Explicit persistence levels
    memory_only = expensive_rdd.persist(StorageLevel.MEMORY_ONLY)
    memory_and_disk = expensive_rdd.persist(StorageLevel.MEMORY_AND_DISK)
    disk_only = expensive_rdd.persist(StorageLevel.DISK_ONLY)
    serialized = expensive_rdd.persist(StorageLevel.MEMORY_ONLY_SER)
    
    # Use cached RDD multiple times
    result1 = cached_rdd.filter(lambda x: x > 500).count()
    result2 = cached_rdd.filter(lambda x: x < 100).collect()
    
    # Unpersist when done
    cached_rdd.unpersist()
    
    return result1, result2

def expensive_computation(x):
    """Simulate expensive computation"""
    import time
    time.sleep(0.001)  # Simulate processing time
    return x * x + x + 1
```

## 🏠 Cluster Modes

### Local Mode

```python
def local_mode_examples():
    """Examples of local mode configurations"""
    
    configs = {
        'local': 'Single thread',
        'local[2]': 'Two threads',
        'local[*]': 'All available cores',
        'local[4]': 'Four threads'
    }
    
    # Example configuration
    from pyspark import SparkConf, SparkContext
    
    conf = SparkConf().setAppName("LocalMode").setMaster("local[*]")
    sc = SparkContext(conf=conf)
    
    # Local mode is great for:
    # - Development and testing
    # - Small datasets
    # - Learning Spark
    
    return configs
```

### Standalone Mode

```python
def standalone_cluster_setup():
    """Standalone cluster configuration"""
    
    # Master node
    master_config = """
    # Start master
    $SPARK_HOME/sbin/start-master.sh
    
    # Master UI: http://master-ip:8080
    """
    
    # Worker nodes
    worker_config = """
    # Start worker
    $SPARK_HOME/sbin/start-worker.sh spark://master-ip:7077
    
    # Worker configuration
    spark.worker.cores = 4
    spark.worker.memory = 8g
    spark.worker.dir = /tmp/spark-worker
    """
    
    # Client configuration
    client_config = SparkConf() \
        .setAppName("StandaloneApp") \
        .setMaster("spark://master-ip:7077") \
        .set("spark.executor.memory", "4g") \
        .set("spark.executor.cores", "2")
    
    return master_config, worker_config, client_config
```

### YARN Mode

```python
def yarn_mode_configuration():
    """YARN cluster mode configuration"""
    
    # Client mode - Driver runs on client machine
    client_mode = SparkConf() \
        .setAppName("YARNClientMode") \
        .setMaster("yarn") \
        .set("spark.submit.deployMode", "client") \
        .set("spark.executor.instances", "10") \
        .set("spark.executor.cores", "4") \
        .set("spark.executor.memory", "8g") \
        .set("spark.driver.memory", "2g")
    
    # Cluster mode - Driver runs on YARN cluster
    cluster_mode = SparkConf() \
        .setAppName("YARNClusterMode") \
        .setMaster("yarn") \
        .set("spark.submit.deployMode", "cluster") \
        .set("spark.executor.instances", "20") \
        .set("spark.executor.cores", "4") \
        .set("spark.executor.memory", "8g") \
        .set("spark.driver.memory", "4g")
    
    return client_mode, cluster_mode
```

## 💻 Practice Problems

### Problem 1: RDD Creation and Basic Operations

```python
def rdd_basics_practice(sc):
    """Practice RDD creation and basic operations"""
    
    # Create RDD from list
    numbers = sc.parallelize(range(1, 101), 4)  # 1-100 in 4 partitions
    
    # Basic transformations
    evens = numbers.filter(lambda x: x % 2 == 0)
    squares = evens.map(lambda x: x ** 2)
    
    # Actions
    total_evens = evens.count()
    sum_squares = squares.reduce(lambda a, b: a + b)
    first_10_squares = squares.take(10)
    
    print(f"Count of even numbers: {total_evens}")
    print(f"Sum of squares: {sum_squares}")
    print(f"First 10 squares: {first_10_squares}")
    
    return evens, squares

# Usage
# sc = SparkContext("local[*]", "RDDBasics")
# evens, squares = rdd_basics_practice(sc)
# sc.stop()
```

### Problem 2: Word Count Implementation

```python
def word_count_advanced(sc, file_path):
    """Advanced word count with cleaning and analysis"""
    
    import re
    
    # Read text file
    text_rdd = sc.textFile(file_path)
    
    # Clean and process words
    words = (text_rdd
             .flatMap(lambda line: line.lower().split())
             .map(lambda word: re.sub(r'[^\w]', '', word))  # Remove punctuation
             .filter(lambda word: len(word) > 0)  # Remove empty strings
             .filter(lambda word: len(word) > 2))  # Remove short words
    
    # Count words
    word_counts = (words
                   .map(lambda word: (word, 1))
                   .reduceByKey(lambda a, b: a + b))
    
    # Analysis
    total_words = words.count()
    unique_words = word_counts.count()
    top_words = word_counts.sortBy(lambda x: x[1], ascending=False).take(10)
    
    # Statistical analysis
    counts_only = word_counts.map(lambda x: x[1])
    avg_frequency = counts_only.mean()
    max_frequency = counts_only.max()
    
    results = {
        'total_words': total_words,
        'unique_words': unique_words,
        'top_words': top_words,
        'avg_frequency': avg_frequency,
        'max_frequency': max_frequency
    }
    
    return word_counts, results
```

### Problem 3: Log Analysis with RDDs

```python
def log_analysis(sc, log_file_path):
    """Analyze web server logs using RDDs"""
    
    import re
    from datetime import datetime
    
    # Apache log format pattern
    log_pattern = r'(\S+) \S+ \S+ \[([\w:/]+\s[+\-]\d{4})\] "(\S+) (\S+) (\S+)" (\d{3}) (\d+|-)'
    
    def parse_log_line(line):
        """Parse a single log line"""
        match = re.match(log_pattern, line)
        if match:
            ip, timestamp, method, url, protocol, status, size = match.groups()
            return {
                'ip': ip,
                'timestamp': timestamp,
                'method': method,
                'url': url,
                'status': int(status),
                'size': int(size) if size != '-' else 0
            }
        return None
    
    # Read and parse logs
    raw_logs = sc.textFile(log_file_path)
    parsed_logs = raw_logs.map(parse_log_line).filter(lambda x: x is not None)
    
    # Cache parsed logs for multiple operations
    parsed_logs.cache()
    
    # Analysis 1: Status code distribution
    status_counts = (parsed_logs
                     .map(lambda log: (log['status'], 1))
                     .reduceByKey(lambda a, b: a + b)
                     .sortByKey())
    
    # Analysis 2: Top IPs by request count
    top_ips = (parsed_logs
               .map(lambda log: (log['ip'], 1))
               .reduceByKey(lambda a, b: a + b)
               .sortBy(lambda x: x[1], ascending=False)
               .take(10))
    
    # Analysis 3: Most requested URLs
    top_urls = (parsed_logs
                .map(lambda log: (log['url'], 1))
                .reduceByKey(lambda a, b: a + b)
                .sortBy(lambda x: x[1], ascending=False)
                .take(10))
    
    # Analysis 4: Error rate by hour
    def extract_hour(timestamp):
        # Extract hour from timestamp
        try:
            dt = datetime.strptime(timestamp.split()[0], '%d/%b/%Y:%H:%M:%S')
            return dt.hour
        except:
            return -1
    
    error_rate_by_hour = (parsed_logs
                          .map(lambda log: (extract_hour(log['timestamp']), 
                                          1 if log['status'] >= 400 else 0, 1))
                          .reduceByKey(lambda a, b: (a[0] + b[0], a[1] + b[1]))
                          .mapValues(lambda x: x[0] / x[1] if x[1] > 0 else 0)
                          .sortByKey())
    
    # Unpersist cached RDD
    parsed_logs.unpersist()
    
    return {
        'status_counts': status_counts.collect(),
        'top_ips': top_ips,
        'top_urls': top_urls,
        'error_rate_by_hour': error_rate_by_hour.collect()
    }
```

### Problem 4: Complex RDD Joins

```python
def complex_joins_practice(sc):
    """Practice different types of RDD joins"""
    
    # Sample data
    customers = [("1", "John", "Premium"), ("2", "Jane", "Standard"), 
                ("3", "Bob", "Premium"), ("4", "Alice", "Basic")]
    
    orders = [("101", "1", 1200, "2024-01-01"), ("102", "2", 800, "2024-01-02"),
              ("103", "1", 400, "2024-01-03"), ("104", "5", 600, "2024-01-04")]
    
    products = [("P1", "Laptop", "Electronics"), ("P2", "Phone", "Electronics"),
                ("P3", "Shirt", "Clothing")]
    
    order_items = [("101", "P1", 1), ("101", "P2", 1), ("102", "P2", 2),
                   ("103", "P3", 3), ("104", "P1", 1)]
    
    # Create RDDs
    customers_rdd = sc.parallelize(customers).map(lambda x: (x[0], (x[1], x[2])))
    orders_rdd = sc.parallelize(orders).map(lambda x: (x[1], (x[0], x[2], x[3])))
    products_rdd = sc.parallelize(products).map(lambda x: (x[0], (x[1], x[2])))
    order_items_rdd = sc.parallelize(order_items).map(lambda x: (x[0], (x[1], x[2])))
    
    # Inner join: Customers with orders
    customers_with_orders = customers_rdd.join(orders_rdd)
    
    # Left outer join: All customers, with or without orders
    all_customers = customers_rdd.leftOuterJoin(orders_rdd)
    
    # Complex join: Customer order details with products
    # First join orders with order items
    order_details = (orders_rdd
                     .map(lambda x: (x[1][0], (x[0], x[1][1], x[1][2])))  # (order_id, (customer_id, amount, date))
                     .join(order_items_rdd)  # Join with order items
                     .map(lambda x: (x[1][1][0], (x[0], x[1][0], x[1][1][1]))))  # (product_id, (order_id, customer_id, quantity))
    
    # Join with products
    order_product_details = order_details.join(products_rdd)
    
    # Join with customers
    full_details = (order_product_details
                    .map(lambda x: (x[1][0][1], x))  # Key by customer_id
                    .join(customers_rdd)
                    .map(lambda x: {
                        'customer_id': x[0],
                        'customer_name': x[1][1][0],
                        'customer_tier': x[1][1][1],
                        'order_id': x[1][0][1][0][0],
                        'product_name': x[1][0][1][1][0],
                        'category': x[1][0][1][1][1],
                        'quantity': x[1][0][1][0][2]
                    }))
    
    return {
        'customers_with_orders': customers_with_orders.collect(),
        'all_customers': all_customers.collect(),
        'full_details': full_details.collect()
    }
```

## 📊 Performance Considerations

### Partitioning Best Practices

```python
def partitioning_best_practices(sc):
    """Best practices for RDD partitioning"""
    
    # Rule 1: Number of partitions should be 2-3x number of cores
    total_cores = sc.defaultParallelism
    optimal_partitions = total_cores * 2
    
    # Rule 2: Partition size should be 100-200MB for good performance
    data = sc.parallelize(range(1000000), optimal_partitions)
    
    # Rule 3: Use appropriate partitioning for joins
    def optimize_for_joins():
        # Sample data
        large_rdd = sc.parallelize([(i, f"value_{i}") for i in range(100000)])
        small_rdd = sc.parallelize([(i, f"lookup_{i}") for i in range(0, 100000, 10)])
        
        # Poor: Default partitioning
        poor_join = large_rdd.join(small_rdd)
        
        # Better: Partition both RDDs the same way
        partitioned_large = large_rdd.partitionBy(10)
        partitioned_small = small_rdd.partitionBy(10)
        better_join = partitioned_large.join(partitioned_small)
        
        return poor_join, better_join
    
    # Rule 4: Avoid excessive repartitioning
    def avoid_excessive_repartitioning():
        rdd = sc.parallelize(range(1000), 4)
        
        # Bad: Multiple repartitions
        bad = rdd.repartition(8).repartition(4).repartition(2)
        
        # Good: Single repartition to final size
        good = rdd.repartition(2)
        
        return bad, good
    
    return optimal_partitions
```

## 🎯 Interview Questions

### Fundamental Concepts

**Q1: Explain the difference between transformations and actions in Spark.**

**Answer:**
```python
def transformation_vs_action_explanation():
    """
    Transformations:
    - Lazy evaluation (not executed immediately)
    - Return new RDD
    - Build execution plan (DAG)
    - Examples: map, filter, join, groupBy
    
    Actions:
    - Eager evaluation (trigger computation)
    - Return results to driver or save to storage
    - Execute the entire DAG
    - Examples: collect, count, save, reduce
    """
    
    # Example demonstrating lazy evaluation
    rdd = sc.parallelize([1, 2, 3, 4, 5])
    
    # These are transformations - not executed yet
    filtered = rdd.filter(lambda x: x > 2)  # Lazy
    mapped = filtered.map(lambda x: x * 2)   # Lazy
    
    # This is an action - triggers execution of entire pipeline
    result = mapped.collect()  # Eager - executes filter + map + collect
    
    return result
```

**Q2: How does Spark achieve fault tolerance?**

**Answer:**
```python
def fault_tolerance_explanation():
    """
    Spark achieves fault tolerance through:
    
    1. RDD Lineage: Each RDD knows how it was computed
    2. Immutability: RDDs cannot be modified
    3. Recomputation: Lost partitions rebuilt using lineage
    4. Checkpointing: Materializes RDD to storage for complex lineages
    """
    
    # Example of lineage
    rdd1 = sc.parallelize([1, 2, 3, 4, 5])
    rdd2 = rdd1.map(lambda x: x * 2)
    rdd3 = rdd2.filter(lambda x: x > 4)
    
    # If rdd3 partition is lost, Spark can rebuild it:
    # 1. Go back to rdd1 (or earlier checkpoint)
    # 2. Apply map transformation
    # 3. Apply filter transformation
    
    print(rdd3.toDebugString())  # Shows lineage graph
```

**Q3: When would you use cache() vs persist() in Spark?**

**Answer:**
```python
def caching_vs_persistence():
    """
    cache() vs persist():
    
    cache():
    - Shorthand for persist(MEMORY_ONLY)
    - Good for small to medium datasets
    - Fast access but no disk fallback
    
    persist():
    - More control over storage level
    - Can specify memory, disk, serialization options
    - Better for production use cases
    """
    
    rdd = sc.parallelize(range(1000000))
    
    # For frequently accessed, memory-fit data
    cached_rdd = rdd.cache()
    
    # For larger datasets that might not fit in memory
    from pyspark import StorageLevel
    persisted_rdd = rdd.persist(StorageLevel.MEMORY_AND_DISK_SER)
    
    # For very large datasets
    disk_rdd = rdd.persist(StorageLevel.DISK_ONLY)
    
    return cached_rdd, persisted_rdd, disk_rdd
```

### System Design Questions

**Q4: Design a batch processing system for analyzing 1TB of log data daily.**

**Answer:**
```python
def design_log_processing_system():
    """
    System Design for 1TB Daily Log Processing:
    
    1. Data Ingestion:
       - Use Flume/Logstash to collect logs
       - Stream to HDFS/S3 with hourly partitions
    
    2. Processing Architecture:
       - Spark cluster with 50-100 executors
       - 4-8 cores per executor, 8-16GB memory
       - Use Parquet format for better performance
    
    3. Processing Pipeline:
       - Read logs from HDFS/S3
       - Parse and clean data
       - Apply business logic
       - Aggregate and store results
    
    4. Optimization:
       - Partition by date/hour
       - Cache intermediate results
       - Use broadcast variables for lookups
       - Coalesce output to reduce small files
    """
    
    # Example implementation
    def process_daily_logs(spark, log_path, output_path):
        # Read logs
        logs = spark.read.text(log_path)
        
        # Parse and process
        parsed = logs.select(parse_log_udf(col("value")).alias("parsed"))
        
        # Aggregate
        hourly_stats = (parsed
                       .groupBy(hour(col("timestamp")))
                       .agg(count("*").alias("requests"),
                            countDistinct("ip").alias("unique_users")))
        
        # Save results
        (hourly_stats
         .coalesce(1)
         .write
         .mode("overwrite")
         .parquet(output_path))
```

## ✅ Daily Practice Checklist

### Day 43
- [ ] Study Spark architecture components
- [ ] Practice RDD creation methods
- [ ] Implement basic transformations
- [ ] Complete 3 RDD problems
- [ ] Understand lazy evaluation concept

### Day 44
- [ ] Study cluster modes and deployment
- [ ] Practice complex RDD operations
- [ ] Implement joins and aggregations
- [ ] Complete 5 advanced problems
- [ ] Understand lineage and fault tolerance

## 🚀 Next Steps

After mastering Spark fundamentals, you'll move on to:
1. **DataFrames & Spark SQL** - Higher-level APIs
2. **Performance Optimization** - Tuning and best practices
3. **Real-world Applications** - Streaming and production systems

## 📖 Additional Resources

### Essential Reading
- [Spark Programming Guide](https://spark.apache.org/docs/latest/programming-guide.html)
- [RDD API Documentation](https://spark.apache.org/docs/latest/api/python/reference/api/pyspark.RDD.html)
- [Cluster Mode Overview](https://spark.apache.org/docs/latest/cluster-overview.html)

### Practice Datasets
- [Apache Spark Examples](https://github.com/apache/spark/tree/master/examples)
- [Databricks Datasets](https://docs.databricks.com/data/databricks-datasets.html)
- [NYC Taxi Data](https://www1.nyc.gov/site/tlc/about/tlc-trip-record-data.page)

---
**Next Topic:** [DataFrames & Spark SQL](02_DataFrames_SparkSQL.md)
