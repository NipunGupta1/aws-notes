# Kinesis, Glue & Athena

## Overview
Streaming ingestion (Kinesis), serverless ETL (Glue), and serverless SQL querying over S3 (Athena) — the classic AWS data pipeline trio.

## Diagram

```mermaid
flowchart LR
    Source[App/IoT/Logs] -->|PutRecord| KDS[Kinesis Data Streams]
    KDS --> Lambda[Lambda Consumer]
    KDS --> Firehose[Kinesis Data Firehose]
    Firehose -->|batched, transformed| S3Raw[(S3 - Raw Data Lake)]
    S3Raw --> GlueCrawler[Glue Crawler]
    GlueCrawler -->|infers schema| GlueCatalog[Glue Data Catalog]
    GlueJob[Glue ETL Job] -->|transform| S3Curated[(S3 - Curated)]
    GlueCatalog --> Athena[Athena]
    Athena -->|SQL query| Analyst[Analyst/Dashboard]
```

## Key Concepts

### Kinesis
- **Data Streams**: real-time, ordered, replayable stream (shards determine throughput — 1MB/s in, 2MB/s out per shard); consumers include Lambda, KCL applications, Firehose
- **Data Firehose**: fully managed, near-real-time (buffered) delivery to S3/Redshift/OpenSearch — includes built-in format conversion (JSON→Parquet) and transformation via Lambda
- **Data Analytics**: run SQL or Flink directly against a stream for real-time aggregation
- Streams vs Firehose: Streams = full control, custom consumers, replay capability; Firehose = zero-ops delivery pipeline, no replay

### Glue
- **Crawlers**: scan S3/data sources, infer schema, populate the Glue Data Catalog automatically
- **Data Catalog**: central metadata store — shared by Athena, Redshift Spectrum, EMR
- **ETL Jobs**: Spark-based (Python/Scala) serverless transformation jobs, or Python Shell for lightweight scripts
- **Glue Studio**: visual ETL job builder

### Athena
- Serverless SQL query engine directly over S3 data (uses Presto/Trino under the hood)
- Pay per TB scanned — **partitioning and columnar formats (Parquet) drastically cut cost** by reducing bytes scanned
- No infrastructure to manage — point it at the Glue Catalog and query

## Example: Firehose → S3 → Glue Catalog → Athena query

```hcl
resource "aws_kinesis_firehose_delivery_stream" "logs_to_s3" {
  name        = "app-logs-firehose"
  destination = "extended_s3"

  extended_s3_configuration {
    role_arn   = aws_iam_role.firehose_role.arn
    bucket_arn = aws_s3_bucket.data_lake.arn
    prefix              = "logs/year=!{timestamp:yyyy}/month=!{timestamp:MM}/day=!{timestamp:dd}/"
    buffering_size       = 64
    buffering_interval   = 300

    data_format_conversion_configuration {
      enabled = true
      output_format_configuration {
        serializer { parquet_ser_de {} }
      }
    }
  }
}

resource "aws_glue_catalog_database" "logs_db" {
  name = "app_logs"
}

resource "aws_glue_crawler" "logs_crawler" {
  name          = "app-logs-crawler"
  database_name = aws_glue_catalog_database.logs_db.name
  role          = aws_iam_role.glue_role.arn
  schedule      = "cron(0 2 * * ? *)"  # daily at 2 AM
  s3_target { path = "s3://${aws_s3_bucket.data_lake.bucket}/logs/" }
}
```

```sql
-- Athena query - partition pruning keeps cost/scan size low
SELECT status_code, COUNT(*) as cnt
FROM app_logs.logs
WHERE year = '2026' AND month = '07' AND day = '27'
GROUP BY status_code
ORDER BY cnt DESC;
```

## Common Pitfalls
- Querying Athena over unpartitioned JSON at scale — expensive and slow; convert to partitioned Parquet
- Small Firehose buffer intervals creating too many tiny S3 files (bad for query performance) — tune buffering size/interval for your throughput
- Forgetting to re-run the Glue Crawler after schema changes — Athena queries fail or return stale columns
- Using Kinesis Data Streams when Firehose would be simpler (no custom consumer logic needed)

## Interview/Cert Notes
- Streams vs Firehose decision (replay/custom processing vs zero-ops delivery) is a common Data Analytics Specialty and SAA question
- Partitioning + columnar format = the standard answer to "how do you reduce Athena query cost"
