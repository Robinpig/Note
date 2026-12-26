> 版本基线：v2026.12.20（commit `23b5b23`）。本页事实源头是 `src/routing/`（11 个非测试文件，`resolve-route.ts` 20 KB 是主体）与 `src/config/bindings.ts`。路径相对仓库根。

## Introduction

路由回答一个问题：**这条入站消息该交给哪个 agent、落进哪个会话**。在 OpenClaw 里它不是一段"分发代码"，而是一个**纯函数**：

```ts
export type ResolvedAgentRoute = {
  agentId: string; channel: string; accountId: string;
  dmScope?: DmScope; groupScope?: GroupScope;
  sessionKey: string; mainSessionKey: string;
  lastRoutePolicy: "main" | "session";
  matchedBy: "binding.peer" | "binding.peer.parent" | "binding.peer.wildcard"
    | "binding.guild+roles" | "binding.guild" | "binding.team"
    | "binding.account" | "binding.channel" | "default";
};
```

`resolveAgentRoute(input) → ResolvedAgentRoute`：不读数据库、不发消息、不写日志（除非开了 verbose）、无副作用。这个性质很重要——路由可以在任何地方被调用、被审计、被单测，甚至可以像 `listEffectiveGroupRouteBindings()` 那样被"预演"一遍来判断某条绑定到底有没有机会命中。

`matchedBy` 那九个取值就是**九个优先级档位**，也是排查"消息为什么去了那个 agent"的唯一可靠依据。

## Architecture Map

<div style="text-align: center;">

![](./img/openclaw-routing.svg)

</div>

<p style="text-align: center;">图 1. 九档匹配（左）与会话键的构造规则（右）；底部是三条实现细节。</p>

读这张图的方式：左边自上而下是**判断顺序**，右边是**同一次判断顺带产出的会话键**。两者不是两个过程——`choose()` 里先 `pickFirstExistingAgentId`，再 `buildAgentSessionKey`，再 `deriveLastRoutePolicy`，一次算完。

## Nine Tiers, One Pass

匹配不是遍历所有绑定做"最具体的赢"，而是**按索引取候选集，命中即返回**。候选集在建模阶段就以 7 个桶预建好，正对应前八档：

| 档 | `matchedBy` | 候选集桶 | 额外作用域校验 |
| ---: | :--- | :--- | :--- |
| ① | `binding.peer` | `byPeer[direct:<id> / group:<id>]` | peer 必须相等 |
| ② | `binding.peer.parent` | `byPeer[父 peer]` | 用父 peer 替换作用域 |
| ③ | `binding.peer.wildcard` | `byPeerWildcard` | peer kind 相等 |
| ④ | `binding.guild+roles` | `byGuildWithRoles[guildId]` | 公会 + 角色交集 |
| ⑤ | `binding.guild` | `byGuild[guildId]` | 公会相等 |
| ⑥ | `binding.team` | `byTeam[teamId]` | 团队相等 |
| ⑦ | `binding.account` | `byAccount` | 账户相等（pattern ≠ `*`） |
| ⑧ | `binding.channel` | `byChannel` | 渠道相等（pattern = `*`） |
| ⑨ | `default` | — | 默认 agent + 修复提示 |

三处容易误解的细节：

- **①↔③ 的 `peerLookupKey` 会把 `channel` 归一成 `group`**：`peerLookupKey(kind, id)` 里 `kind === "channel" ? "group" : kind`。也就是说 Discord 的"频道"与"群"在索引里是同一个键空间，绑定写 `kind: "channel"` 也能命中 `group:<id>`。这是为了让同一套绑定同时适配"群"和"子频道"两种叫法。
- **② 只在有 `parentPeer` 时生效**：线程消息（thread）的 peer 是线程 id，父消息的 peer 才是"人/群"。第②档让"按人绑的规则"能覆盖他在线程里的发言。
- **⑨ 不是"随便挑一个"**：`defaultAgentId`（调用方传入）→ 老版本单选兼容（`tryResolveLegacyCompatibilityAgentId`）→ `resolveDefaultAgentId`，且最后一步抛出的错误里带着**可直接复制的修复片段**（`{"agentId":"<agentId>","match":{"channel":…,"accountId":…}}` 加一句"然后重启 Gateway"）。

第⑨档的错误信息是这个模块最值得学的一处工程细节：**报错里写修复方案**，而不是只写"找不到 agent"。

## Candidate Sets Are Built Once, Then Cached Twice

`resolveAgentRoute` 每次调用都要拿候选集，但候选集不便宜：要遍历全部绑定、归一化 match、丢弃非法项、按桶分类。所以缓存分两层：

