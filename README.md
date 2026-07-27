# AWS Mastery Notes

Complete, structured notes for mastering AWS from foundations to advanced/security specialty level. Built for hands-on learners — every file has a diagram, core concepts, and a runnable example (CLI / Terraform / CloudFormation).

## How to use this repo
- Read folders in numeric order (01 → 09) if you're starting from scratch
- If you already know compute/storage/networking, jump straight to `05-security-identity` and `09-advanced-architecture`
- Every `.md` file follows the same template: **Overview → Diagram → Key Concepts → Example → Common Pitfalls → Interview/Cert Notes**

## Structure

| Folder | Topics |
|---|---|
| `01-compute` | EC2, Auto Scaling, Elastic Beanstalk, Lambda, ECS/ECR, EKS/Fargate |
| `02-storage` | S3, EBS, EFS |
| `03-networking` | VPC, Route 53, CloudFront, ELB (ALB/NLB), Transit Gateway, PrivateLink |
| `04-database` | RDS, DynamoDB, ElastiCache |
| `05-security-identity` | IAM, KMS, Secrets Manager, Cognito, GuardDuty, Security Hub, Config, CloudTrail, Macie, Inspector, WAF, Shield, Network Firewall |
| `06-integration-messaging` | SNS, SQS, EventBridge, Step Functions, API Gateway |
| `07-devops-iac` | CloudFormation, CodePipeline/CodeBuild/CodeDeploy, Systems Manager, CloudWatch |
| `08-data-analytics` | Kinesis, Glue, Athena, OpenSearch, Bedrock |
| `09-advanced-architecture` | Organizations/Control Tower, Well-Architected Framework, DR & Cost |

## Suggested Learning Path (6-8 weeks)

```mermaid
gantt
    title AWS Mastery Roadmap
    dateFormat  YYYY-MM-DD
    section Foundations
    EC2 + VPC + S3 + IAM        :a1, 2026-08-01, 14d
    section Core Services
    RDS/DynamoDB + Lambda + API GW :a2, after a1, 10d
    section Security (differentiator)
    GuardDuty/SecurityHub/Config/WAF/KMS :a3, after a2, 10d
    section IaC & CI/CD
    CloudFormation + CodePipeline :a4, after a3, 10d
    section Containers
    ECS/EKS                     :a5, after a4, 14d
    section Synthesis
    Well-Architected + DR + Cost :a6, after a5, 7d
```

## Certification Mapping
- **Solutions Architect Associate/Professional** → covers 01, 02, 03, 04, 07, 09
- **Security Specialty** (recommended for your fintech/AppSec track) → covers 05 fully + IAM deep-dive + incident response patterns
- **DevOps Engineer Professional** → covers 07 fully + 01 (containers) + CI/CD

## Portfolio Tie-ins
Use these notes alongside actual projects:
- Deploy **Threat Intelligence Dashboard** → ECS + RDS + ElastiCache + CloudWatch
- Add AWS deployment to **PR Risk Gate** → Lambda + API Gateway + S3 + IAM least-privilege
- **Hermes Orchestrator** → Bedrock notes in `08-data-analytics`
