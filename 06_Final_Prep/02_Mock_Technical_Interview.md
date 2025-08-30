# Mock Technical Interview (Day 58)

## 🎯 Objectives
- Simulate real technical interview conditions
- Practice coding problems across all topics
- Develop time management and communication skills
- Build confidence through realistic practice

## 🕐 Interview Simulation Schedule

### **Morning Session (2 hours)**
- **15 minutes**: Technical discussion and warm-up
- **45 minutes**: Coding problem (medium difficulty)
- **30 minutes**: SQL query optimization challenge
- **30 minutes**: System design mini-question

### **Afternoon Session (2 hours)**
- **45 minutes**: Complex coding problem (hard difficulty)
- **45 minutes**: Architecture and trade-offs discussion
- **30 minutes**: Behavioral questions and STAR stories

## 💻 Coding Problems with Solutions

### **Problem 1: Data Pipeline Rate Limiter (Medium)**

**Question:**
"Design and implement a rate limiter for API calls in a data pipeline. The rate limiter should support different limits per API key and handle burst traffic gracefully."

**Expected Approach:**
```
1. Requirements Clarification (5 minutes):
   - What type of rate limiting? (Fixed window, sliding window, token bucket)
   - Distributed or single machine?
   - Storage backend? (Redis, in-memory)
   - Performance requirements?

2. High-Level Design (10 minutes):
   - Choose token bucket algorithm for burst handling
   - Redis for distributed storage
   - Async implementation for performance

3. Implementation (25 minutes)
4. Testing and Edge Cases (5 minutes)
```

**Complete Solution:**

