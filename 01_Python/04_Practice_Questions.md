# Python Practice Questions for Data Engineering

## 📚 Coding Problems & Real-World Scenarios

### 1. Data Structures & Algorithms

#### **Problem 1: Log File Analysis**
```python
"""
You have a log file with entries in this format:
"2024-01-15 10:30:45 ERROR Failed to connect to database"
"2024-01-15 10:31:02 INFO User login successful"
"2024-01-15 10:31:15 WARN High memory usage detected"

Write functions to:
1. Parse log entries and extract components
2. Count error types by hour
3. Find the top 5 most frequent error messages
4. Detect anomalous spikes in error rates
"""

import re
from datetime import datetime, timedelta
from collections import defaultdict, Counter
import pandas as pd

class LogAnalyzer:
    def __init__(self):
        self.log_pattern = re.compile(
            r'(\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}) (\w+) (.+)'
        )
    
    def parse_log_line(self, line):
        """Parse a single log line into components"""
        match = self.log_pattern.match(line.strip())
        if match:
            timestamp_str, level, message = match.groups()
            timestamp = datetime.strptime(timestamp_str, '%Y-%m-%d %H:%M:%S')
            return {
                'timestamp': timestamp,
                'level': level,
                'message': message,
                'hour': timestamp.hour
            }
        return None
    
    def parse_log_file(self, file_path):
        """Parse entire log file"""
        entries = []
        with open(file_path, 'r') as file:
            for line in file:
                entry = self.parse_log_line(line)
                if entry:
                    entries.append(entry)
        return entries
    
    def count_errors_by_hour(self, entries):
        """Count errors by hour of day"""
        error_counts = defaultdict(int)
        for entry in entries:
            if entry['level'] == 'ERROR':
                error_counts[entry['hour']] += 1
        return dict(error_counts)
    
    def top_error_messages(self, entries, top_n=5):
        """Find most frequent error messages"""
        error_messages = [
            entry['message'] for entry in entries 
            if entry['level'] == 'ERROR'
        ]
        return Counter(error_messages).most_common(top_n)
    
    def detect_error_spikes(self, entries, window_minutes=60, threshold=2.0):
        """Detect anomalous spikes in error rates"""
        # Group errors by time windows
        error_times = [
            entry['timestamp'] for entry in entries 
            if entry['level'] == 'ERROR'
        ]
        
        if not error_times:
            return []
        
        # Create time windows
        start_time = min(error_times)
        end_time = max(error_times)
        current_time = start_time
        
        window_counts = []
        while current_time <= end_time:
            window_end = current_time + timedelta(minutes=window_minutes)
            count = sum(
                1 for t in error_times 
                if current_time <= t < window_end
            )
            window_counts.append((current_time, count))
            current_time = window_end
        
        # Calculate mean and std
        counts = [count for _, count in window_counts]
        mean_count = sum(counts) / len(counts)
        std_count = (sum((x - mean_count) ** 2 for x in counts) / len(counts)) ** 0.5
        
        # Find spikes
        spikes = []
        for time_window, count in window_counts:
            if count > mean_count + threshold * std_count:
                spikes.append((time_window, count, mean_count + threshold * std_count))
        
        return spikes

# Test the analyzer
def test_log_analyzer():
    # Sample log data
    sample_logs = [
        "2024-01-15 10:30:45 ERROR Failed to connect to database",
        "2024-01-15 10:31:02 INFO User login successful", 
        "2024-01-15 10:31:15 WARN High memory usage detected",
        "2024-01-15 11:30:45 ERROR Failed to connect to database",
        "2024-01-15 11:35:12 ERROR Out of memory",
        "2024-01-15 11:35:13 ERROR Out of memory",
        "2024-01-15 11:35:14 ERROR Out of memory",
    ]
    
    analyzer = LogAnalyzer()
    entries = [analyzer.parse_log_line(log) for log in sample_logs]
    entries = [e for e in entries if e]  # Remove None values
    
    print("Errors by hour:", analyzer.count_errors_by_hour(entries))
    print("Top error messages:", analyzer.top_error_messages(entries))
    print("Error spikes:", analyzer.detect_error_spikes(entries))

# test_log_analyzer()
```

