## Introduction

本地 Agent 有一个隐含前提：**人和会话在同一台机器上**。循环跑在我的 shell 里，改的是我的工作区，工具用的是我的凭据，我一关终端它就死。云端托管模式把这个前提整个拿掉——**执行面搬到厂商或组织自己的基础设施上，本机只剩一个接入界面**。

判据只有两条，问完就能定性：

1. 关掉我的电脑，这次会话还能跑完吗？
2. 执行命令的那颗 CPU 是谁的？

两题的答案都指向「别人」——关掉本机还能跑完、干活的那颗 CPU 不是你的——才是托管。两题都指向「我」，是本地；第一题否、第二题是我的（云端派活、本机执行），是**远控**而不是托管——这是最常被混为一谈的一类。

反直觉的地方在于：托管模式换掉的不是模型，而是**环境、凭据、产物通道、失败语义**这四件事。模型可能一个都没变，但工程约束全变了。

本篇以 2026-12 的官方文档为基线核对，源码级证据锚定 `openai/codex` commit `6837a0f9`（2026-12-13）；与 [Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md) 的分工是——那篇只回答「信任边界挪到哪、风险类型怎么变」，这一篇回答「执行面搬走之后，一个 Agent 系统要重新长出哪些部件、这些部件怎么实现」。

## Why Cloud Execution Appeared

本地模式解不开三个约束，托管模式逐条松开：

- **人机耦合**：本地会话的生命周期 = 进程生命周期 = 人是否守着。跑几小时测试、批量改几十个文件这类长任务，与人的作息直接冲突。托管的回答是**会话生命周期与客户端解耦**：Claude Code 的云会话明说合上笔记本之后仍然继续，回来收结果。
- **环境不可复现**：「我机器上能跑」不是可复现性。托管的回答是把环境做成**声明式产物**——安装脚本 + 镜像 + 缓存点，而不是一台被手工调教过的机器。
- **并发与配额**：一台机器一个终端，串行改文件；要并行就得有 N 台机器。托管的回答是**会话成为可调度单位**：Cursor 直接说想开多少开多少，Claude Code 的自托管环境用 runner 队列承接。

代价也随之而来，而且不是小代价：**没有人在旁边按「允许」**。后文会反复回到这一条，因为云端几乎所有的设计都是它的后果——网络策略取代人工审批、PR 取代工作区、通知取代「看着它跑」。

## Three Planes: Control, Reasoning, Execution

把「云」当成一个整体来比较，永远比不清。拆成三个平面才有解释力：

| 平面 | 负责什么 | 可能的归属 |
| :--- | :--- | :--- |
| 控制面 | 会话创建、排队、状态、审批入口、账号与计费 | 厂商 / 组织 / 本机 |
| 推理面 | 模型请求发到哪，token 在哪算 | 厂商 API / 自建 endpoint / Bedrock 等托管推理 |
| 执行面 | shell、文件系统、git、网络出口 | 厂商 VM / 你的机器 / 你网内的 runner |

三种有意义的组合（第四种是纯本地，不在此列）：

| 形态 | 控制 | 推理 | 执行 | 代表 | 关键性质 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 全托管 | 厂商 | 厂商 | 厂商 VM | Claude Code 云会话、Codex 云端、Cursor 托管的云代理、Copilot cloud agent | 本机不参与；代码只经 GitHub 进出 |
| 自托管执行面 | 厂商 | 厂商（可改道） | 你的网内 | Claude Code 自托管环境、Codex 自托管沙盒、Cursor 自托管机器 | 控制面仍集中，执行面落地；厂商从不主动连你 |
| 远控 | 云端或本机 | 本机 | 本机 | Claude Code Remote Control、Codex Remote / SSH、cc-haha H5 远控 | 界面在别处，干活仍在你机器上，关掉本机即失效 |

一句判据收口：**只有执行面搬走了，才叫托管**。网页界面、手机 App、Slack 触发都不是判据——远控同样有这些入口。

## Execution Surface Survey

各家在同一张表里的位置（截至 2026-12）：

