## Introduction

LLM 推理网关是大模型调用的统一入口：对外兼容标准协议（如 OpenAI 风格的 chat / embeddings），对内屏蔽多模型、多供应商与 GPU 集群，集中做鉴权、配额、路由、流式代理、降级与计量。它看起来像普通 API 网关，但有三处本质不同：**响应是流式的**（SSE 逐 token 返回，首 token 延迟 TTFT 是最关键指标）、**计费按 token 且要在流式结束后才精确**、**后端是稀缺且昂贵的 GPU**（排队与 batching 决定成本）。

读这一页前先校准三处直觉：

- **网关不生成 token**。batching、KV cache、continuous batching 属于推理引擎（vLLM / TensorRT-LLM / SGLang 等）；网关只承接协议适配、调度、流式代理与治理。
- **长请求与流式响应**。一次生成可能持续几十秒，客户端断线、超时与取消都会影响 GPU 占用与计费，必须在协议层显式处理。
- **降级不是换一台机器**。模型降级（大模型→小模型）、供应商切换、排队限流都会改变输出质量与价格，必须租户可见、可配置。

## Requirement Checklist

| 需求项 | 要问的问题 | 本案例取值（假设） |
| :-- | :-- | :-- |
| 业务对象 | 哪些模型与接口？是否兼容 OpenAI 协议 | chat / embeddings；兼容 OpenAI 协议，多供应商 |
| 调用量 | 日请求数、平均输入输出 token | 日均 2000 万次；平均输入 1000 + 输出 500 token |
| 峰值特征 | 高峰倍数、是否单租户独占 | 峰值约为均值 3.5 倍；大租户有独立配额 |
| 延迟目标 | 首 token 延迟、单 token 间隔 | TTFT P95 < 1 s；输出流不中断、无长停顿 |
| 一致性 | 配额能否超卖、用量能否丢 | 配额不超卖；用量至少一次、允许分钟级延迟、日终对账 |
| 数据保留 | 请求/响应正文是否落盘 | 默认不保存正文，仅元数据与 token 数；开启日志需脱敏 |
| 合规 | 内容审核、地域驻留、审计 | 输入/输出审核；按地域路由；审计保留 180 天 |
| 成本 | GPU 利用率、单请求成本 | 公开单请求成本；GPU 利用率纳入容量告警 |

## Capacity Estimate

| 指标 | 计算 | 结果 |
| :-- | :-- | :-- |
| 平均请求 QPS | 2000 万 ÷ 86,400 | 约 231 |
| 峰值请求 QPS | 231 × 3.5 | 约 810 |
| 日 token 总量 | 2000 万 × (1000 + 500) | 300 亿 tokens/日 |
| 峰值输出吞吐 | 810 × 500 ≈ 40.5 万 tokens/s 上界（实际按并发流式分摊） | 约 20–40 万 tokens/s 峰值区间 |
| GPU 估算 | 单卡混合负载有效吞吐按 1500 tokens/s 计 | 约 270 卡，留 1.5 倍余量约 400 卡 |
| 网关状态 | 配额与路由策略，不含正文 | Redis 数十 GB；元数据日志约 2000 万 × 0.5 KB ≈ 10 GB/日 |

两个数字决定架构：**GPU 是绝对瓶颈**（网关计算的不是机器数而是卡数与排队策略），**单请求持续数十秒的流式**意味着网关必须按长连接、可取消来设计，不能用普通短 timeout 的模型。

## API Shape

| 接口 | 语义 | 说明 |
| :-- | :-- | :-- |
| `POST /v1/chat/completions` | 对话生成，支持 `stream=true` | `stream=true` 返回 SSE；结尾带 usage 或由网关估算 |
| `POST /v1/embeddings` | 文本向量化 | 批量请求，按 token 计费，非流式 |
| `GET /v1/models` | 查询可用模型与路由别名 | 返回上下文长度、价格版本、是否降级 |
| `POST /internal/reserve` | 配额预扣 | 鉴权后、调用模型前执行；返回 reservationId |
| `POST /internal/settle` | 按实际 usage 结算 | 完成或异常时调用；幂等键为 requestId |
| `GET /admin/routes` | 管理路由策略与降级配置 | 租户级/全局，变更需审计与灰度 |

