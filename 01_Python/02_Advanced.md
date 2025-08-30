# Advanced Python for Data Engineering

## 📚 Object-Oriented Programming (OOP)

### 1. Classes and Objects

#### **Basic Class Structure**
```python
class DataSource:
    """Base class for different data sources"""
    
    # Class variable
    supported_formats = ['csv', 'json', 'parquet']
    
    def __init__(self, name, connection_string):
        # Instance variables
        self.name = name
        self.connection_string = connection_string
        self._is_connected = False  # Protected attribute
        self.__metadata = {}       # Private attribute
    
    def connect(self):
        """Establish connection to data source"""
        print(f"Connecting to {self.name}")
        self._is_connected = True
        return True
    
    def disconnect(self):
        """Close connection to data source"""
        print(f"Disconnecting from {self.name}")
        self._is_connected = False
    
    def is_connected(self):
        return self._is_connected
    
    # Property decorator for computed attributes
    @property
    def metadata(self):
        return self.__metadata.copy()  # Return copy to protect private data
    
    @metadata.setter
    def metadata(self, value):
        if isinstance(value, dict):
            self.__metadata = value
        else:
            raise ValueError("Metadata must be a dictionary")
```

#### **Inheritance**
```python
class DatabaseSource(DataSource):
    """Database-specific data source"""
    
    def __init__(self, name, connection_string, database_type):
        super().__init__(name, connection_string)
        self.database_type = database_type
        self.query_cache = {}
    
    def execute_query(self, query):
        """Execute SQL query"""
        if not self._is_connected:
            raise ConnectionError("Database not connected")
        
        # Simple query caching
        if query in self.query_cache:
            print(f"Returning cached result for: {query[:50]}...")
            return self.query_cache[query]
        
        print(f"Executing query: {query[:50]}...")
        result = f"Result for {query}"  # Placeholder
        self.query_cache[query] = result
        return result

class S3Source(DataSource):
    """AWS S3-specific data source"""
    
    def __init__(self, name, bucket_name, region='us-east-1'):
        connection_string = f"s3://{bucket_name}"
        super().__init__(name, connection_string)
        self.bucket_name = bucket_name
        self.region = region
    
    def list_objects(self, prefix=''):
        """List objects in S3 bucket"""
        if not self._is_connected:
            raise ConnectionError("S3 not connected")
        print(f"Listing objects in {self.bucket_name} with prefix: {prefix}")
        return [f"{prefix}file{i}.csv" for i in range(1, 6)]
    
    def download_file(self, key, local_path):
        """Download file from S3"""
        print(f"Downloading {key} to {local_path}")
```

#### **Polymorphism**
```python
class ETLPipeline:
    """ETL Pipeline that works with any data source"""
    
    def __init__(self, sources):
        self.sources = sources
    
    def extract_all(self):
        """Extract data from all sources using polymorphism"""
        extracted_data = {}
        
        for source in self.sources:
            source.connect()  # Same method, different implementations
            
            if isinstance(source, DatabaseSource):
                data = source.execute_query("SELECT * FROM users")
            elif isinstance(source, S3Source):
                files = source.list_objects("data/")
                data = f"Files: {files}"
            else:
                data = "Generic data extraction"
            
            extracted_data[source.name] = data
            source.disconnect()
        
        return extracted_data
```

#### **Dunder (Magic) Methods**
```python
class DataRecord:
    """Represents a single data record with rich comparison support"""
    
    def __init__(self, id, timestamp, data):
        self.id = id
        self.timestamp = timestamp
        self.data = data
    
    def __str__(self):
        """String representation for users"""
        return f"DataRecord(id={self.id}, timestamp={self.timestamp})"
    
    def __repr__(self):
        """String representation for developers"""
        return f"DataRecord({self.id!r}, {self.timestamp!r}, {self.data!r})"
    
    def __eq__(self, other):
        """Equality comparison"""
        if not isinstance(other, DataRecord):
            return False
        return self.id == other.id
    
    def __lt__(self, other):
        """Less than comparison for sorting"""
        return self.timestamp < other.timestamp
    
    def __hash__(self):
        """Make object hashable for use in sets/dicts"""
        return hash(self.id)
    
    def __len__(self):
        """Return length of data"""
        return len(self.data) if hasattr(self.data, '__len__') else 0
    
    def __getitem__(self, key):
        """Allow dictionary-like access"""
        return self.data[key]
    
    def __setitem__(self, key, value):
        """Allow dictionary-like assignment"""
        self.data[key] = value

# Usage
record1 = DataRecord(1, "2024-01-01", {"value": 100})
record2 = DataRecord(2, "2024-01-02", {"value": 200})

# Comparison and sorting
records = [record2, record1]
sorted_records = sorted(records)  # Uses __lt__

# Dictionary-like access
print(record1["value"])  # Uses __getitem__
record1["new_field"] = "test"  # Uses __setitem__
```

