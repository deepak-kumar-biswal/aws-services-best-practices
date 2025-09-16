# Amazon DynamoDB

## Overview
- Serverless NoSQL key-value/Document DB with single-digit ms latency.
- Modes: On-Demand, Provisioned (with auto scaling); Global Tables.

## Key Capabilities
- LSI/GSIs; Streams; TTL; PartiQL; transactions; DAX cache.

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Item size 400 KB; GSIs per table; RCUs/WCUs; partition keys and throughput limits.

## Best Practices (Engineering)
- Design for access patterns; choose proper partition keys; minimize hot partitions.
- On-Demand for spiky workloads; auto scaling for steady traffic; use Streams for CDC.

## Security Standards
- SSE-KMS; fine-grained IAM; VPC endpoints; condition keys per table/partition where applicable.

## Resiliency / DR
- Multi-AZ; **Global Tables** for multi-Region; backup & restore on schedules.

## Observability
- CloudWatch capacity/latency metrics; throttles alarms; Streams metrics.

## Cost Optimization
- Optimize item size; use TTL; reduce hot writes; choose mode appropriately.

## Terraform (snippet)
```hcl
resource "aws_dynamodb_table" "orders" {
  name         = "orders"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "order_id"
  attribute { name = "order_id" type = "S" }
  server_side_encryption { enabled = true }
  tags = { Environment = "prod" }
}
```

## AWS CLI (snippet)
```bash
aws dynamodb describe-table --table-name orders
```

## Python (boto3) (snippet)
```python
import boto3
ddb = boto3.client("dynamodb")
print(ddb.list_tables()["TableNames"])
```
