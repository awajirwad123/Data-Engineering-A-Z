# Performance Optimization (Day 47)

## 🎯 Learning Objectives
- Master Spark performance tuning techniques
- Understand partitioning strategies and data skew handling
- Learn caching and persistence best practices
- Optimize joins and broadcast variables
- Implement monitoring and debugging techniques

## 🚀 Spark Performance Fundamentals

### Performance Bottlenecks

```python
"""
Common Spark Performance Issues:
1. Data Skew - Uneven data distribution
2. Small Files Problem - Too many small partitions
3. Shuffle Operations - Expensive data movement
4. Memory Issues - GC pressure, OOM errors
5. Serialization Overhead - Inefficient data serialization
6. Network I/O - Slow cluster communication
7. Storage I/O - Inefficient file formats
"""

def identify_performance_bottlenecks(spark):
    """How to identify performance bottlenecks"""
    
    # Check Spark UI for:
    performance_indicators = {
        'long_running_tasks': 'Look for tasks taking much longer than others',
        'high_shuffle_read_write': 'Excessive data movement between executors',
        'gc_time': 'High garbage collection time indicates memory pressure',
        'task_serialization_time': 'High serialization time',
        'executor_memory_usage': 'Memory utilization patterns',
        'stage_duration': 'Stages taking disproportionately long'
    }
    
    return performance_indicators
```

### Cluster Configuration Optimization

```python
def optimize_cluster_configuration():
    """Best practices for cluster configuration"""
    
    # Memory configuration
    memory_config = {
        'spark.executor.memory': '8g',  # Total executor memory
        'spark.executor.memoryFraction': '0.8',  # For RDD storage and execution
        'spark.storage.memoryFraction': '0.5',  # Of memoryFraction for storage
        'spark.driver.memory': '4g',  # Driver memory
        'spark.driver.maxResultSize': '2g'  # Max result size to driver
    }
    
    # CPU configuration
    cpu_config = {
        'spark.executor.cores': '4',  # Cores per executor (2-5 recommended)
        'spark.executor.instances': '20',  # Number of executors
        'spark.default.parallelism': '160',  # 2-3x total cores
        'spark.sql.adaptive.coalescePartitions.enabled': 'true'
    }
    
    # Optimal executor sizing formula
    def calculate_optimal_executors(cluster_specs):
        """
        Rules for executor sizing:
        1. Leave 1 core per node for OS/Hadoop daemons
        2. Leave ~10% memory for OS
        3. Executor cores: 2-5 (diminishing returns beyond 5)
        4. Executor memory: Based on available memory and cores
        """
        
        total_cores = cluster_specs['total_cores']
        total_memory = cluster_specs['total_memory_gb']
        nodes = cluster_specs['nodes']
        
        # Reserve resources
        usable_cores = total_cores - nodes  # 1 core per node for system
        usable_memory = int(total_memory * 0.9)  # 90% of memory
        
        # Executor configuration
        executor_cores = 4  # Good balance
        executor_memory = min(usable_memory // (usable_cores // executor_cores), 16)  # Max 16GB
        executor_instances = usable_cores // executor_cores
        
        return {
            'executor_cores': executor_cores,
            'executor_memory': f'{executor_memory}g',
            'executor_instances': executor_instances,
            'total_cores_used': executor_instances * executor_cores
        }
    
    return memory_config, cpu_config, calculate_optimal_executors
```

## 📊 Partitioning Strategies

### Understanding Partitioning

```python
def partitioning_fundamentals(spark):
    """Understanding Spark partitioning"""
    
    # Create sample data
    data = spark.range(1000000).toDF("id")
    
    # Check current partitioning
    def analyze_partitions(df):
        print(f"Number of partitions: {df.rdd.getNumPartitions()}")
        print(f"Partition sizes: {df.rdd.mapPartitions(lambda iterator: [sum(1 for _ in iterator)]).collect()}")
        return df
    
    # Repartitioning strategies
    def repartitioning_strategies(df):
        # Hash partitioning (even distribution)
        hash_partitioned = df.repartition(10)
        
        # Range partitioning (for sorted data)
        range_partitioned = df.repartitionByRange(10, "id")
        
        # Coalescing (reduce partitions without shuffle)
        coalesced = df.coalesce(5)
        
        # Custom partitioning function
        def custom_partition_func(key):
            return hash(key) % 10
        
        return {
            'hash_partitioned': hash_partitioned,
            'range_partitioned': range_partitioned,
            'coalesced': coalesced
        }
    
    return analyze_partitions, repartitioning_strategies

def optimal_partitioning_guidelines():
    """Guidelines for optimal partitioning"""
    
    guidelines = {
        'partition_size': '100-200MB per partition for good performance',
        'partition_count': '2-3x number of cores in cluster',
        'join_partitioning': 'Partition both DataFrames on join key',
        'write_partitioning': 'Partition by query patterns (date, region, etc.)',
        'avoid_small_files': 'Use coalesce before writing',
        'shuffle_partitions': 'Set spark.sql.shuffle.partitions appropriately'
    }
    
    # Dynamic partition sizing
    def calculate_optimal_partitions(data_size_gb, cluster_cores):
        target_partition_size_mb = 128  # Target size
        partitions_by_size = int((data_size_gb * 1024) / target_partition_size_mb)
        partitions_by_cores = cluster_cores * 3
        
        # Use the smaller of the two
        optimal_partitions = min(partitions_by_size, partitions_by_cores)
        return max(optimal_partitions, cluster_cores)  # At least one per core
    
    return guidelines, calculate_optimal_partitions
```