### 2. Method Types

#### **Instance, Class, and Static Methods**
```python
class DataProcessor:
    """Data processing utility class"""
    
    # Class variable
    processed_count = 0
    
    def __init__(self, name):
        self.name = name
        self.batch_size = 1000
    
    # Instance method - operates on instance
    def process_batch(self, data):
        """Process a batch of data"""
        print(f"{self.name} processing {len(data)} records")
        DataProcessor.processed_count += len(data)
        return [self._transform_record(record) for record in data]
    
    def _transform_record(self, record):
        """Private helper method"""
        return record.upper() if isinstance(record, str) else record
    
    # Class method - operates on class, can access class variables
    @classmethod
    def get_total_processed(cls):
        """Get total records processed across all instances"""
        return cls.processed_count
    
    @classmethod
    def reset_counter(cls):
        """Reset the global counter"""
        cls.processed_count = 0
    
    @classmethod
    def create_default(cls):
        """Factory method to create default processor"""
        return cls("DefaultProcessor")
    
    # Static method - utility function, doesn't access instance or class
    @staticmethod
    def validate_data_format(data):
        """Validate if data is in correct format"""
        if not isinstance(data, (list, tuple)):
            return False
        return all(isinstance(item, (str, int, float)) for item in data)
    
    @staticmethod
    def calculate_memory_usage(data_size, data_type="string"):
        """Calculate approximate memory usage"""
        type_sizes = {"string": 50, "integer": 8, "float": 8}
        return data_size * type_sizes.get(data_type, 50)

# Usage examples
processor = DataProcessor("MainProcessor")
data = ["record1", "record2", "record3"]

# Instance method
processed = processor.process_batch(data)

# Class method
total = DataProcessor.get_total_processed()
default_processor = DataProcessor.create_default()

# Static method
is_valid = DataProcessor.validate_data_format(data)
memory_needed = DataProcessor.calculate_memory_usage(1000, "string")
```

## 🔄 Generators and Iterators

### 1. Generators

#### **Generator Functions**
```python
def read_large_csv_file(file_path, batch_size=1000):
    """Generator that yields batches of CSV data"""
    import csv
    
    with open(file_path, 'r') as file:
        reader = csv.DictReader(file)
        batch = []
        
        for row in reader:
            batch.append(row)
            
            if len(batch) >= batch_size:
                yield batch  # Yield the batch
                batch = []   # Reset for next batch
        
        # Yield remaining records
        if batch:
            yield batch

def fibonacci_sequence(max_value):
    """Generate Fibonacci numbers up to max_value"""
    a, b = 0, 1
    while a <= max_value:
        yield a
        a, b = b, a + b

def stream_processing_pipeline(data_source):
    """Generator-based data processing pipeline"""
    for raw_record in data_source:
        # Clean the record
        cleaned = clean_record(raw_record)
        if cleaned:
            # Transform the record
            transformed = transform_record(cleaned)
            # Validate the record
            if validate_record(transformed):
                yield transformed

# Usage
for batch in read_large_csv_file('huge_file.csv'):
    process_batch(batch)  # Process each batch without loading entire file

# Generator expressions
squares = (x**2 for x in range(1000000))  # Memory efficient
filtered_data = (record for record in data_stream if record['status'] == 'active')
```