| 产品 | 执行面 | 循环与推理 | 环境定义 | 网络默认 | 产物通道 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Claude Code 云会话 | Anthropic 托管 VM，或组织自托管 runner | 厂商 | 云环境：网络级别 + 环境变量 + 设置脚本 + 缓存 + 网络机密 | allowlist（包注册表与白名单域） | 分支 + PR，可自动修 CI |
| Codex 云端 | 厂商容器（默认 `universal` 镜像） | 厂商 | 检出 → setup 脚本 → 网络策略，另有缓存维护脚本 | agent 阶段默认断网 | diff → PR 或继续追问 |
| Cursor 云代理 | 每会话一台隔离 VM，带完整桌面 | 厂商 | 克隆仓库 + 依赖 + 密钥 + 启动命令 + 网络 | 按环境配置 | PR 附带截图 / 录屏 / 日志 |
| Copilot cloud agent | 临时环境，由 GitHub Actions 驱动 | 厂商 | `.github/workflows/copilot-setup-steps.yml` | 可配置 agent 防火墙 | 直接在 PR 里迭代 |
| Claude Code 自托管环境 | 你网内的 runner 主机 | 厂商（可改道 Bedrock 等） | 同云环境，加 environment / runner 三件套 | 由组织负责 | 同云会话 |
| Codex 自托管沙盒 | 你的容器 / 机器（`codex exec-server`） | 厂商跑 harness | 你准备文件与依赖 | 只允许出站到 API | 同云端 |
| Cursor 自托管机器 | 你的 worker（单机或资源池） | 厂商 | 你维护 | 你维护 | 同云代理 |
| DSH web | 跑 `dsh` 的那台机器 | 本机 | profile patch | 本机网络 | 浏览器只读事件 + 回传 steer |
| OpenClaw / AgentScope Service | 你自己部署的 Gateway / 服务 | 本机或你选的 endpoint | 容器 / Fleet cell / 应用配置 | 你维护 | IM、API、会话记录 |

最后两行的意义是提醒：**托管不是厂商专属**。自建 Gateway、自建多租户 Agent 服务，等于你自己同时扮演控制面与执行面——这时候上表里所有「厂商替你解决的问题」都会回到你身上。

## Environment as a Versioned Artifact

三家的环境定义几乎同构：**一个装依赖的脚本 + 一个基础镜像 + 一份环境变量 + 一层缓存**。

Claude Code 的云环境是可命名、可复用的配置对象，包含网络访问级别、环境变量、设置脚本、环境缓存，以及**网络机密**（存在环境里、Claude 能调那个 API 但看不到密钥）。它是跨入口共享的：浏览器、手机、桌面端、`claude --cloud`、云端定时任务用的都是同一份环境。

Codex 的云端环境是执行流程本身：创建容器 → 检出指定分支或 commit → 跑 setup 脚本 → 应用网络策略；如果恢复的是缓存容器，还会额外跑一个**维护脚本**（用来补依赖漂移，而不是重装）。默认镜像 `universal` 预装常见语言与工具链，容器状态最多缓存 12 小时。

Copilot 走得最省事：环境就是一个 GitHub Actions workflow 文件，可以换更大的 runner、上 self-hosted runner、甚至切到 Windows 环境——**它把 CI 已有的概念直接当环境 API**。

三种写法的共同点是**把「装依赖」从 agent 的循环里拿出来**。这一步不只为了快：装依赖需要联网，agent 执行不该联网，两件事必须分层。

## Two-Phase Runtime: Setup Online, Agent Offline

这是云端托管里最值得抄走的一条机制。

Codex 写得最直白：设置脚本阶段**可以联网**，agent 阶段**默认没有互联网**，需要时才给受限或不受限的访问。Claude Code 的对应物是环境的网络访问级别（无 / allowlist / 完全），默认档就是「能装包、出不去」。

为什么必须两阶段——两个阶段的风险方向相反：

- setup 阶段的风险是**供应链**：装进来什么包、从哪个源装。对策是开放出口 + 固定镜像。
- agent 阶段的风险是**外泄与注入**：模型读到什么，就可能想送出去什么。对策是关闭出口。

混在一个阶段里，等于为了装包而永久开门。Codex 还顺手把 secrets 也按这个分界切开：secrets 只在 setup 阶段可见，进入 agent 阶段前移除（环境变量则全程有效，见下节）。