## Architecture

![LLM 推理网关主链路](./img/llmgateway-flow.svg)

<p>图 1. LLM 推理网关主链路：请求经鉴权与配额预扣进入模型路由，流式代理推理集群的 SSE 输出；计量、审核与降级走异步旁路。</p>

**请求路径**：客户端 → 接入层（鉴权、租户识别、请求校验、按 `max_tokens` 预扣额度）→ 模型路由（解析模型别名、选供应商/集群、租户优先级与队列）→ 推理集群（continuous batching、KV cache）→ 网关流式代理 SSE 回客户端，同时把 token 计数写用量事件。客户端断线时网关必须向上游发送 cancel，避免 GPU 空转。

**路由层**：按模型别名映射到具体部署（自建集群或第三方 API），支持按租户、地域、延迟与成本策略选择；健康探测 + 滑动窗口错误率做熔断，熔断后按策略 fallback（备用供应商 / 小模型 / 排队等待）。

**旁路**：用量事件 → 计费与账单；输入/输出审核（高延迟要求时可并行或异步）；审计日志只记元数据。旁路失败不阻塞生成，但必须有本地缓冲与重放。

## Data and Consistency

**配额与扣费**：生成前按 `max_tokens × 单价 × 系数` 冻结额度（Redis Lua 原子脚本），完成后按实际 usage 结算、多退少补；请求超时未结算由租约过期自动释放。网关预留失败即拒绝（429/402），不允许先调用后扣费。

**用量事件**：每次请求生成全局唯一 `requestId`，完成后发一条至少一次事件（tenant、model、prompt_tokens、completion_tokens、price_version、ts）。计费侧按 `requestId` 幂等去重；迟到事件进入事件时间窗口聚合，账期可修正。

**流式与 usage**：优先使用上游在最后一个流帧返回的 usage；若客户端中途断线、上游未回 usage，按已计数 token 或估算规则结算并在账本标注 `estimated=true`，事后以对账差额修正。

**配置与状态**：路由策略、配额、价格版本存配置中心/DB；变更写审计并带版本号，网关本地缓存 + 订阅推送，策略更新需灰度（按租户百分比）。

## Scheduling, Quotas and Fairness

| 机制 | 做法 | 目的 |
| :-- | :-- | :-- |
| 租户配额 | 令牌桶限制请求数/token 速率，月初分配 + 突发上限 | 防单租户打满平台 |
| 平台池 | 全局并发上限与队列，租户桶用完后可借平台池 | 提高空闲时利用率 |
| 优先级队列 | 交互式 > 批量任务；排队超时返回 429 与预计等待 | 保护交互体验 |
| 并发上限 | 按租户限制同时在途的生成请求 | 流式长连接会长期占卡 |
| 推理侧调度 | continuous batching、chunked prefill、KV cache 复用 | 提高 GPU 吞吐与 TTFT |
| 降级策略 | 大模型不可用时显式降级到小模型并标记响应 | 质量与可用性取舍透明 |

配额检查必须在进入队列前做一次、在推理前再校验一次，避免排队期间配额被其他请求耗尽。

## Streaming and Token Accounting

**流式代理**：网关用 SSE 透传上游增量帧，不做整包缓冲；为支持审核与计量，可在网关上按帧统计 token 或读取上游 usage 字段。代理层需要处理：客户端慢消费（背压）、上游超时/断流、客户端取消（级联 cancel）。

**断线与取消**：客户端断开后，网关向上游发 cancel，释放 KV cache 与生成槽位；已生成部分照常计费（按实际 usage 或估算）。重试需要业务提供 `Idempotency-Key`，网关对同一键只允许一个在途请求，避免重复计费。

**错误分类**：429（配额/排队）可重试，4xx（请求非法）不重试，5xx/超时仅在未产生输出时允许有限重试；已输出 token 后的重试必须由客户端决定，且新请求带新 requestId。

