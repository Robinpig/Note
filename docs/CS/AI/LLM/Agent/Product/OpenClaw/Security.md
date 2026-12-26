## Introduction

OpenClaw 的安全模型只有一句话：**任何执行前先认领权限，任何副作用前再校验一次**。

后半句才是重点。「先校验」很容易做对，「再校验」才是真正区分别人系统的地方——因为一旦中间夹了 `await`、队列、事务、跨进程 RPC，之前那份校验结果就已经过期了。所以这一页不从「有哪些机制」开始讲，而从**判断原则**开始，再用一条入站消息把九个校验点串起来。

它与 [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md) 的握手面、[Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md) 的准入面、[Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md) 的写路径交错，但视角不同：那些页讲各自怎么工作，这一页讲**它们共享的那条不变量**。

<div style="text-align: center;">

![](./img/openclaw-security.svg)

</div>

<p style="text-align: center;">图 1. 九道校验的完整链路：左侧是消息推进的九个阶段，中间节点编号对应校验点，右侧写该关校验的是什么；底部三块是 scope、审批与审计中最容易记错的口径。</p>

## Three Inequalities

这套范式可以压缩成三条不等式，读任何一处源码都可以拿它们对照：

1. **匹配标识 ≠ live authority**。credential hash 对、TTL 没过、id 一致，都不能推出「此刻仍持有权限」。权限是**活的绑定**：owner 换人、run 被 supersede、generation 前进，都会让旧前提失效。
2. **等待不授予权限**。任何 `await` 之后、任何副作用之前都要重校验。等待期间发生的事故是这类系统最常见的漏点——不是鉴权写错了，而是鉴权写早了。
3. **已持久化的 verdict ≠ 可立即执行**。审批落库、claim 落库、placement 落库，都只是「记录了一次判定」，执行前仍要复校。

这三条之所以值得单独列出，是因为它们不是某个模块的实现细节，而是**每个模块都要各自遵守**的公共纪律。任何一处偷懒都会变成整条链的短板。

## Nine Checks

一条入站消息从平台事件到出站投递，沿途有九个校验点（图 1）：

| # | 校验点 | 校验的是什么 | 失败后果 |
| :--- | :--- | :--- | :--- |
| 1 | `ChannelTurnAdmission` | 这个事件**值不值得**唤醒 agent | `observeOnly` / `handled` / `drop` |
| 2 | turn claim / placement 准入 | 谁**独占**这一轮（owner + sessionId + runId + environmentId + ownerEpoch 全匹配）| 拒执行；stale worker 拿不到 authority |
| 3 | run authority 捕获 | 在准入点签发执行身份令牌 | 无令牌则审计断链 |
| 4 | writer fence | 写入方是不是**当前** writer（`expectedWriterRunId` / `lifecycleRevision`）| 拒写 |
| 5 | tool-loop admission | 这批工具调用有没有越过循环阈值 | 超阈值直接中断 |
| 6 | commit guard | 从 preflight 到落盘，authority 是否**中途变了** | 要求 retry |
| 7 | writer fence（事件流） | 同 4，作用于 transcript 逐条事件 | 写入被拒 |
| 8 | run ownership + custody fence | `claimId` + `generation` 还匹配吗；投递队列身份对吗 | 不广播 / 不投递 |
| 9 | execution identity | 「谁、从哪、以何强度准入」是否被固化 | 只影响可追溯性，**不阻断执行** |

第 9 条的不对称是刻意的：审计失败不该让业务停摆，否则「审计系统挂了」就等于「整个系统挂了」。代价是必须接受「存在没有审计记录的 run」这个可能性，并靠巡检去发现。

第 1 条与第 5 条的差别也值得注意：第 1 条决定「要不要开始」，第 5 条决定「要不要继续」。前者是准入，后者是防跑飞，混在一起会让「用户问了一句无关的话」被当成「攻击」处理。

## Auth and Device Identity

Gateway 认证支持多源：显式 token、bootstrap token、password、已存 device token。认证优先级是 explicit token → bootstrapToken → password → stored device token。

设备身份的核心不是「有 token」，而是**证明持有私钥**：

