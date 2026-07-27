# RDS (Relational Database Service)

## Overview
Managed relational databases (MySQL, PostgreSQL, MariaDB, SQL Server, Oracle, Aurora). AWS handles patching, backups, and failover.

## Diagram

```mermaid
flowchart TB
    App[Application] -->|writes| Primary[(Primary DB - AZ-a)]
    Primary -->|Sync replication| Standby[(Standby DB - AZ-b)]
    Primary -->|Async replication| Replica1[(Read Replica - AZ-c)]
    App -->|reads| Replica1
    Primary -->|Automated backup| S3Backup[(S3 - Backups/Snapshots)]
    Failover{{Failover triggered}} -.promotes.-> Standby
```

## Key Concepts

- **Multi-AZ**: synchronous standby replica in a different AZ for HA — automatic failover (60-120s), NOT for read scaling (standby isn't queryable)
- **Read Replicas**: asynchronous, can be cross-region, used for read scaling and can be promoted to standalone in a DR scenario
- **Aurora**: AWS's MySQL/PostgreSQL-compatible engine — storage auto-scales to 128TB, 6-way replication across 3 AZs, up to 15 read replicas with faster replica lag than standard RDS
- **Parameter Groups**: engine configuration (e.g. `max_connections`)
- **Option Groups**: engine features (e.g. Oracle TDE)
- **Backups**: automated (point-in-time recovery, up to 35 days retention) vs manual snapshots (kept until deleted)
- **Encryption**: enable at creation time — can't encrypt an existing unencrypted instance in place (must snapshot → copy encrypted → restore)
- **Performance Insights**: built-in query-level performance monitoring

## Example: Multi-AZ RDS with encryption (Terraform)

```hcl
resource "aws_db_instance" "primary" {
  identifier              = "fintech-db"
  engine                  = "postgres"
  engine_version          = "16.3"
  instance_class          = "db.r6g.large"
  allocated_storage       = 100
  storage_type            = "gp3"
  multi_az                = true
  db_subnet_group_name    = aws_db_subnet_group.private.name
  vpc_security_group_ids  = [aws_security_group.db_sg.id]

  storage_encrypted = true
  kms_key_id         = aws_kms_key.rds_key.arn

  backup_retention_period = 7
  deletion_protection     = true
  skip_final_snapshot     = false

  manage_master_user_password = true  # RDS-managed via Secrets Manager, no plaintext password
}

resource "aws_db_instance" "read_replica" {
  identifier          = "fintech-db-replica"
  replicate_source_db = aws_db_instance.primary.identifier
  instance_class       = "db.r6g.large"
}
```

## Common Pitfalls
- Confusing Multi-AZ (HA, no read traffic) with Read Replicas (read scaling, not automatic failover target by default)
- Not enabling `deletion_protection` on production databases
- Storing DB credentials in application env vars/code instead of Secrets Manager with rotation
- Underestimating IOPS needs — gp3 baseline may bottleneck OLTP workloads under load

## Interview/Cert Notes
- "Need automatic failover with zero data loss" → Multi-AZ. "Need to scale read-heavy workload" → Read Replicas
- Aurora Global Database for cross-region DR with <1s replication lag is an advanced/Security Specialty-adjacent DR topic
- Security Specialty: RDS encryption-at-rest can't be toggled post-creation — must snapshot/restore