### Data Skew Handling

```python
def handle_data_skew(spark):
    """Techniques to handle data skew"""
    
    # Sample skewed data
    import random
    skewed_data = []
    
    # Create highly skewed dataset (80% of data has same key)
    for i in range(100000):
        if random.random() < 0.8:
            key = "popular_key"
        else:
            key = f"key_{i % 1000}"
        skewed_data.append((key, random.randint(1, 100)))
    
    df = spark.createDataFrame(skewed_data, ["key", "value"])
    
    # Technique 1: Salting
    def salt_technique(df):
        from pyspark.sql.functions import rand, floor, concat, lit
        
        # Add salt to skewed keys
        salt_count = 10
        salted_df = df.withColumn("salted_key", 
                                 concat(col("key"), lit("_"), 
                                       floor(rand() * salt_count).cast("string")))
        
        # Perform operation on salted data
        result = (salted_df
                 .groupBy("salted_key")
                 .agg(sum("value").alias("sum_value"), count("*").alias("count"))
                 .withColumn("original_key", split(col("salted_key"), "_").getItem(0))
                 .groupBy("original_key")
                 .agg(sum("sum_value").alias("total_sum"), sum("count").alias("total_count")))
        
        return result
    
    # Technique 2: Broadcast join for skewed join
    def broadcast_join_for_skew(large_df, small_df):
        from pyspark.sql.functions import broadcast
        
        # Identify skewed keys
        key_counts = large_df.groupBy("key").count()
        skewed_keys = key_counts.filter(col("count") > 10000).select("key")
        
        # Split large DataFrame
        large_skewed = large_df.join(skewed_keys, "key", "inner")
        large_normal = large_df.join(skewed_keys, "key", "left_anti")
        
        # Broadcast join for skewed portion
        result_skewed = large_skewed.join(broadcast(small_df), "key")
        
        # Normal join for non-skewed portion
        result_normal = large_normal.join(small_df, "key")
        
        # Union results
        final_result = result_skewed.union(result_normal)
        
        return final_result
    
    # Technique 3: Isolated broadcast map
    def isolated_broadcast_map(df):
        # For highly skewed aggregations
        # Broadcast small tables to avoid shuffle
        
        # Get top skewed keys
        top_keys = (df.groupBy("key").count()
                   .orderBy(desc("count"))
                   .limit(10)
                   .collect())
        
        # Process skewed keys separately with broadcast
        skewed_keys_list = [row.key for row in top_keys]
        skewed_keys_broadcast = spark.sparkContext.broadcast(skewed_keys_list)
        
        def process_partition(iterator):
            skewed_keys = skewed_keys_broadcast.value
            results = []
            for row in iterator:
                if row.key in skewed_keys:
                    # Special processing for skewed keys
                    results.append((row.key + "_isolated", row.value))
                else:
                    results.append((row.key, row.value))
            return results
        
        processed_rdd = df.rdd.mapPartitions(process_partition)
        result_df = spark.createDataFrame(processed_rdd, ["key", "value"])
        
        return result_df
    
    return salt_technique, broadcast_join_for_skew, isolated_broadcast_map
```

## 💾 Caching and Persistence

### Caching Strategies

```python
def advanced_caching_strategies(spark):
    """Advanced caching and persistence strategies"""
    
    from pyspark import StorageLevel
    
    # Sample complex dataset
    df = spark.range(1000000).toDF("id").withColumn("value", col("id") * 2)
    
    # Storage levels comparison
    storage_levels = {
        'MEMORY_ONLY': StorageLevel.MEMORY_ONLY,
        'MEMORY_AND_DISK': StorageLevel.MEMORY_AND_DISK,
        'MEMORY_ONLY_SER': StorageLevel.MEMORY_ONLY_SER,
        'MEMORY_AND_DISK_SER': StorageLevel.MEMORY_AND_DISK_SER,
        'DISK_ONLY': StorageLevel.DISK_ONLY,
        'MEMORY_ONLY_2': StorageLevel.MEMORY_ONLY_2,  # Replicated
        'OFF_HEAP': StorageLevel.OFF_HEAP
    }
    
    # When to use each storage level
    def choose_storage_level(data_characteristics):
        """Choose appropriate storage level based on data characteristics"""
        
        size = data_characteristics.get('size_gb', 1)
        recompute_cost = data_characteristics.get('recompute_cost', 'medium')
        access_frequency = data_characteristics.get('access_frequency', 'medium')
        memory_available = data_characteristics.get('memory_available_gb', 8)
        
        if size < memory_available * 0.5:
            if recompute_cost == 'high':
                return StorageLevel.MEMORY_ONLY
            else:
                return StorageLevel.MEMORY_ONLY_SER
        elif size < memory_available:
            return StorageLevel.MEMORY_AND_DISK_SER
        else:
            if access_frequency == 'high':
                return StorageLevel.MEMORY_AND_DISK
            else:
                return StorageLevel.DISK_ONLY
    
    # Caching best practices
    def caching_best_practices():
        """Best practices for DataFrame caching"""
        
        # 1. Cache DataFrames used multiple times
        expensive_df = (df
                       .filter(col("id") % 2 == 0)
                       .withColumn("computed", col("value") * col("id"))
                       .cache())
        
        # Trigger caching with an action
        expensive_df.count()
        
        # Use cached DataFrame multiple times
        result1 = expensive_df.groupBy().sum("computed")
        result2 = expensive_df.filter(col("computed") > 1000).count()
        
        # 2. Cache at the right granularity
        # Cache after expensive operations, before multiple uses
        processed_df = (df
                       .join(other_df, "id")  # Expensive join
                       .filter(complex_condition)  # Expensive filter
                       .cache())  # Cache here
        
        # 3. Unpersist when done
        expensive_df.unpersist()
        
        return expensive_df, processed_df
    
    # Advanced caching patterns
    def advanced_caching_patterns(spark):
        """Advanced caching patterns for complex pipelines"""
        
        # Pattern 1: Checkpoint for iterative algorithms
        def iterative_algorithm_caching(df):
            spark.sparkContext.setCheckpointDir("/tmp/checkpoints")
            
            current = df
            for i in range(10):  # Iterative algorithm
                current = current.withColumn("iteration", lit(i))
                
                if i % 3 == 0:  # Checkpoint every 3 iterations
                    current.checkpoint()
                    current.cache()
                
                # Some complex transformation
                current = current.withColumn("value", col("value") * 1.1)
            
            return current
        
        # Pattern 2: Multi-level caching
        def multi_level_caching(raw_df):
            # Level 1: Raw data (disk only, large volume)
            raw_df.persist(StorageLevel.DISK_ONLY)
            
            # Level 2: Cleaned data (memory and disk, medium volume)
            cleaned_df = raw_df.filter(col("value").isNotNull()).cache()
            
            # Level 3: Aggregated data (memory only, small volume)
            aggregated_df = (cleaned_df
                           .groupBy("category")
                           .agg(sum("value"))
                           .persist(StorageLevel.MEMORY_ONLY))
            
            return raw_df, cleaned_df, aggregated_df
        
        return iterative_algorithm_caching, multi_level_caching
    
    return storage_levels, choose_storage_level, caching_best_practices, advanced_caching_patterns
```

