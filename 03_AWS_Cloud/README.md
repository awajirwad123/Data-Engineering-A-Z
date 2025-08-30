# Week 5-6: AWS & Cloud Services (Days 29-42)

## 🎯 Learning Objectives
- Master core AWS services for data engineering
- Understand cloud architecture patterns
- Learn data pipeline design on AWS
- Practice cost optimization and security
- Handle real-world cloud scenarios

## 📅 Daily Schedule

### **Day 29-30: AWS Fundamentals**
**Time**: 2 hours/day
- IAM (users, roles, policies)
- VPC basics, Security Groups
- AWS pricing and billing

### **Day 31-33: Storage Services**
**Time**: 2 hours/day (4 hours on weekend)
- **S3**: Buckets, storage classes, lifecycle policies
- **EBS**: Volume types, snapshots
- **EFS**: Network file systems

### **Day 34-36: Compute Services**
**Time**: 2 hours/day
- **EC2**: Instance types, auto-scaling
- **EKS**: Kubernetes on AWS
- **Lambda**: Serverless computing

### **Day 37-39: Data Engineering Services**
**Time**: 2 hours/day
- **Glue**: ETL service, crawlers, data catalog
- **EMR**: Big data processing
- **Kinesis**: Streaming data

### **Day 40-41: Integration & Monitoring**
**Time**: 2 hours/day
- **CloudWatch**: Monitoring and logging
- **SNS/SQS**: Messaging services
- **Step Functions**: Workflow orchestration

### **Day 42: Practice & Mock Interview**
**Time**: 4 hours
- AWS architecture design
- Cost optimization scenarios
- Mock interview preparation

## 📚 Study Materials

### **AWS Official Resources**
- AWS Well-Architected Framework
- AWS Data Engineering Learning Path
- AWS Whitepapers on Big Data
- AWS Solutions Architecture guides

### **Online Courses**
- A Cloud Guru AWS courses
- AWS Skill Builder
- Coursera AWS specializations
- Udemy AWS certified courses

### **Documentation & Guides**
- AWS service documentation
- AWS CLI reference
- AWS SDK documentation
- AWS best practices guides

## 💻 Practice Problems

### **Day 29-30: AWS Fundamentals** (6 problems)

#### Problem 1: IAM Policy Design
**Scenario**: Create IAM policy for data engineer role
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject"
            ],
            "Resource": "arn:aws:s3:::data-engineering-bucket/*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "glue:*",
                "emr:*",
                "lambda:InvokeFunction"
            ],
            "Resource": "*"
        }
    ]
}
```

#### Problem 2: VPC Architecture
**Question**: Design VPC for data pipeline with public/private subnets
```
VPC: 10.0.0.0/16
├── Public Subnet: 10.0.1.0/24 (NAT Gateway, Bastion Host)
├── Private Subnet 1: 10.0.2.0/24 (Application Layer)
├── Private Subnet 2: 10.0.3.0/24 (Database Layer)
└── Internet Gateway + Route Tables
```

### **Day 31-33: Storage Services** (9 problems)

#### Problem 3: S3 Lifecycle Management
**Scenario**: Design storage lifecycle for log data
```json
{
    "Rules": [
        {
            "Id": "LogDataLifecycle",
            "Status": "Enabled",
            "Transitions": [
                {
                    "Days": 30,
                    "StorageClass": "STANDARD_IA"
                },
                {
                    "Days": 90,
                    "StorageClass": "GLACIER"
                },
                {
                    "Days": 2555,
                    "StorageClass": "DEEP_ARCHIVE"
                }
            ],
            "Expiration": {
                "Days": 7300
            }
        }
    ]
}
```

#### Problem 4: S3 Partitioning Strategy
**Question**: Design partitioning for time-series data
```
s3://data-lake/
├── raw/
│   └── year=2024/
│       └── month=01/
│           └── day=15/
│               └── hour=14/
│                   └── data.parquet
├── processed/
│   └── year=2024/
│       └── month=01/
│           └── aggregated_daily.parquet
└── curated/
    └── dashboard_data/
        └── latest.parquet
