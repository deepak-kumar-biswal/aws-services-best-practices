# Amazon CloudWatch

## Overview
- Metrics, logs, alarms, dashboards, and events for AWS and applications.

## Key Capabilities
- Logs with KMS encryption; metric filters; Contributor Insights; Log classes (Standard/IA).
- Dashboards; Anomaly Detection; Synthetics canaries; X-Ray integration.

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Metric/Log limits; retention policies; API rate limits; dashboards per account.

## Best Practices (Engineering)
- Set **log retention** explicitly; encrypt log groups with CMKs; structured JSON logs.
- Use alarms on SLOs; group dashboards per service; filter patterns for errors.
- Use log class IA for archival patterns where supported.

## Security Standards
- Restrict logs access; encrypt with CMKs; IAM conditions on log group ARNs.

## Resiliency / DR
- Multi-Region dashboards for global views; export logs to S3 for long-term archival.

## Observability
- Adopt **RED/USE** metrics; emit custom business KPIs; sample traces with X-Ray.

## Cost Optimization
- Reduce log verbosity; set retention; use log class IA for older data; aggregate metrics.

## Terraform (snippet)
```hcl
resource "aws_cloudwatch_log_group" "app" {
  name              = "/aws/adenium/app"
  retention_in_days = 120
  kms_key_id        = aws_kms_key.app.arn
}
```

## AWS CLI (snippet)
```bash
aws logs put-retention-policy --log-group-name /aws/adenium/app --retention-in-days 120
```

## Python (boto3) (snippet)
```python
import boto3
logs = boto3.client("logs")
logs.put_retention_policy(logGroupName="/aws/adenium/app", retentionInDays=120)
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