#### **Generator State Management**
```python
def stateful_data_processor():
    """Generator that maintains state between yields"""
    total_processed = 0
    error_count = 0
    
    try:
        while True:
            # Receive data from caller
            data = yield f"Processed: {total_processed}, Errors: {error_count}"
            
            if data is None:
                break
                
            try:
                # Process the data
                processed_data = process_data(data)
                total_processed += 1
                print(f"Successfully processed: {processed_data}")
            except Exception as e:
                error_count += 1
                print(f"Error processing data: {e}")
    
    finally:
        print(f"Final stats - Processed: {total_processed}, Errors: {error_count}")

# Usage
processor = stateful_data_processor()
next(processor)  # Prime the generator

# Send data to generator
result1 = processor.send({"id": 1, "value": "test"})
result2 = processor.send({"id": 2, "value": "test2"})
processor.close()  # Trigger finally block
```

### 2. Custom Iterators

```python
class DatabaseResultIterator:
    """Custom iterator for database results with pagination"""
    
    def __init__(self, query, connection, page_size=1000):
        self.query = query
        self.connection = connection
        self.page_size = page_size
        self.current_page = 0
        self.current_batch = []
        self.batch_index = 0
        self.total_fetched = 0
    
    def __iter__(self):
        return self
    
    def __next__(self):
        # If we've consumed current batch, fetch next batch
        if self.batch_index >= len(self.current_batch):
            self._fetch_next_batch()
            
            # If no more data, stop iteration
            if not self.current_batch:
                raise StopIteration
            
            self.batch_index = 0
        
        # Return next record from current batch
        record = self.current_batch[self.batch_index]
        self.batch_index += 1
        self.total_fetched += 1
        return record
    
    def _fetch_next_batch(self):
        """Fetch next batch of records from database"""
        offset = self.current_page * self.page_size
        paginated_query = f"{self.query} LIMIT {self.page_size} OFFSET {offset}"
        
        # Simulate database fetch
        print(f"Fetching page {self.current_page + 1}")
        self.current_batch = [
            {"id": i, "data": f"record_{i}"} 
            for i in range(offset, offset + self.page_size)
        ]
        
        # Simulate end of data
        if self.current_page >= 3:  # Assume 3 pages of data
            self.current_batch = []
        
        self.current_page += 1

# Usage
db_iterator = DatabaseResultIterator("SELECT * FROM large_table", None)
for record in db_iterator:
    print(f"Processing record: {record}")
    if db_iterator.total_fetched >= 10:  # Process only first 10 for demo
        break
```

## 🔐 Context Managers

### 1. Built-in Context Managers

```python
# File handling with automatic cleanup
def process_multiple_files(file_paths):
    """Process multiple files with proper resource management"""
    results = []
    
    for file_path in file_paths:
        with open(file_path, 'r') as file:
            # File automatically closed even if exception occurs
            content = file.read()
            results.append(process_content(content))
    
    return results

# Database connection management
import sqlite3

def safe_database_operation(db_path, query):
    """Database operation with automatic connection cleanup"""
    with sqlite3.connect(db_path) as conn:
        # Connection automatically closed/committed
        cursor = conn.cursor()
        cursor.execute(query)
        return cursor.fetchall()
```

### 2. Custom Context Managers

