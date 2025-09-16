# Amazon Transcribe

## Overview
- Automatic speech-to-text for batch and streaming; custom vocabularies/language models.

## Key Capabilities
- Channel identification, speaker diarization, PII redaction, medical variant.

## Limits & Quotas (use **Service Quotas** for your account/Region)
- Audio length/file size; concurrent jobs; streaming session limits.

## Best Practices (Engineering)
- Upload high-quality audio; correct sampling rates; use channel separation when possible; vocabularies for domain terms.

## Security Standards
- Encrypt inputs/outputs; VPC endpoints; KMS for S3 buckets.

## Resiliency / DR
- Chunk long audio; retry on network issues; archive transcripts.

## Observability
- Track word error rate vs. ground truth; CloudWatch metrics; capture logs.

## Cost Optimization
- Prefer batch for long audio; compress where appropriate; delete intermediates.

## Terraform (snippet)
```hcl
# Job submissions are API-based; ensure S3/KMS roles exist
```

## AWS CLI (snippet)
```bash
aws transcribe start-transcription-job --transcription-job-name demo --language-code en-US --media MediaFileUri=s3://bucket/audio.wav
```

## Python (boto3/SDK) (snippet)
```python
import boto3
ts = boto3.client("transcribe")
print(ts.list_transcription_jobs(MaxResults=5))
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
