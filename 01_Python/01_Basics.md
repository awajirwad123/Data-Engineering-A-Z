# Python Basics for Data Engineering

## 📚 Core Concepts

### 1. Data Types & Structures

#### **Basic Data Types**
```python
# Numbers
integer = 42
floating = 3.14159
complex_num = 3 + 4j

# Strings
text = "Data Engineering"
raw_string = r"C:\path\to\file"
f_string = f"Processing {integer} records"

# Boolean
is_valid = True
is_empty = False
```

#### **Collections**

**Lists** - Ordered, mutable sequences
```python
# Creation and manipulation
data_sources = ['S3', 'Redshift', 'Kafka', 'MongoDB']
data_sources.append('BigQuery')
data_sources.extend(['Snowflake', 'Databricks'])

# List comprehensions (crucial for data processing)
squared = [x**2 for x in range(10)]
filtered = [x for x in data_sources if 'S' in x]
```

**Tuples** - Ordered, immutable sequences
```python
# Database connection config
db_config = ('localhost', 5432, 'postgres', 'password')
host, port, user, password = db_config  # Unpacking

# Named tuples for better readability
from collections import namedtuple
ConnectionConfig = namedtuple('ConnectionConfig', ['host', 'port', 'user', 'password'])
config = ConnectionConfig('localhost', 5432, 'postgres', 'password')
```

**Dictionaries** - Key-value pairs (essential for JSON/config handling)
```python
# ETL job configuration
etl_config = {
    'source': 'S3',
    'destination': 'Redshift',
    'batch_size': 1000,
    'retry_count': 3
}

# Dictionary comprehensions
table_counts = {table: len(data) for table, data in database_tables.items()}

# Safe access
batch_size = etl_config.get('batch_size', 500)  # Default to 500
```

**Sets** - Unique, unordered collections
```python
# Data deduplication
unique_users = set(['user1', 'user2', 'user1', 'user3'])  # {'user1', 'user2', 'user3'}

# Set operations for data analysis
table_a_columns = {'id', 'name', 'email', 'created_at'}
table_b_columns = {'id', 'name', 'phone', 'updated_at'}

common_columns = table_a_columns & table_b_columns  # Intersection
all_columns = table_a_columns | table_b_columns     # Union
diff_columns = table_a_columns - table_b_columns    # Difference
```

### 2. Control Flow

#### **Loops**
```python
# For loops with data processing
data_files = ['file1.csv', 'file2.csv', 'file3.csv']

# Basic iteration
for file in data_files:
    process_file(file)

# Enumerate for index tracking
for index, file in enumerate(data_files):
    print(f"Processing file {index + 1}: {file}")

# Zip for parallel iteration
file_sizes = [1024, 2048, 512]
for file, size in zip(data_files, file_sizes):
    print(f"{file}: {size} bytes")

# While loops for streaming data
while True:
    message = kafka_consumer.poll()
    if message:
        process_message(message)
    else:
        break
```

#### **Conditionals**
```python
# Data validation
def validate_record(record):
    if not record:
        return False
    elif 'id' not in record:
        return False
    elif record.get('age', 0) < 0:
        return False
    else:
        return True

# Ternary operator
status = 'active' if record_count > 0 else 'inactive'
```

### 3. Functions

#### **Basic Functions**
```python
def extract_data(source_path, file_format='csv'):
    """Extract data from various file formats"""
    if file_format == 'csv':
        return pd.read_csv(source_path)
    elif file_format == 'json':
        return pd.read_json(source_path)
    else:
        raise ValueError(f"Unsupported format: {file_format}")
```

#### **Arguments & Parameters**
```python
def load_data(data, *tables, **connection_params):
    """
    Load data into multiple tables with flexible connection parameters
    
    Args:
        data: DataFrame to load
        *tables: Variable number of table names
        **connection_params: Database connection parameters
    """
    host = connection_params.get('host', 'localhost')
    port = connection_params.get('port', 5432)
    
    for table in tables:
        print(f"Loading data into {table}")
        # Load logic here

# Usage
load_data(df, 'users', 'orders', host='prod-db', port=5432, timeout=30)
```

#### **Recursion**
```python
def flatten_nested_json(obj, parent_key='', sep='_'):
    """Recursively flatten nested JSON structures"""
    items = []
    if isinstance(obj, dict):
        for k, v in obj.items():
            new_key = f"{parent_key}{sep}{k}" if parent_key else k
            items.extend(flatten_nested_json(v, new_key, sep=sep).items())
    else:
        return {parent_key: obj}
    return dict(items)
```

