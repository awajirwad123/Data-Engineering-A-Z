# Amazon - System Design Interview Questions

## 🏢 Company Overview
- **Focus**: E-commerce, cloud services, logistics, streaming, AI/ML
- **Data Scale**: Global marketplace, millions of transactions daily
- **Key Technologies**: AWS services, Redshift, Kinesis, DynamoDB, S3
- **Interview Style**: Customer obsession, cost optimization, operational excellence

---

## 🔴 Senior Level Questions (5+ years)

### **Question 1: Design Amazon's Recommendation Engine**
**Difficulty:** 🔴 Senior | **Duration:** 45-60 minutes | **Frequency:** Very High

**Problem Statement:**
Design Amazon's product recommendation system that serves personalized recommendations to 300+ million customers across different touchpoints (homepage, product pages, email, mobile app).

**Key Requirements:**
- Handle 300+ million active customers
- Real-time recommendations (<100ms response time)
- Support multiple recommendation types (collaborative, content-based, hybrid)
- Handle cold start problem for new users/products
- A/B testing framework for recommendation algorithms
- Support for seasonal trends and inventory constraints
- Global deployment with regional preferences

**Expected Discussion Points:**
- **Data Sources**: User behavior, product catalog, purchase history, reviews
- **ML Pipeline**: Feature engineering, model training (collaborative filtering, deep learning)
- **Real-time Serving**: Model serving infrastructure with caching
- **Cold Start**: Content-based recommendations for new users/items
- **Inventory Integration**: Real-time inventory checks and business rules
- **A/B Testing**: Statistical significance testing and gradual rollouts
- **Cost Optimization**: EC2 Spot instances, S3 tiering, model efficiency

**Follow-up Questions:**
- How would you handle seasonal spikes like Black Friday?
- How would you ensure recommendations don't create filter bubbles?
- How would you optimize recommendations for profitability vs relevance?
- How would you handle cross-border recommendations with different regulations?

**Amazon Leadership Principles Focus:**
- **Customer Obsession**: Prioritize relevant recommendations over profit
- **Ownership**: End-to-end responsibility for recommendation quality
- **Frugality**: Cost-effective infrastructure that scales efficiently

---

### **Question 2: Design Amazon Prime Video Analytics Platform**
**Difficulty:** 🔴 Senior | **Duration:** 45-60 minutes | **Frequency:** High

**Problem Statement:**
Build a comprehensive analytics platform for Amazon Prime Video that tracks user viewing behavior, content performance, and provides insights for content acquisition and personalization.

**Key Requirements:**
- Track 200+ million Prime Video subscribers globally
- Real-time analytics for content performance monitoring
- Batch analytics for business intelligence and reporting
- Support for live events and sports streaming analytics
- Content recommendation pipeline integration
- Compliance with regional data privacy laws (GDPR, CCPA)
- Cost-optimized storage for petabytes of viewing data

**Expected Discussion Points:**
- **Event Streaming**: Kinesis Data Streams for real-time event ingestion
- **Lambda Architecture**: Real-time processing + batch processing
- **Data Lake**: S3-based data lake with organized partitioning
- **ETL Pipeline**: Glue jobs for data transformation and enrichment
- **Analytics**: Redshift for OLAP, QuickSight for visualization
- **ML Integration**: SageMaker for content recommendation models
- **Global Deployment**: Multi-region setup with data residency compliance

**Follow-up Questions:**
- How would you handle analytics during a major live sports event?
- How would you implement privacy-compliant user data deletion?
- How would you optimize costs for storing years of viewing history?
- How would you ensure analytics accuracy with data quality issues?

**Amazon Leadership Principles Focus:**
- **Think Big**: Design for global scale and future growth
- **Dive Deep**: Understand viewer behavior patterns deeply
- **Deliver Results**: Actionable insights that drive business decisions

---

### **Question 3: Design Amazon's Supply Chain Optimization System**
**Difficulty:** 🔴 Senior | **Duration:** 45-60 minutes | **Frequency:** High

**Problem Statement:**
Design a data platform that optimizes Amazon's supply chain, including inventory management, demand forecasting, warehouse operations, and delivery route optimization across global fulfillment centers.

**Key Requirements:**
- Handle millions of products across 185+ fulfillment centers
- Real-time inventory tracking and updates
- Demand forecasting for inventory planning
- Route optimization for last-mile delivery
- Integration with third-party sellers and suppliers
- Support for same-day and next-day delivery promises
- Cost optimization across the entire supply chain

