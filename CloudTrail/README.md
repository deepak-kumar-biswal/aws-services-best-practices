# AWS CloudTrail

## Overview
- Records API activity and data events; critical for audit and forensics.
- Organization trails for centralized governance.

## Key Capabilities
- Event history; multi-Region/org trails; data events (S3, Lambda, DynamoDB Streams, etc.).
- S3 delivery with SSE-KMS; CloudTrail Lake for analytics; Insights for anomaly detection.

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Trails per Region; event selectors; CloudTrail Lake ingestion/retention limits.

## Best Practices (Engineering)
- Enable **org-wide, multi-Region** trail; encrypt with CMK; log **data events** for critical buckets/functions.
- Write to dedicated log bucket; block deletes; lifecycle + object lock (if required).

## Security Standards
- Restrict trail changes; SCP deny disabling CloudTrail; KMS key policy scoped to CloudTrail + auditors.

## Resiliency / DR
- Cross-Region replication of logs (if required); integrity validation; digest files enabled.

## Observability
- Forward logs to SIEM; alerts for DeleteTrail/StopLogging/PutBucketPolicy on log bucket.

## Cost Optimization
- Scope data events to critical resources; use Lake for targeted analytic needs.

## Terraform (snippet)
```hcl
resource "aws_cloudtrail" "org" {
  name                       = "org-trail"
  is_organization_trail      = true
  is_multi_region_trail      = true
  s3_bucket_name             = aws_s3_bucket.trail.id
  kms_key_id                 = aws_kms_key.trail.arn
  include_global_service_events = true
}
```

## AWS CLI (snippet)
```bash
aws cloudtrail create-trail --name org-trail --is-organization-trail --is-multi-region-trail --s3-bucket-name org-trail-logs
```

## Python (boto3) (snippet)
```python
import boto3
ct = boto3.client("cloudtrail")
print(ct.describe_trails(includeShadowTrails=True))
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
