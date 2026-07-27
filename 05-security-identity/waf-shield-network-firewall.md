# WAF, Shield & Network Firewall

## Overview
Edge and network-layer protection against application attacks (WAF), DDoS (Shield), and traffic filtering (Network Firewall).

## Diagram

```mermaid
flowchart LR
    Attacker[Attacker] -->|L7 attack: SQLi/XSS| CF[CloudFront]
    Attacker -->|L3/L4 DDoS| ALB[ALB]
    CF --> WAF[AWS WAF<br/>Web ACL Rules]
    WAF -->|blocked| Block[403 Response]
    WAF -->|allowed| Origin[Origin: ALB/S3]
    ALB --> Shield[Shield Standard<br/>always on]
    Shield -.upgrade.-> ShieldAdv[Shield Advanced<br/>+ DRT support]
    VPC["VPC"] --> NFW[Network Firewall<br/>stateful rules]
```

## Key Concepts

### WAF (Web Application Firewall)
- Attaches to CloudFront, ALB, API Gateway, or AppSync
- **Web ACL**: collection of rules evaluated in order
- **Rule types**: Managed Rule Groups (AWS-managed, e.g. `AWSManagedRulesSQLiRuleSet`, `AWSManagedRulesCommonRuleSet`), Rate-based rules (block IPs exceeding a request threshold — mitigates brute force/credential stuffing), Custom rules (geo-match, IP sets, regex on headers/body)
- **Modes**: Count (log only, for testing before enforcing) vs Block
- Directly relevant to your PR Risk Gate / AppSec focus — WAF managed rule groups map to OWASP Top 10 categories

### Shield
- **Shield Standard**: free, automatic, protects against common L3/L4 DDoS (SYN floods, reflection attacks) for all AWS customers
- **Shield Advanced**: paid, adds L7 DDoS protection, cost protection (credits for scaling costs during an attack), 24/7 DDoS Response Team (DRT) access, integrates with WAF for automatic rule creation during attacks

### Network Firewall
- Stateful, deep packet inspection firewall for VPC traffic (unlike Security Groups/NACLs which don't do payload inspection)
- Rule types: Suricata-compatible rules for IDS/IPS-style detection, domain filtering, stateful 5-tuple rules
- Deployed via Gateway Load Balancer endpoints inline in the traffic path — common for centralized egress inspection in a hub VPC

## Example: WAF Web ACL with managed rules + rate limiting (Terraform)

```hcl
resource "aws_wafv2_web_acl" "app" {
  name  = "app-web-acl"
  scope = "REGIONAL"  # or CLOUDFRONT for edge

  default_action { allow {} }

  rule {
    name     = "AWS-CommonRuleSet"
    priority = 1
    override_action { none {} }
    statement {
      managed_rule_group_statement {
        name        = "AWSManagedRulesCommonRuleSet"
        vendor_name = "AWS"
      }
    }
    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "CommonRuleSet"
      sampled_requests_enabled   = true
    }
  }

  rule {
    name     = "RateLimitLogin"
    priority = 2
    action { block {} }
    statement {
      rate_based_statement {
        limit              = 100
        aggregate_key_type = "IP"
        scope_down_statement {
          byte_match_statement {
            search_string = "/login"
            field_to_match { uri_path {} }
            text_transformation { priority = 0; type = "NONE" }
            positional_constraint = "STARTS_WITH"
          }
        }
      }
    }
    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "RateLimitLogin"
      sampled_requests_enabled   = true
    }
  }

  visibility_config {
    cloudwatch_metrics_enabled = true
    metric_name                = "app-web-acl"
    sampled_requests_enabled   = true
  }
}
```

## Common Pitfalls
- Deploying managed rule groups directly in Block mode without first running in Count mode to check for false positives
- Assuming Shield Standard covers L7 attacks (it doesn't — that needs WAF + Shield Advanced)
- Not rate-limiting auth endpoints (`/login`, `/api/token`) — a frequent real-world finding
- Network Firewall over-engineering: adding it when Security Groups/NACLs already sufficiently cover the threat model (it's costly and adds latency)

## Interview/Cert Notes
- Know which WAF managed rule groups map to which OWASP categories — strong AppSec talking point
- Security Specialty: Shield Standard vs Advanced feature comparison is directly tested
- "Design a defense-in-depth edge architecture" → CloudFront + WAF + Shield Advanced + Route 53 health-check failover is the canonical answer