Claude Code 文档里那条 `Plan locally, execute in the cloud` 是同一思路的另一面：先用 `--permission-mode plan` 在本机把方案定下来，再 `--cloud` 派出去执行——**需要人判断的部分留在有人 的地方**，纯执行的部分才上云。

## Network Policy Is the Permission Model

本地 Agent 的权限模型是一条链：deny → ask → allow，收口在「问人」。云端没有这个收口——Claude Code 云会话只提供 Accept edits / Plan / Auto 三档，**没有 Manual**。这不是产品偷懒，是物理上没人可问。

于是真正的权限模型变成网络策略：

- 默认拒绝出口，按域名开白（Claude Code 的 Trusted 档 = 包注册表 + 白名单域）；
- 或只允许经代理出网，由代理按权限配置决定放行（Codex 支持的代理模式）；
- 「完全开放」等于放弃这一层，只剩文件系统边界。

一个容易漏的点：**出网白名单不只挡外泄，也拦下提示注入的落地**。模型读到恶意 issue 之后，还需要一条出网通道才能把数据送走；断网把「读了坏东西」和「造成后果」切成两段。这就是为什么 Codex 把「agent 阶段默认无网」当默认值而不是当选项。

反过来说，一个云端 Agent 只要开了完全网络访问、又挂着长期凭据，它的安全等级就和「本地全放行」没区别——**托管本身不提供安全性，只提供收窄的着力点**。

## Credentials: Broker, Not Distribution

托管环境里凭据的设计原则是**兑换而不是分发**：沙箱里永远不放长期凭据，只放一个能换到短期权限的入口。

- Claude Code：Git 凭据与签名密钥留在沙箱**外**的独立代理里，沙箱内只拿到 scope 受限的仓库凭据；网络机密让 Claude 调 API 而看不到密钥本体。
- Codex：secrets 加密封存，只提供给 setup 脚本，agent 阶段开始前移除。

这条差异值得单独记住：**env 与 secret 在托管模式里不是同义词**。把长期 PAT 写成普通环境变量，等于在 agent 阶段把它完整交给模型——这是「自认为做了隔离、实际没有」的典型现场。

## Outputs: The Pull Request Is the Interface

云端会话没有「我的工作区」这回事，产物必须走可审查的通道，于是三家的交付方式收敛到同一处：

- Claude Code 克隆 GitHub 仓库、推分支、开 PR，可开自动修复去响应 CI 失败与 review 评论；
- Codex 显示 diff，然后开 PR 或继续追问；
- Cursor 把截图、录屏、日志附到 PR 上，让 review 不必 checkout 分支；
- Copilot 整个迭代过程本来就发生在 PR 里。

这不是 UI 偏好，而是权限模型的副产品：**既然不能直接改你的机器，就只能交付一个你能复核的变更**。副作用是好的——托管模式天然带审计轨迹；代价是任务粒度被迫变大、任务描述必须自洽（中途没人澄清），于是「先出计划再审」成了标配补偿：Jules 的 Planning Critic、Claude Code 的 plan 模式、Cursor 的计划步骤，都是同一味药。

## How Hosted Mode Is Implemented

厂商托管的服务端不开源，所以这一节分两层证据：**执行面**有源码——OpenAI 把自托管执行器 `codex-rs/exec-server` 放进了开源仓库（以下片段取自 commit `6837a0f9`，2026-12-13）；**控制面**（排队、调度、租户）只能到接口与文档级。判断一条「云端怎么实现」的说法可不可信，也按这个分界读：凡是把控制面细节讲得比文档还细的，基本都是猜的。

### One Session, Eight Stages

一次云会话摊开，服务端要做八件事，每件都有独立的失败模式：

