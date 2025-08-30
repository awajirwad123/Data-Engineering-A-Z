# Python for Data Engineering - Quick Reference

## 🔑 Key Concepts Flashcards

### **Python Fundamentals**

**Q: List vs Tuple vs Set vs Dict - When to use?**
- **List**: Ordered, mutable, allows duplicates → Use for sequences that change
- **Tuple**: Ordered, immutable, allows duplicates → Use for fixed data (coordinates, config)
- **Set**: Unordered, mutable, no duplicates → Use for uniqueness, membership testing
- **Dict**: Key-value pairs, mutable → Use for mappings, lookups

**Q: Generator vs List Comprehension**
```python
# List comprehension - creates full list in memory
squares_list = [x**2 for x in range(1000000)]  # Memory intensive

# Generator expression - lazy evaluation  
squares_gen = (x**2 for x in range(1000000))   # Memory efficient
```

**Q: `*args` vs `**kwargs`**
```python
def func(*args, **kwargs):
    # args: tuple of positional arguments
    # kwargs: dict of keyword arguments
    pass

func(1, 2, 3, name="John", age=30)
# args = (1, 2, 3)
# kwargs = {"name": "John", "age": 30}
```

### **Object-Oriented Programming**

**Q: `@staticmethod` vs `@classmethod` vs instance method**
```python
class DataProcessor:
    count = 0
    
    def instance_method(self):    # Access instance data
        return self.data
    
    @classmethod
    def class_method(cls):        # Access class data
        return cls.count
    
    @staticmethod
    def static_method():          # No access to class/instance data
        return "utility function"
```

**Q: Python Memory Management**
- **Reference Counting**: Each object tracks number of references
- **Garbage Collection**: Handles circular references
- **Memory Pools**: Optimizes small object allocation

**Q: Multiple Inheritance Method Resolution Order (MRO)**
```python
class A: pass
class B(A): pass  
class C(A): pass
class D(B, C): pass

print(D.__mro__)  # Shows resolution order: D → B → C → A → object
```

### **Concurrency & Performance**

**Q: Threading vs Multiprocessing vs AsyncIO**
- **Threading**: I/O bound tasks (file operations, network calls)
- **Multiprocessing**: CPU bound tasks (calculations, data processing)
- **AsyncIO**: I/O bound tasks with many concurrent operations

**Q: Global Interpreter Lock (GIL)**
- Only one thread can execute Python code at a time
- Limits threading effectiveness for CPU-bound tasks
- Not an issue for I/O-bound tasks or multiprocessing

**Q: When to use `async`/`await`**
```python
# Good for I/O operations that can be concurrent
async def fetch_data(url):
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as response:
            return await response.text()

# Process multiple URLs concurrently
urls = ["url1", "url2", "url3"]
results = await asyncio.gather(*[fetch_data(url) for url in urls])
```

### **Data Engineering Libraries**

**Q: Pandas Optimization Tips**
```python
# 1. Use appropriate data types
df['category'] = df['category'].astype('category')
df['id'] = df['id'].astype('int32')  # vs int64

# 2. Vectorized operations
df['result'] = df['value'] * 2  # Not df['value'].apply(lambda x: x * 2)

# 3. Use query() for complex filtering
df.query('price > 100 and category == "electronics"')

# 4. Process in chunks for large files
for chunk in pd.read_csv('large.csv', chunksize=10000):
    process(chunk)
```

**Q: Why Parquet over CSV?**
- **Size**: 70-90% smaller files
- **Speed**: 5-10x faster read/write
- **Schema**: Preserves data types
- **Columnar**: Only read needed columns
- **Compression**: Built-in compression

**Q: NumPy Broadcasting Rules**
```python
# Arrays can be broadcast if:
# 1. They have the same number of dimensions, OR
# 2. One has fewer dimensions (prepend size-1 dimensions)
# 3. Each dimension size is equal OR one is size 1

(3, 4) + (4,)     → (3, 4) + (1, 4) → Valid
(3, 4) + (3, 1)   → Valid
(3, 4) + (2, 4)   → Invalid
```

### **AWS & Cloud**

**Q: S3 Best Practices for Data Engineering**
```python
# 1. Use multipart upload for large files
# 2. Organize with prefixes (partition-like structure)
# 3. Use appropriate storage classes
# 4. Implement lifecycle policies
# 5. Use server-side encryption

# Efficient S3 operations
s3_client.upload_file(
    local_file, bucket, key,
    Config=boto3.s3.transfer.TransferConfig(
        multipart_threshold=1024 * 25,  # 25MB
        max_concurrency=10,
        multipart_chunksize=1024 * 25,
        use_threads=True
    )
)
```

**Q: Database Connection Pooling**
```python
from sqlalchemy import create_engine
from sqlalchemy.pool import QueuePool

engine = create_engine(
    'postgresql://user:pass@localhost/db',
    poolclass=QueuePool,
    pool_size=20,          # Number of persistent connections
    max_overflow=10,       # Additional connections beyond pool_size
    pool_pre_ping=True     # Validate connections before use
)
```

## ⚡ Performance Optimization Cheat Sheet

### **Memory Optimization**
```python
# 1. Use generators for large datasets
def process_large_file(filename):
    with open(filename) as f:
        for line in f:
            yield process_line(line)

# 2. Delete unused references
del large_dataframe
gc.collect()

# 3. Use slots for classes with many instances
class Point:
    __slots__ = ['x', 'y']
    def __init__(self, x, y):
        self.x = x
        self.y = y
```