### Memory Management

```python
def memory_management_optimization(spark):
    """Memory management optimization techniques"""
    
    # Memory tuning parameters
    memory_tuning = {
        'spark.executor.memory': '8g',
        'spark.executor.memoryOffHeap.enabled': 'true',
        'spark.executor.memoryOffHeap.size': '2g',
        'spark.serializer': 'org.apache.spark.serializer.KryoSerializer',
        'spark.sql.adaptive.enabled': 'true',
        'spark.sql.adaptive.skewJoin.enabled': 'true'
    }
    
    # Garbage collection tuning
    gc_tuning = {
        'spark.executor.extraJavaOptions': 
        '-XX:+UseG1GC -XX:+UnlockDiagnosticVMOptions -XX:+G1PrintRegionRememberSetInfo '
        '-XX:+PrintGC -XX:+PrintGCDetails -XX:+PrintGCTimeStamps -XX:+PrintGCApplicationStoppedTime'
    }
    
    # Memory usage monitoring
    def monitor_memory_usage(df):
        """Monitor memory usage patterns"""
        
        # Check DataFrame size in memory
        df.cache()
        df.count()  # Trigger caching
        
        # Access Spark UI or storage tab to see:
        memory_metrics = {
            'size_in_memory': 'Size of DataFrame in memory',
            'size_on_disk': 'Size if spilled to disk',
            'fraction_cached': 'Percentage of data cached in memory'
        }
        
        return memory_metrics
    
    # Memory optimization techniques
    def memory_optimization_techniques():
        """Techniques to optimize memory usage"""
        
        techniques = {
            'use_appropriate_data_types': 'Use smaller data types (int vs long)',
            'avoid_unnecessary_columns': 'Select only needed columns',
            'use_columnar_formats': 'Parquet is more memory efficient than JSON',
            'optimize_string_columns': 'Consider dictionary encoding for repeated strings',
            'partition_appropriately': 'Right-size partitions to avoid memory pressure',
            'use_off_heap_storage': 'Enable off-heap storage for large datasets'
        }
        
        return techniques
    
    return memory_tuning, gc_tuning, monitor_memory_usage, memory_optimization_techniques
```

## ⚡ Join Optimization

### Join Strategies