#### **Problem 2: Data Deduplication System**
```python
"""
Design a system to identify and remove duplicate records from large datasets.
Consider various matching strategies and efficiency.
"""

import hashlib
import json
from typing import List, Dict, Any, Tuple
import pandas as pd
from difflib import SequenceMatcher

class DataDeduplicator:
    def __init__(self):
        self.strategies = {
            'exact': self._exact_match,
            'fuzzy': self._fuzzy_match,
            'semantic': self._semantic_match
        }
    
    def _create_hash(self, record: Dict[str, Any], fields: List[str] = None) -> str:
        """Create hash for exact matching"""
        if fields:
            data = {k: v for k, v in record.items() if k in fields}
        else:
            data = record
        
        # Sort keys for consistent hashing
        sorted_data = json.dumps(data, sort_keys=True, default=str)
        return hashlib.md5(sorted_data.encode()).hexdigest()
    
    def _exact_match(self, records: List[Dict], key_fields: List[str] = None) -> Dict:
        """Find exact duplicate records"""
        seen_hashes = {}
        duplicates = []
        unique_records = []
        
        for i, record in enumerate(records):
            record_hash = self._create_hash(record, key_fields)
            
            if record_hash in seen_hashes:
                duplicates.append({
                    'original_index': seen_hashes[record_hash],
                    'duplicate_index': i,
                    'record': record,
                    'match_type': 'exact'
                })
            else:
                seen_hashes[record_hash] = i
                unique_records.append(record)
        
        return {
            'unique_records': unique_records,
            'duplicates': duplicates,
            'total_records': len(records),
            'unique_count': len(unique_records),
            'duplicate_count': len(duplicates)
        }
    
    def _fuzzy_match(self, records: List[Dict], 
                     similarity_threshold: float = 0.8,
                     compare_fields: List[str] = None) -> Dict:
        """Find fuzzy duplicate records using string similarity"""
        
        def calculate_similarity(record1, record2, fields):
            if not fields:
                fields = record1.keys()
            
            similarities = []
            for field in fields:
                if field in record1 and field in record2:
                    val1 = str(record1[field]).lower()
                    val2 = str(record2[field]).lower()
                    sim = SequenceMatcher(None, val1, val2).ratio()
                    similarities.append(sim)
            
            return sum(similarities) / len(similarities) if similarities else 0
        
        duplicates = []
        processed = set()
        
        for i in range(len(records)):
            if i in processed:
                continue
                
            for j in range(i + 1, len(records)):
                if j in processed:
                    continue
                
                similarity = calculate_similarity(
                    records[i], records[j], compare_fields
                )
                
                if similarity >= similarity_threshold:
                    duplicates.append({
                        'original_index': i,
                        'duplicate_index': j,
                        'similarity_score': similarity,
                        'record': records[j],
                        'match_type': 'fuzzy'
                    })
                    processed.add(j)
        
        unique_records = [
            record for i, record in enumerate(records) 
            if i not in processed
        ]
        
        return {
            'unique_records': unique_records,
            'duplicates': duplicates,
            'total_records': len(records),
            'unique_count': len(unique_records),
            'duplicate_count': len(duplicates)
        }
    
    def _semantic_match(self, records: List[Dict], 
                       business_rules: Dict[str, Any]) -> Dict:
        """Find semantic duplicates based on business rules"""
        
        def normalize_phone(phone):
            """Normalize phone number format"""
            if not phone:
                return ""
            # Remove all non-digits
            digits = re.sub(r'\D', '', str(phone))
            # Handle different formats
            if len(digits) == 10:
                return f"({digits[:3]}) {digits[3:6]}-{digits[6:]}"
            elif len(digits) == 11 and digits[0] == '1':
                return f"({digits[1:4]}) {digits[4:7]}-{digits[7:]}"
            return phone
        
        def normalize_email(email):
            """Normalize email address"""
            if not email:
                return ""
            return str(email).lower().strip()
        
        # Apply normalization rules
        normalized_records = []
        for record in records:
            normalized = record.copy()
            
            if 'phone' in normalized:
                normalized['phone_normalized'] = normalize_phone(normalized['phone'])
            
            if 'email' in normalized:
                normalized['email_normalized'] = normalize_email(normalized['email'])
            
            normalized_records.append(normalized)
        
        # Find duplicates based on normalized fields
        return self._exact_match(
            normalized_records, 
            key_fields=['email_normalized', 'phone_normalized']
        )
    
    def deduplicate(self, records: List[Dict], 
                   strategy: str = 'exact',
                   **kwargs) -> Dict:
        """Main deduplication method"""
        
        if strategy not in self.strategies:
            raise ValueError(f"Unknown strategy: {strategy}")
        
        return self.strategies[strategy](records, **kwargs)

# Example usage and testing
def test_deduplicator():
    # Sample customer data with duplicates
    customers = [
        {"id": 1, "name": "John Doe", "email": "john@email.com", "phone": "555-1234"},
        {"id": 2, "name": "Jane Smith", "email": "jane@email.com", "phone": "555-5678"},
        {"id": 3, "name": "John Doe", "email": "john@email.com", "phone": "555-1234"},  # Exact duplicate
        {"id": 4, "name": "Jon Doe", "email": "john@email.com", "phone": "(555) 123-4"},  # Fuzzy duplicate
        {"id": 5, "name": "Bob Wilson", "email": "bob@email.com", "phone": "555-9999"},
    ]
    
    deduplicator = DataDeduplicator()
    
    # Test exact matching
    exact_result = deduplicator.deduplicate(customers, strategy='exact')
    print("Exact matching results:")
    print(f"Unique records: {exact_result['unique_count']}")
    print(f"Duplicates found: {exact_result['duplicate_count']}")
    
    # Test fuzzy matching
    fuzzy_result = deduplicator.deduplicate(
        customers, 
        strategy='fuzzy',
        similarity_threshold=0.7,
        compare_fields=['name', 'email']
    )
    print("\nFuzzy matching results:")
    print(f"Unique records: {fuzzy_result['unique_count']}")
    print(f"Duplicates found: {fuzzy_result['duplicate_count']}")

# test_deduplicator()
```

### 2. ETL Pipeline Development

