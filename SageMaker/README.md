# Amazon SageMaker

## Overview
- Fully managed ML platform: notebooks, training, tuning, endpoints, pipelines, feature store.
- Supports Bring-Your-Own-Container (BYOC) and many built-in algorithms.

## Key Capabilities
- Training jobs (spot/managed spot), hyperparameter tuning, batch transform, real-time/async endpoints.
- MLOps: **SageMaker Pipelines**, Projects/CI-CD templates, Model Registry.
- Feature Store (online/offline), Clarify (bias/explainability), Data Wrangler, Autopilot.

## Limits & Quotas (use **Service Quotas** for your account/Region)
- Instance type availability per Region; endpoint per account; model package sizes; notebook limits.
- API rate limits; training job and pipeline concurrency.

## Best Practices (Engineering)
- Use **pipelines** for reproducibility; register + version every model; enable **shadow/canary** before full traffic.
- Package models in lightweight containers; pin versions; sign and scan images.
- Use **Spot Training** for cost; store artifacts in S3 with versioning.

## Security Standards
- Private subnets + VPC endpoints; IAM roles per job; encrypt S3 + EBS with KMS; restrict ECR pull.
- Use network isolation for endpoints; enable data capture with KMS; least privilege for Feature Store.

## Resiliency / DR
- Multi-AZ training where supported; endpoint auto-scaling; blue/green deploy; backups of artifacts/registry.

## Observability
- Capture invocation logs/metrics; Model Monitor on data/quality drift; CloudWatch alarms on latency/5xx.

## Cost Optimization
- Use **Spot Training**; right-size instances; auto-scale endpoints; turn off idle notebooks.
- Batch Transform for non-latency workloads; multi-model endpoints to pack small models.

## Terraform (snippet)
```hcl
resource "aws_sagemaker_endpoint_configuration" "cfg" {
  name = "prod-endpt-cfg"
  production_variants {
    model_name = aws_sagemaker_model.app.name
    initial_instance_count = 2
    instance_type = "ml.g5.xlarge"
    variant_name = "AllTraffic"
  }
}
```

## AWS CLI (snippet)
```bash
aws sagemaker list-endpoints
```

## Python (boto3/SDK) (snippet)
```python
import boto3
sm = boto3.client("sagemaker")
print([e["EndpointName"] for e in sm.list_endpoints()["Endpoints"]])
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
