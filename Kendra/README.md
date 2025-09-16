# Amazon Kendra

## Overview
- Enterprise semantic search over unstructured content with connectors and FAQs.
- Supports incremental sync, facets, access control filtering.

## Key Capabilities
- Document enrichment, custom synonyms, relevance tuning, query suggestions.
- Connectors for S3, SharePoint, Confluence, Salesforce, etc.

## Limits & Quotas (use **Service Quotas** for your account/Region)
- Index size/document count; query TPS; data source/concurrent sync limits (varies by edition).

## Best Practices (Engineering)
- Normalize formats (PDF/HTML/Markdown); enrich metadata; map ACLs; tune relevance with click logs.
- Secure connectors via VPC endpoints; schedule syncs off-peak.

## Security Standards
- Encrypt index and data source with KMS; least-privileged roles; PII redaction as needed.

## Resiliency / DR
- Multi-AZ managed; export index settings; backup critical FAQs.

## Observability
- Query logs; click-through analytics; feedback loops; CloudWatch metrics.

## Cost Optimization
- Choose edition by document/query needs; optimize sync frequency; filter noisy sources.

## Terraform (snippet)
```hcl
# Placeholder for Kendra index
resource "aws_kendra_index" "main" {
  name        = "prod-knowledge"
  role_arn    = aws_iam_role.kendra.arn
  edition     = "DEVELOPER_EDITION"
}
```

## AWS CLI (snippet)
```bash
aws kendra list-indices
```

## Python (boto3/SDK) (snippet)
```python
import boto3
kd = boto3.client("kendra")
print(kd.list_indices())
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