#### **Decorators**
```python
import time
from functools import wraps

def timing_decorator(func):
    """Measure execution time of data processing functions"""
    @wraps(func)
    def wrapper(*args, **kwargs):
        start_time = time.time()
        result = func(*args, **kwargs)
        end_time = time.time()
        print(f"{func.__name__} took {end_time - start_time:.2f} seconds")
        return result
    return wrapper

@timing_decorator
def process_large_dataset(data):
    # Expensive operation
    return data.groupby('category').sum()

# Decorator with parameters
def retry(max_attempts=3):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(max_attempts):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts - 1:
                        raise e
                    print(f"Attempt {attempt + 1} failed: {e}")
            return None
        return wrapper
    return decorator

@retry(max_attempts=3)
def fetch_api_data(url):
    # API call that might fail
    pass
```

### 4. Error Handling

#### **Try-Except-Finally**
```python
def safe_file_processing(file_path):
    file_handle = None
    try:
        file_handle = open(file_path, 'r')
        data = json.load(file_handle)
        return process_data(data)
    
    except FileNotFoundError:
        print(f"File not found: {file_path}")
        return None
    
    except json.JSONDecodeError as e:
        print(f"Invalid JSON in {file_path}: {e}")
        return None
    
    except Exception as e:
        print(f"Unexpected error processing {file_path}: {e}")
        return None
    
    finally:
        if file_handle:
            file_handle.close()
```

#### **Custom Exceptions**
```python
class DataValidationError(Exception):
    """Raised when data validation fails"""
    def __init__(self, message, error_count=None):
        super().__init__(message)
        self.error_count = error_count

class ETLPipelineError(Exception):
    """Raised when ETL pipeline encounters an error"""
    pass

def validate_data_quality(df):
    errors = []
    
    # Check for null values
    if df.isnull().sum().sum() > 0:
        errors.append("Null values found")
    
    # Check for duplicates
    if df.duplicated().sum() > 0:
        errors.append("Duplicate records found")
    
    if errors:
        raise DataValidationError(
            f"Data validation failed: {', '.join(errors)}", 
            len(errors)
        )
```

### 5. File I/O

#### **Reading Files**
```python
# Text files
def read_log_file(file_path):
    with open(file_path, 'r', encoding='utf-8') as file:
        lines = file.readlines()
    return [line.strip() for line in lines]

# JSON files
def read_config(config_path):
    with open(config_path, 'r') as file:
        return json.load(file)

# CSV files (basic, pandas is better)
import csv
def read_csv_basic(file_path):
    data = []
    with open(file_path, 'r') as file:
        reader = csv.DictReader(file)
        for row in reader:
            data.append(row)
    return data
```

#### **Writing Files**
```python
# JSON output
def write_processed_data(data, output_path):
    with open(output_path, 'w') as file:
        json.dump(data, file, indent=2, default=str)  # default=str for datetime

# Batch writing for large datasets
def write_batch_data(data_generator, output_path, batch_size=1000):
    with open(output_path, 'w') as file:
        batch = []
        for record in data_generator:
            batch.append(record)
            if len(batch) >= batch_size:
                for item in batch:
                    file.write(json.dumps(item) + '\n')
                batch = []
        
        # Write remaining records
        for item in batch:
            file.write(json.dumps(item) + '\n')
```

## 🎯 Common Interview Questions

### Q1: Explain the difference between lists and tuples
**Answer**: Lists are mutable (can be changed) and use square brackets, while tuples are immutable (cannot be changed) and use parentheses. Tuples are more memory efficient and can be used as dictionary keys due to their immutability.

### Q2: What is the difference between `==` and `is`?
**Answer**: `==` compares values while `is` compares object identity (memory location). Use `==` for value comparison and `is` for identity comparison (commonly used with `None`).

### Q3: How do you handle large files in Python?
**Answer**: Use generators, read files in chunks, or use pandas with `chunksize` parameter to avoid memory issues:
```python
def read_large_file(file_path):
    with open(file_path, 'r') as file:
        for line in file:  # Generator approach
            yield line.strip()

# Pandas chunking
for chunk in pd.read_csv('large_file.csv', chunksize=10000):
    process_chunk(chunk)
```

### Q4: Explain list comprehensions vs generator expressions
**Answer**: List comprehensions create the entire list in memory immediately, while generator expressions create an iterator that yields items on demand:
```python
# List comprehension - creates full list
squares_list = [x**2 for x in range(1000000)]  # Uses memory

# Generator expression - lazy evaluation
squares_gen = (x**2 for x in range(1000000))   # Memory efficient
```

## 📝 Practice Exercises

### Exercise 1: Data Deduplication
Write a function that removes duplicate records from a list of dictionaries based on a specific key.

### Exercise 2: File Processing Pipeline
Create a function that reads multiple CSV files, validates the data, and combines them into a single output file.

### Exercise 3: Configuration Manager
Implement a configuration manager that reads from JSON/YAML files with environment variable overrides.

### Exercise 4: Error-Safe Data Processor
Write a robust data processing function that handles various types of errors gracefully and logs them appropriately.

### Exercise 5: Memory-Efficient File Reader
Implement a file reader that can handle files larger than available RAM using generators.

---

**Next**: Move to `02_Advanced.md` for object-oriented programming, concurrency, and advanced Python concepts.
