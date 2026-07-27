# AWS Lambda & Serverless

## Overview
Lambda runs code in response to events without managing servers. You pay per invocation + duration. Core to modern serverless APIs, event-driven pipelines, and glue code between AWS services.

## Diagram

```mermaid
sequenceDiagram
    participant Client
    participant APIGW as API Gateway
    participant Lambda
    participant DDB as DynamoDB
    participant CW as CloudWatch Logs

    Client->>APIGW: POST /orders
    APIGW->>Lambda: Invoke (event payload)
    Lambda->>Lambda: Cold start? Init container
    Lambda->>DDB: PutItem
    DDB-->>Lambda: Success
    Lambda->>CW: Write logs
    Lambda-->>APIGW: Response (200)
    APIGW-->>Client: JSON response
```

## Key Concepts

- **Execution model**: event source → Lambda invokes handler function → returns response or writes to downstream service
- **Cold start vs warm start**: cold start = new execution environment provisioned (init phase runs); warm = container reused. Mitigate with Provisioned Concurrency
- **Concurrency**: Reserved concurrency (guarantee/limit capacity for a function), Provisioned concurrency (pre-warmed instances, no cold start)
- **Layers**: share code/dependencies across functions (e.g. a shared `requests` lib layer)
- **Invocation types**:
  - Synchronous (API Gateway, ALB) — caller waits for response
  - Asynchronous (S3, SNS) — Lambda queues internally, retries on failure, can route failures to a DLQ
  - Event source mapping (SQS, DynamoDB Streams, Kinesis) — Lambda polls the source
- **Timeout**: max 15 minutes — for longer workloads use Step Functions or ECS/Fargate
- **IAM execution role**: least-privilege role Lambda assumes — this is a common AppSec review point (overly broad `lambda-role` with `*` permissions)
- **VPC-attached Lambda**: needed to reach RDS/private resources, but adds ENI attach latency — use VPC endpoints when possible instead of NAT

## Example: Lambda with API Gateway (Terraform + Python)

```python
# handler.py
import json
import boto3

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('Orders')

def handler(event, context):
    body = json.loads(event['body'])
    table.put_item(Item={'orderId': body['orderId'], 'amount': body['amount']})
    return {
        'statusCode': 200,
        'body': json.dumps({'status': 'created'})
    }
```

```hcl
resource "aws_lambda_function" "create_order" {
  function_name = "create-order"
  runtime       = "python3.12"
  handler       = "handler.handler"
  filename      = "function.zip"
  role          = aws_iam_role.lambda_exec.arn
  timeout       = 10
  memory_size   = 256

  environment {
    variables = {
      TABLE_NAME = aws_dynamodb_table.orders.name
    }
  }
}

# Least-privilege policy — only what this function needs
resource "aws_iam_role_policy" "lambda_dynamo" {
  role = aws_iam_role.lambda_exec.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = ["dynamodb:PutItem"]
      Resource = aws_dynamodb_table.orders.arn
    }]
  })
}
```

## Common Pitfalls
- Giving Lambda's execution role `AdministratorAccess` "to make it work" — biggest AppSec finding in real audits
- Not setting a DLQ for async invocations → silent data loss on repeated failures
- Large deployment packages increasing cold start time — use layers, trim dependencies
- Attaching to VPC unnecessarily, adding latency

## Interview/Cert Notes
- Know event source mapping poll-based (SQS/DynamoDB Streams) vs push-based (S3/SNS) triggers
- Lambda@Edge vs CloudFront Functions: Edge = full Lambda runtime at edge, Functions = lightweight JS for simple header/URL rewrites
- Security Specialty: reviewing Lambda execution role permissions is a frequent scenario question
