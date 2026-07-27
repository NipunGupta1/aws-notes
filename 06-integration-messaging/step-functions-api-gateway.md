# Step Functions & API Gateway

## Overview
Step Functions orchestrates multi-step workflows (visual state machines); API Gateway is the front door for REST/HTTP/WebSocket APIs backed by Lambda, HTTP endpoints, or other AWS services.

## Diagram

```mermaid
flowchart TB
    Client[Client] -->|HTTPS| APIGW[API Gateway]
    APIGW -->|Authorizer| Cognito[Cognito/Lambda Authorizer]
    APIGW -->|Invoke| Lambda[Lambda: Start Workflow]
    Lambda --> SF[Step Functions State Machine]
    SF --> S1[State: Validate Order]
    S1 --> S2{Choice: Fraud Check}
    S2 -->|pass| S3[State: Charge Payment]
    S2 -->|fail| S4[State: Reject + Notify]
    S3 --> S5[State: Fulfill Order]
    S3 -.on error.-> Retry[Retry/Catch block]
```

## Key Concepts

### Step Functions
- **State machine types**: Standard (long-running up to 1 year, exactly-once, full execution history, good for auditable business workflows) vs Express (high-volume, short-duration, at-least-once, cheaper — good for streaming/IoT-scale event processing)
- **States**: Task (invoke Lambda/service), Choice (branching logic), Parallel, Map (iterate over a list, run in parallel), Wait, Pass, Succeed/Fail
- **Error handling**: `Retry` (with backoff) and `Catch` blocks defined per state — critical for resilient financial workflows
- **Direct service integrations**: can call DynamoDB, SNS, SQS, ECS directly without a Lambda wrapper (reduces cost + cold starts)

### API Gateway
- **REST API** (full-featured: request validation, API keys, usage plans, caching) vs **HTTP API** (cheaper, faster, simpler — most new projects choose this unless needing REST-only features) vs **WebSocket API** (persistent connections, e.g. chat/real-time dashboards)
- **Authorizers**: Cognito User Pool authorizer (validates JWT), Lambda authorizer (custom logic, e.g. API key + IP allowlist), IAM authorizer (SigV4)
- **Throttling**: account-level and per-method rate/burst limits — protects backend from overload
- **Usage Plans + API Keys**: for metering/rate-limiting external API consumers (e.g. a paid API product)
- **Stages + Canary deployments**: gradual rollout of new API versions with traffic shifting

## Example: Step Functions state machine (ASL) + API Gateway trigger

```json
{
  "Comment": "Order processing workflow",
  "StartAt": "ValidateOrder",
  "States": {
    "ValidateOrder": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:ap-south-1:123456789012:function:validateOrder",
      "Next": "FraudCheck",
      "Retry": [{ "ErrorEquals": ["States.TaskFailed"], "IntervalSeconds": 2, "MaxAttempts": 3, "BackoffRate": 2.0 }]
    },
    "FraudCheck": {
      "Type": "Choice",
      "Choices": [
        { "Variable": "$.fraudScore", "NumericLessThan": 0.5, "Next": "ChargePayment" }
      ],
      "Default": "RejectOrder"
    },
    "ChargePayment": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": { "FunctionName": "chargePayment", "Payload.$": "$" },
      "Catch": [{ "ErrorEquals": ["States.ALL"], "Next": "RejectOrder" }],
      "Next": "FulfillOrder"
    },
    "FulfillOrder": { "Type": "Task", "Resource": "arn:aws:lambda:...:fulfillOrder", "End": true },
    "RejectOrder": { "Type": "Task", "Resource": "arn:aws:lambda:...:rejectOrder", "End": true }
  }
}
```

```hcl
resource "aws_apigatewayv2_api" "http_api" {
  name          = "orders-api"
  protocol_type = "HTTP"
}

resource "aws_apigatewayv2_authorizer" "cognito" {
  api_id           = aws_apigatewayv2_api.http_api.id
  authorizer_type  = "JWT"
  identity_sources = ["$request.header.Authorization"]
  jwt_configuration {
    audience = [aws_cognito_user_pool_client.client.id]
    issuer   = "https://cognito-idp.ap-south-1.amazonaws.com/${aws_cognito_user_pool.pool.id}"
  }
}
```

## Common Pitfalls
- Using Standard workflows for high-volume, short, non-auditable tasks (Express is cheaper and faster there)
- Not defining Retry/Catch on financial-transaction states — a transient failure without retry can leave a workflow stuck mid-transaction
- Skipping request validation at API Gateway, pushing all validation into Lambda (wastes invocations on malformed requests)
- REST API when HTTP API would suffice — REST APIs cost more and add latency for use cases that don't need their extra features

## Interview/Cert Notes
- Standard vs Express Step Functions is a common "which orchestration pattern" scenario question
- API Gateway authorizer types (Cognito/Lambda/IAM) is frequently tested alongside IAM/Cognito knowledge
- Step Functions is a strong differentiator to mention for fintech-style auditable transaction workflows in your portfolio
