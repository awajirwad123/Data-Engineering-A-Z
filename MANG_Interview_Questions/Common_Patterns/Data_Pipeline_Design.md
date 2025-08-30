# Common Data Engineering Patterns Across MANG Companies

## 🎯 Overview
This document outlines the most frequently asked data engineering patterns and concepts that appear across Meta, Amazon, Netflix, and Google interviews. Understanding these patterns will help you prepare effectively for any MANG company interview.

---

## 🏗️ System Design Patterns

### **1. Lambda Architecture Pattern**
**Companies:** All MANG companies | **Frequency:** Very High

**Core Concept:**
Hybrid architecture combining batch processing and real-time stream processing to handle both high-throughput and low-latency requirements.

**Components:**
```
Data Sources → Stream Processing (Real-time) → Serving Layer
            → Batch Processing (Historical) →
```

**Real-World Applications:**
- **Meta:** News feed ranking with real-time updates and batch ML training
- **Amazon:** Product recommendations with real-time clicks and batch collaborative filtering
- **Netflix:** Content recommendations with real-time viewing and batch analytics
- **Google:** Search indexing with real-time updates and batch PageRank computation

**Interview Questions:**
- Design a system that needs both real-time analytics and historical reporting
- How would you handle late-arriving data in a lambda architecture?
- Compare lambda vs kappa architecture trade-offs

**Key Technologies:**
- **Stream Processing:** Kafka, Kinesis, Pub/Sub, Apache Flink
- **Batch Processing:** Spark, MapReduce, Dataflow
- **Storage:** S3, BigQuery, Cassandra, HBase

---

### **2. Event-Driven Architecture**
**Companies:** All MANG companies | **Frequency:** Very High

**Core Concept:**
Systems that react to events and maintain loose coupling between components through asynchronous message passing.

**Components:**
```
Event Producers → Message Broker → Event Consumers
                               → Event Store
                               → Event Processors
```

**Real-World Applications:**
- **Meta:** User activity tracking and real-time analytics
- **Amazon:** Order processing and inventory management
- **Netflix:** Viewing events and recommendation updates
- **Google:** Search query processing and ad serving

**Interview Questions:**
- Design a user activity tracking system
- How would you ensure event ordering and delivery guarantees?
- Handle event replay and idempotency in distributed systems

**Key Technologies:**
- **Message Brokers:** Kafka, Amazon SQS/SNS, Google Pub/Sub
- **Event Stores:** Apache Kafka, Amazon Kinesis
- **Processing:** Apache Storm, Flink, Google Dataflow

---

### **3. Microservices Data Management**
**Companies:** Netflix, Amazon, Google, Meta | **Frequency:** High

**Core Concept:**
Each microservice owns its data and communicates through well-defined APIs, avoiding shared databases.

**Patterns:**
- **Database per Service:** Each service has its own database
- **Saga Pattern:** Distributed transaction management
- **CQRS:** Command Query Responsibility Segregation
- **Event Sourcing:** Store all changes as events

**Real-World Applications:**
- **Netflix:** Each content service (recommendation, metadata, streaming) has its own data store
- **Amazon:** Order service, inventory service, payment service with separate databases
- **Google:** YouTube services (video, comments, analytics) with independent data management

**Interview Questions:**
- Design data consistency across microservices
- How would you handle distributed transactions?
- Implement saga pattern for order processing

---

## 📊 Data Processing Patterns

### **4. MapReduce/Batch Processing Pattern**
**Companies:** All MANG companies | **Frequency:** High

**Core Concept:**
Process large datasets by breaking them into smaller chunks, processing in parallel, and aggregating results.

**Pattern:**
```
Input Data → Map Phase → Shuffle & Sort → Reduce Phase → Output
```

**Real-World Applications:**
- **Google:** PageRank calculation, search index building
- **Amazon:** Product recommendation training, sales analytics
- **Netflix:** Content popularity analysis, A/B test analysis
- **Meta:** Social graph analysis, ad targeting model training

**Common Problems:**
- Log processing and aggregation
- ETL pipeline implementation
- Large-scale analytics and reporting
- Machine learning model training

**Interview Questions:**
- Design a batch processing system for web log analysis
- How would you optimize MapReduce for skewed data?
- Implement word count using MapReduce paradigm

---

### **5. Stream Processing Pattern**
**Companies:** All MANG companies | **Frequency:** Very High

**Core Concept:**
Process data in real-time as it arrives, enabling immediate insights and actions.

**Patterns:**
- **Windowing:** Time-based or count-based data grouping
- **Aggregation:** Real-time metrics and statistics
- **Filtering:** Data quality and relevance filtering
- **Joining:** Combining multiple data streams

