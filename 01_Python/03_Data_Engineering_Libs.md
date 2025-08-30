# Data Engineering Libraries in Python

## 📊 Pandas - Data Manipulation and Analysis

### 1. DataFrame Fundamentals

#### **Creating and Loading Data**
```python
import pandas as pd
import numpy as np
from datetime import datetime, timedelta

# Creating DataFrames
data = {
    'user_id': [1, 2, 3, 4, 5],
    'username': ['alice', 'bob', 'charlie', 'diana', 'eve'],
    'signup_date': ['2024-01-01', '2024-01-02', '2024-01-03', '2024-01-04', '2024-01-05'],
    'revenue': [100.0, 150.5, 200.0, 75.25, 300.0],
    'is_premium': [True, False, True, False, True]
}

df = pd.DataFrame(data)

# Reading from various sources
df_csv = pd.read_csv('users.csv', 
                     parse_dates=['signup_date'],
                     dtype={'user_id': 'int32', 'revenue': 'float32'})

df_json = pd.read_json('users.json', orient='records')

# Reading large files in chunks (memory efficient)
chunk_size = 10000
chunks = []
for chunk in pd.read_csv('large_file.csv', chunksize=chunk_size):
    # Process each chunk
    processed_chunk = chunk.groupby('category').sum()
    chunks.append(processed_chunk)

# Combine all chunks
final_result = pd.concat(chunks, ignore_index=True)
```

#### **Data Types and Memory Optimization**
```python
def optimize_dataframe_memory(df):
    """Optimize DataFrame memory usage"""
    
    # Check current memory usage
    print(f"Original memory usage: {df.memory_usage(deep=True).sum() / 1024**2:.2f} MB")
    
    for col in df.columns:
        col_type = df[col].dtype
        
        if col_type != 'object':
            c_min = df[col].min()
            c_max = df[col].max()
            
            # Optimize integers
            if str(col_type)[:3] == 'int':
                if c_min > np.iinfo(np.int8).min and c_max < np.iinfo(np.int8).max:
                    df[col] = df[col].astype(np.int8)
                elif c_min > np.iinfo(np.int16).min and c_max < np.iinfo(np.int16).max:
                    df[col] = df[col].astype(np.int16)
                elif c_min > np.iinfo(np.int32).min and c_max < np.iinfo(np.int32).max:
                    df[col] = df[col].astype(np.int32)
            
            # Optimize floats
            elif str(col_type)[:5] == 'float':
                if c_min > np.finfo(np.float32).min and c_max < np.finfo(np.float32).max:
                    df[col] = df[col].astype(np.float32)
        
        # Convert strings to categories if low cardinality
        else:
            num_unique_values = len(df[col].unique())
            num_total_values = len(df[col])
            if num_unique_values / num_total_values < 0.5:
                df[col] = df[col].astype('category')
    
    print(f"Optimized memory usage: {df.memory_usage(deep=True).sum() / 1024**2:.2f} MB")
    return df

# Usage
df_optimized = optimize_dataframe_memory(df.copy())
```

### 2. Data Selection and Filtering

```python
# Basic selection
user_ids = df['user_id']  # Series
user_data = df[['user_id', 'username']]  # DataFrame

# Boolean indexing
premium_users = df[df['is_premium'] == True]
high_revenue_users = df[df['revenue'] > 150]

# Complex filtering
filtered_df = df[
    (df['revenue'] > 100) & 
    (df['is_premium'] == True) & 
    (df['signup_date'] >= '2024-01-02')
]

# Query method (more readable for complex conditions)
query_result = df.query('revenue > 100 and is_premium == True')

# isin for multiple values
target_users = df[df['username'].isin(['alice', 'charlie', 'eve'])]

# String operations
users_with_a = df[df['username'].str.startswith('a')]
users_pattern = df[df['username'].str.contains(r'[ae]', regex=True)]

# Null value handling
df_with_nulls = df.copy()
df_with_nulls.loc[2, 'revenue'] = np.nan

non_null_revenue = df_with_nulls[df_with_nulls['revenue'].notna()]
null_revenue = df_with_nulls[df_with_nulls['revenue'].isna()]
```

### 3. Joins and Merging