- 设备身份用非对称签名。协议面（`infra/device-identity.ts`）是 **Ed25519**，`deviceId = SHA-256(raw 32-byte public key)` 的 hex；
- 签名覆盖 pipe-delimited canonical payload：`v3|deviceId|clientId|clientMode|role|scopes|signedAtMs|token|nonce|platform|deviceFamily`；
- `signedAtMs` 与服务器时钟的偏差容忍 **10 分钟**；
- 此后每次连接都把 Gateway 签发的 deviceToken 并入 payload，于是**签名绑定 token**——token 被换掉，签名就对不上。

这里有一条跨客户端的**分叉**必须分清：Swift/macOS app 侧走 Secure Enclave 的 **P-256**（Apple 安全芯片不支持 Ed25519），Node/TS 侧是 **Ed25519**。这是不同客户端的两条签名路径，不是同一协议的两种实现——写联调文档时把两者混为一谈，会得到一个谁都实现不出来的协议。

一条容易被忽略的连接策略（`connect-policy.ts`）：**既不是 control-ui、也不是 loopback 上的 gateway-client+backend、又没完成设备配对的连接，scope 直接被剥成空集**。也就是说，远程 / Tailscale 访问只有「设备配对」一条路，没有「我有 token 所以我什么都能做」这种捷径。

## Authorization: 13 Scopes

`src/gateway/operator-scopes.ts` 里的 scope 是**闭集，共 13 个**，且都带 `operator.` 前缀：

| scope | 含义 |
| :--- | :--- |
| `operator.admin` | 管理面 |
| `operator.read` | 读 |
| `operator.write` | 写（会话语义层） |
| `operator.cron` | 定时任务 |
| `operator.sessions.read` | 会话读 |
| `operator.sessions.write` | 会话写 |
| `operator.session-share.read` | 会话共享读（发布面）|
| `operator.session-share.steer` | 会话共享 steer |
| `operator.approvals` | 审批 |
| `operator.questions` | 问答交互 |
| `operator.pairing` | 配对 |
| `operator.talk` | 语音对话 |
| `operator.talk.secrets` | 语音凭据 |

「8 个闭集」这个旧认识必须改掉——**是 13 个**，而且多出来的四个（`cron`、`sessions.read`/`sessions.write`、`session-share.*`）正好对应「定时任务、会话读写分离、会话共享」这三块后来长出来的能力。scope 数量增长本身就是架构演进的证据。

**方法到 scope 的映射**在 `method-scopes.ts`：按方法解析出**最小权限** scope 集（`resolveLeastPrivilegeOperatorScopesForMethod`），带动态方法的还有单独解析分支。HTTP 面另有 device-token 回退策略，自宣 scope 只在可信 ingress 上被采纳。

一个必须说清的细节：**未分类方法不是默认拒绝**。`resolveDefaultCliScopes` 的逻辑是——方法被分类过就用最小权限；没分类就回落 `CLI_DEFAULT_OPERATOR_SCOPES`，而这个默认集是：

```
admin, read, write, approvals, questions, pairing, talk.secrets
```

也就是说 **CLI 默认拿的是含 admin 的七件套**。这条对安全评审很关键：如果按「未分类即拒绝」去推理，会得出「新增方法默认安全」的错误结论，实际是「新增方法默认继承 CLI 的大权限」。新增 Gateway 方法时**必须显式登记 scope**，这不是风格问题。

## Approvals

`operator-approval-store` 是审批状态转换的**唯一 durable owner**：纯状态机 + 持久，且 **first-answer-wins**（先到的答复生效，后来的丢弃）。

状态机约束不只写在代码里，还写进了 DDL 的 CHECK 元组——`pending` 不允许有 decision、`allowed` 必须带 `allow-*` 原因、`expired` 必须是 deny + timeout。把约束放进存储层的好处是：任何绕过应用层的写入都会被数据库拒绝。

过期的处理方式是 **lazy + claim-time**，不是定时器：没有后台线程扫表，而是在认领时检查是否过期。少一个定时器就少一类「定时器没跑起来，过期审批一直挂着」的故障。

重启时的收尾：孤儿 `pending` 行统一以 `gateway-restart` 取消。这条是必须有——否则重启后一个永远等不到答复的审批会让调用方一直挂着。

`exec-approval-manager` 坚持两条：**持久先于任何 wait / deliver**（先落库再等结果，避免「等到了但没记下」），以及 **allowed verdict 仍复校 live authority**——本地 binding 没了就返回 `null`，存储失败一律 fail-closed。

