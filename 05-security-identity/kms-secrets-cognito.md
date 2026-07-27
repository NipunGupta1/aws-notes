# KMS, Secrets Manager & Cognito

## Overview
Encryption key management, secret storage/rotation, and user identity/auth-as-a-service.

## Diagram

```mermaid
flowchart TB
    App[Application] -->|GenerateDataKey| KMS[KMS - CMK]
    KMS -->|encrypted data key| App
    App -->|encrypts data locally| Data[(Encrypted Data)]
    App -->|GetSecretValue| SM[Secrets Manager]
    SM -->|rotation Lambda| RDS[(RDS)]
    User[User] -->|sign in| Cognito[Cognito User Pool]
    Cognito -->|JWT token| APIGW[API Gateway Authorizer]
    Cognito -->|Identity Pool| STS[STS - temp AWS creds]
```

## Key Concepts

### KMS (Key Management Service)
- **CMK (Customer Master Key)**: AWS-managed (free, you don't control policy) vs Customer-managed (full control, key policy, rotation, auditable in CloudTrail)
- **Envelope encryption**: KMS generates a data key, encrypts your data locally with it, KMS only ever handles the small data key — this is how S3/EBS/RDS encryption works under the hood
- **Key policies**: resource-based policy on the key itself — controls who can use/manage it, works alongside IAM policies
- **Automatic key rotation**: yearly for customer-managed keys (optional, doesn't change key ID)
- **Grants**: temporary, fine-grained permission to use a key — used internally by AWS services

### Secrets Manager
- Stores secrets (DB creds, API keys) with automatic rotation via a Lambda function
- vs **Parameter Store** (SSM): Parameter Store is cheaper/simpler (good for config + non-rotating secrets), Secrets Manager has built-in rotation and cross-account sharing — pick based on rotation need and budget
- Integrates natively with RDS for password rotation without app downtime

### Cognito
- **User Pools**: user directory + auth (sign-up/sign-in, MFA, JWT issuance) — the "authentication" piece
- **Identity Pools**: exchange a token (from User Pool, Google, SAML, etc.) for temporary AWS credentials via STS — the "authorization to call AWS" piece
- Common pattern: User Pool issues JWT → API Gateway Cognito Authorizer validates it → Lambda executes

## Example: Secrets Manager with RDS rotation + KMS key policy (Terraform)

```hcl
resource "aws_kms_key" "app_key" {
  description             = "App data encryption key"
  deletion_window_in_days = 30
  enable_key_rotation     = true

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid       = "AllowAccountAdmin"
        Effect    = "Allow"
        Principal = { AWS = "arn:aws:iam::123456789012:root" }
        Action    = "kms:*"
        Resource  = "*"
      },
      {
        Sid       = "AllowAppRoleToUse"
        Effect    = "Allow"
        Principal = { AWS = aws_iam_role.app_role.arn }
        Action    = ["kms:Decrypt", "kms:GenerateDataKey"]
        Resource  = "*"
      }
    ]
  })
}

resource "aws_secretsmanager_secret" "db_password" {
  name       = "prod/db/password"
  kms_key_id = aws_kms_key.app_key.arn
}

resource "aws_secretsmanager_secret_rotation" "db_password" {
  secret_id           = aws_secretsmanager_secret.db_password.id
  rotation_lambda_arn = aws_lambda_function.rotator.arn
  rotation_rules { automatically_after_days = 30 }
}
```

## Common Pitfalls
- Using AWS-managed keys when you need audit-level control over key policy/rotation (compliance/fintech usually requires customer-managed CMKs)
- Storing secrets in Parameter Store as `String` instead of `SecureString`
- Hardcoding Cognito Identity Pool with overly broad IAM role (unauthenticated role with write access is a classic mobile-app misconfig)
- Not rotating KMS keys or Secrets Manager credentials, especially for long-lived service accounts

## Interview/Cert Notes
- Envelope encryption concept comes up constantly in Security Specialty
- User Pool vs Identity Pool distinction is one of the most-confused Cognito concepts — know it cold
- "How do you rotate DB credentials without downtime?" → Secrets Manager rotation Lambda
