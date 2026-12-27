## Introduction

Cron 那一册讲的是"**什么时候跑**"：六种 schedule kind、四类 payload、五道准入门。这一册讲的是同一套自动化里**被时间表遮住的另一半**：

- 除了时间，还有什么能触发一次运行；
- 跑完之后，结果往哪儿送，以及这个"哪儿"是怎么一层层定下来的；
- 出站请求怎么在发出去之前就被 SSRF 政策拦住；
- 跑完的东西留多久、什么时候被剪掉。

这四件事都不在 `CronScheduleSchema` 里，但在配置面上它们全都住在同一个 `cron` 块。所以这一册的结构是：**一个严格 schema → 两条触发通路 → 一条五级投递链 → 一道出站闸门 → 三条保留期**。

先给一个前提：这里的"automation"不是另一个子系统。源码里没有 `src/automation`，所有东西都在 `src/cron`（720 个文件）与配置 schema 里。文档站把它单列成 `/automation`，是因为使用者的心智是"我在设一个自动任务"，而实现者的心智是"我在往 cron store 里写一条 job"。

## Mental Model

### Four Ways In, One Way Out

一次自动化运行可以被四种东西唤起：

| 进路 | 机制 | 谁决定 |
| :--- | :--- | :--- |
| 时间槽 | `at` / `every` / `cron` 三种 schedule | 调度器算 `nextRunAtMs` |
| 事件源 | `event` schedule 匹配外部事件 | 事件源准入 + source 正则 |
| 流式 | `stream`（`line` / `match`）监听命令输出 | 命令的每行/每次匹配 |
| 边沿 | `on-exit` 监听一条命令退出 | 退出码 |

前三种是"按计划来"，后两种是"跟着别人的生命周期走"。这五种其实是六种 kind 去掉 `at`——`at` 是时间槽里的单次特例。

而出站只有一条链：**run 结束 → 判定结果状态 → 选路由 → 选 mode（announce / webhook / none）→ 发**。这条链上的每一层都有"谁能覆盖谁"的明确优先级，这是本册最容易出错的地方。

### Defaults Resolve at Runtime, Never Write Back

这一条决定了整套默认配置的语义，官方写得很直接：

> Defaults resolve at run time and never rewrite stored jobs. Editing them moves future results of every job that relies on them.

也就是说 `cron.delivery` 这类默认目标**不落进 job 记录**。你改了默认，所有"自己没写路由"的 job 立刻跟着改；已经跑过的历史不会变，job 本身也不会被静默改写。反过来说，如果你希望某个 job 不受默认影响，就必须在 job 上显式写自己的路由——不是"复制一份默认值进去"，而是写它自己的。

<div style="text-align: center;">

![](./img/openclaw-automation.svg)

</div>

<p style="text-align: center;">图 1. 自动化的两条侧翼：左边是四条能唤起运行的进路与两级闸，右边是五级整体替换的投递链，底部是出站闸门与三条保留期——时间表之外的每一环都在这里。</p>

## The Strict Block

`cron` 在 schema 里是 `strictObject`，多余键直接报错：

```ts
cron: z
  .strictObject({
    enabled: z.boolean().optional(),
    defaultTools: z.array(z.string().trim().min(1)).optional(),
    skipMissedJobs: z.boolean().optional(),
    labelResults: z.boolean().optional(),
    triggers: z.strictObject({ enabled: z.boolean().optional() }).optional(),
    webhookToken: SecretInputSchema.optional().register(sensitive),
    webhookSsrfPolicy: SsrFPolicyConfigSchema.optional(),
    sessionRetention: z.union([z.string(), z.literal(false)]).optional(),
    delivery: CronDefaultDeliveryDestinationSchema.optional(),
    failureAlert: CronFailureAlertRouteSchema.extend({
      enabled: z.boolean().optional(),
      after: z.number().int().min(1).optional(),
      cooldownMs: z.number().int().min(0).optional(),
      includeSkipped: z.boolean().optional(),
    }).optional(),
    agents: z.record(AgentIdKeySchema, CronScopedDefaultsSchema).optional(),
    creators: z.record(z.string().trim().min(1), CronScopedDefaultsSchema).optional(),
  })
```

