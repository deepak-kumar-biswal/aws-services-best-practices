# Amazon Polly

## Overview
- Text-to-speech with neural voices; SSML support; lexicons.

## Key Capabilities
- Neural TTS, voice styles, speech marks; real-time or batch synthesis.

## Limits & Quotas (use **Service Quotas** for your account/Region)
- Character limits per request; voice/region availability.

## Best Practices (Engineering)
- Cache generated audio; use SSML for pronunciation; test loudness/bitrate for device targets.

## Security Standards
- Restrict IAM; encrypt output files; avoid sensitive text in logs.

## Resiliency / DR
- Retry throttles; fallback to standard voices if neural unavailable.

## Observability
- Track synthesis latency/errors; monitor content queue sizes.

## Cost Optimization
- Pre-generate common phrases; choose sample rates/bitrates wisely.

## Terraform (snippet)
```hcl
# N/A
```

## AWS CLI (snippet)
```bash
aws polly synthesize-speech --voice-id Joanna --output-format mp3 --text "Hello"
```

## Python (boto3/SDK) (snippet)
```python
import boto3
pl = boto3.client("polly")
print(pl.synthesize_speech(VoiceId="Joanna", OutputFormat="mp3", Text="Hello")["ContentType"])
```
