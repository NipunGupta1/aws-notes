# SNS, SQS & EventBridge

## Overview
Decoupling and async messaging primitives — the backbone of event-driven architectures.

## Diagram

```mermaid
flowchart LR
    Producer[Producer Service] -->|Publish| Topic[SNS Topic]
    Topic --> Q1[SQS Queue: Email Service]
    Topic --> Q2[SQS Queue: Analytics Service]
    Topic --> Lambda1[Lambda: Notification]
    Q1 --> Consumer1[Email Worker]
    Q2 --> Consumer2[Analytics Worker]
    Q1 -.on failure.-> DLQ[Dead Letter Queue]

    App[Application Events] --> EB[EventBridge Bus]
    EB -->|rule: order.created| StepFn[Step Functions]
    EB -->|rule: user.signup| Lambda2[Lambda]
    ThirdParty[3rd-party SaaS] -.partner event source.-> EB
```

## Key Concepts

### SNS (Simple Notification Service)
- Pub/sub — one message fans out to many subscribers (SQS, Lambda, email, SMS, HTTP webhook)
- **Fan-out pattern**: SNS topic → multiple SQS queues, each consumed independently by a different service
- FIFO topics available for strict ordering + exactly-once delivery to FIFO SQS queues

### SQS (Simple Queue Service)
- Point-to-point queue — one message consumed by one consumer (within a queue)
- **Standard queue**: at-least-once delivery, best-effort ordering, nearly unlimited throughput
- **FIFO queue**: exactly-once processing, strict ordering, throughput capped (3000 msg/sec with batching)
- **Visibility timeout**: how long a message is hidden from other consumers after being received — must exceed your processing time or you get duplicate processing
- **Dead Letter Queue (DLQ)**: after N failed processing attempts (`maxReceiveCount`), message moves to DLQ for investigation instead of looping forever
- **Long polling**: reduces empty responses/cost vs short polling

### EventBridge
- Event bus for routing structured events based on content-matching rules (more flexible than SNS's topic-based fan-out)
- **Event pattern matching**: route based on JSON structure/fields, not just topic subscription
- **Schema Registry**: auto-discovers and versions event schemas
- **Partner event sources**: ingest events directly from SaaS vendors (e.g. Datadog, PagerDuty) without custom webhooks
- **Scheduler**: replaces old CloudWatch Events cron use case with more flexible one-time/recurring schedules

## Example: SNS fan-out to SQS with DLQ (Terraform)

```hcl
resource "aws_sns_topic" "order_events" {
  name = "order-events"
}

resource "aws_sqs_queue" "email_dlq" {
  name = "email-service-dlq"
}

resource "aws_sqs_queue" "email_queue" {
  name                       = "email-service-queue"
  visibility_timeout_seconds = 60
  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.email_dlq.arn
    maxReceiveCount      = 3
  })
}

resource "aws_sns_topic_subscription" "email_sub" {
  topic_arn = aws_sns_topic.order_events.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.email_queue.arn
}

# Allow SNS to send to this SQS queue
resource "aws_sqs_queue_policy" "allow_sns" {
  queue_url = aws_sqs_queue.email_queue.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "sns.amazonaws.com" }
      Action    = "sqs:SendMessage"
      Resource  = aws_sqs_queue.email_queue.arn
      Condition = { ArnEquals = { "aws:SourceArn" = aws_sns_topic.order_events.arn } }
    }]
  })
}
```

## Common Pitfalls
- Setting visibility timeout shorter than actual processing time → duplicate processing
- No DLQ configured → poison-pill messages loop forever, consuming throughput
- Using Standard SQS when strict ordering is a business requirement (needed FIFO from the start)
- Using SNS alone (no SQS buffer) for a slow/unreliable downstream consumer — messages can be lost if the consumer is HTTP and briefly down

## Interview/Cert Notes
- "Decouple two services with guaranteed delivery even if consumer is briefly down" → SQS between them
- SNS fan-out vs EventBridge rule routing: EventBridge is the more modern, flexible choice for content-based routing across many event types
- Idempotent consumer design (handling at-least-once delivery safely) is a favorite systems-design interview follow-up
