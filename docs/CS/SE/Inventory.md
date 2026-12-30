## Introduction

库存和优惠券管的是同一件事——**有限的量**：一份库存只能卖给一个买家，一张券只能核销一次。差别在于生命周期：库存是“先占住、成交才扣死、没成交要还回来”（预占—确认—释放）；券是“先发出去、用掉才核销、退单要退回”（发放—领取—核销—回补）。

读这一页前先校准三处直觉：

- **下单不等于扣减完成**。下单只做预占，支付成功才确认实扣，超时或取消要释放；少了预占，支付前库存就被白占；少了释放，未支付订单会把库存“少卖”光。
- **防超卖靠最后一道原子操作**，不是先查再改：`SELECT` 看到有库存，并发下两个请求都通过，必然超卖。
- **优惠券的难点不在存储，在规则**：模板、批次、券码三层模型，加上限领、叠加、互斥、退券回补与防刷。

## Requirement Checklist

| 需求项 | 要问的问题 | 本案例取值（假设） |
| :-- | :-- | :-- |
| 业务对象 | 普通商品库存还是秒杀？是否多仓、多渠道 | 日常零售库存，100 万 SKU，多仓；优惠券用于促销与满减 |
| 请求量 | 下单峰值、库存查询、发券与核销 | 日订单 3000 万，峰值下单 3 万 TPS；日发券 5000 万张、核销 2000 万 |
| 一致性 | 超卖、少卖、重复核销怎么定义 | 绝不超卖；预占失败即失败；少卖靠回补与对账；券只核销一次 |
| 可见性 | 扣减后多久能被其他请求看到 | 秒级（缓存预扣实时可见，DB 异步收敛） |
| 规则复杂度 | 券是否可叠加、限领、跨店 | 同类型可叠加、互斥组不可共用；每模板每人限领 2 张 |
| 风控 | 防刷、防黄牛、限购 | 设备 / 账号风控；同 SKU 限购；异常发券熔断 |

## Capacity Estimate

按假设值用 [Capacity](/docs/CS/SE/Capacity.md) 的骨架算一遍：

| 指标 | 计算 | 结果 |
| :-- | :-- | :-- |
| 平均下单 QPS | 3000 万 ÷ 86,400 | 约 350 |
| 峰值下单 QPS | 给定 | 约 3 万（促销整点） |
| 库存查询 QPS | 商品详情 + 下单前校验 | 平均 2 万，峰值 10 万 |
| 活跃库存内存 | 100 万 SKU × 约 100 B（可售 / 预占 / 版本） | 约 100 MB，可全放 Redis |
| 预占记录量 | 3000 万单/日 × 2 行 × 约 200 B × 保留 7 天 | 约 8.4 GB |
| 券码年存量 | 5000 万/日 × 365 天 × 约 200 B | 约 365 GB，按月分表 + 冷存归档 |
| 核销峰值 | 2000 万 ÷ 86400 × 峰值系数 10 | 约 2,300 TPS |

结论：**库存本身小、热点集中**，适合放 Redis 做原子预扣，DB 做最终账本；**券码量大但单张独立**，按用户或批次分表，发券要防重、核销要防重放。

## API Shape

| 接口 | 语义 | 说明 |
| :-- | :-- | :-- |
| `reserve(orderId, skuId, qty)` | 预扣库存 | 幂等，返回预占单号；`available >= qty` 才成功 |
| `confirm(orderId)` | 确认扣减 | 支付成功调用，`RESERVED → CONFIRMED` |
| `release(orderId)` | 释放预占 | 超时或取消调用，`RESERVED → RELEASED`，可售回补 |
| `issueCoupon(templateId, userId, requestId)` | 发券 | `requestId` 幂等；校验限领与风控 |
| `redeem(couponId, orderId)` | 核销 | 状态 CAS，仅 `UNUSED` 可核销 |
| `revoke(couponId, orderId)` | 退券 | 订单取消或退款时回补，过期券不回补 |

## Architecture

![库存预占确认释放与优惠券核销的状态机](/docs/CS/SE/img/inventory-deduction.svg)

<p>图 1. 库存预占、确认与释放的状态机：下单先经幂等与风控预扣库存并落预占单；支付成功转确认，超时或取消则释放回补。优惠券右侧并行为钱包与核销，核销只接受 UNUSED 状态的 CAS 更新。</p>

**预占链路**：下单请求 → 参数与幂等校验 → 库存预扣（Redis Lua 原子脚本或 DB 条件更新）→ 写预占单 `RESERVED`（订单号唯一索引，重试幂等）→ 创建待支付订单并设超时时间。预占与订单之间用本地消息表 / 事务消息保证一致：预占成功但订单没创建时，靠消息补偿释放。