- **外层：`WeakMap<OpenClawConfig, EvaluatedBindingsCache>`**，以配置对象为键。失效条件是**引用变化**（`existing.bindingsRef !== cfg.bindings`）——只要配置被整体替换（热重载就是这么做的），缓存自动失效，不需要手写 invalidate。
- **内层：`byChannelAccount: Map<"channel\taccountId", { bindings, index }>`**。同一个渠道的同一个账户，候选集与索引都复用。超过 `MAX_EVALUATED_BINDINGS_CACHE_KEYS = 2000` 时**整表清空再放当前项**——不是 LRU，是一次性清空。这是典型的"缓存条目爆炸比重新计算更糟"的取舍：2000 个 (channel, account) 组合已经不是正常配置规模。

归并规则也值得记：账户内绑定（`accountId` 精确）与通配绑定（`accountId: "*"`）**按源码声明顺序归并**（`mergeEvaluatedBindingsInSourceOrder`），不是"精确优先"。所以配置里先写 `*` 再写精确账户时，`*` 的那条会先被考虑。**顺序即优先级**，改配置顺序会改变路由结果。

## Invalid Bindings Are Dropped, Not Reported

`normalizePeerConstraint` 把 `peer` 归一成四种状态：`none` / `invalid` / `wildcard-kind` / `valid`。`invalid`（有 peer 但 kind 或 id 归一化后为空）的绑定在**建模阶段就被 `continue` 掉**，不进任何桶。

这意味着一条写错的绑定（比如 `peer: { kind: "dm", id: "" }`）不会报错，只会**静默不生效**。排查时不要看"配置里有这条"，要看 `resolveAgentRoute` 的 `matchedBy` 到底是什么——`matchedBy=default` 就说明前面八档一条都没命中。

配套工具是 `listEffectiveGroupRouteBindings(cfg)`：它给每条绑定打上哨兵值（`audit-binding-<i>`）作为 agentId，再逐条"预演"路由，看能不能命中自己。**这就是"这条绑定到底有没有机会生效"的静态检查**，也是唯一不依赖真实消息的验证手段。

## Session Keys: The Other Half of the Route

路由不只决定"谁回答"，还决定"记在哪"。`buildAgentPeerSessionKey` 按 `dmScope` / `groupScope` 生成键，规则是分层的：

| 场景 | 作用域 | 会话键 |
| :--- | :--- | :--- |
| 私聊 | `main`（默认） | `agent:<id>:main` |
| 私聊 | `per-peer` | `agent:<id>:direct:<peer>` |
| 私聊 | `per-channel-peer` | `agent:<id>:<channel>:direct:<peer>` |
| 私聊 | `per-account-channel-peer` | `agent:<id>:<channel>:<account>:direct:<peer>` |
| 群聊 | `per-group`（默认） | `agent:<id>:<channel>:<kind>:<peer>` |
| 群聊 | `main` | `agent:<id>:main` |

三点补充：

- **默认值来自配置，不是硬编码**：`dmScope = input.dmScope ?? cfg.session?.dmScope ?? "main"`，`groupScope = … ?? "per-group"`。所以"为什么所有人都共用一个会话"这类问题，第一件事是看 `session.dmScope`。
- **线程不是新会话**：`resolveThreadSessionKeys()` 在 base key 后追加 `:thread:<id>`，父键单独保留。这和路由第②档是配套的——键按线程分，路由按父 peer 匹配。
- **群历史键不带 agent 前缀**：`buildGroupHistoryKey()` 产出 `<channel>:<account>:<kind>:<peer>`。群历史属于渠道而不是某个人设；两个人设看同一个群的上下文，读的是同一个历史键。

`identityLinks` 在这里起作用：`dmScope ≠ main` 时，`resolveLinkedDirectPeerId()` 会把同一人在多个渠道的 id 归并到规范名，于是"A 渠道的私聊"和"B 渠道的私聊"落进同一个会话。`dmScope = main` 时不做这层映射——因为它本来就全归一到主键。

## `lastRoutePolicy`: Where the Reply Goes Back

`deriveLastRoutePolicy()` 只有一行：`sessionKey === mainSessionKey ? "main" : "session"`。它决定"下一次主动发言往哪发"——主动消息（cron、提醒、后台任务结果）如果记的是 `session`，就回到具体会话；如果记的是 `main`，就回到主会话。

配套的 `resolveInboundLastRouteSessionKey()` 在入站时把"要记住哪个键"算出来。这是一个很轻但很关键的设计：**把"回复到哪"变成路由输出的一部分**，而不是让每个调用方自己判断。

## Agent Id Resolution: Fail Loud

