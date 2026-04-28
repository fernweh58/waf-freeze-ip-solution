# WAF 固定时长 IP 封禁方案

<p align="center">
  <a href="./README_EN.md">English</a>
</p>

本方案通过 AWS Lambda、Amazon DynamoDB 和 AWS WAF IPSet，为 AWS WAF Rate-based Rules 触发的 IP 封禁添加可配置的固定时长。支持 CloudFront（Global）和 ALB/API Gateway（Regional）两种 WAF 部署模式。

## 方案概览

AWS WAF Rate-based Rules 的原生封禁是"即时恢复"的——一旦 IP 请求频率回落到阈值以下，封禁通常在 30 秒内自动解除。本方案通过双通道架构实现固定时长封禁：

- **主通道**：Lambda 每秒轮询 `GetSampledRequests` API，近实时检测被封禁 IP
- **备份通道**：Lambda 处理投递到 S3 的 WAF 完整日志，捕获主通道因采样限制可能遗漏的 IP
- **解封**：第三个 Lambda 每分钟运行，移除封禁时长已到期的 IP

## 架构图

```
EventBridge (1min) → SamplerFunction (内部循环 55s，每秒轮询)
                          ↓
                    WAF GetSampledRequests
                          ↓
                    WAF IPSet + DynamoDB

S3 ObjectCreated → LogProcessorFunction
                          ↓
                    WAF IPSet + DynamoDB

EventBridge (1min) → CleanupFunction
                          ↓
                    移除过期 IP
```

## 前置条件

1. CloudFront Distribution 或 ALB/API Gateway 已关联 WAF WebACL，记录 WebACL ARN
2. WebACL 中已配置 Rate-based Rule，记录规则的 **MetricName**（在规则的 VisibilityConfig 中，可能与规则名不同）
3. WAF 日志已启用投递到 S3（支持直接投递或通过 Firehose），记录 S3 Bucket ARN
4. （可选）配置日志过滤，仅保留 `Action = Block` 的记录，降低存储费用

## 部署

在 AWS CloudFormation 控制台上传 `freeze-ip-template.yaml`，填写以下参数：

| 参数 | 说明 | 示例 |
|------|------|------|
| `WAFScope` | WAF 部署模式：`CLOUDFRONT`（CloudFront）或 `REGIONAL`（ALB/API Gateway） | `CLOUDFRONT` |
| `WebACLArn` | WAF WebACL ARN | `arn:aws:wafv2:us-east-1:123456789012:global/webacl/my-acl/abc` |
| `S3BucketArn` | WAF 日志 S3 Bucket ARN | `arn:aws:s3:::aws-waf-logs-my-bucket` |
| `RateLimitRuleNames` | Rate-based Rule 的 MetricName，多个用逗号分隔 | `RateLimitRule` |
| `BlockDurationMinutes` | 封禁时长（分钟），与规则一一对应 | `10` |

> **注意**：`RateLimitRuleNames` 需要填写规则的 **MetricName**（而非规则名称），两者可能不同。可在 WAF 控制台规则的 CloudWatch metric name 字段确认。

勾选 IAM 资源确认后创建，等待 `CREATE_COMPLETE`（约 2-3 分钟）。

## 成本估算（us-east-1，无免费额度）

| 服务 | 月度成本 |
|------|----------|
| Lambda – SamplerFunction | ~$5.00 |
| Lambda – CleanupFunction | ~$0.30 |
| Lambda – LogProcessorFunction | ~$0.15* |
| DynamoDB | ~$1.00 |
| CloudWatch Logs | < $0.50 |
| **合计** | **~$7/月** |

\*按每天 1,000 个日志文件、128MB 内存、平均执行 2 秒估算。

> 如账号 Lambda 免费额度未被占用，基础成本约 $2/月。

## 注意事项

- `GetSampledRequests` 每次最多返回 500 条，极高流量下依赖备份通道补全
- WAF IPSet 上限 10,000 个 IP（固定配额，不可调整），CleanupFunction 确保及时清理
- 三个 Lambda 函数均已内置 `WAFOptimisticLockException` 指数退避重试（最多 5 次）
- `UpdateIPSet` 后变更传播到所有边缘节点需要几秒到几分钟
- WAF API 限流：`GetSampledRequests` 5 req/sec，`UpdateIPSet` 1 req/sec（per-account per-Region）
