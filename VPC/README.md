# Amazon VPC

## Overview
- Isolated virtual network with subnets across AZs; route tables; IGW/NAT/Endpoints.
- Foundation for private-first architectures.

## Key Capabilities
- Private + public subnets; NAT gateways; Transit Gateway; VPC peering; AWS PrivateLink.
- Security groups & NACLs; VPC Flow Logs; DNS resolver query logging.
- Gateway & Interface Endpoints for private access to AWS services.

## Limits & Quotas (check **Service Quotas** for your account/Region)
- CIDR blocks per VPC; subnets per VPC; SG per VPC; ENIs per instance.
- NAT GW per AZ; route entries per route table.

## Best Practices (Engineering)
- Three-tier: Public (ingress), Private-App, Private-Data; at least two subnets per AZ.
- One NAT GW per AZ for HA; avoid transitive routing in peering; prefer TGW for hub-spoke.
- Create endpoints (S3/DDB gateway; SSM/KMS/etc. interface) to keep traffic private.

## Security Standards
- Restrictive SGs; NACL coarse rules; no 0.0.0.0/0 to data subnets; flow logs to CW/S3 (KMS).
- Resolver query logging; DNSSEC validating resolvers if needed.

## Resiliency / DR
- Multi-AZ subnets; redundant NAT; test failover routes; compartmentalize blast radius via multiple VPCs.

## Observability
- Flow Logs + metrics; NAT/endpoint metrics; Route53 Resolver query logs.

## Cost Optimization
- Minimize cross-AZ data and NAT data processing; terminate idle endpoints; consolidate egress.

## Terraform (snippet)
```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags = { Name = "main", Environment = "prod" }
}
```

## AWS CLI (snippet)
```bash
aws ec2 describe-vpcs
```

## Python (boto3) (snippet)
```python
import boto3
ec2 = boto3.client("ec2")
vpcs = ec2.describe_vpcs()["Vpcs"]
print([v["VpcId"] for v in vpcs])
```
