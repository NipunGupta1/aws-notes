# VPC (Virtual Private Cloud)

## Overview
The networking foundation for everything else in AWS. Understanding VPC deeply is non-negotiable for both SAA and Security Specialty certs, and for any real production deployment.

## Diagram

```mermaid
flowchart TB
    IGW[Internet Gateway] --> PubRT[Public Route Table]
    subgraph VPC["VPC 10.0.0.0/16"]
        subgraph AZa["AZ-a"]
            PubSubA["Public Subnet 10.0.1.0/24"]
            PrivSubA["Private Subnet 10.0.11.0/24"]
        end
        subgraph AZb["AZ-b"]
            PubSubB["Public Subnet 10.0.2.0/24"]
            PrivSubB["Private Subnet 10.0.12.0/24"]
        end
        NAT[NAT Gateway] 
        PubSubA --> NAT
        PrivSubA -->|0.0.0.0/0 via NAT| NAT
        PrivSubB -->|0.0.0.0/0 via NAT| NAT
    end
    PubRT --> PubSubA
    PubRT --> PubSubB
    PrivSubA -.RDS.-> DB[(RDS - Private)]
    VPC -.VPC Endpoint.-> S3EP[S3 Gateway Endpoint]
```

## Key Concepts

- **CIDR blocks**: plan non-overlapping ranges across VPCs if you'll ever peer them (common mistake: everyone uses 10.0.0.0/16 then can't peer)
- **Subnets**: public (route to IGW) vs private (route to NAT or nothing)
- **Route Tables**: control traffic flow per subnet
- **Internet Gateway (IGW)**: enables public subnet ↔ internet
- **NAT Gateway**: lets private subnet resources reach the internet outbound (e.g. pull packages) without being reachable inbound. Managed, AZ-scoped, costs per-hour + per-GB
- **Security Groups vs NACLs**:
  | | Security Group | NACL |
  |---|---|---|
  | Level | Instance/ENI | Subnet |
  | State | Stateful | Stateless |
  | Rules | Allow only | Allow + Deny |
  | Evaluation | All rules | In order, lowest number first |
- **VPC Peering**: 1:1 connection, no transitive routing, non-overlapping CIDRs required
- **Transit Gateway**: hub-and-spoke for many VPCs/VPNs — solves the peering mesh problem at scale
- **VPC Endpoints**:
  - Gateway endpoints (S3, DynamoDB) — free, route-table based
  - Interface endpoints (PrivateLink, most other services) — ENI with a private IP, has hourly cost
  - Use these to keep traffic off the public internet (important for compliance/fintech workloads)
- **Flow Logs**: capture IP traffic metadata at ENI/subnet/VPC level — send to CloudWatch Logs or S3 for security monitoring

## Example: Terraform VPC with public/private subnets + NAT

```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true
}

resource "aws_subnet" "public_a" {
  vpc_id                  = aws_vpc.main.id
  cidr_block               = "10.0.1.0/24"
  availability_zone        = "ap-south-1a"
  map_public_ip_on_launch  = true
}

resource "aws_subnet" "private_a" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.11.0/24"
  availability_zone = "ap-south-1a"
}

resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id
}

resource "aws_eip" "nat" { domain = "vpc" }

resource "aws_nat_gateway" "nat" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public_a.id
}

resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.nat.id
  }
}

# S3 Gateway Endpoint — no NAT charges for S3 traffic, stays on AWS backbone
resource "aws_vpc_endpoint" "s3" {
  vpc_id       = aws_vpc.main.id
  service_name = "com.amazonaws.ap-south-1.s3"
  route_table_ids = [aws_route_table.private.id]
}
```

## Common Pitfalls
- Overlapping CIDRs between VPCs you'll later need to peer or connect via Transit Gateway
- Forgetting NAT Gateway is AZ-scoped — for HA, deploy one per AZ (single NAT = single point of failure)
- Leaving default Security Group with permissive rules
- Not enabling VPC Flow Logs, which are often the first thing an incident responder needs

## Interview/Cert Notes
- SG vs NACL statefulness is asked in nearly every AWS networking exam question
- Transit Gateway vs VPC Peering choice based on scale (>3-4 VPCs → Transit Gateway)
- Security Specialty: VPC endpoints + endpoint policies to restrict data exfiltration paths