| 阶段 | 谁做 | 要解决什么 | 典型失败 |
| :--- | :--- | :--- | :--- |
| 受理 | 控制面 | 鉴权、配额、会话记录落库 | 配额超卖；记录与执行面不一致 |
| 排队 | 控制面 | 任务入队、执行器认领 | 执行器假死，队列永久卡住 |
| 供给 | 执行面 | 起容器 / VM、检出仓库 | 冷启动过长，用户以为没反应 |
| 预热 | 执行面 | setup 脚本联网装依赖、恢复缓存 | 缓存漂移，装出来的环境与声明不符 |
| 注入 | 控制面 → 执行面 | 环境变量、secrets、仓库凭据 | 长期凭据漏进 agent 阶段 |
| 执行 | 执行面 | 沙箱 + 出口代理 + 无人工审批 | 注入后外泄；审批档退化 |
| 外化 | 双方 | 事件日志、快照、输出序号 | 崩溃丢历史；重连错位 |
| 收束 | 执行面 | drain、空闲回收、缓存回写 | 僵尸会话、资源泄漏 |

后面几小节按这条链拆开讲，重点放在「为什么只能这么实现」而不是「某家怎么写」。

### The Execution Plane Is a Process Server

Codex 的执行器协议把执行面缩到极小：**一个 JSON-RPC 服务，只会起进程、读写文件、报退出码**。它不跑 agent 循环、不碰模型、不知道任务是什么——循环在 harness 侧（`codex-rs/cloud-client`、`cloud-tasks` 那一路），执行器只是手脚。

握手三步：`initialize` → 响应 → `initialized`。响应里带 `environmentInfo`（shell、`cwd`、`executorVersion`、`providerId`），客户端据此决定能用哪些能力：

```json
{"id":1,"method":"initialize","params":{"clientName":"example-client"}}
{"id":1,"result":{"sessionId":"...","environmentInfo":{"shell":{"name":"bash","path":"/bin/bash"},"cwd":"file:///tmp"}}}
{"method":"initialized","params":{}}
```

之后只有四个进程方法：`process/start`（argv + cwd + env + tty）、`process/read`（带 `afterSeq` 游标与 `waitMs` 长轮询）、`process/write`、`process/terminate`（`graceful` 时先给进程组 SIGTERM、等 50 ms 再 SIGKILL）；文件侧另有一组 `fs/*` RPC（读写、列目录、批量元数据、`file:` URI 寻址）。输出走 `process/output` 通知，**每个进程一条单调递增的 `seq`**。

两个设计选择值得记住：

- **进程归属连接，不归属用户**。连接一断，服务端会终止该连接上所有受管进程。所以「会话」必须由上层 harness 持有，执行器只持有进程——这解释了为什么托管产品都要自己做会话持久化，而不能指望执行器。
- **输出是带序号的字节流，不是终端屏幕**。有 `seq` + `afterSeq` 才能重连续读；这也是「手机接管同一次会话」的前提。

### Pull, Not Push

远程模式下执行器不监听公网端口：它先向注册表登记，再连到服务端下发的 rendezvous WebSocket，在连接上等命令。本地模式则相反，默认监听 `ws://IP:PORT`，由直接连入的 WebSocket 客户端驱动（可开 capability token 等鉴权）。

几条容易被忽略的契约：

- **注册凭据**可以是 `CODEX_API_KEY`、ChatGPT 登录态，或容器里注入的 Agent Identity JWT；也可经 stdin 传入以免落到 argv 与环境变量。
- **注册返回的 URL 必须可重复使用**。执行器只在握手拿到 `409 Conflict` 时刷新注册；`408 / 429 / 5xx` 用当前注册退避重试；其它 `4xx` 直接停。发一次性连接 URL 的后端必须改，否则每次断线都要重新注册。
- **一条连接承载多个逻辑会话**：harness 生成 UUIDv4 `stream_id`，执行器按 `stream_id` 解复用，每个流一个独立的 `ConnectionProcessor`。

「只出不进」不是风格，是被网络与合规逼出来的唯一形状——厂商不能主动进你的网，调度就只能边缘拉取。Claude Code 自托管 runner 的「轮询工作」与 Cursor worker 的「出站 HTTPS 长连接，Cursor 从不主动连入」是同一约束的另外两种写法。

### Reconnect Is a Sequence Problem

远程模式的线格式是一层 protobuf 中继帧，字段清单本身就是可靠性设计：

