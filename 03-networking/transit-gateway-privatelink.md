# Transit Gateway & PrivateLink (Advanced Networking)

## Overview
Advanced multi-VPC/multi-account networking patterns. Transit Gateway solves the "mesh of peering connections" problem; PrivateLink lets you expose/consume services privately without VPC peering at all.

## Diagram

```mermaid
flowchart TB
    subgraph TGW["Transit Gateway"]
    end
    VPC1["VPC A - Prod"] --- TGW
    VPC2["VPC B - Staging"] --- TGW
    VPC3["VPC C - Shared Services"] --- TGW
    OnPrem["On-Prem via VPN/DirectConnect"] --- TGW

    subgraph PL["PrivateLink"]
        ProviderVPC["Provider VPC - SaaS Service"] -->|NLB| Endpoint[VPC Endpoint Service]
        Endpoint -.ENI in consumer VPC.-> ConsumerVPC["Consumer VPC"]
    end
```

## Key Concepts

### Transit Gateway
- Central hub connecting many VPCs + on-prem (VPN/Direct Connect) — avoids O(n²) peering mesh
- Supports **route tables per attachment** — segment traffic (e.g. prod VPCs can't reach staging VPCs even though both attach to the same TGW)
- Cross-region peering supported between Transit Gateways
- Pricing: per attachment-hour + per-GB processed

### PrivateLink
- Lets a service provider expose an application to consumer VPCs via an NLB, **without** peering or route table changes
- Consumer side gets an ENI (interface endpoint) with a private IP in their VPC
- Common for SaaS vendors and for internal platform teams exposing shared services (e.g. a central auth service) across many teams' VPCs securely
- No transitive routing exposure — consumer only reaches the exposed service, nothing else in the provider VPC

### When to use which
| Need | Solution |
|---|---|
| Full network connectivity between 2 VPCs | VPC Peering |
| Full connectivity among many VPCs + on-prem | Transit Gateway |
| Expose one specific service, no shared routing | PrivateLink |
| Access AWS public services (S3/DynamoDB) privately | Gateway/Interface VPC Endpoints |

## Example: Transit Gateway with segmented route tables (Terraform)

```hcl
resource "aws_ec2_transit_gateway" "tgw" {
  description = "Central hub"
  default_route_table_association = "disable"
  default_route_table_propagation = "disable"
}

resource "aws_ec2_transit_gateway_vpc_attachment" "prod" {
  transit_gateway_id = aws_ec2_transit_gateway.tgw.id
  vpc_id              = aws_vpc.prod.id
  subnet_ids           = [aws_subnet.prod_a.id]
}

resource "aws_ec2_transit_gateway_route_table" "prod_rt" {
  transit_gateway_id = aws_ec2_transit_gateway.tgw.id
}

resource "aws_ec2_transit_gateway_route_table_association" "prod" {
  transit_gateway_attachment_id  = aws_ec2_transit_gateway_vpc_attachment.prod.id
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.prod_rt.id
}
# Staging gets its own route table -> no route back to prod = network segmentation
```

## Common Pitfalls
- Using full-mesh VPC Peering at scale instead of Transit Gateway (unmanageable past ~5 VPCs)
- Not segmenting Transit Gateway route tables — accidentally giving every attached VPC full reachability to every other
- Forgetting PrivateLink endpoints incur hourly + data processing charges per AZ

## Interview/Cert Notes
- "Company has 20 VPCs across accounts that all need to talk to a shared services VPC" → Transit Gateway
- "Vendor needs to expose one API to us without seeing our network" → PrivateLink
- Advanced Networking Specialty and Security Specialty both test route table segmentation for multi-tenant isolation
