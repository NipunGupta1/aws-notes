# Disaster Recovery & Cost Optimization

## Overview
DR strategy selection and cost management are what separate "can deploy a service" from "can operate AWS at a senior level." Both are driven by explicit business requirements, not defaults.

## Diagram

```mermaid
flowchart TB
    subgraph Strategies["DR Strategies by Cost & Recovery Speed"]
        Backup["Backup & Restore<br/>RTO: hours, RPO: hours<br/>$ - cheapest"]
        PilotLight["Pilot Light<br/>RTO: 10s of min<br/>$$"]
        WarmStandby["Warm Standby<br/>RTO: minutes<br/>$$$"]
        MultiSite["Multi-Site Active/Active<br/>RTO: near-zero<br/>$$$$ - most expensive"]
    end
    Backup --> PilotLight --> WarmStandby --> MultiSite

    CostTool[AWS Cost Explorer] --> Budgets[AWS Budgets - alerts]
    CostTool --> TA[Trusted Advisor - recommendations]
    CO[Compute Optimizer] --> RightSizing[Right-sizing recommendations]
```

## Key Concepts

### DR Strategies (increasing cost & decreasing RTO/RPO)
1. **Backup & Restore**: snapshots/backups to another region, restore on demand. Cheapest, slowest recovery (hours)
2. **Pilot Light**: core infrastructure (e.g. DB) replicated and running minimally in DR region; rest scaled up only during failover
3. **Warm Standby**: full stack running at reduced capacity in DR region, scaled up on failover — faster RTO, higher steady-state cost
4. **Multi-Site Active/Active**: full production capacity live in multiple regions simultaneously, Route 53 routes traffic to both — near-zero RTO, highest cost and complexity

- **RTO (Recovery Time Objective)**: how long can the system be down
- **RPO (Recovery Point Objective)**: how much data loss is acceptable (time since last backup/replication)
- These two numbers, driven by the business (fintech typically demands low RPO for transaction data), determine which strategy is justified

### Cost Optimization Tools
- **Cost Explorer**: visualize spend trends, forecast, filter by tag/service
- **AWS Budgets**: proactive alerts when spend/usage crosses a threshold
- **Trusted Advisor**: checks across cost, performance, security, fault tolerance, service limits — flags idle load balancers, underutilized EC2, unattached EBS volumes
- **Compute Optimizer**: ML-based right-sizing recommendations for EC2/EBS/Lambda based on actual utilization
- **Savings Plans vs Reserved Instances**: Savings Plans are more flexible (apply across instance families/regions), RIs are more rigid but sometimes cheaper for very stable workloads
- **S3 Storage Lens**: organization-wide visibility into storage usage/cost patterns

## Example: DR strategy decision + budget alert (Terraform)

```hcl
# Pilot Light pattern: Aurora Global Database keeps DR region's DB warm
resource "aws_rds_global_cluster" "global_db" {
  global_cluster_identifier = "app-global"
  engine                     = "aurora-postgresql"
}
# Primary cluster in ap-south-1, secondary (read-only, promotable) in a DR region
# On failover: promote secondary, redirect Route 53 to DR region's endpoint

resource "aws_budgets_budget" "monthly" {
  name         = "monthly-total-spend"
  budget_type  = "COST"
  limit_amount = "500"
  limit_unit   = "USD"
  time_unit    = "MONTHLY"

  notification {
    comparison_operator        = "GREATER_THAN"
    threshold                   = 80
    threshold_type               = "PERCENTAGE"
    notification_type            = "ACTUAL"
    subscriber_email_addresses  = ["alerts@example.com"]
  }
}
```

## Decision Framework

| Business requirement | Strategy |
|---|---|
| "We can tolerate a few hours downtime, rare disaster" | Backup & Restore |
| "Need to be back in ~15-30 min, cost-conscious" | Pilot Light |
| "Need to be back in a few minutes" | Warm Standby |
| "Zero downtime tolerance, global user base" | Multi-Site Active/Active |

## Common Pitfalls
- Choosing Multi-Site Active/Active by default "to be safe" without a real business requirement — massively overpays for unnecessary RTO
- Never testing the DR failover — an untested DR plan is a hypothesis, not a plan
- Ignoring Trusted Advisor's free-tier cost checks — idle/orphaned resources (unattached EBS volumes, idle load balancers) are common silent cost leaks
- Reserved Instances purchased for workloads that later change instance family, losing the discount

## Interview/Cert Notes
- The 4 DR strategies (Backup & Restore → Pilot Light → Warm Standby → Multi-Site) and their RTO/RPO/cost tradeoffs are one of the most frequently tested SAA Professional topics
- Being able to map a *business* requirement to the *right* (not the fanciest) DR strategy is what distinguishes senior architects — good framing for "describe a tradeoff you made" interview questions
