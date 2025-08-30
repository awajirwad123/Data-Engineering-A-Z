# Real-world Applications (Days 48-49)

## 🎯 Learning Objectives
- Master Structured Streaming for real-time processing
- Learn integration with external systems (Kafka, databases, cloud storage)
- Understand production deployment patterns and best practices
- Practice building end-to-end data pipelines
- Design scalable streaming and batch architectures

## 🌊 Structured Streaming

### Streaming Fundamentals

```python
"""
Structured Streaming Concepts:
1. Unbounded Table: Stream as an infinite table
2. Triggers: When to process new data
3. Output Modes: How to write results (append, complete, update)
4. Watermarks: Handle late data
5. State Management: Maintain aggregations across batches
"""

from pyspark.sql import SparkSession
from pyspark.sql.functions import *
from pyspark.sql.types import *

def streaming_fundamentals(spark):
    """Basic structured streaming concepts"""
    
    # Define schema for streaming data
    schema = StructType([
        StructField("timestamp", TimestampType(), True),
        StructField("user_id", StringType(), True),
        StructField("event_type", StringType(), True),
        StructField("value", DoubleType(), True)
    ])
    
    # Read from file stream (for testing)
    streaming_df = (spark
                   .readStream
                   .format("json")
                   .schema(schema)
                   .option("path", "/path/to/streaming/data")
                   .load())
    
    # Basic transformations
    processed_df = (streaming_df
                   .filter(col("value") > 0)
                   .withColumn("hour", hour(col("timestamp")))
                   .select("user_id", "event_type", "value", "hour"))
    
    # Output stream
    query = (processed_df
            .writeStream
            .format("console")
            .outputMode("append")
            .trigger(processingTime="10 seconds")
            .start())
    
    return query

def streaming_aggregations(spark):
    """Streaming aggregations with windowing"""
    
    # Sample streaming data
    schema = StructType([
        StructField("timestamp", TimestampType(), True),
        StructField("user_id", StringType(), True),
        StructField("product_id", StringType(), True),
        StructField("price", DoubleType(), True),
        StructField("quantity", IntegerType(), True)
    ])
    
    sales_stream = (spark
                   .readStream
                   .format("json")
                   .schema(schema)
                   .option("path", "/streaming/sales")
                   .load())
    
    # Windowed aggregations
    windowed_sales = (sales_stream
                     .withWatermark("timestamp", "10 minutes")
                     .groupBy(
                         window(col("timestamp"), "5 minutes", "1 minute"),
                         col("product_id")
                     )
                     .agg(
                         sum(col("price") * col("quantity")).alias("revenue"),
                         count("*").alias("transaction_count"),
                         countDistinct("user_id").alias("unique_customers")
                     )
                     .select(
                         col("window.start").alias("window_start"),
                         col("window.end").alias("window_end"),
                         col("product_id"),
                         col("revenue"),
                         col("transaction_count"),
                         col("unique_customers")
                     ))
    
    # Output to multiple sinks
    console_query = (windowed_sales
                    .writeStream
                    .format("console")
                    .outputMode("update")
                    .trigger(processingTime="30 seconds")
                    .option("truncate", False)
                    .start())
    
    # Parquet output for historical analysis
    parquet_query = (windowed_sales
                    .writeStream
                    .format("parquet")
                    .outputMode("append")
                    .option("path", "/output/windowed_sales")
                    .option("checkpointLocation", "/checkpoints/windowed_sales")
                    .trigger(processingTime="1 minute")
                    .start())
    
    return console_query, parquet_query
```

### Kafka Integration