```python
# Sample data for joins
orders_data = {
    'order_id': [101, 102, 103, 104, 105],
    'user_id': [1, 2, 1, 3, 6],  # Note: user_id 6 doesn't exist in users
    'product': ['laptop', 'mouse', 'keyboard', 'monitor', 'tablet'],
    'order_amount': [1200, 25, 80, 300, 600],
    'order_date': ['2024-01-15', '2024-01-16', '2024-01-17', '2024-01-18', '2024-01-19']
}

orders_df = pd.DataFrame(orders_data)

# Different types of joins
# Inner join (default) - only matching records
inner_join = pd.merge(df, orders_df, on='user_id', how='inner')

# Left join - all records from left DataFrame
left_join = pd.merge(df, orders_df, on='user_id', how='left')

# Right join - all records from right DataFrame
right_join = pd.merge(df, orders_df, on='user_id', how='right')

# Outer join - all records from both DataFrames
outer_join = pd.merge(df, orders_df, on='user_id', how='outer')

# Join on different column names
user_profiles = pd.DataFrame({
    'id': [1, 2, 3, 4, 5],
    'age': [25, 30, 35, 28, 32],
    'city': ['NY', 'SF', 'LA', 'Chicago', 'Boston']
})

# Merge with different column names
merged_with_profiles = pd.merge(
    df, user_profiles, 
    left_on='user_id', right_on='id', 
    how='left'
)

# Multiple key joins
user_sessions = pd.DataFrame({
    'user_id': [1, 1, 2, 2, 3],
    'session_date': ['2024-01-15', '2024-01-16', '2024-01-16', '2024-01-17', '2024-01-18'],
    'session_duration': [30, 45, 25, 60, 35]
})

# Join on multiple columns
multi_key_join = pd.merge(
    orders_df, user_sessions,
    left_on=['user_id', 'order_date'],
    right_on=['user_id', 'session_date'],
    how='inner'
)

# Index-based joins (more efficient for large datasets)
df_indexed = df.set_index('user_id')
orders_indexed = orders_df.set_index('user_id')
index_join = df_indexed.join(orders_indexed, how='left', rsuffix='_order')
```

### 4. GroupBy Operations

```python
# Basic groupby operations
revenue_by_premium = df.groupby('is_premium')['revenue'].agg(['sum', 'mean', 'count'])

# Multiple grouping columns
orders_df['order_month'] = pd.to_datetime(orders_df['order_date']).dt.to_period('M')
monthly_stats = orders_df.groupby(['user_id', 'order_month']).agg({
    'order_amount': ['sum', 'mean', 'count'],
    'order_id': 'count'
}).round(2)

# Custom aggregation functions
def revenue_range(series):
    return series.max() - series.min()

def top_products(series):
    return series.value_counts().head(2).to_dict()

advanced_agg = orders_df.groupby('user_id').agg({
    'order_amount': ['sum', 'mean', revenue_range],
    'product': [top_products, 'count'],
    'order_date': ['min', 'max']
})

# Apply custom functions to groups
def user_analysis(group):
    """Custom analysis function for each user group"""
    return pd.Series({
        'total_orders': len(group),
        'total_spent': group['order_amount'].sum(),
        'avg_order_value': group['order_amount'].mean(),
        'first_order': group['order_date'].min(),
        'last_order': group['order_date'].max(),
        'favorite_product': group['product'].mode().iloc[0] if not group['product'].mode().empty else None
    })

user_insights = orders_df.groupby('user_id').apply(user_analysis)

# Rolling window operations (time-series analysis)
time_series_data = pd.DataFrame({
    'date': pd.date_range('2024-01-01', periods=30, freq='D'),
    'sales': np.random.randint(100, 1000, 30),
    'customers': np.random.randint(10, 50, 30)
})

time_series_data = time_series_data.set_index('date')

# 7-day rolling averages
time_series_data['sales_7d_avg'] = time_series_data['sales'].rolling(window=7).mean()
time_series_data['customers_7d_avg'] = time_series_data['customers'].rolling(window=7).mean()

# Exponentially weighted moving average
time_series_data['sales_ewm'] = time_series_data['sales'].ewm(span=7).mean()
```

### 5. Apply Functions and Transformations

