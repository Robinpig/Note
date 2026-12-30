## Introduction

Token 配额与计费系统管理 AI 平台的额度与账单：生成前冻结（预扣）额度、完成后按实际 token 用量结算、多退少补，日终出账并做对账。它看起来像普通账户扣费，难点在**用量事件异步到达且可能丢失/重复**、**单次调用金额事先未知（流式输出）**、**高并发扣减不能超卖也不能重复扣**、**账单必须可解释可追溯**。

读这一页前先校准三处直觉：

- **配额是预扣制，不是后扣制**。生成前按 `max_tokens` 估算冻结，完成后按实际 usage 结算；不允许「先调用后扣费」，否则并发下必然超卖或欠费。
- **账本只追加**。余额变化以不可变流水表达，任何修正（补扣、退款、差错）都写反向流水并关联原流水，不直接 update 余额字段作为唯一依据。
- **对账是常态而非异常流程**。网关事件、计费账本、供应商账单三方可对，差异按阈值告警并进入差错工单，不能假设事件 100% 送达。

## Requirement Checklist

| 需求项 | 要问的问题 | 本案例取值（假设） |
| :-- | :-- | :-- |
| 业务对象 | 个人/企业账户、套餐、赠送金、代金券 | 多租户；充值余额 + 赠送金 + 代金券三类资金 |
| 调用量 | 日请求数、平均 token、峰值 | 日均 500 万次，平均 2000 tokens（输入 1500/输出 500）；峰值 300 QPS |
| 价格模型 | 按模型/输入输出分别计价？价格会变吗 | 输入/输出分别单价；价格版本化，变更不追溯已结算账目 |
| 一致性 | 能否超卖额度、能否重复扣费 | 账户不透支；扣费幂等；允许秒级延迟账单显示，日终准确 |
| 账单时效 | 实时余额、日终账单、月结 | 余额秒级可见（预扣后立即扣减可用额度），日终出账 |
| 异常处理 | 调用失败/超时/取消如何计费 | 未生成不计费；已生成按实际；供应商超时不重复扣 |
| 对账 | 与网关、供应商、支付渠道对账频率 | 网关事件 T+0 对账；供应商账单 T+1；差异进入差错处理 |
| 合规 | 发票、退款、审计留存 | 流水不可篡改；操作审计；退款原路退回 |

## Capacity Estimate

| 指标 | 计算 | 结果 |
| :-- | :-- | :-- |
| 平均请求 QPS | 500 万 ÷ 86,400 | 约 58 |
| 峰值请求 QPS | 58 × 5 | 约 300 |
| 日 token 总量 | 500 万 × 2000 | 100 亿 tokens/日 |
| 日用量事件 | 500 万条（含重试/补发约 1.1 倍） | 约 550 万条/日，平均 64/s，峰值 ~350/s |
| 账本流水量 | 每请求 2 条（预扣冻结、结算解冻）+ 日修正 | 约 1000 万条/日，5 年约 180 亿条 |
| 账户数 | 企业+个人账户 | 约 100 万账户，日活跃约 10 万 |
| 账单聚合 | 按账户/模型/日维度 | 100 万账户 × 30 天 × 3 模型 约 9000 万行/月 |

两个数字决定架构：**账户扣减并发虽只有几百 QPS，但同一租户并发请求会集中打同一个账户**，必须按租户串行化或原子脚本；**账本流水 5 年百亿级**意味着按时间和租户分区、冷热归档，查询按账户+时间走索引。

## API Shape

| 接口 | 语义 | 说明 |
| :-- | :-- | :-- |
| `POST /internal/quota/reserve` | 预扣额度 | 入参 requestId、tenantId、预估 token、模型；返回 reservationId |
| `POST /internal/quota/settle` | 按实际 usage 结算 | 入参 reservationId、实际 usage、usageSource；幂等 |
| `POST /internal/quota/release` | 释放未使用预扣 | 超时或请求失败时调用；幂等 |
| `GET /v1/usage?from=&to=` | 查询用量明细 | 按租户/模型/时间聚合，支持明细下钻 |
| `GET /v1/bills/{period}` | 查询账单 | 按账期出账，含套餐、赠送金、代金券抵扣与应付金额 |
| `POST /v1/recharge` | 充值 / 退款 | 写充值流水；退款生成负数流水与原流水的关联 |

## Architecture

![Token 配额与计费流水](./img/token-billing-flow.svg)

<p>图 1. Token 配额与计费流水：请求前按预估冻结额度，完成后按实际 usage 结算校准、写不可变账本；用量事件、计费引擎、账单聚合与三方对账走异步链路。</p>