```

### **Day 34-36: Compute Services** (9 problems)

#### Problem 5: Auto Scaling Configuration
**Scenario**: Configure auto-scaling for data processing workload
```json
{
    "AutoScalingGroupName": "data-processing-asg",
    "MinSize": 2,
    "MaxSize": 10,
    "DesiredCapacity": 3,
    "TargetGroupARNs": ["arn:aws:elasticloadbalancing:..."],
    "HealthCheckType": "ELB",
    "HealthCheckGracePeriod": 300,
    "DefaultCooldown": 300
}
```

#### Problem 6: Lambda Function for Data Processing
**Question**: Create Lambda function to process S3 uploads
```python
import json
import boto3
import pandas as pd
from io import StringIO

def lambda_handler(event, context):
    s3 = boto3.client('s3')
    
    # Get S3 event details
    bucket = event['Records'][0]['s3']['bucket']['name']
    key = event['Records'][0]['s3']['object']['key']
    
    try:
        # Read CSV from S3
        response = s3.get_object(Bucket=bucket, Key=key)
        df = pd.read_csv(response['Body'])
        
        # Process data
        df_processed = df.groupby('category').sum()
        
        # Write back to S3
        csv_buffer = StringIO()
        df_processed.to_csv(csv_buffer)
        
        output_key = key.replace('raw/', 'processed/')
        s3.put_object(
            Bucket=bucket,
            Key=output_key,
            Body=csv_buffer.getvalue()
        )
        
        return {
            'statusCode': 200,
            'body': json.dumps(f'Processed {key} successfully')
        }
        
    except Exception as e:
        print(f'Error processing {key}: {str(e)}')
        raise e
```

### **Day 37-39: Data Engineering Services** (9 problems)

#### Problem 7: AWS Glue ETL Job
**Scenario**: Create Glue job to transform data
```python
import sys
from awsglue.transforms import *
from awsglue.utils import getResolvedOptions
from pyspark.context import SparkContext
from awsglue.context import GlueContext
from awsglue.job import Job

args = getResolvedOptions(sys.argv, ['JOB_NAME'])
sc = SparkContext()
glueContext = GlueContext(sc)
spark = glueContext.spark_session
job = Job(glueContext)
job.init(args['JOB_NAME'], args)

# Read from Data Catalog
datasource = glueContext.create_dynamic_frame.from_catalog(
    database="data_lake_db",
    table_name="raw_sales_data"
)

# Transform data
transformed = datasource.apply_mapping([
    ("customer_id", "string", "customer_id", "string"),
    ("purchase_date", "string", "purchase_date", "timestamp"),
    ("amount", "double", "amount", "double"),
    ("product_category", "string", "category", "string")
])

# Aggregate by category and date
df = transformed.toDF()
aggregated = df.groupBy("category", "purchase_date").sum("amount")

# Write to S3
glueContext.write_dynamic_frame.from_options(
    frame=DynamicFrame.fromDF(aggregated, glueContext, "aggregated"),
    connection_type="s3",
    connection_options={
        "path": "s3://processed-data/aggregated_sales/"
    },
    format="parquet"
)