```python
# Apply functions to Series
df['username_upper'] = df['username'].apply(str.upper)
df['revenue_category'] = df['revenue'].apply(
    lambda x: 'high' if x > 150 else 'medium' if x > 100 else 'low'
)

# Apply with additional arguments
def categorize_user(revenue, is_premium):
    if is_premium and revenue > 200:
        return 'vip'
    elif is_premium:
        return 'premium'
    elif revenue > 150:
        return 'high_value'
    else:
        return 'standard'

df['user_category'] = df.apply(
    lambda row: categorize_user(row['revenue'], row['is_premium']), 
    axis=1
)

# Vectorized operations (much faster than apply)
# Instead of: df['revenue_doubled'] = df['revenue'].apply(lambda x: x * 2)
df['revenue_doubled'] = df['revenue'] * 2  # Vectorized

# Instead of: df['is_high_revenue'] = df['revenue'].apply(lambda x: x > 150)
df['is_high_revenue'] = df['revenue'] > 150  # Vectorized

# Complex transformations with map
revenue_mapping = {
    'low': 1,
    'medium': 2,
    'high': 3
}
df['revenue_score'] = df['revenue_category'].map(revenue_mapping)

# Transform groups
def normalize_by_group(group):
    """Normalize values within each group"""
    return (group - group.mean()) / group.std()

df['revenue_normalized'] = df.groupby('is_premium')['revenue'].transform(normalize_by_group)

# Cumulative operations
df_sorted = df.sort_values('signup_date')
df_sorted['cumulative_users'] = df_sorted['user_id'].cumcount() + 1
df_sorted['cumulative_revenue'] = df_sorted['revenue'].cumsum()
```

### 6. Handling Missing Data

```python
# Create sample data with missing values
sample_data = {
    'id': [1, 2, 3, 4, 5, 6],
    'name': ['Alice', 'Bob', None, 'Diana', 'Eve', 'Frank'],
    'age': [25, None, 30, 28, None, 35],
    'salary': [50000, 60000, None, 55000, 70000, None],
    'department': ['IT', 'HR', 'IT', None, 'Finance', 'IT']
}

df_missing = pd.DataFrame(sample_data)

# Identify missing data
print("Missing values per column:")
print(df_missing.isnull().sum())

print("\nPercentage of missing values:")
print((df_missing.isnull().sum() / len(df_missing)) * 100)

# Drop missing values
df_dropna = df_missing.dropna()  # Drop rows with any missing values
df_dropna_thresh = df_missing.dropna(thresh=4)  # Keep rows with at least 4 non-null values
df_dropna_cols = df_missing.dropna(axis=1)  # Drop columns with any missing values

# Fill missing values
df_filled = df_missing.copy()

# Fill with specific values
df_filled['name'] = df_filled['name'].fillna('Unknown')
df_filled['department'] = df_filled['department'].fillna('Unassigned')

# Fill with statistical measures
df_filled['age'] = df_filled['age'].fillna(df_filled['age'].mean())
df_filled['salary'] = df_filled['salary'].fillna(df_filled['salary'].median())

# Forward fill and backward fill
df_time_series = pd.DataFrame({
    'date': pd.date_range('2024-01-01', periods=10, freq='D'),
    'value': [10, None, 15, None, None, 25, 30, None, 35, 40]
})

df_time_series['value_ffill'] = df_time_series['value'].fillna(method='ffill')
df_time_series['value_bfill'] = df_time_series['value'].fillna(method='bfill')

# Interpolation for numerical data
df_time_series['value_interpolated'] = df_time_series['value'].interpolate()

# Group-based filling
def fill_by_group(group):
    return group.fillna(group.mean())

df_grouped_fill = df_missing.copy()
df_grouped_fill['salary'] = df_grouped_fill.groupby('department')['salary'].transform(fill_by_group)
```

## 🔢 NumPy - Numerical Computing

### 1. Arrays and Vectorization