#### **Class-based Context Manager**
```python
class ETLJobContext:
    """Context manager for ETL job execution with logging and cleanup"""
    
    def __init__(self, job_name, config):
        self.job_name = job_name
        self.config = config
        self.start_time = None
        self.temp_files = []
        self.connections = []
    
    def __enter__(self):
        """Setup phase"""
        import datetime
        self.start_time = datetime.datetime.now()
        print(f"Starting ETL job: {self.job_name} at {self.start_time}")
        
        # Initialize logging
        self._setup_logging()
        
        # Create temp directory
        import tempfile
        self.temp_dir = tempfile.mkdtemp(prefix=f"etl_{self.job_name}_")
        print(f"Created temp directory: {self.temp_dir}")
        
        return self
    
    def __exit__(self, exc_type, exc_value, traceback):
        """Cleanup phase"""
        import datetime
        end_time = datetime.datetime.now()
        duration = end_time - self.start_time
        
        # Close all connections
        for conn in self.connections:
            try:
                conn.close()
                print(f"Closed connection: {conn}")
            except Exception as e:
                print(f"Error closing connection: {e}")
        
        # Clean up temp files
        import shutil
        try:
            shutil.rmtree(self.temp_dir)
            print(f"Cleaned up temp directory: {self.temp_dir}")
        except Exception as e:
            print(f"Error cleaning temp directory: {e}")
        
        # Log completion
        if exc_type is None:
            print(f"ETL job {self.job_name} completed successfully in {duration}")
        else:
            print(f"ETL job {self.job_name} failed after {duration}: {exc_value}")
        
        # Return False to propagate exceptions
        return False
    
    def add_connection(self, connection):
        """Register connection for automatic cleanup"""
        self.connections.append(connection)
    
    def _setup_logging(self):
        """Setup job-specific logging"""
        import logging
        logging.basicConfig(
            level=logging.INFO,
            format=f'%(asctime)s - {self.job_name} - %(levelname)s - %(message)s'
        )

# Usage
with ETLJobContext("daily_user_export", {"source": "prod_db"}) as etl_job:
    # ETL operations here
    connection = create_database_connection()
    etl_job.add_connection(connection)
    
    # If exception occurs, cleanup is automatic
    process_user_data(connection)
```

#### **Function-based Context Manager**
```python
from contextlib import contextmanager
import time

@contextmanager
def performance_monitor(operation_name):
    """Context manager to monitor performance of operations"""
    start_time = time.time()
    start_memory = get_memory_usage()  # Assume this function exists
    
    print(f"Starting {operation_name}")
    
    try:
        yield {
            'start_time': start_time,
            'operation': operation_name
        }
    finally:
        end_time = time.time()
        end_memory = get_memory_usage()
        
        duration = end_time - start_time
        memory_delta = end_memory - start_memory
        
        print(f"{operation_name} completed in {duration:.2f}s")
        print(f"Memory change: {memory_delta:.2f}MB")

@contextmanager
def database_transaction(connection):
    """Context manager for database transactions"""
    transaction = connection.begin()
    try:
        yield connection
        transaction.commit()
        print("Transaction committed successfully")
    except Exception as e:
        transaction.rollback()
        print(f"Transaction rolled back due to error: {e}")
        raise

# Usage
with performance_monitor("data_processing"):
    # Code being monitored
    process_large_dataset()

with database_transaction(db_connection) as conn:
    # All operations in this block are part of one transaction
    conn.execute("INSERT INTO users ...")
    conn.execute("UPDATE orders ...")
```

## ⚡ Multithreading vs Multiprocessing

### 1. Multithreading (I/O Bound Tasks)

```python
import threading
import concurrent.futures
import time
import requests

def download_file(url, filename):
    """Simulate downloading a file (I/O bound)"""
    print(f"Starting download: {filename}")
    time.sleep(2)  # Simulate network delay
    print(f"Completed download: {filename}")
    return f"Downloaded {filename}"

def process_files_threaded(urls):
    """Process multiple files using threads (good for I/O bound)"""
    with concurrent.futures.ThreadPoolExecutor(max_workers=5) as executor:
        # Submit all tasks
        future_to_url = {
            executor.submit(download_file, url, f"file_{i}.data"): url 
            for i, url in enumerate(urls)
        }
        
        results = []
        for future in concurrent.futures.as_completed(future_to_url):
            url = future_to_url[future]
            try:
                result = future.result()
                results.append(result)
            except Exception as e:
                print(f"Error processing {url}: {e}")
        
        return results

# Thread-safe data collection
class ThreadSafeCounter:
    """Thread-safe counter for collecting metrics"""
    
    def __init__(self):
        self._count = 0
        self._lock = threading.Lock()
    
    def increment(self):
        with self._lock:
            self._count += 1
    
    def get_count(self):
        with self._lock:
            return self._count

# Usage
urls = [f"https://api.example.com/data/{i}" for i in range(10)]
results = process_files_threaded(urls)
```

### 2. Multiprocessing (CPU Bound Tasks)