执行身份伴随表只记 provenance，**永不授予权限**。这条边界很细但如果搞错会很危险：把「有个身份记录」当成「有权限」，等于给审计表提权。

## Audit

`src/audit/` 是真正的审计事件系统，落在 per-agent state DB 的 `audit_events` 表。

| 项 | 值 |
| :--- | :--- |
| 事件契约版本 | `AUDIT_EVENT_SCHEMA_VERSION = 1` |
| 三类 `kind` | `agent_run` / `tool_action` / `message` |
| 脱敏 | 每条 `redaction: "metadata_only"`——只存元数据，不存消息正文 |
| 写入模型 | 单写者 FIFO 队列，pending 上限 **4,096** |
| 保留 | **30 天** / 最多 **100,000** 行 |

写入不是每条直写，而是入队后逐条 drain。原因很实在：审计是高频写，直写会和业务写抢同一把 SQLite 锁；单写者把竞争变成排队，锁冲突就退化成延迟。

出站抑制的原因码里会出现 `cancelled_by_message_sending_hook` / `empty_after_message_sending_hook`——那是 hooks 在广播前取消或清空出站消息的**落盘证据**。这类字段的价值在于：当用户问「为什么这条消息没发出去」，答案是确定的一条记录，而不是一串猜测。

### Shape of the Execution Identity

执行身份令牌分三层描述：

- **ingress**：从哪进来——`local-cli`、`gateway-client`、`channel`、`api`、`schedule`、`webhook`、`subagent`、`acp`、`worker`、`plugin` 等，各带 `boundary` 与 `state`；
- **runtime**：在哪跑——gateway / embedded / worker / plugin-harness / acp；
- **assurance**：凭什么信——若干 kind × 三档强度：**self-asserted < boundary-verified < cryptographic**。

强度三档是这套设计的表达能力所在：同是 `channel` ingress，「渠道自报」和「渠道带签名准入」的可信度天差地别，用同一档描述就等于没有描述。

令牌在**权威 run admission 处捕获**，与会话写路径的写前校验同源——不是事后补记。这一点决定了它能不能用于追责：事后补记的身份只能说明「系统以为是谁」，准入时捕获的身份才是「当时确实是谁」。

## Scans and Secrets

`src/security/` 里大量 `audit-*` 前缀文件是**安全自检扫描器，不是运行时权限执行点**。真正的执行点在写路径、压缩与授权层；扫描器负责告诉你「你的配置现在长什么样、哪里危险」。

聚合的 finding 包括：危险配置标志、exec 文件系统策略漂移、gateway 配置、DM 策略、deep code safety、mcporter registry、插件信任。

其中最值得单独说的是 **exec 漂移检测**：它专门抓「mutating fs 工具（write / edit / apply_patch）被禁，但 exec / process 仍可改文件」这种**策略错位**。这类漏洞的特征是「看起来禁了，实际绕得过去」——只查单项配置永远发现不了，必须做交叉一致性检查。

插件供应链侧查的是：`plugins.allow` 里的**幽灵条目**（指向不存在插件的 id，可被新插件抢注）、没有 allowlist 的扩展、宽松工具策略、npm 未钉版本 / 缺 integrity / 版本漂移。

密钥遮蔽 `maskApiKey` 是 **UTF-16 安全**的（不在代理对中间切断），与审计 / 日志输出同源——一处实现，避免「日志脱敏了但审计没脱敏」。

Secrets 的 `SecretRef` 语义是 fail-closed：provider 必须 enabled、未被 deny、且在 allowlist 内，才应用。

另有一层独立护栏：仓库 `git-hooks/pre-commit` 在提交前扫描 blocked literals，命中即 `[REDACTED]` 并拒绝提交。那是 OpenClaw **源码自身**的护栏，与运行期安全层无关，但同样属于「防泄漏」这条线。

## Pairing

`src/pairing/` 目录里混着**两套互不相关**的配对，读代码前先分开：

**(A) 渠道 DM 配对**——决定谁能私聊 agent，是 [Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md) allow-in 门的上游：

- `issuePairingChallenge` 建码并回复提示，同时发 `channel_pairing_requested` hook；
- 码是 8 位，字母表 `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`——**去掉了 I、O、0、1**（易混字符），用 `crypto.randomInt` 取；
- pending TTL **1 小时**，每 account 最多 **3 个**待处理；
- 状态落共享 state DB 的 `channel_pairing_requests` + `channel_pairing_allow_entries` 两表。