```python
def kafka_streaming_integration(spark):
    """Complete Kafka streaming integration"""
    
    # Read from Kafka
    def read_from_kafka():
        """Read streaming data from Kafka"""
        
        kafka_df = (spark
                   .readStream
                   .format("kafka")
                   .option("kafka.bootstrap.servers", "localhost:9092")
                   .option("subscribe", "user_events,product_events")
                   .option("startingOffsets", "latest")
                   .option("failOnDataLoss", "false")
                   .load())
        
        # Kafka DataFrame schema
        # key: binary, value: binary, topic: string, partition: int, offset: long, timestamp: timestamp
        
        return kafka_df
    
    # Parse Kafka messages
    def parse_kafka_messages(kafka_df):
        """Parse JSON messages from Kafka"""
        
        # Define schemas for different topics
        user_event_schema = StructType([
            StructField("user_id", StringType(), True),
            StructField("event_type", StringType(), True),
            StructField("timestamp", TimestampType(), True),
            StructField("properties", MapType(StringType(), StringType()), True)
        ])
        
        product_event_schema = StructType([
            StructField("product_id", StringType(), True),
            StructField("action", StringType(), True),
            StructField("user_id", StringType(), True),
            StructField("timestamp", TimestampType(), True),
            StructField("metadata", MapType(StringType(), StringType()), True)
        ])
        
        # Parse based on topic
        parsed_df = (kafka_df
                    .select(
                        col("topic"),
                        col("partition"),
                        col("offset"),
                        col("timestamp").alias("kafka_timestamp"),
                        col("value").cast("string").alias("json_value")
                    )
                    .withColumn("parsed_data",
                               when(col("topic") == "user_events",
                                   from_json(col("json_value"), user_event_schema))
                               .when(col("topic") == "product_events",
                                   from_json(col("json_value"), product_event_schema))
                               .otherwise(lit(None)))
                    .filter(col("parsed_data").isNotNull())
                    .select("topic", "partition", "offset", "kafka_timestamp", "parsed_data.*"))
        
        return parsed_df
    
    # Write to Kafka
    def write_to_kafka(processed_df):
        """Write processed results back to Kafka"""
        
        # Convert DataFrame to Kafka format
        kafka_output = (processed_df
                       .select(
                           col("user_id").alias("key"),
                           to_json(struct(col("*"))).alias("value")
                       ))
        
        # Write to Kafka
        query = (kafka_output
                .writeStream
                .format("kafka")
                .option("kafka.bootstrap.servers", "localhost:9092")
                .option("topic", "processed_events")
                .option("checkpointLocation", "/checkpoints/kafka_output")
                .outputMode("append")
                .start())
        
        return query
    
    return read_from_kafka, parse_kafka_messages, write_to_kafka

def advanced_streaming_patterns(spark):
    """Advanced streaming patterns and use cases"""
    
    # Pattern 1: Stream-stream joins
    def stream_stream_join():
        """Join two streaming DataFrames"""
        
        # User activity stream
        user_schema = StructType([
            StructField("user_id", StringType(), True),
            StructField("activity", StringType(), True),
            StructField("timestamp", TimestampType(), True)
        ])
        
        user_stream = (spark
                      .readStream
                      .format("kafka")
                      .option("kafka.bootstrap.servers", "localhost:9092")
                      .option("subscribe", "user_activities")
                      .load()
                      .select(from_json(col("value").cast("string"), user_schema).alias("data"))
                      .select("data.*")
                      .withWatermark("timestamp", "10 minutes"))
        
        # Purchase stream
        purchase_schema = StructType([
            StructField("user_id", StringType(), True),
            StructField("product_id", StringType(), True),
            StructField("amount", DoubleType(), True),
            StructField("timestamp", TimestampType(), True)
        ])
        
        purchase_stream = (spark
                          .readStream
                          .format("kafka")
                          .option("kafka.bootstrap.servers", "localhost:9092")
                          .option("subscribe", "purchases")
                          .load()
                          .select(from_json(col("value").cast("string"), purchase_schema).alias("data"))
                          .select("data.*")
                          .withWatermark("timestamp", "10 minutes"))
        
        # Join streams within time window
        joined_stream = (user_stream
                        .join(purchase_stream,
                              expr("""
                                  user_id = user_id AND
                                  timestamp >= timestamp - interval 5 minutes AND
                                  timestamp <= timestamp + interval 5 minutes
                              """),
                              "inner"))
        
        return joined_stream
    
    # Pattern 2: Stream-static join
    def stream_static_join():
        """Join streaming data with static lookup table"""
        
        # Static product catalog
        product_catalog = spark.read.parquet("/static/product_catalog")
        
        # Streaming sales data
        sales_stream = (spark
                       .readStream
                       .format("json")
                       .option("path", "/streaming/sales")
                       .load())
        
        # Enrich streaming data with static data
        enriched_stream = (sales_stream
                          .join(product_catalog, "product_id", "left")
                          .select(
                              col("transaction_id"),
                              col("user_id"),
                              col("product_id"),
                              col("category"),
                              col("brand"),
                              col("price"),
                              col("quantity")
                          ))
        
        return enriched_stream
    
    # Pattern 3: Stateful operations
    def stateful_operations():
        """Maintain state across streaming batches"""
        
        # User session tracking
        def update_user_session(user_id, events, state):
            """Update user session state"""
            
            if state.exists():
                session_data = state.get()
                session_data['event_count'] += len(events)
                session_data['last_activity'] = max(event.timestamp for event in events)
            else:
                session_data = {
                    'user_id': user_id,
                    'session_start': min(event.timestamp for event in events),
                    'last_activity': max(event.timestamp for event in events),
                    'event_count': len(events)
                }
            
            state.update(session_data)
            return session_data
        
        # Example of stateful transformation would go here
        # Note: This is a conceptual example; actual implementation
        # would use mapGroupsWithState or flatMapGroupsWithState
        
        return update_user_session
    
    return stream_stream_join, stream_static_join, stateful_operations
```

## 🔗 External System Integration

### Database Integration

