# IAM (Identity and Access Management)

## Overview
The single most important service to master for security roles. Nearly every AWS breach traces back to an IAM misconfiguration. Free, global, foundational.

## Diagram

```mermaid
flowchart TB
    User[IAM User] -->|assumes| Role[IAM Role]
    Group[IAM Group] -.attached policy.-> User
    Role -->|has| Policy1[Permission Policy]
    Role -->|has| Trust[Trust Policy - who can assume]
    App[EC2/Lambda] -->|instance profile| Role
    Role -->|sts:AssumeRole| STS[STS - temp credentials]
    STS -->|short-lived creds| App
    ExternalAcct[External AWS Account] -->|cross-account AssumeRole| Trust
```

## Key Concepts

- **Users, Groups, Roles**: Users = long-term identity (humans/service accounts), Groups = collections of users for policy attachment, Roles = temporary credentials assumed by identities (services, federated users, cross-account)
- **Policy types**:
  - Identity-based (attached to user/group/role)
  - Resource-based (attached to resource, e.g. S3 bucket policy, allows cross-account access without a role)
  - Permission boundaries (max permissions a role/user CAN have, even if their policy grants more — guardrail for delegated admin)
  - SCPs (Service Control Policies, via Organizations — account/OU-wide guardrails, don't grant permissions, only restrict)
- **Policy evaluation logic**: explicit Deny always wins > explicit Allow > implicit Deny (default). Multiple policy types are combined with logical AND across boundary/SCP/identity-based
- **Least privilege**: start with zero, add only what's needed — use IAM Access Analyzer to find unused permissions
- **STS (Security Token Service)**: issues temporary credentials via AssumeRole, AssumeRoleWithSAML, AssumeRoleWithWebIdentity (for OIDC/Cognito federation)
- **Instance profiles**: how EC2 gets a role attached — avoid hardcoding access keys, ever
- **MFA**: enforce via policy condition (`aws:MultiFactorAuthPresent`)
- **IAM Access Analyzer**: finds resources shared outside your account/org, and unused access

## Example: Least-privilege role with condition + permission boundary (Terraform)

```hcl
data "aws_iam_policy_document" "trust" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["lambda.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "lambda_role" {
  name                 = "order-processor-role"
  assume_role_policy   = data.aws_iam_policy_document.trust.json
  permissions_boundary = aws_iam_policy.max_permissions.arn
}

resource "aws_iam_role_policy" "scoped_access" {
  role = aws_iam_role.lambda_role.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = ["dynamodb:PutItem", "dynamodb:GetItem"]
        Resource = "arn:aws:dynamodb:ap-south-1:123456789012:table/Orders"
        Condition = {
          "StringEquals" = { "aws:PrincipalTag/env" = "prod" }
        }
      },
      {
        Effect   = "Deny"
        Action   = "*"
        Resource = "*"
        Condition = {
          "Bool" = { "aws:SecureTransport" = "false" }  # deny all non-HTTPS calls
        }
      }
    ]
  })
}
```

## Common Pitfalls
- Using `"Action": "*", "Resource": "*"` "temporarily" during dev, then it ships to prod
- Long-lived IAM user access keys instead of roles — a top attack vector when leaked (e.g. committed to GitHub)
- Not attaching permission boundaries to roles created by automation/CI systems
- Confusing "no explicit Allow" with "Deny" — IAM defaults to deny, but a broad wildcard Allow elsewhere in an attached policy can still open a hole
- Forgetting resource-based policies + identity-based policies both must allow the action for cross-account access to work

## Interview/Cert Notes
- Security Specialty exam is roughly 30%+ IAM — know policy evaluation order cold
- "How would you audit unused permissions?" → IAM Access Analyzer, Credential Report, Last Accessed data
- This is your strongest differentiator for AppSec/security engineering interviews — be ready to discuss real least-privilege policy design, not just theory
