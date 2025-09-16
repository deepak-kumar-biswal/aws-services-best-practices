# Amazon EKS

## Overview
- Managed Kubernetes control plane with worker nodes on EC2 or Fargate.
- Integrates with IAM, VPC CNI, ALB Ingress, IRSA.

## Key Capabilities
- Managed node groups; Fargate profiles; Cluster Autoscaler; Karpenter; EBS/EFS CSI.
- IRSA (IAM Roles for Service Accounts); Secrets via External Secrets; OIDC providers.

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Cluster count; nodes per cluster; ENI/IP limits per instance; API rate limits.
- Addon/versions lifecycle.

## Best Practices (Engineering)
- Use **IRSA**; private API endpoint; separate node groups per workload; enforce Pod Security.
- Network: VPC CNI with right IP capacity; Calico or Cilium for network policy if needed.
- Use GitOps (ArgoCD/Flux); OPA/Gatekeeper/PSA; separate namespaces per team.

## Security Standards
- Least-privileged IAM mappings; restrict `system:masters`; audit logs to CloudWatch; encrypt secrets via KMS.
- Restrict LoadBalancer exposure; use NLB/ALB with WAF as needed.

## Resiliency / DR
- Multi-AZ node groups; PDBs; HPA/VPA; backups of etcd (via Velero) and PV snapshots.

## Observability
- CloudWatch Container Insights; Prometheus/Grafana; tracing via OpenTelemetry; logs to central.

## Cost Optimization
- Right-size nodes; use **Graviton**; cluster autoscaling; binpack via Karpenter; spot for non-critical.

## Terraform (snippet)
```hcl
resource "aws_eks_cluster" "main" {
  name     = "prod-adenium"
  role_arn = aws_iam_role.eks.arn
  vpc_config { subnet_ids = var.private_subnet_ids }
  version  = "1.30"
}
```

## AWS CLI (snippet)
```bash
aws eks list-clusters
```

## Python (boto3) (snippet)
```python
import boto3
eks = boto3.client("eks")
print(eks.list_clusters()["clusters"])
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