**(B) 设备配对的 setup-code minting**——原生 app ↔ Gateway 的上游，握手的加密与状态本体在 `src/infra/device-*` 与 Gateway 的 join-http 路由里，不在此目录。

流程是「短码 → payload → 握手 → 长效凭据」：

1. Gateway 铸 `PairingSetupPayload`（base64url JSON：`{url, bootstrapToken, expiresAtMs, tlsFingerprint}`）并注册随机短码（128-bit，落 `device_pairing_join_codes`，必填过期），呈现为 QR `/j/<code>`；
2. app 打开 `/j` → `redeemDevicePairingJoinCode` **burn-once**（读后即删、先清过期）换回 payload；
3. app 用 bootstrap token（32B base64url，TTL 10 分钟，常量时间比较）作认证源连 WS，建/载自身 keypair 签 canonical payload；
4. `device_pair_setup_completions` 关联一次性 setup（同 `setupId` 不可二次兑换），此后用存储的 device token + key 认证。

**TLS 指纹随 payload 下发**这一步很关键：配对即钉证书。否则首次连接就是 TOFU，中间人可以在这个窗口里完成一次完美伪装。

## Corrections

| 旧页断言 | 现基线（v2026.12.20） |
| :--- | :--- |
| 「operator scope 是 8 个闭集（admin / read / write / approvals / questions / pairing / talk / talk.secrets）」 | **13 个**，且都带 `operator.` 前缀，新增 `cron`、`sessions.read`、`sessions.write`、`session-share.read`、`session-share.steer` |
| 「未分类 default-deny」 | **不成立**：未分类方法回落 `CLI_DEFAULT_OPERATOR_SCOPES`（含 admin 的七件套）。新增方法必须显式登记 scope |
| 「write 蕴含 read/talk」 | 未找到该蕴含式；实际是「方法 → 最小权限 scope 集」的逐方法解析（`method-scopes.ts`），另有 dynamic method 分支 |
| 配对码「8 位大写、去掉 0O1I」 | 正确，字母表实为 `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`；TTL 1h、每 account 上限 3 已核实 |
| 审计常量（v1 / 3 类 / 4096 / 30 天 / 10 万行 / metadata_only） | 全部核实一致 |
| 「execution identity 12 ingress / 5 runtime / 10 assurance」 | 三个维度与三档强度成立；本轮未逐条重数 ingress 与 assurance 的枚举项数，正文因此只列举代表值 |

## 读这一册要记住的三件事

1. **三条不等式是公共纪律，不是某个模块的细节**：匹配标识 ≠ live authority、等待不授予权限、已持久化的 verdict 也不能直接执行。所以「先校验」之外必须「执行前再校验一次」。
2. **第 9 道（execution identity）刻意不阻断执行**。审计失败不该让业务停摆，代价是必须接受「存在没有审计记录的 run」，靠巡检发现。
3. **未分类方法不是 default-deny**。它回落到含 `admin` 的 `CLI_DEFAULT_OPERATOR_SCOPES` 七件套——新增 Gateway 方法必须显式登记 scope，否则默认继承大权限。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md) / [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md)
- [Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md) / [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md)
- [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md) / [Lifecycle](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Lifecycle.md)
- [MCP](/docs/CS/AI/LLM/Protocol/MCP.md)

## References

- [OpenClaw Gateway Client V3 Device Auth Reference](https://github.com/KangCaijun/openclaw-gateway-client)
- [OpenClaw Assistant Device Identity and Pairing（DeepWiki）](https://deepwiki.com/yuga-hashimoto/openclaw-assistant/3.3-device-identity-and-pairing)
- [RFC 8032: EdDSA（Ed25519 签名的规范定义）](https://www.rfc-editor.org/rfc/rfc8032)
- [NIST FIPS 186-5: ECDSA / P-256（Secure Enclave 那条路径的规范）](https://csrc.nist.gov/pubs/fips/186-5/final)
- [OWASP ASVS v4：Authentication 与 Access Control 章节（scope 闭集与最小权限的对照）](https://owasp.org/www-project-application-security-verification-standard/)
- [SQLite CHECK 约束（审批状态机写进 DDL 的机制）](https://sqlite.org/lang_createtable.html)
- [SLSA / npm provenance（插件供应链检查所对应的上游规范）](https://slsa.dev/spec/v1.0/provenance)
