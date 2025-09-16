# Amazon Forecast

## Overview
- Time-series forecasting with AutoPredictor; supports related time series and metadata.

## Key Capabilities
- Predictor training, accuracy metrics, batch inference; quantiles; explainability.

## Limits & Quotas (use **Service Quotas** for your account/Region)
- Dataset sizes; import jobs; forecasts per account; concurrency.

## Best Practices (Engineering)
- Proper time granularity; holiday/events regressors; backtesting windows; rolling evaluations.

## Security Standards
- Encrypt data at rest; restrict S3 buckets; IAM least-privilege.

## Resiliency / DR
- Re-train periodically; snapshot predictors; fallback naive baselines.

## Observability
- Monitor MAPE/wQL; track forecast drift vs. actuals.

## Cost Optimization
- Delete old predictors/forecasts; batch predictions; avoid duplicative datasets.

## Terraform (snippet)
```hcl
# N/A
```

## AWS CLI (snippet)
```bash
aws forecast list-datasets
```

## Python (boto3/SDK) (snippet)
```python
import boto3
fc = boto3.client("forecast")
print(fc.list_datasets())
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
