# EC2, Auto Scaling & Elastic Beanstalk

## Overview
EC2 (Elastic Compute Cloud) provides resizable virtual servers. Auto Scaling Groups (ASG) keep a fleet of EC2 instances healthy and sized to demand. Elastic Beanstalk is a PaaS wrapper around EC2 + ASG + ELB for fast app deployment.

## Diagram

```mermaid
flowchart TB
    User[Users] --> ALB[Application Load Balancer]
    ALB --> ASG[Auto Scaling Group]
    subgraph ASG_Group[Auto Scaling Group - min:2 max:6 desired:2]
        EC2A[EC2 Instance A<br/>AZ-1a]
        EC2B[EC2 Instance B<br/>AZ-1b]
    end
    ASG --> EC2A
    ASG --> EC2B
    CW[CloudWatch Alarm<br/>CPU > 70%] -->|Scale Out| ASG
    CW2[CloudWatch Alarm<br/>CPU < 20%] -->|Scale In| ASG
    EC2A --> RDS[(RDS Database)]
    EC2B --> RDS
```

## Key Concepts

### EC2
- **Instance types**: family (t=burstable, m=general, c=compute, r=memory, g/p=GPU), size (nano→24xlarge)
- **AMI (Amazon Machine Image)**: template for instance (OS + software). Build custom AMIs with Packer or `aws ec2 create-image`
- **Pricing models**:
  - On-Demand: pay per second, no commitment
  - Reserved: 1-3yr commitment, up to 72% discount
  - Spot: bid on spare capacity, up to 90% discount, can be reclaimed with 2-min warning
  - Savings Plans: flexible compute commitment
- **Security Groups**: stateful, instance-level firewall (allow rules only)
- **Placement Groups**: Cluster (low latency), Spread (max 7 instances, different racks), Partition (large distributed systems like Kafka/Cassandra)
- **Instance metadata**: `http://169.254.169.254/latest/meta-data/` — use IMDSv2 (token-based) to prevent SSRF credential theft

### Auto Scaling Group
- **Launch Template** (preferred over Launch Config — supports versioning, mixed instance types)
- **Scaling policies**: Target Tracking (e.g. keep CPU at 50%), Step Scaling, Scheduled Scaling
- **Health checks**: EC2 status checks or ELB health checks
- **Lifecycle hooks**: run scripts before instance enters/leaves service (e.g. drain connections)

### Elastic Beanstalk
- Upload code (zip/war) → Beanstalk provisions EC2, ASG, ELB, RDS (optional) automatically
- Environments: Web Server (HTTP) vs Worker (SQS-backed background jobs)
- `.ebextensions/` — YAML/JSON config files for customizing the underlying resources

## Example: Launch Template + ASG (Terraform)

```hcl
resource "aws_launch_template" "app" {
  name_prefix   = "app-lt-"
  image_id      = "ami-0abcdef1234567890"
  instance_type = "t3.micro"

  metadata_options {
    http_tokens   = "required"  # enforce IMDSv2
    http_endpoint = "enabled"
  }

  vpc_security_group_ids = [aws_security_group.app_sg.id]

  user_data = base64encode(<<-EOF
    #!/bin/bash
    yum install -y httpd
    systemctl start httpd
  EOF
  )
}

resource "aws_autoscaling_group" "app" {
  min_size            = 2
  max_size            = 6
  desired_capacity    = 2
  vpc_zone_identifier = [aws_subnet.private_a.id, aws_subnet.private_b.id]
  target_group_arns   = [aws_lb_target_group.app.arn]

  launch_template {
    id      = aws_launch_template.app.id
    version = "$Latest"
  }

  tag {
    key                 = "Name"
    value               = "app-instance"
    propagate_at_launch = true
  }
}

resource "aws_autoscaling_policy" "cpu_target_tracking" {
  name                   = "cpu-target-tracking"
  autoscaling_group_name = aws_autoscaling_group.app.name
  policy_type            = "TargetTrackingScaling"

  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ASGAverageCPUUtilization"
    }
    target_value = 50.0
  }
}
```

## Common Pitfalls
- Not enforcing IMDSv2 → SSRF vulnerabilities can steal instance role credentials (relevant to your AppSec focus)
- Placing ASG instances directly in public subnets instead of behind an ALB
- Forgetting `propagate_at_launch` on ASG tags
- Using Launch Configurations (legacy, no longer receiving new features) instead of Launch Templates

## Interview/Cert Notes
- Know the difference between Security Groups (stateful, instance-level, allow-only) and NACLs (stateless, subnet-level, allow+deny)
- Spot Fleet vs On-Demand cost tradeoffs is a classic SAA exam scenario
- Security Specialty exam loves IMDSv2/SSRF scenarios
