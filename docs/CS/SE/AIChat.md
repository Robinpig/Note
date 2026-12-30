## Introduction

AI 会话系统是 ChatGPT 类产品的后端：用户发一条消息，系统流式返回模型回复，同时沉淀会话历史、支持多端同步、分享与后续追问。它看起来像 IM + 模型调用，难点在于**流式增量持久化**（生成一半断线或进程崩溃怎么办）、**上下文组装**（历史越来越长，token 预算怎么裁）、**幂等与计费**（重复点击、重试、取消如何不重复生成与扣费）。

读这一页前先校准三处直觉：

- **先写用户消息再调模型**。用户消息先落库（SENT），assistant 消息以 STREAMING 状态创建并绑定 parentMessageId；这保证重试/断线时消息不会丢，也让上下文组装有稳定顺序。
- **流式内容不是一次性落库**。按时间/字符批量 flush 增量，结束时写最终状态与 usage；中间态需要能被断线重连的客户端读到。
- **历史不会全塞进上下文**。上下文由「系统指令 + 滚动摘要 + 最近 N 轮原文 + 可选检索记忆」拼成，总 token 预算封顶，越旧、越低优先级越先被裁。

## Requirement Checklist

| 需求项 | 要问的问题 | 本案例取值（假设） |
| :-- | :-- | :-- |
| 业务对象 | 单会话、多会话、分享、附件、多模型 | 多会话；支持多模型选择、文件附件与只读分享 |
| 用户规模 | DAU、人均消息数、会话长度 | 100 万 DAU，人均 20 条，平均会话 10 轮 |
| 请求量 | 日消息量、峰值倍数 | 2000 万条/日；峰值约为均值 4 倍 |
| 延迟目标 | 首 token、端到端完成 | 首 token P95 < 1.5 s；流式输出无 > 3 s 停顿 |
| 一致性 | 消息不丢、多端一致、重复发送不重复回复 | 消息至少一次持久化；同 requestId 幂等；多端按 seq 同步 |
| 断线处理 | 用户关闭页面后回来能否继续看结果 | 支持按消息 ID 续传与拉取已完成内容 |
| 数据保留 | 会话保留时长、删除与合规 | 默认保留至用户删除；提供 30 天内删除；审计与风控按法规 |
| 成本 | 上下文 token 与存储成本 | 上下文 P95 控制在 8k tokens；冷数据归档对象存储 |

## Capacity Estimate

| 指标 | 计算 | 结果 |
| :-- | :-- | :-- |
| 平均消息 QPS | 2000 万 ÷ 86,400 | 约 231 |
| 峰值消息 QPS | 231 × 4 | 约 930（按 1000 设计） |
| 日活跃会话 | 100 万 DAU × 3 会话 | 约 300 万会话/日 |
| 消息存储（热） | 2000 万 × 平均 1 KB × 90 天 | 约 1.8 TB（正文+元数据约 2–3 TB） |
| 会话元数据 | 300 万/日 × 0.5 KB × 90 天 | 约 135 GB |
| 流式并发 | 峰值 1000 请求 × 平均 20 s 持续 | 约 2 万并发流式连接 |
| 上下文 token 成本 | 1000 QPS × 8k tokens 输入 | 约 800 万 tokens/s 的输入预算上限（由模型网关配额约束） |

两个数字决定架构：**2 万并发长连接**要求会话网关按 SSE/WS 长连接水平扩展、状态外置；**消息流水 + 滚动摘要**决定存储模型（追加写日志 + 可压缩快照），不能用关系库全量更新大 JSON。

## API Shape

| 接口 | 语义 | 说明 |
| :-- | :-- | :-- |
| `POST /v1/sessions` | 创建会话 | 指定模型、系统指令、附件；返回 sessionId |
| `POST /v1/sessions/{id}/messages` | 发送消息并流式回复 | 入参 content、clientMsgId、model；返回 SSE 或 messageId 用于订阅 |
| `GET /v1/sessions/{id}/messages?afterSeq=` | 拉取历史 | 按 seq 增量拉取，支持多端同步 |
| `POST /v1/messages/{id}/cancel` | 取消生成 | 通知网关取消，状态置 CANCELLED，保留已生成部分 |
| `POST /v1/messages/{id}/regenerate` | 重新生成 | 创建新 messageId 绑定同一 parent，原消息保留 |
| `POST /v1/sessions/{id}/share` | 生成只读分享 | 快照式只读令牌，可撤销；分享不暴露原始会话 ID |

## Architecture

![AI 会话的流式与持久化链路](./img/aichat-flow.svg)

<p>图 1. AI 会话的流式与持久化链路：消息先落库再经会话服务组装上下文调用模型网关，流式增量持久化；标题、摘要、计费、审核走异步旁路。</p>