```python
import asyncio
import time
import redis
from typing import Dict, Optional
import json
import logging

class DistributedRateLimiter:
    """
    Token bucket rate limiter with Redis backend for distributed systems
    """
    
    def __init__(self, redis_client: redis.Redis, default_rate: int = 100, 
                 default_burst: int = 10):
        self.redis = redis_client
        self.default_rate = default_rate  # tokens per minute
        self.default_burst = default_burst  # max burst size
        self.logger = logging.getLogger(__name__)
        
        # Lua script for atomic token bucket operations
        self.lua_script = self.redis.register_script("""
            local key = KEYS[1]
            local rate = tonumber(ARGV[1])
            local burst = tonumber(ARGV[2])
            local requested = tonumber(ARGV[3])
            local now = tonumber(ARGV[4])
            
            -- Get current bucket state
            local bucket = redis.call('HMGET', key, 'tokens', 'last_refill')
            local tokens = tonumber(bucket[1]) or burst
            local last_refill = tonumber(bucket[2]) or now
            
            -- Calculate tokens to add based on time elapsed
            local elapsed = math.max(0, now - last_refill)
            local tokens_to_add = math.floor(elapsed / 60 * rate)
            tokens = math.min(burst, tokens + tokens_to_add)
            
            -- Check if request can be fulfilled
            if tokens >= requested then
                tokens = tokens - requested
                
                -- Update bucket state
                redis.call('HMSET', key, 'tokens', tokens, 'last_refill', now)
                redis.call('EXPIRE', key, 3600)  -- 1 hour TTL
                
                return {1, tokens}  -- Success, remaining tokens
            else
                -- Update last_refill time even on failure
                redis.call('HMSET', key, 'tokens', tokens, 'last_refill', now)
                redis.call('EXPIRE', key, 3600)
                
                return {0, tokens}  -- Failure, current tokens
            end
        """)
    
    async def is_allowed(self, api_key: str, requested_tokens: int = 1,
                        custom_rate: Optional[int] = None,
                        custom_burst: Optional[int] = None) -> Dict:
        """
        Check if request is allowed and consume tokens
        
        Args:
            api_key: Unique identifier for rate limiting
            requested_tokens: Number of tokens to consume
            custom_rate: Override default rate for this API key
            custom_burst: Override default burst for this API key
            
        Returns:
            Dict with allowed status and metadata
        """
        try:
            rate = custom_rate or self.default_rate
            burst = custom_burst or self.default_burst
            now = time.time()
            
            key = f"rate_limit:{api_key}"
            
            # Execute atomic Lua script
            result = self.lua_script(
                keys=[key],
                args=[rate, burst, requested_tokens, now]
            )
            
            allowed = bool(result[0])
            remaining_tokens = result[1]
            
            # Calculate time until next token
            time_until_next = 60 / rate if rate > 0 else 0
            
            return {
                'allowed': allowed,
                'remaining_tokens': remaining_tokens,
                'rate_limit': rate,
                'burst_limit': burst,
                'time_until_reset': time_until_next,
                'api_key': api_key
            }
            
        except Exception as e:
            self.logger.error(f"Rate limiter error: {e}")
            # Fail open - allow request but log error
            return {
                'allowed': True,
                'error': str(e),
                'fallback': True
            }
    
    async def get_status(self, api_key: str) -> Dict:
        """Get current rate limit status without consuming tokens"""
        try:
            key = f"rate_limit:{api_key}"
            bucket = await self.redis.hmget(key, 'tokens', 'last_refill')
            
            if bucket[0] is None:
                return {
                    'tokens': self.default_burst,
                    'last_refill': time.time(),
                    'initialized': False
                }
            
            return {
                'tokens': int(bucket[0]),
                'last_refill': float(bucket[1]),
                'initialized': True
            }
            
        except Exception as e:
            self.logger.error(f"Status check error: {e}")
            return {'error': str(e)}
    
    async def reset_limit(self, api_key: str) -> bool:
        """Reset rate limit for an API key"""
        try:
            key = f"rate_limit:{api_key}"
            await self.redis.delete(key)
            return True
        except Exception as e:
            self.logger.error(f"Reset error: {e}")
            return False

# Usage example and testing
class DataPipelineClient:
    """Example client using the rate limiter"""
    
    def __init__(self, rate_limiter: DistributedRateLimiter):
        self.rate_limiter = rate_limiter
        self.session = None  # aiohttp session would go here
    
    async def fetch_data(self, api_key: str, url: str, 
                        retry_count: int = 3) -> Dict:
        """Fetch data with rate limiting and retry logic"""
        
        for attempt in range(retry_count):
            # Check rate limit
            limit_result = await self.rate_limiter.is_allowed(api_key)
            
            if not limit_result['allowed']:
                wait_time = limit_result.get('time_until_reset', 1)
                self.logger.warning(
                    f"Rate limited for {api_key}, waiting {wait_time}s"
                )
                await asyncio.sleep(wait_time)
                continue
            
            try:
                # Simulate API call
                response = await self._make_request(url)
                return {
                    'success': True,
                    'data': response,
                    'rate_limit_info': limit_result
                }
                
            except Exception as e:
                if attempt == retry_count - 1:
                    raise
                await asyncio.sleep(2 ** attempt)  # Exponential backoff
        
        raise Exception(f"Failed after {retry_count} attempts")
    
    async def _make_request(self, url: str):
        """Simulate HTTP request"""
        await asyncio.sleep(0.1)  # Simulate network delay
        return {"data": f"Response from {url}"}

# Testing and demonstration
async def demonstrate_rate_limiter():
    """Comprehensive testing of rate limiter"""
    
    # Setup
    redis_client = redis.Redis(host='localhost', port=6379, decode_responses=True)
    rate_limiter = DistributedRateLimiter(
        redis_client, 
        default_rate=60,  # 60 requests per minute
        default_burst=10  # max 10 burst requests
    )
    
    client = DataPipelineClient(rate_limiter)
    
    # Test 1: Normal usage within limits
    print("Test 1: Normal usage")
    for i in range(5):
        result = await rate_limiter.is_allowed("test_api_key")
        print(f"Request {i+1}: {result['allowed']}, "
              f"Remaining: {result['remaining_tokens']}")
    
    # Test 2: Burst limit exceeded
    print("\nTest 2: Burst limit test")
    for i in range(15):
        result = await rate_limiter.is_allowed("burst_test_key")
        print(f"Burst {i+1}: {result['allowed']}")
    
    # Test 3: Token refill over time
    print("\nTest 3: Token refill (waiting 5 seconds)")
    await asyncio.sleep(5)
    result = await rate_limiter.is_allowed("burst_test_key")
    print(f"After wait: {result['allowed']}, Tokens: {result['remaining_tokens']}")
    
    # Test 4: Data pipeline integration
    print("\nTest 4: Data pipeline integration")
    try:
        response = await client.fetch_data("pipeline_key", "https://api.example.com/data")
        print(f"Pipeline success: {response['success']}")
    except Exception as e:
        print(f"Pipeline error: {e}")

# Performance testing
async def performance_test():
    """Test rate limiter performance under load"""
    
    redis_client = redis.Redis(host='localhost', port=6379, decode_responses=True)
    rate_limiter = DistributedRateLimiter(redis_client)
    
    start_time = time.time()
    tasks = []
    
    # Create 1000 concurrent requests
    for i in range(1000):
        task = rate_limiter.is_allowed(f"perf_test_{i % 10}")
        tasks.append(task)
    
    results = await asyncio.gather(*tasks)
    end_time = time.time()
    
    allowed_count = sum(1 for r in results if r.get('allowed', False))
    total_time = end_time - start_time
    
    print(f"Performance Test Results:")
    print(f"Total requests: {len(results)}")
    print(f"Allowed requests: {allowed_count}")
    print(f"Total time: {total_time:.2f}s")
    print(f"Requests per second: {len(results)/total_time:.2f}")

if __name__ == "__main__":
    # Run demonstrations
    asyncio.run(demonstrate_rate_limiter())
    asyncio.run(performance_test())
```