### **Speed Optimization**
```python
# 1. Use list comprehensions over loops
# Fast
result = [x*2 for x in data]

# Slow  
result = []
for x in data:
    result.append(x*2)

# 2. Use set for membership testing
# Fast
lookup = set(items)
if item in lookup:  # O(1)

# Slow
if item in items:   # O(n)

# 3. Use defaultdict to avoid key checks
from collections import defaultdict
counts = defaultdict(int)
for item in items:
    counts[item] += 1  # No need to check if key exists
```

### **Pandas Performance**
```python
# 1. Vectorized operations
df['new_col'] = df['col1'] * df['col2']  # Fast

# 2. Use .loc for filtering
df.loc[df['col'] > 100]  # Faster than df[df['col'] > 100]

# 3. Avoid chained assignment
df.loc[mask, 'col'] = value  # Good
df[mask]['col'] = value      # Bad - may not work

# 4. Use categorical for repeated strings
df['category'] = df['category'].astype('category')
```

## 🛠️ Common Patterns & Templates

### **ETL Pipeline Template**
```python
class ETLPipeline:
    def __init__(self, config):
        self.config = config
        self.logger = setup_logging()
    
    def extract(self, source):
        try:
            # Extract logic
            return data
        except Exception as e:
            self.logger.error(f"Extract failed: {e}")
            raise
    
    def transform(self, data):
        # Apply transformations
        return transformed_data
    
    def load(self, data, target):
        # Load to target
        pass
    
    def run(self):
        with self.monitor():
            data = self.extract(self.config['source'])
            transformed = self.transform(data)
            self.load(transformed, self.config['target'])
```

### **Context Manager Template**
```python
from contextlib import contextmanager

@contextmanager
def database_transaction(connection):
    transaction = connection.begin()
    try:
        yield connection
        transaction.commit()
    except Exception:
        transaction.rollback()
        raise
    finally:
        connection.close()

# Usage
with database_transaction(get_connection()) as conn:
    conn.execute("INSERT INTO ...")
```

### **Decorator Template**
```python
from functools import wraps
import time

def retry(max_attempts=3, delay=1):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(max_attempts):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts - 1:
                        raise
                    time.sleep(delay)
            return None
        return wrapper
    return decorator

@retry(max_attempts=3, delay=2)
def fetch_api_data(url):
    # API call that might fail
    pass
```

## 📊 Data Structures Complexity

| Operation | List | Dict | Set | Deque |
|-----------|------|------|-----|-------|
| Access    | O(1) | O(1) | -   | O(n)  |
| Search    | O(n) | O(1) | O(1)| O(n)  |
| Insert    | O(n) | O(1) | O(1)| O(1)  |
| Delete    | O(n) | O(1) | O(1)| O(1)  |
| Append    | O(1) | -    | -   | O(1)  |

## 🎯 Interview Question Categories

### **Coding Problems**
1. **Data Manipulation**: Parsing, cleaning, transforming
2. **Algorithm Design**: Sorting, searching, optimization
3. **System Design**: ETL pipelines, data processing frameworks
4. **Performance**: Memory optimization, parallel processing

### **Conceptual Questions**
1. **Python Internals**: GIL, memory management, import system
2. **OOP Concepts**: Inheritance, polymorphism, design patterns
3. **Data Structures**: When to use what, complexity analysis
4. **Concurrency**: Threading vs multiprocessing vs async

### **Practical Scenarios**
1. **Large File Processing**: Handle files bigger than RAM
2. **Data Quality**: Validation, deduplication, anomaly detection
3. **Error Handling**: Retry mechanisms, graceful failures
4. **Monitoring**: Logging, metrics, alerting

## 🚀 Last-Minute Review

### **Must-Know Concepts**
- [ ] List/Dict/Set comprehensions
- [ ] Generators and iterators
- [ ] Context managers
- [ ] Decorators (basic and with parameters)
- [ ] Exception handling best practices
- [ ] `*args` and `**kwargs`
- [ ] Class methods vs static methods
- [ ] Multiple inheritance and MRO
- [ ] Threading vs multiprocessing
- [ ] Basic async/await usage

### **Data Engineering Specifics**
- [ ] Pandas vectorized operations
- [ ] Memory optimization techniques
- [ ] Database connection patterns
- [ ] File I/O best practices
- [ ] Error handling in ETL pipelines
- [ ] Logging and monitoring
- [ ] Working with large datasets
- [ ] Cloud service integration (AWS)

### **Common Mistakes to Avoid**
- Using mutable default arguments
- Forgetting to close file handles
- Not handling exceptions properly
- Inefficient pandas operations
- Memory leaks in long-running processes
- Not validating data inputs
- Ignoring data types and memory usage

## 💡 Quick Tips for Interviews

### **Problem-Solving Approach**
1. **Clarify**: Ask about data size, constraints, requirements
2. **Start Simple**: Basic solution first, then optimize
3. **Think Aloud**: Explain your reasoning
4. **Consider Edge Cases**: Empty data, errors, large inputs
5. **Code Quality**: Clean, readable, well-structured

### **Communication Tips**
- Explain time/space complexity
- Discuss trade-offs between solutions
- Mention production considerations (monitoring, error handling)
- Show awareness of scalability issues
- Ask clarifying questions

### **Code Review Checklist**
- [ ] Handles edge cases
- [ ] Proper error handling
- [ ] Efficient algorithms/data structures
- [ ] Clean, readable code
- [ ] Appropriate comments
- [ ] Memory and performance considerations

---

**Remember**: Practice coding problems regularly, understand the underlying concepts deeply, and always consider the production implications of your solutions. Good luck! 🎯