```python
import numpy as np

# Array creation
arr_1d = np.array([1, 2, 3, 4, 5])
arr_2d = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])

# Array creation functions
zeros = np.zeros((3, 4))
ones = np.ones((2, 3))
identity = np.eye(3)
random_data = np.random.randn(1000, 5)  # Normal distribution
random_uniform = np.random.uniform(0, 1, (100, 3))

# Arange and linspace
sequence = np.arange(0, 10, 0.5)  # Start, stop, step
linear_space = np.linspace(0, 1, 11)  # Start, stop, number of points

# Vectorized operations (much faster than Python loops)
data = np.random.randn(1000000)

# Vectorized arithmetic
result = data * 2 + 1  # Applied to all elements at once

# Comparison with Python loop
import time

# Vectorized operation
start = time.time()
vectorized_result = data * 2 + 1
vectorized_time = time.time() - start

# Python loop (slow)
start = time.time()
loop_result = []
for x in data:
    loop_result.append(x * 2 + 1)
loop_time = time.time() - start

print(f"Vectorized: {vectorized_time:.4f}s")
print(f"Loop: {loop_time:.4f}s")
print(f"Speedup: {loop_time / vectorized_time:.1f}x")
```

### 2. Broadcasting

```python
# Broadcasting examples
arr_2d = np.random.randn(4, 3)
arr_1d = np.array([1, 2, 3])

# Broadcasting: add 1D array to each row of 2D array
result = arr_2d + arr_1d  # (4,3) + (3,) -> (4,3)

# Broadcasting with different shapes
matrix = np.random.randn(3, 4)
column_vector = np.array([[1], [2], [3]])  # Shape (3, 1)
row_vector = np.array([10, 20, 30, 40])    # Shape (4,)

# Add column vector to each row
result1 = matrix + column_vector  # (3,4) + (3,1) -> (3,4)

# Add row vector to each column
result2 = matrix + row_vector     # (3,4) + (4,) -> (3,4)

# Complex broadcasting for data normalization
data_matrix = np.random.randn(1000, 5)  # 1000 samples, 5 features

# Normalize each feature (column) independently
means = data_matrix.mean(axis=0)      # Shape (5,)
stds = data_matrix.std(axis=0)        # Shape (5,)
normalized = (data_matrix - means) / stds  # Broadcasting

# Alternative using keepdims
means_2d = data_matrix.mean(axis=0, keepdims=True)  # Shape (1, 5)
stds_2d = data_matrix.std(axis=0, keepdims=True)    # Shape (1, 5)
normalized_alt = (data_matrix - means_2d) / stds_2d
```

### 3. Array Operations and Functions

```python
# Mathematical operations
data = np.random.randn(100, 10)

# Statistical functions
mean_vals = np.mean(data, axis=0)     # Mean along columns
std_vals = np.std(data, axis=0)       # Standard deviation
percentiles = np.percentile(data, [25, 50, 75], axis=0)

# Logical operations
positive_mask = data > 0
negative_count = np.sum(data < 0, axis=1)  # Count negatives per row

# Where function for conditional operations
# Replace negative values with 0
cleaned_data = np.where(data < 0, 0, data)

# Complex conditions
# Replace values: if > 2 then 2, if < -2 then -2, else keep original
clipped_data = np.where(data > 2, 2, np.where(data < -2, -2, data))

# Sorting and searching
sorted_data = np.sort(data, axis=1)  # Sort each row
sort_indices = np.argsort(data, axis=1)  # Get sort indices

# Find unique values
unique_vals, counts = np.unique(data.round(1), return_counts=True)

# Boolean indexing
outliers = data[np.abs(data) > 2]  # All values with absolute value > 2
```

### 4. Linear Algebra Operations

```python
# Matrix operations
A = np.random.randn(3, 3)
B = np.random.randn(3, 3)
x = np.random.randn(3)

# Matrix multiplication
C = np.dot(A, B)  # or A @ B (Python 3.5+)
y = np.dot(A, x)  # Matrix-vector multiplication

# Linear algebra functions
det_A = np.linalg.det(A)           # Determinant
inv_A = np.linalg.inv(A)           # Inverse
eigenvals, eigenvecs = np.linalg.eig(A)  # Eigenvalues and eigenvectors

# Solve linear system Ax = b
b = np.random.randn(3)
solution = np.linalg.solve(A, b)

# Least squares regression
# Generate sample data
n_samples, n_features = 100, 3
X = np.random.randn(n_samples, n_features)
true_coef = np.array([1.5, -2.0, 0.5])
y = X @ true_coef + 0.1 * np.random.randn(n_samples)

# Add bias column
X_with_bias = np.column_stack([np.ones(n_samples), X])

# Solve using normal equation: (X^T X)^-1 X^T y
coef = np.linalg.solve(X_with_bias.T @ X_with_bias, X_with_bias.T @ y)
print(f"True coefficients: {np.concatenate([[0], true_coef])}")
print(f"Estimated coefficients: {coef}")

# SVD for dimensionality reduction
U, s, Vt = np.linalg.svd(X, full_matrices=False)
# Keep only top k components
k = 2
X_reduced = U[:, :k] @ np.diag(s[:k])
```