**Interview Discussion Points:**
- **Algorithm Choice**: Why token bucket over fixed/sliding window?
- **Atomicity**: How Lua scripts ensure race condition safety
- **Error Handling**: Fail-open vs fail-closed strategies
- **Performance**: Redis operations and connection pooling
- **Scalability**: Distributed rate limiting challenges

---

### **Problem 2: Real-time Data Deduplication (Hard)**

**Question:**
"Design a system to detect and handle duplicate records in a real-time data stream. The system should handle 100K events/second and detect duplicates within a 1-hour sliding window."

**Expected Approach:**
```
1. Requirements Analysis (10 minutes):
   - Duplicate detection criteria (exact match vs fuzzy)
   - Memory constraints and storage requirements
   - Latency requirements for detection
   - What to do with duplicates (drop, flag, dedupe)

2. System Design (15 minutes):
   - Choose appropriate data structures (Bloom filter, hash tables)
   - Memory management strategy
   - Sliding window implementation

3. Implementation (15 minutes)
4. Optimization and Testing (5 minutes)
```

**Complete Solution:**

```python
import hashlib
import time
import asyncio
from collections import defaultdict, deque
from typing import Dict, Any, Optional, Set, Tuple
import redis
import json
import logging
from dataclasses import dataclass, asdict
from datetime import datetime, timedelta
import mmh3  # MurmurHash for Bloom filter

@dataclass
class Event:
    """Event data structure"""
    event_id: str
    user_id: str
    event_type: str
    timestamp: float
    data: Dict[str, Any]
    
    def get_dedup_key(self) -> str:
        """Generate deduplication key based on business logic"""
        # Example: dedupe based on user_id + event_type + critical_data
        critical_data = {
            'amount': self.data.get('amount'),
            'transaction_id': self.data.get('transaction_id')
        }
        key_data = f"{self.user_id}:{self.event_type}:{json.dumps(critical_data, sort_keys=True)}"
        return hashlib.sha256(key_data.encode()).hexdigest()

class BloomFilter:
    """Memory-efficient probabilistic data structure for duplicate detection"""
    
    def __init__(self, expected_items: int = 1000000, false_positive_rate: float = 0.01):
        self.expected_items = expected_items
        self.false_positive_rate = false_positive_rate
        
        # Calculate optimal parameters
        self.bit_array_size = self._optimal_bit_array_size()
        self.hash_count = self._optimal_hash_count()
        
        # Bit array (using bytearray for memory efficiency)
        self.bit_array = bytearray(self.bit_array_size // 8 + 1)
        
        self.logger = logging.getLogger(__name__)
        
    def _optimal_bit_array_size(self) -> int:
        """Calculate optimal bit array size"""
        import math
        size = -(self.expected_items * math.log(self.false_positive_rate)) / (math.log(2) ** 2)
        return int(size)
    
    def _optimal_hash_count(self) -> int:
        """Calculate optimal number of hash functions"""
        import math
        count = (self.bit_array_size / self.expected_items) * math.log(2)
        return int(count)
    
    def _get_hash_values(self, key: str) -> list:
        """Generate multiple hash values using different seeds"""
        hashes = []
        for i in range(self.hash_count):
            hash_val = mmh3.hash(key, seed=i) % self.bit_array_size
            hashes.append(abs(hash_val))
        return hashes
    
    def add(self, key: str) -> None:
        """Add key to bloom filter"""
        for hash_val in self._get_hash_values(key):
            byte_index = hash_val // 8
            bit_index = hash_val % 8
            self.bit_array[byte_index] |= (1 << bit_index)
    
    def contains(self, key: str) -> bool:
        """Check if key might be in the set (no false negatives)"""
        for hash_val in self._get_hash_values(key):
            byte_index = hash_val // 8
            bit_index = hash_val % 8
            if not (self.bit_array[byte_index] & (1 << bit_index)):
                return False
        return True
    
    def clear(self) -> None:
        """Clear the bloom filter"""
        self.bit_array = bytearray(self.bit_array_size // 8 + 1)

class SlidingWindowDeduplicator:
    """
    Real-time deduplication with sliding window using hybrid approach:
    - Bloom filter for fast probabilistic checks
    - Redis for exact duplicate tracking
    - Sliding window for time-based expiration
    """
    
    def __init__(self, 
                 window_size_seconds: int = 3600,
                 redis_client: Optional[redis.Redis] = None,
                 bloom_filter_size: int = 1000000):
        
        self.window_size = window_size_seconds
        self.redis = redis_client or redis.Redis(host='localhost', port=6379)
        self.logger = logging.getLogger(__name__)
        
        # Bloom filter for fast checks
        self.bloom_filter = BloomFilter(expected_items=bloom_filter_size)
        
        # In-memory sliding window for recent events
        self.recent_events: deque = deque()
        self.event_timestamps: Dict[str, float] = {}
        
        # Statistics
        self.stats = {
            'total_events': 0,
            'duplicates_found': 0,
            'bloom_filter_hits': 0,
            'exact_matches': 0
        }
        
        # Start cleanup task
        self._cleanup_task = None
    
    async def start(self):
        """Start the deduplicator background tasks"""
        self._cleanup_task = asyncio.create_task(self._periodic_cleanup())
    
    async def stop(self):
        """Stop the deduplicator"""
        if self._cleanup_task:
            self._cleanup_task.cancel()
    
    async def is_duplicate(self, event: Event) -> Tuple[bool, Dict[str, Any]]:
        """
        Check if event is a duplicate
        
        Returns:
            Tuple of (is_duplicate, metadata)
        """
        self.stats['total_events'] += 1
        
        dedup_key = event.get_dedup_key()
        current_time = time.time()
        
        # Step 1: Fast Bloom filter check
        if not self.bloom_filter.contains(dedup_key):
            # Definitely not a duplicate
            await self._add_event(dedup_key, event, current_time)
            return False, {
                'method': 'bloom_filter',
                'confidence': 'high',
                'processing_time_ms': 0.1
            }
        
        self.stats['bloom_filter_hits'] += 1
        
        # Step 2: Exact check in Redis (distributed storage)
        start_time = time.time()
        
        try:
            # Check if key exists in Redis with sliding window
            existing_timestamp = await self._redis_get_timestamp(dedup_key)
            
            if existing_timestamp:
                time_diff = current_time - existing_timestamp
                
                if time_diff <= self.window_size:
                    # Found exact duplicate within window
                    self.stats['duplicates_found'] += 1
                    self.stats['exact_matches'] += 1
                    
                    return True, {
                        'method': 'exact_match',
                        'confidence': 'absolute',
                        'time_since_original': time_diff,
                        'processing_time_ms': (time.time() - start_time) * 1000
                    }
                else:
                    # Old duplicate, outside window
                    await self._update_event(dedup_key, event, current_time)
                    return False, {
                        'method': 'expired_duplicate',
                        'confidence': 'high',
                        'processing_time_ms': (time.time() - start_time) * 1000
                    }
            else:
                # Bloom filter false positive
                await self._add_event(dedup_key, event, current_time)
                return False, {
                    'method': 'bloom_false_positive',
                    'confidence': 'high',
                    'processing_time_ms': (time.time() - start_time) * 1000
                }
                
        except Exception as e:
            self.logger.error(f"Redis error in duplicate check: {e}")
            # Fallback to in-memory check
            return await self._fallback_check(dedup_key, event, current_time)
    
    async def _redis_get_timestamp(self, key: str) -> Optional[float]:
        """Get timestamp from Redis with error handling"""
        try:
            result = await self.redis.get(f"dedup:{key}")
            return float(result) if result else None
        except Exception as e:
            self.logger.error(f"Redis get error: {e}")
            return None
    
    async def _add_event(self, dedup_key: str, event: Event, timestamp: float):
        """Add event to all tracking structures"""
        # Add to Bloom filter
        self.bloom_filter.add(dedup_key)
        
        # Add to Redis with TTL
        try:
            await self.redis.setex(
                f"dedup:{dedup_key}", 
                self.window_size, 
                timestamp
            )
        except Exception as e:
            self.logger.error(f"Redis add error: {e}")
        
        # Add to in-memory structures
        self.recent_events.append((dedup_key, timestamp))
        self.event_timestamps[dedup_key] = timestamp
    
    async def _update_event(self, dedup_key: str, event: Event, timestamp: float):
        """Update existing event timestamp"""
        try:
            await self.redis.setex(
                f"dedup:{dedup_key}", 
                self.window_size, 
                timestamp
            )
        except Exception as e:
            self.logger.error(f"Redis update error: {e}")
        
        self.event_timestamps[dedup_key] = timestamp
    
    async def _fallback_check(self, dedup_key: str, event: Event, 
                             current_time: float) -> Tuple[bool, Dict[str, Any]]:
        """Fallback to in-memory check when Redis is unavailable"""
        
        if dedup_key in self.event_timestamps:
            time_diff = current_time - self.event_timestamps[dedup_key]
            
            if time_diff <= self.window_size:
                self.stats['duplicates_found'] += 1
                return True, {
                    'method': 'fallback_memory',
                    'confidence': 'medium',
                    'time_since_original': time_diff
                }
        
        # Add to in-memory only
        self.recent_events.append((dedup_key, current_time))
        self.event_timestamps[dedup_key] = current_time
        
        return False, {
            'method': 'fallback_memory',
            'confidence': 'medium'
        }
    
    async def _periodic_cleanup(self):
        """Clean up expired events from memory"""
        while True:
            try:
                await asyncio.sleep(60)  # Cleanup every minute
                current_time = time.time()
                cutoff_time = current_time - self.window_size
                
                # Clean up in-memory structures
                while (self.recent_events and 
                       self.recent_events[0][1] < cutoff_time):
                    key, timestamp = self.recent_events.popleft()
                    if key in self.event_timestamps:
                        if self.event_timestamps[key] <= cutoff_time:
                            del self.event_timestamps[key]
                
                self.logger.info(f"Cleanup completed. In-memory events: {len(self.recent_events)}")
                
            except asyncio.CancelledError:
                break
            except Exception as e:
                self.logger.error(f"Cleanup error: {e}")
    
    def get_statistics(self) -> Dict[str, Any]:
        """Get deduplication statistics"""
        total = max(self.stats['total_events'], 1)
        
        return {
            **self.stats,
            'duplicate_rate': self.stats['duplicates_found'] / total,
            'bloom_filter_efficiency': self.stats['bloom_filter_hits'] / total,
            'memory_events': len(self.recent_events),
            'window_size_hours': self.window_size / 3600
        }

# Real-time processing pipeline with deduplication
class DeduplicationPipeline:
    """Complete pipeline demonstrating real-time deduplication"""
    
    def __init__(self):
        self.deduplicator = SlidingWindowDeduplicator(
            window_size_seconds=3600,  # 1 hour window
            bloom_filter_size=1000000
        )
        self.processed_count = 0
        self.duplicate_count = 0
        
    async def start(self):
        """Start the pipeline"""
        await self.deduplicator.start()
    
    async def stop(self):
        """Stop the pipeline"""
        await self.deduplicator.stop()
    
    async def process_event(self, event: Event) -> Dict[str, Any]:
        """Process a single event through the deduplication pipeline"""
        
        start_time = time.time()
        
        # Check for duplicates
        is_duplicate, metadata = await self.deduplicator.is_duplicate(event)
        
        self.processed_count += 1
        
        if is_duplicate:
            self.duplicate_count += 1
            result = {
                'action': 'dropped',
                'reason': 'duplicate',
                'event_id': event.event_id,
                'metadata': metadata
            }
        else:
            # Process unique event
            result = await self._process_unique_event(event)
            result['metadata'] = metadata
        
        result['processing_time_ms'] = (time.time() - start_time) * 1000
        return result
    
    async def _process_unique_event(self, event: Event) -> Dict[str, Any]:
        """Process unique event (placeholder for business logic)"""
        
        # Simulate processing time
        await asyncio.sleep(0.001)
        
        return {
            'action': 'processed',
            'event_id': event.event_id,
            'timestamp': event.timestamp,
            'processed_at': time.time()
        }
    
    def get_pipeline_stats(self) -> Dict[str, Any]:
        """Get comprehensive pipeline statistics"""
        dedup_stats = self.deduplicator.get_statistics()
        
        return {
            'pipeline': {
                'total_processed': self.processed_count,
                'unique_events': self.processed_count - self.duplicate_count,
                'duplicate_events': self.duplicate_count,
                'duplicate_rate': self.duplicate_count / max(self.processed_count, 1)
            },
            'deduplicator': dedup_stats
        }

# Performance testing and demonstration
async def simulate_high_throughput():
    """Simulate high-throughput event processing"""
    
    pipeline = DeduplicationPipeline()
    await pipeline.start()
    
    # Generate test events with some duplicates
    events = []
    base_time = time.time()
    
    # Create 10K events with 20% duplicates
    for i in range(10000):
        if i % 5 == 0 and i > 0:
            # Create duplicate of previous event
            duplicate_event = Event(
                event_id=f"event_{i}",
                user_id=f"user_{(i-1) % 1000}",
                event_type="purchase",
                timestamp=base_time + i * 0.001,
                data={"amount": 100, "transaction_id": f"txn_{i-1}"}
            )
            events.append(duplicate_event)
        else:
            # Create unique event
            unique_event = Event(
                event_id=f"event_{i}",
                user_id=f"user_{i % 1000}",
                event_type="purchase",
                timestamp=base_time + i * 0.001,
                data={"amount": 100, "transaction_id": f"txn_{i}"}
            )
            events.append(unique_event)
    
    # Process events in parallel
    start_time = time.time()
    
    # Batch processing for performance
    batch_size = 100
    results = []
    
    for i in range(0, len(events), batch_size):
        batch = events[i:i+batch_size]
        batch_tasks = [pipeline.process_event(event) for event in batch]
        batch_results = await asyncio.gather(*batch_tasks)
        results.extend(batch_results)
    
    end_time = time.time()
    
    # Print performance metrics
    total_time = end_time - start_time
    throughput = len(events) / total_time
    
    print(f"Performance Test Results:")
    print(f"Total events: {len(events)}")
    print(f"Processing time: {total_time:.2f} seconds")
    print(f"Throughput: {throughput:.2f} events/second")
    
    # Print pipeline statistics
    stats = pipeline.get_pipeline_stats()
    print(f"\nPipeline Statistics:")
    print(f"Duplicate rate: {stats['pipeline']['duplicate_rate']:.2%}")
    print(f"Bloom filter efficiency: {stats['deduplicator']['bloom_filter_efficiency']:.2%}")
    
    await pipeline.stop()

if __name__ == "__main__":
    # Run the simulation
    asyncio.run(simulate_high_throughput())
```