```python
def database_integration_patterns(spark):
    """Integration patterns with various databases"""
    
    # JDBC Database Integration
    def jdbc_integration():
        """Read from and write to JDBC databases"""
        
        # Database connection properties
        jdbc_properties = {
            "user": "username",
            "password": "password",
            "driver": "org.postgresql.Driver",
            "fetchsize": "10000",
            "batchsize": "10000"
        }
        
        # Read from database
        def read_from_database():
            jdbc_df = (spark.read
                      .format("jdbc")
                      .option("url", "jdbc:postgresql://localhost:5432/mydb")
                      .option("dbtable", "sales_data")
                      .option("numPartitions", "10")
                      .option("partitionColumn", "id")
                      .option("lowerBound", "1")
                      .option("upperBound", "1000000")
                      .options(**jdbc_properties)
                      .load())
            
            return jdbc_df
        
        # Write to database
        def write_to_database(df):
            (df.write
             .format("jdbc")
             .option("url", "jdbc:postgresql://localhost:5432/mydb")
             .option("dbtable", "processed_sales")
             .mode("append")
             .options(**jdbc_properties)
             .save())
        
        # Streaming write to database
        def streaming_write_to_database(streaming_df):
            def foreach_batch_function(df, epoch_id):
                # Custom logic for each batch
                df.write \
                  .format("jdbc") \
                  .option("url", "jdbc:postgresql://localhost:5432/mydb") \
                  .option("dbtable", "streaming_results") \
                  .mode("append") \
                  .options(**jdbc_properties) \
                  .save()
            
            query = (streaming_df
                    .writeStream
                    .foreachBatch(foreach_batch_function)
                    .outputMode("update")
                    .start())
            
            return query
        
        return read_from_database, write_to_database, streaming_write_to_database
    
    # NoSQL Database Integration
    def nosql_integration():
        """Integration with NoSQL databases"""
        
        # MongoDB integration
        def mongodb_integration():
            # Read from MongoDB
            mongo_df = (spark.read
                       .format("mongo")
                       .option("uri", "mongodb://localhost:27017/mydb.collection")
                       .load())
            
            # Write to MongoDB
            def write_to_mongodb(df):
                (df.write
                 .format("mongo")
                 .option("uri", "mongodb://localhost:27017/mydb.output_collection")
                 .mode("append")
                 .save())
            
            return mongo_df, write_to_mongodb
        
        # Cassandra integration
        def cassandra_integration():
            # Configuration
            spark.conf.set("spark.cassandra.connection.host", "localhost")
            
            # Read from Cassandra
            cassandra_df = (spark.read
                           .format("org.apache.spark.sql.cassandra")
                           .option("table", "sales")
                           .option("keyspace", "analytics")
                           .load())
            
            # Write to Cassandra
            def write_to_cassandra(df):
                (df.write
                 .format("org.apache.spark.sql.cassandra")
                 .option("table", "processed_sales")
                 .option("keyspace", "analytics")
                 .mode("append")
                 .save())
            
            return cassandra_df, write_to_cassandra
        
        return mongodb_integration, cassandra_integration
    
    return jdbc_integration, nosql_integration

def cloud_storage_integration(spark):
    """Integration with cloud storage systems"""
    
    # AWS S3 Integration
    def s3_integration():
        """AWS S3 integration patterns"""
        
        # Configure S3 access
        spark.conf.set("spark.hadoop.fs.s3a.impl", "org.apache.hadoop.fs.s3a.S3AFileSystem")
        spark.conf.set("spark.hadoop.fs.s3a.aws.credentials.provider", 
                      "org.apache.hadoop.fs.s3a.SimpleAWSCredentialsProvider")
        
        # Read from S3
        def read_from_s3():
            s3_df = (spark.read
                    .option("inferSchema", "true")
                    .option("header", "true")
                    .csv("s3a://my-bucket/data/sales/*.csv"))
            
            return s3_df
        
        # Write to S3 with partitioning
        def write_to_s3(df):
            (df.write
             .mode("overwrite")
             .partitionBy("year", "month")
             .parquet("s3a://my-bucket/processed/sales/"))
        
        # Streaming to S3
        def streaming_to_s3(streaming_df):
            query = (streaming_df
                    .writeStream
                    .format("parquet")
                    .option("path", "s3a://my-bucket/streaming/output/")
                    .option("checkpointLocation", "s3a://my-bucket/checkpoints/")
                    .partitionBy("date")
                    .outputMode("append")
                    .trigger(processingTime="5 minutes")
                    .start())
            
            return query
        
        return read_from_s3, write_to_s3, streaming_to_s3
    
    # Azure Data Lake Integration
    def azure_integration():
        """Azure Data Lake integration"""
        
        # Configure Azure access
        spark.conf.set("fs.azure.account.key.mystorageaccount.dfs.core.windows.net", 
                      "account_key")
        
        # Read from Azure Data Lake
        def read_from_adls():
            adls_df = (spark.read
                      .option("header", "true")
                      .csv("abfss://container@mystorageaccount.dfs.core.windows.net/data/"))
            
            return adls_df
        
        # Write to Azure Data Lake
        def write_to_adls(df):
            (df.write
             .mode("overwrite")
             .option("compression", "snappy")
             .parquet("abfss://container@mystorageaccount.dfs.core.windows.net/output/"))
        
        return read_from_adls, write_to_adls
    
    # Google Cloud Storage Integration
    def gcs_integration():
        """Google Cloud Storage integration"""
        
        # Read from GCS
        def read_from_gcs():
            gcs_df = (spark.read
                     .option("header", "true")
                     .csv("gs://my-bucket/data/*.csv"))
            
            return gcs_df
        
        # Write to GCS
        def write_to_gcs(df):
            (df.write
             .mode("overwrite")
             .parquet("gs://my-bucket/processed/"))
        
        return read_from_gcs, write_to_gcs
    
    return s3_integration, azure_integration, gcs_integration
```

## 🏭 Production Best Practices

### Deployment Patterns