**Expected Discussion Points:**
- **Data Sources**: Sales data, inventory levels, supplier data, delivery tracking
- **Real-time Processing**: Kinesis for inventory updates, IoT for warehouse sensors
- **ML Models**: Demand forecasting, price optimization, route planning
- **Optimization Algorithms**: Linear programming for inventory, graph algorithms for routing
- **Integration**: APIs for seller integration, EDI for supplier connections
- **Monitoring**: Real-time dashboards for operations teams
- **Scalability**: Global deployment with regional optimization

**Follow-up Questions:**
- How would you handle supply chain disruptions (pandemic, natural disasters)?
- How would you optimize for both cost and delivery speed?
- How would you incorporate third-party seller inventory into the optimization?
- How would you handle seasonal demand variations?

**Amazon Leadership Principles Focus:**
- **Customer Obsession**: Optimize for customer delivery experience
- **Operational Excellence**: Reliable and efficient supply chain operations
- **Frugality**: Cost optimization without compromising quality

---

## 🟡 Mid Level Questions (2-5 years)

### **Question 4: Design Amazon's Product Search System**
**Difficulty:** 🟡 Mid Level | **Duration:** 30-45 minutes | **Frequency:** High

**Problem Statement:**
Build a product search system for Amazon.com that can handle millions of search queries daily and return relevant product results with ranking based on relevance, popularity, and business metrics.

**Key Requirements:**
- Handle millions of products in the catalog
- Support text search with typo tolerance and synonyms
- Filter by categories, price, ratings, availability
- Personalized search results based on user history
- Real-time index updates for new products
- Search analytics and performance monitoring
- A/B testing for search algorithms

**Expected Discussion Points:**
- **Search Engine**: Elasticsearch for full-text search and filtering
- **Ranking Algorithm**: Relevance scoring with business metrics
- **Index Management**: Real-time updates with minimal latency impact
- **Personalization**: User behavior integration for result ranking
- **Performance**: Caching strategies and query optimization
- **Analytics**: Search query analysis and conversion tracking
- **A/B Testing**: Statistical framework for search improvements

**Follow-up Questions:**
- How would you handle search queries with no results?
- How would you implement auto-complete functionality?
- How would you prevent search result manipulation by sellers?
- How would you optimize search for mobile users?

---

### **Question 5: Design Amazon Seller Analytics Dashboard**
**Difficulty:** 🟡 Mid Level | **Duration:** 30-45 minutes | **Frequency:** Medium

**Problem Statement:**
Create an analytics platform for Amazon third-party sellers to track their sales performance, inventory levels, customer feedback, and advertising metrics.

**Key Requirements:**
- Support millions of third-party sellers
- Real-time sales and inventory updates
- Historical trend analysis and forecasting
- Integration with advertising platform metrics
- Customizable dashboards and alerts
- Data export capabilities for seller tools
- Compliance with seller data privacy requirements

**Expected Discussion Points:**
- **Data Pipeline**: ETL processes for seller data aggregation
- **Database Design**: Time-series data for metrics storage
- **API Design**: RESTful APIs for dashboard and third-party integrations
- **Visualization**: Interactive charts and customizable dashboards
- **Alerting**: Configurable alerts for inventory and performance thresholds
- **Security**: Multi-tenant architecture with data isolation
- **Scalability**: Auto-scaling based on usage patterns

**Follow-up Questions:**
- How would you ensure data accuracy and consistency?
- How would you handle data access for large enterprise sellers?
- How would you implement real-time alerts without overwhelming sellers?
- How would you optimize dashboard performance for slow connections?

---

## 🟢 Entry Level Questions (0-2 years)

### **Question 6: Design Amazon Order Processing Pipeline**
**Difficulty:** 🟢 Entry Level | **Duration:** 20-30 minutes | **Frequency:** High

**Problem Statement:**
Design a simple data pipeline that processes Amazon orders from placement to delivery, tracking order status and generating necessary data for downstream systems.

**Key Requirements:**
- Process order placement events
- Track order status changes (confirmed, shipped, delivered)
- Generate data for inventory, billing, and customer service systems
- Handle order cancellations and returns
- Ensure data reliability and consistency
- Support order history queries

