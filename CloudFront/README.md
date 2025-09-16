# Amazon CloudFront

## Overview
- Global CDN for static/dynamic content; integrates with S3, ALB, API Gateway.
- Security at edge: AWS WAF, Shield, geo restrictions, signed URLs/cookies.

## Key Capabilities
- Origin Access Control (OAC) for S3; cache policies; origin request policies; functions@edge/CloudFront Functions.

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Behaviors per distribution; distribution count per account; invalidation rate limits.

## Best Practices (Engineering)
- Use **OAC** to lock S3 buckets; TLS1.2+; HSTS; compress at edge; cache-busting via versioned paths.
- Separate behaviors for static vs API; tune TTLs; origin shields for high cache hit ratio.

## Security Standards
- Enable WAF; geo/IP blocks as needed; signed URLs for private content; S3 block public access with OAC only.

## Resiliency / DR
- Multi-origin failover (primary/secondary) with health checks; regional edge caches.

## Observability
- Real-time metrics; standard logs to S3/Kinesis; CloudWatch metrics; attack logs in WAF.

## Cost Optimization
- Compress and cache; minimize invalidations; choose price class appropriately.

## Terraform (snippet)
```hcl
resource "aws_cloudfront_distribution" "cdn" {
  enabled = true
  origin {
    domain_name = aws_s3_bucket.data.bucket_regional_domain_name
    origin_id   = "s3-origin"
    s3_origin_config { origin_access_identity = null } # Prefer OAC via separate resource
  }
  default_cache_behavior {
    allowed_methods  = ["GET","HEAD"]
    cached_methods   = ["GET","HEAD"]
    target_origin_id = "s3-origin"
    viewer_protocol_policy = "redirect-to-https"
  }
  default_root_object = "index.html"
  price_class = "PriceClass_100"
}
```

## AWS CLI (snippet)
```bash
aws cloudfront list-distributions
```

## Python (boto3) (snippet)
```python
import boto3
cf = boto3.client("cloudfront")
print([d["Id"] for d in cf.list_distributions().get("DistributionList",{}).get("Items",[])])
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