```python
def join_optimization_strategies(spark):
    """Comprehensive join optimization strategies"""
    
    # Sample data for join optimization
    large_df = spark.range(1000000).toDF("id").withColumn("large_value", col("id") * 2)
    small_df = spark.range(100).toDF("id").withColumn("small_value", col("id") * 3)
    medium_df = spark.range(50000).toDF("id").withColumn("medium_value", col("id") * 4)
    
    # Join strategy 1: Broadcast Hash Join
    def broadcast_hash_join():
        """Use broadcast join for small tables"""
        from pyspark.sql.functions import broadcast
        
        # Automatic broadcast (if table < spark.sql.autoBroadcastJoinThreshold)
        auto_broadcast = large_df.join(small_df, "id")
        
        # Explicit broadcast hint
        explicit_broadcast = large_df.join(broadcast(small_df), "id")
        
        # Configure broadcast threshold
        spark.conf.set("spark.sql.autoBroadcastJoinThreshold", "100MB")
        
        return auto_broadcast, explicit_broadcast
    
    # Join strategy 2: Sort-Merge Join
    def sort_merge_join():
        """Optimize sort-merge joins"""
        
        # Pre-sort and partition data on join key
        large_sorted = large_df.repartition(10, "id").sortWithinPartitions("id")
        medium_sorted = medium_df.repartition(10, "id").sortWithinPartitions("id")
        
        # Sort-merge join will be efficient
        result = large_sorted.join(medium_sorted, "id")
        
        return result
    
    # Join strategy 3: Bucketed Tables
    def bucketed_tables_join():
        """Use bucketed tables for repeated joins"""
        
        # Write data with bucketing
        (large_df
         .write
         .mode("overwrite")
         .bucketBy(10, "id")
         .saveAsTable("large_bucketed"))
        
        (medium_df
         .write
         .mode("overwrite")
         .bucketBy(10, "id")
         .saveAsTable("medium_bucketed"))
        
        # Read bucketed tables
        large_bucketed = spark.table("large_bucketed")
        medium_bucketed = spark.table("medium_bucketed")
        
        # Join will use bucket-aware strategy
        result = large_bucketed.join(medium_bucketed, "id")
        
        return result
    
    # Join strategy 4: Partitioned Tables
    def partitioned_tables_join():
        """Optimize joins with partitioned tables"""
        
        # Add partition column
        large_partitioned = large_df.withColumn("year", lit(2024))
        medium_partitioned = medium_df.withColumn("year", lit(2024))
        
        # Write with partitioning
        (large_partitioned
         .write
         .mode("overwrite")
         .partitionBy("year")
         .parquet("/path/to/large_partitioned"))
        
        (medium_partitioned
         .write
         .mode("overwrite")
         .partitionBy("year")
         .parquet("/path/to/medium_partitioned"))
        
        # Read with partition pruning
        large_2024 = spark.read.parquet("/path/to/large_partitioned").filter(col("year") == 2024)
        medium_2024 = spark.read.parquet("/path/to/medium_partitioned").filter(col("year") == 2024)
        
        result = large_2024.join(medium_2024, "id")
        
        return result
    
    return broadcast_hash_join, sort_merge_join, bucketed_tables_join, partitioned_tables_join

def join_performance_analysis(spark):
    """Analyze and optimize join performance"""
    
    # Join performance metrics
    def analyze_join_performance(df):
        """Analyze join performance characteristics"""
        
        # Get execution plan
        df.explain(mode="cost")
        
        # Check for:
        performance_indicators = {
            'join_type': 'BroadcastHashJoin vs SortMergeJoin',
            'data_size': 'Input data sizes',
            'shuffle_operations': 'Amount of data shuffled',
            'partition_pruning': 'Partitions eliminated',
            'predicate_pushdown': 'Filters pushed to storage'
        }
        
        return performance_indicators
    
    # Common join anti-patterns
    def join_anti_patterns():
        """Common join anti-patterns to avoid"""
        
        anti_patterns = {
            'cartesian_product': 'Avoid joins without proper conditions',
            'unfiltered_large_tables': 'Filter before joining when possible',
            'wrong_join_order': 'Join smaller tables first',
            'skewed_join_keys': 'Handle data skew in join keys',
            'unnecessary_columns': 'Select only needed columns before join'
        }
        
        return anti_patterns
    
    # Join optimization checklist
    def join_optimization_checklist():
        """Checklist for join optimization"""
        
        checklist = [
            'Filter data before joining',
            'Select only necessary columns',
            'Use broadcast hints for small tables',
            'Partition data on join keys',
            'Handle data skew appropriately',
            'Choose optimal join algorithms',
            'Monitor shuffle operations',
            'Use bucketing for repeated joins'
        ]
        
        return checklist
    
    return analyze_join_performance, join_anti_patterns, join_optimization_checklist
```

## 📡 Broadcast Variables and Accumulators

### Broadcast Variables