## ☁️ Boto3 - AWS Integration

### 1. S3 Operations

```python
import boto3
from botocore.exceptions import ClientError
import json
from io import StringIO

# Initialize S3 client
s3_client = boto3.client('s3')
s3_resource = boto3.resource('s3')

class S3DataManager:
    """Comprehensive S3 data management for data engineering"""
    
    def __init__(self, bucket_name):
        self.bucket_name = bucket_name
        self.s3_client = boto3.client('s3')
        self.s3_resource = boto3.resource('s3')
    
    def upload_dataframe(self, df, key, file_format='csv'):
        """Upload pandas DataFrame to S3 in various formats"""
        
        if file_format == 'csv':
            # Upload as CSV
            csv_buffer = StringIO()
            df.to_csv(csv_buffer, index=False)
            self.s3_client.put_object(
                Bucket=self.bucket_name,
                Key=key,
                Body=csv_buffer.getvalue(),
                ContentType='text/csv'
            )
        
        elif file_format == 'parquet':
            # Upload as Parquet (more efficient for analytics)
            import io
            buffer = io.BytesIO()
            df.to_parquet(buffer, index=False)
            buffer.seek(0)
            
            self.s3_client.put_object(
                Bucket=self.bucket_name,
                Key=key,
                Body=buffer.getvalue(),
                ContentType='application/octet-stream'
            )
        
        elif file_format == 'json':
            # Upload as JSON
            json_buffer = StringIO()
            df.to_json(json_buffer, orient='records', lines=True)
            self.s3_client.put_object(
                Bucket=self.bucket_name,
                Key=key,
                Body=json_buffer.getvalue(),
                ContentType='application/json'
            )
    
    def download_to_dataframe(self, key, file_format='csv'):
        """Download S3 object and convert to pandas DataFrame"""
        
        try:
            response = self.s3_client.get_object(Bucket=self.bucket_name, Key=key)
            
            if file_format == 'csv':
                return pd.read_csv(StringIO(response['Body'].read().decode('utf-8')))
            
            elif file_format == 'parquet':
                return pd.read_parquet(io.BytesIO(response['Body'].read()))
            
            elif file_format == 'json':
                return pd.read_json(StringIO(response['Body'].read().decode('utf-8')), lines=True)
        
        except ClientError as e:
            print(f"Error downloading {key}: {e}")
            return None
    
    def list_files_with_metadata(self, prefix=''):
        """List files with metadata for data catalog purposes"""
        
        files_info = []
        paginator = self.s3_client.get_paginator('list_objects_v2')
        
        for page in paginator.paginate(Bucket=self.bucket_name, Prefix=prefix):
            if 'Contents' in page:
                for obj in page['Contents']:
                    # Get object metadata
                    head_response = self.s3_client.head_object(
                        Bucket=self.bucket_name, 
                        Key=obj['Key']
                    )
                    
                    files_info.append({
                        'key': obj['Key'],
                        'size_mb': obj['Size'] / (1024 * 1024),
                        'last_modified': obj['LastModified'],
                        'content_type': head_response.get('ContentType', 'unknown'),
                        'metadata': head_response.get('Metadata', {})
                    })
        
        return pd.DataFrame(files_info)
    
    def batch_upload_files(self, file_mapping, max_workers=5):
        """Upload multiple files concurrently"""
        import concurrent.futures
        import os
        
        def upload_file(local_path, s3_key):
            try:
                self.s3_client.upload_file(local_path, self.bucket_name, s3_key)
                return f"Uploaded {local_path} to {s3_key}"
            except Exception as e:
                return f"Error uploading {local_path}: {e}"
        
        with concurrent.futures.ThreadPoolExecutor(max_workers=max_workers) as executor:
            futures = [
                executor.submit(upload_file, local_path, s3_key)
                for local_path, s3_key in file_mapping.items()
            ]
            
            results = []
            for future in concurrent.futures.as_completed(futures):
                results.append(future.result())
        
        return results

# Usage example
s3_manager = S3DataManager('my-data-bucket')

# Upload sample data
sample_df = pd.DataFrame({
    'id': range(1000),
    'value': np.random.randn(1000),
    'category': np.random.choice(['A', 'B', 'C'], 1000)
})

s3_manager.upload_dataframe(sample_df, 'data/sample.parquet', 'parquet')
```