```python
import multiprocessing
import concurrent.futures
import time
import math

def cpu_intensive_task(data_chunk):
    """Simulate CPU-intensive data processing"""
    print(f"Processing chunk of size {len(data_chunk)}")
    
    # Simulate heavy computation
    result = []
    for item in data_chunk:
        # Complex mathematical operation
        value = sum(math.sqrt(i) for i in range(item * 1000))
        result.append(value)
    
    return result

def process_data_parallel(data, num_processes=None):
    """Process large dataset using multiple processes"""
    if num_processes is None:
        num_processes = multiprocessing.cpu_count()
    
    # Split data into chunks
    chunk_size = len(data) // num_processes
    chunks = [
        data[i:i + chunk_size] 
        for i in range(0, len(data), chunk_size)
    ]
    
    with concurrent.futures.ProcessPoolExecutor(max_workers=num_processes) as executor:
        # Submit all chunks for processing
        futures = [executor.submit(cpu_intensive_task, chunk) for chunk in chunks]
        
        # Collect results
        results = []
        for future in concurrent.futures.as_completed(futures):
            try:
                result = future.result()
                results.extend(result)
            except Exception as e:
                print(f"Error in process: {e}")
        
        return results

# Shared memory example
def worker_with_shared_data(shared_list, shared_value, lock, worker_id):
    """Worker function that modifies shared data"""
    for i in range(5):
        time.sleep(0.1)
        
        with lock:
            shared_list.append(f"Worker {worker_id} - Item {i}")
            shared_value.value += 1
            print(f"Worker {worker_id}: Total count = {shared_value.value}")

def demonstrate_shared_memory():
    """Demonstrate shared memory between processes"""
    # Shared data structures
    manager = multiprocessing.Manager()
    shared_list = manager.list()
    shared_value = multiprocessing.Value('i', 0)  # 'i' for integer
    lock = multiprocessing.Lock()
    
    # Create processes
    processes = []
    for i in range(3):
        p = multiprocessing.Process(
            target=worker_with_shared_data,
            args=(shared_list, shared_value, lock, i)
        )
        processes.append(p)
        p.start()
    
    # Wait for all processes to complete
    for p in processes:
        p.join()
    
    print(f"Final shared list: {list(shared_list)}")
    print(f"Final shared value: {shared_value.value}")

# Usage
if __name__ == "__main__":  # Required for Windows
    large_dataset = list(range(1, 101))
    results = process_data_parallel(large_dataset, num_processes=4)
    demonstrate_shared_memory()
```

## ⚡ AsyncIO Basics

### 1. Async Functions and Await

```python
import asyncio
import aiohttp
import aiofiles
import time

async def fetch_data(session, url):
    """Async function to fetch data from URL"""
    try:
        async with session.get(url) as response:
            data = await response.text()
            return f"Fetched {len(data)} characters from {url}"
    except Exception as e:
        return f"Error fetching {url}: {e}"

async def fetch_multiple_urls(urls):
    """Fetch data from multiple URLs concurrently"""
    async with aiohttp.ClientSession() as session:
        # Create tasks for all URLs
        tasks = [fetch_data(session, url) for url in urls]
        
        # Wait for all tasks to complete
        results = await asyncio.gather(*tasks, return_exceptions=True)
        return results

async def async_file_processing():
    """Async file operations"""
    files_to_process = ['file1.txt', 'file2.txt', 'file3.txt']
    
    async def process_file(filename):
        async with aiofiles.open(filename, 'r') as file:
            content = await file.read()
            # Simulate processing
            await asyncio.sleep(1)
            return f"Processed {filename}: {len(content)} characters"
    
    # Process all files concurrently
    tasks = [process_file(filename) for filename in files_to_process]
    results = await asyncio.gather(*tasks)
    return results
```

### 2. Async Context Managers and Generators

