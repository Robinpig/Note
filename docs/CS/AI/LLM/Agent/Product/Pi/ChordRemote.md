> 版本基线：v1.10.0（commit `23b38e60`，2026-12-11 发布）。事实以 `packages/chord/src/{remote,sync,link,jobs,telemetry-ingest}` 与 `docs/design.md` §3、§15、§20、§22 为准。

## Introduction

前两册讲「对象活在某个 host 里」「对象的数据落在某个 store 里」。这一册讲**跨出去**：对象怎么被另一个进程的代码调到，调用怎么穿过 link 与 wire，跨调用还要继续跑的工作放在哪。

Chord 的答案很克制：**跨进程只有一种原语——引用；引用只有一条通道——link；跨调用存活的东西只有一类——job**。没有第二套 RPC、没有回调注册、没有「消息队列」概念。

## Links and Holds

一条 link 是两台 host 之间的**一条认证过的通道**，它的三个职责是固定的：

1. **盖章**：把对端的 principal 盖在这次调用上。所以权限判断永远发生在「谁在调」，而不是「哪个进程在调」。
2. **承载 hold**：hold 是「我要这个地址上的对象」的一次请求。调用方算出地址后放进 hold，link 只负责把它送到地址写明的 host。
3. **共享**：同一个远端对象上的多个引用共用一条 wire hold。第二个引用加入时不做新的提供方准入、不做中继准入、不取快照——即使旧 attempt 正在 reload 后收尾也一样。

由此得到一条排障口径：**「为什么这个远端调用走了两条通道」几乎总是因为调了两个不同地址的对象**，而不是因为 Chord 重复建连。

## Routing

路由规则短到可以背下来：

- **客户端只能到 server**，worker 只能经 server 中转，worker 之间同样经 server。拓扑永远是以 server 为根的树。
- **中继按地址路由**：中继 host 既不需要契约，也不解析 params；它只认地址里的 key。
- **错投不被捕获**：指向别的 host 的 hold 会被中继送走；一个中继即使服务同名类型，也不会把这条 hold 留在本地。
- **地址写对但 params 指向别处**（代码版本错位）会停在 `version` 上等，报 `invalid/host_address`。这是「灰度期两边对同一对象放置规则理解不一致」的唯一可见症状。

## Wire

wire 层（§22）是 hold、调用帧、事件与吊销的编码。要点三条：

- **每次调用都带 principal**，由 link 盖章，应用不能伪造。
- **吊销是显式的**：reference 结束时要走 release/revoke，不靠对端心跳超时来回收。
- **wire 不解释语义**：它不知道文档、不知道 job，只搬 `hold` / `call` / `event` / `release` 四类东西。所以协议升级对上层是无感的——但这也意味着「协议层看不到业务错误」，业务错误必须由对象自己返回。

## Jobs: Work That Outlives the Call

job 是「被拥有的工作」：它由某次调用创建，但**活过这次调用**。三条规则决定了它的行为：

1. **有主**：job 属于创建它的对象（或 principal key 下的实例），没有匿名 job。对象 retire 时它的 job 一起收尾。
2. **可等可不等**：调用方可以选择等第一个结果、也可以拿一个 job 句柄就走；这是 Chord 里唯一「异步」的正规表达方式。
3. **能跨 reload**：设计目标就是让 job 在插件代码被换掉之后继续——它是「换代码不重启」的最后一块拼图。代价是 job 体内的闭包不能指向会被换掉的模块级状态，这一条在写 job 时最容易踩。

与 [Chord Store](/docs/CS/AI/LLM/Agent/Product/Pi/ChordStore.md) 的关系：job 的状态如果要跨进程重启存活，必须写成文档（持久化、带 `checkpointWhen`）；只放在内存里的 job 在 host 关闭时丢。

## Input Into Running Work

§20 解决的是「已经在跑的工作怎么被喂输入」。典型场景是客户端能力：浏览器有摄像头、有 WebMCP 工具，但客户端**不是可寻址 host**，服务端不能反过来调它。Chord 的做法是**让客户端回答 owner 的提问**：owner 发出请求，客户端用自己的能力回答，答案回到正在跑的那次工作里。这就是设计文档里说的 Questions 服务，也是「为什么没有 client provider」的答案。

## The Rest of the Package

| 目录 | 行数 | 职责 |
| :--- | ---: | :--- |
| `src/remote` | 5,181 | 远端引用的建立、放置、准入与生命周期 |
| `src/sync` | 1,570 | 跨 link 的状态同步（哪些变化要送到对端） |
| `src/link` | 2,874 | 通道、认证、principal 盖章（与 Runtime 册共读） |
| `src/jobs` | 2,553 | job 的拥有、等待、收尾与跨 reload 存活 |
| `src/documents` | 2,577 | 文档的创建/变更/retire 不变量（与 Store 册共读） |
| `src/telemetry-ingest` + `telemetry-sqlite` | 1,221 | 遥测的摄入与落库，独立于业务对象 |

## Failure Modes Worth Knowing

- **引用泄漏 → 对象不 retire**：数 holder，不看内存。
- **错投 hold → 永远 `version` 等待**：先查两端的 `hostAddress` 规则，再查代码版本。
- **client 能力不可用**：不要试图让 server 调 client，走 Questions；这是架构约束不是 bug。
- **job 丢在半路**：查它有没有写成文档；只存内存的 job 在 host 关闭时必丢。

<div style="text-align: center;">

![](./img/pi-chord-remote.svg)

</div>

<p style="text-align: center;">图 1. 跨出去的三层：地址 → link/hold → wire，以及 job 如何活过调用与 reload。</p>

## Not Verified

- 多 worker 中继的实际吞吐未测；`src/remote` 的放置逻辑只按设计文档与类型定义核对，未做压力实验。
- `src/sync` 的冲突处理策略（对端并发写同一文档）未在源码中确认，设计文档只写了「同步哪些变化」，没写冲突时的裁决。
- 浏览器端 Questions 服务未实跑。

## Links

- [Chord](/docs/CS/AI/LLM/Agent/Product/Pi/Chord.md) — 概念册
- [Chord Runtime](/docs/CS/AI/LLM/Agent/Product/Pi/ChordRuntime.md) — 角色与地址
- [Chord Store](/docs/CS/AI/LLM/Agent/Product/Pi/ChordStore.md) — 文档与事务
- [Env](/docs/CS/AI/LLM/Agent/Product/Pi/Env.md) — 另一套跨机原语（SSH + daemon），与 Chord 的 link 不是一回事

## References

- `packages/chord/docs/design.md` §3（Hosts and links）、§15（Jobs）、§20（Input into running work）、§22（Wire）、§24（Durable integration）
- `packages/chord/src/{remote,sync,link,jobs,documents,telemetry-ingest}`
