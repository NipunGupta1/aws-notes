# EBS & EFS

## Overview
Block storage (EBS) vs shared file storage (EFS) for EC2/containers. EBS = one instance at a time (per AZ); EFS = many instances/AZs concurrently.

## Diagram

```mermaid
flowchart TB
    subgraph AZ1[AZ-a]
        EC2A[EC2 Instance] --> EBSA[(EBS Volume gp3)]
    end
    subgraph AZ2[AZ-b]
        EC2B[EC2 Instance]
    end
    EC2A -.NFS mount.-> EFS[(EFS Filesystem)]
    EC2B -.NFS mount.-> EFS
    EBSA -->|Snapshot| S3Snap[(S3 - Snapshot storage)]
```

## Key Concepts

### EBS
- **Volume types**: gp3 (general purpose SSD, baseline 3000 IOPS), io2 Block Express (high-performance databases), st1 (throughput HDD, big data), sc1 (cold HDD, infrequent access)
- Attached to exactly one EC2 instance at a time, tied to a single AZ
- **Snapshots**: incremental, stored in S3, used for backups and cross-region/AZ volume creation
- Can resize/change type live (`ModifyVolume`) without downtime
- Encryption via KMS — encrypt-by-default can be set at account level (good security baseline)

### EFS
- Fully managed NFS, mountable by many EC2/Lambda/ECS tasks simultaneously across AZs
- **Storage classes**: Standard, Infrequent Access (EFS-IA), with lifecycle management to auto-transition
- Scales automatically — no pre-provisioning of capacity
- Use cases: shared content management, CMS, ML training data shared across workers, Lambda layers needing shared persistent storage

## Example: EBS volume + snapshot lifecycle (Terraform + AWS CLI)

```hcl
resource "aws_ebs_volume" "data" {
  availability_zone = "ap-south-1a"
  size              = 100
  type              = "gp3"
  encrypted         = true
  kms_key_id        = aws_kms_key.ebs_key.arn
}

resource "aws_dlm_lifecycle_policy" "daily_snapshot" {
  description        = "Daily EBS snapshots, retain 7 days"
  execution_role_arn = aws_iam_role.dlm_role.arn
  state              = "ENABLED"

  policy_details {
    resource_types = ["VOLUME"]
    schedule {
      name = "DailySnapshots"
      create_rule { interval = 24; interval_unit = "HOURS"; times = ["03:00"] }
      retain_rule { count = 7 }
    }
    target_tags = { Backup = "true" }
  }
}
```

```bash
# Mount EFS on an EC2 instance
sudo yum install -y amazon-efs-utils
sudo mount -t efs fs-0123456789abcdef0:/ /mnt/efs
```

## Common Pitfalls
- Trying to attach one EBS volume to multiple instances (only io2/io1 Multi-Attach supports this, and it's cluster-filesystem-only)
- Forgetting EBS is AZ-locked — instance and volume must be in the same AZ
- Not encrypting EBS volumes by default at the account level
- Using EFS for high-IOPS low-latency database workloads (use EBS io2 instead — EFS has higher per-op latency)

## Interview/Cert Notes
- "Multiple EC2 instances need shared access to the same files" → EFS, not EBS
- Snapshot restore across regions is a classic DR question — snapshots must be copied to the target region first
