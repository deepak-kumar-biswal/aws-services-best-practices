# Amazon Rekognition

## Overview
- Image/video analysis: labels, moderation, faces, text-in-image; custom labels.

## Key Capabilities
- Celebrity recognition; PPE detection; content moderation; stream processor for Kinesis Video.

## Limits & Quotas (use **Service Quotas** for your account/Region)
- Image size/resolution; TPS; face collection limits; video duration.

## Best Practices (Engineering)
- Respect privacy/law; obtain consent; mask faces where required; evaluate accuracy on your domain.

## Security Standards
- Encrypt collections with KMS; least-privilege; private inputs via VPC endpoints/S3 policies.

## Resiliency / DR
- Retry throttles; archive metadata; version custom label models.

## Observability
- Confidence thresholds; false positive review; CloudWatch metrics.

## Cost Optimization
- Use synchronous for small images; async/video selectively; delete unused collections.

## Terraform (snippet)
```hcl
# N/A
```

## AWS CLI (snippet)
```bash
aws rekognition detect-labels --image-bytes fileb://image.jpg
```

## Python (boto3/SDK) (snippet)
```python
import boto3
rk = boto3.client("rekognition")
print(rk.detect_labels(Image={"Bytes": open("image.jpg","rb").read()}))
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
