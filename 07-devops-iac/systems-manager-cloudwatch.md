# Systems Manager & CloudWatch

## Overview
Systems Manager (SSM) is the operational toolkit for managing fleets of instances without SSH/RDP exposure. CloudWatch is AWS's observability backbone — metrics, logs, alarms, dashboards.

## Diagram

```mermaid
flowchart TB
    Admin[Admin] -->|no open SSH port needed| SessionMgr[SSM Session Manager]
    SessionMgr -->|encrypted tunnel| EC2[EC2 Instance - SSM Agent]
    Admin -->|Run Command| PatchMgr[Patch Manager]
    PatchMgr --> EC2
    App[Application] -->|PutMetricData / Logs| CW[CloudWatch]
    CW --> Dashboard[Dashboard]
    CW --> Alarm[Alarm: CPU > 80%]
    Alarm -->|trigger| SNS[SNS Notification]
    Alarm -->|trigger| ASG[Auto Scaling Action]
    CW --> EventBridge[EventBridge Rule]
```

## Key Concepts

### Systems Manager
- **Session Manager**: shell access to EC2 without opening SSH/RDP ports or managing bastion hosts — logs every session to CloudWatch/S3 for audit (major security upgrade over traditional SSH bastions)
- **Run Command**: execute commands/scripts across a fleet without SSH, IAM-controlled
- **Patch Manager**: automate OS patching on a schedule, patch baselines/compliance reporting
- **Parameter Store**: config/secrets storage (see KMS/Secrets notes) — free tier for standard parameters
- **State Manager**: enforce a desired configuration state on instances continuously
- **Automation documents (SSM Documents)**: runbooks for common remediation tasks (e.g. auto-isolate a compromised instance by changing its security group)

### CloudWatch
- **Metrics**: numeric time-series data — most services publish automatically (CPUUtilization, RequestCount); custom metrics via `PutMetricData`
- **Logs**: centralized log aggregation, Log Groups/Streams, Log Insights for query-based analysis
- **Alarms**: threshold-based triggers → SNS, Auto Scaling actions, or EC2/ECS actions
- **Dashboards**: custom visualizations combining metrics from multiple services
- **Composite Alarms**: combine multiple alarms with AND/OR logic to reduce noise
- **Contributor Insights**: identify top contributors to a metric (e.g. which IP is causing the most 4xx errors)
- **Synthetics (Canaries)**: scripted checks that continuously test endpoints from outside the infrastructure

## Example: SSM Session Manager access + CloudWatch alarm (Terraform)

```hcl
# No inbound SSH needed — instance just needs the SSM role + agent (preinstalled on AL2023)
resource "aws_iam_role_policy_attachment" "ssm" {
  role       = aws_iam_role.ec2_role.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_cloudwatch_metric_alarm" "high_cpu" {
  alarm_name          = "high-cpu-app"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = 300
  statistic           = "Average"
  threshold           = 80
  alarm_actions       = [aws_sns_topic.alerts.arn]
  dimensions = { AutoScalingGroupName = aws_autoscaling_group.app.name }
}
```

```bash
# Connect without SSH keys or open ports
aws ssm start-session --target i-0123456789abcdef0

# Run a patch scan across a fleet by tag
aws ssm send-command \
  --document-name "AWS-RunPatchBaseline" \
  --targets "Key=tag:Environment,Values=prod" \
  --parameters "Operation=Scan"
```

## Common Pitfalls
- Still using SSH bastion hosts with open port 22 when Session Manager eliminates that attack surface entirely
- Not setting log retention on CloudWatch Log Groups → indefinite storage costs accumulate silently
- Alarming on raw metrics without evaluation periods → false positives from brief spikes
- Ignoring CloudWatch Logs Insights for incident investigation and reaching for manual `grep` on downloaded logs instead

## Interview/Cert Notes
- "How do you eliminate SSH bastion attack surface?" → Session Manager is the textbook answer, and a strong practical AppSec talking point
- Composite Alarms and anomaly detection alarms are Security/DevOps Pro exam topics
