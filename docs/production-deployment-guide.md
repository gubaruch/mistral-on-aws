# Production Deployment Guide for Mistral Models on AWS

## Table of Contents

1. [Introduction](#introduction)
2. [Prerequisites and AWS Account Setup](#prerequisites-and-aws-account-setup)
3. [Deployment Options Overview](#deployment-options-overview)
4. [Security Best Practices](#security-best-practices)
5. [Deployment Architectures](#deployment-architectures)
6. [Cost Optimization Strategies](#cost-optimization-strategies)
7. [Performance Tuning and Scalability](#performance-tuning-and-scalability)
8. [Monitoring and Logging Setup](#monitoring-and-logging-setup)
9. [High Availability and Disaster Recovery](#high-availability-and-disaster-recovery)
10. [CI/CD Pipeline Integration](#cicd-pipeline-integration)
11. [Troubleshooting Common Issues](#troubleshooting-common-issues)
12. [Additional Resources](#additional-resources)

---

## Introduction

This comprehensive guide provides production-ready deployment strategies for Mistral models on AWS. It follows AWS Well-Architected Framework principles across six pillars: Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, and Sustainability.

### Supported Mistral Models

- **Mistral Large 2**: Advanced reasoning and multi-lingual capabilities
- **Mistral Small 3**: Cost-effective for simpler tasks
- **Mistral NeMo**: Optimized for enterprise deployments
- **Pixtral**: Vision-language model for multimodal applications
- **Codestral**: Specialized for code generation tasks

### AWS Deployment Services

This guide covers three primary deployment paths:

1. **Amazon Bedrock**: Fully managed serverless inference
2. **Amazon SageMaker**: Customizable ML infrastructure
3. **Amazon EC2**: Self-managed deployment with full control

---

## Prerequisites and AWS Account Setup

### AWS Account Requirements

Before deploying Mistral models in production, ensure you have:

1. **AWS Account with appropriate permissions**
   - IAM permissions for the chosen deployment service (Bedrock, SageMaker, or EC2)
   - CloudFormation permissions for infrastructure-as-code deployments
   - CloudWatch permissions for monitoring and logging

2. **Service Quotas**
   - **For Bedrock**: Model access must be enabled (see [Bedrock Model Access](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html))
   - **For SageMaker**: Request quota increases for desired instance types (e.g., ml.g5.12xlarge)
   - **For EC2**: GPU instances (e.g., g5.12xlarge, p4d.24xlarge) quota allocation

3. **Network Configuration**
   - VPC with appropriate CIDR blocks
   - Private and public subnets across multiple AZs
   - NAT Gateways for outbound internet access from private subnets
   - VPC endpoints for AWS services (optional but recommended)

### Initial Setup Steps

#### 1. Enable Model Access (Bedrock)

```bash
# Use AWS CLI to check model access status
aws bedrock list-foundation-models --region us-east-1 \
  --by-provider mistral

# Request model access through AWS Console:
# Navigate to Bedrock > Model access > Request access
```

#### 2. Create IAM Roles

```bash
# Example IAM policy for Bedrock access
cat > bedrock-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "bedrock:InvokeModel",
      "bedrock:InvokeModelWithResponseStream"
    ],
    "Resource": "arn:aws:bedrock:*::foundation-model/mistral.*"
  }]
}
EOF

# Create the policy
aws iam create-policy \
  --policy-name MistralBedrockPolicy \
  --policy-document file://bedrock-policy.json
```

#### 3. Configure AWS CLI

```bash
# Configure AWS credentials
aws configure

# Set default region
export AWS_DEFAULT_REGION=us-east-1

# Verify credentials
aws sts get-caller-identity
```

### Environment Setup

For development and testing, set up a SageMaker Studio environment:

```bash
# Create SageMaker Studio domain (if not exists)
aws sagemaker create-domain \
  --domain-name mistral-deployment \
  --auth-mode IAM \
  --default-user-settings file://user-settings.json \
  --vpc-id vpc-xxxxx \
  --subnet-ids subnet-xxxxx subnet-yyyyy
```

**Recommended Development Environment**:
- SageMaker Studio with Data Science 3.0 image
- Python 3.10+
- AWS SDK (boto3) latest version

---


## Deployment Options Overview

### Comparison Matrix

| Feature | Amazon Bedrock | Amazon SageMaker | Amazon EC2 |
|---------|---------------|------------------|------------|
| **Management** | Fully managed | Partially managed | Self-managed |
| **Setup Complexity** | Low | Medium | High |
| **Customization** | Limited | High | Full control |
| **Scaling** | Automatic | Auto-scaling available | Manual/Custom |
| **Cost Model** | Pay-per-token | Pay-per-hour (instance) | Pay-per-hour (instance) |
| **Best For** | Quick deployment, serverless | Custom inference, MLOps | Full control, optimization |
| **Startup Time** | Instant | 5-10 minutes | 10-30 minutes |
| **Model Updates** | Managed by AWS | User controlled | User controlled |

### Decision Tree

**Choose Amazon Bedrock when**:
- You need quick time-to-market
- Serverless architecture is preferred
- Standard model configurations are sufficient
- You want AWS to manage infrastructure and updates
- Cost predictability based on usage is important

**Choose Amazon SageMaker when**:
- You need custom inference logic or preprocessing
- Integration with MLOps pipelines is required
- You want flexible scaling with auto-scaling policies
- Multi-model endpoints or A/B testing is needed
- You need VPC isolation and network control

**Choose Amazon EC2 when**:
- You require maximum performance optimization
- Custom GPU configurations are necessary
- You need full control over the deployment stack
- Cost optimization through reserved instances is a priority
- Hybrid cloud or on-premises integration is required

---

## Security Best Practices

### IAM Roles and Policies

#### Principle of Least Privilege

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "BedrockInferenceOnly",
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream"
      ],
      "Resource": [
        "arn:aws:bedrock:us-east-1::foundation-model/mistral.mistral-large-2407-v1:0"
      ],
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "us-east-1"
        }
      }
    }
  ]
}
```

#### SageMaker Execution Role

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "sagemaker:CreateModel",
        "sagemaker:CreateEndpointConfig",
        "sagemaker:CreateEndpoint",
        "sagemaker:InvokeEndpoint"
      ],
      "Resource": "arn:aws:sagemaker:*:*:*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ecr:GetAuthorizationToken",
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::sagemaker-model-artifacts/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:log-group:/aws/sagemaker/*"
    }
  ]
}
```

### VPC Configuration

#### Network Isolation

For production deployments, always use VPC isolation:

```python
# SageMaker endpoint with VPC configuration
import boto3

sagemaker_client = boto3.client('sagemaker')

response = sagemaker_client.create_endpoint_config(
    EndpointConfigName='mistral-vpc-config',
    ProductionVariants=[{
        'VariantName': 'AllTraffic',
        'ModelName': 'mistral-model',
        'InstanceType': 'ml.g5.12xlarge',
        'InitialInstanceCount': 2
    }],
    VpcConfig={
        'SecurityGroupIds': ['sg-xxxxx'],
        'Subnets': ['subnet-xxxxx', 'subnet-yyyyy']
    }
)
```

#### Security Group Rules

```bash
# Inbound rules (restrict to application subnets only)
aws ec2 authorize-security-group-ingress \
  --group-id sg-xxxxx \
  --protocol tcp \
  --port 443 \
  --source-group sg-app-xxxxx

# Outbound rules (allow HTTPS for model downloads)
aws ec2 authorize-security-group-egress \
  --group-id sg-xxxxx \
  --protocol tcp \
  --port 443 \
  --cidr 0.0.0.0/0
```

### Encryption

#### Data Encryption at Rest

```python
# Enable encryption for SageMaker endpoint
response = sagemaker_client.create_model(
    ModelName='mistral-encrypted-model',
    PrimaryContainer={
        'Image': '763104351884.dkr.ecr.us-east-1.amazonaws.com/huggingface-pytorch-tgi-inference:2.1.1-tgi1.4.0-gpu-py310-cu121-ubuntu22.04',
        'ModelDataUrl': 's3://bucket/model.tar.gz',
        'Environment': {
            'HF_MODEL_ID': 'mistralai/Mistral-7B-Instruct-v0.2'
        }
    },
    ExecutionRoleArn='arn:aws:iam::account:role/SageMakerRole',
    EnableNetworkIsolation=True,
    VpcConfig={
        'SecurityGroupIds': ['sg-xxxxx'],
        'Subnets': ['subnet-xxxxx']
    },
    # Enable encryption using KMS
    Tags=[{
        'Key': 'KMSKeyId',
        'Value': 'arn:aws:kms:us-east-1:account:key/xxxxx'
    }]
)
```

#### Data Encryption in Transit

- Always use HTTPS endpoints
- Enable TLS 1.2 or higher
- Use VPC endpoints to avoid internet exposure

```python
# Bedrock client with enforced HTTPS
import boto3
from botocore.config import Config

config = Config(
    signature_version='v4',
    use_ssl=True,
    verify=True
)

bedrock_runtime = boto3.client(
    'bedrock-runtime',
    config=config,
    region_name='us-east-1'
)
```

### Secrets Management

```python
# Store API keys and credentials in AWS Secrets Manager
import boto3
import json

secrets_client = boto3.client('secretsmanager')

# Store HuggingFace token
secrets_client.create_secret(
    Name='mistral/huggingface-token',
    SecretString=json.dumps({
        'token': 'hf_xxxxxxxxxxxxx'
    }),
    KmsKeyId='arn:aws:kms:us-east-1:account:key/xxxxx'
)

# Retrieve secret in application
def get_hf_token():
    response = secrets_client.get_secret_value(
        SecretId='mistral/huggingface-token'
    )
    secret = json.loads(response['SecretString'])
    return secret['token']
```

### AWS Bedrock Guardrails

Implement content filtering and safety controls:

```python
# Create Bedrock Guardrail
import boto3

bedrock_client = boto3.client('bedrock')

response = bedrock_client.create_guardrail(
    name='mistral-production-guardrail',
    description='Production guardrails for Mistral models',
    contentPolicyConfig={
        'filtersConfig': [
            {
                'type': 'SEXUAL',
                'inputStrength': 'HIGH',
                'outputStrength': 'HIGH'
            },
            {
                'type': 'VIOLENCE',
                'inputStrength': 'HIGH',
                'outputStrength': 'HIGH'
            },
            {
                'type': 'HATE',
                'inputStrength': 'HIGH',
                'outputStrength': 'HIGH'
            }
        ]
    },
    topicPolicyConfig={
        'topicsConfig': [
            {
                'name': 'Financial Advice',
                'definition': 'Investment or financial advice',
                'type': 'DENY'
            }
        ]
    },
    wordPolicyConfig={
        'wordsConfig': [
            {'text': 'prohibited-term-1'},
            {'text': 'prohibited-term-2'}
        ]
    }
)
```

**Reference**: See [mistral-bedrock-guardrails.ipynb](../Deployment/Bedrock/mistral-bedrock-guardrails.ipynb) for detailed implementation.

---


## Deployment Architectures

### Architecture 1: Real-Time Inference (Bedrock)

```
┌─────────────┐      ┌──────────────┐      ┌─────────────────┐
│   Client    │─────▶│  API Gateway │─────▶│  Lambda         │
│ Application │      │              │      │  Function       │
└─────────────┘      └──────────────┘      └────────┬────────┘
                                                     │
                                                     │ InvokeModel
                                                     ▼
                                            ┌─────────────────┐
                                            │ Amazon Bedrock  │
                                            │ Mistral Large 2 │
                                            └─────────────────┘
```

**Use Case**: Low-latency, serverless inference for web and mobile applications

**Implementation**:

```python
# Lambda function for Bedrock inference
import json
import boto3
import os

bedrock_runtime = boto3.client('bedrock-runtime', region_name=os.environ['AWS_REGION'])

def lambda_handler(event, context):
    body = json.loads(event['body'])
    
    response = bedrock_runtime.invoke_model(
        modelId='mistral.mistral-large-2407-v1:0',
        contentType='application/json',
        accept='application/json',
        body=json.dumps({
            'prompt': body['prompt'],
            'max_tokens': body.get('max_tokens', 512),
            'temperature': body.get('temperature', 0.7),
            'top_p': body.get('top_p', 0.9)
        })
    )
    
    result = json.loads(response['body'].read())
    
    return {
        'statusCode': 200,
        'headers': {
            'Content-Type': 'application/json',
            'Access-Control-Allow-Origin': '*'
        },
        'body': json.dumps(result)
    }
```

**CloudFormation Template**:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  MistralInferenceFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: mistral-bedrock-inference
      Runtime: python3.11
      Handler: index.lambda_handler
      Role: !GetAtt LambdaExecutionRole.Arn
      Timeout: 60
      MemorySize: 512
      Environment:
        Variables:
          AWS_REGION: !Ref AWS::Region
      
  MistralAPI:
    Type: AWS::ApiGatewayV2::Api
    Properties:
      Name: mistral-inference-api
      ProtocolType: HTTP
      CorsConfiguration:
        AllowOrigins:
          - '*'
        AllowMethods:
          - POST
        AllowHeaders:
          - '*'
```

### Architecture 2: Real-Time Inference (SageMaker)

```
┌──────────────┐      ┌─────────────────┐      ┌──────────────────┐
│   Client     │─────▶│  Application    │─────▶│  SageMaker       │
│              │      │  Load Balancer  │      │  Endpoint        │
└──────────────┘      └─────────────────┘      └────────┬─────────┘
                                                         │
                                              ┌──────────┴──────────┐
                                              │                     │
                                     ┌────────▼─────────┐  ┌───────▼────────┐
                                     │ Instance 1       │  │ Instance 2     │
                                     │ ml.g5.12xlarge   │  │ ml.g5.12xlarge │
                                     └──────────────────┘  └────────────────┘
```

**Use Case**: High-throughput inference with custom preprocessing and auto-scaling

**Implementation**:

```python
import boto3
import sagemaker
from sagemaker.huggingface import HuggingFaceModel

# Initialize SageMaker session
sess = sagemaker.Session()
role = sagemaker.get_execution_role()

# Define model
huggingface_model = HuggingFaceModel(
    model_data='s3://sagemaker-model-artifacts/mistral-model.tar.gz',
    role=role,
    transformers_version='4.37',
    pytorch_version='2.1',
    py_version='py310',
    env={
        'HF_MODEL_ID': 'mistralai/Mistral-7B-Instruct-v0.2',
        'HF_TASK': 'text-generation',
        'MAX_INPUT_LENGTH': '8192',
        'MAX_TOTAL_TOKENS': '8192'
    }
)

# Deploy with auto-scaling
predictor = huggingface_model.deploy(
    initial_instance_count=2,
    instance_type='ml.g5.12xlarge',
    endpoint_name='mistral-production-endpoint',
    # VPC configuration
    vpc_config={
        'SecurityGroupIds': ['sg-xxxxx'],
        'Subnets': ['subnet-xxxxx', 'subnet-yyyyy']
    }
)

# Configure auto-scaling
client = boto3.client('application-autoscaling')

# Register scalable target
client.register_scalable_target(
    ServiceNamespace='sagemaker',
    ResourceId=f'endpoint/mistral-production-endpoint/variant/AllTraffic',
    ScalableDimension='sagemaker:variant:DesiredInstanceCount',
    MinCapacity=2,
    MaxCapacity=10
)

# Define scaling policy
client.put_scaling_policy(
    PolicyName='mistral-scaling-policy',
    ServiceNamespace='sagemaker',
    ResourceId=f'endpoint/mistral-production-endpoint/variant/AllTraffic',
    ScalableDimension='sagemaker:variant:DesiredInstanceCount',
    PolicyType='TargetTrackingScaling',
    TargetTrackingScalingPolicyConfiguration={
        'TargetValue': 70.0,
        'PredefinedMetricSpecification': {
            'PredefinedMetricType': 'SageMakerVariantInvocationsPerInstance'
        },
        'ScaleInCooldown': 300,
        'ScaleOutCooldown': 60
    }
)
```

**Reference**: See deployment notebooks:
- [Mistral NeMo on SageMaker](../Deployment/SageMaker/Mistral-Nemo-Instruct-2407_deploy_sample.ipynb)
- [Pixtral on SageMaker](../Deployment/SageMaker/Pixtral-12b-LMI-SageMaker-realtime-inference.ipynb)
- [Mistral Small 3 on SageMaker](../Deployment/SageMaker/mistral-small-3-1-LMI.ipynb)

### Architecture 3: Batch Processing

```
┌─────────────┐      ┌──────────────┐      ┌─────────────────┐
│     S3      │─────▶│  SageMaker   │─────▶│      S3         │
│   Input     │      │  Batch       │      │   Output        │
│   Bucket    │      │  Transform   │      │   Bucket        │
└─────────────┘      └──────────────┘      └─────────────────┘
      │                                              │
      │                                              │
      └──────────────────────┬───────────────────────┘
                             │
                    ┌────────▼─────────┐
                    │  CloudWatch      │
                    │  Events/Logs     │
                    └──────────────────┘
```

**Use Case**: Large-scale batch inference for data processing pipelines

**Implementation**:

```python
import boto3
from sagemaker.transformer import Transformer

# Create transformer
transformer = Transformer(
    model_name='mistral-model',
    instance_count=4,
    instance_type='ml.g5.12xlarge',
    strategy='MultiRecord',
    max_payload=6,
    max_concurrent_transforms=8,
    output_path='s3://output-bucket/results/',
    sagemaker_session=sess
)

# Run batch transform
transformer.transform(
    data='s3://input-bucket/data/',
    content_type='application/json',
    split_type='Line',
    join_source='Input'
)

# Wait for completion
transformer.wait()
```

### Architecture 4: Multi-Model Deployment

```
┌──────────────┐      ┌─────────────────────────────────┐
│   Client     │─────▶│  SageMaker Multi-Model Endpoint │
│              │      └───────────────┬─────────────────┘
└──────────────┘                      │
                           ┌──────────┴──────────┬────────────┐
                           │                     │            │
                  ┌────────▼─────────┐  ┌───────▼────┐  ┌───▼─────┐
                  │ Mistral Large 2  │  │ Mistral    │  │ Pixtral │
                  │                  │  │ Small 3    │  │         │
                  └──────────────────┘  └────────────┘  └─────────┘
```

**Use Case**: Cost-efficient deployment of multiple models sharing infrastructure

**Implementation**:

```python
from sagemaker.multidatamodel import MultiDataModel

# Create multi-model
multi_model = MultiDataModel(
    name='mistral-multi-model',
    model_data_prefix='s3://model-bucket/models/',
    image_uri='763104351884.dkr.ecr.us-east-1.amazonaws.com/huggingface-pytorch-tgi-inference:2.1.1-tgi1.4.0-gpu-py310-cu121-ubuntu22.04',
    role=role,
    sagemaker_session=sess
)

# Deploy multi-model endpoint
predictor = multi_model.deploy(
    initial_instance_count=1,
    instance_type='ml.g5.12xlarge',
    endpoint_name='mistral-multi-model-endpoint'
)

# Invoke specific model
response = predictor.predict(
    data={'inputs': 'Your prompt here'},
    target_model='mistral-large-2.tar.gz'
)
```

### Architecture 5: High Availability Multi-Region

```
                        ┌─────────────────┐
                        │  Route 53       │
                        │  Latency-based  │
                        │  Routing        │
                        └────────┬────────┘
                                 │
                 ┌───────────────┴───────────────┐
                 │                               │
        ┌────────▼─────────┐          ┌─────────▼────────┐
        │  us-east-1       │          │  eu-west-1       │
        │  SageMaker       │          │  SageMaker       │
        │  Endpoint        │          │  Endpoint        │
        └──────────────────┘          └──────────────────┘
```

**Use Case**: Global application with disaster recovery and low-latency requirements

**Implementation**:

```python
import boto3

# Deploy to multiple regions
regions = ['us-east-1', 'eu-west-1', 'ap-southeast-1']

for region in regions:
    session = boto3.Session(region_name=region)
    sagemaker_client = session.client('sagemaker')
    
    # Create endpoint in each region
    sagemaker_client.create_endpoint(
        EndpointName=f'mistral-endpoint-{region}',
        EndpointConfigName='mistral-config'
    )
```

### Architecture 6: EC2 Self-Managed Deployment

```
┌──────────────┐      ┌─────────────────┐      ┌──────────────────┐
│   Client     │─────▶│  Application    │─────▶│  EC2 Auto        │
│              │      │  Load Balancer  │      │  Scaling Group   │
└──────────────┘      └─────────────────┘      └────────┬─────────┘
                                                         │
                                              ┌──────────┴──────────┐
                                              │                     │
                                     ┌────────▼─────────┐  ┌───────▼────────┐
                                     │ EC2 Instance 1   │  │ EC2 Instance 2 │
                                     │ g5.12xlarge      │  │ g5.12xlarge    │
                                     │ vLLM/TGI         │  │ vLLM/TGI       │
                                     └──────────────────┘  └────────────────┘
```

**Use Case**: Maximum control and performance optimization with custom inference stack

**Implementation** (User Data Script):

```bash
#!/bin/bash
# Install dependencies
apt-get update
apt-get install -y docker.io nvidia-docker2

# Pull and run vLLM container
docker run -d \
  --gpus all \
  -p 8000:8000 \
  --name mistral-vllm \
  vllm/vllm-openai:latest \
  --model mistralai/Mistral-7B-Instruct-v0.2 \
  --tensor-parallel-size 4 \
  --max-model-len 8192

# Configure health check endpoint
cat > /etc/nginx/sites-available/default <<EOF
server {
    listen 80;
    location /health {
        proxy_pass http://localhost:8000/health;
    }
    location / {
        proxy_pass http://localhost:8000;
    }
}


### 1. Right-Sizing Instances

#### Instance Type Selection Guide

| Model Size | Recommended Instance | vCPUs | GPU Memory | Cost/Hour (approx) |
|------------|---------------------|-------|------------|-------------------|
| 7B params  | ml.g5.2xlarge       | 8     | 24 GB      | $1.21             |
| 12B params | ml.g5.12xlarge      | 48    | 96 GB      | $7.09             |
| 70B+ params| ml.p4d.24xlarge     | 96    | 320 GB     | $32.77            |

**Best Practices**:
- Start with smaller instances and monitor GPU utilization
- Use multi-GPU instances (g5.12xlarge) for models >10B parameters
- Consider inference-optimized instances (Inf2) for cost savings

### 2. Bedrock vs SageMaker Cost Analysis

```python
# Cost calculator example
def estimate_monthly_cost(requests_per_day, avg_tokens_per_request):
    # Bedrock pricing (example: Mistral Large)
    bedrock_input_cost = 0.003 / 1000  # per 1K input tokens
    bedrock_output_cost = 0.01 / 1000   # per 1K output tokens
    
    monthly_requests = requests_per_day * 30
    bedrock_monthly = (monthly_requests * avg_tokens_per_request * 
                      (bedrock_input_cost + bedrock_output_cost))
    
    # SageMaker pricing (ml.g5.12xlarge)
    sagemaker_hourly = 7.09
    sagemaker_monthly = sagemaker_hourly * 24 * 30
    
    print(f"Bedrock monthly cost: ${bedrock_monthly:.2f}")
    print(f"SageMaker monthly cost: ${sagemaker_monthly:.2f}")
    print(f"Break-even requests/day: {int(sagemaker_monthly / (avg_tokens_per_request * (bedrock_input_cost + bedrock_output_cost) * 30))}")

estimate_monthly_cost(requests_per_day=10000, avg_tokens_per_request=500)
```

### 3. Auto-Scaling Configuration

```python
# Optimized auto-scaling policy
client = boto3.client('application-autoscaling')

# Target tracking based on invocations
client.put_scaling_policy(
    PolicyName='cost-optimized-scaling',
    ServiceNamespace='sagemaker',
    ResourceId='endpoint/mistral-endpoint/variant/AllTraffic',
    ScalableDimension='sagemaker:variant:DesiredInstanceCount',
    PolicyType='TargetTrackingScaling',
    TargetTrackingScalingPolicyConfiguration={
        'TargetValue': 1000.0,  # Invocations per instance
        'PredefinedMetricSpecification': {
            'PredefinedMetricType': 'SageMakerVariantInvocationsPerInstance'
        },
        'ScaleInCooldown': 600,   # 10 minutes before scaling in
        'ScaleOutCooldown': 60     # 1 minute for scaling out
    }
)
```

### 4. Reserved Capacity and Savings Plans

**For predictable workloads**:
- SageMaker Savings Plans: Up to 64% savings
- EC2 Reserved Instances: Up to 72% savings

```bash
# Purchase SageMaker Savings Plan
aws savingsplans purchase-savings-plan \
  --savings-plan-type "SageMakerSavingsPlan" \
  --commitment 100 \
  --upfront-payment-amount 0 \
  --term "ONE_YEAR" \
  --payment-option "NO_UPFRONT"
```

### 5. Multi-Model Endpoints

Reduce costs by serving multiple models on a single endpoint:

```python
# Multi-model endpoint configuration
from sagemaker.multidatamodel import MultiDataModel

mme = MultiDataModel(
    name='mistral-multi-model',
    model_data_prefix='s3://models/',
    image_uri='<inference-image>',
    role=role
)

# Deploy once, serve many models
predictor = mme.deploy(
    initial_instance_count=1,
    instance_type='ml.g5.12xlarge'
)

# Invoke different models
predictor.predict(data, target_model='mistral-7b.tar.gz')
predictor.predict(data, target_model='mistral-small.tar.gz')
```

### 6. Asynchronous Inference

For non-real-time workloads, use asynchronous inference:

```python
from sagemaker.async_inference import AsyncInferenceConfig

async_config = AsyncInferenceConfig(
    output_path='s3://output-bucket/',
    max_concurrent_invocations_per_instance=10,
    notification_config={
        'SuccessTopic': 'arn:aws:sns:region:account:success-topic',
        'ErrorTopic': 'arn:aws:sns:region:account:error-topic'
    }
)

predictor = model.deploy(
    initial_instance_count=1,
    instance_type='ml.g5.12xlarge',
    async_inference_config=async_config
)
```

### 7. Spot Instances for Development

```python
# Use spot instances for dev/test endpoints
predictor = model.deploy(
    initial_instance_count=1,
    instance_type='ml.g5.12xlarge',
    endpoint_name='mistral-dev-spot',
    use_spot_instances=True,
    max_wait_time=3600
)
```


## Cost Optimization Strategies

### 1. Right-Sizing Instances

#### Instance Type Selection Guide

| Model Size | Recommended Instance | vCPUs | GPU Memory | Cost/Hour (approx) |
|------------|---------------------|-------|------------|-------------------|
| 7B params  | ml.g5.2xlarge       | 8     | 24 GB      | $1.21             |
| 12B params | ml.g5.12xlarge      | 48    | 96 GB      | $7.09             |
| 70B+ params| ml.p4d.24xlarge     | 96    | 320 GB     | $32.77            |

**Best Practices**:
- Start with smaller instances and monitor GPU utilization
- Use multi-GPU instances (g5.12xlarge) for models >10B parameters
- Consider inference-optimized instances (Inf2) for cost savings

### 2. Bedrock vs SageMaker Cost Analysis

```python
# Cost calculator example
def estimate_monthly_cost(requests_per_day, avg_tokens_per_request):
    # Bedrock pricing (example: Mistral Large)
    bedrock_input_cost = 0.003 / 1000  # per 1K input tokens
    bedrock_output_cost = 0.01 / 1000   # per 1K output tokens
    
    monthly_requests = requests_per_day * 30
    bedrock_monthly = (monthly_requests * avg_tokens_per_request * 
                      (bedrock_input_cost + bedrock_output_cost))
    
    # SageMaker pricing (ml.g5.12xlarge)
    sagemaker_hourly = 7.09
    sagemaker_monthly = sagemaker_hourly * 24 * 30
    
    print(f"Bedrock monthly cost: ${bedrock_monthly:.2f}")
    print(f"SageMaker monthly cost: ${sagemaker_monthly:.2f}")
    print(f"Break-even requests/day: {int(sagemaker_monthly / (avg_tokens_per_request * (bedrock_input_cost + bedrock_output_cost) * 30))}")

estimate_monthly_cost(requests_per_day=10000, avg_tokens_per_request=500)
```

### 3. Auto-Scaling Configuration

```python
# Optimized auto-scaling policy
client = boto3.client('application-autoscaling')

# Target tracking based on invocations
client.put_scaling_policy(
    PolicyName='cost-optimized-scaling',
    ServiceNamespace='sagemaker',
    ResourceId='endpoint/mistral-endpoint/variant/AllTraffic',
    ScalableDimension='sagemaker:variant:DesiredInstanceCount',
    PolicyType='TargetTrackingScaling',
    TargetTrackingScalingPolicyConfiguration={
        'TargetValue': 1000.0,  # Invocations per instance
        'PredefinedMetricSpecification': {
            'PredefinedMetricType': 'SageMakerVariantInvocationsPerInstance'
        },
        'ScaleInCooldown': 600,   # 10 minutes before scaling in
        'ScaleOutCooldown': 60     # 1 minute for scaling out
    }
)
```

### 4. Reserved Capacity and Savings Plans

**For predictable workloads**:
- SageMaker Savings Plans: Up to 64% savings
- EC2 Reserved Instances: Up to 72% savings

```bash
# Purchase SageMaker Savings Plan
aws savingsplans purchase-savings-plan \
  --savings-plan-type "SageMakerSavingsPlan" \
  --commitment 100 \
  --upfront-payment-amount 0 \
  --term "ONE_YEAR" \
  --payment-option "NO_UPFRONT"
```

### 5. Multi-Model Endpoints

Reduce costs by serving multiple models on a single endpoint:

```python
# Multi-model endpoint configuration
from sagemaker.multidatamodel import MultiDataModel

mme = MultiDataModel(
    name='mistral-multi-model',
    model_data_prefix='s3://models/',
    image_uri='<inference-image>',
    role=role
)

# Deploy once, serve many models
predictor = mme.deploy(
    initial_instance_count=1,
    instance_type='ml.g5.12xlarge'
)

# Invoke different models
predictor.predict(data, target_model='mistral-7b.tar.gz')
predictor.predict(data, target_model='mistral-small.tar.gz')
```

### 6. Asynchronous Inference

For non-real-time workloads, use asynchronous inference:

```python
from sagemaker.async_inference import AsyncInferenceConfig

async_config = AsyncInferenceConfig(
    output_path='s3://output-bucket/',
    max_concurrent_invocations_per_instance=10,
    notification_config={
        'SuccessTopic': 'arn:aws:sns:region:account:success-topic',
        'ErrorTopic': 'arn:aws:sns:region:account:error-topic'
    }
)

predictor = model.deploy(
    initial_instance_count=1,
    instance_type='ml.g5.12xlarge',
    async_inference_config=async_config
)
```

### 7. Spot Instances for Development

```python
# Use spot instances for dev/test endpoints
predictor = model.deploy(
    initial_instance_count=1,
    instance_type='ml.g5.12xlarge',
    endpoint_name='mistral-dev-spot',
    use_spot_instances=True,
    max_wait_time=3600
)
```

---

---

## Performance Tuning and Scalability

### 1. Inference Optimization Techniques

#### Model Quantization

Reduce model size and improve throughput with quantization:

```python
# Deploy with quantization (GPTQ/AWQ)
huggingface_model = HuggingFaceModel(
    env={
        'HF_MODEL_ID': 'mistralai/Mistral-7B-Instruct-v0.2',
        'HF_MODEL_QUANTIZE': 'gptq',  # or 'awq'
        'MAX_INPUT_LENGTH': '8192',
        'MAX_TOTAL_TOKENS': '8192',
        'MAX_BATCH_PREFILL_TOKENS': '8192'
    },
    role=role,
    transformers_version='4.37',
    pytorch_version='2.1'
)
```

#### Batching Configuration

```python
# Optimize batch processing
env = {
    'HF_MODEL_ID': 'mistralai/Mistral-7B-Instruct-v0.2',
    'MAX_BATCH_SIZE': '8',
    'MAX_INPUT_LENGTH': '8192',
    'MAX_TOTAL_TOKENS': '8192',
    'MAX_BATCH_PREFILL_TOKENS': '16384',
    'MAX_CONCURRENT_REQUESTS': '128'
}
```

### 2. Load Testing

```python
# Load testing script using locust
from locust import HttpUser, task, between
import json

class MistralLoadTest(HttpUser):
    wait_time = between(1, 2)
    
    @task
    def invoke_model(self):
        payload = {
            'inputs': 'Write a brief summary of cloud computing.',
            'parameters': {
                'max_new_tokens': 256,
                'temperature': 0.7
            }
        }
        
        headers = {'Content-Type': 'application/json'}
        self.client.post(
            '/invocations',
            data=json.dumps(payload),
            headers=headers
        )

# Run: locust -f load_test.py --host https://endpoint-url
```

### 3. Caching Strategy

```python
# Implement Redis cache for common queries
import redis
import hashlib
import json

redis_client = redis.Redis(host='cache-endpoint', port=6379, db=0)

def cached_inference(prompt, ttl=3600):
    # Create cache key
    cache_key = hashlib.md5(prompt.encode()).hexdigest()
    
    # Check cache
    cached = redis_client.get(cache_key)
    if cached:
        return json.loads(cached)
    
    # Invoke model
    response = predictor.predict({'inputs': prompt})
    
    # Store in cache
    redis_client.setex(cache_key, ttl, json.dumps(response))
    
    return response
```

### 4. Connection Pooling

```python
# Optimize boto3 client for high throughput
import boto3
from botocore.config import Config

config = Config(
    max_pool_connections=100,
    retries={'max_attempts': 3, 'mode': 'adaptive'}
)

sagemaker_runtime = boto3.client(
    'sagemaker-runtime',
    config=config
)
```

### 5. Horizontal Scaling Metrics

Monitor these metrics to optimize scaling:

```python
import boto3

cloudwatch = boto3.client('cloudwatch')

# Custom metric for queue depth
cloudwatch.put_metric_data(
    Namespace='Mistral/Inference',
    MetricData=[{
        'MetricName': 'QueueDepth',
        'Value': queue_size,
        'Unit': 'Count',
        'Dimensions': [{
            'Name': 'EndpointName',
            'Value': 'mistral-endpoint'
        }]
    }]
)

# Scale based on custom metric
client = boto3.client('application-autoscaling')
client.put_scaling_policy(
    PolicyName='queue-based-scaling',
    ServiceNamespace='sagemaker',
    ResourceId='endpoint/mistral-endpoint/variant/AllTraffic',
    ScalableDimension='sagemaker:variant:DesiredInstanceCount',
    PolicyType='TargetTrackingScaling',
    TargetTrackingScalingPolicyConfiguration={
        'CustomizedMetricSpecification': {
            'MetricName': 'QueueDepth',
            'Namespace': 'Mistral/Inference',
            'Statistic': 'Average'
        },
        'TargetValue': 50.0
    }
)
```

### 6. Performance Benchmarking

```python
# Benchmark different configurations
import time
import statistics

def benchmark_endpoint(endpoint_name, num_requests=100):
    latencies = []
    
    for i in range(num_requests):
        start = time.time()
        
        response = sagemaker_runtime.invoke_endpoint(
            EndpointName=endpoint_name,
            ContentType='application/json',
            Body=json.dumps({
                'inputs': 'Test prompt for benchmarking',
                'parameters': {'max_new_tokens': 128}
            })
        )
        
        latencies.append(time.time() - start)
    
    print(f"Average latency: {statistics.mean(latencies):.3f}s")
    print(f"P50: {statistics.median(latencies):.3f}s")
    print(f"P95: {statistics.quantiles(latencies, n=20)[18]:.3f}s")
    print(f"P99: {statistics.quantiles(latencies, n=100)[98]:.3f}s")

benchmark_endpoint('mistral-production-endpoint')
```

---


## Monitoring and Logging Setup

### 1. CloudWatch Metrics

#### Key Metrics to Monitor

**SageMaker Endpoint Metrics**:
- `ModelLatency`: Time taken by model to respond
- `OverheadLatency`: Time for request/response processing
- `Invocations`: Total number of invocations
- `InvocationErrors`: Failed invocations
- `ModelSetupTime`: Time to download and load model
- `CPUUtilization`: CPU usage percentage
- `MemoryUtilization`: Memory usage percentage
- `GPUUtilization`: GPU usage percentage
- `GPUMemoryUtilization`: GPU memory usage percentage

```python
# Create CloudWatch dashboard
import boto3

cloudwatch = boto3.client('cloudwatch')

dashboard_body = {
    'widgets': [
        {
            'type': 'metric',
            'properties': {
                'metrics': [
                    ['AWS/SageMaker', 'ModelLatency', {'stat': 'Average'}],
                    ['.', '.', {'stat': 'p99'}]
                ],
                'period': 60,
                'stat': 'Average',
                'region': 'us-east-1',
                'title': 'Model Latency'
            }
        },
        {
            'type': 'metric',
            'properties': {
                'metrics': [
                    ['AWS/SageMaker', 'GPUUtilization'],
                    ['.', 'GPUMemoryUtilization']
                ],
                'period': 60,
                'stat': 'Average',
                'region': 'us-east-1',
                'title': 'GPU Metrics'
            }
        }
    ]
}

cloudwatch.put_dashboard(
    DashboardName='Mistral-Production-Dashboard',
    DashboardBody=json.dumps(dashboard_body)
)
```

### 2. CloudWatch Logs

```python
# Configure detailed logging
import logging
import watchtower

logger = logging.getLogger('mistral-inference')
logger.setLevel(logging.INFO)

# Add CloudWatch handler
handler = watchtower.CloudWatchLogHandler(
    log_group='/aws/mistral/inference',
    stream_name='production',
    send_interval=5
)
logger.addHandler(handler)

# Log inference requests
def invoke_with_logging(prompt, endpoint_name):
    request_id = str(uuid.uuid4())
    
    logger.info('Inference request', extra={
        'request_id': request_id,
        'prompt_length': len(prompt),
        'endpoint': endpoint_name
    })
    
    start_time = time.time()
    
    try:
        response = sagemaker_runtime.invoke_endpoint(
            EndpointName=endpoint_name,
            ContentType='application/json',
            Body=json.dumps({'inputs': prompt})
        )
        
        latency = time.time() - start_time
        
        logger.info('Inference success', extra={
            'request_id': request_id,
            'latency_ms': latency * 1000,
            'status': 'success'
        })
        
        return response
        
    except Exception as e:
        logger.error('Inference failed', extra={
            'request_id': request_id,
            'error': str(e),
            'status': 'failed'
        })
        raise
```

### 3. CloudWatch Alarms

```python
# Create alarms for critical metrics
cloudwatch = boto3.client('cloudwatch')

# High error rate alarm
cloudwatch.put_metric_alarm(
    AlarmName='mistral-high-error-rate',
    ComparisonOperator='GreaterThanThreshold',
    EvaluationPeriods=2,
    MetricName='InvocationErrors',
    Namespace='AWS/SageMaker',
    Period=300,
    Statistic='Sum',
    Threshold=10,
    ActionsEnabled=True,
    AlarmActions=['arn:aws:sns:us-east-1:account:ops-alerts'],
    AlarmDescription='Alert when error rate is high',
    Dimensions=[{
        'Name': 'EndpointName',
        'Value': 'mistral-production-endpoint'
    }]
)

# High latency alarm
cloudwatch.put_metric_alarm(
    AlarmName='mistral-high-latency',
    ComparisonOperator='GreaterThanThreshold',
    EvaluationPeriods=3,
    MetricName='ModelLatency',
    Namespace='AWS/SageMaker',
    Period=60,
    Statistic='Average',
    Threshold=5000,  # 5 seconds
    ActionsEnabled=True,
    AlarmActions=['arn:aws:sns:us-east-1:account:ops-alerts'],
    AlarmDescription='Alert when latency exceeds threshold'
)

# GPU memory utilization alarm
cloudwatch.put_metric_alarm(
    AlarmName='mistral-high-gpu-memory',
    ComparisonOperator='GreaterThanThreshold',
    EvaluationPeriods=2,
    MetricName='GPUMemoryUtilization',
    Namespace='AWS/SageMaker',
    Period=300,
    Statistic='Average',
    Threshold=90,
    ActionsEnabled=True,
    AlarmActions=['arn:aws:sns:us-east-1:account:ops-alerts']
)
```

### 4. AWS X-Ray Tracing

```python
# Enable X-Ray tracing for end-to-end visibility
from aws_xray_sdk.core import xray_recorder
from aws_xray_sdk.core import patch_all

# Patch AWS SDK
patch_all()

@xray_recorder.capture('invoke_mistral_model')
def invoke_model_traced(prompt):
    # Add metadata
    xray_recorder.put_metadata('prompt_length', len(prompt))
    xray_recorder.put_annotation('model_type', 'mistral-large')
    
    # Invoke model
    response = sagemaker_runtime.invoke_endpoint(
        EndpointName='mistral-endpoint',
        Body=json.dumps({'inputs': prompt})
    )
    
    result = json.loads(response['Body'].read())
    xray_recorder.put_metadata('response_length', len(str(result)))
    
    return result
```

### 5. Custom Metrics

```python
# Publish custom business metrics
def publish_custom_metrics(endpoint_name, tokens_generated, cost):
    cloudwatch.put_metric_data(
        Namespace='Mistral/Business',
        MetricData=[
            {
                'MetricName': 'TokensGenerated',
                'Value': tokens_generated,
                'Unit': 'Count',
                'Dimensions': [{
                    'Name': 'EndpointName',
                    'Value': endpoint_name
                }]
            },
            {
                'MetricName': 'InferenceCost',
                'Value': cost,
                'Unit': 'None',
                'Dimensions': [{
                    'Name': 'EndpointName',
                    'Value': endpoint_name
                }]
            }
        ]
    )
```

### 6. Logging Best Practices

```python
# Structured logging with JSON
import json
import logging
from datetime import datetime

class JSONFormatter(logging.Formatter):
    def format(self, record):
        log_data = {
            'timestamp': datetime.utcnow().isoformat(),
            'level': record.levelname,
            'message': record.getMessage(),
            'module': record.module,
            'function': record.funcName
        }
        
        if hasattr(record, 'request_id'):
            log_data['request_id'] = record.request_id
        if hasattr(record, 'latency_ms'):
            log_data['latency_ms'] = record.latency_ms
            
        return json.dumps(log_data)

handler = logging.StreamHandler()
handler.setFormatter(JSONFormatter())
logger.addHandler(handler)
```

### 7. Log Insights Queries

Useful CloudWatch Logs Insights queries:

```sql
-- Average latency by endpoint
fields @timestamp, endpoint, latency_ms
| filter status = "success"
| stats avg(latency_ms) as avg_latency by endpoint
| sort avg_latency desc

-- Error rate over time
fields @timestamp
| filter status = "failed"
| stats count() as error_count by bin(5m)

-- Top errors
fields @timestamp, error
| filter status = "failed"
| stats count() by error
| sort count() desc
| limit 10

-- P95 latency
fields latency_ms
| filter status = "success"
| stats percentile(latency_ms, 95) as p95_latency
```

---

## High Availability and Disaster Recovery

### 1. Multi-AZ Deployment

Deploy SageMaker endpoints across multiple availability zones:

```python
# SageMaker automatically distributes across AZs
predictor = model.deploy(
    initial_instance_count=3,  # Distribute across AZs
    instance_type='ml.g5.12xlarge',
    endpoint_name='mistral-ha-endpoint'
)
```

### 2. Multi-Region Deployment

```python
# Deploy to multiple regions
import boto3

regions = ['us-east-1', 'us-west-2', 'eu-west-1']
endpoints = {}

for region in regions:
    session = boto3.Session(region_name=region)
    sm_client = session.client('sagemaker')
    
    # Create model, endpoint config, and endpoint
    model_name = f'mistral-model-{region}'
    endpoint_name = f'mistral-endpoint-{region}'
    
    # ... deployment code ...
    
    endpoints[region] = endpoint_name

# Route 53 health checks and failover
route53 = boto3.client('route53')

# Create health check for each regional endpoint
for region, endpoint in endpoints.items():
    route53.create_health_check(
        HealthCheckConfig={
            'Type': 'HTTPS',
            'ResourcePath': '/ping',
            'FullyQualifiedDomainName': f'{endpoint}.sagemaker.{region}.amazonaws.com',
            'Port': 443,
            'RequestInterval': 30,
            'FailureThreshold': 3
        }
    )
```

### 3. Backup and Recovery Strategy

```python
# Automated model backup to S3
import boto3
from datetime import datetime

s3_client = boto3.client('s3')

def backup_model(model_name, backup_bucket):
    timestamp = datetime.utcnow().strftime('%Y%m%d-%H%M%S')
    backup_key = f'model-backups/{model_name}/{timestamp}/'
    
    # Describe model to get artifacts location
    sm_client = boto3.client('sagemaker')
    model_info = sm_client.describe_model(ModelName=model_name)
    
    source_uri = model_info['PrimaryContainer']['ModelDataUrl']
    
    # Copy to backup location
    s3_client.copy_object(
        CopySource=source_uri.replace('s3://', ''),
        Bucket=backup_bucket,
        Key=f'{backup_key}model.tar.gz'
    )
    
    print(f"Backup completed: s3://{backup_bucket}/{backup_key}")
    
    return f's3://{backup_bucket}/{backup_key}model.tar.gz'

# Schedule daily backups with EventBridge
```

### 4. Blue-Green Deployment

```python
# Blue-green deployment strategy
def blue_green_deployment(model_name, new_model_data_url):
    sm_client = boto3.client('sagemaker')
    
    # Create new model version (Green)
    green_model_name = f'{model_name}-green'
    sm_client.create_model(
        ModelName=green_model_name,
        PrimaryContainer={
            'Image': '<inference-image>',
            'ModelDataUrl': new_model_data_url
        },
        ExecutionRoleArn='<role-arn>'
    )
    
    # Create new endpoint config
    green_config_name = f'{model_name}-green-config'
    sm_client.create_endpoint_config(
        EndpointConfigName=green_config_name,
        ProductionVariants=[{
            'VariantName': 'AllTraffic',
            'ModelName': green_model_name,
            'InstanceType': 'ml.g5.12xlarge',
            'InitialInstanceCount': 2
        }]
    )
    
    # Update endpoint with traffic shifting
    endpoint_name = f'{model_name}-endpoint'
    sm_client.update_endpoint(
        EndpointName=endpoint_name,
        EndpointConfigName=green_config_name,
        RetainAllVariantProperties=False,
        DeploymentConfig={
            'BlueGreenUpdatePolicy': {
                'TrafficRoutingConfiguration': {
                    'Type': 'LINEAR',
                    'LinearStepSize': {
                        'Type': 'CAPACITY_PERCENT',
                        'Value': 10
                    },
                    'WaitIntervalInSeconds': 300
                },
                'TerminationWaitInSeconds': 600,
                'MaximumExecutionTimeoutInSeconds': 3600
            },
            'AutoRollbackConfiguration': {
                'Alarms': [{
                    'AlarmName': 'mistral-high-error-rate'
                }]
            }
        }
    )
    
    print(f"Blue-green deployment initiated for {endpoint_name}")
```

### 5. Automated Failover

```python
# Lambda function for automated failover
import boto3

def lambda_handler(event, context):
    # Triggered by CloudWatch alarm
    alarm_name = event['detail']['alarmName']
    
    if 'mistral' in alarm_name.lower():
        # Get secondary region endpoint
        primary_region = 'us-east-1'
        secondary_region = 'us-west-2'
        
        # Update Route 53 to failover
        route53 = boto3.client('route53')
        
        response = route53.change_resource_record_sets(
            HostedZoneId='<zone-id>',
            ChangeBatch={
                'Changes': [{
                    'Action': 'UPSERT',
                    'ResourceRecordSet': {
                        'Name': 'api.mistral.example.com',
                        'Type': 'CNAME',
                        'TTL': 60,
                        'ResourceRecords': [{
                            'Value': f'mistral-endpoint.sagemaker.{secondary_region}.amazonaws.com'
                        }]
                    }
                }]
            }
        )
        
        # Send notification
        sns = boto3.client('sns')
        sns.publish(
            TopicArn='arn:aws:sns:region:account:ops-alerts',
            Subject='Mistral Endpoint Failover',
            Message=f'Automated failover from {primary_region} to {secondary_region}'
        )
```

### 6. Disaster Recovery Testing

```python
# DR drill automation
def disaster_recovery_drill():
    sm_client = boto3.client('sagemaker')
    
    # Simulate primary endpoint failure
    primary_endpoint = 'mistral-us-east-1-endpoint'
    
    print("Starting DR drill...")
    
    # Step 1: Update endpoint to 0 instances (simulate failure)
    print("1. Simulating primary endpoint failure")
    # (In real drill, you'd update traffic routing instead)
    
    # Step 2: Verify secondary endpoint health
    print("2. Checking secondary endpoint health")
    secondary_endpoint = 'mistral-us-west-2-endpoint'
    
    try:
        response = sm_client.describe_endpoint(
            EndpointName=secondary_endpoint
        )
        
        if response['EndpointStatus'] == 'InService':
            print("   ✓ Secondary endpoint is healthy")
        else:
            print(f"   ✗ Secondary endpoint status: {response['EndpointStatus']}")
            
    except Exception as e:
        print(f"   ✗ Error checking secondary: {e}")
    
    # Step 3: Test inference on secondary
    print("3. Testing inference on secondary endpoint")
    runtime = boto3.client('sagemaker-runtime', region_name='us-west-2')
    
    try:
        test_response = runtime.invoke_endpoint(
            EndpointName=secondary_endpoint,
            Body=json.dumps({'inputs': 'Test prompt'})
        )
        print("   ✓ Inference test successful")
    except Exception as e:
        print(f"   ✗ Inference test failed: {e}")
    
    # Step 4: Restore primary
    print("4. Restoring primary endpoint")
    # (Restore normal configuration)
    
    print("DR drill completed")

# Schedule monthly DR drills
```

---


## CI/CD Pipeline Integration

### 1. Model Deployment Pipeline Architecture

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Model      │────▶│  CodeCommit  │────▶│  CodeBuild   │────▶│  CodeDeploy  │
│   Training   │     │  /GitHub     │     │  (Testing)   │     │  (SageMaker) │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
```

### 2. AWS CodePipeline Configuration

```yaml
# buildspec.yml for model testing and deployment
version: 0.2

phases:
  install:
    runtime-versions:
      python: 3.11
    commands:
      - pip install boto3 sagemaker pytest

  pre_build:
    commands:
      - echo "Running model validation tests..."
      - pytest tests/model_tests.py
      - echo "Checking model artifacts..."
      - aws s3 ls s3://model-bucket/models/mistral-latest/

  build:
    commands:
      - echo "Creating SageMaker model..."
      - python scripts/create_model.py
      - echo "Creating endpoint configuration..."
      - python scripts/create_endpoint_config.py

  post_build:
    commands:
      - echo "Deploying to staging..."
      - python scripts/deploy_staging.py
      - echo "Running smoke tests..."
      - python tests/smoke_tests.py
      - echo "Build completed"

artifacts:
  files:
    - '**/*'
```

### 3. Model Deployment Script

```python
# scripts/deploy_staging.py
import boto3
import json
import os

def deploy_model():
    sm_client = boto3.client('sagemaker')
    
    model_name = os.environ['MODEL_NAME']
    endpoint_name = f'{model_name}-staging'
    
    # Create model
    model_response = sm_client.create_model(
        ModelName=model_name,
        PrimaryContainer={
            'Image': os.environ['INFERENCE_IMAGE'],
            'ModelDataUrl': os.environ['MODEL_DATA_URL'],
            'Environment': {
                'HF_MODEL_ID': os.environ['HF_MODEL_ID'],
                'HF_TASK': 'text-generation'
            }
        },
        ExecutionRoleArn=os.environ['SAGEMAKER_ROLE']
    )
    
    # Create endpoint configuration
    config_name = f'{model_name}-config'
    config_response = sm_client.create_endpoint_config(
        EndpointConfigName=config_name,
        ProductionVariants=[{
            'VariantName': 'AllTraffic',
            'ModelName': model_name,
            'InstanceType': 'ml.g5.2xlarge',
            'InitialInstanceCount': 1,
            'InitialVariantWeight': 1
        }],
        DataCaptureConfig={
            'EnableCapture': True,
            'InitialSamplingPercentage': 100,
            'DestinationS3Uri': 's3://data-capture-bucket/staging/',
            'CaptureOptions': [
                {'CaptureMode': 'Input'},
                {'CaptureMode': 'Output'}
            ]
        }
    )
    
    # Create or update endpoint
    try:
        sm_client.describe_endpoint(EndpointName=endpoint_name)
        # Endpoint exists, update it
        update_response = sm_client.update_endpoint(
            EndpointName=endpoint_name,
            EndpointConfigName=config_name
        )
        print(f"Updating endpoint: {endpoint_name}")
    except sm_client.exceptions.ClientError:
        # Endpoint doesn't exist, create it
        create_response = sm_client.create_endpoint(
            EndpointName=endpoint_name,
            EndpointConfigName=config_name,
            Tags=[
                {'Key': 'Environment', 'Value': 'Staging'},
                {'Key': 'Model', 'Value': model_name}
            ]
        )
        print(f"Creating endpoint: {endpoint_name}")
    
    # Wait for endpoint to be in service
    waiter = sm_client.get_waiter('endpoint_in_service')
    waiter.wait(EndpointName=endpoint_name)
    
    print(f"Endpoint {endpoint_name} is in service")
    
    return endpoint_name

if __name__ == '__main__':
    endpoint = deploy_model()
    print(f"Deployment completed: {endpoint}")
```

### 4. Automated Testing

```python
# tests/smoke_tests.py
import boto3
import json
import pytest

@pytest.fixture
def sagemaker_client():
    return boto3.client('sagemaker-runtime')

@pytest.fixture
def endpoint_name():
    return 'mistral-model-staging'

def test_endpoint_health(sagemaker_client, endpoint_name):
    """Test that endpoint is responding"""
    try:
        response = sagemaker_client.invoke_endpoint(
            EndpointName=endpoint_name,
            ContentType='application/json',
            Body=json.dumps({
                'inputs': 'Hello, how are you?',
                'parameters': {'max_new_tokens': 50}
            })
        )
        assert response['ResponseMetadata']['HTTPStatusCode'] == 200
    except Exception as e:
        pytest.fail(f"Endpoint health check failed: {e}")

def test_inference_quality(sagemaker_client, endpoint_name):
    """Test inference output quality"""
    response = sagemaker_client.invoke_endpoint(
        EndpointName=endpoint_name,
        ContentType='application/json',
        Body=json.dumps({
            'inputs': 'What is 2+2?',
            'parameters': {'max_new_tokens': 100}
        })
    )
    
    result = json.loads(response['Body'].read())
    output = result[0]['generated_text']
    
    # Basic quality checks
    assert len(output) > 0, "Empty response"
    assert '4' in output or 'four' in output.lower(), "Incorrect answer"

def test_latency(sagemaker_client, endpoint_name):
    """Test that latency is within acceptable range"""
    import time
    
    start = time.time()
    response = sagemaker_client.invoke_endpoint(
        EndpointName=endpoint_name,
        ContentType='application/json',
        Body=json.dumps({
            'inputs': 'Short test prompt',
            'parameters': {'max_new_tokens': 50}
        })
    )
    latency = time.time() - start
    
    assert latency < 5.0, f"Latency too high: {latency}s"

def test_error_handling(sagemaker_client, endpoint_name):
    """Test error handling for invalid inputs"""
    with pytest.raises(Exception):
        response = sagemaker_client.invoke_endpoint(
            EndpointName=endpoint_name,
            ContentType='application/json',
            Body='invalid json'
        )
```

### 5. GitHub Actions Workflow

```yaml
# .github/workflows/deploy-model.yml
name: Deploy Mistral Model

on:
  push:
    branches:
      - main
    paths:
      - 'models/**'
      - 'scripts/**'

env:
  AWS_REGION: us-east-1
  MODEL_NAME: mistral-production

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install pytest
      
      - name: Run unit tests
        run: pytest tests/unit/
      
  deploy-staging:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}
      
      - name: Deploy to staging
        run: python scripts/deploy_staging.py
      
      - name: Run smoke tests
        run: pytest tests/smoke_tests.py
  
  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}
      
      - name: Deploy to production
        run: python scripts/deploy_production.py
      
      - name: Run integration tests
        run: pytest tests/integration/
      
      - name: Notify team
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          text: 'Model deployment completed'
          webhook_url: ${{ secrets.SLACK_WEBHOOK }}
```

### 6. Terraform Infrastructure as Code

```hcl
# terraform/sagemaker_endpoint.tf
provider "aws" {
  region = var.aws_region
}

resource "aws_sagemaker_model" "mistral_model" {
  name               = var.model_name
  execution_role_arn = aws_iam_role.sagemaker_role.arn

  primary_container {
    image          = var.inference_image
    model_data_url = var.model_data_url
    
    environment = {
      HF_MODEL_ID         = var.hf_model_id
      HF_TASK            = "text-generation"
      MAX_INPUT_LENGTH   = "8192"
      MAX_TOTAL_TOKENS   = "8192"
    }
  }

  vpc_config {
    security_group_ids = var.security_group_ids
    subnets           = var.subnet_ids
  }

  tags = var.tags
}

resource "aws_sagemaker_endpoint_configuration" "mistral_config" {
  name = "${var.model_name}-config"

  production_variants {
    variant_name           = "AllTraffic"
    model_name            = aws_sagemaker_model.mistral_model.name
    instance_type         = var.instance_type
    initial_instance_count = var.initial_instance_count
    initial_variant_weight = 1
  }

  data_capture_config {
    enable_capture              = true
    initial_sampling_percentage = 100
    destination_s3_uri         = "s3://${var.data_capture_bucket}/data-capture/"

    capture_options {
      capture_mode = "Input"
    }

    capture_options {
      capture_mode = "Output"
    }
  }

  tags = var.tags
}

resource "aws_sagemaker_endpoint" "mistral_endpoint" {
  name                 = var.endpoint_name
  endpoint_config_name = aws_sagemaker_endpoint_configuration.mistral_config.name

  tags = var.tags
}

# Auto-scaling
resource "aws_appautoscaling_target" "sagemaker_target" {
  max_capacity       = var.max_capacity
  min_capacity       = var.min_capacity
  resource_id        = "endpoint/${aws_sagemaker_endpoint.mistral_endpoint.name}/variant/AllTraffic"
  scalable_dimension = "sagemaker:variant:DesiredInstanceCount"
  service_namespace  = "sagemaker"
}

resource "aws_appautoscaling_policy" "sagemaker_policy" {
  name               = "sagemaker-scaling-policy"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.sagemaker_target.resource_id
  scalable_dimension = aws_appautoscaling_target.sagemaker_target.scalable_dimension
  service_namespace  = aws_appautoscaling_target.sagemaker_target.service_namespace

  target_tracking_scaling_policy_configuration {
    target_value = var.target_invocations_per_instance

    predefined_metric_specification {
      predefined_metric_type = "SageMakerVariantInvocationsPerInstance"
    }

    scale_in_cooldown  = 300
    scale_out_cooldown = 60
  }
}

output "endpoint_name" {
  value = aws_sagemaker_endpoint.mistral_endpoint.name
}

output "endpoint_arn" {
  value = aws_sagemaker_endpoint.mistral_endpoint.arn
}
```

### 7. Rollback Strategy

```python
# scripts/rollback.py
import boto3
import sys

def rollback_endpoint(endpoint_name, previous_config_name):
    """Rollback endpoint to previous configuration"""
    sm_client = boto3.client('sagemaker')
    
    print(f"Rolling back {endpoint_name} to {previous_config_name}")
    
    try:
        # Update endpoint to previous config
        response = sm_client.update_endpoint(
            EndpointName=endpoint_name,
            EndpointConfigName=previous_config_name
        )
        
        print("Rollback initiated, waiting for completion...")
        
        # Wait for update to complete
        waiter = sm_client.get_waiter('endpoint_in_service')
        waiter.wait(EndpointName=endpoint_name)
        
        print(f"Rollback completed successfully")
        return True
        
    except Exception as e:
        print(f"Rollback failed: {e}")
        return False

if __name__ == '__main__':
    if len(sys.argv) != 3:
        print("Usage: python rollback.py <endpoint-name> <previous-config-name>")
        sys.exit(1)
    
    success = rollback_endpoint(sys.argv[1], sys.argv[2])
    sys.exit(0 if success else 1)
```

---


## Troubleshooting Common Issues

### 1. Endpoint Creation Failures

#### Issue: `ResourceLimitExceeded`

**Symptoms**: Endpoint creation fails with resource limit error

**Solution**:
```bash
# Check current service quotas
aws service-quotas get-service-quota \
  --service-code sagemaker \
  --quota-code L-<quota-code>

# Request quota increase
aws service-quotas request-service-quota-increase \
  --service-code sagemaker \
  --quota-code L-<quota-code> \
  --desired-value 10
```

**Prevention**: 
- Monitor quota usage with CloudWatch
- Request increases proactively for production workloads

#### Issue: `ModelDataDownloadTimeout`

**Symptoms**: Model fails to download within timeout period

**Solution**:
```python
# Increase model data download timeout
huggingface_model = HuggingFaceModel(
    model_data='s3://bucket/model.tar.gz',
    role=role,
    env={
        'MODEL_LOADING_TIMEOUT': '1200',  # 20 minutes
        'SAGEMAKER_MODEL_SERVER_TIMEOUT': '3600'
    }
)
```

**Prevention**:
- Use compressed model artifacts
- Store models in same region as endpoint
- Use S3 Transfer Acceleration for large models

### 2. High Latency Issues

#### Issue: P99 latency exceeds SLA

**Diagnosis**:
```python
# Analyze latency metrics
import boto3
from datetime import datetime, timedelta

cloudwatch = boto3.client('cloudwatch')

response = cloudwatch.get_metric_statistics(
    Namespace='AWS/SageMaker',
    MetricName='ModelLatency',
    Dimensions=[{
        'Name': 'EndpointName',
        'Value': 'mistral-endpoint'
    }],
    StartTime=datetime.now() - timedelta(hours=1),
    EndTime=datetime.now(),
    Period=60,
    Statistics=['Average', 'Maximum', 'p99']
)

for datapoint in response['Datapoints']:
    print(f"Time: {datapoint['Timestamp']}, "
          f"Avg: {datapoint['Average']:.2f}ms, "
          f"Max: {datapoint['Maximum']:.2f}ms")
```

**Solutions**:

1. **Enable batching**:
```python
env = {
    'HF_MODEL_ID': 'mistralai/Mistral-7B-Instruct-v0.2',
    'MAX_BATCH_SIZE': '8',
    'BATCH_DELAY_MS': '50'  # Wait up to 50ms to form batch
}
```

2. **Optimize instance type**:
```python
# Use instances with more GPU memory
predictor.update_endpoint(
    endpoint_config_name='mistral-optimized-config',
    instance_type='ml.g5.12xlarge'  # vs ml.g5.2xlarge
)
```

3. **Implement caching** (see Performance Tuning section)

### 3. Out of Memory Errors

#### Issue: `CUDA out of memory`

**Symptoms**: Inference fails with OOM errors, particularly for large batches

**Solutions**:

1. **Reduce batch size**:
```python
env = {
    'MAX_BATCH_SIZE': '4',  # Reduce from 8
    'MAX_INPUT_LENGTH': '4096',  # Reduce context window
    'MAX_TOTAL_TOKENS': '4096'
}
```

2. **Enable model quantization**:
```python
env = {
    'HF_MODEL_QUANTIZE': 'gptq',  # Use quantized model
    'GPTQ_BITS': '4'
}
```

3. **Use larger instances**:
```python
# Upgrade to instance with more GPU memory
instance_type = 'ml.g5.12xlarge'  # 96GB GPU memory
# or
instance_type = 'ml.p4d.24xlarge'  # 320GB GPU memory
```

### 4. Bedrock Throttling

#### Issue: `ThrottlingException`

**Symptoms**: Requests fail with throttling errors during high load

**Solution**:
```python
# Implement exponential backoff
import time
import random
from botocore.exceptions import ClientError

def invoke_with_retry(bedrock_runtime, model_id, payload, max_retries=5):
    for attempt in range(max_retries):
        try:
            response = bedrock_runtime.invoke_model(
                modelId=model_id,
                body=json.dumps(payload)
            )
            return response
            
        except ClientError as e:
            if e.response['Error']['Code'] == 'ThrottlingException':
                if attempt < max_retries - 1:
                    wait_time = (2 ** attempt) + random.uniform(0, 1)
                    print(f"Throttled, retrying in {wait_time:.2f}s...")
                    time.sleep(wait_time)
                else:
                    raise
            else:
                raise
```

**Prevention**:
- Request quota increases for production workloads
- Implement request queuing and rate limiting
- Consider SageMaker for high-throughput workloads

### 5. Authentication Errors

#### Issue: `AccessDeniedException`

**Symptoms**: Unable to invoke model or access resources

**Diagnosis**:
```bash
# Check IAM permissions
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::account:role/YourRole \
  --action-names bedrock:InvokeModel \
  --resource-arns arn:aws:bedrock:*::foundation-model/mistral.*

# Check model access status
aws bedrock list-foundation-models \
  --region us-east-1 \
  --by-provider mistral
```

**Solution**:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "bedrock:InvokeModel",
      "bedrock:InvokeModelWithResponseStream"
    ],
    "Resource": "arn:aws:bedrock:*::foundation-model/mistral.*"
  }]
}
```

### 6. VPC Connectivity Issues

#### Issue: Endpoint cannot access model artifacts in S3

**Symptoms**: Model loading fails in VPC-isolated endpoints

**Solution**:
```bash
# Create VPC endpoint for S3
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-xxxxx \
  --service-name com.amazonaws.us-east-1.s3 \
  --route-table-ids rtb-xxxxx

# Create VPC endpoint for SageMaker Runtime
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-xxxxx \
  --vpc-endpoint-type Interface \
  --service-name com.amazonaws.us-east-1.sagemaker.runtime \
  --subnet-ids subnet-xxxxx subnet-yyyyy \
  --security-group-ids sg-xxxxx
```

### 7. Model Performance Degradation

#### Issue: Inference quality decreases over time

**Diagnosis**:
```python
# Enable data capture for analysis
predictor = model.deploy(
    initial_instance_count=1,
    instance_type='ml.g5.12xlarge',
    data_capture_config=DataCaptureConfig(
        enable_capture=True,
        sampling_percentage=100,
        destination_s3_uri='s3://bucket/data-capture/'
    )
)

# Analyze captured data
import pandas as pd

# Load captured data
df = pd.read_json('s3://bucket/data-capture/captured-data.jsonl', lines=True)

# Check for distribution shift
print(df['input_length'].describe())
print(df['output_quality_score'].describe())
```

**Solutions**:
- Monitor input/output distributions
- Implement model retraining pipeline
- Use Model Monitor for automated drift detection

### 8. Cold Start Latency

#### Issue: First request after scaling up is very slow

**Solutions**:

1. **Use provisioned concurrency** (Lambda + Bedrock):
```python
lambda_client = boto3.client('lambda')

lambda_client.put_provisioned_concurrency_config(
    FunctionName='mistral-inference',
    ProvisionedConcurrentExecutions=10
)
```

2. **Maintain minimum instance count**:
```python
# Set minimum instances > 0
client.put_scaling_policy(
    PolicyName='mistral-scaling',
    ServiceNamespace='sagemaker',
    ResourceId='endpoint/mistral-endpoint/variant/AllTraffic',
    ScalableDimension='sagemaker:variant:DesiredInstanceCount',
    TargetTrackingScalingPolicyConfiguration={
        'TargetValue': 1000,
        'PredefinedMetricSpecification': {
            'PredefinedMetricType': 'SageMakerVariantInvocationsPerInstance'
        }
    }
)

# Ensure MinCapacity > 0
client.register_scalable_target(
    ServiceNamespace='sagemaker',
    ResourceId='endpoint/mistral-endpoint/variant/AllTraffic',
    ScalableDimension='sagemaker:variant:DesiredInstanceCount',
    MinCapacity=2  # Always keep 2 instances warm
)
```

3. **Implement warming requests**:
```python
# Send periodic warming requests
import schedule
import time

def warm_endpoint():
    try:
        sagemaker_runtime.invoke_endpoint(
            EndpointName='mistral-endpoint',
            Body=json.dumps({'inputs': 'warmup'})
        )
    except:
        pass

# Warm every 5 minutes
schedule.every(5).minutes.do(warm_endpoint)

while True:
    schedule.run_pending()
    time.sleep(60)
```

### 9. Debugging Tools

```python
# Enable debug logging
import logging
import boto3

# Set boto3 logging level
boto3.set_stream_logger('', logging.DEBUG)

# Enable SageMaker container logs
import sagemaker
from sagemaker.huggingface import HuggingFaceModel

model = HuggingFaceModel(
    model_data='s3://bucket/model.tar.gz',
    role=role,
    env={
        'SAGEMAKER_PROGRAM': 'inference.py',
        'SAGEMAKER_SUBMIT_DIRECTORY': 's3://bucket/code/',
        'SAGEMAKER_ENABLE_CLOUDWATCH_METRICS': 'true',
        'SAGEMAKER_CONTAINER_LOG_LEVEL': '10'  # DEBUG level
    }
)
```

### 10. Support Resources

**AWS Support Channels**:
- AWS Support Cases: For production issues
- AWS Forums: Community support
- GitHub Issues: For open-source tooling issues

**Useful Commands**:
```bash
# Check endpoint status
aws sagemaker describe-endpoint --endpoint-name mistral-endpoint

# Get endpoint logs
aws logs tail /aws/sagemaker/Endpoints/mistral-endpoint --follow

# List recent endpoint updates
aws sagemaker list-endpoint-configs --name-contains mistral --sort-by CreationTime

# Check CloudWatch alarms
aws cloudwatch describe-alarms --alarm-name-prefix mistral
```

---

## Additional Resources

### Official Documentation

- [Amazon Bedrock User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/)
- [Amazon SageMaker Developer Guide](https://docs.aws.amazon.com/sagemaker/latest/dg/)
- [Mistral AI Documentation](https://docs.mistral.ai/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)

### Repository Notebooks

#### Deployment Guides
- **Bedrock**:
  - [Mistral with Bedrock Guardrails](../Deployment/Bedrock/mistral-bedrock-guardrails.ipynb)
  
- **Bedrock Marketplace**:
  - [Deploy Mistral NeMo from Marketplace](../Deployment/Bedrock%20Marketplace/Deploy-Mistral-NeMo-from-Bedrock-Marketplace-and-its-Capabilities.ipynb)
  - [Deploy Pixtral from Marketplace](../Deployment/Bedrock%20Marketplace/Deploy-Pixtral12B-from-Bedrock-Marketplace.ipynb)

- **SageMaker**:
  - [Mistral NeMo on SageMaker](../Deployment/SageMaker/Mistral-Nemo-Instruct-2407_deploy_sample.ipynb)
  - [Pixtral Real-time Inference](../Deployment/SageMaker/Pixtral-12b-LMI-SageMaker-realtime-inference.ipynb)
  - [Mistral Small 3 with LMI](../Deployment/SageMaker/mistral-small-3-1-LMI.ipynb)

- **EC2**:
  - [Pixtral on EC2](../Deployment/EC2/Pixtral-ec2-deploy+inf.ipynb)
  - [Mistral Small 3 on EC2](../Deployment/EC2/mistral-small-3-0-nxdi-guide.ipynb)

- **Custom Model Import**:
  - [Import Mistral NeMo to Bedrock CMI](../Deployment/CMI/Import_Mistral_NeMo_to_Bedrock_CMI.ipynb)

#### Model Capabilities
- [Mistral Large 2 Capabilities](../Mistral%20Large%202/Mistral_Large_2_Capabilities.ipynb)
- [Mistral Small 3 Overview](../Mistral%20Small%203/Mistral_small_3.ipynb)
- [Pixtral Capabilities](../Pixtral-samples/Pixtral_capabilities.ipynb)

### AWS Architecture Center

- [Machine Learning Lens - Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/welcome.html)
- [SageMaker Best Practices](https://docs.aws.amazon.com/sagemaker/latest/dg/best-practices.html)
- [Bedrock Security Best Practices](https://docs.aws.amazon.com/bedrock/latest/userguide/security-best-practices.html)

### Community Resources

- [AWS Machine Learning Blog](https://aws.amazon.com/blogs/machine-learning/)
- [Mistral AI Blog](https://mistral.ai/news/)
- [HuggingFace Documentation](https://huggingface.co/docs)

### Tools and Libraries

- **AWS SDK**: [Boto3 Documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)
- **SageMaker SDK**: [Python SDK Documentation](https://sagemaker.readthedocs.io/)
- **LangChain**: [LangChain Documentation](https://python.langchain.com/)
- **LlamaIndex**: [LlamaIndex Documentation](https://docs.llamaindex.ai/)

### Sample Cost Calculator

```python
# Estimate monthly costs for your workload
def calculate_monthly_cost():
    print("=== Mistral on AWS Cost Calculator ===\n")
    
    # Get user inputs
    deployment_type = input("Deployment type (bedrock/sagemaker/ec2): ").lower()
    requests_per_day = int(input("Expected requests per day: "))
    avg_input_tokens = int(input("Average input tokens per request: "))
    avg_output_tokens = int(input("Average output tokens per request: "))
    
    if deployment_type == 'bedrock':
        # Bedrock pricing (example for Mistral Large)
        input_cost_per_1k = 0.003
        output_cost_per_1k = 0.01
        
        monthly_cost = (requests_per_day * 30 * 
                       (avg_input_tokens * input_cost_per_1k / 1000 +
                        avg_output_tokens * output_cost_per_1k / 1000))
        
        print(f"\nEstimated monthly cost: ${monthly_cost:.2f}")
        
    elif deployment_type == 'sagemaker':
        instance_type = input("Instance type (e.g., ml.g5.12xlarge): ")
        
        # Example pricing
        pricing = {
            'ml.g5.2xlarge': 1.21,
            'ml.g5.12xlarge': 7.09,
            'ml.g5.48xlarge': 24.48
        }
        
        hourly_rate = pricing.get(instance_type, 7.09)
        monthly_cost = hourly_rate * 24 * 30
        
        print(f"\nEstimated monthly cost: ${monthly_cost:.2f}")
        print(f"Cost per request: ${monthly_cost / (requests_per_day * 30):.4f}")
        
    elif deployment_type == 'ec2':
        instance_type = input("Instance type (e.g., g5.12xlarge): ")
        
        # Example pricing (on-demand)
        pricing = {
            'g5.2xlarge': 1.21,
            'g5.12xlarge': 5.67,
            'p4d.24xlarge': 32.77
        }
        
        hourly_rate = pricing.get(instance_type, 5.67)
        monthly_cost = hourly_rate * 24 * 30
        
        print(f"\nEstimated monthly cost (on-demand): ${monthly_cost:.2f}")
        print(f"With 1-year RI (40% savings): ${monthly_cost * 0.6:.2f}")
        
    print("\nNote: Prices are approximate. Check AWS Pricing Calculator for accurate estimates.")

# Run calculator
if __name__ == '__main__':
    calculate_monthly_cost()
```

### Getting Help

For questions or issues with this guide:

1. **Check existing notebooks**: Review the deployment notebooks in this repository
2. **AWS Documentation**: Consult official AWS documentation for service-specific guidance
3. **Community Forums**: Ask questions in AWS forums or Stack Overflow
4. **AWS Support**: For production issues, open an AWS Support case

### Contributing

To contribute improvements to this guide:

1. Fork the repository
2. Create a feature branch
3. Submit a pull request with your changes
4. Follow the [contribution guidelines](../CONTRIBUTING.md)

---

## Summary

This guide has covered the complete production deployment lifecycle for Mistral models on AWS:

✅ **Prerequisites**: AWS account setup, IAM roles, and service quotas  
✅ **Security**: VPC isolation, encryption, IAM policies, and guardrails  
✅ **Architectures**: Real-time, batch, multi-model, and multi-region deployments  
✅ **Cost Optimization**: Right-sizing, auto-scaling, and reserved capacity  
✅ **Performance**: Optimization techniques, caching, and load testing  
✅ **Monitoring**: CloudWatch metrics, logs, alarms, and X-Ray tracing  
✅ **High Availability**: Multi-AZ/region deployments and disaster recovery  
✅ **CI/CD**: Automated testing, deployment pipelines, and rollback strategies  
✅ **Troubleshooting**: Common issues and debugging techniques  

### Next Steps

1. **Start with Bedrock** for quick prototyping and evaluation
2. **Move to SageMaker** when you need customization and control
3. **Consider EC2** for maximum performance optimization
4. **Implement monitoring** from day one
5. **Automate deployments** using CI/CD pipelines
6. **Plan for scale** with auto-scaling and multi-region architectures

### Best Practices Checklist

- [ ] Enable model access in AWS Bedrock
- [ ] Configure VPC isolation for production endpoints
- [ ] Implement IAM least privilege policies
- [ ] Set up CloudWatch alarms for critical metrics
- [ ] Enable data capture for model monitoring
- [ ] Configure auto-scaling based on load
- [ ] Implement caching for common queries
- [ ] Set up multi-AZ deployment for HA
- [ ] Create CI/CD pipeline for automated deployments
- [ ] Document runbooks for common issues
- [ ] Schedule regular DR drills
- [ ] Monitor costs and optimize instance usage

**Remember**: Start simple, monitor everything, and iterate based on real-world performance data.

---

*Last Updated: 2024*  
*AWS Services: Bedrock, SageMaker, EC2*  
*Mistral Models: All versions*

