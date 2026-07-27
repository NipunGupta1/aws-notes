# DynamoDB

## Overview
Fully managed, serverless NoSQL key-value/document database. Single-digit millisecond latency at any scale. Core to serverless architectures.

## Diagram

```mermaid
flowchart TB
    App[Application] -->|Query by PK| Table[(DynamoDB Table<br/>PK: userId, SK: orderId)]
    Table -->|GSI| GSI1[(GSI: status-index)]
    Table -->|Stream| Stream[DynamoDB Stream]
    Stream --> Lambda[Lambda: process change]
    App -.hot reads.-> DAX[DAX Cache]
    DAX --> Table
```

## Key Concepts

- **Primary Key**: Partition Key (PK) alone, or PK + Sort Key (SK) composite — determines physical partitioning
- **Partition design is everything**: choose a PK with high cardinality to avoid "hot partitions" (e.g. don't use `status` as PK if 90% of items are `status=active`)
- **GSI (Global Secondary Index)**: different PK/SK than base table, eventually consistent, enables alternate query patterns
- **LSI (Local Secondary Index)**: same PK as base table, different SK, must be created at table creation time, strongly consistent option available
- **Capacity modes**: On-Demand (pay per request, auto-scales) vs Provisioned (set RCU/WCU, cheaper at predictable steady load, use Auto Scaling)
- **DynamoDB Streams**: change data capture — feeds Lambda for event-driven processing (audit logs, replication, search index updates)
- **DAX**: in-memory cache layer, microsecond reads, transparent to app code (drop-in client)
- **Single-table design**: a common advanced pattern — model multiple entity types in one table using PK/SK prefixes to minimize round-trips (contrasts with relational normalization)
- **Consistency**: eventually consistent reads (default, cheaper) vs strongly consistent reads (explicit flag)

## Example: Table with GSI + Stream (Terraform)

```hcl
resource "aws_dynamodb_table" "orders" {
  name         = "Orders"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "userId"
  range_key    = "orderId"

  attribute { name = "userId"; type = "S" }
  attribute { name = "orderId"; type = "S" }
  attribute { name = "status"; type = "S" }

  global_secondary_index {
    name            = "status-index"
    hash_key        = "status"
    projection_type = "ALL"
  }

  stream_enabled   = true
  stream_view_type = "NEW_AND_OLD_IMAGES"

  point_in_time_recovery { enabled = true }

  server_side_encryption { enabled = true }
}
```

```python
import boto3
table = boto3.resource('dynamodb').Table('Orders')

# Query all orders for a user (efficient - uses partition key)
resp = table.query(KeyConditionExpression=Key('userId').eq('u123'))

# Query via GSI for all orders with a given status
resp = table.query(
    IndexName='status-index',
    KeyConditionExpression=Key('status').eq('pending')
)
```

## Common Pitfalls
- Designing PK around low-cardinality attributes → hot partition throttling
- Using `Scan` instead of `Query` in production code paths — Scan reads the whole table, expensive and slow
- Not enabling Point-in-Time Recovery on tables holding critical data
- Treating GSIs as strongly consistent by default (they're eventually consistent unless explicitly configured otherwise on base table reads)

## Interview/Cert Notes
- Single-table design vs multi-table is a favorite "advanced NoSQL" interview discussion — be ready to explain tradeoffs
- On-Demand vs Provisioned capacity choice based on traffic predictability is a common SAA scenario
- DynamoDB Streams + Lambda = classic event-driven architecture building block, ties into your GenAI/RAG interests for indexing pipelines