```python
class AsyncDatabaseConnection:
    """Async context manager for database connections"""
    
    def __init__(self, connection_string):
        self.connection_string = connection_string
        self.connection = None
    
    async def __aenter__(self):
        print("Establishing async database connection")
        await asyncio.sleep(0.1)  # Simulate connection time
        self.connection = f"Connected to {self.connection_string}"
        return self
    
    async def __aexit__(self, exc_type, exc_value, traceback):
        print("Closing async database connection")
        await asyncio.sleep(0.1)  # Simulate cleanup time
        self.connection = None
    
    async def execute_query(self, query):
        if not self.connection:
            raise ConnectionError("Not connected")
        
        print(f"Executing async query: {query[:50]}...")
        await asyncio.sleep(0.5)  # Simulate query execution
        return f"Result for: {query[:30]}..."

async def async_generator_example():
    """Async generator for streaming data"""
    async def data_stream():
        for i in range(5):
            await asyncio.sleep(0.5)  # Simulate data retrieval delay
            yield f"Data chunk {i}"
    
    # Consume async generator
    async for chunk in data_stream():
        print(f"Received: {chunk}")

# Usage example
async def main_async_example():
    """Main async function demonstrating various concepts"""
    
    # Async context manager
    async with AsyncDatabaseConnection("postgresql://localhost") as db:
        result = await db.execute_query("SELECT * FROM users")
        print(result)
    
    # Concurrent URL fetching
    urls = [
        "https://api.github.com/users/octocat",
        "https://api.github.com/users/github",
        "https://api.github.com/users/torvalds"
    ]
    
    start_time = time.time()
    results = await fetch_multiple_urls(urls)
    end_time = time.time()
    
    for result in results:
        print(result)
    
    print(f"Total time: {end_time - start_time:.2f} seconds")
    
    # Async generator
    await async_generator_example()

# Run the async example
# asyncio.run(main_async_example())
```

## 🧠 Memory Management & GIL

### 1. Memory Management

```python
import sys
import gc
import weakref
from memory_profiler import profile  # pip install memory-profiler

class MemoryEfficientDataProcessor:
    """Demonstrates memory-efficient data processing patterns"""
    
    def __init__(self):
        self._cache = weakref.WeakValueDictionary()  # Weak references
    
    @profile  # Decorator to profile memory usage
    def process_large_dataset_inefficient(self, data):
        """Inefficient approach - loads everything into memory"""
        # BAD: Creates multiple copies in memory
        processed = []
        for item in data:
            processed.append(item * 2)
        
        doubled = [x * 2 for x in processed]  # Another copy
        return doubled
    
    @profile
    def process_large_dataset_efficient(self, data):
        """Efficient approach using generators"""
        # GOOD: Processes items on-demand
        def process_item(item):
            return item * 2 * 2  # Combined operations
        
        return (process_item(item) for item in data)
    
    def demonstrate_memory_management(self):
        """Demonstrate various memory management techniques"""
        
        # Object size inspection
        data = list(range(10000))
        print(f"Size of list: {sys.getsizeof(data)} bytes")
        
        # Generator vs list memory usage
        gen = (x for x in range(10000))
        print(f"Size of generator: {sys.getsizeof(gen)} bytes")
        
        # Manual garbage collection
        print(f"Objects before GC: {len(gc.get_objects())}")
        del data  # Delete reference
        gc.collect()  # Force garbage collection
        print(f"Objects after GC: {len(gc.get_objects())}")
        
        # Weak references for caching
        class ExpensiveObject:
            def __init__(self, data):
                self.data = data
        
        obj = ExpensiveObject("expensive data")
        self._cache['key1'] = obj
        
        # Object exists in cache
        print(f"Cache contains key1: {'key1' in self._cache}")
        
        del obj  # Delete strong reference
        gc.collect()
        
        # Object removed from weak reference cache
        print(f"Cache contains key1 after del: {'key1' in self._cache}")

def demonstrate_gil_effects():
    """Demonstrate Global Interpreter Lock (GIL) effects"""
    import threading
    import time
    
    def cpu_bound_task(n):
        """CPU-intensive task to demonstrate GIL"""
        count = 0
        for i in range(n):
            count += i * i
        return count
    
    def io_bound_task(duration):
        """I/O-bound task (not affected by GIL)"""
        time.sleep(duration)
        return f"Completed after {duration} seconds"
    
    # CPU-bound tasks with threading (GIL limits performance)
    start_time = time.time()
    
    # Sequential execution
    result1 = cpu_bound_task(1000000)
    result2 = cpu_bound_task(1000000)
    sequential_time = time.time() - start_time
    
    # Threaded execution (won't be much faster due to GIL)
    start_time = time.time()
    threads = []
    results = []
    
    def thread_worker(func, arg, results, index):
        results[index] = func(arg)
    
    results = [None, None]
    thread1 = threading.Thread(target=thread_worker, args=(cpu_bound_task, 1000000, results, 0))
    thread2 = threading.Thread(target=thread_worker, args=(cpu_bound_task, 1000000, results, 1))
    
    thread1.start()
    thread2.start()
    thread1.join()
    thread2.join()
    
    threaded_time = time.time() - start_time
    
    print(f"Sequential CPU tasks: {sequential_time:.2f}s")
    print(f"Threaded CPU tasks: {threaded_time:.2f}s")
    print(f"Threading speedup: {sequential_time / threaded_time:.2f}x")
    
    # I/O-bound tasks with threading (good performance gain)
    start_time = time.time()
    io_bound_task(1)
    io_bound_task(1)
    sequential_io_time = time.time() - start_time
    
    start_time = time.time()
    thread1 = threading.Thread(target=io_bound_task, args=(1,))
    thread2 = threading.Thread(target=io_bound_task, args=(1,))
    
    thread1.start()
    thread2.start()
    thread1.join()
    thread2.join()
    
    threaded_io_time = time.time() - start_time
    
    print(f"Sequential I/O tasks: {sequential_io_time:.2f}s")
    print(f"Threaded I/O tasks: {threaded_io_time:.2f}s")
    print(f"I/O threading speedup: {sequential_io_time / threaded_io_time:.2f}x")

# Usage
if __name__ == "__main__":
    processor = MemoryEfficientDataProcessor()
    processor.demonstrate_memory_management()
    demonstrate_gil_effects()
```

