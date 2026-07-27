# AWS Well-Architected Framework

## Overview
The mental model AWS uses (and expects senior/advanced engineers to use) for evaluating architecture decisions. This is what "advanced mastery" is actually measured against beyond individual service knowledge — ties every prior topic together.

## Diagram

```mermaid
flowchart TB
    WA[Well-Architected Framework] --> P1[Operational Excellence]
    WA --> P2[Security]
    WA --> P3[Reliability]
    WA --> P4[Performance Efficiency]
    WA --> P5[Cost Optimization]
    WA --> P6[Sustainability]

    P1 --> P1a[IaC, runbooks, observability]
    P2 --> P2a[Least privilege, defense in depth, encryption]
    P3 --> P3a[Multi-AZ, auto-recovery, backups, DR]
    P4 --> P4a[Right-sizing, caching, serverless where fits]
    P5 --> P5a[Reserved/Spot, unused resource cleanup]
    P6 --> P6a[Efficient resource utilization]
```

## The Six Pillars

### 1. Operational Excellence
- Infrastructure as Code (no manual console changes in prod)
- Runbooks for common failure scenarios, game days to test them
- Observability: metrics, logs, traces (CloudWatch, X-Ray) tied to business KPIs, not just infra metrics

### 2. Security
- Identity: least privilege (IAM), strong auth (MFA, federated identity)
- Detective controls: GuardDuty, Security Hub, Config, CloudTrail (see `05-security-identity`)
- Infrastructure protection: VPC segmentation, WAF/Shield, Security Groups/NACLs
- Data protection: encryption at rest (KMS) and in transit (TLS everywhere), classification (Macie)
- Incident response: pre-built runbooks, isolated forensics account, automated containment

### 3. Reliability
- Multi-AZ by default for anything stateful
- Auto-scaling + self-healing (ASG health checks, ECS service auto-recovery)
- Backup/restore tested regularly (a backup you haven't restored isn't a backup)
- **RTO (Recovery Time Objective)** and **RPO (Recovery Point Objective)** drive DR strategy choice (see `disaster-recovery-cost.md`)

### 4. Performance Efficiency
- Choose the right compute/storage/database for the access pattern (this entire repo is largely about building that judgment)
- Caching layers (CloudFront, ElastiCache, DAX) to reduce load on primary systems
- Serverless-first for spiky/unpredictable workloads to avoid over-provisioning

### 5. Cost Optimization
- Right-sizing via Compute Optimizer recommendations
- Reserved Instances/Savings Plans for steady-state workloads, Spot for fault-tolerant/batch workloads
- Tagging strategy for cost allocation and unused-resource identification
- S3 lifecycle policies moving cold data to cheaper tiers automatically

### 6. Sustainability
- Newer pillar — favor managed/serverless services (AWS optimizes utilization at scale better than self-managed idle capacity), right-size to avoid waste, choose regions with lower carbon intensity where compliance allows

## Example: Well-Architected review checklist (practical use)

```markdown
## Quick WA Review — Threat Intelligence Dashboard (example)

- [ ] Operational Excellence: Is infra deployed via Terraform/CFN, or manual console clicks?
- [ ] Security: Are RDS/Redis/S3 encrypted? Is IAM least-privilege per service?
- [ ] Reliability: Is RDS Multi-AZ? Is there a tested backup/restore runbook?
- [ ] Performance: Is Redis caching hot IOC lookups instead of hitting Postgres every time?
- [ ] Cost: Are dev/staging resources scheduled to shut down outside working hours?
- [ ] Sustainability: Could a Fargate/serverless component replace an always-on EC2 instance?
```

## Common Pitfalls
- Treating "Well-Architected" as an exam topic instead of an actual design review habit — senior engineers run informal WA reviews on real projects
- Optimizing one pillar at the expense of all others without acknowledging the tradeoff (e.g. maximizing cost savings by removing Multi-AZ — that's a Reliability tradeoff, state it explicitly)
- Skipping the Security pillar review because "we'll add security later"

## Interview/Cert Notes
- Solutions Architect Professional exam scenarios are essentially Well-Architected tradeoff questions in disguise
- "Walk me through a Well-Architected review of a system you built" is a strong answer format for system-design interviews — use it to talk about your own portfolio projects (PR Risk Gate, Threat Intelligence Dashboard, Nexus)