```text
version
stream_id
traceparent       // optional W3C parent on the first frame of a traced request
tracestate        // optional W3C vendor state paired with traceparent
body              // handshake | data | ack_frame | resume | reset | heartbeat
ack               // highest contiguous peer segment seq received
ack_bits          // bitset for peer segment seqs after ack
seq               // data only: segment sequence number
segment_index     // data only: 0-based index within message
segment_count     // data only: number of segments in message
payload           // handshake bytes or encrypted data record
next_seq          // resume only: next sender seq
reason            // reset only: reset reason
```

几个反直觉点：

- **ack 是「累积值 + 固定宽度 bitset」**，不是变长区间；且每帧冗余携带，因为 ack 自己不被 ack。
- **大消息切段**，`message_start_seq = seq - segment_index` 由接收方推导，不占线宽。
- **可靠性在端点，不在中继**：分段、重传、去重、乱序重组都是端点责任，rendezvous 只按 `stream_id` 路由。

客户端侧的恢复不是「重连一下」，而是一段有预算的过程：50 秒总预算、其中预留 5 秒做重放、重试间隔 100 ms。恢复时用 `process/read` 的 `afterSeq` 补缺口，并校验序号单调——补出来的输出若越过目标序号，按协议错误处理而不是猜。

```rust
#[cfg(test)]
const SESSION_RECOVERY_TIMEOUT: Duration = Duration::from_millis(500);
#[cfg(not(test))]
const SESSION_RECOVERY_TIMEOUT: Duration = Duration::from_secs(50);
#[cfg(test)]
const SESSION_REPLAY_RESERVE: Duration = Duration::from_millis(100);
#[cfg(not(test))]
const SESSION_REPLAY_RESERVE: Duration = Duration::from_secs(5);
const SESSION_RECOVERY_RETRY_INTERVAL: Duration = Duration::from_millis(100);
```

同一个问题在 [DSH 的 web 前端](/docs/CS/AI/LLM/Agent/Product/DSH/BootAndFrontends.md) 有另一种解法：`snapshot → entry → 瞬时帧` 三段流 + `follows: (l, r) => r === l + 1` 强制连续，断流由 `readPage` 补洞。Codex 把可靠性压在传输层（段序号 + ack_bits），DSH 压在应用层（durable log 的 seq 轴）。**两家都指向同一结论：没有序号就没有接管**——`--teleport` 能把云会话拉回本地终端，靠的正是「状态在服务端 + 客户端只是重放游标」。

### Liveness and Zombie Sessions

长连接必须能证明对端还活着，否则「执行器已死、任务还在排队」会静默变成「用户等了半小时」。Codex 的连接层挂了一个 60 秒的 pong 看门狗：

```rust
#[cfg(test)]
pub(crate) const WEBSOCKET_PONG_TIMEOUT: Duration = Duration::from_millis(100);
#[cfg(not(test))]
pub(crate) const WEBSOCKET_PONG_TIMEOUT: Duration = Duration::from_secs(60);
pub(crate) const WEBSOCKET_PONG_TIMEOUT_REASON: &str = "pong_timeout";
```

`ping_sent` 记下 deadline，`received_pong` 把它清空；超时未收 pong 即按 `pong_timeout` 判死。配套的回收语义在两侧：执行器侧连接断开即收割子进程（进程树的死法见 [DSH Subprocess](/docs/CS/AI/LLM/Agent/Product/DSH/Subprocess.md)），控制面侧靠租约、idle 会话保留时长与 drain 把空闲会话收走。**没有心跳的托管系统会出现两类幽灵**：队列里的死任务，和计费表里的活会话。

### Cold Start Is Bought With Snapshots

用户感知的「上云很慢」几乎全在冷启动：拉镜像、检出仓库、装依赖。各家都用同一招——**快照**：

- Codex 把容器状态缓存到 12 小时，恢复缓存时补跑维护脚本；
- Claude Code 有环境缓存，并把装依赖固定在 setup 阶段；
- 执行器还会做 shell 快照（`shell_snapshot.rs`），把 shell 的环境与函数状态一起带走，避免每条命令都重建登录 shell。

代价是快照会腐化：分支前进了、依赖发版了、镜像 digest 变了，缓存恢复出来的环境就不再等于声明。Codex 用维护脚本承担这件事，Claude Code 靠环境配置的版本化。**「可复现」在托管里不是属性，而是需要持续维护的承诺**。