```python
def production_deployment_patterns():
    """Production deployment patterns and best practices"""
    
    # Configuration management
    def configuration_management():
        """Best practices for configuration management"""
        
        # Environment-specific configurations
        configs = {
            'development': {
                'spark.executor.instances': '2',
                'spark.executor.cores': '2',
                'spark.executor.memory': '2g',
                'spark.sql.shuffle.partitions': '200'
            },
            'staging': {
                'spark.executor.instances': '10',
                'spark.executor.cores': '4',
                'spark.executor.memory': '8g',
                'spark.sql.shuffle.partitions': '400'
            },
            'production': {
                'spark.executor.instances': '50',
                'spark.executor.cores': '4',
                'spark.executor.memory': '16g',
                'spark.sql.shuffle.partitions': '800',
                'spark.sql.adaptive.enabled': 'true',
                'spark.sql.adaptive.coalescePartitions.enabled': 'true'
            }
        }
        
        # Secure configuration handling
        security_configs = {
            'spark.authenticate': 'true',
            'spark.network.crypto.enabled': 'true',
            'spark.io.encryption.enabled': 'true',
            'spark.ssl.enabled': 'true'
        }
        
        return configs, security_configs
    
    # Error handling and monitoring
    def error_handling_monitoring():
        """Production error handling and monitoring"""
        
        # Robust error handling
        def robust_streaming_query(spark):
            try:
                streaming_df = (spark
                               .readStream
                               .format("kafka")
                               .option("kafka.bootstrap.servers", "broker1:9092,broker2:9092")
                               .option("subscribe", "input_topic")
                               .option("failOnDataLoss", "false")  # Handle data loss gracefully
                               .option("maxOffsetsPerTrigger", "100000")  # Rate limiting
                               .load())
                
                processed_df = streaming_df.select(
                    from_json(col("value").cast("string"), schema).alias("data")
                ).select("data.*").filter(col("data").isNotNull())
                
                # Add error handling in processing
                def process_with_error_handling(df, epoch_id):
                    try:
                        # Processing logic
                        result = df.groupBy("category").count()
                        
                        # Write to multiple sinks for reliability
                        result.write.mode("append").parquet(f"/output/batch_{epoch_id}")
                        result.write.mode("append").saveAsTable("processed_counts")
                        
                    except Exception as e:
                        # Log error and continue
                        print(f"Error processing batch {epoch_id}: {str(e)}")
                        # Could write to error topic or dead letter queue
                
                query = (processed_df
                        .writeStream
                        .foreachBatch(process_with_error_handling)
                        .option("checkpointLocation", "/checkpoints/robust_query")
                        .start())
                
                return query
                
            except Exception as e:
                print(f"Failed to start streaming query: {str(e)}")
                # Implement retry logic or alerting
                return None
        
        # Monitoring setup
        def setup_monitoring():
            # Custom metrics
            metrics = {
                'processed_records_per_second': 'Rate of record processing',
                'error_rate': 'Percentage of failed records',
                'latency_p99': '99th percentile processing latency',
                'checkpoint_size': 'Size of streaming checkpoints'
            }
            
            # Health checks
            def health_check_endpoint():
                # Check if streaming queries are running
                # Check data freshness
                # Check system resources
                pass
            
            return metrics, health_check_endpoint
        
        return robust_streaming_query, setup_monitoring
    
    # Resource management
    def resource_management():
        """Production resource management strategies"""
        
        # Dynamic resource allocation
        dynamic_allocation_config = {
            'spark.dynamicAllocation.enabled': 'true',
            'spark.dynamicAllocation.minExecutors': '5',
            'spark.dynamicAllocation.maxExecutors': '100',
            'spark.dynamicAllocation.initialExecutors': '10',
            'spark.dynamicAllocation.executorIdleTimeout': '60s',
            'spark.dynamicAllocation.cachedExecutorIdleTimeout': '300s'
        }
        
        # Memory management
        memory_management_config = {
            'spark.executor.memoryOffHeap.enabled': 'true',
            'spark.executor.memoryOffHeap.size': '4g',
            'spark.sql.execution.arrow.pyspark.enabled': 'true',
            'spark.serializer': 'org.apache.spark.serializer.KryoSerializer'
        }
        
        return dynamic_allocation_config, memory_management_config
    
    return configuration_management, error_handling_monitoring, resource_management

def data_quality_and_governance():
    """Data quality and governance in production"""
    
    # Data validation
    def data_validation_framework(spark):
        """Comprehensive data validation framework"""
        
        from pyspark.sql.functions import isnan, isnull, col, count, when
        
        def validate_data_quality(df, validation_rules):
            """Validate DataFrame against quality rules"""
            
            quality_metrics = {}
            
            # Null checks
            for column in df.columns:
                null_count = df.filter(col(column).isNull() | isnan(col(column))).count()
                total_count = df.count()
                null_percentage = (null_count / total_count) * 100
                
                quality_metrics[f"{column}_null_percentage"] = null_percentage
                
                # Fail if null percentage exceeds threshold
                if null_percentage > validation_rules.get(f"{column}_max_null_pct", 5):
                    raise Exception(f"Column {column} has {null_percentage}% nulls, exceeding threshold")
            
            # Range checks for numeric columns
            numeric_columns = [f.name for f in df.schema.fields if f.dataType.typeName() in ['double', 'float', 'integer', 'long']]
            
            for column in numeric_columns:
                stats = df.select(min(column), max(column), avg(column)).collect()[0]
                
                quality_metrics[f"{column}_min"] = stats[0]
                quality_metrics[f"{column}_max"] = stats[1]
                quality_metrics[f"{column}_avg"] = stats[2]
                
                # Check ranges
                min_threshold = validation_rules.get(f"{column}_min_value")
                max_threshold = validation_rules.get(f"{column}_max_value")
                
                if min_threshold and stats[0] < min_threshold:
                    raise Exception(f"Column {column} min value {stats[0]} below threshold {min_threshold}")
                
                if max_threshold and stats[1] > max_threshold:
                    raise Exception(f"Column {column} max value {stats[1]} above threshold {max_threshold}")
            
            # Uniqueness checks
            for column in validation_rules.get('unique_columns', []):
                duplicate_count = df.count() - df.select(column).distinct().count()
                if duplicate_count > 0:
                    raise Exception(f"Column {column} has {duplicate_count} duplicates")
            
            return quality_metrics
        
        # Example usage
        validation_rules = {
            'price_max_null_pct': 1,
            'price_min_value': 0,
            'price_max_value': 10000,
            'unique_columns': ['transaction_id'],
            'quantity_min_value': 1
        }
        
        return validate_data_quality, validation_rules
    
    # Schema evolution
    def schema_evolution_management():
        """Handle schema evolution in production"""
        
        def evolve_schema_safely(old_df, new_schema):
            """Safely evolve DataFrame schema"""
            
            old_columns = set(old_df.columns)
            new_columns = set([field.name for field in new_schema.fields])
            
            # Add missing columns with default values
            for column in new_columns - old_columns:
                field = [f for f in new_schema.fields if f.name == column][0]
                default_value = get_default_value(field.dataType)
                old_df = old_df.withColumn(column, lit(default_value))
            
            # Remove deprecated columns
            columns_to_keep = [col for col in old_df.columns if col in new_columns]
            evolved_df = old_df.select(*columns_to_keep)
            
            return evolved_df
        
        def get_default_value(data_type):
            """Get default value for data type"""
            from pyspark.sql.types import StringType, IntegerType, DoubleType, BooleanType
            
            if isinstance(data_type, StringType):
                return ""
            elif isinstance(data_type, (IntegerType, DoubleType)):
                return 0
            elif isinstance(data_type, BooleanType):
                return False
            else:
                return None
        
        return evolve_schema_safely
    
    # Data lineage tracking
    def data_lineage_tracking():
        """Track data lineage in production"""
        
        def add_lineage_metadata(df, source_info):
            """Add lineage metadata to DataFrame"""
            
            lineage_df = (df
                         .withColumn("source_system", lit(source_info['system']))
                         .withColumn("source_table", lit(source_info['table']))
                         .withColumn("processing_timestamp", current_timestamp())
                         .withColumn("data_version", lit(source_info['version'])))
            
            return lineage_df
        
        def track_transformations(df, transformation_name):
            """Track transformation steps"""
            
            tracked_df = (df
                         .withColumn("last_transformation", lit(transformation_name))
                         .withColumn("transformation_timestamp", current_timestamp()))
            
            return tracked_df
        
        return add_lineage_metadata, track_transformations
    
    return data_validation_framework, schema_evolution_management, data_lineage_tracking
```

