# Amazon EC2

## Overview
- Elastic compute with multiple instance families (general, compute, memory, storage, GPU, accelerated).
- Purchase models: On-Demand, Spot, Savings Plans, Reserved (regional/zonals).
- Use Auto Scaling groups (ASG) behind ALB/NLB for elasticity and HA.

## Key Capabilities
- Latest-gen **Graviton** (ARM64) for perf/$; Nitro-based ENA networking.
- Launch templates + versions; mixed instance policies for Spot/On-Demand.
- SSM Agent for patching, Session Manager (no inbound SSH).
- EBS: gp3/io2, encryption-by-default with KMS; instance store for ephemeral.
- Placement groups (cluster/spread/partition) for HPC or AZ fault isolation.

## Limits & Quotas (check **Service Quotas** for your account/Region)
- vCPU-based On-Demand and Spot quotas per Region (request increases).
- Elastic IPs per Region; Security groups per VPC; ENI per instance type.
- API rate limits; instance launch volumes; check Service Quotas.

## Best Practices (Engineering)
- Prefer **ASG + ALB** with target tracking; immutable rolling deployments.
- Use **Graviton** where supported; right-size via **Compute Optimizer**.
- Bake AMIs with CIS hardening (Packer) + SSM Patch Manager baselines.
- Store bootstrap in **user data** or SSM documents; avoid snowflake servers.
- Tags required; lifecycle hooks for draining; health checks from ALB.

## Security Standards
- Use instance **IAM roles**; no static keys on hosts.
- Security groups: least-privilege ingress; deny 0.0.0.0/0 admin; use SSM Session Manager.
- Encrypt EBS with **CMKs**; enforce IMDSv2; disable password auth.
- Centralize OS logs to CloudWatch; restrict outbound with egress rules.

## Resiliency / DR
- Multi-AZ via ASG; multiple subnets per AZ; cross-zone load balancing.
- Use **Route 53** health checks for regional failover.
- Backups: AMI + EBS snapshots; document RTO/RPO; test restores.

## Observability
- CW metrics (CPU, status checks), detailed monitoring; custom app metrics.
- CW Logs agent/Fluent Bit to ship logs; alarms on health, CPU, disk, status.
- SSM inventory + patch compliance; EC2 instance status alarms.

## Cost Optimization
- Savings Plans for steady workloads; Spot for stateless/Batch.
- gp3 for cheaper EBS; turn on EBS fast snapshot restore only where needed.
- Scale-to-zero nonprod via schedules; rightsizing reports.

## Terraform (snippet)
```hcl
resource "aws_launch_template" "web" {
  name_prefix   = "prod-web-"
  image_id      = var.ami_id
  instance_type = "t4g.medium"
  iam_instance_profile { name = aws_iam_instance_profile.web.name }
  vpc_security_group_ids = [aws_security_group.web.id]
  user_data = base64encode(file("user-data.sh"))
}
resource "aws_autoscaling_group" "web" {
  name                      = "prod-web-asg"
  desired_capacity          = 3
  max_size                  = 6
  min_size                  = 3
  vpc_zone_identifier       = var.private_subnet_ids
  launch_template {
    id      = aws_launch_template.web.id
    version = "$Latest"
  }
  target_group_arns = [aws_lb_target_group.web.arn]
  tag { key = "Environment" value = "prod" propagate_at_launch = true }
}
```

## AWS CLI (snippet)
```bash
aws ec2 describe-service-quotas --service-code ec2
aws autoscaling update-auto-scaling-group --auto-scaling-group-name prod-web-asg --desired-capacity 4
```

## Python (boto3) (snippet)
```python
import boto3
ec2 = boto3.client("ec2")
resp = ec2.describe_instances(Filters=[{"Name":"tag:Application","Values":["adenium"]}])
for r in resp["Reservations"]:
    for i in r["Instances"]:
        print(i["InstanceId"], i["State"]["Name"])
```