### Capability Negotiation Instead of Version Pinning

自托管执行面最大的运维问题是版本漂移：控制面升级了，你网内的执行器还是旧的。解法是把能力写进握手而不是写进版本号：

```rust
pub(crate) fn validate_remote_mxc(info: &crate::EnvironmentInfo) -> std::io::Result<()> {
    if !info.capabilities.windows_mxc {
        return Err(std::io::Error::new(
            std::io::ErrorKind::Unsupported,
            "exec-server does not support the requested MXC Windows sandbox; update the executor",
        ));
    }
    Ok(())
}
```

README 里反复出现「older executors may omit」：旧执行器可能忽略 metadata、缺 `sandboxDenied` 字段、不支持批量元数据。客户端要么降级，要么明确拒绝——**托管把「升级」从「装同一个版本」变成了「跨版本协议共存」**，这是本地 Agent 完全没有的工程负担。

### What Stays Closed

全托管的服务端（Anthropic 与 OpenAI 的 harness、调度器、租户隔离）不开源，能核实的只有接口面：Claude Code 的 environment / runner / session 三件套、云环境四要素（网络级别、env、setup 脚本、缓存）、runner 的 CLI 旗标与 Prometheus 指标。所以「全托管内部怎么排队、怎么隔离租户」在本库里只到文档级；任何更细的说法都应标成推测，而不是机制。

## Concurrency and Lifetime

调度单位从「终端」变成「会话」，这一句带来三个连锁变化。

**执行侧**：Claude Code 自托管环境拆成 environment / runner / session 三件套——会话进入你环境的队列，runner 认领它、克隆仓库、在主机上 spawn 一个子 `claude` 进程；可选 orchestrator 在会话入队时拉起 runner，并暴露 Prometheus 指标与排空（drain）语义。Codex 用容器缓存换启动速度，Copilot 干脆每个任务给一个临时环境。

**观测侧**：本地崩溃是我看见的，云端失败是我要主动去查的。所以状态查询、通知、移动端接管从「加分项」变成「必需品」——Claude 手机 App 的 Code 标签、Codex 的手机端线程列表、Cursor 的 Slack 入口，本质都是同一件事：**把人从「守着」改成「回来收」**。

**计费侧**：Claude Code 云会话计入套餐用量，VM 不单独收费；自托管环境的会话按同样口径计费。也就是说搬到云上并不改变计费口径，改变的是并发能力与等待时间的形态。

## Self-Hosted Execution Surfaces

企业最常提的诉求是「代码不能出网」。这句话必须拆成两半：**执行面出不出网**，与**推理面出不出网**。多数「自托管」只解决了前者。

**Claude Code 自托管环境**：控制面（排队、账号、界面）仍在 Anthropic，runner 在你的网内认领会话并执行。默认模型推理仍走 Anthropic API——只有把 runner 配成走 Amazon Bedrock 或 Google Cloud 的 Agent Platform，推理才跟着落地；代价是 claude.ai 的 server-managed settings 与组织策略不再作用于这些会话。这是最容易答错的一题：**自托管执行面 ≠ 数据不出厂商**。另外 runner 不支持 Windows 主机，会话按组织用量计费。

**Codex 自托管沙盒**：分工反过来——OpenAI 跑 harness，你跑执行器。你在自己的环境里装 `codex exec-server`，用 environment ID + 权限受限的 API key 注册，随后建立**出站** WebSocket 接收命令、回传结果，断线自动重连。所有连接都由执行器向外发起，厂商不需要进你的网。

**Cursor 自托管机器**：循环与推理留在 Cursor 云端，工具执行下沉到你的 worker，同样是出站长连接，Cursor 从不主动向你的网络发起连接。worker 有两种形态：单台机器挂进账户（My Machines），或做成团队共用的「资源池」——一个具名的 worker 队列。它把边界说得很清楚：迁移的只是执行环境，会话记录仍可能由 Cursor 处理与存储。

三者形状一致：**控制面集中 + 执行面落地 + 只出不进**。差别只在推理面归属。代价也一致：隔离与出网策略回到你身上——Claude Code 文档明说自托管环境由组织自行负责隔离与出网控制，配错了，「自托管」只是把风险搬回内网。