## 💻 Practice Problems

### Problem 1: Real-time Fraud Detection System

```python
def fraud_detection_system(spark):
    """Build a real-time fraud detection system"""
    
    # Transaction schema
    transaction_schema = StructType([
        StructField("transaction_id", StringType(), True),
        StructField("user_id", StringType(), True),
        StructField("merchant_id", StringType(), True),
        StructField("amount", DoubleType(), True),
        StructField("timestamp", TimestampType(), True),
        StructField("location", StringType(), True),
        StructField("card_type", StringType(), True)
    ])
    
    def setup_fraud_detection_pipeline():
        """Set up the fraud detection pipeline"""
        
        # Read transaction stream
        transactions = (spark
                       .readStream
                       .format("kafka")
                       .option("kafka.bootstrap.servers", "localhost:9092")
                       .option("subscribe", "transactions")
                       .load()
                       .select(from_json(col("value").cast("string"), transaction_schema).alias("data"))
                       .select("data.*")
                       .withWatermark("timestamp", "10 minutes"))
        
        # Load static data for enrichment
        user_profiles = spark.read.parquet("/static/user_profiles")
        merchant_profiles = spark.read.parquet("/static/merchant_profiles")
        
        # Enrich transactions
        enriched_transactions = (transactions
                               .join(user_profiles, "user_id", "left")
                               .join(merchant_profiles, "merchant_id", "left"))
        
        return enriched_transactions
    
    def fraud_rules_engine(enriched_df):
        """Apply fraud detection rules"""
        
        # Rule 1: Amount threshold based on user profile
        amount_threshold_rule = (enriched_df
                               .withColumn("amount_threshold_exceeded",
                                         when(col("amount") > col("user_spending_limit") * 2, True)
                                         .otherwise(False)))
        
        # Rule 2: Velocity checks (multiple transactions in short time)
        velocity_window = Window.partitionBy("user_id").orderBy("timestamp").rangeBetween(-300, 0)  # 5 minutes
        
        velocity_rule = (amount_threshold_rule
                        .withColumn("recent_transaction_count",
                                   count("*").over(velocity_window))
                        .withColumn("recent_transaction_sum",
                                   sum("amount").over(velocity_window))
                        .withColumn("velocity_exceeded",
                                   when((col("recent_transaction_count") > 5) |
                                       (col("recent_transaction_sum") > col("user_spending_limit") * 3), True)
                                   .otherwise(False)))
        
        # Rule 3: Geographic anomaly detection
        geo_rule = (velocity_rule
                   .withColumn("geo_anomaly",
                              when(col("location") != col("user_primary_location"), True)
                              .otherwise(False)))
        
        # Rule 4: Merchant risk score
        merchant_risk_rule = (geo_rule
                            .withColumn("high_risk_merchant",
                                       when(col("merchant_risk_score") > 0.7, True)
                                       .otherwise(False)))
        
        # Combine rules to calculate fraud score
        fraud_scored = (merchant_risk_rule
                       .withColumn("fraud_score",
                                  (when(col("amount_threshold_exceeded"), 0.3).otherwise(0) +
                                   when(col("velocity_exceeded"), 0.4).otherwise(0) +
                                   when(col("geo_anomaly"), 0.2).otherwise(0) +
                                   when(col("high_risk_merchant"), 0.1).otherwise(0)))
                       .withColumn("is_fraud_suspected",
                                  when(col("fraud_score") > 0.5, True).otherwise(False)))
        
        return fraud_scored
    
    def fraud_alerting_system(fraud_df):
        """Set up alerting for suspected fraud"""
        
        # Filter high-risk transactions
        high_risk_transactions = fraud_df.filter(col("is_fraud_suspected") == True)
        
        # Real-time alerts
        def send_alerts(batch_df, batch_id):
            """Send alerts for fraud transactions"""
            
            if batch_df.count() > 0:
                # Convert to list for alerting system
                fraud_alerts = batch_df.select(
                    "transaction_id", "user_id", "amount", "fraud_score", "timestamp"
                ).collect()
                
                for alert in fraud_alerts:
                    # Send to alerting system (email, SMS, monitoring dashboard)
                    print(f"FRAUD ALERT: Transaction {alert.transaction_id} "
                          f"for user {alert.user_id} with score {alert.fraud_score}")
                    
                    # Could integrate with external alerting systems:
                    # - Send to Slack/Teams
                    # - Write to monitoring database
                    # - Trigger automated response
        
        # Set up streaming query for alerts
        alert_query = (high_risk_transactions
                      .writeStream
                      .foreachBatch(send_alerts)
                      .outputMode("append")
                      .trigger(processingTime="10 seconds")
                      .start())
        
        # Store all results for analysis
        storage_query = (fraud_df
                        .writeStream
                        .format("delta")  # Using Delta Lake for ACID transactions
                        .option("path", "/fraud_detection/results")
                        .option("checkpointLocation", "/fraud_detection/checkpoints")
                        .outputMode("append")
                        .trigger(processingTime="30 seconds")
                        .start())
        
        return alert_query, storage_query
    
    return setup_fraud_detection_pipeline, fraud_rules_engine, fraud_alerting_system

def recommendation_engine_realtime(spark):
    """Real-time recommendation engine"""
    
    def build_recommendation_pipeline():
        """Build real-time recommendation pipeline"""
        
        # User activity stream
        activity_schema = StructType([
            StructField("user_id", StringType(), True),
            StructField("item_id", StringType(), True),
            StructField("action", StringType(), True),  # view, click, purchase
            StructField("timestamp", TimestampType(), True),
            StructField("category", StringType(), True),
            StructField("rating", DoubleType(), True)
        ])
        
        user_activity = (spark
                        .readStream
                        .format("kafka")
                        .option("kafka.bootstrap.servers", "localhost:9092")
                        .option("subscribe", "user_activity")
                        .load()
                        .select(from_json(col("value").cast("string"), activity_schema).alias("data"))
                        .select("data.*")
                        .withWatermark("timestamp", "5 minutes"))
        
        # Calculate real-time user preferences
        user_preferences = (user_activity
                           .groupBy(
                               window(col("timestamp"), "10 minutes", "2 minutes"),
                               col("user_id"),
                               col("category")
                           )
                           .agg(
                               count("*").alias("interaction_count"),
                               avg("rating").alias("avg_rating"),
                               sum(when(col("action") == "purchase", 1).otherwise(0)).alias("purchase_count")
                           )
                           .withColumn("preference_score",
                                      col("interaction_count") * 0.3 +
                                      col("avg_rating") * 0.4 +
                                      col("purchase_count") * 0.3))
        
        return user_preferences
    
    def generate_recommendations(user_preferences):
        """Generate real-time recommendations"""
        
        # Load item catalog and similarity matrix
        item_catalog = spark.read.parquet("/static/item_catalog")
        item_similarity = spark.read.parquet("/static/item_similarity")
        
        # Generate recommendations based on current preferences
        def recommend_items(batch_df, batch_id):
            """Generate recommendations for each batch"""
            
            if batch_df.count() > 0:
                # Get users with recent activity
                active_users = batch_df.select("user_id").distinct()
                
                # Generate recommendations using collaborative filtering
                recommendations = (active_users
                                 .join(item_similarity, "user_id", "left")
                                 .join(item_catalog, "similar_item_id", "left")
                                 .groupBy("user_id")
                                 .agg(
                                     collect_list(
                                         struct("similar_item_id", "similarity_score", "item_name")
                                     ).alias("recommendations")
                                 ))
                
                # Write recommendations to output topic
                recommendations_json = (recommendations
                                      .select(
                                          col("user_id").alias("key"),
                                          to_json(struct(col("*"))).alias("value")
                                      ))
                
                (recommendations_json
                 .write
                 .format("kafka")
                 .option("kafka.bootstrap.servers", "localhost:9092")
                 .option("topic", "user_recommendations")
                 .save())
        
        # Set up streaming query
        rec_query = (user_preferences
                    .writeStream
                    .foreachBatch(recommend_items)
                    .outputMode("update")
                    .trigger(processingTime="1 minute")
                    .start())
        
        return rec_query
    
    return build_recommendation_pipeline, generate_recommendations
```

