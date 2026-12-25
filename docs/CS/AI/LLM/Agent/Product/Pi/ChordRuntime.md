> 版本基线：v1.10.0（commit `23b38e60`，2026-12-11 发布）。事实以该 tag 的 `packages/chord` 源码与其 `docs/design.md` 为准；设计文档里的决策带日期与提出人，本文只在能对上代码时引用。

## Introduction

[Chord](/docs/CS/AI/LLM/Agent/Product/Pi/Chord.md) 那一册讲的是「对象、契约、facet、delta、derive」这套概念。这一册讲**对象活在哪里、谁有权调它、改代码时它怎么不死**——即 `host`（20,841 行）与 `node`（18,067 行）两块，加上 `link`、`state`、`registries`、`surfaces`。这两块加起来占 chord 源码的三分之一，是「对象跨进程常驻」这句话的实现部分。

一句话先立住：**Chord 里没有「进程」这个编程概念，只有角色**。同一条代码可以跑在客户端、服务端或 worker 里，差别只在它被声明成哪种 host、有没有地址、principal 从哪来。

## Three Roles, One Shape

`docs/design.md` §3 把 Node 应用的形状固定成三层：

```text
client client client      browsers, TUIs: not addressable
   └──────┼──────┘
        server            exactly one, addressable
   ┌──────┼──────┐
worker worker worker      addressable by a typed address, started on demand
```

| 角色 | 有地址 | principal 来自 | 生命周期 |
| :--- | :--- | :--- | :--- |
| client | 否 | 其 link 的认证结果 | 自己连上来 |
| server | 是，且只有一个 | 自己的声明 | 常驻 |
| worker | 是，可以很多 | 父 host 盖章 | 应用按需启动 |

三条推论比表格更重要：

- **client 只能服务 `local` 契约**。没有 principal 或没有地址的 host 拒绝服务 `remote` 类型，而且是**声明错误**：首次加载时这个插件被排除并上报，reload 时让它留在旧代码上——不会带着错配置继续跑。
- **client 到 worker 必须绕服务端**。worker 之间也一样，都经 server 中继。所以「直连」在 Chord 里不存在，拓扑永远是一棵以 server 为根的树。
- **哪些不是 host**：codemode 沙箱（worker 里的一个 worker thread）、远端环境 daemon（自己的协议，被某个对象拥有）、TUI 沙箱背后的 launcher（只转发帧）。把它们当 host 是常见的读错。

## Addresses Are Computed, Not Written

host 种类与地址都是值：

```ts
export const Server = hostKind("server");
export const Session = hostKind("session", { id: str() });      // params 和契约一样

export const Notes = remote("notes", {
  version: 1,
  params: { session: str() },
  hostAddress: ({ session }) => Session({ id: session }),
  state: { … }, methods: { … },
});
```

- `hostKind(name, params?)` 声明一种可寻址 host；`Session({ id: "S1" })` 的结果是**地址** `{ kind, params, key }`，key 按身份键拼（`session|S1`），两个地址相等即 key 相等。**应用代码里不出现 host 名字符串**。
- `hostAddress` 是 params 的**有类型函数**，返回服务这个对象的 host 地址；每个 `remote` 契约都必填，`local` 契约没有。它不进契约指纹——改了规则不会让旧数据失效，而是变成一次**拒服务**。
- **谁算地址**：调用方算出来，放进 `hold` 发出去；中继 host 只按地址路由，既不需要契约也不解析 params。提供方会**再算一遍**：地址指向本机但 params 指向别处（代码版本错位）的 hold 会停在 `version` 上等，报 `invalid/host_address`；指向别的 host 的 hold 被中继，绝不在本地被服务——「中继不会捕获同名的错投 hold」是明确写下的约束。

## Every Reference Is a Request

对象永远不会被传出去，拿到的是**引用**。而引用不是句柄，是**一次请求**：

