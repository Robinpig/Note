## Introduction

Channel 是 harness 的**入口适配层**：它把飞书、钉钉、企业微信、微信、GitHub、GitLab 这些风格完全不同的消息源，压成同一条 `InboundMessage`，交给 `Gateway` 变成一次 agent turn，再按原路把回复投回去。

这一层的价值不在于「接了多少平台」，而在于**三件与平台无关的麻烦事被统一处理了**：同一条消息被平台重投怎么办、两个 bot 互相回话怎么停、多副本部署时 token 与去重状态在哪。读懂这三个问题，六个适配器就只剩「认证方式 + 报文格式」的差异。

本篇按 SPI → 路由 → 会话键 → 网关并发 → 公共三件套 → 平台矩阵 的顺序讲，最后拿飞书和微信做两个对照样本——一个是「标准 HTTP 回调」，一个是「长轮询 + 收件箱抢占」。

> [!NOTE]
> 版本基线：`v2.0.5`。SPI 在 `agentscope-harness` 的 `io.agentscope.harness.agent.gateway`（`Gateway` / `ChannelManager` / `ChannelRouter` / `MsgContext` / `SessionTurnGate` / `WakeupDispatcher` 等 28 个类，其中 `channel` 子包 13 个、`channel/chatui` 4 个）；实现在 `agentscope-extensions-channel`，共 92 个类（含测试），主源分布：`common` 7、`feishu` 8、`dingtalk` 9、`wecom` 8、`weixin` 21、`github` 8、`gitlab` 7。**没有任何 channel starter**，装配靠 `ChannelFactory` + `agentscope.json` 或手写 `fromProperties`。

![Channel 的一次往返](img/channel-routing-path.svg)

图读法：左边是六个平台的入站形态（三个加密回调、一个 Stream WebSocket、两个 Webhook、一个长轮询），中间三件套是每条消息都要过的闸门（去重 → 防环 → 路由），右边是 `MsgContext` 如何把「谁在哪个会话里说话」折叠成一个稳定的 session key。底部两条是被文档写反的地方：并发不是「公平排队」而是「忙则丢弃」，以及微信这个平台在文档里根本没有页面。

## The Channel Contract

```java
public interface Channel {

    String channelId();

    ChannelConfig config();

    default void init(Gateway gateway) {}

    default void start() {}

    default void stop() {}

    Mono<Msg> dispatch(InboundMessage message);

    default Flux<AgentEvent> dispatchStream(InboundMessage message) { ... }

    default void deliver(OutboundAddress address, List<Msg> messages) {}

    default Mono<String> deliverWithReceipt(OutboundAddress address, List<Msg> messages) { ... }

    default boolean applyRoutingConfig(ChannelConfig newConfig) { ... }
}
```

方法分成三组，只有两个是必须实现的：

| 组 | 方法 | 说明 |
| :--- | :--- | :--- |
| 身份 | `channelId()` / `config()` | id 必须与 `ChannelConfig.channelId()` 一致，否则路由查不到 |
| 生命周期 | `init(Gateway)` / `start()` / `stop()` | `init` 由 `ChannelManager.initAll` 注入网关；`start` 才连外部传输 |
| 收发 | `dispatch` / `dispatchStream` / `deliver` / `deliverWithReceipt` | `dispatch` 是唯一抽象方法，其余默认实现可覆写 |

`applyRoutingConfig(...)` 是一个容易被忽略的能力：**路由配置能热替换**，返回 `false` 表示这个适配器不接受运行时改绑。多租户场景里改 `bindings` 不必重启进程。

`dispatch` 内部的标准动作是三步（各适配器一致）：`router.resolveRoute(config, msg)` 得到 `RouteResult` → `gateway.run(context, messages, outboundAddress, runtimeContext)` → 把 `Msg` 交给平台的发送 API。

## Routing: Nine Tiers

`ChannelRouter` 的优先级表是这个子系统最该背下来的一张：