**Interview Discussion Points:**
- **Memory vs Accuracy Trade-offs**: Bloom filter false positives vs memory usage
- **Distributed Consistency**: How to handle Redis failures and split-brain scenarios
- **Performance Optimization**: Batch processing, connection pooling, async operations
- **Sliding Window Implementation**: Time-based expiration strategies
- **Scalability**: Sharding strategies for higher throughput

---

## 📊 SQL Query Optimization Challenge

### **Problem: Slow E-commerce Analytics Query**

**Scenario:**
"You have an e-commerce database with 100M orders and 50M customers. The following query is taking 30+ seconds to run. Optimize it to run under 2 seconds."

**Original Query:**
```sql
SELECT 
    c.customer_id,
    c.customer_name,
    c.email,
    COUNT(o.order_id) as total_orders,
    SUM(o.total_amount) as total_spent,
    AVG(o.total_amount) as avg_order_value,
    MAX(o.order_date) as last_order_date,
    CASE 
        WHEN SUM(o.total_amount) > 10000 THEN 'VIP'
        WHEN SUM(o.total_amount) > 5000 THEN 'Premium'
        WHEN SUM(o.total_amount) > 1000 THEN 'Regular'
        ELSE 'Basic'
    END as customer_tier
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_date >= '2023-01-01'
  AND o.status = 'completed'
GROUP BY c.customer_id, c.customer_name, c.email
HAVING COUNT(o.order_id) >= 5
ORDER BY total_spent DESC
LIMIT 1000;
```

