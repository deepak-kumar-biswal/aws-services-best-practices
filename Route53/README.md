# Amazon Route 53

## Overview
- Highly available DNS with health checks and traffic policies.
- Supports public and private hosted zones; integration with Cloud Map.

## Key Capabilities
- Routing policies: simple, weighted, latency, geolocation, geoproximity, failover, multivalue answer, IP-based.
- Health checks + DNS failover (active-active or active-passive).
- Traffic Flow (visual policies), alias targets for AWS resources (ALB/CloudFront/API GW).

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Records per hosted zone (check Service Quotas); hosted zones per account; API rate limits.
- Health check limits; traffic policy limits; reusable delegation sets quotas.

## Best Practices (Engineering)
- Use **alias** to AWS endpoints; enable health checks where failover is required.
- Separate zones per environment; use private hosted zones for internal names.
- Automate via IaC; keep TTLs balanced (low for dynamic, higher for static).

## Security Standards
- Least-privilege on change sets; DNSSEC for public zones if compliance requires.
- Audit changes via CloudTrail; restrict hosted zone modifications to pipeline roles.

## Resiliency / DR
- Active-active with multivalue/latency + health checks; active-passive with failover records.

## Observability
- Query logging to CloudWatch or S3 via VPC resolver query logging; health check metrics.

## Cost Optimization
- Minimize unnecessary health checks; consolidate hosted zones when appropriate.

## Terraform (snippet)
```hcl
resource "aws_route53_zone" "public" { name = "example.com" }
resource "aws_route53_record" "www" {
  zone_id = aws_route53_zone.public.zone_id
  name    = "www"
  type    = "A"
  alias {
    name                   = aws_lb.web.dns_name
    zone_id                = aws_lb.web.zone_id
    evaluate_target_health = true
  }
}
```

## AWS CLI (snippet)
```bash
aws route53 list-hosted-zones
```

## Python (boto3) (snippet)
```python
import boto3
r53 = boto3.client("route53")
zones = r53.list_hosted_zones()["HostedZones"]
print([z["Name"] for z in zones])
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