## Misconceptions

| 误解 | 实际 |
| :--- | :--- |
| 云端 = 更强的模型 | 模型常常一样；变的是环境、生命周期、并发与产物通道 |
| 云端 = 更安全 | 换的是风险类型（供应链、租户隔离、配置不可见、凭据代理），不是风险总量 |
| 云端会话 = CI | CI 是确定性流水线、事件触发、pass/fail；托管 agent 是概率性、任务触发、产出 diff。Copilot 借用 Actions 只是执行面复用 |
| 自托管 = 数据不出网 | 执行面落地 ≠ 推理面落地，要看模型请求发到哪 |
| 有网页 / 手机界面就是云端 | 远控也有这些界面；判据是关掉本机是否还能跑完 |

## Choosing a Mode

| 需求 | 形态 | 主要代价 |
| :--- | :--- | :--- |
| 合上电脑还要继续跑、回来收 PR | 全托管 | 环境要重新声明，本地配置与本地 MCP 不生效 |
| 一次并行几十个任务 | 全托管 | 产出必须 review，任务描述要自洽 |
| 需要本机凭据、浏览器登录态、内网私有依赖 | 本地或远控 | 本机必须在线 |
| 需要 GPU / Mac / iOS 工具链 | 自托管执行面 | 自己维护 runner 与镜像 |
| 代码不能离开内网 | 自托管执行面 + 自建推理 | 组织自己承担隔离、出网与策略一致性 |
| 只是想在手机上盯进度 | 远控 | 本机不能休眠 |

## Not Verified

1. **各家的并发会话上限与会话最长存活时间**。文档只给「用量计入套餐」，未给统一口径。
2. **Claude Code 云会话的状态口径**。docs 页仍写 research preview，而 2026-09-24 有「结束预览、正式上线」的公告转述——两处不一致，引用时以 docs 为准。
3. **Codex「云端（旧版）」的弃用时间表**。官方只写「计划弃用」，未给日期；新版是 cloud environments 与 Agents API 的自托管执行器。
4. **Cursor 自托管 worker 的隔离强度**。文档只说执行下沉到你的机器，未说明是否 VM 级隔离。
5. **Copilot cloud agent 的防火墙默认规则明细**。只确认可禁用 / 自定义，未取到默认允许列表。
6. **Google Jules 之后的替代路径**。官方公告是 Jules 于 2026-12-31 关停（2026-11-11 起只读），经验并入 Google Antigravity；Antigravity 的托管执行面细节本轮未核。
7. **全托管服务端的调度与租户隔离实现**。Anthropic 与 OpenAI 的 harness、队列、配额逻辑闭源，本节只做到接口级；执行面能源码级核实的只有 OpenAI 开源的 `exec-server`。

## Links

- [Agent 目录](/docs/CS/AI/LLM/Agent/README.md)
- [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md)
- [Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md)
- [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md)
- [Claude Code](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/ClaudeCode.md)
- [Codex](/docs/CS/AI/LLM/Agent/Product/Codex/Codex.md)

## References

- [Use Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web)
- [配置云环境](https://code.claude.com/docs/zh-CN/cloud-environments)
- [自托管环境](https://code.claude.com/docs/zh-CN/self-hosted-environments)
- [自托管环境参考](https://code.claude.com/docs/zh-CN/self-hosted-environments-reference)
- [Codex 云端环境](https://developers.openai.com/codex/environments/cloud-environments)
- [Codex 云端（旧版）环境说明](https://developers.openai.com/codex/environments/cloud-environment)
- [Codex 远程连接](https://developers.openai.com/codex/remote-connections)
- [OpenAI Agents API：自托管沙盒](https://developers.openai.com/zh-Hans/api/docs/guides/agents-api/environments/self-hosted)
- [Cursor Cloud Agents](https://cursor.com/docs/cloud-agent)
- [Cursor 自托管云端智能体](https://cursor.com/cn/blog/self-hosted-machines)
- [自定义 Copilot cloud agent 的开发环境](https://docs.github.com/zh/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment)
- [Jules Changelog](https://jules.google/docs/changelog)