两处值得注意。

第一，**`defaultTools` 在源码里存在，但在配置文档的"唯一可接受键"清单里没被列出**。以上面这段源码为准：给 job 一个默认工具集是合法配置。这类"文档落后于 schema"的偏差在严格对象上尤其致命——按文档判断"这个键不存在"，会让你以为配置被忽略，其实是文档漏了。

第二，`webhookToken` 走 `SecretInputSchema` 并 `register(sensitive)`。它不是普通字符串：会进敏感值通道（不进日志、不进回显），并且支持 `env` / `file` 这类来源，而不是把明文写进配置文件。

### `enabled` and `triggers.enabled` Are Two Gates

```json5
{
  cron: {
    enabled: true,
    triggers: { enabled: true },
  },
}
```

- `cron.enabled: false`：**停掉执行，不删 job**。恢复后 job 还在。
- `triggers.enabled: false`：只关事件驱动那一侧，一次关四样——条件触发、脚本 payload、stream schedule、事件源准入。

这两级的关系是"总闸 + 分闸"：总闸关了，分闸怎么设都不跑；分闸关了，时间槽照样跑。把 `triggers.enabled: false` 当成"暂停所有自动化"是常见误读，它连"暂停事件类"都不算彻底——它只关掉事件相关的四条路径，cron 表达式该响还是响。

## Two Trigger Paths

### Time Side: `skipMissedJobs` Only Applies to Repeating Jobs

```ts
skipMissedJobs: z.boolean().optional(),
```

语义是：启动时跳过已经错过的 `cron` / `every` 槽位，直接推进到下一个未来时刻。默认 `false`，也就是"补跑"。

关键在括号里那半句：**单次任务（`at`）的补跑行为不受它影响**。原因不难推——`every` / `cron` 错过一个槽位还有下一个，补跑会引发连锁补跑；`at` 只有那一个时刻，错过就是错过，"要不要补"是另一个决策（由投递侧的陈旧窗口管）。

### Event Side: `triggers` Gates Four Different Things

`triggers.enabled` 一关，官方列的四项同时失效：condition triggers、script payloads、stream schedules、event-source admission。这四项看着分散，其实是同一条链上的四段：

1. **准入**（event-source admission）：这个事件源允许不允许进来；
2. **匹配**（condition triggers）：进来的事件满不满足条件；
3. **派生**（script payloads / stream schedules）：命中后怎么起一次运行。

换句话说，事件驱动不是"多一种 schedule"，而是**一条从准入到派生的管道**。关掉它，等于把这条管道整根拔掉，而不是只关掉末端。

## The Delivery Chain

### Five Levels, Each Replacing Wholesale

主投递的路由按这个顺序解析，前者在则后者不看：

| 顺序 | 来源 | 作用范围 |
| :--- | :--- | :--- |
| 1 | job 自身的 `delivery` 字段 | 这一条 job |
| 2 | `cron.creators.<profileId>.delivery` | 这个人创建的所有 job |
| 3 | `cron.agents.<agentId>.delivery` | 这个 agent 拥有的所有 job |
| 4 | `cron.delivery` | Gateway 全局默认 |
| 5 | 记住的创建时会话路由 | 兜底 |

这里有两条容易被忽略的语义：

- **是整体替换，不是字段合并。** 官方反复用 "replaces ... whole" 与 "fields are not merged"。`agents.ops.delivery` 一旦存在，`cron.delivery` 就整块失效——哪怕前者只写了 `channel` 没写 `to`。想"继承一部分、改一部分"在这套模型里做不到，只能写全。
- **creator 覆盖 agent。** 人的默认比 agent 的默认更具体，因为同一个 agent 可能服务多个创建者。

### Who "owner" Is

`agents.<agentId>` 里的 owner 判定有一条链：job 的 `agentId` → 会话 key 里的 agent → 默认 agent。这条链解释了为什么"同一个 job 有时吃 agent 默认、有时不吃"——取决于它带不带 `agentId`。