**确认与释放**：支付回调验签并幂等 → `RESERVED → CONFIRMED`（影响行数为 0 说明已处理或已释放，按订单状态对账）；超时扫描（`expire_time` 索引 + 分批 CAS）或取消事件 → `RESERVED → RELEASED` 并回补可售库存。释放必须幂等，重复消息只生效一次。

**券的链路**：运营创建模板（规则）与批次（总量、有效期）→ 发券（校验限领、风控、扣减批次余量、写券码 `UNUSED`）→ 用户下单时试算（门槛、叠加、互斥）→ 订单支付或提交时核销（`UPDATE ... WHERE status = 'UNUSED'`）→ 取消 / 退款回补（`USED → UNUSED`，已过期则置过期）。

## Data and Consistency

**库存扣减的三条路**：

| 方式 | 做法 | 优点 | 代价 |
| :-- | :-- | :-- | :-- |
| DB 条件更新 | `UPDATE stock SET available = available - ? WHERE sku_id = ? AND available >= ?`，看影响行数 | 强一致、最简单、最终真相 | 热点行锁竞争大；单行写有上限 |
| Redis Lua 预扣 | 一段 Lua 原子检查并扣减，异步落 DB 账本 | 高并发、热点承受力强 | Redis 与 DB 最终一致，需落账与对账兜底 |
| 分桶库存 | 每个 SKU 拆 N 个桶，请求选桶扣，失败换桶 | 把热点行拆成 N 行，扩展写能力 | 总量需要动态调配，桶余量不均需回收 |

**关键做法**：无论 Redis 还是 DB，最终都以 DB 的 `available >= qty` 条件更新作为不超卖的最终防线；Redis 只是前置削峰，落账失败可重放。热点 SKU 用分桶把单点竞争摊开，桶状态回写总量用异步汇总。库存模型要分清三个数：总量、可售、已预占；可售 = 总量 − 已预占 − 已确认，口径写清楚才不容易对错账。

**预占表与状态机**：预占记录以 `orderId + skuId` 唯一索引，状态 `RESERVED / CONFIRMED / RELEASED`，每次流转用 `WHERE status = 旧状态` 的 CAS，天然幂等。超时释放的扫描任务按 `expire_time` 索引分批，拿不到就跳过，不阻塞其他请求；批量释放用 `SKIP LOCKED` 或按主键游标。

**优惠券模型**：

| 层 | 存什么 | 关键约束 |
| :-- | :-- | :-- |
| 模板 | 类型、门槛、面额、互斥组、限领数、生效范围 | 规则变更要版本化，已发券按领取时版本解释 |
| 批次 | 预算总量、已发数量、有效期 | 发券扣减用原子更新，预算耗尽即停发 |
| 券码 | 归属用户、状态、来源、绑定订单 | 用户 + 模板唯一或计数限领；核销用状态 CAS |

**叠加与试算**：先按互斥组过滤，再校验门槛与适用商品，最后按固定顺序（店铺券 → 平台券 → 满减 → 积分）计算；把计算顺序写死并做单测，避免多券叠加出现负数或超优惠。**防超发**：发券幂等靠 `requestId` 唯一索引，批次余量用 `UPDATE batch SET remain = remain - 1 WHERE id = ? AND remain > 0`，失败即“已领完”；**防重核销**：核销状态 CAS + 订单号唯一；**回补**：只对未过期券回补，过期券打过期标记。

**对账**：订单、库存、支付三方日对账；Redis 预扣与 DB 账本按 SKU 对差异、券批次已发数与券码表计数对差异，差异告警并自动补偿。所有补偿脚本要幂等、可重放、有上限。

## Schema and Atomic Operations

核心表只列关键字段：

| 表 | 关键字段 | 约束 / 索引 |
| :-- | :-- | :-- |
| `stock` | `sku_id`, `warehouse_id`, `total`, `reserved`, `available`, `version` | PK(`sku_id`, `warehouse_id`)；`available >= 0` 检查约束 |
| `stock_reserve` | `order_id`, `sku_id`, `qty`, `status`, `expire_at`, `created_at` | UK(`order_id`, `sku_id`)；索引(`status`, `expire_at`) |
| `coupon_template` | `id`, `rule_json`, `exclusive_group`, `limit_per_user`, `version` | 规则变更时 `version + 1` |
| `coupon_batch` | `id`, `template_id`, `total`, `issued`, `expire_at` | 条件更新 `issued < total` |
| `coupon_code` | `id`, `batch_id`, `template_id`, `user_id`, `status`, `order_id`, `expire_at` | UK(`batch_id`, `user_id`, `seq`)；索引(`status`, `expire_at`) |