- 每个引用有一个持有者（一次 attempt、一次调用、外部代码、link 的对端），且**只在持有者结束时结束**（release、调用收敛、getter 放弃、对端 link 关闭、吊销、host 关闭）——不会因为提供方缺失、离开或不合适而自己消失。
- 同一个远端对象上的多个引用**共享一条 wire hold**：第二个引用加入时不做新的提供方准入、不做中继准入、不取新快照，即使旧 attempt 正在 reload 后收尾也是如此。消费方仍然要自己完成放置与准入（params、`hostAddress`、路由的 `authorize`）。

这条设计直接影响可观测性：**引用泄漏的形态不是内存涨，是对象被钉住不释放**。排查「某对象迟迟不 retire」时先数 holder，而不是先看 GC。

## Principals and Presence

每个调用都带 principal：link 盖上它、应用声明它、对象按 principal key 分实例。三条边界值得记住：

- client 的**本地调用没有 principal**；client 在 server 上调用的东西，用该 client 已认证的 principal 盖章。所以同一份 UI 代码在客户端与在服务端跑，权限含义不同。
- worker 的 principal 由**父 host 盖章**——worker 不自己声明身份。
- presence（§19）是「谁在线」的显式机制，不是靠 try/catch 探测连接。想要「客户端断开就停」，正确做法是监听 presence，而不是轮询调用。

## Reload Is a Rollout, Not a Restart

reload 是 Chord 的存在理由：**换掉插件的代码，host 继续跑**。§21 的规则可以压成三句：

1. **逐 host 推进**：一次 reload 不是一个全局开关，而是按 host 分发；每个 host 在自己的边界上换代码。
2. **能活的都活**：连接、文档、正在跑的工作尽量不动；不能活的（旧代码的闭包、旧版本的契约实现）随旧 attempt 收尾自然退场。
3. **声明错误不炸场**：加载期发现的问题让该插件留在旧代码上并上报，而不是把整个应用带下去。

这条与 [Packages](/docs/CS/AI/LLM/Agent/Product/Pi/Packages.md) 的「装包失败不拦启动」是同一个设计口味：**错误本地化**，别让一个坏插件变成一个坏进程。

## Where This Lives in the Source

| 目录 | 行数 | 职责 |
| :--- | ---: | :--- |
| `src/host` | 20,841 | host 生命周期、激活/准入、reload 分发、presence |
| `src/node` | 18,067 | Node 侧的三种角色实现（server / worker / client 连接） |
| `src/link` | 2,874 | link 与 hold 的传输、认证、principal 盖章 |
| `src/state` | 1,635 | 对象状态与实例键（按 principal key 分实例） |
| `src/registries` | 914 | facet 向注册表的贡献与查找 |
| `src/surfaces` + `src/tui` + `src/web` | 3,350 | 同一对象的三种界面挂载 |

<div style="text-align: center;">

![](./img/pi-chord-runtime.svg)

</div>

<p style="text-align: center;">图 1. 角色、地址与 hold 的流向：调用方算地址、中继只路由、提供方再校验一遍。</p>

## Not Verified

- 三端（browser / TUI / Node worker）未在实际部署里跑过，角色差异来自 design.md §3 与 `src/node` 的类型定义。
- reload 逐 host 的**失败回退粒度**（单插件 vs 单 host）未实测，只确认「声明错误留旧代码」这一条有代码路径。
- presence 的断线判定时延未测，`src/host` 里是事件驱动，但没有找到显式的超时参数。

## Links

- [Chord](/docs/CS/AI/LLM/Agent/Product/Pi/Chord.md) — 概念册：契约、facet、delta、derive
- [Chord Store](/docs/CS/AI/LLM/Agent/Product/Pi/ChordStore.md) — 文档与事务怎么落盘
- [Chord Remote](/docs/CS/AI/LLM/Agent/Product/Pi/ChordRemote.md) — link、wire、jobs 与跨进程同步
- [Durable](/docs/CS/AI/LLM/Agent/Product/Pi/Durable.md) — Harness 与 storage 抽象

## References

- `packages/chord/docs/design.md` §3（Hosts and links）、§4（Principals）、§7（References）、§19（Presence）、§21（Reload and rollout）
- `packages/chord/src/{host,node,link,state,registries,surfaces}`
