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
