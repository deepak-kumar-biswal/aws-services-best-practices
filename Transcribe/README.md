# Amazon Transcribe

## Overview
- Automatic speech-to-text for batch and streaming; custom vocabularies/language models.

## Key Capabilities
- Channel identification, speaker diarization, PII redaction, medical variant.

## Limits & Quotas (use **Service Quotas** for your account/Region)
- Audio length/file size; concurrent jobs; streaming session limits.

## Best Practices (Engineering)
- Upload high-quality audio; correct sampling rates; use channel separation when possible; vocabularies for domain terms.

## Security Standards
- Encrypt inputs/outputs; VPC endpoints; KMS for S3 buckets.

## Resiliency / DR
- Chunk long audio; retry on network issues; archive transcripts.

## Observability
- Track word error rate vs. ground truth; CloudWatch metrics; capture logs.

## Cost Optimization
- Prefer batch for long audio; compress where appropriate; delete intermediates.

## Terraform (snippet)
```hcl
# Job submissions are API-based; ensure S3/KMS roles exist
```

## AWS CLI (snippet)
```bash
aws transcribe start-transcription-job --transcription-job-name demo --language-code en-US --media MediaFileUri=s3://bucket/audio.wav
```

## Python (boto3/SDK) (snippet)
```python
import boto3
ts = boto3.client("transcribe")
print(ts.list_transcription_jobs(MaxResults=5))
```
