# Amazon RDS

## Overview
- Managed relational databases: MySQL, PostgreSQL, MariaDB, SQL Server, Oracle.
- Deployment types: Single-AZ, Multi-AZ Instance, **Multi-AZ Cluster** (writer + 2 readers).

## Key Capabilities
- Automated backups, snapshots, PITR; read replicas (varies by engine).
- Storage types: gp3, io1/io2; Performance Insights; IAM database auth (MySQL/Postgres).
- Proxy via RDS Proxy; integration with Secrets Manager.

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Instance count per Region; storage caps; IOPS caps; connections per instance class.
- Parameter group/option group limits; snapshot quotas.

## Best Practices (Engineering)
- Use **Multi-AZ** for HA; choose **Multi-AZ Cluster** for better write latency/read scale.
- Right-size instance + storage; allocate enough RAM for working set; tune connections pool.
- Automate minor version upgrades with maintenance windows; enforce backups & retention.

## Security Standards
- Private subnets; SG least-privilege; **SSE-KMS**; require TLS. No public access.
- Rotate credentials via Secrets Manager; IAM auth for MySQL/Postgres where viable.

## Resiliency / DR
- Test failovers; snapshots + cross-Region copy for DR; PITR validated regularly.

## Observability
- Enhanced monitoring; Performance Insights; engine logs to CloudWatch; alarms on CPU/lag/storage.

## Cost Optimization
- Use gp3 with tuned throughput/IOPS; Stop/Start for dev; avoid overprovisioned IOPS; reserved instances or RI/Savings Plans for steady prod.

## Terraform (snippet)
```hcl
resource "aws_db_instance" "app" {
  identifier              = "prod-adenium-db"
  engine                  = "postgres"
  engine_version          = "16"
  instance_class          = "db.r6g.large"
  allocated_storage       = 200
  storage_type            = "gp3"
  db_subnet_group_name    = aws_db_subnet_group.app.name
  vpc_security_group_ids  = [aws_security_group.db.id]
  backup_retention_period = 7
  multi_az                = true
  publicly_accessible     = false
  storage_encrypted       = true
  kms_key_id              = aws_kms_key.db.arn
  username                = "appuser"
  password                = var.db_password
  skip_final_snapshot     = true
  tags = { Environment = "prod", Application = "adenium" }
}
```

## AWS CLI (snippet)
```bash
aws rds failover-db-cluster --db-cluster-identifier prod-adenium # for Multi-AZ Cluster
```

## Python (boto3) (snippet)
```python
import boto3
rds = boto3.client("rds")
dbs = rds.describe_db_instances()["DBInstances"]
print([d["DBInstanceIdentifier"] for d in dbs])
```