#### **Problem 3: Robust ETL Pipeline**
```python
"""
Build a production-ready ETL pipeline that:
1. Extracts data from multiple sources (CSV, JSON, API)
2. Transforms data with validation and error handling
3. Loads data into target database with upsert capability
4. Includes monitoring, logging, and retry mechanisms
"""

import logging
import time
import json
import requests
import pandas as pd
from datetime import datetime
from typing import Dict, List, Any, Optional
from dataclasses import dataclass
from enum import Enum
import sqlite3
from contextlib import contextmanager

class SourceType(Enum):
    CSV = "csv"
    JSON = "json"
    API = "api"
    DATABASE = "database"

@dataclass
class DataSource:
    name: str
    source_type: SourceType
    location: str
    config: Dict[str, Any] = None

@dataclass
class TransformRule:
    column: str
    operation: str
    parameters: Dict[str, Any] = None

class ETLPipeline:
    def __init__(self, config: Dict[str, Any]):
        self.config = config
        self.logger = self._setup_logging()
        self.metrics = {
            'records_extracted': 0,
            'records_transformed': 0,
            'records_loaded': 0,
            'errors': 0,
            'start_time': None,
            'end_time': None
        }
    
    def _setup_logging(self):
        """Setup logging configuration"""
        logging.basicConfig(
            level=logging.INFO,
            format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
            handlers=[
                logging.FileHandler('etl_pipeline.log'),
                logging.StreamHandler()
            ]
        )
        return logging.getLogger(__name__)
    
    def extract(self, sources: List[DataSource]) -> pd.DataFrame:
        """Extract data from multiple sources"""
        self.logger.info("Starting data extraction")
        all_data = []
        
        for source in sources:
            try:
                self.logger.info(f"Extracting from {source.name} ({source.source_type.value})")
                
                if source.source_type == SourceType.CSV:
                    data = self._extract_csv(source)
                elif source.source_type == SourceType.JSON:
                    data = self._extract_json(source)
                elif source.source_type == SourceType.API:
                    data = self._extract_api(source)
                elif source.source_type == SourceType.DATABASE:
                    data = self._extract_database(source)
                else:
                    raise ValueError(f"Unsupported source type: {source.source_type}")
                
                # Add source metadata
                data['_source'] = source.name
                data['_extracted_at'] = datetime.now()
                
                all_data.append(data)
                self.metrics['records_extracted'] += len(data)
                
            except Exception as e:
                self.logger.error(f"Failed to extract from {source.name}: {e}")
                self.metrics['errors'] += 1
                if not self.config.get('continue_on_error', False):
                    raise
        
        if all_data:
            combined_data = pd.concat(all_data, ignore_index=True)
            self.logger.info(f"Extracted {len(combined_data)} total records")
            return combined_data
        else:
            return pd.DataFrame()
    
    def _extract_csv(self, source: DataSource) -> pd.DataFrame:
        """Extract data from CSV file"""
        config = source.config or {}
        return pd.read_csv(source.location, **config)
    
    def _extract_json(self, source: DataSource) -> pd.DataFrame:
        """Extract data from JSON file"""
        config = source.config or {}
        return pd.read_json(source.location, **config)
    
    def _extract_api(self, source: DataSource) -> pd.DataFrame:
        """Extract data from API endpoint"""
        config = source.config or {}
        headers = config.get('headers', {})
        params = config.get('params', {})
        timeout = config.get('timeout', 30)
        
        response = requests.get(source.location, headers=headers, params=params, timeout=timeout)
        response.raise_for_status()
        
        data = response.json()
        if isinstance(data, list):
            return pd.DataFrame(data)
        elif isinstance(data, dict) and 'data' in data:
            return pd.DataFrame(data['data'])
        else:
            return pd.DataFrame([data])
    
    def _extract_database(self, source: DataSource) -> pd.DataFrame:
        """Extract data from database"""
        config = source.config or {}
        connection_string = source.location
        query = config.get('query', f"SELECT * FROM {config.get('table', 'default_table')}")
        
        with sqlite3.connect(connection_string) as conn:
            return pd.read_sql_query(query, conn)
    
    def transform(self, data: pd.DataFrame, rules: List[TransformRule]) -> pd.DataFrame:
        """Transform data according to rules"""
        self.logger.info("Starting data transformation")
        
        if data.empty:
            self.logger.warning("No data to transform")
            return data
        
        transformed_data = data.copy()
        
        for rule in rules:
            try:
                self.logger.info(f"Applying {rule.operation} to {rule.column}")
                transformed_data = self._apply_transform_rule(transformed_data, rule)
            except Exception as e:
                self.logger.error(f"Failed to apply rule {rule.operation} to {rule.column}: {e}")
                self.metrics['errors'] += 1
                if not self.config.get('continue_on_error', False):
                    raise
        
        # Data validation
        validated_data = self._validate_data(transformed_data)
        self.metrics['records_transformed'] = len(validated_data)
        
        self.logger.info(f"Transformed {len(validated_data)} records")
        return validated_data
    
    def _apply_transform_rule(self, data: pd.DataFrame, rule: TransformRule) -> pd.DataFrame:
        """Apply a single transformation rule"""
        params = rule.parameters or {}
        
        if rule.operation == 'remove_duplicates':
            subset = params.get('subset', [rule.column])
            return data.drop_duplicates(subset=subset)
        
        elif rule.operation == 'fill_missing':
            fill_value = params.get('value', 0)
            data[rule.column] = data[rule.column].fillna(fill_value)
        
        elif rule.operation == 'convert_type':
            target_type = params.get('type', 'str')
            data[rule.column] = data[rule.column].astype(target_type)
        
        elif rule.operation == 'normalize_text':
            data[rule.column] = data[rule.column].str.lower().str.strip()
        
        elif rule.operation == 'filter_rows':
            condition = params.get('condition')
            if condition:
                # Simple condition parsing (extend for production use)
                if 'greater_than' in condition:
                    threshold = condition['greater_than']
                    data = data[data[rule.column] > threshold]
        
        elif rule.operation == 'create_derived_column':
            expression = params.get('expression')
            new_column = params.get('new_column', f"{rule.column}_derived")
            # Simple expression evaluation (extend for production use)
            data[new_column] = data.eval(expression)
        
        return data
    
    def _validate_data(self, data: pd.DataFrame) -> pd.DataFrame:
        """Validate transformed data"""
        validation_rules = self.config.get('validation_rules', {})
        
        # Check for required columns
        required_columns = validation_rules.get('required_columns', [])
        missing_columns = set(required_columns) - set(data.columns)
        if missing_columns:
            raise ValueError(f"Missing required columns: {missing_columns}")
        
        # Check data types
        expected_types = validation_rules.get('expected_types', {})
        for column, expected_type in expected_types.items():
            if column in data.columns:
                if not data[column].dtype == expected_type:
                    self.logger.warning(f"Column {column} has type {data[column].dtype}, expected {expected_type}")
        
        # Remove rows with critical missing values
        critical_columns = validation_rules.get('critical_columns', [])
        for column in critical_columns:
            if column in data.columns:
                initial_count = len(data)
                data = data.dropna(subset=[column])
                dropped_count = initial_count - len(data)
                if dropped_count > 0:
                    self.logger.warning(f"Dropped {dropped_count} rows due to missing {column}")
        
        return data
    
    def load(self, data: pd.DataFrame, target_config: Dict[str, Any]) -> bool:
        """Load data to target destination"""
        self.logger.info("Starting data load")
        
        if data.empty:
            self.logger.warning("No data to load")
            return True
        
        try:
            target_type = target_config.get('type', 'database')
            
            if target_type == 'database':
                return self._load_to_database(data, target_config)
            elif target_type == 'csv':
                return self._load_to_csv(data, target_config)
            elif target_type == 'json':
                return self._load_to_json(data, target_config)
            else:
                raise ValueError(f"Unsupported target type: {target_type}")
        
        except Exception as e:
            self.logger.error(f"Failed to load data: {e}")
            self.metrics['errors'] += 1
            raise
    
    def _load_to_database(self, data: pd.DataFrame, config: Dict[str, Any]) -> bool:
        """Load data to database with upsert capability"""
        connection_string = config['connection_string']
        table_name = config['table_name']
        upsert_keys = config.get('upsert_keys', [])
        
        with sqlite3.connect(connection_string) as conn:
            if upsert_keys:
                # Implement upsert logic
                self._upsert_to_database(data, conn, table_name, upsert_keys)
            else:
                # Simple append
                data.to_sql(table_name, conn, if_exists='append', index=False)
        
        self.metrics['records_loaded'] = len(data)
        self.logger.info(f"Loaded {len(data)} records to {table_name}")
        return True
    
    def _upsert_to_database(self, data: pd.DataFrame, conn, table_name: str, upsert_keys: List[str]):
        """Perform upsert operation"""
        # This is a simplified upsert - production would use database-specific syntax
        for _, row in data.iterrows():
            # Check if record exists
            key_conditions = ' AND '.join([f"{key} = ?" for key in upsert_keys])
            key_values = [row[key] for key in upsert_keys]
            
            cursor = conn.execute(f"SELECT COUNT(*) FROM {table_name} WHERE {key_conditions}", key_values)
            exists = cursor.fetchone()[0] > 0
            
            if exists:
                # Update existing record
                set_clause = ', '.join([f"{col} = ?" for col in data.columns if col not in upsert_keys])
                update_values = [row[col] for col in data.columns if col not in upsert_keys] + key_values
                conn.execute(f"UPDATE {table_name} SET {set_clause} WHERE {key_conditions}", update_values)
            else:
                # Insert new record
                columns = ', '.join(data.columns)
                placeholders = ', '.join(['?' for _ in data.columns])
                values = [row[col] for col in data.columns]
                conn.execute(f"INSERT INTO {table_name} ({columns}) VALUES ({placeholders})", values)
    
    def _load_to_csv(self, data: pd.DataFrame, config: Dict[str, Any]) -> bool:
        """Load data to CSV file"""
        file_path = config['file_path']
        data.to_csv(file_path, index=False, **config.get('csv_options', {}))
        self.metrics['records_loaded'] = len(data)
        return True
    
    def _load_to_json(self, data: pd.DataFrame, config: Dict[str, Any]) -> bool:
        """Load data to JSON file"""
        file_path = config['file_path']
        data.to_json(file_path, orient='records', **config.get('json_options', {}))
        self.metrics['records_loaded'] = len(data)
        return True
    
    def run(self, sources: List[DataSource], transform_rules: List[TransformRule], target_config: Dict[str, Any]) -> Dict[str, Any]:
        """Run the complete ETL pipeline"""
        self.metrics['start_time'] = datetime.now()
        self.logger.info("Starting ETL pipeline")
        
        try:
            # Extract
            data = self.extract(sources)
            
            # Transform
            transformed_data = self.transform(data, transform_rules)
            
            # Load
            success = self.load(transformed_data, target_config)
            
            self.metrics['end_time'] = datetime.now()
            duration = self.metrics['end_time'] - self.metrics['start_time']
            
            self.logger.info(f"ETL pipeline completed successfully in {duration}")
            self.logger.info(f"Metrics: {self.metrics}")
            
            return {
                'success': success,
                'metrics': self.metrics,
                'duration': duration.total_seconds()
            }
        
        except Exception as e:
            self.metrics['end_time'] = datetime.now()
            self.logger.error(f"ETL pipeline failed: {e}")
            return {
                'success': False,
                'error': str(e),
                'metrics': self.metrics
            }

# Example usage
def run_etl_example():
    # Configuration
    config = {
        'continue_on_error': True,
        'validation_rules': {
            'required_columns': ['id', 'name'],
            'critical_columns': ['id'],
            'expected_types': {'id': 'int64', 'name': 'object'}
        }
    }
    
    # Data sources
    sources = [
        DataSource(
            name="users_csv",
            source_type=SourceType.CSV,
            location="users.csv",
            config={'dtype': {'id': 'int64'}}
        )
    ]
    
    # Transform rules
    transform_rules = [
        TransformRule(column='name', operation='normalize_text'),
        TransformRule(column='id', operation='remove_duplicates'),
        TransformRule(column='age', operation='fill_missing', parameters={'value': 0})
    ]
    
    # Target configuration
    target_config = {
        'type': 'database',
        'connection_string': 'data.db',
        'table_name': 'processed_users',
        'upsert_keys': ['id']
    }
    
    # Run pipeline
    pipeline = ETLPipeline(config)
    result = pipeline.run(sources, transform_rules, target_config)
    
    print(f"Pipeline result: {result}")

# run_etl_example()
```