```java
 * <ol>
 *   <li><b>explicit</b> — InboundMessage#preferredAgentId() short-circuit
 *   <li><b>peer</b> — exact Peer#key() match (e.g. "direct:u_42")
 *   <li><b>peer.parent</b> — exact match on the thread-parent peer's key
 *   <li><b>guild + roles</b> — guild id matches AND sender holds at least one binding role
 *   <li><b>guild</b> — guild id matches (no role constraint)
 *   <li><b>team</b> — team id matches
 *   <li><b>account</b> — account id matches
 *   <li><b>channel</b> — channel id matches
 *   <li><b>default</b> — ChannelConfig#defaultAgentId() or globalDefaultAgentId
 * </ol>
```

**同一层内，`bindings` 列表里第一个命中的胜出**——所以顺序即语义，把宽规则放在窄规则前面会吃掉后面的路由。

两个细节：`explicit` 只是「选 agent」的短路，`sessionScope` 与出站地址仍然要查绑定；`default` 层兜底是 `globalDefaultAgentId`，构造时传 `null` 会变成字符串 `"main"`——这解释了为什么 `bindMainAgent` 注册的 agent 恰好能被兜底命中。

`ChannelBinding` 用一个 record 表达所有层级，靠工厂方法表达意图：

```java
public record ChannelBinding(
        String agentId,
        String peer,
        String parentPeer,
        String guild,
        Set<String> roles,
        String team,
        String account,
        String channel) {

    public static ChannelBinding forPeer(String peer, String agentId) { ... }
    public static ChannelBinding forGuildRoles(String guild, Set<String> roles, String agentId) { ... }
    ...
}
```

## Session Keys: DmScope

路由决定「哪个 agent」，`DmScope` 决定「哪个 session」。四档，默认 `MAIN`：

```java
public enum DmScope {
    MAIN,                      // 所有私聊共享一个 session
    PER_PEER,                  // 每个 peer 一个 session
    PER_CHANNEL_PEER,          // peer + 渠道名
    PER_ACCOUNT_CHANNEL_PEER;  // peer + 渠道 + 账号（多 bot）

    public static DmScope defaultScope() { return MAIN; }
}
```

`MAIN` 是默认值这件事值得单独强调：**多用户部署如果忘了配，所有私聊会挤进同一个 session**——上下文串味、并发互斥互相干扰，表现是「A 用户看到 B 用户的对话」。多用户场景必须显式改成 `PER_PEER` 或更细。

会话键由 `MsgContext.canonicalKey()` 折叠出来，规则四行：

| 场景 | 键的构成 |
| :--- | :--- |
| 私聊 + `MAIN` | 只有 `channel` 字段——所有人一个 session |
| 私聊 + 其它 scope | `room = peerId`，`PER_ACCOUNT_*` 再加 `group = accountId` |
| Thread | `room = 父 peer id`，`threadId = 本 peer id` |
| 频道/群 | `room = peer id`，`group = guild` |

```java
public record MsgContext(
        String channel, String group, String room, String threadId, String threadTs, String userId) {}
```

`userId` 字段**不参与** `canonicalKey()`——注释写得很清楚：同一个用户在不同 thread 里的对话必须是不同 session。路由解析出的 `agentId` 会被塞进 `extra()` 的 `"agentId"` 键，网关据此从注册表里挑实例。

## Gateway: Serialize Or Drop

`Gateway` 的契约很短：

```java
public interface Gateway {
    void bindMainAgent(HarnessAgent agent);
    default void registerAgent(String agentId, HarnessAgent agent) {}
    Mono<Msg> run(MsgContext context, List<Msg> messages);
    default Mono<Msg> run(MsgContext context, List<Msg> messages, OutboundAddress outboundAddress) { ... }
    ...
}
```

它管三件事：**会话串行**（同一 session 的 turn 不并发）、**agent 路由**（按 `extra["agentId"]` 找实例，找不到回落主 agent）、**记「最后路由」**（`outboundAddress` 存成会话的 last route，供子 agent 播报这类主动消息回投）。

