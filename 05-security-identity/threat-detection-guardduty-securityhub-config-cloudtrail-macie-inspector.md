# Threat Detection & Compliance: GuardDuty, Security Hub, Config, CloudTrail, Macie, Inspector

## Overview
This is the "advanced security" cluster that maps directly to your target roles (AppSec/security engineering, fintech). These services form AWS's native detection-and-response stack.

## Diagram

```mermaid
flowchart TB
    CT[CloudTrail<br/>API activity log] --> GD[GuardDuty<br/>Threat detection]
    VPCFlow[VPC Flow Logs] --> GD
    DNSLogs[DNS Logs] --> GD
    GD -->|findings| SH[Security Hub<br/>Central findings dashboard]
    Config[AWS Config<br/>Resource compliance] -->|findings| SH
    Inspector[Inspector<br/>Vuln scanning EC2/ECR/Lambda] -->|findings| SH
    Macie[Macie<br/>S3 sensitive data discovery] -->|findings| SH
    SH -->|EventBridge rule| Lambda[Lambda: auto-remediate]
    SH -->|alert| SNS[SNS -> Slack/PagerDuty]
```

## Key Concepts

### CloudTrail
- Records every API call (who, what, when, from where) across the account/org
- **Management events** (control plane, e.g. CreateBucket) vs **Data events** (e.g. S3 GetObject, Lambda Invoke — high volume, cost more, off by default)
- Org trails aggregate logs from all member accounts to one S3 bucket — foundational for centralized audit
- Log file integrity validation detects tampering

### GuardDuty
- ML/threat-intel based detection using CloudTrail, VPC Flow Logs, DNS logs, and (optionally) EKS audit logs, S3 data events, RDS login activity
- Finding types: reconnaissance, instance compromise (e.g. crypto-mining), account compromise (e.g. impossible-travel API calls), S3 exfiltration
- No infrastructure to deploy — enable at account/org level

### Security Hub
- Aggregates findings from GuardDuty, Inspector, Macie, Config, and third-party tools into one place
- **Security standards**: CIS AWS Foundations Benchmark, AWS Foundational Security Best Practices, PCI DSS — auto-checks compliance posture (PCI DSS is directly relevant to fintech)
- Can trigger automated remediation via EventBridge → Lambda/SSM Automation

### AWS Config
- Records configuration state + changes of resources over time
- **Config Rules**: managed (e.g. `s3-bucket-public-read-prohibited`) or custom (Lambda-backed) — evaluate compliance continuously
- Powers "what changed and when" investigations and drift detection

### Macie
- ML-based discovery of sensitive data (PII, credentials, financial data) in S3 — directly relevant to fintech data governance
- Generates findings for buckets containing e.g. credit card numbers, SSNs

### Inspector
- Automated vulnerability scanning for EC2 (via SSM agent), ECR container images, and Lambda functions
- Continuous scanning — rescans automatically when new CVEs are published, not just on deploy

## Example: Enable GuardDuty + Security Hub + auto-remediation (Terraform)

```hcl
resource "aws_guardduty_detector" "main" {
  enable = true
  datasources {
    s3_logs { enable = true }
    kubernetes { audit_logs { enable = true } }
  }
}

resource "aws_securityhub_account" "main" {}

resource "aws_securityhub_standards_subscription" "cis" {
  standards_arn = "arn:aws:securityhub:ap-south-1::standards/cis-aws-foundations-benchmark/v/1.4.0"
}

# EventBridge rule: auto-remediate public S3 buckets found by Config
resource "aws_cloudwatch_event_rule" "public_bucket_finding" {
  event_pattern = jsonencode({
    source      = ["aws.config"]
    detail-type = ["Config Rules Compliance Change"]
    detail = {
      configRuleName = ["s3-bucket-public-read-prohibited"]
      newEvaluationResult = { complianceType = ["NON_COMPLIANT"] }
    }
  })
}

resource "aws_cloudwatch_event_target" "remediate" {
  rule = aws_cloudwatch_event_rule.public_bucket_finding.name
  arn  = aws_lambda_function.block_public_access.arn
}
```

## Common Pitfalls
- Enabling GuardDuty/Security Hub but never routing findings anywhere actionable (alert fatigue = ignored dashboard)
- Turning on CloudTrail data events for every S3 bucket without cost awareness — can get very expensive at scale
- Config rules checked but no auto-remediation — drift re-occurs constantly
- Treating Macie as a one-time scan instead of continuous monitoring for new sensitive data

## Interview/Cert Notes
- This cluster is the heart of the Security Specialty exam's "detective controls" domain
- Be ready to describe an end-to-end detection→response pipeline (GuardDuty finding → EventBridge → Lambda → auto-isolate instance via SG change) — great portfolio talking point tying into your Call of SSH / Threat Intelligence Dashboard projects
- PCI DSS relevance: know that Security Hub's PCI DSS standard maps controls to fintech compliance requirements