### 2. Other AWS Services

```python
class AWSDataPipeline:
    """Integration with multiple AWS services for data pipelines"""
    
    def __init__(self):
        self.s3 = boto3.client('s3')
        self.athena = boto3.client('athena')
        self.glue = boto3.client('glue')
        self.rds = boto3.client('rds')
        self.sns = boto3.client('sns')
    
    def query_athena(self, query, database, output_location):
        """Execute Athena query and return results"""
        
        # Start query execution
        response = self.athena.start_query_execution(
            QueryString=query,
            QueryExecutionContext={'Database': database},
            ResultConfiguration={'OutputLocation': output_location}
        )
        
        query_execution_id = response['QueryExecutionId']
        
        # Wait for query to complete
        import time
        while True:
            execution = self.athena.get_query_execution(QueryExecutionId=query_execution_id)
            status = execution['QueryExecution']['Status']['State']
            
            if status in ['SUCCEEDED', 'FAILED', 'CANCELLED']:
                break
            
            time.sleep(1)
        
        if status == 'SUCCEEDED':
            # Get results
            results = self.athena.get_query_results(QueryExecutionId=query_execution_id)
            
            # Convert to DataFrame
            columns = [col['Label'] for col in results['ResultSet']['ResultSetMetadata']['ColumnInfo']]
            rows = []
            
            for row in results['ResultSet']['Rows'][1:]:  # Skip header
                rows.append([field.get('VarCharValue', '') for field in row['Data']])
            
            return pd.DataFrame(rows, columns=columns)
        else:
            raise Exception(f"Query failed with status: {status}")
    
    def trigger_glue_job(self, job_name, arguments=None):
        """Trigger AWS Glue ETL job"""
        
        params = {'JobName': job_name}
        if arguments:
            params['Arguments'] = arguments
        
        response = self.glue.start_job_run(**params)
        return response['JobRunId']
    
    def send_notification(self, topic_arn, subject, message):
        """Send SNS notification"""
        
        self.sns.publish(
            TopicArn=topic_arn,
            Subject=subject,
            Message=message
        )
    
    def create_data_catalog_table(self, database_name, table_name, s3_location, columns):
        """Create Glue Data Catalog table for S3 data"""
        
        storage_descriptor = {
            'Columns': columns,
            'Location': s3_location,
            'InputFormat': 'org.apache.hadoop.mapred.TextInputFormat',
            'OutputFormat': 'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat',
            'SerdeInfo': {
                'SerializationLibrary': 'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe',
                'Parameters': {'field.delim': ','}
            }
        }
        
        table_input = {
            'Name': table_name,
            'StorageDescriptor': storage_descriptor,
            'TableType': 'EXTERNAL_TABLE'
        }
        
        self.glue.create_table(
            DatabaseName=database_name,
            TableInput=table_input
        )
```

## 🏹 PyArrow - High-Performance Data Processing

### 1. Parquet Files