### Problem 2: IoT Data Processing Pipeline

```python
def iot_data_processing_pipeline(spark):
    """Build IoT data processing pipeline"""
    
    def setup_iot_pipeline():
        """Set up IoT sensor data processing"""
        
        # IoT sensor data schema
        sensor_schema = StructType([
            StructField("device_id", StringType(), True),
            StructField("sensor_type", StringType(), True),
            StructField("timestamp", TimestampType(), True),
            StructField("value", DoubleType(), True),
            StructField("unit", StringType(), True),
            StructField("location", StructType([
                StructField("latitude", DoubleType(), True),
                StructField("longitude", DoubleType(), True)
            ]), True)
        ])
        
        # Read IoT data stream
        iot_stream = (spark
                     .readStream
                     .format("kafka")
                     .option("kafka.bootstrap.servers", "localhost:9092")
                     .option("subscribe", "iot_sensors")
                     .load()
                     .select(from_json(col("value").cast("string"), sensor_schema).alias("data"))
                     .select("data.*")
                     .withWatermark("timestamp", "2 minutes"))
        
        return iot_stream
    
    def anomaly_detection(iot_df):
        """Detect anomalies in IoT sensor data"""
        
        # Calculate rolling statistics for anomaly detection
        device_window = Window.partitionBy("device_id", "sensor_type").orderBy("timestamp").rowsBetween(-10, 0)
        
        with_stats = (iot_df
                     .withColumn("rolling_avg", avg("value").over(device_window))
                     .withColumn("rolling_stddev", stddev("value").over(device_window))
                     .withColumn("z_score", 
                                abs(col("value") - col("rolling_avg")) / col("rolling_stddev"))
                     .withColumn("is_anomaly", 
                                when((col("z_score") > 3) | (col("rolling_stddev").isNull()), True)
                                .otherwise(False)))
        
        return with_stats
    
    def equipment_monitoring(iot_df):
        """Monitor equipment health"""
        
        # Define equipment health rules
        health_monitored = (iot_df
                           .withColumn("health_status",
                                      when(col("sensor_type") == "temperature", 
                                          when(col("value") > 80, "CRITICAL")
                                          .when(col("value") > 70, "WARNING")
                                          .otherwise("NORMAL"))
                                      .when(col("sensor_type") == "vibration",
                                          when(col("value") > 5.0, "CRITICAL")
                                          .when(col("value") > 3.0, "WARNING")
                                          .otherwise("NORMAL"))
                                      .when(col("sensor_type") == "pressure",
                                          when(col("value") > 100, "CRITICAL")
                                          .when(col("value") > 85, "WARNING")
                                          .otherwise("NORMAL"))
                                      .otherwise("UNKNOWN")))
        
        # Aggregate health by device
        device_health = (health_monitored
                        .groupBy(
                            window(col("timestamp"), "5 minutes"),
                            col("device_id")
                        )
                        .agg(
                            max("health_status").alias("overall_health"),
                            count("*").alias("reading_count"),
                            avg("value").alias("avg_reading"),
                            collect_list(struct("sensor_type", "value", "health_status")).alias("sensor_readings")
                        ))
        
        return device_health
    
    def predictive_maintenance(iot_df):
        """Implement predictive maintenance"""
        
        # Calculate equipment degradation indicators
        degradation_window = Window.partitionBy("device_id").orderBy("timestamp").rowsBetween(-100, 0)
        
        degradation_indicators = (iot_df
                                .filter(col("sensor_type").isin(["temperature", "vibration", "efficiency"]))
                                .withColumn("trend",
                                           (col("value") - first("value").over(degradation_window)) /
                                           first("value").over(degradation_window) * 100)
                                .withColumn("variance_increase",
                                           variance("value").over(degradation_window))
                                .withColumn("maintenance_score",
                                           abs(col("trend")) * 0.6 + col("variance_increase") * 0.4))
        
        # Predict maintenance needs
        maintenance_alerts = (degradation_indicators
                            .filter(col("maintenance_score") > 50)
                            .select("device_id", "sensor_type", "maintenance_score", "timestamp")
                            .withColumn("maintenance_priority",
                                       when(col("maintenance_score") > 80, "HIGH")
                                       .when(col("maintenance_score") > 65, "MEDIUM")
                                       .otherwise("LOW")))
        
        return maintenance_alerts
    
    def setup_outputs(health_df, maintenance_df):
        """Set up output streams"""
        
        # Health monitoring dashboard
        health_query = (health_df
                       .writeStream
                       .format("console")
                       .outputMode("update")
                       .option("truncate", False)
                       .trigger(processingTime="30 seconds")
                       .start())
        
        # Maintenance alerts to operations team
        def send_maintenance_alerts(batch_df, batch_id):
            """Send maintenance alerts"""
            if batch_df.count() > 0:
                alerts = batch_df.collect()
                for alert in alerts:
                    print(f"MAINTENANCE ALERT: Device {alert.device_id} "
                          f"requires {alert.maintenance_priority} priority maintenance")
        
        maintenance_query = (maintenance_df
                           .writeStream
                           .foreachBatch(send_maintenance_alerts)
                           .outputMode("append")
                           .trigger(processingTime="1 minute")
                           .start())
        
        # Historical data storage
        storage_query = (health_df
                        .writeStream
                        .format("delta")
                        .option("path", "/iot/equipment_health")
                        .option("checkpointLocation", "/iot/checkpoints/health")
                        .outputMode("append")
                        .partitionBy("window")
                        .trigger(processingTime="2 minutes")
                        .start())
        
        return health_query, maintenance_query, storage_query
    
    return setup_iot_pipeline, anomaly_detection, equipment_monitoring, predictive_maintenance, setup_outputs
```

