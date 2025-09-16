# Amazon Translate

## Overview
- Neural machine translation at scale; real-time and batch; custom terminology.

## Key Capabilities
- Language pair coverage; parallel data; Active Custom Translation (ACT).

## Limits & Quotas (use **Service Quotas** for your account/Region)
- Character limits per request; throughput; terminology size.

## Best Practices (Engineering)
- Detect language first; cache frequent phrases; use terminology for brand/technical terms.

## Security Standards
- Encrypt text at rest in logs; minimize sensitive content; VPC endpoints.

## Resiliency / DR
- Retry throttles; batch long docs.

## Observability
- Track quality metrics; human-in-the-loop for critical content.

## Cost Optimization
- Batch for large texts; avoid repeated translations; reuse caches.

## Terraform (snippet)
```hcl
# N/A
```

## AWS CLI (snippet)
```bash
aws translate translate-text --source-language-code en --target-language-code es --text "Hello"
```

## Python (boto3/SDK) (snippet)
```python
import boto3
tr = boto3.client("translate")
print(tr.translate_text(Text="Hello", SourceLanguageCode="en", TargetLanguageCode="es")["TranslatedText"])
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
