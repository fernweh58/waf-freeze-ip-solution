# WAF Fixed-Duration IP Blocking Solution

<p align="center">
  <a href="./README.md">中文</a>
</p>

This solution adds configurable fixed-duration IP blocking to AWS WAF Rate-based Rules, using AWS Lambda, Amazon DynamoDB, and AWS WAF IPSet.

## Overview

AWS WAF Rate-based Rules unblock IPs as soon as their request rate drops below the threshold. This solution enforces a fixed block duration via a dual-channel architecture:

- **Primary channel**: Lambda polls `GetSampledRequests` API every second, detecting blocked IPs in near real-time (< 2s)
- **Backup channel**: Lambda processes full WAF logs delivered to S3, catching any IPs missed by the primary channel due to API sampling limits
- **Cleanup**: A third Lambda runs every minute to remove IPs whose block duration has expired

## Architecture

```
EventBridge (1min) → SamplerFunction (internal loop 55s, polls every second)
                          ↓
                    WAF GetSampledRequests
                          ↓
                    WAF IPSet + DynamoDB

S3 ObjectCreated → LogProcessorFunction
                          ↓
                    WAF IPSet + DynamoDB

EventBridge (1min) → CleanupFunction
                          ↓
                    Remove expired IPs
```

## Prerequisites

1. CloudFront Distribution associated with a WAF WebACL — note the WebACL ARN
2. A Rate-based Rule configured in the WebACL — note the rule name
3. WAF logging enabled with delivery to S3 (direct or via Firehose) — note the S3 Bucket ARN
4. (Optional) Configure log filtering to keep only `Action = Block` records to reduce storage costs

## Deployment

Upload `freeze-ip-template.yaml` in the AWS CloudFormation console with the following parameters:

| Parameter | Description | Example |
|-----------|-------------|---------|
| `WebACLArn` | WAF WebACL ARN | `arn:aws:wafv2:us-east-1:123456789012:global/webacl/my-acl/abc` |
| `S3BucketArn` | WAF log S3 Bucket ARN | `arn:aws:s3:::aws-waf-logs-my-bucket` |
| `RateLimitRuleNames` | Rate-based Rule name(s), comma-separated | `RateLimitRule` |
| `BlockDurationMinutes` | Block duration in minutes, one per rule | `10` |

Acknowledge IAM resource creation and deploy. Wait for `CREATE_COMPLETE` (~2-3 minutes).

## Cost Estimate (us-east-1, no free tier)

| Service | Monthly Cost |
|---------|-------------|
| Lambda – SamplerFunction | ~$5.00 |
| Lambda – CleanupFunction | ~$0.30 |
| Lambda – LogProcessorFunction | Traffic-dependent |
| DynamoDB | ~$1.00 |
| CloudWatch Logs | < $0.50 |
| **Total** | **~$7/month** |

> With Lambda free tier available, baseline cost is ~$2/month.

## Notes

- `GetSampledRequests` returns at most 500 requests per call; the backup channel covers any gaps at very high traffic
- WAF IPSet default limit is 10,000 IPs; CleanupFunction ensures timely removal
- Concurrent IPSet updates may trigger `WAFOptimisticLockException`; the next cycle retries automatically
