# Agent Note: DeepSeek reasoning passback auto-retry

Status: implemented

[English](2026-08-26-deepseek-reasoning-passback-auto-retry.md) | 中文

## Problem

DeepSeek 思考模式请求会拒绝整个对话——当历史中的某个 assistant 工具调用轮次回放时缺少 `reasoning_content`，API 返回 HTTP 400 并提示 "The `reasoning_content` in the thinking mode must be passed back to the API." 如果一个轮次是在思考关闭时记录的（之后又在启用思考的请求中回放），它没有推理块，因此 `serializeAssistant` 发送了 `tool_calls` 却没有 `reasoning_content`。该错误也是终局的：`httpErrorCode` 将 400 映射为 `INVALID_REQUEST`，该码不在默认的可重试集合中，因此 `dsh-llm-retry` 让该轮次失败，且该会话的后续每个请求都同样失败。

## Decision

两项改动使该错误可以自愈。

`serializeAssistant` 在每个工具调用轮次上都保持 `reasoning_content` 存在：记录内容中没有推理块的轮次，将该字段序列化为 `""` 而非省略。这扩展了[之前每个推理轮次都回传的规则](2026-08-19-deepseek-reasoning-passback-every-turn.zh.md)；不含推理且未调用工具的轮次仍然不发出该字段，因此非思考轮次的行为不变。

`httpErrorCode` 将特定的 400（提供方稳定的提示文字中包含 `reasoning_content` "must be passed back"）归类为新的规范码 `REASONING_PASSBACK`，该码已加入 `DEFAULT_RETRYABLE_CODES`。重试时，循环重新序列化对话，因此修正后的序列化将该字段放入请求中，重试的请求就会成功。

## Alternatives considered

- **不加序列化修复就重试。** 400 在请求体上是确定性的：同样的回放同样失败。只有当回放内容不同时重试才有意义，这就需要序列化改动。
- **让 `INVALID_REQUEST` 可重试。** 这会重试所有真正的 400——错误的工具 schema、不支持的参数、格式错误的输入——每个都会用退避重试五次，且没有一个能在重放时成功。独立的码将恢复范围限定在唯一一个可修复的失败上。
- **在 `dsh-llm-retry` 内部匹配消息文本。** 恢复扩展点必须解析提供方文本来做决策，这违反了错误契约：码是路由表面，绝不是消息文本。
- **用 `Config` 开关控制空字段回传。** 与[之前的笔记](2026-08-19-deepseek-reasoning-passback-every-turn.zh.md)的拒绝理由相同：设置错误会在部署边界静默失败。

## Consequences

`REASONING_PASSBACK` 是 `dsh-llm` 中一个新的公开错误码，也是共享默认可重试集合的成员。默认策略中每个提供方路由都继承它；只有 DeepSeek 适配器会发出该码，因此其他路由不受影响。重试保持有界（默认五次，带退避），而回传错误只需要一次。空字段不增加 token 也不改变缓存窗口：它在请求间固定在该轮次的位置上。

已经中毒的会话在下一个请求（失败轮次的重试，或任何新轮次）中自动恢复，因为两者都会重新序列化历史，此时字段已存在。

## Testing

`tests/serialize.spec.ts` 固定了不含推理块的工具调用轮次的空回传形态。`tests/adapter.spec.ts` 固定了 `httpErrorCode` 将思考模式 400 归类为 `REASONING_PASSBACK`，同时其他 400 保持为 `INVALID_REQUEST`。`tests/retry-policy.spec.ts` 固定了 `REASONING_PASSBACK` 在不可变的默认可重试集合中。`tests/transport-recovery.spec.ts` 驱动真实适配器上组装好的 agent 循环对接 mock 服务器：将未记录推理的工具调用轮次回放到 `reasoning_passback_error` 400，循环调度一次 `REASONING_PASSBACK` 重试，重试请求在工具调用轮次上携带 `reasoning_content` 并完成该轮次。`tests/adapter.e2e.ts` 覆盖真实 API（无密钥运行的 CI 跳过它）。