### 3. OOP Design Problems

#### **Problem 4: Data Processing Framework**
```python
"""
Design an object-oriented framework for data processing that supports:
1. Different data sources (files, databases, APIs)
2. Pluggable processors (filters, transformers, aggregators)
3. Configurable output formats
4. Error handling and monitoring
"""

from abc import ABC, abstractmethod
from typing import Any, Dict, List, Iterator, Optional
import pandas as pd
from datetime import datetime
import json

# Abstract base classes
class DataSource(ABC):
    """Abstract base class for all data sources"""
    
    @abstractmethod
    def connect(self) -> bool:
        """Establish connection to data source"""
        pass
    
    @abstractmethod
    def read(self, **kwargs) -> Iterator[pd.DataFrame]:
        """Read data from source, yields chunks"""
        pass
    
    @abstractmethod
    def disconnect(self) -> bool:
        """Close connection to data source"""
        pass

class DataProcessor(ABC):
    """Abstract base class for data processors"""
    
    @abstractmethod
    def process(self, data: pd.DataFrame) -> pd.DataFrame:
        """Process data and return transformed data"""
        pass
    
    @abstractmethod
    def get_config(self) -> Dict[str, Any]:
        """Get processor configuration"""
        pass

class DataSink(ABC):
    """Abstract base class for data sinks"""
    
    @abstractmethod
    def write(self, data: pd.DataFrame) -> bool:
        """Write data to sink"""
        pass

# Concrete implementations
class CSVDataSource(DataSource):
    """CSV file data source"""
    
    def __init__(self, file_path: str, chunk_size: int = 10000, **read_options):
        self.file_path = file_path
        self.chunk_size = chunk_size
        self.read_options = read_options
        self.connected = False
    
    def connect(self) -> bool:
        try:
            # Test if file exists and is readable
            with open(self.file_path, 'r') as f:
                pass
            self.connected = True
            return True
        except Exception:
            return False
    
    def read(self, **kwargs) -> Iterator[pd.DataFrame]:
        if not self.connected:
            raise ConnectionError("Data source not connected")
        
        for chunk in pd.read_csv(self.file_path, chunksize=self.chunk_size, **self.read_options):
            yield chunk
    
    def disconnect(self) -> bool:
        self.connected = False
        return True

class DatabaseDataSource(DataSource):
    """Database data source"""
    
    def __init__(self, connection_string: str, query: str, chunk_size: int = 10000):
        self.connection_string = connection_string
        self.query = query
        self.chunk_size = chunk_size
        self.connection = None
    
    def connect(self) -> bool:
        try:
            import sqlite3
            self.connection = sqlite3.connect(self.connection_string)
            return True
        except Exception:
            return False
    
    def read(self, **kwargs) -> Iterator[pd.DataFrame]:
        if not self.connection:
            raise ConnectionError("Database not connected")
        
        # For large results, implement pagination
        offset = 0
        while True:
            paginated_query = f"{self.query} LIMIT {self.chunk_size} OFFSET {offset}"
            chunk = pd.read_sql_query(paginated_query, self.connection)
            
            if chunk.empty:
                break
            
            yield chunk
            offset += self.chunk_size
    
    def disconnect(self) -> bool:
        if self.connection:
            self.connection.close()
            self.connection = None
        return True

# Data processors
class FilterProcessor(DataProcessor):
    """Filter data based on conditions"""
    
    def __init__(self, conditions: Dict[str, Any]):
        self.conditions = conditions
    
    def process(self, data: pd.DataFrame) -> pd.DataFrame:
        filtered_data = data.copy()
        
        for column, condition in self.conditions.items():
            if column not in filtered_data.columns:
                continue
            
            if isinstance(condition, dict):
                if 'min' in condition:
                    filtered_data = filtered_data[filtered_data[column] >= condition['min']]
                if 'max' in condition:
                    filtered_data = filtered_data[filtered_data[column] <= condition['max']]
                if 'values' in condition:
                    filtered_data = filtered_data[filtered_data[column].isin(condition['values'])]
            else:
                # Simple equality check
                filtered_data = filtered_data[filtered_data[column] == condition]
        
        return filtered_data
    
    def get_config(self) -> Dict[str, Any]:
        return {'type': 'filter', 'conditions': self.conditions}

class AggregationProcessor(DataProcessor):
    """Aggregate data by specified groups"""
    
    def __init__(self, group_by: List[str], aggregations: Dict[str, str]):
        self.group_by = group_by
        self.aggregations = aggregations
    
    def process(self, data: pd.DataFrame) -> pd.DataFrame:
        if not all(col in data.columns for col in self.group_by):
            raise ValueError(f"Grouping columns not found in data: {self.group_by}")
        
        return data.groupby(self.group_by).agg(self.aggregations).reset_index()
    
    def get_config(self) -> Dict[str, Any]:
        return {
            'type': 'aggregation',
            'group_by': self.group_by,
            'aggregations': self.aggregations
        }

class TransformationProcessor(DataProcessor):
    """Apply transformations to columns"""
    
    def __init__(self, transformations: Dict[str, Dict[str, Any]]):
        self.transformations = transformations
    
    def process(self, data: pd.DataFrame) -> pd.DataFrame:
        transformed_data = data.copy()
        
        for column, transform_config in self.transformations.items():
            if column not in transformed_data.columns:
                continue
            
            operation = transform_config.get('operation')
            
            if operation == 'multiply':
                factor = transform_config.get('factor', 1)
                transformed_data[column] = transformed_data[column] * factor
            
            elif operation == 'normalize':
                mean_val = transformed_data[column].mean()
                std_val = transformed_data[column].std()
                transformed_data[column] = (transformed_data[column] - mean_val) / std_val
            
            elif operation == 'categorize':
                bins = transform_config.get('bins', [])
                labels = transform_config.get('labels', [])
                transformed_data[column] = pd.cut(transformed_data[column], bins=bins, labels=labels)
            
            elif operation == 'rename':
                new_name = transform_config.get('new_name')
                if new_name:
                    transformed_data = transformed_data.rename(columns={column: new_name})
        
        return transformed_data
    
    def get_config(self) -> Dict[str, Any]:
        return {'type': 'transformation', 'transformations': self.transformations}

# Data sinks
class CSVDataSink(DataSink):
    """CSV file data sink"""
    
    def __init__(self, file_path: str, mode: str = 'w', **write_options):
        self.file_path = file_path
        self.mode = mode
        self.write_options = write_options
        self.header_written = False
    
    def write(self, data: pd.DataFrame) -> bool:
        try:
            # Handle append mode with header
            if self.mode == 'a' and not self.header_written:
                data.to_csv(self.file_path, mode='w', index=False, **self.write_options)
                self.header_written = True
            elif self.mode == 'a' and self.header_written:
                data.to_csv(self.file_path, mode='a', index=False, header=False, **self.write_options)
            else:
                data.to_csv(self.file_path, mode=self.mode, index=False, **self.write_options)
            
            return True
        except Exception:
            return False

class DatabaseDataSink(DataSink):
    """Database data sink"""
    
    def __init__(self, connection_string: str, table_name: str, if_exists: str = 'append'):
        self.connection_string = connection_string
        self.table_name = table_name
        self.if_exists = if_exists
    
    def write(self, data: pd.DataFrame) -> bool:
        try:
            import sqlite3
            with sqlite3.connect(self.connection_string) as conn:
                data.to_sql(self.table_name, conn, if_exists=self.if_exists, index=False)
            return True
        except Exception:
            return False

# Main processing framework
class DataProcessingPipeline:
    """Main data processing pipeline orchestrator"""
    
    def __init__(self, name: str):
        self.name = name
        self.sources: List[DataSource] = []
        self.processors: List[DataProcessor] = []
        self.sinks: List[DataSink] = []
        self.metrics = {
            'records_processed': 0,
            'chunks_processed': 0,
            'errors': 0,
            'start_time': None,
            'end_time': None
        }
    
    def add_source(self, source: DataSource) -> 'DataProcessingPipeline':
        """Add a data source to the pipeline"""
        self.sources.append(source)
        return self
    
    def add_processor(self, processor: DataProcessor) -> 'DataProcessingPipeline':
        """Add a data processor to the pipeline"""
        self.processors.append(processor)
        return self
    
    def add_sink(self, sink: DataSink) -> 'DataProcessingPipeline':
        """Add a data sink to the pipeline"""
        self.sinks.append(sink)
        return self
    
    def execute(self) -> Dict[str, Any]:
        """Execute the data processing pipeline"""
        self.metrics['start_time'] = datetime.now()
        
        try:
            # Connect to all sources
            for source in self.sources:
                if not source.connect():
                    raise ConnectionError(f"Failed to connect to source: {source}")
            
            # Process data from each source
            for source in self.sources:
                for chunk in source.read():
                    # Apply all processors
                    processed_chunk = chunk
                    for processor in self.processors:
                        processed_chunk = processor.process(processed_chunk)
                    
                    # Write to all sinks
                    for sink in self.sinks:
                        if not sink.write(processed_chunk):
                            raise Exception(f"Failed to write to sink: {sink}")
                    
                    self.metrics['records_processed'] += len(processed_chunk)
                    self.metrics['chunks_processed'] += 1
            
            # Disconnect from all sources
            for source in self.sources:
                source.disconnect()
            
            self.metrics['end_time'] = datetime.now()
            duration = self.metrics['end_time'] - self.metrics['start_time']
            
            return {
                'success': True,
                'metrics': self.metrics,
                'duration': duration.total_seconds(),
                'pipeline_config': self._get_pipeline_config()
            }
        
        except Exception as e:
            self.metrics['errors'] += 1
            self.metrics['end_time'] = datetime.now()
            
            return {
                'success': False,
                'error': str(e),
                'metrics': self.metrics
            }
    
    def _get_pipeline_config(self) -> Dict[str, Any]:
        """Get pipeline configuration for debugging/monitoring"""
        return {
            'name': self.name,
            'sources': len(self.sources),
            'processors': [proc.get_config() for proc in self.processors],
            'sinks': len(self.sinks)
        }

# Example usage
def example_pipeline():
    # Create pipeline
    pipeline = DataProcessingPipeline("Sales Analysis Pipeline")
    
    # Add data source
    csv_source = CSVDataSource("sales_data.csv", chunk_size=5000)
    pipeline.add_source(csv_source)
    
    # Add processors
    filter_proc = FilterProcessor({
        'amount': {'min': 100},
        'status': {'values': ['completed', 'shipped']}
    })
    pipeline.add_processor(filter_proc)
    
    agg_proc = AggregationProcessor(
        group_by=['product_category', 'region'],
        aggregations={'amount': 'sum', 'quantity': 'count'}
    )
    pipeline.add_processor(agg_proc)
    
    # Add data sink
    csv_sink = CSVDataSink("processed_sales.csv")
    pipeline.add_sink(csv_sink)
    
    db_sink = DatabaseDataSink("results.db", "sales_summary")
    pipeline.add_sink(db_sink)
    
    # Execute pipeline
    result = pipeline.execute()
    print(f"Pipeline execution result: {result}")

# example_pipeline()
```