**发送路径**：客户端 → 会话网关（SSE/WS，鉴权、限流、连接管理）→ 会话服务（查会话、幂等校验 `clientMsgId`、写用户消息 SENT、创建 assistant 消息 STREAMING、组装上下文）→ 模型网关（路由、重试、取消、配额）→ 模型流式返回 → 网关逐块转发 SSE 客户端，同时把增量写入消息流水。

**断线与续传**：客户端断线后，服务端仍可继续生成（或按配置在无订阅者时取消）；客户端重连时凭 messageId 拉取当前已生成内容快照（含状态），再订阅后续增量帧（按 seq 去重）。连接与生成解耦，会话状态不依赖长连接存活。

**异步旁路**：首轮结束后异步生成标题；长会话滚动摘要压缩；用量事件进计费；输入/输出内容审核；审计留痕。旁路失败不阻塞主回复，但要有重试与可观测。

## Data and Consistency

**数据模型**：

| 结构 | 关键字段 | 约束 / 说明 |
| :-- | :-- | :-- |
| `session` | sessionId、userId、tenantId、title、model、createdAt、deletedAt | 主键 sessionId；按 userId + updatedAt 建索引 |
| `message` | messageId、sessionId、seq、role、status、content、parentId、usage、createdAt | PK(messageId)；唯一索引(sessionId, seq)；status: SENT/STREAMING/DONE/ERROR/CANCELLED |
| `message_chunk`（可选） | messageId、chunkSeq、delta、createdAt | 流式增量日志，用于回放与崩溃恢复；可定期合并进 content |
| `session_summary` | sessionId、uptoSeq、summary、tokenCount、model | 滚动摘要快照；与消息流水分离，可重建 |
| `outbox` | eventId、type、payload、status | 标题/计费/审核事件的可靠投递 |

**消息状态机**：`SENT`（用户消息）→ `STREAMING`（assistant 生成中）→ `DONE` / `ERROR` / `CANCELLED`。状态只能单向迁移；`ERROR` 保留已生成内容，允许重试/重生成；`regenerate` 不覆盖旧消息，而是新消息绑定同一 parentId，保留分支。

**幂等**：客户端发送带 `clientMsgId`，会话服务以 `(userId, clientMsgId)` 唯一键去重；重复请求返回既有 messageId 并订阅其流，而不是再次调用模型。

**删除与保留**：逻辑删除写 `deletedAt`，立即从读取路径过滤，异步清理正文与导出副本；分享快照独立存储且可撤销，避免分享读取原会话动态内容。

## Streaming Persistence and Resume

**增量落库**：流式生成时按「每 1 秒或每 256 字符」批量 append `message_chunk` 并更新消息摘要缓冲；生成结束后合并为最终 content，写 `usage` 与结束状态。崩溃恢复时按 `message_chunk` 重建 STREAMING 消息，超时未完成置 ERROR 并允许重试。

**断线续传协议**：连接建立后先查消息状态：若 STREAMING 返回已落库快照 + 当前 seq，再订阅 Redis/事件通道的新增量；若 DONE 直接返回最终内容。增量帧带单调 seq，客户端按 seq 去重/排序；网关保留短窗口重放（如最近 100 帧），超出则回源 DB。

**背压**：慢客户端消费慢时，网关可丢弃中间帧只保最新快照（标记 delta=false 重同步），不能让慢客户端拖住模型流；服务端对单连接有发送缓冲上限。

**取消与超时**：用户取消调用模型网关 cancel，上游停止生成，消息置 CANCELLED 并保留已有内容；服务端设置最大生成时长与最大 token 数，超时按 CANCELLED/ERROR 落状态，避免僵尸流占用资源。

## Context Assembly and Multi-end Sync

**上下文组装**（按优先级与 token 预算裁剪）：

| 优先级 | 内容 | 预算策略 |
| :-- | :-- | :-- |
| 1 | 系统指令 / 工具定义 | 固定，不可裁；超出则拒绝或降级 |
| 2 | 最近 N 轮原文（用户+assistant） | 保证最近 2–4 轮完整；按 P95 设预算 |
| 3 | 滚动摘要（更早历史） | 有摘要优先用摘要，无摘要按 token 预算补原文 |
| 4 | 检索记忆 / 附件片段 | 按相关性 topK 注入，可截断 |
| 5 | 用户长期偏好 | 少量且有明确开关，避免干扰 |

摘要生成异步做，`session_summary.uptoSeq` 标明覆盖到哪条消息；新消息到来时只需增量更新摘要，不需要每次重读全部历史。

