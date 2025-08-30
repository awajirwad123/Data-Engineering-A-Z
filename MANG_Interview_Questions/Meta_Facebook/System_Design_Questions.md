# Meta (Facebook) - System Design Interview Questions

## 🏢 Company Overview
- **Focus**: Social media platform with 3+ billion users
- **Data Scale**: Petabytes of data daily, real-time processing
- **Key Technologies**: Presto, Spark, Kafka, HBase, Cassandra, React
- **Interview Style**: Heavy emphasis on scalability and real-time systems

---

## 🔴 Senior Level Questions (5+ years)

### **Question 1: Design Facebook's News Feed Ranking System**
**Difficulty:** 🔴 Senior | **Duration:** 45-60 minutes | **Frequency:** Very High

**Problem Statement:**
Design a system that can rank and serve personalized news feed content to 3 billion users in real-time. The system should handle content from friends, pages, groups, and ads.

**Key Requirements:**
- Handle 3+ billion users globally
- Real-time content ranking and serving
- Support multiple content types (posts, photos, videos, ads)
- Personalization based on user behavior
- Low latency (<200ms) for feed generation
- Handle viral content spikes
- Support A/B testing for ranking algorithms

**Expected Discussion Points:**
- **Data Sources**: User interactions, content metadata, social graph
- **ML Pipeline**: Feature engineering, model training, real-time inference
- **Caching Strategy**: Multi-level caching (user, content, computed feeds)
- **Database Design**: Graph database for social connections, time-series for interactions
- **Scalability**: Horizontal partitioning, CDN for global distribution
- **Real-time Processing**: Stream processing for immediate updates

**Follow-up Questions:**
- How would you handle a viral post that gets millions of interactions?
- How would you implement and measure A/B tests for ranking algorithms?
- How would you ensure content safety and prevent harmful content?
- How would you optimize for mobile users with limited bandwidth?

---

### **Question 2: Design Instagram Stories Analytics Pipeline**
**Difficulty:** 🔴 Senior | **Duration:** 45-60 minutes | **Frequency:** High

**Problem Statement:**
Build an analytics system for Instagram Stories that tracks views, interactions, and user engagement patterns. Support real-time dashboards for content creators and batch analytics for business insights.

**Key Requirements:**
- Track story views, replies, reactions, shares
- Real-time analytics for creators (within 1 minute)
- Batch processing for business intelligence
- Support for 1+ billion daily active users
- Handle story expiration (24-hour lifecycle)
- Privacy compliance (anonymous aggregations)
- Support for various story formats (photo, video, polls, etc.)

**Expected Discussion Points:**
- **Event Streaming**: Kafka for real-time event ingestion
- **Lambda Architecture**: Real-time stream processing + batch processing
- **Time-series Database**: For storing engagement metrics over time
- **Data Lake**: For long-term storage and complex analytics
- **Privacy Design**: Data anonymization and retention policies
- **Global Distribution**: Regional data centers and data sovereignty