### 4. Algorithm & Performance Problems

#### **Problem 5: Streaming Data Window Aggregation**
```python
"""
Implement a system that maintains sliding window aggregations over a stream of data.
Requirements:
1. Support multiple window sizes (e.g., 1 minute, 5 minutes, 1 hour)
2. Efficient memory usage (don't store all historical data)
3. Real-time aggregation updates
4. Handle out-of-order events
"""

import time
from datetime import datetime, timedelta
from typing import Dict, List, Any, Optional, Tuple
from collections import deque, defaultdict
import heapq
import threading
from dataclasses import dataclass

@dataclass
class Event:
    timestamp: datetime
    value: float
    metadata: Dict[str, Any] = None

class SlidingWindowAggregator:
    """Efficient sliding window aggregator for streaming data"""
    
    def __init__(self, window_seconds: int, aggregation_functions: List[str] = None):
        self.window_seconds = window_seconds
        self.window_duration = timedelta(seconds=window_seconds)
        self.aggregation_functions = aggregation_functions or ['sum', 'count', 'avg', 'min', 'max']
        
        # Store events in a deque for efficient removal
        self.events = deque()
        
        # Current aggregation state
        self.current_aggregations = {
            'sum': 0.0,
            'count': 0,
            'min': float('inf'),
            'max': float('-inf')
        }
        
        # For late arrival handling
        self.late_events_buffer = []
        self.max_lateness = timedelta(seconds=60)  # Allow 1 minute lateness
        
        # Thread safety
        self.lock = threading.RLock()
    
    def add_event(self, event: Event) -> Dict[str, float]:
        """Add new event and return updated aggregations"""
        with self.lock:
            current_time = datetime.now()
            
            # Check if event is too late
            if current_time - event.timestamp > self.max_lateness:
                return self._get_current_aggregations()
            
            # Check if event is out of order
            if self.events and event.timestamp < self.events[-1].timestamp:
                return self._handle_out_of_order_event(event)
            
            # Add event to window
            self.events.append(event)
            self._update_aggregations_add(event)
            
            # Remove old events outside window
            window_start = current_time - self.window_duration
            self._remove_old_events(window_start)
            
            return self._get_current_aggregations()
    
    def _handle_out_of_order_event(self, event: Event) -> Dict[str, float]:
        """Handle out-of-order events by rebuilding aggregations"""
        # Add to late events buffer
        self.late_events_buffer.append(event)
        
        # Rebuild if buffer gets too large
        if len(self.late_events_buffer) > 100:
            self._rebuild_window()
        
        return self._get_current_aggregations()
    
    def _rebuild_window(self):
        """Rebuild window with late events included"""
        current_time = datetime.now()
        window_start = current_time - self.window_duration
        
        # Combine all events
        all_events = list(self.events) + self.late_events_buffer
        
        # Filter events in window and sort by timestamp
        valid_events = [
            e for e in all_events 
            if window_start <= e.timestamp <= current_time
        ]
        valid_events.sort(key=lambda x: x.timestamp)
        
        # Reset state
        self.events = deque(valid_events)
        self.late_events_buffer = []
        self._recalculate_aggregations()
    
    def _update_aggregations_add(self, event: Event):
        """Update aggregations when adding an event"""
        self.current_aggregations['sum'] += event.value
        self.current_aggregations['count'] += 1
        self.current_aggregations['min'] = min(self.current_aggregations['min'], event.value)
        self.current_aggregations['max'] = max(self.current_aggregations['max'], event.value)
    
    def _update_aggregations_remove(self, event: Event):
        """Update aggregations when removing an event"""
        self.current_aggregations['sum'] -= event.value
        self.current_aggregations['count'] -= 1
        
        # For min/max, we need to recalculate if we removed the min/max value
        if (event.value == self.current_aggregations['min'] or 
            event.value == self.current_aggregations['max']):
            self._recalculate_min_max()
    
    def _recalculate_min_max(self):
        """Recalculate min/max from current events"""
        if not self.events:
            self.current_aggregations['min'] = float('inf')
            self.current_aggregations['max'] = float('-inf')
        else:
            values = [event.value for event in self.events]
            self.current_aggregations['min'] = min(values)
            self.current_aggregations['max'] = max(values)
    
    def _recalculate_aggregations(self):
        """Recalculate all aggregations from scratch"""
        if not self.events:
            self.current_aggregations = {
                'sum': 0.0,
                'count': 0,
                'min': float('inf'),
                'max': float('-inf')
            }
        else:
            values = [event.value for event in self.events]
            self.current_aggregations = {
                'sum': sum(values),
                'count': len(values),
                'min': min(values),
                'max': max(values)
            }
    
    def _remove_old_events(self, window_start: datetime):
        """Remove events older than window start"""
        while self.events and self.events[0].timestamp < window_start:
            old_event = self.events.popleft()
            self._update_aggregations_remove(old_event)
    
    def _get_current_aggregations(self) -> Dict[str, float]:
        """Get current aggregation values"""
        aggs = self.current_aggregations.copy()
        
        # Calculate average
        if aggs['count'] > 0:
            aggs['avg'] = aggs['sum'] / aggs['count']
        else:
            aggs['avg'] = 0.0
            aggs['min'] = 0.0
            aggs['max'] = 0.0
        
        return {k: v for k, v in aggs.items() if k in self.aggregation_functions}

class MultiWindowAggregator:
    """Manages multiple sliding window aggregators with different window sizes"""
    
    def __init__(self, window_configs: List[Dict[str, Any]]):
        self.aggregators = {}
        
        for config in window_configs:
            window_name = config['name']
            window_seconds = config['window_seconds']
            agg_functions = config.get('aggregation_functions', ['sum', 'count', 'avg'])
            
            self.aggregators[window_name] = SlidingWindowAggregator(
                window_seconds, agg_functions
            )
    
    def add_event(self, event: Event) -> Dict[str, Dict[str, float]]:
        """Add event to all windows and return all aggregations"""
        results = {}
        
        for window_name, aggregator in self.aggregators.items():
            results[window_name] = aggregator.add_event(event)
        
        return results
    
    def get_all_aggregations(self) -> Dict[str, Dict[str, float]]:
        """Get current aggregations for all windows"""
        results = {}
        
        for window_name, aggregator in self.aggregators.items():
            results[window_name] = aggregator._get_current_aggregations()
        
        return results

# Example usage and testing
def test_sliding_window_aggregator():
    """Test the sliding window aggregator"""
    
    # Create aggregator with 10-second window
    aggregator = SlidingWindowAggregator(
        window_seconds=10,
        aggregation_functions=['sum', 'count', 'avg', 'min', 'max']
    )
    
    # Generate test events
    base_time = datetime.now()
    test_events = [
        Event(base_time, 10.0),
        Event(base_time + timedelta(seconds=2), 20.0),
        Event(base_time + timedelta(seconds=4), 30.0),
        Event(base_time + timedelta(seconds=6), 15.0),
        Event(base_time + timedelta(seconds=8), 25.0),
        Event(base_time + timedelta(seconds=12), 35.0),  # This should cause old events to be removed
    ]
    
    print("Testing sliding window aggregator:")
    for i, event in enumerate(test_events):
        aggs = aggregator.add_event(event)
        print(f"After event {i+1}: {aggs}")
    
    # Test multi-window aggregator
    window_configs = [
        {'name': '1min', 'window_seconds': 60, 'aggregation_functions': ['sum', 'count', 'avg']},
        {'name': '5min', 'window_seconds': 300, 'aggregation_functions': ['sum', 'count', 'avg']},
        {'name': '1hour', 'window_seconds': 3600, 'aggregation_functions': ['sum', 'count', 'avg']}
    ]
    
    multi_aggregator = MultiWindowAggregator(window_configs)
    
    print("\nTesting multi-window aggregator:")
    for i, event in enumerate(test_events[:3]):  # Test with first 3 events
        results = multi_aggregator.add_event(event)
        print(f"After event {i+1}:")
        for window_name, aggs in results.items():
            print(f"  {window_name}: {aggs}")

# test_sliding_window_aggregator()
```