## 🎯 Interview Questions

### Real-world Application Questions

**Q1: Design a real-time data pipeline for processing e-commerce clickstream data.**

**Answer:**
```python
def ecommerce_pipeline_design():
    """Design real-time e-commerce clickstream pipeline"""
    
    architecture = {
        'data_ingestion': {
            'sources': ['Web applications', 'Mobile apps', 'API gateways'],
            'collection': 'Kafka producers on each service',
            'topics': ['page_views', 'product_clicks', 'purchases', 'cart_actions']
        },
        
        'stream_processing': {
            'framework': 'Spark Structured Streaming',
            'processing_layers': [
                'Raw data validation and cleaning',
                'Sessionization and user journey tracking',
                'Real-time aggregations and metrics',
                'Anomaly detection and fraud prevention'
            ]
        },
        
        'storage_strategy': {
            'hot_path': 'Redis for real-time recommendations',
            'warm_path': 'Elasticsearch for analytics dashboard',
            'cold_path': 'Data Lake (Parquet) for historical analysis'
        },
        
        'outputs': {
            'real_time_dashboard': 'Live metrics and KPIs',
            'recommendation_engine': 'Personalized product suggestions',
            'alerting_system': 'Anomaly and fraud detection',
            'data_warehouse': 'Batch analytics and reporting'
        }
    }
    
    # Key technical considerations
    technical_considerations = {
        'scalability': 'Auto-scaling Spark cluster based on traffic',
        'fault_tolerance': 'Checkpointing and exactly-once processing',
        'latency_requirements': 'Sub-second processing for recommendations',
        'data_quality': 'Schema validation and data profiling',
        'monitoring': 'Custom metrics and alerting'
    }
    
    # Implementation sketch
    def implementation_example(spark):
        # Clickstream processing
        clickstream = (spark
                      .readStream
                      .format("kafka")
                      .option("kafka.bootstrap.servers", "brokers")
                      .option("subscribe", "clickstream")
                      .load())
        
        # Sessionization
        sessionized = (clickstream
                      .withWatermark("timestamp", "10 minutes")
                      .groupBy("user_id", session_window("timestamp", "30 minutes"))
                      .agg(
                          count("*").alias("page_views"),
                          collect_list("page_url").alias("user_journey"),
                          max("timestamp").alias("session_end")
                      ))
        
        # Real-time metrics
        metrics = (clickstream
                  .groupBy(window("timestamp", "1 minute"), "product_category")
                  .agg(count("*").alias("views"),
                       countDistinct("user_id").alias("unique_users")))
        
        return sessionized, metrics
    
    return architecture, technical_considerations, implementation_example
```