```python
import pyarrow as pa
import pyarrow.parquet as pq
import pandas as pd

# Create sample data
df = pd.DataFrame({
    'id': range(10000),
    'timestamp': pd.date_range('2024-01-01', periods=10000, freq='1min'),
    'value': np.random.randn(10000),
    'category': np.random.choice(['A', 'B', 'C', 'D'], 10000),
    'is_valid': np.random.choice([True, False], 10000)
})

# Convert to Arrow Table
table = pa.Table.from_pandas(df)

# Write Parquet file with compression
pq.write_table(table, 'data.parquet', compression='snappy')

# Read Parquet file
table_read = pq.read_table('data.parquet')
df_read = table_read.to_pandas()

# Parquet with partitioning (great for big data)
df['year'] = df['timestamp'].dt.year
df['month'] = df['timestamp'].dt.month

table_partitioned = pa.Table.from_pandas(df)
pq.write_to_dataset(
    table_partitioned, 
    root_path='partitioned_data',
    partition_cols=['year', 'month'],
    compression='snappy'
)

# Read specific partitions
filtered_table = pq.read_table(
    'partitioned_data',
    filters=[('year', '=', 2024), ('month', '=', 1)]
)

# Memory-efficient reading of large files
parquet_file = pq.ParquetFile('data.parquet')

# Read in batches
for batch in parquet_file.iter_batches(batch_size=1000):
    # Process each batch
    batch_df = batch.to_pandas()
    # Perform operations on batch_df
```

### 2. Arrow Data Types and Performance

```python
# Define Arrow schema for better performance
schema = pa.schema([
    ('id', pa.int64()),
    ('name', pa.string()),
    ('value', pa.float64()),
    ('timestamp', pa.timestamp('ns')),
    ('is_active', pa.bool_())
])

# Create table with explicit schema
data = {
    'id': [1, 2, 3, 4, 5],
    'name': ['Alice', 'Bob', 'Charlie', 'Diana', 'Eve'],
    'value': [1.1, 2.2, 3.3, 4.4, 5.5],
    'timestamp': pd.date_range('2024-01-01', periods=5, freq='D'),
    'is_active': [True, False, True, True, False]
}

table = pa.table(data, schema=schema)

# Arrow compute functions (faster than pandas for many operations)
import pyarrow.compute as pc

# Filter operations
filtered = pc.filter(table, pc.greater(table['value'], 2.5))

# Aggregations
sum_value = pc.sum(table['value'])
count_active = pc.sum(pc.cast(table['is_active'], pa.int64()))

# String operations
upper_names = pc.ascii_upper(table['name'])

# Date/time operations
year_extracted = pc.year(table['timestamp'])
```

## 🗃️ SQLAlchemy - Database Connectivity

### 1. Database Connections and ORM

```python
from sqlalchemy import create_engine, Column, Integer, String, Float, Boolean, DateTime
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker
import pandas as pd

# Database connection
# PostgreSQL
pg_engine = create_engine('postgresql://user:password@localhost:5432/mydb')

# SQLite (for development)
sqlite_engine = create_engine('sqlite:///data.db')

# MySQL
mysql_engine = create_engine('mysql+pymysql://user:password@localhost:3306/mydb')

# Define ORM models
Base = declarative_base()

class User(Base):
    __tablename__ = 'users'
    
    id = Column(Integer, primary_key=True)
    username = Column(String(50), unique=True, nullable=False)
    email = Column(String(100), unique=True, nullable=False)
    is_active = Column(Boolean, default=True)
    created_at = Column(DateTime, default=datetime.utcnow)

class Order(Base):
    __tablename__ = 'orders'
    
    id = Column(Integer, primary_key=True)
    user_id = Column(Integer, nullable=False)
    amount = Column(Float, nullable=False)
    created_at = Column(DateTime, default=datetime.utcnow)

# Create tables
Base.metadata.create_all(sqlite_engine)

# Session management
Session = sessionmaker(bind=sqlite_engine)

class DatabaseManager:
    """Database operations for data engineering"""
    
    def __init__(self, engine):
        self.engine = engine
        self.Session = sessionmaker(bind=engine)
    
    def bulk_insert_from_dataframe(self, df, table_name, if_exists='append'):
        """Efficiently insert DataFrame to database"""
        
        df.to_sql(
            table_name, 
            self.engine, 
            if_exists=if_exists,
            index=False,
            method='multi',  # Use executemany for better performance
            chunksize=1000   # Insert in chunks
        )
    
    def execute_query_to_dataframe(self, query, params=None):
        """Execute SQL query and return DataFrame"""
        
        return pd.read_sql_query(query, self.engine, params=params)
    
    def upsert_data(self, df, table_name, unique_columns):
        """Upsert (INSERT or UPDATE) data based on unique columns"""
        
        # This is a simplified version - production code would use
        # database-specific UPSERT syntax (ON CONFLICT, MERGE, etc.)
        with self.engine.begin() as conn:
            # Check existing records
            existing_query = f"""
                SELECT {', '.join(unique_columns)} 
                FROM {table_name}
                WHERE ({', '.join(unique_columns)}) IN (
                    {', '.join(['(' + ', '.join(['?' for _ in unique_columns]) + ')' for _ in range(len(df))])}
                )
            """
            
            # Implement upsert logic based on your database
            # PostgreSQL: ON CONFLICT ... DO UPDATE
            # MySQL: ON DUPLICATE KEY UPDATE
            # SQLite: INSERT OR REPLACE
    
    def create_connection_pool(self, pool_size=5, max_overflow=10):
        """Create connection pool for production use"""
        
        from sqlalchemy.pool import QueuePool
        
        engine = create_engine(
            'postgresql://user:password@localhost:5432/mydb',
            poolclass=QueuePool,
            pool_size=pool_size,
            max_overflow=max_overflow,
            pool_pre_ping=True  # Validate connections before use
        )
        
        return engine

# Usage examples
db_manager = DatabaseManager(sqlite_engine)

# Insert DataFrame
sample_df = pd.DataFrame({
    'username': ['alice', 'bob', 'charlie'],
    'email': ['alice@email.com', 'bob@email.com', 'charlie@email.com'],
    'is_active': [True, True, False]
})

db_manager.bulk_insert_from_dataframe(sample_df, 'users')

# Query data
results = db_manager.execute_query_to_dataframe(
    "SELECT * FROM users WHERE is_active = ?", 
    params=[True]
)
```