**Optimization Solution:**

```sql
-- Step 1: Analyze the current query execution plan
EXPLAIN (ANALYZE, BUFFERS) 
SELECT ... -- original query

-- Step 2: Create optimized indexes
CREATE INDEX CONCURRENTLY idx_orders_date_status_customer 
ON orders(order_date, status, customer_id) 
WHERE status = 'completed' AND order_date >= '2020-01-01';

CREATE INDEX CONCURRENTLY idx_orders_customer_amount_date 
ON orders(customer_id, total_amount, order_date) 
WHERE status = 'completed';

-- Step 3: Optimized query with CTE and better join strategy
WITH customer_stats AS (
    SELECT 
        customer_id,
        COUNT(*) as total_orders,
        SUM(total_amount) as total_spent,
        AVG(total_amount) as avg_order_value,
        MAX(order_date) as last_order_date
    FROM orders
    WHERE order_date >= '2023-01-01'
      AND status = 'completed'
    GROUP BY customer_id
    HAVING COUNT(*) >= 5
),
top_customers AS (
    SELECT *
    FROM customer_stats
    ORDER BY total_spent DESC
    LIMIT 1000
)
SELECT 
    tc.customer_id,
    c.customer_name,
    c.email,
    tc.total_orders,
    tc.total_spent,
    tc.avg_order_value,
    tc.last_order_date,
    CASE 
        WHEN tc.total_spent > 10000 THEN 'VIP'
        WHEN tc.total_spent > 5000 THEN 'Premium'
        WHEN tc.total_spent > 1000 THEN 'Regular'
        ELSE 'Basic'
    END as customer_tier
FROM top_customers tc
JOIN customers c ON tc.customer_id = c.customer_id
ORDER BY tc.total_spent DESC;

-- Step 4: Alternative materialized view approach for frequent queries
CREATE MATERIALIZED VIEW customer_summary_mv AS
SELECT 
    c.customer_id,
    c.customer_name,
    c.email,
    COUNT(o.order_id) as total_orders,
    SUM(o.total_amount) as total_spent,
    AVG(o.total_amount) as avg_order_value,
    MAX(o.order_date) as last_order_date,
    DATE_TRUNC('month', MAX(o.order_date)) as last_order_month
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.status = 'completed'
GROUP BY c.customer_id, c.customer_name, c.email;

CREATE UNIQUE INDEX idx_customer_summary_mv_customer_id 
ON customer_summary_mv(customer_id);

-- Refresh strategy (run daily)
REFRESH MATERIALIZED VIEW CONCURRENTLY customer_summary_mv;

-- Query the materialized view
SELECT *,
    CASE 
        WHEN total_spent > 10000 THEN 'VIP'
        WHEN total_spent > 5000 THEN 'Premium'
        WHEN total_spent > 1000 THEN 'Regular'
        ELSE 'Basic'
    END as customer_tier
FROM customer_summary_mv
WHERE last_order_date >= '2023-01-01'
  AND total_orders >= 5
ORDER BY total_spent DESC
LIMIT 1000;
```