**Expected Discussion Points:**
- **Event Processing**: SQS for order event processing
- **Database Design**: Order tables with status tracking
- **Data Flow**: ETL processes for downstream system integration
- **Error Handling**: Dead letter queues and retry mechanisms
- **Monitoring**: CloudWatch for pipeline health monitoring
- **Storage**: S3 for long-term order history storage

**Follow-up Questions:**
- How would you handle order processing failures?
- How would you ensure order data consistency across systems?
- How would you optimize for order lookup performance?

---

### **Question 7: Design Amazon Customer Review Analytics**
**Difficulty:** 🟢 Entry Level | **Duration:** 20-30 minutes | **Frequency:** Medium

**Problem Statement:**
Build a system to collect, process, and analyze customer reviews and ratings for products on Amazon, providing insights for product quality and customer satisfaction.

**Key Requirements:**
- Collect reviews and ratings from customers
- Basic sentiment analysis on review text
- Aggregate ratings and review statistics
- Detect fake or spam reviews
- Generate insights for product teams
- Support review search and filtering

**Expected Discussion Points:**
- **Data Collection**: API endpoints for review submission
- **Text Processing**: NLP libraries for sentiment analysis
- **Data Storage**: Database design for reviews and aggregations
- **Batch Processing**: Daily jobs for review analytics
- **Fraud Detection**: Simple rules for spam detection
- **Reporting**: Basic dashboards for product insights

**Follow-up Questions:**
- How would you handle review spam and fake reviews?
- How would you ensure review authenticity?
- How would you scale the system for peak shopping seasons?

---

## 💡 Amazon-Specific Interview Tips

### **Leadership Principles Integration:**
Every technical answer should connect to Amazon's Leadership Principles:

1. **Customer Obsession**: How does your design benefit customers?
2. **Ownership**: End-to-end responsibility for the system
3. **Invent and Simplify**: Simple, elegant solutions over complex ones
4. **Are Right, A Lot**: Data-driven decision making
5. **Learn and Be Curious**: Continuous improvement mindset
6. **Hire and Develop the Best**: Building scalable team processes
7. **Insist on the Highest Standards**: Quality and operational excellence
8. **Think Big**: Solutions that scale to Amazon's size
9. **Bias for Action**: Speed and agility in implementation
10. **Frugality**: Cost-conscious engineering decisions
11. **Earn Trust**: Reliable and secure systems
12. **Dive Deep**: Understanding details and metrics
13. **Have Backbone; Disagree and Commit**: Technical decision making
14. **Deliver Results**: Focus on business impact

### **Common Technologies to Mention:**
- **Storage**: S3, EBS, EFS, Redshift, DynamoDB
- **Compute**: EC2, Lambda, ECS, EKS, Batch
- **Analytics**: Kinesis, Glue, EMR, Athena, QuickSight
- **ML**: SageMaker, Comprehend, Rekognition
- **Integration**: SQS, SNS, EventBridge, API Gateway

### **Cost Optimization Focus:**
- Always discuss cost implications
- Mention Spot instances, Reserved instances, S3 storage classes
- Consider data transfer costs and regional optimization
- Discuss auto-scaling and right-sizing strategies

### **Operational Excellence:**
- Monitoring and alerting strategies
- Error handling and retry mechanisms
- Security and compliance considerations
- Disaster recovery and backup strategies

---

## 📊 Question Frequency Analysis

| **Topic Area** | **Frequency** | **Typical Duration** | **Leadership Principle Focus** |
|---|---|---|---|
| Recommendation Systems | Very High | 45-60 min | Customer Obsession, Think Big |
| E-commerce Analytics | High | 30-45 min | Dive Deep, Deliver Results |
| Supply Chain Optimization | High | 45-60 min | Operational Excellence, Frugality |
| Search & Discovery | High | 30-45 min | Customer Obsession, Invent and Simplify |
| Seller Platforms | Medium | 30-45 min | Customer Obsession, Earn Trust |
| Content Streaming | Medium | 45-60 min | Think Big, Deliver Results |
| Order Processing | Medium | 20-30 min | Operational Excellence, Deliver Results |

**Most Important:** Demonstrate deep understanding of AWS services and cost optimization. Every answer should connect back to customer benefit and business impact.

**Success Tip:** Research Amazon's scale and specific challenges. Mention AWS services naturally in your solutions, and always consider the cost implications of your design decisions. Practice explaining how your technical decisions align with Amazon's Leadership Principles.
