# AWS Glue

## Overview
- Serverless data integration (ETL/ELT, catalog, crawlers, jobs, workflows).
- Spark-based ETL, Ray for Python; interactive sessions; streaming ETL.

## Key Capabilities
- Worker types (G.025X, G.1X, G.2X, G.4X, G.8X+); auto scaling; bookmarks; job parameters.
- Data Catalog as central metastore; crawlers; schema registry; Glue Studio visual jobs.
- Integration with S3, DynamoDB, JDBC, Redshift; connectors marketplace.

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Per-account DPU caps; concurrent jobs; job parameter size; connection limits.
- Worker type compute/memory constraints; max script size; bookmark storage.

## Best Practices (Engineering)
- Design for **idempotent** ETL; partition by time; use **Parquet/ORC + compression**.
- Tune parallelism (executors/slots) per worker type; enable **auto scaling**.
- Use Glue Workflows for dependency orchestration; store configs in Parameters/Secrets.

## Security Standards
- VPC endpoints for private sources; JDBC over TLS; KMS on S3/temp dirs; restrict connection secrets.
- Least-privileged job roles; limit Catalog permissions; enable data masking where needed.

## Resiliency / DR
- Checkpointing for streaming; retries with backoff; write to temp + atomic rename for idempotency.

## Observability
- CloudWatch logs/metrics; enable continuous logging; job metrics; emit lineage (Data Catalog).

## Cost Optimization
- Right-size worker types; enable auto scaling; stop idle sessions; prune small files.

## Terraform (snippet)
```hcl
resource "aws_glue_job" "etl" {
  name     = "prod-adenium-etl"
  role_arn = aws_iam_role.glue.arn
  command {
    script_location = "s3://prod-adenium-code/etl.py"
    name            = "glueetl"
    python_version  = "3"
  }
  glue_version      = "4.0"
  number_of_workers = 10
  worker_type       = "G.1X"
  default_arguments = {
    "--TempDir" = "s3://prod-adenium-temp/"
    "--job-bookmark-option" = "job-bookmark-enable"
  }
}
```

## AWS CLI (snippet)
```bash
aws glue start-job-run --job-name prod-adenium-etl --arguments file://job-args.json
```

## Python (boto3) (snippet)
```python
import boto3
glue = boto3.client("glue")
resp = glue.start_job_run(JobName="prod-adenium-etl", Arguments={"--job-bookmark-option":"job-bookmark-enable"})
print(resp["JobRunId"])
```
