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