### Routing Fields Only Apply to `announce`

一条精确的限定：`cron.delivery` 只作用于这样的 job——`announce` 模式、`channel` 不是具体值（只能是 `"last"` 或没写）、没写 `to` / `threadId` / `accountId`、也没有 owner 定向。

反过来，`delivery.mode` 为 `"none"` 或 `"webhook"` 的 job **永远不会**因为有了默认路由而获得一个聊天目的地。这条防的是"配了默认群，结果本该静默的 job 突然开始往群里发"。

### Failure Routing Is Isomorphic, Only Routing Fields Overridden

失败告警走同样的四级顺序：job 自己的 `failureAlert` 路由 → creator → agent → `cron.failureAlert`。但覆盖范围不同：

> They replace the route fields of `cron.failureAlert` whole; `enabled`, `after`, `cooldownMs`, and `includeSkipped` stay Gateway-wide.

也就是说 agent 级只能换"送哪儿"，不能换"几次才报、多久冷却一次"。所以 `cron.failureAlert.enabled: false` 依然是全局总闸，能关掉所有继承型告警——但关不掉 job 自己写了 `failureAlert` 对象的那种。

### Three Numbers for Alerts

```ts
failureAlert: CronFailureAlertRouteSchema.extend({
  enabled: z.boolean().optional(),
  after: z.number().int().min(1).optional(),
  cooldownMs: z.number().int().min(0).optional(),
  includeSkipped: z.boolean().optional(),
})
```

- `after`：连续失败几次才报，最小 1，默认 1（第一次失败就报）。
- `cooldownMs`：同一条 job 两次告警之间的最小间隔，默认 `3600000`（1 小时）。
- `includeSkipped`：跳过（skipped）算不算进"连续失败"。默认 `false`，且跳过在内部单独记账，不影响执行错误的退避。

`includeSkipped` 这个开关的存在本身就是个设计判断：**跳过不是失败**。一个每天跑的任务因为上游没数据而跳过十天，和连续失败十天，运维要采取的动作完全不同。

## The Outbound Gate

### Webhook Targets Accept Only Clean HTTP

```ts
export function normalizeHttpWebhookUrl(value: unknown): string | null {
  const trimmed = normalizeOptionalString(value);
  if (!trimmed) return null;
  const parsed = URL.parse(trimmed);
  return parsed && isHttpUrl(parsed) && !parsed.username && !parsed.password ? trimmed : null;
}
```

三个条件：是 HTTP(S)、解析得出来、**不带内嵌凭据**。`https://user:pass@host/` 这种写法会被判 null——凭据走 `webhookToken` 的 bearer 通道，不塞进 URL。

### The SSRF Policy Is a Strict Five-Field Object

```ts
export const SsrFPolicyConfigSchema = z.strictObject({
  dangerouslyAllowPrivateNetwork: z.boolean().optional(),
  allowRfc2544BenchmarkRange: z.boolean().optional(),
  allowIpv6UniqueLocalRange: z.boolean().optional(),
  allowedHostnames: z.array(z.string()).optional(),
  blockedHostnames: z.array(z.string()).optional(),
});
```

这五个字段不是"选项菜单"，是三条不同的放行轴：

| 字段 | 放行什么 | 风险等级 |
| :--- | :--- | :--- |
| `allowedHostnames` | 精确主机名例外（如本机接收器） | 低，逐个点名 |
| `dangerouslyAllowPrivateNetwork` | 整个私网 | 高，名字里就带着警告 |
| `allowRfc2544BenchmarkRange` / `allowIpv6UniqueLocalRange` | 两类特殊地址段（假 IP 代理场景） | 中，范围窄但语义隐晦 |
| `blockedHostnames` | 反向：先拒 | 只增不减，优先级最高 |

策略的作用范围是**共享的**：主投递、完成通知、失败目的地、失败告警四条 webhook 路径共用同一套政策。漏一处就成为整条链的短板，所以它被设计成一处配置。

`blockedHostnames` 有两个必须在写配置前知道的语义：