```python
def broadcast_variables_optimization(spark):
    """Optimize using broadcast variables"""
    
    # Example: Large lookup table
    lookup_data = {f"key_{i}": f"value_{i}" for i in range(10000)}
    
    # Without broadcast (inefficient)
    def without_broadcast(df):
        def lookup_function(key):
            return lookup_data.get(key, "not_found")
        
        from pyspark.sql.functions import udf
        lookup_udf = udf(lookup_function, StringType())
        
        # lookup_data is serialized to each task
        result = df.withColumn("lookup_value", lookup_udf(col("key")))
        return result
    
    # With broadcast (efficient)
    def with_broadcast(df):
        # Broadcast the lookup table once
        broadcast_lookup = spark.sparkContext.broadcast(lookup_data)
        
        def lookup_function_broadcast(key):
            return broadcast_lookup.value.get(key, "not_found")
        
        from pyspark.sql.functions import udf
        lookup_udf_broadcast = udf(lookup_function_broadcast, StringType())
        
        result = df.withColumn("lookup_value", lookup_udf_broadcast(col("key")))
        
        # Clean up broadcast variable when done
        # broadcast_lookup.unpersist()
        
        return result
    
    # Advanced broadcast patterns
    def advanced_broadcast_patterns():
        """Advanced broadcast variable patterns"""
        
        # Pattern 1: Configuration broadcast
        config = {
            "threshold": 100,
            "multiplier": 2.5,
            "categories": ["A", "B", "C"]
        }
        broadcast_config = spark.sparkContext.broadcast(config)
        
        # Pattern 2: Model broadcast (ML models)
        # trained_model = load_ml_model()
        # broadcast_model = spark.sparkContext.broadcast(trained_model)
        
        # Pattern 3: Large reference data
        reference_df = spark.read.parquet("/path/to/reference/data")
        reference_dict = {row.key: row.value for row in reference_df.collect()}
        broadcast_reference = spark.sparkContext.broadcast(reference_dict)
        
        return broadcast_config, broadcast_reference
    
    return without_broadcast, with_broadcast, advanced_broadcast_patterns

def accumulators_for_monitoring(spark):
    """Use accumulators for monitoring and metrics"""
    
    # Basic accumulators
    def basic_accumulators(df):
        # Create accumulators
        error_count = spark.sparkContext.accumulator(0)
        processed_count = spark.sparkContext.accumulator(0)
        sum_accumulator = spark.sparkContext.accumulator(0.0)
        
        def process_row(row):
            try:
                processed_count.add(1)
                
                # Some processing logic
                if row.value < 0:
                    error_count.add(1)
                    return None
                
                sum_accumulator.add(row.value)
                return row
                
            except Exception as e:
                error_count.add(1)
                return None
        
        # Apply processing
        processed_rdd = df.rdd.map(process_row).filter(lambda x: x is not None)
        result_df = spark.createDataFrame(processed_rdd, df.schema)
        
        # Trigger action to execute
        result_count = result_df.count()
        
        # Access accumulator values
        print(f"Processed: {processed_count.value}")
        print(f"Errors: {error_count.value}")
        print(f"Sum: {sum_accumulator.value}")
        
        return result_df
    
    # Custom accumulators
    def custom_accumulators():
        """Create custom accumulators for complex metrics"""
        
        from pyspark.util import AccumulatorParam
        
        class DictAccumulatorParam(AccumulatorParam):
            def zero(self, value):
                return {}
            
            def addInPlace(self, dict1, dict2):
                for key, val in dict2.items():
                    dict1[key] = dict1.get(key, 0) + val
                return dict1
        
        # Use custom accumulator
        metrics_accumulator = spark.sparkContext.accumulator({}, DictAccumulatorParam())
        
        def track_metrics(row):
            category = row.category
            metrics_accumulator.add({category: 1})
            return row
        
        # Example usage would require an RDD operation
        return DictAccumulatorParam, metrics_accumulator
    
    return basic_accumulators, custom_accumulators
```

## 🔍 Monitoring and Debugging

### Spark UI Analysis

```python
def spark_ui_monitoring(spark):
    """Comprehensive Spark UI monitoring guide"""
    
    monitoring_guide = {
        'jobs_tab': {
            'description': 'High-level job execution information',
            'key_metrics': [
                'Job duration',
                'Number of stages',
                'Number of tasks',
                'Input/Output data size'
            ]
        },
        'stages_tab': {
            'description': 'Detailed stage execution information',
            'key_metrics': [
                'Stage duration',
                'Task distribution',
                'Shuffle read/write',
                'Input/Output size per stage'
            ]
        },
        'storage_tab': {
            'description': 'RDD/DataFrame storage information',
            'key_metrics': [
                'Cached RDDs/DataFrames',
                'Memory usage',
                'Disk usage',
                'Storage level'
            ]
        },
        'environment_tab': {
            'description': 'Spark configuration and environment',
            'key_metrics': [
                'Spark properties',
                'System properties',
                'Classpath entries'
            ]
        },
        'executors_tab': {
            'description': 'Executor resource utilization',
            'key_metrics': [
                'Memory usage per executor',
                'GC time',
                'Task failures',
                'Active tasks'
            ]
        },
        'sql_tab': {
            'description': 'SQL query execution plans',
            'key_metrics': [
                'Query duration',
                'Physical/Logical plans',
                'Query execution graph'
            ]
        }
    }
    
    # Performance warning signs
    warning_signs = {
        'data_skew': 'Tasks in same stage with very different durations',
        'memory_pressure': 'High GC time (>10% of task time)',
        'shuffle_spill': 'Large shuffle spill (memory) and shuffle spill (disk)',
        'task_failures': 'Tasks failing and retrying',
        'executor_lost': 'Executors being removed due to failures',
        'small_files': 'Many small input files',
        'broadcast_timeout': 'Broadcast join timeouts'
    }
    
    return monitoring_guide, warning_signs

def debugging_techniques(spark):
    """Advanced debugging techniques for Spark applications"""
    
    # Debugging slow jobs
    def debug_slow_jobs():
        """Systematic approach to debug slow Spark jobs"""
        
        debugging_steps = [
            '1. Check Spark UI for stage duration distribution',
            '2. Identify longest-running stages',
            '3. Analyze task duration within slow stages',
            '4. Check for data skew in task durations',
            '5. Examine shuffle operations and data movement',
            '6. Review GC patterns and memory usage',
            '7. Analyze input data distribution',
            '8. Check for join strategy optimizations'
        ]
        
        return debugging_steps
    
    # Debugging memory issues
    def debug_memory_issues():
        """Debug OOM and memory-related issues"""
        
        memory_debugging = {
            'driver_oom': [
                'Check spark.driver.memory setting',
                'Avoid large collect() operations',
                'Use takeOrdered() instead of orderBy().collect()',
                'Increase spark.driver.maxResultSize'
            ],
            'executor_oom': [
                'Check spark.executor.memory setting',
                'Analyze partition sizes',
                'Use appropriate storage levels',
                'Check for memory leaks in UDFs'
            ],
            'shuffle_oom': [
                'Increase spark.sql.shuffle.partitions',
                'Handle data skew',
                'Increase executor memory',
                'Use disk-based storage levels'
            ]
        }
        
        return memory_debugging
    
    # Debugging data skew
    def debug_data_skew(df):
        """Debug and identify data skew"""
        
        # Check key distribution
        key_distribution = (df
                           .groupBy("key")
                           .count()
                           .orderBy(desc("count")))
        
        # Statistical analysis
        stats = key_distribution.agg(
            avg("count").alias("avg_count"),
            stddev("count").alias("stddev_count"),
            max("count").alias("max_count"),
            min("count").alias("min_count")
        ).collect()[0]
        
        # Skew detection
        skew_ratio = stats.max_count / stats.avg_count
        coefficient_variation = stats.stddev_count / stats.avg_count
        
        skew_analysis = {
            'is_skewed': skew_ratio > 10 or coefficient_variation > 2,
            'skew_ratio': skew_ratio,
            'coefficient_variation': coefficient_variation,
            'top_keys': key_distribution.limit(10).collect()
        }
        
        return skew_analysis
    
    return debug_slow_jobs, debug_memory_issues, debug_data_skew
```

