# Amazon Comprehend

## Overview
- NLP APIs for language detection, sentiment, key phrases, entities, PII redaction; custom classifiers/NER.

## Key Capabilities
- Batch and real-time; custom models; PII detection/redaction; targeted sentiment.

## Limits & Quotas (use **Service Quotas** for your account/Region)
- Throughput per endpoint; document size limits; job concurrency.

## Best Practices (Engineering)
- Pre-clean text; handle language detection first; cache results; evaluate on domain data.

## Security Standards
- Encrypt outputs with KMS; private VPC endpoints; least-privileged roles.

## Resiliency / DR
- Retry transient errors; batch large jobs; snapshot custom models.

## Observability
- Track confidence scores; error rates; latency; CloudWatch metrics.

## Cost Optimization
- Batch where possible; avoid reprocessing unchanged text; choose custom models only when needed.

## Terraform (snippet)
```hcl
# Example custom classifier is out-of-scope; use IAM + jobs
```

## AWS CLI (snippet)
```bash
aws comprehend detect-sentiment --language-code en --text "I love this product!"
```

## Python (boto3/SDK) (snippet)
```python
import boto3
comp = boto3.client("comprehend")
print(comp.detect_sentiment(Text="Great job!", LanguageCode="en"))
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