**同步路径**：API 网关生成 `requestId` → 配额服务校验并预扣（Redis Lua 原子扣减可用额度、增加冻结额度，写预扣流水）→ 调用模型 → 完成后结算（实际 token 校准、多退少补，冻结转已用，写结算流水）→ 立即更新可用余额供前端展示。

**异步路径**：模型网关发用量事件到 Kafka（至少一次）→ 计费引擎按 requestId 幂等消费，计算金额（价格版本）→ 账本落库（追加流水）→ 日终账单聚合 → 对账任务比对网关事件/账本/供应商账单 → 差异生成差错工单，走红冲/补扣/人工处理。

**实时查询与出账分离**：余额查询走账户表/缓存（强一致更新点），用量明细与账单查询走账本与聚合表，避免复杂查询干扰扣费主链路。

## Data and Consistency

**数据模型**：

| 结构 | 关键字段 | 约束 / 说明 |
| :-- | :-- | :-- |
| `account` | accountId、tenantId、balance、frozen、version、updatedAt | 乐观锁或单写者更新；缓存的余额只是派生视图 |
| `quota_reservation` | reservationId、requestId、accountId、amount、status、expireAt | 唯一(requestId)；status: FROZEN/SETTLED/RELEASED/EXPIRED |
| `usage_event` | eventId、requestId、tenantId、model、promptTokens、completionTokens、usageSource、ts | 唯一(eventId/requestId)；usageSource: upstream/estimated/corrected |
| `ledger` | ledgerId、accountId、type、amount、reservationId、requestId、priceVersion、createdAt | 只追加；唯一业务键防重；金额与方向明确 |
| `bill` | accountId、period、model、tokens、amount、discount、payable | 日终聚合生成；可重算并用版本号覆盖 |
| `reconcile_diff` | diffId、period、sourceA、sourceB、requestId、amount、status | 对账差异与处理结果，审计可查 |

**预扣与结算**：预扣金额 = `(prompt_tokens 估算 + max_tokens) × 单价 × 系数`；结算时用实际 usage 算实际金额，差额从冻结转入已用并释放多余冻结；若实际 > 预扣（预测偏低），在结算时补扣，若账户余额不足按规则记为欠费并限制后续调用。预扣租约超时未结算（如网关崩溃）由 sweeper 自动释放并告警。

**幂等**：`requestId` 是全局幂等键：预扣、结算、释放、账本写入都以它唯一约束；重复的用量事件、重试的结算请求直接返回已有结果，不产生新流水。账本流水号单调/唯一，禁止修改历史流水，只能追加反向流水（红冲）。

**扣减顺序与资金类型**：按配置顺序扣减（如赠送金 → 代金券 → 充值余额），每类资金独立子账户/流水；赠送金与充值余额可能过期或不可退，需要单独记录到期时间与退订规则。

**价格版本**：价格表按 `priceVersion` 生效时间管理；结算使用调用开始时刻的价格版本并写入流水，改价不影响已结算账目；估算与展示用当前版本。

## Concurrency and Ledger Design

**同租户串行化**：高频扣费按 `accountId` 分片，同一账户的预扣/结算在单分片串行或在 Redis 中通过 Lua 原子脚本完成（检查余额 → 扣减 → 写预扣记录），DB 落账异步/同步按需；避免 `SELECT balance ... UPDATE` 的读改写竞态导致超卖。

**预扣在 Redis vs DB**：Redis 承载实时校验与冻结（高性能、可原子脚本），DB 账本是最终事实源；Redis 故障时降级为「DB 行锁预扣」或直接限流拒绝高风险调用，不能无预扣放量。Redis 与 DB 的状态通过预扣流水和结算任务对齐，重启后从 DB 未结算预扣恢复冻结额度。

**账本只追加与重算**：账本表按账户+时间分区、append-only；余额可由流水求和派生（定期校验与账户快照比对），账单表允许按账期幂等重算（幂等键 accountId+period+version），不直接改流水。

**高并发读**：余额、用量查询走只读副本/聚合表；C 端高频查询余额可加短 TTL 缓存，但扣费后主动失效或版本号校验，避免展示与实际不一致。

## Reconciliation and Error Handling

**三方对账**：

| 对账对象 | 频率 | 比对口径 | 差异处理 |
| :-- | :-- | :-- | :-- |
| 网关用量事件 vs 计费账本 | 准实时（分钟级） | requestId 的 token 数与金额 | 漏记补录、重复剔除、金额按价格版本重算 |
| 计费账本 vs 供应商账单 | T+1 | 按供应商 requestId / 时间窗汇总 token | 差异挂起、按供应商规则申诉或补差 |
| 账户余额 vs 流水求和 | 每日 | 期初 + 流水 = 期末 | 不一致触发冻结告警、人工核对，禁止继续扣费 |
| 支付渠道 vs 充值流水 | T+1 | 订单号与实付金额 | 掉单查询与重放入账（见 [掉单机制](/docs/CS/SE/掉单机制.md)） |