串行的实现是 `SessionTurnGate` + `TurnBusyException`，而**实际行为是丢弃而不是排队**：

```java
/**
 * Thrown when a session turn gate cannot be acquired because another turn holds the lock.
 *
 * <p>{@link HarnessGateway} maps this to an empty {@link reactor.core.publisher.Mono} so duplicate
 * wakeup or concurrent inbound requests for the same session are skipped rather than queued.
 */
```

这直接推翻文档里「同一 session 的并发消息会**公平排队**」的说法（见 [Doc-Site Calibration](#docsite-calibration)）。语义差别很大：排队意味着后到的消息最终会被处理；丢弃意味着它**静默消失**，只在日志里留一条。要保证不丢，得靠上游的重试（平台重投 + 去重键幂等），也就是下一节的三件套。

与丢弃互补的是 `WakeupDispatcher`：它订阅 `MessageBus.subscribeWakeup()`，每收到一个信号就把持久唤醒队列排空，对**空闲**的会话调用 `WakeupTarget.runWakeup(...)` 起新一轮。子 agent 完成、异步工具结果、未来的 Team 消息、定时触发都走这一条。所以「忙时丢弃 + 醒来再取」构成了一套完整语义：**入站可以丢，唤醒不能丢**。

## The Common Triple

`channel-common` 只有 7 个类，但它是六个适配器的共用脑干。

### 去重

```java
public interface InboundEventDeduplicator {
    boolean firstSeen(String key);
}
```

规则全在注释里，且每条都是踩过的坑：

- **键由调用方自己拼**，通常是 `channelId + "|" + platformEventId`。
- **必须按部署加命名空间**：平台事件 id 只在一个部署内唯一，两个部署共用一个 key 会互相丢消息。
- **默认实现是 JVM 堆**，只能进程内去重；换副本或重启后同一事件会被再处理一次。
- **必须线程安全**：回调线程是并发的。

### 防环

```java
/**
 * Per-peer sliding-window throttle for inbound channel events. Protects the bot from being looped
 * into runaway interaction with another bot (or a stuck user/script).
 *
 * <p>Defaults follow OpenClaw: 20 events / 60s window. Once tripped the peer is placed in a 60s
 * cooldown during which allow(String) returns false.
 */
public final class BotLoopGuard {
    public BotLoopGuard() { this(20, 60_000L, 60_000L); }
}
```

三个参数：**每个 peer 60 秒内最多 20 条**，超了进 **60 秒冷却**，冷却期内 `allow()` 恒 `false`。注释还解释了一个实现细节：空闲 peer 的清理是**机会式**的——不启后台线程，靠下一次 `allow()` 顺带扫，所以一个 peer 最晚会多滞留一个周期才被回收。

这个类的默认值直接对标 OpenClaw，和本库 [OpenClaw 笔记](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md) 里那套「防自激」是一个思路：**限速比识别「对面是 bot」更可靠**。

### Token 缓存

`AccessTokenStore` + `CachedAccessToken` + `InMemoryAccessTokenStore`：把 `tenant_access_token` 这类会过期的出站凭证缓存起来，带过期时间；多副本时换成共享实现，避免每个副本各自去换一次同一个 token。

### 多副本接线

两个 store 的注入方式是**构造重载**，不是配置：

```java
FeishuChannel.fromProperties(channelId, routing, rawProperties, deduplicator, tokenStore);
```

配置驱动路径（`agentscope.json` → `ChannelFactory`）永远用进程内默认实现。也就是说，**多副本部署必须走代码装配**，否则去重与 token 都会退化成「每个副本各一份」。

## Platform Matrix

| 平台 | 类数 | 入站形态 | 出站 | 特有件 |
| :--- | ---: | :--- | :--- | :--- |
| 飞书 / Lark | 8 | HTTP 回调（URL 校验 + 事件订阅），可加密 | `/open-apis/im/v1/messages` | `FeishuCrypto`、`FeishuAccessTokenProvider` |
| 钉钉 | 9 | **Stream 协议（持久 WebSocket）**，另有回调 | 开放平台 API | `DingTalkStreamClient`（`java.net.http.WebSocket`）、`DingTalkCallbackCrypto` |
| 企业微信 | 8 | 加密回调 | 应用消息 API | `WeComCrypto`、`WeComAccessTokenProvider` |
| 微信（个人） | 21 | **官方 iLink 长轮询** | 发送 API | `WeixinLoginClient`、`WeixinInboxClaim`、`WeixinLease`、`WeixinEndpointPolicy` |
| GitHub | 8 | Webhook（HTTP） | Issue / PR 评论 | `GitHubSignatureVerifier`（`X-Hub-Signature-256`）、`GitHubBotIdentityResolver` |
| GitLab | 7 | Webhook（HTTP） | Note API | `GitLabBotIdentityResolver` |

每个适配器的类构成几乎一样：`XxxChannel`（实现 `Channel`）+ `XxxInboundMapper`（平台报文 → `InboundMessage`）+ `XxxOutboundClient`（发消息）+ `XxxChannelProperties` + `XxxChannelRegistry` + 回调/传输入口 + 加密或签名。**`TYPE` 常量**（如 `FeishuChannel.TYPE = "feishu"`）就是 `agentscope.json` 里的平台标识。

两个值得注意的差异：

- **GitHub / GitLab 有「自我识别」这一步**，社交平台没有。`GitHubBotIdentityResolver` 拿 PAT 调 `GET /user` 解析 bot 自己的 user id，webhook 收到自己发的评论时直接丢弃——否则 bot 会回复自己的回复，形成无限循环。这是防环的第二道闸，和 `BotLoopGuard` 的限速互补：**限速兜住「对面是 bot」，身份识别兜住「对面是我自己」**。
- **微信有「收件箱抢占」语义**。`WeixinInboxClaim(messageId, payload, claimId)` 的注释是「一次投递尝试；claimId 防止迟到的完成回写到更新的尝试」，`WeixinLease(holderId, generation)` 提供带代际的租约——长轮询下同一条消息可能被多个 worker 同时拉到，没有 claim/lease 就会双回复。

## Two Adapters In Detail

### 飞书：标准回调长什么样

```java
/**
 * Inbound: relies on Spring-managed FeishuCallbackController which receives the URL verification
 * handshake and event-subscription callbacks, optionally decrypts via FeishuCrypto, deduplicates
 * by header.event_id, runs the bot-loop guard, and dispatches into this channel.
 *
 * Outbound: uses FeishuOutboundClient to call /open-apis/im/v1/messages, authenticating with a
 * tenant_access_token from FeishuAccessTokenProvider.
 */
```

四个动作的顺序就是一条消息的完整生命周期：**解密 → 去重（`header.event_id`）→ 防环 → dispatch**。加密格式在 `FeishuCrypto` 里写死：

| 项 | 值 |
| :--- | :--- |
| 报文 | JSON `{"encrypt":"<base64>"}` |
| 密钥派生 | `SHA-256(encryptKey)`，32 字节 |
| 密文布局 | `16 字节 IV` + `AES-256-CBC` + PKCS#7 |
| 签名校验 | `SHA-256(timestamp + nonce + encryptKey + body)` |

**密钥是 SHA-256 摘出来的，不是直接当 AES key 用**——自己写回调校验时按这个派生方式对齐，否则解出来是乱码。

### 微信：长轮询为什么需要 21 个类

个人微信没有 webhook，只有 iLink 长轮询 + 登录态，所以它多出一整套状态机：`WeixinLoginClient` / `WeixinLoginChallenge` / `WeixinLoginStep` / `WeixinLoginSession`（扫码登录多步）、`WeixinStateStore`（登录态持久化）、`WeixinInboxClaim` / `WeixinLease`（抢占与租约）、`WeixinEndpointPolicy`（端点白名单）、`WeixinProtocolHeaders`（协议头拼装）、`WeixinCredentialProvider` / `WeixinCredentialRejectedException`（凭证失效与重登）。

这也解释了它为什么在文档里没有页面：**它的失败模式（掉登录、重登、消息重复投递）和「配置一个 webhook」不是一个量级**，不是一个 5 分钟能接完的平台。

## Doc-Site Calibration

| 文档说法 | 源码事实 |
| :--- | :--- |
| 「同一 session 的并发消息会**公平排队**」 | `TurnBusyException` 被映射成 **空 Mono**，并发请求**跳过而非排队**；不丢消息靠平台重投 + 去重 |
| 平台表只有 5 个（钉钉/飞书/GitHub/GitLab/企业微信） | 源码有 **6 个**：多出 `weixin`（21 个类，最大的一个适配器），没有对应文档页 |
| 「三个通用组件：IdempotencyStore / BotLoopGuard / AccessTokenStore」 | 与源码一致（`channel-common` 7 个类，含接口、内存实现与 `CachedAccessToken`） |
| 「多副本请用 `fromProperties` 重载」 | 与源码一致，且配置驱动路径无法注入共享实现——这是硬约束 |
| 文档未提 `applyRoutingConfig` | `Channel` 提供路由配置热替换，返回 `false` 表示不支持 |
| 文档未提九级路由 | `ChannelRouter` 有 9 层优先级，层内按 `bindings` 顺序先到先得 |

## When To Use It

- **要接 IM 平台给终端用户用**：直接用现成适配器，别自己写 `Channel`——加密、签名、去重、防环这四件事各自都有坑。
- **只是给自己的服务做入口**：用 `chatui` 包里的 `ChatUiChannel`（`SendOptions.userId(...)` 一行搞定），它就是文档快速开始里的那个。
- **多副本部署**：默认实现会同时丢掉「跨副本去重」和「共享 token」，必须代码装配共享 store。
- **高并发单会话**：清楚「忙则丢弃」的语义，把幂等和重试放在平台侧（事件 id + `firstSeen`），不要指望网关排队。

## Links

- [`RAG.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/RAG.md)：同属 extensions 的另一组适配器，可对照「契约在 core / 实现在 extensions」的同一套做法
- [`HarnessAgent.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/HarnessAgent.md)：`Gateway.run` 最终驱动的那一层
- [`Session.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md)：会话键与状态持久化，`MsgContext` 的下游
- [`Service.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Service.md)：服务层的 `ChannelWorkBridge` 如何把 channel 入站接进托管会话
- [`Message.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Message.md)：`Msg` 在入站映射与出站投递里的形态
- [`AgentScopeJava.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/AgentScopeJava.md)：子系统总览与阅读顺序
- [`Protocol.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Protocol.md)：另一类「对外接口」——协议面靠 SSE/REST 暴露事件流，与 channel 的聊天平台入站分工不同
- [`Team.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Team.md)：`MessageBus.inboxPush` 与 `enqueueWakeup` 的另一组调用方——团队用「消息落盘 + 唤醒」而非直接调 agent

## References

- AgentScope Java v2.0.5 源码：`agentscope-harness/src/main/java/io/agentscope/harness/agent/gateway/`（`Gateway`、`ChannelManager`、`ChannelRouter`、`MsgContext`、`SessionTurnGate`、`WakeupDispatcher`、`channel/`）
- AgentScope Java v2.0.5 源码：`agentscope-extensions/agentscope-extensions-channel/agentscope-extensions-channel-common/`（`InboundEventDeduplicator`、`BotLoopGuard`、`AccessTokenStore`）
- AgentScope Java v2.0.5 源码：`agentscope-extensions/agentscope-extensions-channel/agentscope-extensions-channel-{feishu,dingtalk,wecom,weixin,github,gitlab}/`
- AgentScope Channel 指南：<https://java.agentscope.io/v2/zh/docs/harness/channel>
- AgentScope Channel 适配器：<https://java.agentscope.io/v2/zh/integration/channel/index>
