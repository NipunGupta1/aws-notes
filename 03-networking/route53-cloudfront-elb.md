# Route 53, CloudFront & ELB

## Overview
DNS (Route 53), CDN (CloudFront), and load balancing (ELB) — the traffic-routing layer that sits in front of your compute.

## Diagram

```mermaid
flowchart LR
    User[User] -->|DNS query| R53[Route 53]
    R53 -->|Resolves to| CF[CloudFront Distribution]
    CF -->|Cache miss| ALB[Application Load Balancer]
    CF -->|Static assets| S3[(S3 Origin)]
    ALB --> TG1[Target Group: EC2/ECS]
    ALB --> TG2[Target Group: Lambda]
    R53 -.Health Check.-> ALB
```

## Key Concepts

### Route 53
- **Routing policies**: Simple, Weighted (A/B testing, canary), Latency-based, Geolocation, Geoproximity, Failover, Multi-value
- **Health checks**: monitor endpoint, trigger failover routing
- **Hosted zones**: public (internet-resolvable) vs private (VPC-internal DNS)
- **Alias records**: point to AWS resources (ALB, CloudFront, S3) without an extra DNS lookup, free of charge (unlike CNAME)

### CloudFront
- **Origins**: S3, ALB, custom HTTP origin
- **OAC (Origin Access Control)**: restricts S3 origin to only be reachable via CloudFront — replaces legacy OAI
- **Cache behaviors**: path-based routing to different origins/TTLs (`/api/*` → ALB no-cache, `/static/*` → S3 long-cache)
- **Signed URLs/Cookies**: restrict access to premium/private content
- **Edge functions**: CloudFront Functions (lightweight, sub-ms, header/URL rewrites) vs Lambda@Edge (full runtime, heavier)

### ELB
- **ALB (Application LB)**: Layer 7, HTTP/HTTPS, path/host-based routing, WebSocket support — most common choice
- **NLB (Network LB)**: Layer 4, ultra-low latency, static IP, handles millions of requests/sec — for TCP/UDP, gaming, extreme throughput
- **GWLB (Gateway LB)**: Layer 3, for inserting third-party security appliances (firewalls, IDS) transparently into traffic flow
- **Target groups**: EC2 instances, IP addresses, Lambda functions
- **Health checks**: configurable path/port/thresholds determine in/out-of-service

## Example: CloudFront + S3 with OAC (Terraform)

```hcl
resource "aws_cloudfront_origin_access_control" "oac" {
  name                              = "s3-oac"
  origin_access_control_origin_type = "s3"
  signing_behavior                  = "always"
  signing_protocol                  = "sigv4"
}

resource "aws_cloudfront_distribution" "site" {
  enabled             = true
  default_root_object = "index.html"

  origin {
    domain_name              = aws_s3_bucket.site.bucket_regional_domain_name
    origin_id                = "s3-site"
    origin_access_control_id = aws_cloudfront_origin_access_control.oac.id
  }

  default_cache_behavior {
    target_origin_id       = "s3-site"
    viewer_protocol_policy = "redirect-to-https"
    allowed_methods         = ["GET", "HEAD"]
    cached_methods           = ["GET", "HEAD"]
    forwarded_values { query_string = false; cookies { forward = "none" } }
  }

  restrictions {
    geo_restriction { restriction_type = "none" }
  }

  viewer_certificate {
    cloudfront_default_certificate = true
  }
}

# Bucket policy that only allows this specific CloudFront distribution
resource "aws_s3_bucket_policy" "site" {
  bucket = aws_s3_bucket.site.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "cloudfront.amazonaws.com" }
      Action    = "s3:GetObject"
      Resource  = "${aws_s3_bucket.site.arn}/*"
      Condition = {
        StringEquals = { "AWS:SourceArn" = aws_cloudfront_distribution.site.arn }
      }
    }]
  })
}
```

## Common Pitfalls
- Using legacy OAI instead of OAC for new CloudFront + S3 setups
- Choosing NLB when you actually need path-based routing (that's ALB's job)
- Not setting up Route 53 health checks + failover routing for DR readiness
- CNAME instead of Alias record at the zone apex (CNAME isn't allowed at apex; Alias is free and works)

## Interview/Cert Notes
- ALB vs NLB vs GWLB is asked constantly — know layer (7/4/3) and use case for each
- Route 53 routing policy selection based on scenario (failover vs latency vs weighted) is a staple SAA question
