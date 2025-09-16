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


## Service Architecture Patterns
- Baseline pattern + high-availability option; consider managed alternatives to reduce undifferentiated heavy lifting.
- Use decoupling (SQS/SNS/EventBridge) between tiers; prefer async for bursty workloads.


## Networking & VPC Guidance
- Private-first; endpoints for service access; SG least-privilege; NACLs coarse, SGs fine-grained.
- Split subnets: public ingress, private app, private data; two+ AZs minimum.


## Monitoring & Observability (CW/X-Ray)
- Emit structured JSON logs; set log retention; dashboards on latency/error rate/saturation.
- Add traces/segments for critical paths; alarms on SLOs + anomaly detection.


## Compliance & Governance Notes
- Tag data with classification; encrypt at rest/in transit; map to CIS AWS Foundations controls.
- Enable CloudTrail/Config; document data residency; apply SCP guardrails.


## Disaster Recovery / Resiliency Patterns
- Multi-AZ HA; backup/restore tested; RTO/RPO documented; cross-Region strategy where needed.


## CI/CD Integration
- Validate with `terraform validate`, policy-as-code (Conftest/OPA), and drift detection.
- Blue/green or canary deployments; approvals for prod; SBOM/artifact signing.


## Common Pitfalls / Anti-Patterns
- Public exposure by default; hardcoded credentials; no retention on logs; single-AZ deployments.


## Reference Architectures & Diagrams
- Include ASCII diagram below; maintain a draw.io source in `/diagrams` with AWS official icons.


## Security Threat Model
- STRIDE-style bullets: spoofing, tampering, repudiation, information disclosure, DoS, elevation of privilege.
- List mitigations: IAM least-priv, KMS, WAF/Shield, rate limits, private networking, logging.


## Performance Tuning Tips
- Right-size, prefer ARM/Graviton where supported; cache and batch; parallelize safely.


## Infrastructure as Code (CloudFormation & CDK)
- **CloudFormation**: minimal stack showing resource; **CDK**: minimal construct in TypeScript.


## Cost Modeling Examples
- Rough-order-of-magnitude (ROM) with assumptions; link to calculators; show scaling impact.
