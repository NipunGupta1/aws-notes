# CloudFormation (IaC)

## Overview
AWS-native Infrastructure as Code. Declarative templates (YAML/JSON) that AWS provisions and manages as a "Stack" with full lifecycle tracking.

## Diagram

```mermaid
flowchart TB
    Template[CFN Template YAML] -->|aws cloudformation deploy| CFN[CloudFormation Engine]
    CFN -->|creates/updates| Stack[Stack]
    Stack --> R1[Resource: VPC]
    Stack --> R2[Resource: EC2]
    Stack --> R3[Resource: RDS]
    CFN -->|drift detection| Drift{Drift Detected?}
    Drift -->|yes| Alert[Manual change outside IaC found]
    Nested[Nested Stack] -.include.-> Stack
```

## Key Concepts

- **Template anatomy**: Parameters, Mappings, Conditions, Resources (required), Outputs
- **Stack**: a deployed instance of a template — updates use change sets (preview before applying)
- **Change Sets**: preview exactly what will change/be replaced before committing — critical for avoiding accidental resource replacement (e.g. replacing an RDS instance destroys data unless you understand `DeletionPolicy`)
- **Nested Stacks**: modularize large templates by referencing sub-stacks
- **StackSets**: deploy the same stack across multiple accounts/regions — used for org-wide guardrails
- **Drift Detection**: identifies resources manually changed outside of CloudFormation (config drift is a common real-world security/compliance issue)
- **DeletionPolicy / UpdateReplacePolicy**: `Retain` prevents accidental data loss on stack deletion/replacement (critical for RDS/S3)
- **Custom Resources**: Lambda-backed resources for anything CFN doesn't natively support
- CloudFormation vs Terraform: CFN is AWS-only, free, deep native integration, slower feature parity sometimes; Terraform is multi-cloud, faster community modules, more widely used in industry — most of these notes use Terraform for that reason, but CFN fluency matters for AWS-native shops and the certs

## Example: CloudFormation template with DeletionPolicy

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Parameters:
  EnvName:
    Type: String
    Default: prod

Resources:
  AppBucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Retain
    Properties:
      BucketName: !Sub "app-data-${EnvName}"
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: aws:kms
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true

  Database:
    Type: AWS::RDS::DBInstance
    DeletionPolicy: Snapshot
    UpdateReplacePolicy: Snapshot
    Properties:
      Engine: postgres
      DBInstanceClass: db.t3.medium
      AllocatedStorage: 50
      StorageEncrypted: true
      MultiAZ: true

Outputs:
  BucketName:
    Value: !Ref AppBucket
    Export:
      Name: !Sub "${EnvName}-app-bucket"
```

```bash
aws cloudformation deploy \
  --template-file template.yaml \
  --stack-name app-stack \
  --parameter-overrides EnvName=prod \
  --capabilities CAPABILITY_NAMED_IAM
```

## Common Pitfalls
- Deleting a stack without `DeletionPolicy: Retain/Snapshot` on stateful resources → permanent data loss
- Not reviewing change sets before applying — some updates silently replace resources (e.g. changing an RDS engine version parameter incorrectly)
- Hardcoding values instead of using Parameters/SSM Parameter references — makes templates non-reusable across environments
- Manual console changes to CFN-managed resources causing drift that breaks future updates

## Interview/Cert Notes
- DevOps Engineer Professional exam is heavy on CloudFormation change sets, StackSets, and nested stacks
- Know `DeletionPolicy: Retain` vs `Snapshot` vs `Delete` (default) — this is a real production-safety topic, not just exam trivia