**Optimization Techniques Applied:**
1. **Covering Indexes**: Include all columns needed for the query
2. **Partial Indexes**: Only index completed orders
3. **CTE Optimization**: Separate aggregation from joins
4. **Materialized Views**: Pre-compute expensive aggregations
5. **Query Restructuring**: Filter before joining

---

## 🏗️ System Design Mini-Question

### **Problem: Design a Real-time Recommendation System**

**Question:** "Design a recommendation system that can serve personalized product recommendations in under 100ms for an e-commerce platform with 10M users and 1M products."

**Solution Approach:**

**1. Requirements Analysis:**
```
Functional Requirements:
- Personalized recommendations based on user behavior
- Real-time updates when user interacts with products
- Support for A/B testing different algorithms
- Cold start problem for new users/products

Non-Functional Requirements:
- <100ms response time for recommendations
- 10M users, 1M products, 1B interactions/month
- 99.9% availability
- Scalable to 2x growth
```

**2. High-Level Architecture:**
```
User Request → API Gateway → Recommendation Service → Response

Data Flow:
User Interactions → Kafka → Feature Engineering → Model Training
                         → Real-time Features → Recommendation Service
```

**3. Detailed Components:**

**Data Storage:**
- **User Profiles**: Redis (fast access to user features)
- **Product Catalog**: PostgreSQL (product metadata)
- **Interaction History**: Cassandra (time-series data)
- **Model Artifacts**: S3 (trained models)