job.commit()
```

#### Problem 8: EMR Cluster Configuration
**Question**: Configure EMR cluster for Spark processing
```json
{
    "Name": "DataProcessingCluster",
    "ReleaseLabel": "emr-6.15.0",
    "Applications": [
        {"Name": "Spark"},
        {"Name": "Hadoop"},
        {"Name": "Zeppelin"}
    ],
    "Instances": {
        "InstanceGroups": [
            {
                "Name": "Master",
                "InstanceRole": "MASTER",
                "InstanceType": "m5.xlarge",
                "InstanceCount": 1
            },
            {
                "Name": "Core",
                "InstanceRole": "CORE",
                "InstanceType": "m5.xlarge",
                "InstanceCount": 2,
                "EbsConfiguration": {
                    "EbsBlockDeviceConfigs": [
                        {
                            "VolumeSpecification": {
                                "VolumeType": "gp2",
                                "SizeInGB": 100
                            },
                            "VolumesPerInstance": 1
                        }
                    ]
                }
            }
        ],
        "Ec2KeyName": "my-key-pair",
        "KeepJobFlowAliveWhenNoSteps": true
    },
    "ServiceRole": "EMR_DefaultRole",
    "JobFlowRole": "EMR_EC2_DefaultRole"
}
```

### **Day 40-41: Integration & Monitoring** (6 problems)

#### Problem 9: CloudWatch Dashboard
**Scenario**: Create monitoring dashboard for data pipeline
```json
{
    "widgets": [
        {
            "type": "metric",
            "properties": {
                "metrics": [
                    ["AWS/Lambda", "Duration", "FunctionName", "data-processor"],
                    ["AWS/Lambda", "Errors", "FunctionName", "data-processor"],
                    ["AWS/S3", "BucketSizeBytes", "BucketName", "data-lake", "StorageType", "StandardStorage"]
                ],
                "period": 300,
                "stat": "Average",
                "region": "us-east-1",
                "title": "Data Pipeline Metrics"
            }
        },
        {
            "type": "log",
            "properties": {
                "query": "SOURCE '/aws/lambda/data-processor'\n| fields @timestamp, @message\n| filter @message like /ERROR/\n| sort @timestamp desc\n| limit 100",
                "region": "us-east-1",
                "title": "Recent Errors"
            }
        }
    ]
}
```

#### Problem 10: Step Functions Workflow
**Question**: Design workflow for data processing pipeline
```json
{
    "Comment": "Data Processing Pipeline",
    "StartAt": "ValidateInput",
    "States": {
        "ValidateInput": {
            "Type": "Task",
            "Resource": "arn:aws:lambda:us-east-1:123456789012:function:validate-data",
            "Next": "ProcessData",
            "Catch": [
                {
                    "ErrorEquals": ["States.TaskFailed"],
                    "Next": "HandleError"
                }
            ]
        },
        "ProcessData": {
            "Type": "Task",
            "Resource": "arn:aws:states:::glue:startJobRun.sync",
            "Parameters": {
                "JobName": "data-transformation-job"
            },
            "Next": "NotifySuccess"
        },
        "NotifySuccess": {
            "Type": "Task",
            "Resource": "arn:aws:states:::sns:publish",
            "Parameters": {
                "TopicArn": "arn:aws:sns:us-east-1:123456789012:pipeline-notifications",
                "Message": "Data processing completed successfully"
            },
            "End": true
        },
        "HandleError": {
            "Type": "Task",
            "Resource": "arn:aws:states:::sns:publish",
            "Parameters": {
                "TopicArn": "arn:aws:sns:us-east-1:123456789012:pipeline-errors",
                "Message": "Data processing failed"
            },
            "End": true
        }
    }
}
```

## 🎤 Interview Questions

### **AWS Service Knowledge**
1. **S3 vs EBS vs EFS**: When would you use each storage service?
2. **Lambda vs EC2 vs ECS**: Compare compute options for different workloads
3. **RDS vs DynamoDB vs Redshift**: Choose appropriate database services
4. **Kinesis vs SQS vs SNS**: Design messaging architecture
5. **Glue vs EMR vs Batch**: Select data processing services

### **Architecture Design**
1. **Data Lake Architecture**: Design scalable data lake on AWS
2. **Real-time Analytics**: Build real-time data processing pipeline
3. **Batch Processing**: Design large-scale batch processing system
4. **Multi-Region Setup**: Create disaster recovery architecture
5. **Cost Optimization**: Optimize costs for data workloads

### **Security & Best Practices**
1. How do you secure data in transit and at rest?
2. Explain AWS IAM best practices for data engineers
3. How would you implement data encryption across services?
4. Design network security for data processing workloads
5. Implement data governance and compliance

### **Scenario-Based Questions**
1. **Migration**: "Migrate on-premises data warehouse to AWS"
2. **Scaling**: "Handle 10x increase in data volume"
3. **Real-time Requirements**: "Process streaming data with sub-second latency"
4. **Disaster Recovery**: "Design backup and recovery strategy"
5. **Cost Control**: "Reduce AWS bill by 40% without performance loss"

### **Troubleshooting**
1. Lambda function timing out during data processing
2. S3 access denied errors in Glue job
3. EMR cluster failing to start
4. High costs from unexpected data transfer
5. Slow performance in data pipeline

## ✅ Daily Checklist

### Day 29
- [ ] AWS fundamentals review (2 hours)
- [ ] Complete IAM practice
- [ ] Read: AWS Well-Architected Framework
- [ ] Practice: VPC design

### Day 30
- [ ] AWS basics continued (2 hours)
- [ ] Complete networking problems
- [ ] Read: Security best practices
- [ ] Practice: Cost optimization

### Day 31
- [ ] S3 deep dive (2 hours)
- [ ] Complete S3 problems
- [ ] Read: Storage classes and lifecycle
- [ ] Practice: Data lake design

### Day 32
- [ ] EBS and EFS (2 hours)
- [ ] Complete storage problems
- [ ] Read: Performance optimization
- [ ] Practice: Storage selection

### Day 33 (Weekend)
- [ ] Storage integration (4 hours)
- [ ] Complete complex scenarios
- [ ] Read: Backup strategies
- [ ] Practice: Architecture design

### Day 34
- [ ] EC2 fundamentals (2 hours)
- [ ] Complete compute problems
- [ ] Read: Instance types and sizing
- [ ] Practice: Auto-scaling

### Day 35
- [ ] EKS and containers (2 hours)
- [ ] Complete container problems
- [ ] Read: Kubernetes on AWS
- [ ] Practice: Container orchestration

### Day 36
- [ ] Lambda serverless (2 hours)
- [ ] Complete serverless problems
- [ ] Read: Event-driven architecture
- [ ] Practice: Function optimization

### Day 37
- [ ] AWS Glue (2 hours)
- [ ] Complete ETL problems
- [ ] Read: Data catalog and crawlers
- [ ] Practice: Job optimization

### Day 38
- [ ] EMR and big data (2 hours)
- [ ] Complete big data problems
- [ ] Read: Spark on EMR
- [ ] Practice: Cluster tuning

### Day 39
- [ ] Kinesis streaming (2 hours)
- [ ] Complete streaming problems
- [ ] Read: Real-time processing
- [ ] Practice: Stream analytics

### Day 40
- [ ] CloudWatch monitoring (2 hours)
- [ ] Complete monitoring problems
- [ ] Read: Logging and metrics
- [ ] Practice: Dashboard creation

### Day 41
- [ ] Integration services (2 hours)
- [ ] Complete integration problems
- [ ] Read: Workflow orchestration
- [ ] Practice: Step Functions

### Day 42 (Weekend)
- [ ] Architecture practice (2 hours)
- [ ] Mock interview (2 hours)
- [ ] Complete: AWS assessment
- [ ] Plan: Next week's Spark topics

## 🏗️ AWS Architecture Patterns

### Data Lake Architecture
```
Data Sources → Kinesis → S3 Raw → Glue ETL → S3 Processed → Athena/Redshift
     ↓              ↓         ↓          ↓           ↓
   Lambda      CloudWatch   Catalog   Step Func   QuickSight
```

### Real-time Processing
```
Stream Data → Kinesis Data Streams → Kinesis Analytics → Kinesis Firehose → S3/Redshift
                       ↓                      ↓                ↓
                   Lambda             CloudWatch         ElasticSearch
```

### Batch Processing
```
S3 Source → EMR/Glue Jobs → S3 Processed → Redshift → BI Tools
    ↓             ↓              ↓           ↓          ↓
CloudWatch   Step Functions   Athena    QuickSight   Tableau
```

## 💰 Cost Optimization Tips
1. **Use appropriate storage classes** (IA, Glacier)
2. **Right-size EC2 instances** and use Spot instances
3. **Implement data lifecycle policies**
4. **Use Reserved Instances** for predictable workloads
5. **Monitor and alert** on cost anomalies

## 🎯 Week 5-6 Success Metrics
- [ ] Mastered core AWS services for data engineering
- [ ] Designed 5+ AWS architectures
- [ ] Understood cost optimization strategies
- [ ] Practiced security best practices
- [ ] Ready for cloud architecture interviews

---
**Next**: Week 7 Apache Spark & Big Data