**Q2: How would you handle schema evolution in a production streaming pipeline?**

**Answer:**
```python
def schema_evolution_strategy():
    """Strategy for handling schema evolution in streaming"""
    
    strategies = {
        'backward_compatibility': [
            'Add new optional fields only',
            'Never remove or rename existing fields',
            'Use default values for new fields',
            'Version schema in registry'
        ],
        
        'forward_compatibility': [
            'Ignore unknown fields in old consumers',
            'Use flexible parsing (JSON)',
            'Implement graceful degradation',
            'Version your data processing logic'
        ],
        
        'schema_registry': [
            'Confluent Schema Registry for Kafka',
            'Schema validation at ingestion',
            'Evolution rules enforcement',
            'Compatibility checks'
        ]
    }
    
    # Implementation example
    def handle_schema_evolution(spark):
        # Read with schema registry
        df = (spark
              .readStream
              .format("kafka")
              .option("kafka.bootstrap.servers", "localhost:9092")
              .option("subscribe", "events")
              .load())
        
        # Parse with error handling
        def safe_parse_json(json_str, expected_schema):
            try:
                return from_json(json_str, expected_schema)
            except:
                # Log error and use previous schema version
                return from_json(json_str, fallback_schema)
        
        # Multi-version parsing
        parsed = (df
                 .withColumn("schema_version", 
                            get_json_object(col("value"), "$.schema_version"))
                 .withColumn("parsed_data",
                            when(col("schema_version") == "v2", 
                                from_json(col("value"), schema_v2))
                            .when(col("schema_version") == "v1",
                                from_json(col("value"), schema_v1))
                            .otherwise(from_json(col("value"), latest_schema))))
        
        return parsed
    
    return strategies, handle_schema_evolution
```

**Q3: Explain your approach to monitoring and alerting for production Spark streaming jobs.**

**Answer:**
```python
def monitoring_alerting_strategy():
    """Comprehensive monitoring and alerting strategy"""
    
    monitoring_layers = {
        'infrastructure_monitoring': {
            'metrics': ['CPU usage', 'Memory usage', 'Disk I/O', 'Network I/O'],
            'tools': ['Prometheus', 'Grafana', 'CloudWatch'],
            'alerts': ['High resource utilization', 'Node failures']
        },
        
        'application_monitoring': {
            'metrics': ['Processing latency', 'Throughput', 'Error rates', 'Checkpoint sizes'],
            'tools': ['Spark UI', 'Custom metrics', 'Application logs'],
            'alerts': ['Processing delays', 'High error rates', 'Query failures']
        },
        
        'business_monitoring': {
            'metrics': ['Data freshness', 'Record counts', 'Quality scores'],
            'tools': ['Custom dashboards', 'Data validation'],
            'alerts': ['Data quality issues', 'Missing data', 'SLA breaches']
        }
    }
    
    # Implementation example
    def implement_monitoring(spark):
        # Custom metrics collection
        def collect_custom_metrics(batch_df, batch_id):
            try:
                record_count = batch_df.count()
                processing_time = time.time() - batch_start_time
                
                # Send to monitoring system
                send_metric("spark.streaming.records_processed", record_count)
                send_metric("spark.streaming.batch_processing_time", processing_time)
                
                # Data quality checks
                null_count = batch_df.filter(col("important_field").isNull()).count()
                quality_score = 1.0 - (null_count / record_count)
                send_metric("spark.streaming.data_quality_score", quality_score)
                
                # Alert on quality issues
                if quality_score < 0.95:
                    send_alert("Data quality below threshold", severity="HIGH")
                
            except Exception as e:
                send_alert(f"Monitoring error: {str(e)}", severity="CRITICAL")
        
        # Health check endpoint
        def health_check():
            checks = {
                'streaming_query_active': query.isActive,
                'last_progress_time': query.lastProgress['timestamp'],
                'input_rows_per_second': query.lastProgress['inputRowsPerSecond'],
                'processing_time_ms': query.lastProgress['durationMs']['triggerExecution']
            }
            
            # Check for issues
            if not checks['streaming_query_active']:
                return {"status": "UNHEALTHY", "reason": "Query not active"}
            
            if checks['input_rows_per_second'] == 0:
                return {"status": "DEGRADED", "reason": "No input data"}
            
            return {"status": "HEALTHY", "checks": checks}
        
        return collect_custom_metrics, health_check
    
    return monitoring_layers, implement_monitoring
```

## ✅ Daily Practice Checklist

### Day 48
- [ ] Study Structured Streaming fundamentals (2 hours)
- [ ] Practice Kafka integration patterns
- [ ] Build real-time aggregation pipeline
- [ ] Implement windowing and watermarks
- [ ] Complete streaming practice problems

### Day 49
- [ ] Learn production best practices (2 hours)
- [ ] Practice external system integration
- [ ] Implement monitoring and alerting
- [ ] Build end-to-end pipeline
- [ ] Prepare for next week's topics

## 🚀 Next Steps

After mastering real-world applications, you'll move on to:
1. **ETL & System Design** - Large-scale data architecture
2. **Final Interview Preparation** - Mock interviews and scenarios

## 📖 Additional Resources

### Essential Reading
- [Structured Streaming Guide](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html)
- [Kafka Integration](https://spark.apache.org/docs/latest/structured-streaming-kafka-integration.html)
- [Production Best Practices](https://spark.apache.org/docs/latest/streaming-programming-guide.html#deploying-applications)

### Tools and Frameworks
- [Apache Kafka](https://kafka.apache.org/) - Distributed streaming platform
- [Delta Lake](https://delta.io/) - ACID transactions for big data
- [Apache Airflow](https://airflow.apache.org/) - Workflow orchestration

---
**Next Topic:** [Practice Problems & Mock Interviews](05_Practice_Problems.md)