**Processing Pipeline:**
- **Batch**: Spark for offline model training
- **Stream**: Kafka Streams for real-time feature updates
- **Serving**: FastAPI with model serving infrastructure

**Caching Strategy:**
- **L1**: Application cache (most popular items)
- **L2**: Redis cluster (user-specific recommendations)
- **L3**: Database queries (cold recommendations)

**4. Performance Optimizations:**
- Pre-compute recommendations for active users
- Use embedding-based similarity for fast lookups
- Implement fallback to trending/popular items
- Batch prediction requests for efficiency

---

## 🎭 Behavioral Questions Practice

### **Leadership & Technical Decision Making**

**Q1: "Tell me about a time you had to make a difficult technical decision with limited information."**

**STAR Framework Answer:**

**Situation:** 
"At my previous company, we were building a real-time analytics platform that needed to process 500K events per second. Three weeks before launch, we discovered our chosen message queue system (RabbitMQ) was becoming a bottleneck under load testing, causing 30% message loss during peak traffic."

**Task:** 
"As the lead data engineer, I needed to quickly evaluate alternatives and make a decision that wouldn't delay our launch while ensuring system reliability. I had only 48 hours to research, test, and decide on a solution."

**Action:** 
"I immediately formed a small team and divided the work:
1. **Parallel Evaluation**: Simultaneously tested Apache Kafka, Amazon Kinesis, and optimized RabbitMQ configurations
2. **Quick POCs**: Built minimal proof-of-concepts for each solution over 24 hours
3. **Load Testing**: Ran realistic load tests measuring throughput, latency, and reliability
4. **Risk Assessment**: Evaluated migration complexity, operational overhead, and team expertise
5. **Stakeholder Communication**: Presented findings with clear trade-offs to leadership

The data showed Kafka could handle 1M+ events/second with our architecture, while Kinesis offered better operational simplicity but higher cost."

