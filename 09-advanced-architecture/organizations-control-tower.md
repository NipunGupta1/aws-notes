# Organizations & Control Tower (Multi-Account Strategy)

## Overview
Multi-account is the AWS-recommended structure for any real organization — isolating blast radius, billing, and compliance boundaries per account rather than running everything in one account.

## Diagram

```mermaid
flowchart TB
    MgmtAcct[Management Account] --> OU1[OU: Security]
    MgmtAcct --> OU2[OU: Workloads]
    MgmtAcct --> OU3[OU: Sandbox]
    OU1 --> LogAcct[Log Archive Account]
    OU1 --> AuditAcct[Audit/Security Tooling Account]
    OU2 --> ProdAcct[Production Account]
    OU2 --> StagingAcct[Staging Account]
    OU3 --> DevAcct[Dev Sandbox Account]
    MgmtAcct -.SCP: deny leave-org.-> OU1
    MgmtAcct -.SCP: deny region outside ap-south-1.-> OU2
    AuditAcct -.aggregates.-> GDall[GuardDuty findings - all accounts]
    LogAcct -.aggregates.-> CTall[CloudTrail logs - all accounts]
```

## Key Concepts

- **Organizations**: groups accounts under a management account, enables consolidated billing, and **SCPs (Service Control Policies)** — org-wide permission guardrails that apply on top of IAM (SCPs restrict, never grant)
- **OUs (Organizational Units)**: hierarchical grouping of accounts for applying SCPs/policies at the right scope (e.g. all "Production" accounts get a stricter SCP than "Sandbox")
- **Control Tower**: opinionated setup on top of Organizations — auto-provisions a Landing Zone with baseline accounts (Log Archive, Audit), pre-built SCPs (guardrails), and account factory for self-service new account creation
- **Delegated administrator**: lets a member account (e.g. the Security account) administer certain org-wide services (GuardDuty, Security Hub, Config) without needing management-account access — reduces blast radius of the management account itself
- **Cross-account roles**: standard pattern for centralized tooling to reach into member accounts (e.g. Security Hub aggregating findings) — via `sts:AssumeRole` with a tightly scoped trust policy
- **Tag Policies / Backup Policies**: org-wide enforcement of tagging standards and backup requirements

## Example: SCP denying risky actions org-wide (JSON)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyLeavingOrg",
      "Effect": "Deny",
      "Action": "organizations:LeaveOrganization",
      "Resource": "*"
    },
    {
      "Sid": "DenyRegionsOutsideApproved",
      "Effect": "Deny",
      "NotAction": ["iam:*", "organizations:*", "route53:*", "cloudfront:*", "support:*"],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": { "aws:RequestedRegion": ["ap-south-1", "us-east-1"] }
      }
    },
    {
      "Sid": "DenyDisablingSecurityServices",
      "Effect": "Deny",
      "Action": [
        "guardduty:DeleteDetector",
        "cloudtrail:StopLogging",
        "cloudtrail:DeleteTrail",
        "config:DeleteConfigurationRecorder"
      ],
      "Resource": "*"
    }
  ]
}
```

## Common Pitfalls
- Running everything in a single AWS account — no blast-radius isolation between dev/prod, no clean billing separation
- Doing all work in the management account itself — it should be nearly untouched, used only for org-level administration
- SCPs that accidentally lock out legitimate admin access (test with `Deny` conditions carefully, they apply even to root user in member accounts)
- No centralized log archive account — losing audit trail if a workload account is compromised and logs are deleted locally

## Interview/Cert Notes
- "How would you structure AWS accounts for a growing company?" is one of the most common security-architecture interview questions — Organizations + Control Tower + OU-based SCPs is the expected answer
- Security Specialty: SCPs vs IAM policies (SCPs restrict maximum permissions, never grant) is tested directly
