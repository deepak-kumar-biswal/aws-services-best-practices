# Amazon DynamoDB

## Overview
- Serverless NoSQL key-value/Document DB with single-digit ms latency.
- Modes: On-Demand, Provisioned (with auto scaling); Global Tables.

## Key Capabilities
- LSI/GSIs; Streams; TTL; PartiQL; transactions; DAX cache.

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Item size 400 KB; GSIs per table; RCUs/WCUs; partition keys and throughput limits.

## Best Practices (Engineering)
- Design for access patterns; choose proper partition keys; minimize hot partitions.
- On-Demand for spiky workloads; auto scaling for steady traffic; use Streams for CDC.

## Security Standards
- SSE-KMS; fine-grained IAM; VPC endpoints; condition keys per table/partition where applicable.

## Resiliency / DR
- Multi-AZ; **Global Tables** for multi-Region; backup & restore on schedules.

## Observability
- CloudWatch capacity/latency metrics; throttles alarms; Streams metrics.

## Cost Optimization
- Optimize item size; use TTL; reduce hot writes; choose mode appropriately.

## Terraform (snippet)
```hcl
resource "aws_dynamodb_table" "orders" {
  name         = "orders"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "order_id"
  attribute { name = "order_id" type = "S" }
  server_side_encryption { enabled = true }
  tags = { Environment = "prod" }
}
```

## AWS CLI (snippet)
```bash
aws dynamodb describe-table --table-name orders
```

## Python (boto3) (snippet)
```python
import boto3
ddb = boto3.client("dynamodb")
print(ddb.list_tables()["TableNames"])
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