## 📝 Practical Scenarios

### **Scenario 1: Real-time Data Quality Monitoring**
```python
"""
Build a system that monitors data quality in real-time for streaming data.
Detect anomalies, missing values, schema changes, and data drift.
"""

# Implementation details would go here...
```

### **Scenario 2: Memory-Efficient Large File Processing**
```python
"""
Process a 50GB CSV file on a machine with 8GB RAM.
Requirements: data cleaning, aggregation, and output to multiple formats.
"""

# Implementation details would go here...
```

### **Scenario 3: Distributed Data Pipeline Coordination**
```python
"""
Design a system to coordinate multiple ETL jobs running in parallel,
handling dependencies, failures, and resource constraints.
"""

# Implementation details would go here...
```

## 🎯 Interview Tips for Coding Problems

### **Approach Strategy**
1. **Clarify Requirements**: Ask about data size, performance requirements, error handling
2. **Start Simple**: Begin with basic solution, then optimize
3. **Consider Edge Cases**: Empty data, null values, network failures
4. **Think About Scale**: How would this work with TB of data?
5. **Code Quality**: Use proper naming, add comments, handle exceptions

### **Common Patterns**
- **Generator Pattern**: For memory-efficient processing
- **Strategy Pattern**: For pluggable algorithms
- **Factory Pattern**: For creating different data sources/sinks
- **Observer Pattern**: For monitoring and alerting
- **Template Method**: For ETL pipeline structure

### **Performance Considerations**
- Use vectorized operations over loops
- Consider memory usage vs. processing time trade-offs
- Implement proper indexing for database operations
- Use appropriate data structures (sets for lookups, deques for queues)
- Profile code to identify bottlenecks

---

**Next**: Move to `Summary_Notes.md` for quick reference flashcards and key concepts.