**Result:** 
"I recommended Kafka based on performance requirements and future scaling needs. The migration took 5 days with zero downtime using a blue-green deployment strategy. Post-launch, the system consistently handled peak loads with 99.99% message delivery. Six months later, when traffic doubled, we didn't need any infrastructure changes. The decision saved an estimated $200K annually compared to Kinesis and gave us the scaling headroom for 3 years of growth."

**Follow-up Discussion Points:**
- How did you balance technical perfection vs business timelines?
- What would you have done differently?
- How did you manage team stress during the crisis?

---

### **Problem Solving & Innovation**

**Q2: "Describe the most challenging data problem you've solved."**

**STAR Framework Answer:**

**Situation:**
"Our ML recommendation system was experiencing severe data drift - user engagement dropped 25% over two months, but our traditional monitoring showed all systems were 'green'. The ML team reported model performance was degrading, but couldn't pinpoint the cause. This was affecting $2M monthly revenue."

**Task:**
"I was asked to lead a cross-functional investigation to identify the root cause and implement a solution. The challenge was that we had 15+ data sources, 50+ transformation steps, and the issue was subtle enough that standard data quality checks weren't catching it."

**Action:**
"I implemented a systematic data debugging approach:

1. **Data Lineage Mapping**: Created comprehensive lineage from raw events to model features
2. **Statistical Drift Detection**: Built custom drift detection comparing current vs baseline data distributions
3. **Feature-Level Analysis**: Analyzed each of 500+ features for statistical changes
4. **Temporal Analysis**: Looked for patterns in drift timing and correlation with deployments

Key findings:
- A mobile app update changed user behavior tracking (click events vs tap events)
- The change was gradual over 6 weeks, so alerts didn't trigger
- 3 critical features that drove recommendations were silently corrupted
- The corruption affected 30% of users but wasn't uniformly distributed

5. **Automated Solution**: Built a real-time drift detection system using statistical process control
6. **Data Validation Pipeline**: Implemented schema evolution tracking and behavioral anomaly detection"

**Result:**
"Within 10 days, we identified and fixed the data corruption. I also built a proactive monitoring system that would catch similar issues within hours instead of months. User engagement recovered to baseline within 2 weeks. The drift detection system prevented 3 similar incidents over the next year, saving an estimated $5M in potential revenue loss. The solution was adopted across all ML pipelines in the company."

**Key Takeaways Discussed:**
- Importance of end-to-end data observability
- Balance between automated detection and human investigation
- How to communicate technical issues to business stakeholders

---

## ✅ Day 58 Mock Interview Checklist

### **Technical Performance Review**
- [ ] **Coding Problems**: Could solve medium problem in 45 minutes
- [ ] **Communication**: Explained approach clearly before coding
- [ ] **Testing**: Included edge cases and error handling
- [ ] **Optimization**: Discussed time/space complexity and improvements
- [ ] **SQL Skills**: Optimized slow query with proper indexing strategy
- [ ] **System Design**: Designed scalable architecture with appropriate trade-offs

### **Interview Skills Assessment**
- [ ] **Time Management**: Completed problems within allocated time
- [ ] **Clarifying Questions**: Asked relevant questions before starting
- [ ] **Thinking Out Loud**: Communicated thought process throughout
- [ ] **Handling Pressure**: Remained calm and methodical under time pressure
- [ ] **Trade-off Discussions**: Analyzed different approaches and their implications

### **Areas for Improvement**
- [ ] **Identified Weak Areas**: Note any topics that need more practice
- [ ] **Communication Gaps**: Areas where explanation could be clearer
- [ ] **Technical Depth**: Topics requiring deeper understanding
- [ ] **Time Management**: Sections that took longer than expected

### **Confidence Building**
- [ ] **Successful Problem Solving**: Completed most problems successfully
- [ ] **Technical Discussion**: Comfortable discussing complex topics
- [ ] **Behavioral Responses**: Prepared strong STAR stories
- [ ] **Company Research**: Ready for company-specific questions

### **Tomorrow's Focus**
- [ ] **System Design**: Prepare for full system design interview
- [ ] **Architecture Patterns**: Review large-scale system patterns
- [ ] **Trade-off Analysis**: Practice discussing pros/cons of decisions
- [ ] **Communication**: Focus on explaining complex systems clearly

## 🎯 Key Success Indicators

**Technical Readiness (Target: 85%+)**
- Solve coding problems efficiently with optimal solutions
- Design scalable systems with appropriate technology choices
- Optimize performance bottlenecks with data-driven approaches
- Handle complex SQL queries and database design challenges

**Interview Performance (Target: 90%+)**
- Clear communication of technical concepts
- Structured approach to problem-solving
- Confidence in handling unexpected questions
- Strong behavioral stories demonstrating impact

**Tomorrow**: Day 59 - Mock System Design Interview Practice!
