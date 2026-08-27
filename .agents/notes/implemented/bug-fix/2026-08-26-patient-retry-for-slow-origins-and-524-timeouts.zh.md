# Agent Note: Patient retry for slow origins and Cloudflare 524 timeouts

Status: implemented

[English](2026-08-26-patient-retry-for-slow-origins-and-524-timeouts.md) | 中文

## Problem

经由 Cloudflare 等网关路由的部署会遇到来自不可靠源站的两类不同失败。传输中断（`TRANSPORT`）在一次重试后即可恢复。但如果源站慢到耗尽网关窗口，就会应答 HTTP 524（"发生超时"）：Cloudflare 已连到源站，但源站在网关窗口关闭前没有产生响应，网关以 HTML 形式提供错误页面。适配器因 524 属于 5xx 而把它归类为 `SERVER`，而默认重试预算（五次尝试、10 秒延迟上限，总计约 15 秒）在慢速源站恢复之前就已耗尽。于是，即使源站只是短暂变慢，轮次也会以 "DeepSeek API error (HTTP 524)" 失败收场。

提高预算后又暴露出第二个阻碍：网关用 `Retry-After`（120 秒）来提供 524 页面。`dsh-llm-retry` 在 normal 模式下把超过 `maxDelayMs` 的提供方延迟当作否决——它委托而非重试——因此配置的预算从未真正运行，轮次在第一次尝试时就失败。

## Decision

三处改动一起让默认重试耐心到足以跨越慢速源站的恢复时间，并正确标记失败类别。

`httpErrorCode` 把 Cloudflare 524 归类为规范 `TIMEOUT` code，而不是 `SERVER`。524 本质就是源站超时——网关已连接，但源站在时限内没有产生响应——所以它属于超时类别，而非通用服务器故障类别。`TIMEOUT` 本就在 `DEFAULT_RETRYABLE_CODES` 中，因此该归类就是全部行为面：失败以相同的退避被重试，并显示准确的标签。

共享的有界 normal 默认值改为在首次请求后重试二十次，退避从 500 ms 增长到 60 秒上限（总计约 14 分钟）。五次预算加 10 秒上限无法跨越网关级别的源站超时；耐心的默认值可以。`initialDelayMs` 保持 500 ms，使单次瞬时抖动仍能立即恢复；指数增长到达 60 秒上限后，其余尝试保持该间隔。需要更紧或更松预算的提供方保留按路由的 `retryPolicy` 覆盖。

超过 `maxDelayMs` 的提供方 `Retry-After` 现在会在两种模式下被截断到策略上限并重试，而不是让 normal 模式委托。`maxDelayMs` 是 harness 自己的耐心上限；超上限的提供方指令（网关通用的 524 指令）不得关闭已配置的重试预算。重试会等待完整上限后再次尝试，因此 60 秒上限下的 `Retry-After: 120` 每 60 秒重试一次。

`CONTENT_FILTER` 加入共享的默认可重试集合。模型响应被提供方内容过滤器阻止时不会产生已提交的持久内容，因此重试是安全的：重放的请求会重新运行相同的提示，过滤器可能在后续尝试中通过。`mapFinishReason` 把 `content_filter` 协议结束映射为规范 `CONTENT_FILTER` code，而不是通用的大写回退。

## Alternatives considered

- **把 524 作为 `SERVER` 重试。** 它本来就是这样做的——问题从来不是归类错误，而是预算不足，因此仅此一处改动不会改变任何行为。
- **专为 524 设置独立退避。** 重试策略按规范 code 路由，从不按状态或提供方文本路由，也不存在按 code 的退避；用代码级修复来偷换调度表会错误标记失败类别。超时类别才是诚实的路由面。
- **为 524 合成 `Retry-After`。** 这会伪造一条网关从未发送的提供方指令，并把适配器与重试时机耦合在一起。
- **在适配器中丢弃 524 的 `Retry-After`。** 适配器将不得不判断哪些标头有意义，而耐心由重试策略这一层负责。
- **把超上限的 `Retry-After` 当作否决。** 这正是先前的行为，也是第一次修复没有起效的原因；通用的网关指令不应禁用操作员选择的预算。
- **保持紧凑默认值并记录 settings 覆盖。** 触发 524 的部署运行的是随附默认值；只有耐心的默认值才能在不做按路由配置的情况下生效。

## Consequences

所有使用省略默认值的提供方路由现在最多重试二十次（约 14 分钟）才会让持久失败浮出水面，而不是五次（约 15 秒）。真正失效的端点以更慢的失败换取了应对瞬时源站变慢的韧性；需要快速失败的提供方自行配置 `retryPolicy`。524 现在以 `TIMEOUT` 记录和报告，因此诊断以及用户配置的、把超时当作特殊情况的 `retryableCodes` 也会应用于网关源站超时。这是默认值与分类的更新：重试契约（持久化 `llm/retry` 事件、关闭步骤恢复、提供方路由策略捕获）不变。

## Testing

`tests/retry-policy.spec.ts` 与 `tests/service.spec.ts` 固定新的二十次重试／60 秒默认值；`tests/adapter.spec.ts` 固定 `httpErrorCode(524)` 为 `TIMEOUT`，同时其他 5xx 保持 `SERVER`。`tests/transport-recovery.spec.ts` 通过真实适配器对接 mock 服务器的 `origin_timeout_524` 行为（HTML 524 页面，与 Cloudflare 的非 JSON 正文一致）驱动组装好的 agent loop：loop 调度一次 `TIMEOUT` 重试，重试请求完成该轮次。随附的 Web 组合快照固定新的默认值以及可重试集合中的 `REASONING_PASSBACK` 成员。