- 它在 DNS 解析之前、在所有 allow 规则之前生效——拒绝永远赢。
- 通配 `*.example.com` **不包含** apex `example.com`。要连主域一起拒，得两条都写。

### Unset Means Blocked

官方一句"Private/internal targets are blocked when omitted"——`webhookSsrfPolicy` 缺省时不是"不限制"，而是"私网与内网目标一律拦"。默认安全在这里是"默认拒绝"，不是"默认放行"。

## Retention

三条保留期，全部围绕"跑完的痕迹留多久"：

| 对象 | 默认 | 可配 | 语义 |
| :--- | :--- | :--- | :--- |
| 隔离运行会话 | `24h` | `cron.sessionRetention`；`false` 或 `"0h"` 关闭 | 完成后多久剪掉 SQLite 会话行，同时清理已归档的删除 transcript |
| 终止态运行历史 | 7 天 | 否 | 含 `lost` 行 24 小时 |
| 单 job 单类历史行 | 最新 2,000 行 | 否 | 与 7 天并行的第二道天花板 |

第三条是个容易忽略的设计：时间和行数是**两个独立的封顶**。一个高频 job（比如每分钟一次）7 天能产生上万行，只靠时间封顶会让历史表长到拖慢查询；只靠行数封顶，一个低频 job 的旧错误会永久留着。两个一起才是"既可读又有界"。

`sessionRetention` 接受字符串时长或 `false`，负时长非法。它同时管两件事（会话行 + 已归档 transcript），是因为这两份数据是同一次运行的两种残留，分开关会残留"会话没了但 transcript 还在"的孤儿。

`lost` 只留 24 小时这一点也值得记：`lost` 表示"不知道结果"的运行（进程崩了、投放后无回执）。它必须留（否则无从排查），但不能久留（它无法被判定，留着只会污染统计）。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| automation 是独立子系统 | 没有 `src/automation`，全在 `src/cron` + `cron` 配置块 |
| `cron` 配置只有文档列的那些键 | 源码里还有 `defaultTools`；schema 是 strictObject，判断键是否存在要看源码 |
| `triggers.enabled: false` 等于暂停自动化 | 只关事件侧四条路径（准入、条件、脚本 payload、stream），时间槽照跑 |
| 默认投递会写进 job | 运行时解析、绝不回写；改默认只影响未来运行 |
| 各级路由是字段级合并 | 是整体替换（replaces whole），`agents.*.delivery` 存在即让 `cron.delivery` 整块失效 |
| `skipMissedJobs` 影响所有错过的运行 | 只对 `cron` / `every` 生效；`at` 的补跑是另一条规则 |
| 失败告警的所有参数都能按 agent 覆盖 | agent / creator 只换路由字段，`enabled` / `after` / `cooldownMs` / `includeSkipped` 仍是全局 |
| 没配 SSRF 政策就是不限制 | 缺省即拦私网与内网目标 |
| `*.example.com` 也挡住 example.com | 通配不含 apex，要两条都写 |
| 历史只按天数保留 | 7 天之外还有"每 job 每类最新 2000 行"，以及 `lost` 只留 24 h |

## 读这一册要记住的三件事
1. **先分清进路**：这次运行是时间槽、事件、流、还是边沿？只有时间槽受 `skipMissedJobs` 影响，只有事件侧受 `triggers.enabled` 影响。
2. **投递是五级整体替换**：job → creator → agent → 全局 → 记住的会话。想覆盖一部分字段做不到，只能把整块写全；`none` / `webhook` 的 job 不会被默认路由污染。
3. **出站默认拒绝**：webhook 目标必须是无凭据的 HTTP(S)，SSRF 政策缺省即拦内网，`blockedHostnames` 在 DNS 之前生效且通配不含 apex。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Cron](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Cron.md)
- [Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md)
- [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)
- [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md)
- [Observability](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Observability.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [Automation configuration](https://docs.openclaw.ai/gateway/config-automation)
- [Cron jobs delivery](https://docs.openclaw.ai/automation/cron-jobs/delivery)