`pickFirstExistingAgentId(cfg, agentId)` 的顺序：

1. 空 id → `tryResolveLegacyCompatibilityAgentId`（老版本单选兼容）→ `resolveDefaultAgentId`；
2. id 在配置的 agent 列表里 → 用它（先 `normalizeAgentId`）；
3. id 是 `DEFAULT_AGENT_ID`（`"main"`）→ **无条件接受**，即使配置里没有这个 agent；
4. 配置里一个 agent 都没有 → 接受原值；
5. 其余 → 抛 `AgentSelectionRequiredError`，错误里列出全部可用 agent id 与 `surface: "route binding"`。

第③条是兼容性妥协：历史配置大量使用 `main` 作为隐式 agent id，`DEFAULT_AGENT_ID` 因此永不报错。第⑤条是本模块的纪律：**绑定指向一个不存在的 agent 时宁可启动失败，也不静默回落到默认 agent**——静默回落会让"消息进了错误人设"这种事故极难定位。

## What This Page Does Not Cover

- 渠道侧怎么把消息解析成 `{ channel, accountId, peer }` → [Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md)
- 会话键之后的落库与投影 → [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)
- 绑定在鉴权体系里的位置（谁能改绑定） → [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)

## Source Map

| 文件 | 内容 |
| :--- | :--- |
| `src/routing/resolve-route.ts` | 九档匹配、双层缓存、`listEffectiveGroupRouteBindings()` |
| `src/routing/session-key.ts` | `buildAgentPeerSessionKey()`、`buildGroupHistoryKey()`、`resolveThreadSessionKeys()`、`lastRoutePolicy` |
| `src/routing/binding-scope.ts` | `routeBindingScopeMatches()`、对账归一化 |
| `src/routing/peer-kind-match.ts` | kind 匹配（`channel` 与 `group` 等价） |
| `src/routing/account-id.ts`、`account-lookup.ts` | 账户归一与查找 |
| `src/config/bindings.ts` | `listRouteBindings()` |

## Corrections

| 旧页断言 | 现基线（v2026.12.20） |
| :--- | :--- |
| 「路由是一个分发模块，读库写日志」 | 是**纯函数** `resolveAgentRoute(input) → ResolvedAgentRoute`：不读库、不发消息、只可能打 verbose 日志 |
| 「遍历全部绑定选最具体的」 | 候选集在建模阶段预分 7 个桶，**按索引取候选、命中即返回**，不是全表比较 |
| 「精确账户优先于通配」 | 账户内绑定与 `accountId: "*"` 按**源码声明顺序**归并（`mergeEvaluatedBindingsInSourceOrder`）——顺序即优先级 |
| 「非法绑定会报错」 | `invalid` 在建模阶段被 `continue` 静默丢弃，只能靠 `matchedBy` 与 `listEffectiveGroupRouteBindings()` 反查 |
| 「缓存用 LRU」 | 外层是按配置对象引用的 `WeakMap`；内层 `byChannelAccount` 超 `2000` 键时**整表清空**，不是 LRU |
| 「找不到 agent 就回落默认」 | 只有空 id / `DEFAULT_AGENT_ID` 才回落；绑定指向不存在的 agent 抛 `AgentSelectionRequiredError`，错误里带可复制的修复片段 |

## 读这一册要记住的三件事

1. **`matchedBy` 是唯一可靠依据**。九个取值就是九档优先级，排查「消息为什么去了那个 agent」只看它；`default` 说明前八档一条都没命中，而不是「随机挑了一个」。
2. **顺序就是优先级，缓存只认引用**。同一账户内绑定按源码声明顺序归并，改配置顺序会改路由结果；外层缓存以 `cfg.bindings` 引用失效，热重载整体替换配置就自动清空。
3. **静默丢弃比报错更常见**。非法 peer 在建模阶段就被扔掉、不报错；唯一不依赖真实消息的验证手段是 `listEffectiveGroupRouteBindings()` 的哨兵预演。

## Links

- [OpenClaw 枢纽页](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md) / [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)
- [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md) / [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md)

## References

- [OpenClaw 官方文档：Concepts（路由与会话键的对外说明）](https://github.com/openclaw/openclaw/tree/v2026.12.20/docs/concepts)
- [Discord 开发者文档：Guild / Channel / Thread 模型（第④⑤档与 `thread` peer 的现实来源）](https://discord.com/developers/docs/resources/guild)
- [Slack 平台文档：Team 与 Channel（第⑥档 `binding.team` 的来源）](https://api.slack.com/apis)
- [MDN: `WeakMap`（外层缓存为什么能以对象引用为键自动失效）](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap)