**多端一致**：同一会话在 Web、App 同时打开时，发送消息以服务端 seq 为准，其他端通过 SSE 订阅或轮询 `afterSeq` 同步；乱序到达按 seq 排序；本地乐观消息 `clientMsgId` 与服务端 messageId 映射后替换。

**分享与导出**：分享创建只读快照（消息内容 + 引用 + 时间），存独立表/对象存储；原会话后续修改不影响快照；撤销分享即失效，访问需鉴权与限流。

## Walkthrough: 一次发送、断线与续传

| 时刻 | 动作 | 结果 |
| :-- | :-- | :-- |
| T0 | 客户端发送消息，带 `clientMsgId=c1` | 幂等校验通过；写用户消息 SENT(seq=11)；创建 assistant 消息 STREAMING(seq=12) |
| T0+20ms | 会话服务组装上下文：系统指令 + 摘要 + 最近 6 轮 | token 约 5k，在预算内；调用模型网关 |
| T0+600ms | 模型返回首批 token | 网关透传 SSE；按 1s/256 字批量落 `message_chunk` |
| T0+2s | 客户端网络断线 | 服务端检测断开；按配置继续生成（无订阅者 30s 后取消）；状态仍 STREAMING |
| T0+3s | 客户端重连，查询 messageId=12 | 返回当前已生成快照（seq=12, chunkSeq=7），继续订阅增量 |
| T0+8s | 生成完成，usage=输入 5k/输出 600 | 合并最终 content，状态 DONE；写用量事件；异步生成标题与摘要 |
| T0+30s | 用户点击「重新生成」 | 新建 messageId=13 绑定 parent=11；原 messageId=12 保留，可切换分支 |
| 异常 | 生成中服务崩溃 | 重启后按 message_chunk 恢复 STREAMING；超时置 ERROR，保留部分内容可重试 |

## Tuning and Trade-offs

| 决策点 | 可选项 | 建议 |
| :-- | :-- | :-- |
| 流式落库频率 | 每 token / 每秒或批量 / 结束一次 | 每秒或 256 字批量；平衡写入放大与断线丢失窗口 |
| 断线后是否继续生成 | 立即取消 / 后台完成一段时间 | To-C 可继续 30–60 s 让用户重连可见；成本敏感时立即取消 |
| 历史裁剪 | 最近 N 轮 / 摘要 / 检索记忆 | 摘要 + 最近 N 轮为主；检索记忆按需注入并受预算约束 |
| 消息存储 | 关系库 + 流水 / 文档库 / 对象存储 | 热会话关系库追加写 + 冷数据归档对象存储 |
| 幂等键 | 客户端生成 / 服务端生成 | 客户端 `clientMsgId` 必填，服务端生成 messageId 做二次幂等 |
| 多端同步 | SSE 订阅 / 轮询 / WebSocket | SSE 足够；弱网/后台切换用 afterSeq 增量拉取兜底 |

## Failure Modes

| 症状 | 根因 | 防线 |
| :-- | :-- | :-- |
| 重复点击产生两条回复 | 无幂等键或并发创建未加唯一约束 | `clientMsgId` 唯一索引 + 返回既有消息订阅 |
| 断线后内容丢失/卡在生成中 | 只在结束时落库且无超时恢复 | 增量 chunk 落库 + 状态机 + 超时置 ERROR |
| 上下文超模型窗口报错 | 历史无限增长无裁剪 | 摘要 + 最近 N 轮 + token 预算硬限制 |
| 慢客户端拖垮网关 | 发送缓冲无上限、背压缺失 | 每连接缓冲上限 + 丢弃中间帧只保快照 |
| 僵尸流长期占用 GPU | 客户端消失未取消、无最大时长 | 断线取消策略 + 最大生成时长/token 上限 |
| 分享链接泄露原会话后续内容 | 分享直接读原会话 | 只读快照独立存储 + 可撤销令牌 |
| 历史消息被并发写入覆盖 | 同一会话并发请求无顺序控制 | 按 session 分片串行化或 seq 原子分配 + 乐观锁 |

## Links

- [SystemDesign](/docs/CS/SE/SystemDesign.md)
- [LLMGateway](/docs/CS/SE/LLMGateway.md)
- [IM](/docs/CS/SE/IM/IM.md)
- [Reliability](/docs/CS/SE/Reliability.md)
- [Notification](/docs/CS/SE/Notification.md)
- [Transaction](/docs/CS/SE/Transaction.md)

## References

1. [OpenAI API: Chat Completions](https://platform.openai.com/docs/api-reference/chat)
2. [MDN: Server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
3. [Designing Data-Intensive Applications](https://dataintensive.net/)
4. [The System Design Primer](https://github.com/donnemartin/system-design-primer)