**DB 条件更新（不超卖的最终真相）**：

```sql
-- 可售不足时影响行数为 0，调用方直接判失败，不需要先 SELECT
UPDATE stock
SET available = available - ?, reserved = reserved + ?, updated_at = NOW()
WHERE sku_id = ? AND warehouse_id = ? AND available >= ?;
```

**预占单幂等**：`INSERT ... ON DUPLICATE KEY UPDATE` 或捕获唯一键冲突后读出已有记录并返回首次结果。DB 路径把“插预占单 + 条件更新库存”放在同一事务里，要么都成功要么都回滚；Redis 预扣路径以预占单（订单号唯一索引）为凭据异步落账，落账失败靠本地消息表补偿，绝不能出现“扣了库存却没有预占凭据”。

**Redis 预扣脚本（要点）**：

```lua
-- KEYS[1] = stock:{skuId}:{warehouseId}，ARGV[1] = qty
local avail = tonumber(redis.call('HGET', KEYS[1], 'available') or '-1')
local need = tonumber(ARGV[1])
if avail < need then return 0 end
redis.call('HINCRBY', KEYS[1], 'available', -need)
redis.call('HINCRBY', KEYS[1], 'reserved', need)
return 1
```

检查与扣减必须在同一个 Lua 脚本里完成，拆成 `GET` + `DECRBY` 就不再原子。Redis 主从切换丢写时，DB 的条件更新仍会兜底不超卖；若出现 Redis 有货而 DB 扣减失败，回写 Redis 为售罄并触发告警。

**超时释放的扫描与 CAS**：

```sql
SELECT order_id, sku_id, qty FROM stock_reserve
WHERE status = 'RESERVED' AND expire_at <= NOW()
ORDER BY expire_at LIMIT 200;

UPDATE stock_reserve SET status = 'RELEASED', updated_at = NOW()
WHERE order_id = ? AND sku_id = ? AND status = 'RESERVED';
-- 只有影响行数为 1 时才回补库存，保证释放只发生一次
```

多实例同时扫描用 `SKIP LOCKED`、按主键游标或 CAS 抢占，不要用 `SELECT ... FOR UPDATE` 长时间锁行。

## Coupon Rule Engine: 试算与叠加

券的试算是一条固定流水线，每一步只做一件事、结果可追溯：

1. **过滤可用券**：券码状态 `UNUSED`、在有效期内、适用商品 / 门店命中（类目、SKU、品牌、排除清单）。
2. **互斥组裁剪**：同一互斥组最多生效一张；平台券与店铺券是否互斥由模板配置决定，冲突时按“用户手动选择优先，否则优惠金额最大优先”。
3. **门槛校验**：店铺券只看本店参与商品小计，平台券看全单参与商品小计；不满足门槛的券不进入后续计算。
4. **排序与计算**：固定顺序（店铺券 → 平台券 → 满减 → 积分），计算基数逐级递减；单步优惠不得超过当前基数，最终应付金额下限 0.01 元。

| 示例步骤 | 规则 | 剩余应付 |
| :-- | :-- | :-- |
| 商品小计 260 元 | — | 260.00 |
| 店铺券满 200 减 20 | 260 ≥ 200，减 20 | 240.00 |
| 平台券满 300 减 50 | 当前基数 240 < 300，不满足门槛 | 240.00 |
| 同互斥组的满减券 | 与平台券互斥，只能选一张 | 取优惠更大者生效 |

**版本化**：模板规则修改必须 `version + 1`，券码在领取时记录模板版本；结算解释规则（按领取时版本，或“领取时版本与当前版本取优”）要在协议中写清，避免运营改规则引发历史客诉。**预算与限领**：批次总量用 `UPDATE ... SET issued = issued + 1 WHERE id = ? AND issued < total` 原子扣减；用户限领靠 `(batch_id, user_id)` 计数或唯一序号；发券接口带 `requestId` 唯一索引，重复请求返回首次结果。

## Walkthrough: 库存 3 件、两人同时下单