**Follow-up Questions:**
- How would you handle late-arriving events due to network issues?
- How would you implement privacy-compliant user deletion?
- How would you scale the system during major events (New Year's, World Cup)?
- How would you design the dashboard API to be responsive under high load?

---

### **Question 3: Design WhatsApp Message Delivery System**
**Difficulty:** 🔴 Senior | **Duration:** 45-60 minutes | **Frequency:** High

**Problem Statement:**
Design a system that handles message delivery for WhatsApp's 2+ billion users, ensuring reliable, ordered, and low-latency message delivery across different device types and network conditions.

**Key Requirements:**
- Handle 2+ billion users globally
- Support text, media, and voice messages
- Ensure message ordering and delivery guarantees
- Support offline message queuing
- End-to-end encryption
- Group messaging support (up to 256 participants)
- Cross-platform synchronization
- Low latency (<100ms for text messages)

**Expected Discussion Points:**
- **Message Queue Design**: Partitioned queues per user/conversation
- **Delivery Guarantees**: At-least-once delivery with deduplication
- **Global Infrastructure**: Regional data centers with message routing
- **Encryption**: Key management and secure message storage
- **Offline Handling**: Message persistence and sync on reconnection
- **Group Messaging**: Efficient message fan-out strategies
- **Mobile Optimization**: Compression and adaptive quality

**Follow-up Questions:**
- How would you handle message delivery to offline users?
- How would you implement message deletion across all devices?
- How would you ensure message ordering in group chats?
- How would you handle network partitions between data centers?

---

## 🟡 Mid Level Questions (2-5 years)

### **Question 4: Design Facebook Live Streaming Data Pipeline**
**Difficulty:** 🟡 Mid Level | **Duration:** 30-45 minutes | **Frequency:** Medium

**Problem Statement:**
Design a data pipeline that processes real-time metrics for Facebook Live streams, including viewer count, comments, reactions, and stream quality metrics.

**Key Requirements:**
- Real-time processing of streaming events
- Support concurrent live streams (100k+ simultaneously)
- Track viewer engagement metrics
- Monitor stream quality and performance
- Generate alerts for technical issues
- Support analytics for content creators

**Expected Discussion Points:**
- **Stream Processing**: Kafka Streams or Apache Flink for real-time processing
- **Metrics Aggregation**: Time-window based aggregations for viewer counts
- **Database Choice**: Time-series database for metrics storage
- **Alerting System**: Real-time anomaly detection and notifications
- **API Design**: RESTful APIs for creator dashboards
- **Scalability**: Auto-scaling based on concurrent stream count

**Follow-up Questions:**
- How would you handle viewer count spikes during major events?
- How would you detect and prevent fake engagement metrics?
- How would you optimize the pipeline for cost efficiency?

---

### **Question 5: Design Facebook Marketplace Search System**
**Difficulty:** 🟡 Mid Level | **Duration:** 30-45 minutes | **Frequency:** Medium

**Problem Statement:**
Build a search and recommendation system for Facebook Marketplace that helps users find relevant products based on their search queries, location, and browsing history.

**Key Requirements:**
- Full-text search across product listings
- Location-based filtering and ranking
- Personalized recommendations
- Support for image-based search
- Real-time index updates for new listings
- Fraud detection and content moderation

**Expected Discussion Points:**
- **Search Engine**: Elasticsearch or Solr for full-text search
- **Recommendation Engine**: Collaborative filtering and content-based recommendations
- **Geospatial Indexing**: Location-based search optimization
- **Image Processing**: Computer vision for image-based search
- **Real-time Updates**: Change data capture for immediate index updates
- **Content Moderation**: ML models for detecting inappropriate content

**Follow-up Questions:**
- How would you handle search relevance for misspelled queries?
- How would you implement location-based privacy controls?
- How would you prevent search result manipulation by sellers?

---

## 🟢 Entry Level Questions (0-2 years)

### **Question 6: Design Facebook User Activity Logging**
**Difficulty:** 🟢 Entry Level | **Duration:** 20-30 minutes | **Frequency:** High

**Problem Statement:**
Design a simple system to log and store user activities on Facebook (likes, comments, shares, page views) for later analysis.

**Key Requirements:**
- Capture all user interactions
- Store data for batch processing
- Handle high volume of events
- Ensure data reliability
- Support data export for analytics teams

**Expected Discussion Points:**
- **Event Collection**: HTTP endpoints for activity logging
- **Message Queue**: Kafka for reliable event storage
- **Data Format**: JSON schema for structured event data
- **Storage**: Data lake (S3/HDFS) for long-term storage
- **Batch Processing**: Daily/hourly batch jobs for aggregations
- **Data Pipeline**: ETL processes for data transformation

**Follow-up Questions:**
- How would you ensure no activity events are lost?
- How would you handle schema evolution for new event types?
- How would you optimize storage costs for historical data?

---

### **Question 7: Design Facebook Photo Upload Processing**
**Difficulty:** 🟢 Entry Level | **Duration:** 20-30 minutes | **Frequency:** Medium

**Problem Statement:**
Design a system that processes photo uploads to Facebook, including image resizing, format conversion, and metadata extraction.

**Key Requirements:**
- Handle multiple image formats and sizes
- Generate multiple thumbnail sizes
- Extract metadata (EXIF data, location)
- Store processed images efficiently
- Ensure fast upload and processing times
- Handle processing failures gracefully

**Expected Discussion Points:**
- **Upload Service**: RESTful API for file uploads
- **Processing Queue**: Asynchronous image processing pipeline
- **Image Processing**: Libraries for resizing and format conversion
- **Storage Strategy**: CDN for global image distribution
- **Metadata Extraction**: EXIF parsing and location extraction
- **Error Handling**: Retry mechanisms and failure notifications

**Follow-up Questions:**
- How would you handle very large image files?
- How would you ensure image quality while optimizing file size?
- How would you implement automatic content moderation for images?

---

## 💡 Meta-Specific Interview Tips

### **Technical Focus Areas:**
1. **Real-time Processing**: Emphasize stream processing and low-latency systems
2. **Scale**: Always discuss solutions that can handle billions of users
3. **Social Graph**: Understand graph databases and social network algorithms
4. **Mobile First**: Consider mobile optimization and offline capabilities
5. **Privacy**: Include privacy-by-design principles in your solutions

### **Common Technologies to Mention:**
- **Databases**: MySQL, Cassandra, HBase, TAO (social graph)
- **Processing**: Presto, Spark, Storm, Scuba (real-time analytics)
- **Infrastructure**: Haystack (photo storage), Memcached, React
- **ML Platforms**: FBLearner Flow, PyTorch, Caffe2

### **Interview Style:**
- Start with high-level architecture
- Dive deep into specific components when asked
- Always consider scale and performance implications
- Discuss trade-offs between different approaches
- Be prepared to estimate capacity and performance numbers

### **Red Flags to Avoid:**
- Not considering scale (billions of users)
- Ignoring real-time requirements
- Not discussing data consistency challenges
- Overlooking privacy and security concerns
- Not considering global distribution needs

---

## 📊 Question Frequency Analysis

| **Topic Area** | **Frequency** | **Typical Duration** |
|---|---|---|
| News Feed Systems | Very High | 45-60 min |
| Real-time Analytics | High | 30-45 min |
| Social Graph Processing | High | 45-60 min |
| Content Delivery | Medium | 30-45 min |
| Search & Discovery | Medium | 30-45 min |
| Messaging Systems | Medium | 45-60 min |
| Photo/Video Processing | Low | 20-30 min |

**Most Important:** Focus heavily on real-time processing, social graph algorithms, and systems that can handle Meta's massive scale. Understanding of their technology stack (Presto, TAO, Haystack) is highly valued.

**Success Tip:** Research Meta's engineering blog and papers about their infrastructure. Being familiar with their specific challenges and solutions will set you apart from other candidates.
