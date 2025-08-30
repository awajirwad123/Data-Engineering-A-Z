# NoSQL & Modern Databases

## Table of Contents
1. [NoSQL Database Types](#nosql-database-types)
2. [MongoDB Deep Dive](#mongodb-deep-dive)
3. [Cassandra and Wide Column Stores](#cassandra-and-wide-column-stores)
4. [Graph Databases](#graph-databases)
5. [Key-Value Stores](#key-value-stores)
6. [ACID vs BASE](#acid-vs-base)
7. [CAP Theorem](#cap-theorem)
8. [Data Consistency Models](#data-consistency-models)
9. [NewSQL Databases](#newsql-databases)
10. [Interview Questions](#interview-questions)

---

## NoSQL Database Types

### Document Databases

#### MongoDB Example
```javascript
// Document structure
{
  "_id": ObjectId("507f1f77bcf86cd799439011"),
  "customer_id": "CUST12345",
  "name": {
    "first": "John",
    "last": "Doe"
  },
  "email": "john.doe@email.com",
  "orders": [
    {
      "order_id": "ORD001",
      "date": ISODate("2024-01-15T10:30:00Z"),
      "items": [
        {
          "product_id": "PROD001",
          "name": "Laptop",
          "price": 999.99,
          "quantity": 1
        }
      ],
      "total": 999.99,
      "status": "shipped"
    }
  ],
  "preferences": {
    "newsletter": true,
    "categories": ["electronics", "books"]
  },
  "created_at": ISODate("2024-01-01T00:00:00Z"),
  "updated_at": ISODate("2024-01-15T10:30:00Z")
}

// Flexible schema evolution
db.customers.updateMany(
  {},
  { $set: { "loyalty_tier": "bronze" } }
);

// Complex queries with aggregation framework
db.customers.aggregate([
  { $match: { "orders.date": { $gte: ISODate("2024-01-01") } } },
  { $unwind: "$orders" },
  { $group: {
      _id: "$customer_id",
      total_spent: { $sum: "$orders.total" },
      order_count: { $sum: 1 }
    }
  },
  { $sort: { total_spent: -1 } },
  { $limit: 10 }
]);
```

#### When to Use Document Databases
- **Content management**: Blogs, catalogs, user profiles
- **Real-time analytics**: Event logging and analysis
- **Internet of Things**: Sensor data with varying schemas
- **Product catalogs**: E-commerce with diverse product attributes

### Column-Family (Wide Column)

#### Cassandra Example
```sql
-- Table design for time-series data
CREATE TABLE sensor_data (
    sensor_id UUID,
    measurement_date DATE,
    measurement_time TIMESTAMP,
    temperature DOUBLE,
    humidity DOUBLE,
    pressure DOUBLE,
    location TEXT,
    PRIMARY KEY ((sensor_id, measurement_date), measurement_time)
) WITH CLUSTERING ORDER BY (measurement_time DESC);

-- Efficient time-range queries
SELECT temperature, humidity, measurement_time
FROM sensor_data
WHERE sensor_id = 123e4567-e89b-12d3-a456-426614174000
AND measurement_date = '2024-01-15'
AND measurement_time >= '2024-01-15 08:00:00'
AND measurement_time <= '2024-01-15 18:00:00';

-- User activity tracking
CREATE TABLE user_activity (
    user_id UUID,
    activity_year INT,
    activity_month INT,
    activity_time TIMESTAMP,
    activity_type TEXT,
    activity_data MAP<TEXT, TEXT>,
    PRIMARY KEY ((user_id, activity_year, activity_month), activity_time)
) WITH CLUSTERING ORDER BY (activity_time DESC);
```

### Graph Databases

#### Neo4j Example
```cypher
// Create nodes and relationships
CREATE (john:Person {name: 'John Doe', age: 30, email: 'john@email.com'})
CREATE (jane:Person {name: 'Jane Smith', age: 28, email: 'jane@email.com'})
CREATE (company:Company {name: 'Tech Corp', industry: 'Technology'})
CREATE (product:Product {name: 'Laptop Pro', price: 1999.99, category: 'Electronics'})

// Create relationships
CREATE (john)-[:WORKS_FOR {since: '2022-01-01', position: 'Developer'}]->(company)
CREATE (jane)-[:WORKS_FOR {since: '2023-03-15', position: 'Manager'}]->(company)
CREATE (john)-[:FRIENDS_WITH {since: '2020-05-10'}]->(jane)
CREATE (john)-[:PURCHASED {date: '2024-01-15', price: 1999.99}]->(product)

// Complex graph queries
// Find friends of John who work at the same company
MATCH (john:Person {name: 'John Doe'})-[:FRIENDS_WITH]-(friend:Person)
MATCH (john)-[:WORKS_FOR]->(company:Company)<-[:WORKS_FOR]-(friend)
RETURN friend.name, company.name;

// Recommendation engine: Products purchased by friends
MATCH (user:Person {name: 'John Doe'})-[:FRIENDS_WITH]-(friend:Person)
MATCH (friend)-[:PURCHASED]->(product:Product)
WHERE NOT (user)-[:PURCHASED]->(product)
RETURN product.name, COUNT(*) as friend_purchases
ORDER BY friend_purchases DESC;

// Shortest path between people
MATCH path = shortestPath((person1:Person {name: 'John Doe'})-[*]-(person2:Person {name: 'Alice Johnson'}))
RETURN path;
```

### Key-Value Stores

#### Redis Example
```bash
# Simple key-value operations
SET user:1001:profile '{"name":"John Doe","email":"john@email.com","last_login":"2024-01-15T10:30:00Z"}'
GET user:1001:profile
EXPIRE user:1001:profile 3600  # TTL of 1 hour

# Hash operations for structured data
HSET user:1001 name "John Doe" email "john@email.com" age 30
HGET user:1001 email
HGETALL user:1001
HINCRBY user:1001 login_count 1

# List operations for queues
LPUSH order_queue '{"order_id":"ORD001","customer_id":"CUST123","amount":99.99}'
RPOP order_queue

# Set operations for unique collections
SADD user:1001:tags "developer" "javascript" "python"
SISMEMBER user:1001:tags "python"
SINTER user:1001:tags user:1002:tags  # Common tags

# Sorted sets for leaderboards
ZADD leaderboard 1500 "player1" 1200 "player2" 1800 "player3"
ZREVRANGE leaderboard 0 9 WITHSCORES  # Top 10 players

# Pub/Sub for real-time features
PUBLISH notifications '{"user_id":1001,"message":"New order received","type":"order"}'
SUBSCRIBE notifications

# Geospatial operations
GEOADD locations 13.361389 38.115556 "Palermo" 15.087269 37.502669 "Catania"
GEORADIUS locations 15 37 200 km WITHDIST
```

---

## MongoDB Deep Dive

### Schema Design Patterns

#### Embedded vs Referenced Documents
```javascript
// Embedded approach (good for 1-to-few relationships)
{
  "_id": ObjectId("..."),
  "title": "Database Design Patterns",
  "author": "John Doe",
  "comments": [
    {
      "user": "Alice",
      "text": "Great article!",
      "date": ISODate("2024-01-15")
    },
    {
      "user": "Bob", 
      "text": "Very helpful",
      "date": ISODate("2024-01-16")
    }
  ]
}

// Referenced approach (good for 1-to-many or many-to-many)
// Posts collection
{
  "_id": ObjectId("post1"),
  "title": "Database Design Patterns",
  "author_id": ObjectId("author1"),
  "comment_ids": [ObjectId("comment1"), ObjectId("comment2")]
}

// Comments collection
{
  "_id": ObjectId("comment1"),
  "post_id": ObjectId("post1"),
  "user_id": ObjectId("user1"),
  "text": "Great article!",
  "date": ISODate("2024-01-15")
}
```

#### Advanced Schema Patterns

##### Extended Reference Pattern
```javascript
// Store frequently accessed fields from referenced document
{
  "_id": ObjectId("order1"),
  "customer": {
    "id": ObjectId("customer1"),
    "name": "John Doe",        // Duplicated for quick access
    "email": "john@email.com"  // Duplicated for quick access
  },
  "items": [...],
  "total": 999.99
}
```

##### Subset Pattern
```javascript
// Store only relevant subset of large documents
{
  "_id": ObjectId("product1"),
  "name": "Laptop Pro",
  "price": 1999.99,
  "recent_reviews": [  // Only last 5 reviews embedded
    {
      "user": "Alice",
      "rating": 5,
      "text": "Excellent!",
      "date": ISODate("2024-01-15")
    }
  ],
  "review_summary": {
    "average_rating": 4.5,
    "total_count": 127
  }
}
```

### Indexing Strategies

```javascript
// Compound indexes
db.orders.createIndex({ 
  "customer_id": 1, 
  "order_date": -1, 
  "status": 1 
});

// Text indexes for search
db.products.createIndex({ 
  "name": "text", 
  "description": "text" 
}, {
  weights: { name: 10, description: 1 }
});

// Geospatial indexes
db.stores.createIndex({ "location": "2dsphere" });

// Sparse indexes for optional fields
db.users.createIndex({ "phone": 1 }, { sparse: true });

// Partial indexes with filter expression
db.orders.createIndex(
  { "customer_id": 1, "order_date": -1 },
  { partialFilterExpression: { "status": { $in: ["pending", "processing"] } } }
);

// TTL indexes for automatic deletion
db.sessions.createIndex(
  { "expires_at": 1 },
  { expireAfterSeconds: 0 }
);
```

### Aggregation Framework

```javascript
// Complex analytics pipeline
db.orders.aggregate([
  // Stage 1: Match orders from last 30 days
  {
    $match: {
      order_date: { $gte: new Date(Date.now() - 30*24*60*60*1000) },
      status: "completed"
    }
  },
  
  // Stage 2: Unwind order items
  { $unwind: "$items" },
  
  // Stage 3: Join with products collection
  {
    $lookup: {
      from: "products",
      localField: "items.product_id",
      foreignField: "_id",
      as: "product_info"
    }
  },
  
  // Stage 4: Add calculated fields
  {
    $addFields: {
      "items.revenue": { $multiply: ["$items.price", "$items.quantity"] },
      "items.category": { $arrayElemAt: ["$product_info.category", 0] }
    }
  },
  
  // Stage 5: Group by category and calculate metrics
  {
    $group: {
      _id: "$items.category",
      total_revenue: { $sum: "$items.revenue" },
      total_quantity: { $sum: "$items.quantity" },
      avg_order_value: { $avg: "$total_amount" },
      unique_customers: { $addToSet: "$customer_id" }
    }
  },
  
  // Stage 6: Add customer count
  {
    $addFields: {
      customer_count: { $size: "$unique_customers" }
    }
  },
  
  // Stage 7: Sort by revenue
  { $sort: { total_revenue: -1 } },
  
  // Stage 8: Format output
  {
    $project: {
      category: "$_id",
      total_revenue: 1,
      total_quantity: 1,
      avg_order_value: { $round: ["$avg_order_value", 2] },
      customer_count: 1,
      _id: 0
    }
  }
]);
```

### Replication and Sharding

#### Replica Set Configuration
```javascript
// Replica set initialization
rs.initiate({
  _id: "myReplicaSet",
  members: [
    { _id: 0, host: "mongo1.example.com:27017", priority: 2 },
    { _id: 1, host: "mongo2.example.com:27017", priority: 1 },
    { _id: 2, host: "mongo3.example.com:27017", arbiterOnly: true }
  ]
});

// Read preferences
db.orders.find().readPref("secondary");  // Read from secondary
db.orders.find().readPref("primaryPreferred");  // Prefer primary, fallback to secondary
```

#### Sharding Setup
```javascript
// Enable sharding on database
sh.enableSharding("ecommerce");

// Shard collection by customer_id (good distribution)
sh.shardCollection("ecommerce.orders", { "customer_id": 1 });

// Compound shard key for better performance
sh.shardCollection("ecommerce.user_activity", { 
  "user_id": 1, 
  "activity_date": 1 
});

// Check shard distribution
db.orders.getShardDistribution();
```

---

## Cassandra and Wide Column Stores

### Data Modeling Principles

#### Query-First Design
```sql
-- Design tables based on queries, not entities

-- Query 1: Get user's recent activity
CREATE TABLE user_activity_by_user (
    user_id UUID,
    activity_time TIMESTAMP,
    activity_type TEXT,
    activity_data TEXT,
    PRIMARY KEY (user_id, activity_time)
) WITH CLUSTERING ORDER BY (activity_time DESC);

-- Query 2: Get all activities of a specific type in time range
CREATE TABLE activity_by_type (
    activity_type TEXT,
    activity_time TIMESTAMP,
    user_id UUID,
    activity_data TEXT,
    PRIMARY KEY (activity_type, activity_time)
) WITH CLUSTERING ORDER BY (activity_time DESC);

-- Both tables store same data but optimized for different queries
```

#### Denormalization Strategies
```sql
-- Customer orders table with denormalized customer info
CREATE TABLE orders_by_customer (
    customer_id UUID,
    order_date DATE,
    order_id UUID,
    customer_name TEXT,     -- Denormalized
    customer_email TEXT,    -- Denormalized
    order_total DECIMAL,
    order_status TEXT,
    product_names LIST<TEXT>,  -- Denormalized product info
    PRIMARY KEY ((customer_id, order_date), order_id)
);

-- Product sales summary with denormalized metrics
CREATE TABLE product_sales_daily (
    product_id UUID,
    sale_date DATE,
    product_name TEXT,      -- Denormalized
    category TEXT,          -- Denormalized
    daily_quantity COUNTER,
    daily_revenue COUNTER,
    PRIMARY KEY (product_id, sale_date)
);
```

### Advanced Cassandra Features

#### Collections and UDTs
```sql
-- User-defined types
CREATE TYPE address (
    street TEXT,
    city TEXT,
    state TEXT,
    zip_code TEXT,
    country TEXT
);

CREATE TYPE phone (
    type TEXT,
    number TEXT
);

-- Using collections and UDTs
CREATE TABLE customers (
    customer_id UUID PRIMARY KEY,
    name TEXT,
    addresses MAP<TEXT, FROZEN<address>>,  -- Map of address types
    phones SET<FROZEN<phone>>,             -- Set of phone numbers
    preferences MAP<TEXT, TEXT>,           -- Key-value preferences
    order_history LIST<UUID>,              -- List of order IDs
    tags SET<TEXT>                         -- Set of customer tags
);

-- Querying collections
SELECT name, addresses['home'], phones, tags
FROM customers
WHERE customer_id = 123e4567-e89b-12d3-a456-426614174000;

-- Updating collections
UPDATE customers
SET tags = tags + {'vip', 'preferred'}
WHERE customer_id = 123e4567-e89b-12d3-a456-426614174000;
```

#### Counters and Time-to-Live
```sql
-- Counter columns for metrics
CREATE TABLE page_views (
    page_url TEXT,
    view_date DATE,
    view_count COUNTER,
    unique_visitors COUNTER,
    PRIMARY KEY (page_url, view_date)
);

-- Increment counters
UPDATE page_views
SET view_count = view_count + 1,
    unique_visitors = unique_visitors + 1
WHERE page_url = '/products/laptop-pro'
AND view_date = '2024-01-15';

-- TTL for automatic data expiration
CREATE TABLE user_sessions (
    session_id UUID PRIMARY KEY,
    user_id UUID,
    login_time TIMESTAMP,
    session_data TEXT
) WITH default_time_to_live = 3600;  -- 1 hour TTL

-- Per-row TTL
INSERT INTO user_sessions (session_id, user_id, login_time, session_data)
VALUES (uuid(), 123e4567-e89b-12d3-a456-426614174000, toTimeStamp(now()), '{}')
USING TTL 7200;  -- 2 hour TTL for this row
```

---

## Graph Databases

### Graph Modeling Patterns

#### Social Network Example
```cypher
// Create diverse node types
CREATE (john:Person {id: 'john123', name: 'John Doe', age: 30, location: 'NYC'})
CREATE (jane:Person {id: 'jane456', name: 'Jane Smith', age: 28, location: 'LA'})
CREATE (tech_corp:Company {id: 'tech001', name: 'Tech Corp', industry: 'Technology'})
CREATE (dev_group:Group {id: 'dev001', name: 'JavaScript Developers', category: 'Professional'})
CREATE (js_skill:Skill {id: 'js001', name: 'JavaScript', category: 'Programming'})
CREATE (post1:Post {id: 'post001', title: 'Graph Databases Are Amazing', content: '...', timestamp: datetime()})

// Create rich relationships with properties
CREATE (john)-[:WORKS_FOR {since: date('2022-01-01'), position: 'Senior Developer', salary: 95000}]->(tech_corp)
CREATE (jane)-[:WORKS_FOR {since: date('2023-03-15'), position: 'Tech Lead', salary: 110000}]->(tech_corp)
CREATE (john)-[:FRIENDS_WITH {since: date('2020-05-10'), closeness: 8}]->(jane)
CREATE (john)-[:MEMBER_OF {since: date('2022-06-01'), role: 'Moderator'}]->(dev_group)
CREATE (john)-[:HAS_SKILL {proficiency: 'Expert', years_experience: 8}]->(js_skill)
CREATE (john)-[:AUTHORED {timestamp: datetime()}]->(post1)
CREATE (jane)-[:LIKED {timestamp: datetime()}]->(post1)
```

#### Complex Graph Queries
```cypher
// Find potential hires: friends of employees with specific skills
MATCH (employee:Person)-[:WORKS_FOR]->(company:Company {name: 'Tech Corp'})
MATCH (employee)-[:FRIENDS_WITH]-(friend:Person)
MATCH (friend)-[:HAS_SKILL]->(skill:Skill {name: 'JavaScript'})
WHERE NOT (friend)-[:WORKS_FOR]->(company)
RETURN friend.name, friend.location, skill.name
ORDER BY friend.name;

// Recommendation engine: suggest connections
MATCH (user:Person {name: 'John Doe'})-[:FRIENDS_WITH]-(friend:Person)
MATCH (friend)-[:FRIENDS_WITH]-(potential:Person)
WHERE NOT (user)-[:FRIENDS_WITH]-(potential) AND user <> potential
WITH potential, COUNT(*) as mutual_friends
MATCH (potential)-[:HAS_SKILL]->(skill:Skill)<-[:HAS_SKILL]-(user)
WITH potential, mutual_friends, COUNT(skill) as common_skills
RETURN potential.name, mutual_friends, common_skills, 
       (mutual_friends * 2 + common_skills) as recommendation_score
ORDER BY recommendation_score DESC
LIMIT 10;

// Influence propagation: how information spreads
MATCH path = (source:Person {name: 'John Doe'})-[:FRIENDS_WITH*1..4]-(target:Person)
WHERE target.location = 'LA'
WITH target, [node in nodes(path) | node.name] as path_names, length(path) as hops
RETURN target.name, path_names, hops
ORDER BY hops, target.name;

// Collaborative filtering for content recommendation
MATCH (user:Person {name: 'John Doe'})-[:LIKED]->(post:Post)<-[:LIKED]-(similar_user:Person)
MATCH (similar_user)-[:LIKED]->(recommended_post:Post)
WHERE NOT (user)-[:LIKED]->(recommended_post)
WITH recommended_post, COUNT(similar_user) as similarity_score
RETURN recommended_post.title, similarity_score
ORDER BY similarity_score DESC
LIMIT 5;
```

---

## Key-Value Stores

### Advanced Redis Patterns

#### Session Management
```python
import redis
import json
import uuid
from datetime import datetime, timedelta

redis_client = redis.Redis(host='localhost', port=6379, db=0)

class SessionManager:
    def __init__(self, default_ttl=3600):
        self.default_ttl = default_ttl
    
    def create_session(self, user_id, user_data):
        session_id = str(uuid.uuid4())
        session_data = {
            'user_id': user_id,
            'user_data': user_data,
            'created_at': datetime.now().isoformat(),
            'last_accessed': datetime.now().isoformat()
        }
        
        # Store session with TTL
        redis_client.setex(
            f"session:{session_id}",
            self.default_ttl,
            json.dumps(session_data)
        )
        
        # Add to user's active sessions
        redis_client.sadd(f"user_sessions:{user_id}", session_id)
        
        return session_id
    
    def get_session(self, session_id):
        session_data = redis_client.get(f"session:{session_id}")
        if session_data:
            data = json.loads(session_data)
            # Update last accessed time
            data['last_accessed'] = datetime.now().isoformat()
            redis_client.setex(
                f"session:{session_id}",
                self.default_ttl,
                json.dumps(data)
            )
            return data
        return None
    
    def invalidate_session(self, session_id):
        session_data = self.get_session(session_id)
        if session_data:
            # Remove from user's active sessions
            redis_client.srem(f"user_sessions:{session_data['user_id']}", session_id)
        
        # Delete session
        redis_client.delete(f"session:{session_id}")
```

#### Caching with Cache-Aside Pattern
```python
class DatabaseCache:
    def __init__(self, redis_client, default_ttl=300):
        self.redis = redis_client
        self.default_ttl = default_ttl
    
    def get_user(self, user_id):
        # Try cache first
        cache_key = f"user:{user_id}"
        cached_user = self.redis.get(cache_key)
        
        if cached_user:
            return json.loads(cached_user)
        
        # Cache miss - fetch from database
        user = self.fetch_user_from_db(user_id)
        if user:
            # Store in cache
            self.redis.setex(
                cache_key,
                self.default_ttl,
                json.dumps(user)
            )
        
        return user
    
    def update_user(self, user_id, user_data):
        # Update database
        self.update_user_in_db(user_id, user_data)
        
        # Invalidate cache
        self.redis.delete(f"user:{user_id}")
        
        # Or update cache directly (write-through)
        # self.redis.setex(f"user:{user_id}", self.default_ttl, json.dumps(user_data))

    def get_user_orders(self, user_id, page=1, page_size=10):
        cache_key = f"user_orders:{user_id}:page:{page}:size:{page_size}"
        cached_orders = self.redis.get(cache_key)
        
        if cached_orders:
            return json.loads(cached_orders)
        
        orders = self.fetch_user_orders_from_db(user_id, page, page_size)
        if orders:
            # Cache with shorter TTL for dynamic data
            self.redis.setex(cache_key, 60, json.dumps(orders))
        
        return orders
```

---

## ACID vs BASE

### ACID Properties (Traditional RDBMS)

#### Atomicity Example
```sql
-- Bank transfer transaction
BEGIN TRANSACTION;

-- Debit from account A
UPDATE accounts 
SET balance = balance - 1000 
WHERE account_id = 'A123' AND balance >= 1000;

-- Check if debit was successful
IF @@ROWCOUNT = 0 BEGIN
    ROLLBACK TRANSACTION;
    RAISERROR('Insufficient funds', 16, 1);
    RETURN;
END;

-- Credit to account B
UPDATE accounts 
SET balance = balance + 1000 
WHERE account_id = 'B456';

-- Record transaction
INSERT INTO transactions (from_account, to_account, amount, transaction_date)
VALUES ('A123', 'B456', 1000, GETDATE());

COMMIT TRANSACTION;
```

#### Consistency and Isolation
```sql
-- Consistent state maintenance
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    total_amount DECIMAL(10,2) NOT NULL CHECK (total_amount >= 0),
    order_date DATE DEFAULT CURRENT_DATE,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

-- Isolation levels demonstration
-- Dirty read prevention
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
BEGIN TRANSACTION;
SELECT balance FROM accounts WHERE account_id = 'A123';
-- Other transaction cannot see uncommitted changes

-- Phantom read prevention  
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
BEGIN TRANSACTION;
SELECT COUNT(*) FROM orders WHERE customer_id = 123;
-- Other transactions cannot insert new orders for this customer
```

### BASE Properties (NoSQL Systems)

#### Basically Available
```javascript
// MongoDB with replica set - always available for reads
db.products.find({category: "electronics"}).readPref("secondary");

// Even if primary is down, can read from secondaries
// Write operations may be temporarily unavailable
```

#### Soft State
```javascript
// Data may be inconsistent across nodes temporarily
// Example: User profile updates propagating across shards

// Node 1 (immediate update)
db.users.updateOne(
  {user_id: "user123"},
  {$set: {email: "newemail@example.com", updated_at: new Date()}}
);

// Node 2 (may still have old data temporarily)
// Eventual consistency will sync the data
```

#### Eventual Consistency
```javascript
// DynamoDB example with eventual consistency
const AWS = require('aws-sdk');
const dynamodb = new AWS.DynamoDB.DocumentClient();

// Write to primary region
await dynamodb.put({
    TableName: 'Users',
    Item: {
        userId: 'user123',
        email: 'newemail@example.com',
        lastUpdated: Date.now()
    }
}).promise();

// Read from replica region (may be stale)
const result = await dynamodb.get({
    TableName: 'Users',
    Key: {userId: 'user123'},
    ConsistentRead: false  // Eventually consistent read
}).promise();

// Strong consistency read (when needed)
const strongResult = await dynamodb.get({
    TableName: 'Users',
    Key: {userId: 'user123'},
    ConsistentRead: true  // Strongly consistent read
}).promise();
```

---

## CAP Theorem

### Understanding the Trade-offs

#### Consistency + Availability (CA)
```sql
-- Traditional RDBMS with replication
-- Example: PostgreSQL with synchronous replication

-- Master-slave setup prioritizes consistency and availability
-- within a single network partition

-- postgresql.conf
synchronous_standby_names = 'standby1, standby2'
synchronous_commit = on

-- All writes wait for acknowledgment from standby
-- Guarantees consistency but sacrifices partition tolerance
```

#### Consistency + Partition Tolerance (CP)
```javascript
// MongoDB with majority write concern
db.orders.insertOne(
  {
    order_id: "ORD123",
    customer_id: "CUST456", 
    amount: 99.99
  },
  { 
    writeConcern: { 
      w: "majority",     // Wait for majority of replica set
      j: true,           // Wait for journal acknowledgment
      wtimeout: 5000     // Timeout after 5 seconds
    }
  }
);

// If network partition occurs:
// - Minority partition becomes read-only
// - Majority partition continues to operate
// - Guarantees consistency across partitions
```

#### Availability + Partition Tolerance (AP)
```javascript
// Cassandra with eventual consistency
// Write with ANY consistency level
await client.execute(
  'INSERT INTO users (user_id, name, email) VALUES (?, ?, ?)',
  [userId, name, email],
  { consistency: cassandra.types.consistencies.any }
);

// Read with ONE consistency level
const result = await client.execute(
  'SELECT * FROM users WHERE user_id = ?',
  [userId],
  { consistency: cassandra.types.consistencies.one }
);

// System remains available during network partitions
// but data may be temporarily inconsistent
```

---

## Data Consistency Models

### Strong Consistency
```python
# Example: Redis with transactions for strong consistency
import redis

def transfer_money(from_account, to_account, amount):
    r = redis.Redis()
    
    with r.pipeline() as pipe:
        while True:
            try:
                # Watch accounts for changes
                pipe.watch(f"account:{from_account}", f"account:{to_account}")
                
                # Get current balances
                from_balance = float(pipe.get(f"account:{from_account}") or 0)
                to_balance = float(pipe.get(f"account:{to_account}") or 0)
                
                # Check sufficient funds
                if from_balance < amount:
                    raise ValueError("Insufficient funds")
                
                # Start transaction
                pipe.multi()
                pipe.set(f"account:{from_account}", from_balance - amount)
                pipe.set(f"account:{to_account}", to_balance + amount)
                
                # Execute atomically
                pipe.execute()
                break
                
            except redis.WatchError:
                # Retry if accounts were modified during transaction
                continue
```

### Eventual Consistency
```javascript
// CouchDB/PouchDB conflict resolution
function resolveConflicts(doc, conflicts) {
  // Simple last-write-wins strategy
  let winner = doc;
  let latestTimestamp = new Date(doc.updated_at);
  
  conflicts.forEach(conflict => {
    const conflictTimestamp = new Date(conflict.updated_at);
    if (conflictTimestamp > latestTimestamp) {
      winner = conflict;
      latestTimestamp = conflictTimestamp;
    }
  });
  
  return winner;
}

// Application-level conflict resolution
function mergeUserProfiles(local, remote) {
  return {
    user_id: local.user_id,
    name: remote.updated_at > local.updated_at ? remote.name : local.name,
    email: remote.updated_at > local.updated_at ? remote.email : local.email,
    preferences: {
      ...local.preferences,
      ...remote.preferences  // Merge preferences
    },
    updated_at: Math.max(local.updated_at, remote.updated_at)
  };
}
```

### Causal Consistency
```python
# Vector clocks implementation for causal consistency
class VectorClock:
    def __init__(self, node_id, nodes):
        self.node_id = node_id
        self.clock = {node: 0 for node in nodes}
    
    def tick(self):
        """Increment own clock"""
        self.clock[self.node_id] += 1
        return self.clock.copy()
    
    def update(self, other_clock):
        """Update clock based on received message"""
        for node in self.clock:
            if node == self.node_id:
                self.clock[node] += 1
            else:
                self.clock[node] = max(self.clock[node], other_clock.get(node, 0))
        return self.clock.copy()
    
    def compare(self, other_clock):
        """Compare two vector clocks"""
        less_than = all(self.clock[node] <= other_clock.get(node, 0) 
                       for node in self.clock)
        greater_than = all(self.clock[node] >= other_clock.get(node, 0) 
                          for node in self.clock)
        
        if less_than and any(self.clock[node] < other_clock.get(node, 0) 
                            for node in self.clock):
            return "before"
        elif greater_than and any(self.clock[node] > other_clock.get(node, 0) 
                                 for node in self.clock):
            return "after"
        elif less_than and greater_than:
            return "equal"
        else:
            return "concurrent"

# Usage in distributed system
class DistributedCounter:
    def __init__(self, node_id, nodes):
        self.node_id = node_id
        self.vector_clock = VectorClock(node_id, nodes)
        self.value = 0
        self.history = []
    
    def increment(self):
        clock = self.vector_clock.tick()
        operation = {
            'type': 'increment',
            'value': 1,
            'timestamp': clock,
            'node': self.node_id
        }
        self.history.append(operation)
        self.value += 1
        return operation
    
    def apply_operation(self, operation):
        self.vector_clock.update(operation['timestamp'])
        # Apply operation based on causal order
        self.history.append(operation)
        self.value += operation['value']
```

---

## NewSQL Databases

### CockroachDB Example
```sql
-- Distributed ACID transactions
BEGIN;

-- Insert spans multiple nodes automatically
INSERT INTO accounts (id, balance, region) VALUES 
(1, 1000.00, 'us-east'),
(2, 2000.00, 'us-west'),
(3, 1500.00, 'eu-central');

-- Transfer money across regions with ACID guarantees
UPDATE accounts SET balance = balance - 500 WHERE id = 1;
UPDATE accounts SET balance = balance + 500 WHERE id = 2;

-- Add audit trail
INSERT INTO transactions (from_account, to_account, amount, timestamp)
VALUES (1, 2, 500.00, NOW());

COMMIT;

-- Geographic partitioning
ALTER TABLE users PARTITION BY LIST (region) (
  PARTITION us_east VALUES IN ('us-east'),
  PARTITION us_west VALUES IN ('us-west'),
  PARTITION europe VALUES IN ('eu-central', 'eu-west')
);

-- Zone configuration for data locality
ALTER PARTITION us_east OF TABLE users 
CONFIGURE ZONE USING constraints = '[+region=us-east]';
```

### TiDB (MySQL-Compatible NewSQL)
```sql
-- Horizontal scaling with MySQL syntax
CREATE TABLE user_activities (
    id BIGINT AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    activity_type VARCHAR(50),
    activity_data JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id),
    KEY idx_user_time (user_id, created_at)
) SHARD_ROW_ID_BITS = 4;  -- TiDB-specific sharding

-- HTAP (Hybrid Transactional/Analytical Processing)
-- OLTP queries use row store (TiKV)
SELECT * FROM orders WHERE customer_id = 12345 ORDER BY order_date DESC LIMIT 10;

-- OLAP queries use column store (TiFlash)
SELECT /*+ read_from_storage(tiflash[sales_summary]) */
    product_category,
    SUM(sales_amount) as total_sales,
    COUNT(DISTINCT customer_id) as unique_customers
FROM sales_summary
WHERE sale_date >= '2024-01-01'
GROUP BY product_category
ORDER BY total_sales DESC;
```

---

## Interview Questions

### Conceptual Questions

**Q1: When would you choose a document database over a relational database?**

**Answer:**
- **Flexible Schema**: When data structure varies significantly (e.g., product catalogs)
- **Nested Data**: When you have naturally hierarchical data (e.g., user profiles with addresses, preferences)
- **Rapid Development**: When schema changes frequently during development
- **JSON/Document Storage**: When application naturally works with JSON documents
- **Horizontal Scaling**: When you need to scale across multiple servers

**Examples:**
- Content management systems
- Product catalogs with varying attributes
- User profiles and preferences
- IoT sensor data with different schemas

**Q2: Explain the trade-offs between consistency and availability in the CAP theorem.**

**Answer:**
- **CP Systems** (Consistency + Partition Tolerance):
  - Examples: MongoDB, HBase, Redis Cluster
  - Become unavailable during network partitions
  - Guarantee data consistency across all nodes
  - Good for financial systems, inventory management

- **AP Systems** (Availability + Partition Tolerance):
  - Examples: Cassandra, DynamoDB, CouchDB
  - Remain available during network partitions
  - May serve stale or inconsistent data temporarily
  - Good for social media, content delivery, analytics

**Q3: How do you handle transactions in NoSQL databases?**

**Answer:**
Different approaches depending on the database:

- **MongoDB**: Multi-document ACID transactions within replica sets
- **Cassandra**: Lightweight transactions with IF conditions, batch operations
- **DynamoDB**: Conditional writes, transactions for up to 25 items
- **Application-level**: Saga pattern, two-phase commit, compensation actions

### Design Questions

**Q4: Design a data model for a social media platform using both SQL and NoSQL approaches.**

**SQL Approach:**
```sql
-- Normalized relational design
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    username VARCHAR(50) UNIQUE,
    email VARCHAR(100) UNIQUE,
    created_at TIMESTAMP
);

CREATE TABLE posts (
    post_id BIGINT PRIMARY KEY,
    user_id BIGINT,
    content TEXT,
    created_at TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);

CREATE TABLE follows (
    follower_id BIGINT,
    following_id BIGINT,
    created_at TIMESTAMP,
    PRIMARY KEY (follower_id, following_id),
    FOREIGN KEY (follower_id) REFERENCES users(user_id),
    FOREIGN KEY (following_id) REFERENCES users(user_id)
);
```

**NoSQL Approach (MongoDB):**
```javascript
// User document with embedded followers/following
{
  "_id": ObjectId("..."),
  "username": "johndoe",
  "email": "john@example.com",
  "profile": {
    "bio": "Software developer",
    "location": "NYC",
    "website": "john.dev"
  },
  "followers": [
    {"user_id": ObjectId("..."), "username": "alice", "followed_at": ISODate("...")},
    {"user_id": ObjectId("..."), "username": "bob", "followed_at": ISODate("...")}
  ],
  "following_count": 150,
  "followers_count": 200,
  "created_at": ISODate("...")
}

// Posts collection with denormalized user info
{
  "_id": ObjectId("..."),
  "user": {
    "user_id": ObjectId("..."),
    "username": "johndoe",
    "avatar_url": "https://..."
  },
  "content": "Just learned about NoSQL databases!",
  "media": [
    {"type": "image", "url": "https://..."}
  ],
  "likes": [
    {"user_id": ObjectId("..."), "username": "alice", "liked_at": ISODate("...")}
  ],
  "like_count": 25,
  "created_at": ISODate("...")
}
```

**Q5: How would you implement a recommendation system using a graph database?**

**Answer:**
```cypher
// 1. Collaborative filtering
MATCH (user:User {id: 'user123'})-[:LIKED]->(item:Item)<-[:LIKED]-(similar:User)
MATCH (similar)-[:LIKED]->(recommendation:Item)
WHERE NOT (user)-[:LIKED]->(recommendation)
WITH recommendation, COUNT(similar) as similarity_score
RETURN recommendation.title, similarity_score
ORDER BY similarity_score DESC
LIMIT 10;

// 2. Content-based filtering
MATCH (user:User {id: 'user123'})-[:LIKED]->(item:Item)-[:HAS_GENRE]->(genre:Genre)
MATCH (recommendation:Item)-[:HAS_GENRE]->(genre)
WHERE NOT (user)-[:LIKED]->(recommendation)
WITH recommendation, COUNT(genre) as genre_matches
RETURN recommendation.title, genre_matches
ORDER BY genre_matches DESC
LIMIT 10;

// 3. Hybrid approach with weighted scoring
MATCH (user:User {id: 'user123'})
CALL {
  WITH user
  MATCH (user)-[:LIKED]->(item:Item)<-[:LIKED]-(similar:User)
  MATCH (similar)-[:LIKED]->(rec:Item)
  WHERE NOT (user)-[:LIKED]->(rec)
  RETURN rec, COUNT(similar) * 0.6 as collab_score
}
CALL {
  WITH user
  MATCH (user)-[:LIKED]->(item:Item)-[:HAS_GENRE]->(genre:Genre)
  MATCH (rec:Item)-[:HAS_GENRE]->(genre)
  WHERE NOT (user)-[:LIKED]->(rec)
  RETURN rec, COUNT(genre) * 0.4 as content_score
}
WITH rec, collab_score + content_score as total_score
RETURN rec.title, total_score
ORDER BY total_score DESC
LIMIT 10;
```

### Performance and Scaling

**Q6: How would you optimize a MongoDB collection with 100 million documents?**

**Answer:**
1. **Indexing Strategy:**
```javascript
// Compound indexes for common query patterns
db.collection.createIndex({"user_id": 1, "timestamp": -1});
db.collection.createIndex({"category": 1, "status": 1, "priority": -1});

// Partial indexes for filtering
db.collection.createIndex(
  {"created_at": 1},
  {partialFilterExpression: {"status": {$in: ["active", "pending"]}}}
);
```

2. **Sharding:**
```javascript
// Choose good shard key (high cardinality, even distribution)
sh.shardCollection("app.collection", {"user_id": "hashed"});
// or compound shard key
sh.shardCollection("app.collection", {"region": 1, "user_id": 1});
```

3. **Schema Optimization:**
```javascript
// Use shorter field names for large collections
{
  "u": "user123",        // instead of "user_id"
  "ts": ISODate("..."),  // instead of "timestamp"
  "st": "active"         // instead of "status"
}
```

**Q7: Design a caching strategy for a high-traffic e-commerce site using Redis.**

**Answer:**
```python
# Multi-layer caching strategy
class EcommerceCacheManager:
    def __init__(self):
        self.redis = redis.Redis()
    
    # L1: Hot data cache (very short TTL)
    def cache_hot_products(self, products):
        pipe = self.redis.pipeline()
        for product in products:
            pipe.setex(f"hot:product:{product['id']}", 300, json.dumps(product))
        pipe.execute()
    
    # L2: Product catalog cache (medium TTL)
    def cache_product(self, product_id, product_data):
        self.redis.setex(f"product:{product_id}", 1800, json.dumps(product_data))
    
    # L3: User session cache
    def cache_user_cart(self, user_id, cart_data):
        self.redis.setex(f"cart:{user_id}", 3600, json.dumps(cart_data))
    
    # L4: Search results cache
    def cache_search_results(self, query, filters, results):
        cache_key = f"search:{hash(query + str(sorted(filters.items())))}"
        self.redis.setex(cache_key, 600, json.dumps(results))
    
    # Cache invalidation patterns
    def invalidate_product(self, product_id):
        keys_to_delete = [
            f"product:{product_id}",
            f"hot:product:{product_id}"
        ]
        # Also invalidate related search caches
        search_keys = self.redis.keys(f"search:*{product_id}*")
        keys_to_delete.extend(search_keys)
        
        if keys_to_delete:
            self.redis.delete(*keys_to_delete)
```

### Data Modeling

**Q8: Model a time-series IoT sensor data system using Cassandra.**

**Answer:**
```sql
-- Time-series table design
CREATE TABLE sensor_readings (
    sensor_id UUID,
    reading_date DATE,
    reading_time TIMESTAMP,
    temperature DOUBLE,
    humidity DOUBLE,
    pressure DOUBLE,
    battery_level DOUBLE,
    PRIMARY KEY ((sensor_id, reading_date), reading_time)
) WITH CLUSTERING ORDER BY (reading_time DESC)
AND compaction = {'class': 'TimeWindowCompactionStrategy', 'compaction_window_unit': 'HOURS', 'compaction_window_size': 24};

-- Aggregated hourly data
CREATE TABLE hourly_sensor_summary (
    sensor_id UUID,
    hour_bucket TIMESTAMP,
    avg_temperature DOUBLE,
    min_temperature DOUBLE,
    max_temperature DOUBLE,
    avg_humidity DOUBLE,
    reading_count COUNTER,
    PRIMARY KEY (sensor_id, hour_bucket)
) WITH CLUSTERING ORDER BY (hour_bucket DESC);

-- Daily summary by location
CREATE TABLE daily_location_summary (
    location TEXT,
    summary_date DATE,
    sensor_count INT,
    avg_temperature DOUBLE,
    avg_humidity DOUBLE,
    alerts_count COUNTER,
    PRIMARY KEY (location, summary_date)
) WITH CLUSTERING ORDER BY (summary_date DESC);

-- Query patterns:
-- 1. Recent readings for a sensor
SELECT * FROM sensor_readings 
WHERE sensor_id = ? AND reading_date = ?
ORDER BY reading_time DESC LIMIT 100;

-- 2. Hourly aggregates for analysis
SELECT * FROM hourly_sensor_summary
WHERE sensor_id = ?
AND hour_bucket >= ? AND hour_bucket <= ?;
```

**Q9: How would you handle eventual consistency in a distributed order processing system?**

**Answer:**
1. **Saga Pattern Implementation:**
```javascript
// Order processing saga
class OrderProcessingSaga {
  async processOrder(orderData) {
    const sagaId = generateSagaId();
    const steps = [
      { service: 'inventory', action: 'reserve', compensate: 'release' },
      { service: 'payment', action: 'charge', compensate: 'refund' },
      { service: 'shipping', action: 'schedule', compensate: 'cancel' },
      { service: 'order', action: 'confirm', compensate: 'reject' }
    ];
    
    try {
      for (const step of steps) {
        await this.executeStep(sagaId, step, orderData);
      }
      await this.markSagaCompleted(sagaId);
    } catch (error) {
      await this.compensate(sagaId, steps);
      throw error;
    }
  }
}
```

2. **Event Sourcing for Consistency:**
```javascript
// Event store for order events
const orderEvents = [
  { type: 'OrderCreated', orderId: 'ORD123', data: {...} },
  { type: 'InventoryReserved', orderId: 'ORD123', items: [...] },
  { type: 'PaymentProcessed', orderId: 'ORD123', amount: 99.99 },
  { type: 'OrderShipped', orderId: 'ORD123', trackingNumber: 'TRK456' }
];

// Eventual consistency through event replay
function rebuildOrderState(orderId) {
  const events = getEventsForOrder(orderId);
  return events.reduce((state, event) => {
    return applyEvent(state, event);
  }, {});
}
```

---

## Key Takeaways

1. **Choose the right tool**: Different NoSQL databases excel in different use cases
2. **Understand trade-offs**: CAP theorem implications for your specific requirements
3. **Design for queries**: NoSQL modeling should be query-driven, not entity-driven
4. **Embrace denormalization**: It's often necessary and beneficial in NoSQL
5. **Plan for consistency**: Understand eventual consistency and implement appropriate patterns
6. **Monitor and optimize**: NoSQL databases require different optimization approaches
7. **Hybrid approaches**: Consider polyglot persistence for complex applications

Remember: NoSQL doesn't mean "no structure" - it means choosing the right structure for your specific use case and query patterns.