## 💻 Practice Problems

### Problem 1: Performance Tuning Challenge

```python
def performance_tuning_challenge(spark):
    """Comprehensive performance tuning exercise"""
    
    # Simulate a slow, problematic Spark job
    def create_problematic_job():
        """Create a job with multiple performance issues"""
        
        # Issue 1: Small files problem
        small_files_df = spark.read.json("/path/to/many/small/files/*")
        
        # Issue 2: Unnecessary wide transformation
        processed_df = (small_files_df
                       .repartition(1000)  # Too many partitions
                       .filter(col("amount") > 0)
                       .select("*")  # Select all columns unnecessarily
                       .distinct()  # Expensive distinct operation
                       .repartition(col("category")))  # Another repartition
        
        # Issue 3: Inefficient join
        lookup_df = spark.read.parquet("/path/to/large/lookup/table")
        joined_df = processed_df.join(lookup_df, "id")  # No broadcast hint
        
        # Issue 4: Multiple actions on same DataFrame
        count1 = joined_df.count()
        sum_amount = joined_df.agg(sum("amount")).collect()
        max_date = joined_df.agg(max("date")).collect()
        
        return joined_df, count1, sum_amount, max_date
    
    def optimize_problematic_job():
        """Optimized version of the problematic job"""
        
        # Solution 1: Coalesce small files
        small_files_df = (spark.read.json("/path/to/many/small/files/*")
                         .coalesce(spark.sparkContext.defaultParallelism * 2))
        
        # Solution 2: Optimize transformations
        processed_df = (small_files_df
                       .filter(col("amount") > 0)  # Filter early
                       .select("id", "category", "amount", "date")  # Select only needed columns
                       .dropDuplicates()  # More efficient than distinct
                       .repartition(col("category")))  # Single strategic repartition
        
        # Solution 3: Efficient join with broadcast
        lookup_df = spark.read.parquet("/path/to/large/lookup/table")
        
        # Check lookup table size and use broadcast if appropriate
        if lookup_df.count() < 100000:  # Broadcast threshold
            joined_df = processed_df.join(broadcast(lookup_df), "id")
        else:
            # Optimize large table join
            joined_df = (processed_df
                        .repartition(col("id"))
                        .join(lookup_df.repartition(col("id")), "id"))
        
        # Solution 4: Cache and single action
        joined_df.cache()
        
        # Compute all metrics in single pass
        metrics = joined_df.agg(
            count("*").alias("total_count"),
            sum("amount").alias("total_amount"),
            max("date").alias("max_date")
        ).collect()[0]
        
        joined_df.unpersist()
        
        return joined_df, metrics
    
    return create_problematic_job, optimize_problematic_job
```

### Problem 2: Data Skew Resolution