## 🎯 Interview Questions & Optimization Tips

### Pandas Optimization Questions

**Q1: How do you optimize pandas operations for large datasets?**
```python
# 1. Use categorical data for string columns with low cardinality
df['category'] = df['category'].astype('category')

# 2. Use appropriate data types
df['id'] = df['id'].astype('int32')  # Instead of int64 if values fit

# 3. Use vectorized operations instead of apply
# BAD: df['result'] = df['value'].apply(lambda x: x * 2)
# GOOD: df['result'] = df['value'] * 2

# 4. Use chunking for very large files
for chunk in pd.read_csv('large_file.csv', chunksize=10000):
    process_chunk(chunk)

# 5. Use query() for complex filtering (can be faster)
df.query('value > 100 and category == "A"')
```

**Q2: Difference between merge, join, and concat?**
- **merge()**: Most flexible, can join on any columns, different join types
- **join()**: Joins on index, less flexible but simpler for index-based joins  
- **concat()**: Combines DataFrames along axis, useful for stacking data

**Q3: Why use Parquet over CSV?**
- **Compression**: Significantly smaller file sizes
- **Speed**: Faster read/write operations
- **Schema**: Preserves data types automatically
- **Columnar**: Efficient for analytics (only read needed columns)
- **Metadata**: Stores statistics for query optimization

### NumPy Performance Questions

**Q4: Explain broadcasting in NumPy**
Broadcasting allows operations between arrays of different shapes without explicit reshaping, following specific rules for dimension compatibility.

**Q5: When to use NumPy vs Pandas?**
- **NumPy**: Numerical computations, linear algebra, homogeneous data
- **Pandas**: Data manipulation, heterogeneous data, labeled data, time series

## 📝 Practice Exercises

### Exercise 1: Data Pipeline Optimization
Create a memory-efficient pipeline that processes a 1GB CSV file and outputs aggregated results.

### Exercise 2: Multi-format Data Converter
Build a tool that converts data between CSV, Parquet, and JSON formats with optimal settings.

### Exercise 3: AWS Data Synchronizer
Implement a system that syncs data between local files and S3, handling incremental updates.

### Exercise 4: Database ETL Pipeline
Create an ETL pipeline that extracts data from one database, transforms it using pandas, and loads it into another database.

### Exercise 5: Performance Benchmarking
Compare performance of different approaches for common data operations (groupby, joins, filtering).

---

**Next**: Move to `04_Practice_Questions.md` for coding problems and real-world data engineering scenarios.
