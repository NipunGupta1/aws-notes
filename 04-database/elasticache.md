# ElastiCache (Redis / Memcached)

## Overview
Managed in-memory caching. Given your existing Redis experience (threat scoring, Call of SSH), this maps directly — ElastiCache is just managed Redis/Memcached with AWS operational wrapper.

## Diagram

```mermaid
flowchart LR
    App[Application] -->|cache-aside read| Cache[(ElastiCache Redis Cluster)]
    Cache -->|miss| RDS[(RDS - source of truth)]
    App -->|write-through| RDS
    App -->|invalidate/update| Cache
    Cache --> Replica[(Redis Replica - AZ-b)]
```

## Key Concepts

- **Redis vs Memcached**: Redis supports rich data types (sorted sets, hashes, pub/sub, streams), persistence, replication, and clustering; Memcached is simpler, multi-threaded, pure cache-only, no persistence
- **Cluster Mode**: Disabled (single shard, one primary + replicas) vs Enabled (data sharded across multiple shards, higher scale/throughput)
- **Replication Group**: primary + read replicas for HA and read scaling, automatic failover with Multi-AZ enabled
- **Caching patterns**:
  - Cache-aside (lazy loading): app checks cache, on miss reads DB and populates cache
  - Write-through: app writes to cache and DB together
  - TTL-based eviction to prevent stale data
- **Redis persistence**: RDB snapshots (point-in-time) and/or AOF (append-only file) for durability if used as more than pure cache
- **Global Datastore**: cross-region replication for Redis, useful for global low-latency reads

## Example: Redis replication group (Terraform)

```hcl
resource "aws_elasticache_replication_group" "redis" {
  replication_group_id       = "threat-scoring-cache"
  description                 = "Redis for threat score caching"
  node_type                   = "cache.r6g.large"
  num_cache_clusters           = 2
  engine                       = "redis"
  engine_version                = "7.1"
  automatic_failover_enabled  = true
  multi_az_enabled            = true

  at_rest_encryption_enabled = true
  transit_encryption_enabled = true
  auth_token                  = var.redis_auth_token  # Redis AUTH, required with transit encryption

  subnet_group_name  = aws_elasticache_subnet_group.private.name
  security_group_ids = [aws_security_group.redis_sg.id]
}
```

```python
import redis
r = redis.Redis(host='threat-scoring-cache.xxxx.cache.amazonaws.com', port=6379,
                 ssl=True, password=AUTH_TOKEN)

def get_threat_score(ip):
    cached = r.get(f"score:{ip}")
    if cached:
        return float(cached)
    score = compute_score_from_db(ip)  # fallback to source of truth
    r.setex(f"score:{ip}", 300, score)  # cache 5 min
    return score
```

## Common Pitfalls
- Not enabling transit/at-rest encryption for sensitive cached data (e.g. session tokens, PII)
- Treating cache as a durable data store without persistence configured
- Skipping `automatic_failover_enabled` — a single-node cache is a single point of failure in production
- Not setting eviction policy (`maxmemory-policy`) — default can cause unexpected write failures when memory is full

## Interview/Cert Notes
- Cache-aside vs write-through tradeoffs is a common systems-design interview question
- Cluster Mode Enabled vs Disabled choice based on dataset size / throughput needs
- Security Specialty: encryption in transit requires Redis AUTH token — know this pairing