| 时刻 | 事件 | 动作与结果 |
| :-- | :-- | :-- |
| T0 | 用户 A 下单 2 件 | 预扣成功：`available` 3 → 1，写预占单 `RESERVED`，订单待支付 |
| T0+10ms | 用户 B 下单 2 件 | 条件更新 `available >= 2` 影响 0 行 → 返回库存不足（不超卖） |
| T0+2min | 用户 A 支付成功 | 回调验签并幂等 → 预占单 `RESERVED → CONFIRMED`，`reserved` 与 `available` 都不再变化 |
| 另一路径 | A 15 分钟未支付 | 到期扫描取到预占 → CAS `RESERVED → RELEASED` → `available` 1 → 3，B 可再次购买 |
| 失败路径 | 预扣成功但订单创建失败 | 本地消息表记录待补偿 → 补偿任务释放预占；日对账兜底修正 |

**券的核销路径**：A 有一张满 100 减 10 的平台券 → 提交订单时试算通过（可选先锁券）→ 支付成功后 `UPDATE coupon_code SET status = 'USED', order_id = ? WHERE id = ? AND status = 'UNUSED'`；影响行数为 0 说明已被并发使用，回滚订单或让用户换券。退款时校验未过期再 `USED → UNUSED`，已过期的直接置 `EXPIRED`。

## Tuning and Trade-offs

| 决策点 | 可选项 | 建议 |
| :-- | :-- | :-- |
| 扣减路径 | DB 条件更新 / Redis 预扣 / 分桶库存 | 日常流量 DB 条件更新就够；大促热点叠加 Redis 预扣 + 分桶 |
| 分桶数量 | 每 SKU 8–32 桶 | 按热点与行锁竞争调参；桶越多余量碎片与回收越复杂 |
| 预占超时 | 与支付超时一致或略长 30–60 秒 | 太短会误释放临界支付订单，太长会少卖 |
| 确认时机 | 支付成功即确认 / 发货才确认 | 零售一般支付确认，履约失败走退款并回补库存 |
| 券规则版本 | 领取时版本 / 结算时版本 | 领取时版本可预期；改规则发新批次，不追溯旧券 |
| 多仓分配 | 下单时指定履约仓 / 先扣总库存再分配 | 下单时按仓配规则定仓，避免“总库存够、单仓不够” |

**库存与秒杀的分工**：秒杀场景请求集中在一个 SKU，重点是逐层削峰与预扣（见 [秒杀](/docs/CS/SE/秒杀.md)）；日常库存的重点是三态状态机、回补与对账，不要为日常流量照搬秒杀的复杂度。

## Failure Modes

| 症状 | 根因 | 防线 |
| :-- | :-- | :-- |
| 超卖 | 先查后改、并发读写同一库存 | DB 条件更新 / Redis Lua 原子预扣，绝不用“先 SELECT 再 UPDATE” |
| 少卖、库存凭空消失 | 预占成功但订单创建失败未释放，或释放消息丢失 | 本地消息表 / 事务消息 + 超时扫描兜底 + 对账回补 |
| 重复扣减 | 重试或重放未做幂等 | 订单号 / `requestId` 唯一索引 + 状态 CAS |
| 热点 SKU 把单行打满 | 秒杀 / 爆款集中争抢一行 | 分桶库存、Redis 预扣前置、失败换桶 |
| 券超发 / 同一用户重复领 | 批次余量先查后改、限领计数丢失 | 条件更新扣余量、用户限领唯一索引或原子计数 |
| 重复核销或重复退券 | 回调重放、状态未校验 | `WHERE status = 'UNUSED'` CAS + 订单号唯一；退券检查券状态与有效期 |
| 券叠加后金额算错 | 规则顺序不固定、互斥组漏判 | 固定计算顺序 + 规则版本化 + 试算单测与日志留痕 |
| Redis 挂掉后请求全部穿透 | 无降级路径 | 降级到 DB 条件更新并限流；恢复后按账本校准 Redis |

## Links

- [SystemDesign](/docs/CS/SE/SystemDesign.md)
- [Capacity](/docs/CS/SE/Capacity.md)
- [Transaction](/docs/CS/SE/Transaction.md)
- [Cache](/docs/CS/SE/Cache.md)
- [RateLimiter](/docs/CS/SE/RateLimiter.md)
- [秒杀](/docs/CS/SE/秒杀.md)

## References

1. [Redis Lua Scripting](https://redis.io/docs/latest/develop/programmability/eval-intro/)
2. [MySQL SELECT Statement](https://dev.mysql.com/doc/refman/8.4/en/select.html)
3. [Stripe API: Idempotent Requests](https://docs.stripe.com/api/idempotent_requests)
4. [Designing Data-Intensive Applications](https://dataintensive.net/)
5. [The System Design Primer](https://github.com/donnemartin/system-design-primer)