# Amazon Athena

## Overview
- Serverless SQL over S3 (Presto/Trino under the hood).
- Workgroups, query result locations, data catalog integration.

## Key Capabilities
- CTAS/INSERT INTO; partition projection; federated queries; Iceberg support.
- Supports columnar formats (Parquet/ORC) and compression (Snappy/GZIP/Zstd).

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Per-query concurrency; result set & query string limits; partition count/timeouts on massive catalogs.
- Workgroup data usage controls; engine version controls.

## Best Practices (Engineering)
- Partition by time/tenant; **compress + columnar** to reduce TB scanned.
- Use partition projection or Glue crawlers; avoid millions of tiny files.
- Use workgroups with query limits + CloudWatch metrics; set output location per env.

## Security Standards
- S3 access via least-privileged policies; encrypt query results with KMS; require TLS.
- Use row/column-level controls upstream (Lake Formation) if needed.

## Resiliency / DR
- Athena is regional/managed; ensure S3 is versioned and replicated as per DR strategy.

## Observability
- CloudWatch metrics per workgroup; audit via CloudTrail data events; named queries in code.

## Cost Optimization
- Main cost is **data scanned** → optimize layout, compression, partitions; use `SELECT columns` not `*`.

## Terraform (snippet)
```hcl
resource "aws_athena_workgroup" "wg" {
  name = "prod-analytics"
  configuration {
    result_configuration {
      output_location = "s3://prod-adenium-athena-results/"
      encryption_configuration { encryption_option = "SSE_KMS" }
    }
    enforce_workgroup_configuration = true
    bytes_scanned_cutoff_per_query  = 10737418240 # 10 GiB
  }
}
```

## AWS CLI (snippet)
```bash
aws athena start-query-execution \
  --work-group prod-analytics \
  --query-string "SELECT count(*) FROM lake.sales WHERE dt >= date '2025-09-01'"
```

## Python (boto3) (snippet)
```python
import boto3
ath = boto3.client("athena")
resp = ath.start_query_execution(
    QueryString="SELECT 1",
    WorkGroup="prod-analytics"
)
print(resp["QueryExecutionId"])
```
