# Amazon Bedrock (Foundation Models, Agents, Knowledge Bases, Guardrails)

## Overview
- Managed access to multiple **foundation models (FMs)** via unified API.
- Supports **Agents**, **Knowledge Bases** (RAG), and **Guardrails** for policy and safety.
- Invocations: text, chat, embeddings, image, multi-modal (where model supports).

## Key Capabilities
- Model providers (Anthropic, Meta, Amazon, Mistral, Cohere, Stability, etc.) vary by Region.
- **Agents** orchestrate tools and multi-step tasks; **Knowledge Bases** add RAG over vector stores.
- **Guardrails** enforce content filters, topic restrictions, PII redaction, and prompt shields.

## Limits & Quotas (use **Service Quotas** for your account/Region)
- Per-model TPS/TPM and throughput vary by Region/provider; check Service Quotas.
- Async vs streaming limits; request/response token limits per model; embedding dims vary.

## Best Practices (Engineering)
- Use **inference profiles** and **model selection** per task; capture prompts/outputs for eval (redacted).
- Separate **system prompts**; implement **prompt versioning**; store eval datasets & metrics.
- For RAG: chunking, semantic filters, metadata, and **freshness** strategies; cache embeddings.

## Security Standards
- Use **VPC endpoints** (PrivateLink) for private connectivity; **KMS** for encryption at rest.
- Apply **Guardrails**; redact PII; log prompts to a **redacted store**; restrict bedrock:InvokeModel with conditions.
- Isolate Knowledge Bases per tenant; encrypt vector store; least-privilege IAM on data sources.

## Resiliency / DR
- Graceful fallback across models/providers; implement **circuit breakers** and retries.
- Cache results for deterministic prompts; multi-Region failover where supported.

## Observability
- Capture **latency, token usage, error rates**; structured prompt/response logs; evaluation scores.
- Use CloudWatch metrics; add tracing for tool invocations in Agents.

## Cost Optimization
- Choose cost-efficient models for background tasks; batch embeddings; use max_tokens sensibly; apply caching.
- Monitor per-model spend by **tagging** and workgroup-like isolation.

## Terraform (snippet)
```hcl
# Placeholder: Bedrock control plane is permission-driven; use IAM + data stores
resource "aws_iam_role" "bedrock_app" {
  name = "bedrock-app-role"
  assume_role_policy = data.aws_iam_policy_document.assume.json
}
```

## AWS CLI (snippet)
```bash
aws bedrock list-foundation-models
aws bedrock-runtime invoke-model --model-id anthropic.claude-3-5-sonnet-2024-xx --body file://prompt.json
```

## Python (boto3/SDK) (snippet)
```python
import boto3, json
br = boto3.client("bedrock-runtime")
resp = br.invoke_model(
    modelId="anthropic.claude-3-5-sonnet-2024-xx",
    body=json.dumps({"messages":[{"role":"user","content":"Hello"}],"max_tokens":256}).encode("utf-8"),
    contentType="application/json",
    accept="application/json"
)
print(resp["contentType"])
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