**延迟预算**：TTFT 由「网关鉴权 + 排队 + prefill」构成；网关自身开销目标 < 50 ms，排队等待时间要返回给客户端/可观测；输出阶段关注 token 间间隔 P99 而非平均值。

## Walkthrough: 一次流式请求

| 时刻 | 动作 | 结果 |
| :-- | :-- | :-- |
| T0 | 客户端发起 chat 请求，`stream=true`，api key 解析租户 | 鉴权通过；请求校验与会话路由完成 |
| T0+10ms | 按 `max_tokens=1000` 预扣额度，选路到主集群 | 冻结成功；进入推理队列 |
| T0+300ms | 推理集群开始输出第一帧 | 网关以 SSE 透传给客户端，TTFT ≈ 310 ms |
| T0+2s | 客户端网络抖动断线 | 网关检测断开并向上游 cancel；按已生成 token 记录用量事件 |
| T0+2.1s | 计费侧消费用量事件 → 结算多退少补 → 写账本 | 幂等键 requestId 防重；账本可查 |
| T0+5min | 晚到的上游 usage 对账发现少 40 token | 差错事件进入账本修正（标注来源）并更新租户用量 |
| 高峰 | 主集群健康探测失败/错误率超阈值 | 熔断并 fallback 到备用供应商；响应头标记降级与模型 |

## Tuning and Trade-offs

| 决策点 | 可选项 | 建议 |
| :-- | :-- | :-- |
| 预扣额度 | 按 max_tokens / 固定估值 / 历史 P95 | 按 max_tokens 留系数保底，避免小额用户被高估挡掉可动态调整 |
| 网关是否缓存 | 不缓存 / 语义缓存 / 提示缓存 | 只缓存确定性低风险请求；注意多租户隔离与失效 |
| 流式协议 | SSE / WebSocket / chunked HTTP | 标准兼容优先 SSE；双向实时交互再考虑 WS |
| 重试策略 | 网关自动重试 / 客户端重试 | 仅未产生输出前有限重试；已输出让客户端决定 |
| 降级 | 拒绝 / 排队 / 换小模型 / 换供应商 | 按租户 SLA 配置；降级响应必须可见、可计费差异 |
| 用量精确度 | 逐帧自算 / 读取上游 usage / 事后对账 | 以上游 usage 为准，自算做兜底与对账 |

## Failure Modes

| 症状 | 根因 | 防线 |
| :-- | :-- | :-- |
| 配额超卖 | 预扣与结算非原子、并发请求读到同一余额 | Redis Lua 原子预扣 + 租户分片 + 预留租约 |
| 重复扣费 | 请求重试生成新 requestId 或事件重复消费 | 幂等键 + 账本唯一键 + 计费侧去重 |
| 流式断开后 GPU 空转 | 客户端断线未向上游发 cancel | 连接关闭回调级联 cancel + 生成超时上限 |
| 单租户打满 GPU | 无租户并发/速率上限 | 租户桶 + 平台池 + 优先级队列 + 并发上限 |
| 上游 5xx 引发重试风暴 | 网关层盲目重试导致排队放大 | 熔断 + 退避 + 只对幂等/未输出请求重试 |
| 用量丢失导致少计费 | 旁路失败无缓冲 | 本地磁盘缓冲 + 至少一次投递 + 对账补偿 |
| 敏感内容被直接放行 | 审核异步且失败开放 | 输入同步小模型 + 输出增量审核；策略显式 fail-closed |

## Links

- [SystemDesign](/docs/CS/SE/SystemDesign.md)
- [Architecture](/docs/CS/SE/Architecture.md)
- [Capacity](/docs/CS/SE/Capacity.md)
- [RateLimiter](/docs/CS/SE/RateLimiter.md)
- [MultiTenant](/docs/CS/SE/MultiTenant.md)
- [LLM](/docs/CS/AI/LLM/LLM.md)

## References

1. [Designing Data-Intensive Applications](https://dataintensive.net/)
2. [vLLM Documentation](https://docs.vllm.ai/)
3. [OpenAI API: Streaming](https://platform.openai.com/docs/api-reference/streaming)
4. [MDN: Server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)