```python
def data_skew_resolution_exercise(spark):
    """Practical data skew resolution exercise"""
    
    # Create heavily skewed dataset
    def create_skewed_dataset():
        import random
        
        # 90% of data belongs to top 10 keys
        skewed_data = []
        popular_keys = [f"popular_{i}" for i in range(10)]
        
        # Generate 1M records
        for i in range(1000000):
            if random.random() < 0.9:  # 90% popular keys
                key = random.choice(popular_keys)
            else:  # 10% other keys
                key = f"other_{random.randint(1, 100000)}"
            
            value = random.randint(1, 1000)
            skewed_data.append((key, value, f"data_{i}"))
        
        df = spark.createDataFrame(skewed_data, ["key", "value", "data"])
        return df
    
    # Problem: Slow aggregation due to skew
    def slow_aggregation(df):
        """Slow aggregation suffering from data skew"""
        
        result = (df
                 .groupBy("key")
                 .agg(
                     sum("value").alias("total_value"),
                     count("*").alias("record_count"),
                     avg("value").alias("avg_value")
                 )
                 .orderBy(desc("record_count")))
        
        return result
    
    # Solution 1: Salting technique
    def salted_aggregation(df):
        """Resolve skew using salting technique"""
        
        salt_factor = 20
        
        # Add salt to all keys
        salted_df = df.withColumn("salt", 
                                 (rand() * salt_factor).cast("int"))
        salted_df = salted_df.withColumn("salted_key", 
                                        concat(col("key"), lit("_"), col("salt")))
        
        # First level aggregation with salted keys
        first_agg = (salted_df
                    .groupBy("key", "salted_key")
                    .agg(
                        sum("value").alias("partial_sum"),
                        count("*").alias("partial_count")
                    ))
        
        # Second level aggregation to get final results
        final_result = (first_agg
                       .groupBy("key")
                       .agg(
                           sum("partial_sum").alias("total_value"),
                           sum("partial_count").alias("record_count"),
                           (sum("partial_sum") / sum("partial_count")).alias("avg_value")
                       )
                       .orderBy(desc("record_count")))
        
        return final_result
    
    # Solution 2: Separate popular keys
    def separate_popular_keys(df):
        """Handle popular keys separately"""
        
        # Identify popular keys (threshold-based)
        key_counts = df.groupBy("key").count()
        popular_threshold = 10000
        
        popular_keys_df = key_counts.filter(col("count") > popular_threshold)
        popular_keys_list = [row.key for row in popular_keys_df.collect()]
        
        # Broadcast popular keys list
        broadcast_popular_keys = spark.sparkContext.broadcast(set(popular_keys_list))
        
        # Split data
        popular_data = df.filter(col("key").isin(popular_keys_list))
        normal_data = df.filter(~col("key").isin(popular_keys_list))
        
        # Process normal data normally
        normal_result = (normal_data
                        .groupBy("key")
                        .agg(
                            sum("value").alias("total_value"),
                            count("*").alias("record_count"),
                            avg("value").alias("avg_value")
                        ))
        
        # Process popular data with salting
        popular_salted = popular_data.withColumn("salt", 
                                                (rand() * 10).cast("int"))
        
        popular_result = (popular_salted
                         .groupBy("key", "salt")
                         .agg(
                             sum("value").alias("partial_sum"),
                             count("*").alias("partial_count")
                         )
                         .groupBy("key")
                         .agg(
                             sum("partial_sum").alias("total_value"),
                             sum("partial_count").alias("record_count"),
                             (sum("partial_sum") / sum("partial_count")).alias("avg_value")
                         ))
        
        # Union results
        final_result = normal_result.union(popular_result)
        
        return final_result
    
    return create_skewed_dataset, slow_aggregation, salted_aggregation, separate_popular_keys
```

### Problem 3: Memory Optimization Challenge

```python
def memory_optimization_challenge(spark):
    """Memory optimization practical challenge"""
    
    # Memory-intensive operations
    def memory_intensive_operations():
        """Operations that can cause memory issues"""
        
        # Large DataFrame with many columns
        large_df = spark.range(10000000).toDF("id")
        for i in range(100):  # Add many columns
            large_df = large_df.withColumn(f"col_{i}", col("id") * i)
        
        # Memory issue 1: Large collect operation
        def problematic_collect():
            all_data = large_df.collect()  # Brings all data to driver
            return len(all_data)
        
        # Memory issue 2: Caching without storage level consideration
        def problematic_caching():
            cached_df = large_df.cache()  # Uses MEMORY_ONLY by default
            cached_df.count()  # May cause OOM if data doesn't fit
            return cached_df
        
        # Memory issue 3: Cross join creating cartesian product
        def problematic_join():
            small_df = spark.range(1000).toDF("id")
            cartesian = large_df.crossJoin(small_df)  # Huge result set
            return cartesian.count()
        
        return problematic_collect, problematic_caching, problematic_join
    
    def optimize_memory_usage():
        """Optimized versions of memory-intensive operations"""
        
        large_df = spark.range(10000000).toDF("id")
        for i in range(100):
            large_df = large_df.withColumn(f"col_{i}", col("id") * i)
        
        # Solution 1: Use takeOrdered instead of collect
        def optimized_collect():
            sample_data = large_df.takeOrdered(1000, "id")  # Limited data to driver
            return len(sample_data)
        
        # Solution 2: Appropriate storage level for caching
        def optimized_caching():
            # Use MEMORY_AND_DISK_SER for large DataFrames
            cached_df = large_df.persist(StorageLevel.MEMORY_AND_DISK_SER)
            cached_df.count()
            return cached_df
        
        # Solution 3: Proper join with conditions
        def optimized_join():
            small_df = spark.range(1000).toDF("small_id")
            # Use proper join condition
            proper_join = large_df.join(small_df, 
                                       large_df.id == small_df.small_id, 
                                       "inner")
            return proper_join.count()
        
        # Additional optimization: Column pruning
        def column_pruning():
            # Select only necessary columns early
            pruned_df = large_df.select("id", "col_1", "col_2", "col_5")
            return pruned_df
        
        # Additional optimization: Data type optimization
        def optimize_data_types():
            # Use appropriate data types
            optimized_df = (large_df
                           .withColumn("id", col("id").cast("int"))  # Use int instead of long
                           .select("id", "col_1", "col_2"))  # Select subset
            return optimized_df
        
        return (optimized_collect, optimized_caching, optimized_join, 
                column_pruning, optimize_data_types)
    
    return memory_intensive_operations, optimize_memory_usage
```

## 🎯 Interview Questions

### Performance Optimization Questions

**Q1: How would you optimize a Spark job that's running slowly due to data skew?**