**Real-World Applications:**
- **Meta:** Real-time news feed updates and notifications
- **Amazon:** Real-time fraud detection and recommendation updates
- **Netflix:** Real-time content performance monitoring
- **Google:** Real-time search suggestions and ad targeting

**Interview Questions:**
- Design real-time analytics for user activity
- Handle out-of-order events in stream processing
- Implement sliding window aggregations

---

## 🗄️ Data Storage Patterns

### **6. Polyglot Persistence**
**Companies:** All MANG companies | **Frequency:** High

**Core Concept:**
Use different databases for different types of data and access patterns within the same application.

**Database Types & Use Cases:**
```
Relational (MySQL, PostgreSQL): ACID transactions, complex queries
NoSQL Document (MongoDB): Flexible schema, document storage
NoSQL Key-Value (Redis, DynamoDB): Fast lookups, caching
NoSQL Column (Cassandra, HBase): Time-series, wide tables
Graph (Neo4j): Relationship queries, social networks
Search (Elasticsearch): Full-text search, analytics
```

**Real-World Applications:**
- **Meta:** MySQL for user data, Cassandra for messages, TAO for social graph
- **Amazon:** DynamoDB for session data, RDS for transactions, ElastiCache for caching
- **Netflix:** Cassandra for viewing data, MySQL for billing, Redis for recommendations
- **Google:** Spanner for global consistency, Bigtable for analytics, Memcache for performance

**Interview Questions:**
- Choose appropriate databases for different data types
- Design data model for social network application
- Handle data consistency across multiple database types

---

### **7. Data Partitioning/Sharding**
**Companies:** All MANG companies | **Frequency:** Very High

**Core Concept:**
Distribute data across multiple machines to handle scale beyond single machine capacity.

**Partitioning Strategies:**
- **Horizontal Partitioning (Sharding):** Split rows across machines
- **Vertical Partitioning:** Split columns across machines
- **Functional Partitioning:** Split by feature/service

**Partitioning Methods:**
- **Range-based:** Partition by data ranges (e.g., user ID 1-1000, 1001-2000)
- **Hash-based:** Use hash function to determine partition
- **Directory-based:** Lookup service maps data to partitions

**Real-World Applications:**
- **Meta:** User data sharded by user ID, social graph partitioned by relationships
- **Amazon:** Product catalog sharded by category, orders partitioned by region
- **Netflix:** Content metadata sharded by content type, viewing data by user region
- **Google:** Search index sharded by terms, web pages partitioned by domain

**Interview Questions:**
- Design sharding strategy for user database
- Handle hotspots in hash-based partitioning
- Implement consistent hashing for dynamic scaling

---

## 🚀 Scalability Patterns

### **8. Caching Strategies**
**Companies:** All MANG companies | **Frequency:** Very High

**Core Concept:**
Store frequently accessed data in fast storage to reduce latency and database load.

**Caching Levels:**
```
Browser Cache → CDN → Load Balancer Cache → Application Cache → Database Cache
```

**Caching Patterns:**
- **Cache-Aside:** Application manages cache
- **Write-Through:** Write to cache and database simultaneously
- **Write-Behind:** Write to cache immediately, database asynchronously
- **Refresh-Ahead:** Refresh cache before expiration

**Real-World Applications:**
- **Meta:** News feed caching, profile data caching
- **Amazon:** Product catalog caching, recommendation caching
- **Netflix:** Content metadata caching, user preference caching
- **Google:** Search result caching, page content caching

**Interview Questions:**
- Design caching strategy for social media application
- Handle cache invalidation in distributed systems
- Choose between different caching patterns

---

### **9. Content Delivery Network (CDN)**
**Companies:** Netflix, Amazon, Google, Meta | **Frequency:** High

**Core Concept:**
Distribute content geographically to reduce latency and improve user experience.

**CDN Components:**
- **Edge Servers:** Cache content close to users
- **Origin Servers:** Source of truth for content
- **Cache Management:** Invalidation and refresh strategies
- **Routing:** Direct users to nearest edge server

**Real-World Applications:**
- **Netflix:** Video streaming from global edge locations
- **Amazon:** Product images and static content delivery
- **Google:** YouTube videos and search assets
- **Meta:** Photos, videos, and static web content

**Interview Questions:**
- Design CDN for video streaming service
- Handle cache warming and content pre-positioning
- Optimize CDN for different content types

---

## 🤖 Machine Learning Patterns

### **10. Online vs Offline Learning**
**Companies:** All MANG companies | **Frequency:** High

**Core Concept:**
Balance between batch training (offline) for accuracy and real-time updates (online) for freshness.

**Offline Learning:**
- Batch processing of historical data
- Higher accuracy with complex models
- Periodic model updates (daily/weekly)
- Used for recommendation systems, search ranking