**差错处理**：差异以 `reconcile_diff` 记录，状态从 OPEN 到 RESOLVED；处理动作包括补扣、退款红冲、人工调账，所有动作生成可追溯流水与操作审计；差异率与差异金额纳入告警看板。

**迟到与乱序**：用量事件带事件时间与 requestId，窗口聚合容忍分钟级乱序；结算时若上游 usage 晚到（异步对账发现），写一条修正流水调整差额而不是改旧流水。

## Walkthrough: 一次调用与一次差异修复

| 时刻 | 动作 | 结果 |
| :-- | :-- | :-- |
| T0 | 用户发起请求，网关生成 `requestId=r1`，估算输入 1500 + max 800 | 配额服务冻结约 2300 tokens 对应金额；余额可用额度立即减少 |
| T0+2s | 模型完成，实际输入 1500 / 输出 600，上游返回 usage | 结算按实际 2100 tokens 计费，释放多余冻结，写结算流水 |
| T0+2.1s | 网关发用量事件到 Kafka，计费引擎消费 | 幂等键 r1 校验通过；账本追加流水；账户快照更新 |
| T1 | 网关重试导致同一条事件重复投递 | 计费引擎唯一键去重，直接确认，不重复扣费 |
| T2 | 用户取消请求 | 网关调用 release 释放剩余预扣；已生成 120 tokens 按实际结算并写流水 |
| T3 | 供应商账单显示 r1 多计 50 tokens | T+1 对账发现差异 → 生成 diff → 补差红冲/供应商申诉 → 账单修正并通知租户 |
| 异常 | 网关崩溃导致 r1 预扣未结算 | 预扣租约超时 → sweeper 释放冻结并告警；补发事件仍可正常结算 |

## Tuning and Trade-offs

| 决策点 | 可选项 | 建议 |
| :-- | :-- | :-- |
| 预扣估算 | 按 max_tokens / 历史 P95 / 固定值 | max_tokens 保底 + 可选系数；对高额调用要求足够余额 |
| 扣费执行 | Redis Lua / DB 乐观锁 / 单写者队列 | 实时校验在 Redis，账本最终落 DB；保证同账户原子性 |
| 落账时机 | 同步落账 / 异步事件 | 预扣实时、账本可异步；余额展示与冻结一致优先 |
| 账本存储 | 关系库分区 / 事件日志 / 湖仓 | 核心账本关系库事务 + 分区；分析走数仓 |
| 出账 | 按日 / 按小时 / 实时 | 日终出账为主，企业客户可加实时用量看板 |
| 差异阈值 | 0 / 固定金额 / 比例 | 按金额与比例双阈值告警；小额自动处理、大额人工 |

## Failure Modes

| 症状 | 根因 | 防线 |
| :-- | :-- | :-- |
| 账户余额变负 / 超卖 | 并发读改写或预扣失败仍放行调用 | 原子预扣 + 同账户串行化 + 失败拒绝调用 |
| 同一请求重复扣费 | 结算/事件重复消费或重试新 requestId | requestId 幂等键 + 账本唯一约束 + 事件去重 |
| 崩溃后额度永久冻结 | 预扣未设置租约或 sweeper 失效 | 预扣带 expireAt + 定时释放 + 告警 |
| 账单金额算错 | 价格版本错用或取整规则不一致 | 价格版本固化到流水；统一金额取整规则；对账校验 |
| 用量事件丢失少计费 | Kafka 消费失败/生产者未缓冲 | 至少一次投递 + 本地缓冲 + 漏记对账补录 |
| 对账差异长期不处理 | 无差错工单与责任人 | 差异表状态机 + 告警 + 日报与 SLA |
| 余额显示与实际不一致 | 缓存未失效或读从库延迟 | 扣费后按版本/主动失效；余额以账户表为准 |

## Links

- [SystemDesign](/docs/CS/SE/SystemDesign.md)
- [MultiTenant](/docs/CS/SE/MultiTenant.md)
- [掉单机制](/docs/CS/SE/掉单机制.md)
- [Transaction](/docs/CS/SE/Transaction.md)
- [Counting](/docs/CS/SE/Counting.md)
- [LLMGateway](/docs/CS/SE/LLMGateway.md)

## References

1. [Designing Data-Intensive Applications](https://dataintensive.net/)
2. [Stripe Billing Docs](https://docs.stripe.com/billing)
3. [Google SRE Workbook: Postmortem Culture](https://sre.google/workbook/postmortem-culture/)
4. [The System Design Primer](https://github.com/donnemartin/system-design-primer)