## 🎯 Common Interview Questions

### Q1: Explain the difference between `@staticmethod`, `@classmethod`, and instance methods
**Answer**: 
- **Instance methods**: Take `self` as first parameter, operate on instance data
- **`@classmethod`**: Take `cls` as first parameter, operate on class data, can access class variables
- **`@staticmethod`**: No special first parameter, utility functions that don't need instance or class data

### Q2: How does Python manage memory internally?
**Answer**: Python uses reference counting + garbage collection for memory management. Each object has a reference count that increases/decreases as references are created/destroyed. When count reaches zero, memory is freed. Garbage collector handles circular references that reference counting can't resolve.

### Q3: What is the Global Interpreter Lock (GIL)?
**Answer**: GIL is a mutex that protects Python object access, allowing only one thread to execute Python code at a time. This makes threading ineffective for CPU-bound tasks but still useful for I/O-bound tasks.

### Q4: When would you use generators vs lists?
**Answer**: Use generators for:
- Large datasets that don't fit in memory
- One-time iteration over data
- Memory-efficient processing pipelines
Use lists when you need random access, multiple iterations, or len() operations.

### Q5: Explain the difference between `__str__` and `__repr__`
**Answer**: 
- `__str__`: User-friendly string representation, used by `print()` and `str()`
- `__repr__`: Developer-friendly unambiguous representation, used by `repr()` and debuggers

## 📝 Practice Exercises

### Exercise 1: Design a Data Pipeline Class
Create a class hierarchy for different types of data pipelines (batch, streaming, real-time) with proper inheritance and polymorphism.

### Exercise 2: Memory-Efficient File Processor
Implement a generator-based file processor that can handle files larger than available RAM.

### Exercise 3: Async Data Fetcher
Build an async system that fetches data from multiple APIs concurrently and aggregates results.

### Exercise 4: Thread-Safe Cache
Implement a thread-safe LRU cache using appropriate synchronization primitives.

### Exercise 5: Custom Context Manager
Create a context manager for database transactions with automatic rollback on errors.

---

**Next**: Move to `03_Data_Engineering_Libs.md` for pandas, numpy, and other essential data engineering libraries.