**Online Learning:**
- Real-time model updates with new data
- Lower latency for model adaptation
- Simpler models that can update quickly
- Used for ad targeting, fraud detection

**Hybrid Approach:**
- Offline training for base model
- Online fine-tuning for personalization
- Feature stores for consistent features
- A/B testing for model comparison

**Real-World Applications:**
- **Meta:** News feed ranking with offline collaborative filtering + online engagement signals
- **Amazon:** Product recommendations with offline matrix factorization + online click updates
- **Netflix:** Content recommendations with offline deep learning + online viewing signals
- **Google:** Search ranking with offline PageRank + online query signals

**Interview Questions:**
- Design ML pipeline with both offline and online components
- Handle concept drift in online learning systems
- Implement feature store for ML applications

---

## 🔍 Monitoring & Observability Patterns

### **11. Metrics, Logging, and Tracing**
**Companies:** All MANG companies | **Frequency:** High

**Three Pillars of Observability:**

**Metrics:**
- Time-series data about system performance
- Aggregated measurements (CPU, memory, request rate)
- Alerts and dashboards for operational insights

**Logging:**
- Discrete events with contextual information
- Structured logging for searchability
- Log aggregation and analysis

**Tracing:**
- Request flow through distributed systems
- Performance bottleneck identification
- Service dependency mapping

**Real-World Applications:**
- **Meta:** Real-time monitoring of news feed generation performance
- **Amazon:** Order processing pipeline monitoring and alerting
- **Netflix:** Video streaming quality monitoring across global infrastructure
- **Google:** Search query processing performance tracking

**Interview Questions:**
- Design monitoring system for microservices architecture
- Implement distributed tracing for request flow
- Handle monitoring data at scale

---

## 📈 Performance Optimization Patterns

### **12. Database Optimization**
**Companies:** All MANG companies | **Frequency:** Very High

**Common Optimization Techniques:**

**Indexing Strategies:**
- B-tree indexes for range queries
- Hash indexes for equality lookups
- Composite indexes for multiple columns
- Partial indexes for filtered data

**Query Optimization:**
- Query plan analysis and optimization
- Avoiding N+1 query problems
- Using appropriate JOIN types
- Batch operations for multiple records

**Database Design:**
- Normalization vs denormalization trade-offs
- Read replicas for scaling reads
- Connection pooling for resource efficiency
- Database partitioning for large datasets

**Real-World Applications:**
- **Meta:** Optimizing social graph queries for friend recommendations
- **Amazon:** Product search and filtering optimization
- **Netflix:** Content metadata queries for recommendations
- **Google:** Search index queries for fast result retrieval

**Interview Questions:**
- Optimize slow database queries
- Design database schema for high-read workloads
- Handle database scaling challenges

---

## 🎯 Common Interview Themes

### **Cross-Company Patterns:**

1. **Scale Thinking:**
   - All companies expect solutions that work at massive scale
   - Consider billions of users, petabytes of data
   - Think about global distribution and regional optimization

2. **Real-time Requirements:**
   - Low latency expectations (<100ms for many use cases)
   - Balance between consistency and availability
   - Handle high-throughput, low-latency scenarios

3. **Cost Optimization:**
   - Efficient resource utilization
   - Auto-scaling and right-sizing
   - Storage optimization and data lifecycle management

4. **Reliability and Fault Tolerance:**
   - Design for failure scenarios
   - Implement proper error handling and recovery
   - Ensure data consistency and integrity

5. **Security and Privacy:**
   - Data protection and encryption
   - Access control and authentication
   - Compliance with regulations (GDPR, CCPA)

### **Success Strategies:**

1. **Understand Each Company's Focus:**
   - **Meta:** Social graph, real-time engagement, massive scale
   - **Amazon:** Cost optimization, AWS services, customer obsession
   - **Netflix:** Experimentation, ML-driven personalization, global streaming
   - **Google:** Search quality, distributed systems, innovation

2. **Practice System Design:**
   - Start with requirements gathering
   - Think through trade-offs explicitly
   - Consider multiple approaches and their pros/cons
   - Always discuss scalability and performance

3. **Know the Technologies:**
   - Understand when to use different databases
   - Know streaming vs batch processing trade-offs
   - Understand caching strategies and CDN usage
   - Be familiar with cloud services (AWS, GCP)

4. **Prepare for Follow-ups:**
   - How would you monitor this system?
   - How would you handle 10x traffic growth?
   - What are the failure modes and how would you handle them?
   - How would you optimize costs while maintaining performance?

---

This comprehensive guide covers the most important patterns you'll encounter in MANG data engineering interviews. Focus on understanding these patterns deeply rather than memorizing specific solutions, as interviewers value your ability to think through problems systematically and make informed design decisions.