**Answer:**
```python
def handle_data_skew_interview_answer():
    """Comprehensive approach to handle data skew"""
    
    approach = {
        '1_identify_skew': [
            'Check task duration distribution in Spark UI',
            'Analyze key distribution with groupBy().count()',
            'Look for tasks taking much longer than others'
        ],
        
        '2_salting_technique': [
            'Add random salt to skewed keys',
            'Perform two-stage aggregation',
            'First aggregate with salted keys, then final aggregation'
        ],
        
        '3_isolated_broadcast': [
            'Separate highly skewed keys',
            'Process them with broadcast join',
            'Union with normally processed data'
        ],
        
        '4_custom_partitioning': [
            'Implement custom partitioner',
            'Distribute skewed keys across multiple partitions',
            'Balance load more evenly'
        ]
    }
    
    # Example implementation
    def salting_example(df):
        salt_factor = 10
        
        # Add salt
        salted = df.withColumn("salted_key", 
                              concat(col("key"), lit("_"), 
                                    (rand() * salt_factor).cast("int")))
        
        # Two-stage aggregation
        stage1 = salted.groupBy("key", "salted_key").agg(sum("value").alias("partial_sum"))
        stage2 = stage1.groupBy("key").agg(sum("partial_sum").alias("final_sum"))
        
        return stage2
    
    return approach, salting_example
```

**Q2: Explain your approach to optimize join performance in Spark.**

**Answer:**
```python
def join_optimization_interview_answer():
    """Systematic approach to join optimization"""
    
    optimization_strategy = {
        '1_analyze_data_sizes': [
            'Identify small tables (< 100MB) for broadcast joins',
            'Check data distribution and skew',
            'Estimate shuffle cost vs broadcast cost'
        ],
        
        '2_choose_join_strategy': [
            'Broadcast Hash Join: Small table + large table',
            'Sort-Merge Join: Two large tables',
            'Hash Join: Medium-sized tables'
        ],
        
        '3_optimize_data_layout': [
            'Partition tables on join keys',
            'Use bucketing for repeated joins',
            'Co-locate related data'
        ],
        
        '4_preprocess_data': [
            'Filter early to reduce data size',
            'Select only necessary columns',
            'Handle null values appropriately'
        ]
    }
    
    # Example optimization
    def optimize_join_example(large_df, small_df):
        # Check if small table qualifies for broadcast
        small_size_mb = small_df.rdd.map(lambda row: len(str(row))).sum() / (1024 * 1024)
        
        if small_size_mb < 100:
            # Use broadcast join
            result = large_df.join(broadcast(small_df), "join_key")
        else:
            # Optimize for sort-merge join
            large_partitioned = large_df.repartition("join_key")
            small_partitioned = small_df.repartition("join_key")
            result = large_partitioned.join(small_partitioned, "join_key")
        
        return result
    
    return optimization_strategy, optimize_join_example
```

**Q3: How do you choose the right caching strategy for different scenarios?**

**Answer:**
```python
def caching_strategy_interview_answer():
    """Decision framework for caching strategies"""
    
    decision_framework = {
        'MEMORY_ONLY': [
            'Small datasets that fit comfortably in memory',
            'Fast recomputation if evicted',
            'High access frequency'
        ],
        
        'MEMORY_AND_DISK': [
            'Medium to large datasets',
            'Expensive recomputation',
            'Memory might not be sufficient'
        ],
        
        'MEMORY_ONLY_SER': [
            'Large datasets with limited memory',
            'CPU cycles available for deserialization',
            'Space efficiency important'
        ],
        
        'DISK_ONLY': [
            'Very large datasets',
            'Limited memory available',
            'Still faster than recomputation'
        ]
    }
    
    def choose_storage_level(dataset_characteristics):
        size_gb = dataset_characteristics['size_gb']
        memory_gb = dataset_characteristics['available_memory_gb']
        recompute_cost = dataset_characteristics['recompute_cost']  # 'low', 'medium', 'high'
        access_frequency = dataset_characteristics['access_frequency']  # 'low', 'medium', 'high'
        
        if size_gb < memory_gb * 0.3:
            return StorageLevel.MEMORY_ONLY
        elif size_gb < memory_gb * 0.7 and recompute_cost == 'high':
            return StorageLevel.MEMORY_AND_DISK
        elif size_gb < memory_gb and access_frequency == 'high':
            return StorageLevel.MEMORY_ONLY_SER
        else:
            return StorageLevel.MEMORY_AND_DISK_SER
    
    return decision_framework, choose_storage_level
```

## ✅ Daily Practice Checklist

### Day 47 (Weekend - 4 hours)
- [ ] Study Spark performance fundamentals (1 hour)
- [ ] Practice partitioning and data skew handling (1 hour)
- [ ] Implement caching optimization strategies (1 hour)
- [ ] Complete join optimization exercises (1 hour)
- [ ] Analyze Spark UI for performance bottlenecks
- [ ] Practice memory optimization techniques

## 🚀 Next Steps

After mastering performance optimization, you'll move on to:
1. **Real-world Applications** - Streaming and production systems
2. **Production Best Practices** - Deployment and monitoring

## 📖 Additional Resources

### Essential Reading
- [Spark Performance Tuning Guide](https://spark.apache.org/docs/latest/tuning.html)
- [Spark Configuration Guide](https://spark.apache.org/docs/latest/configuration.html)
- [DataBricks Performance Tuning](https://docs.databricks.com/performance/index.html)

### Tools and Utilities
- [Spark History Server](https://spark.apache.org/docs/latest/monitoring.html#viewing-after-the-fact)
- [Spark UI](https://spark.apache.org/docs/latest/web-ui.html)
- [Ganglia Monitoring](http://ganglia.sourceforge.net/) - Cluster monitoring

---
**Next Topic:** [Real-world Applications](04_Real_World_Applications.md)
