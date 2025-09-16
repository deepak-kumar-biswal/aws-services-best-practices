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


## Service Architecture Patterns
- Single instance w/ EBS (dev)
- **ASG + ALB** (prod HA)
- Spot ASG for stateless/batch
- Partition placement for HPC
- Golden AMI + Immutable rollout


## Networking & VPC Guidance
- Private subnets for instances; ALB in public; one **NAT GW per AZ**
- SGs: only 80/443 from ALB; SSM Session Manager for admin
- VPC endpoints: S3/DDB (gateway), SSM/KMS/etc (interface)


## Monitoring & Observability (CW/X-Ray)
- Detailed monitoring; CW alarms on CPU, status checks, ELB 5xx; structured app logs to CW Logs
- Traces from app to downstream; dashboards per SLO


## Compliance & Governance Notes
- Map to **CIS AWS Foundations**: no public SSH, EBS encrypted, CloudTrail on, IMDSv2
- Document data residency; tagging and backup policies


## Disaster Recovery / Resiliency Patterns
- Multi-AZ ASG; AMI + snapshot backups; Route53 failover across Regions where needed


## CI/CD Integration
- Bake AMIs via Packer; deploy via ASG immutable; policy-as-code checks; change approvals for prod


## Common Pitfalls / Anti-Patterns
- Logging into servers for config drift; public SSH; single-AZ; no health checks; unmanaged EBS encryption


## Reference Architectures & Diagrams
### ASCII: ALB + ASG (Multi-AZ)

            +-------------------- Route 53 (A/AAAA/ALIAS) --------------------+
                                      |
                                   (ALB - HTTPS, WAF)
                                      |
                 +--------------------+--------------------+
                 |                                         |
            [AZ-a Subnets]                            [AZ-b Subnets]
            Private-App: EC2 (ASG)                    Private-App: EC2 (ASG)
                 |                                         |
         NAT GW (per AZ)                            NAT GW (per AZ)
                 \____________________  VPC  ___________________/
                         |        VPC Endpoints (S3, DDB, SSM, KMS)        |
                         +--------------------------------------------------+

- Draw.io source: `diagrams/ec2-alb-asg.drawio`


## Security Threat Model
- **Spoofing**: Compromised credentials → **MFA/SSO, no long-lived keys**, IMDSv2 only.
- **Tampering**: Malware on hosts → **SSM Patch Baselines**, hardened AMIs, EDR.
- **Repudiation**: Missing audit → **CloudTrail**, SSM session logging.
- **Info Disclosure**: Open SGs → restrict CIDRs, private endpoints, KMS everywhere.
- **DoS**: L4/L7 floods → **WAF/Shield**, autoscaling, rate limits.
- **Elevation**: Overbroad IAM → least-privilege, permission boundaries, `iam:PassRole` scoped.


## Performance Tuning Tips
- Prefer **Graviton**; use ENA; tune HTTP keep-alive; right-size EBS gp3 IOPS/throughput; warm ELB targets before cutover


## Infrastructure as Code (CloudFormation & CDK)
### CloudFormation
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  LaunchTemplate:
    Type: AWS::EC2::LaunchTemplate
    Properties:
      LaunchTemplateData:
        ImageId: ami-xxxxxxxx
        InstanceType: t4g.medium
        IamInstanceProfile: { Name: !Ref InstanceProfile }
  InstanceProfile:
    Type: AWS::IAM::InstanceProfile
    Properties:
      Roles: [ !Ref InstanceRole ]
  InstanceRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal: { Service: ec2.amazonaws.com }
            Action: sts:AssumeRole
```

### CDK (TypeScript)
```ts
import * as cdk from 'aws-cdk-lib';
import { aws_ec2 as ec2, aws_iam as iam } from 'aws-cdk-lib';

export class Ec2AsgStack extends cdk.Stack {
  constructor(scope: cdk.App, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    const vpc = ec2.Vpc.fromLookup(this, 'Vpc', { isDefault: false, vpcId: 'vpc-xxxx' });
    const role = new iam.Role(this, 'Role', {
      assumedBy: new iam.ServicePrincipal('ec2.amazonaws.com')
    });
    const lt = new ec2.LaunchTemplate(this, 'LT', {
      machineImage: ec2.MachineImage.latestAmazonLinux2023({ cpuType: ec2.CpuType.ARM_64 }),
      instanceType: ec2.InstanceType.of(ec2.InstanceClass.T4G, ec2.InstanceSize.MEDIUM),
      role
    });
    new ec2.AutoScalingGroup(this, 'ASG', {
      vpc,
      minCapacity: 3,
      maxCapacity: 6,
      launchTemplate: lt,
      vpcSubnets: { subnetType: ec2.SubnetType.PRIVATE_WITH_EGRESS }
    });
  }
}
```


## Cost Modeling Examples
### ROM Cost Table (example)

| Component | Qty | Unit | Assumption | Est. Monthly |
|---|---:|---|---|---:|
| ALB (hours) | 730 | hr | 1 ALB, us-east-1 | ~$20 |
| ALB LCU | 10 | LCU-hr | Light traffic | ~$80 |
| EC2 t4g.medium | 3 | inst | On-Demand | ~$75 |
| EBS gp3 | 300 | GB | 3×100GB | ~$24 |
| NAT GW | 2 | GW-hr | Per AZ | ~$73 |
| NAT data | 200 | GB | Egress via NAT | ~$9 |
| **Total** |  |  |  | **~$281/mo** |

> Use Savings Plans/Spot for reductions; verify with the AWS Pricing Calculator.
