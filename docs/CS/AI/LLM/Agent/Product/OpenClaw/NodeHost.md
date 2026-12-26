## Introduction

NodeHost 是 OpenClaw 里「**在别的机器上执行**」的那一层。它不是远程 shell，也不是容器编排——它解决的是一个更窄的问题：**Gateway 需要一台远端主机替它跑 agent 的 turn，而这台主机的网络位置、文件系统、进程生命周期都不归 Gateway 管**。

> 版本基线：v2026.12.20（commit `23b5b23`）。路径相对 `E:/Projects/openclaw-2026.12.20`。

`src/node-host/` **116 个非测试文件**（全目录 235 个 `.ts`），最大的几块分别是：远端系统命令执行（`invoke-system-run.ts` 32 KB）、运行时装配（`runtime.ts` 31 KB）、工作区管理（`node-worker-workspace.ts` 30 KB + `node-worker-prepared-workspace.ts` 17 KB）、bundle 安装（`node-worker-bundle-installer.ts` 28 KB）、进程监督（`node-worker-supervisor.ts` 27.5 KB + `node-worker-child-lifecycle.ts` 27 KB）、连接与传输（`connection.ts` 19.6 KB + `node-worker-transfer-client.ts` 25 KB）。

一句话概括它的设计取向：**Gateway 下发的是「意图 + 内容」，NodeHost 自己决定「怎么在这台机器上落地」**。所以这一层里最厚的不是 RPC，而是工作区、bundle、进程监督——都是「落地」的事。

<div style="text-align: center;">

![](./img/openclaw-node-host.svg)

</div>

<p style="text-align: center;">图 1. NodeHost 全景：左侧是连接与身份（connecting / 传输 / 凭据），中间是 launch 落地的五段（准备 → 装 bundle → 起进程 → 监工 → 收尾），右侧是四道字节与时间预算，底部是「谁拥有进程」这条所有权的判据。</p>

## Connection: Identity Comes Before Commands

`connection.ts` + `node-worker-transfer-client.ts` 是这一层唯一的入口。要点：

- **配置只有一个键**：`NODE_HOST_CONFIG_KEY = "nodeHost.config"`。老版本用的是独立文件 `LEGACY_NODE_HOST_CONFIG_FILE = "node.json"`，迁移期用后缀 `.doctor-importing` 做「正在导入」的占位，防止 doctor 与运行时同时写同一份配置。
- **凭据随连接走**，不写进 launch 记录。测试里那个故意带引号与反斜杠的凭据值（`node worker/"credential\secret?`）说明**凭据不能假定是安全字符集**——任何拼进 shell 或 URL 的地方都必须转义。
- **传输是双向流**：Gateway 下发 launch，NodeHost 回传 stdout / stderr / 退出码 / 心跳。回传通道有独立预算（见下），因为远端日志比本地更容易失控。

## Launch: The Order of Five Stages

一次远端执行被拆成五段，顺序不能换：

| 段 | 代表文件 | 做什么 | 失败后果 |
| :--- | :--- | :--- | :--- |
| ① 准备 | `node-worker-prepared-workspace.ts` | 建/复用工作区，算 manifest | 无副作用，直接失败 |
| ② 装包 | `node-worker-bundle-installer.ts` | 把 Gateway 给的 bundle 落到工作区 | 可能留半成品，需 journal 回滚 |
| ③ 起进程 | `node-worker-child-lifecycle.ts` | fork 子进程并挂 supervisor | 可能留孤儿进程 |
| ④ 监工 | `node-worker-supervisor.ts` + `-ownership.ts` | 心跳、超时、停止、强杀 | 需要 ownership 才能收尸 |
| ⑤ 收尾 | `node-worker-journal.worker.ts` + `node-worker-launch-store.kernel.ts` | 记账、清理、状态落库 | 账本与实况可能不一致 |

`node-worker-launch-schema.ts`（`ensureNodeWorkerLaunchSchema`）保证 launch 账本 schema 就位再开工——**先有账本再干活**，否则崩了无法判断「这条 launch 到哪一步」。

② 与 ③ 之间存在一个不可避免的不一致窗口：bundle 已落盘但进程还没起来。所以 ② 必须可幂等重放（同一 bundle id 再装一次不炸），否则重试就会叠出多份半成品。

## Four Budgets

远端执行最难的不是跑起来，而是**跑飞了怎么办**。这一层把预算写成了常量：

| 预算 | 常量 | 值 | 作用 |
| :--- | :--- | :--- | :--- |
| stdout 上限 | `NODE_WORKER_STDOUT_MAX_BYTES` | **64 KiB** | 正常输出保留这么多就够定位 |
| stderr 上限 | `NODE_WORKER_STDERR_MAX_BYTES` | **4 KiB** | 错误只要头部，堆栈前几行信息量最大 |
| 停止宽限 | `NODE_WORKER_STOP_GRACE_MS` | **1 s** | 先礼后兵：SIGTERM 后给 1 秒 |
| 强制等待 | `NODE_WORKER_FORCE_STOP_WAIT_MS` | **4 s** | SIGKILL 后等 4 秒确认，超了就认定不可回收 |

stdout 64 KiB / stderr 4 KiB 这个 16:1 的比例是有意的：**成功路径的日志需要更多上下文，失败路径只需要第一现场**。再加 `NODE_MCP_ERROR_MAX_CHARS = 1_024`（MCP 侧错误文案上限），整层的「输出预算」就闭环了——没有任何一条路径能把远端日志无界地灌回 Gateway。

常量本身的写法很直白，值得记的是它们**住在哪**：

```ts
// src/node-host/node-worker-output.ts
export const NODE_WORKER_STDOUT_MAX_BYTES = 64 * 1024;
export const NODE_WORKER_STDERR_MAX_BYTES = 4 * 1024;

// src/node-host/node-worker-supervisor-ownership.ts
export const NODE_WORKER_STOP_GRACE_MS = 1_000;
export const NODE_WORKER_FORCE_STOP_WAIT_MS = 4_000;

// src/node-host/mcp.ts
export const NODE_MCP_ERROR_MAX_CHARS = 1_024;
```

两个输出上限在 `node-worker-output.ts`（只有一个职责），但**两个停机预算和 ownership 判定同居一个文件**。这不是随手放的：宽限时间多长、强杀等多久，本质上是「我还认为这个进程是我的」的判定延伸——**先确认归属，才谈给多久**。

停机阶梯本身也只有一条链：`child-lifecycle` 里 `setTimeout(() => adapter.kill("SIGKILL"), NODE_WORKER_STOP_GRACE_MS)`，即 SIGTERM 之后 1 秒无条件 SIGKILL，再等 4 秒确认；4 秒内没等到退出信号，就按不可回收处理并交给恢复流程（`node-worker-supervisor-recovery.ts` 同样用这个宽限值给恢复探测设界）。

## Ownership: Who May Collect the Corpse

`node-worker-supervisor-ownership.ts` 只做一件事：判定「这个进程是不是我的」。容器化部署下靠三个 label 定位——`openclaw.node-worker.host` / `.gateway` / `.launch`（分别标识主机、网关实例、launch id）。三个 label 的**定义**在 `node-worker-container-engine.ts`（`HOST_LABEL` / `GATEWAY_LABEL` / `LAUNCH_LABEL`），ownership 模块只负责读与比对——写标签的一侧和判归属的一侧是分开的，避免「自己写自己认」的循环论证。

为什么需要这么细？因为 **Gateway 可能重启，而远端进程还活着**。重启后的 Gateway 拿到同一份 launch 记录，必须能回答：这个进程是上一代 Gateway 留下的（该收），还是另一个 Gateway 实例正在用的（不能碰）。三个 label 合起来才能区分这两种情况；只靠 pid 一定错。

## System Command Execution: Why It Is the Thickest Piece

`invoke-system-run.ts`（32 KB）+ `invoke.ts`（25 KB）+ `invoke-system-run-plan.ts` 是整层最重的部分，它们处理的是「把一条命令安全地交给系统」。

设计点是**先出 plan、再执行**：`invoke-system-run-plan.ts` 把要跑的命令规约成一份计划（工作目录、环境、参数数组、超时、可执行文件解析），再由 `invoke-system-run.ts` 执行。分开的理由是**计划可审、执行不可逆**——审计与策略判断在 plan 阶段做完，执行阶段只剩「照做」。

`mcp.ts`（20.8 KB）把 NodeHost 的能力同时暴露成 MCP tools，让外部 agent 也能通过标准协议调用远端执行——但**执行路径仍然走同一个 plan**，没有第二条。

## Relationship to Other Subsystems

| 关系 | 说明 |
| :--- | :--- |
| [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md) | 唯一的上游：launch 由 Gateway 下发，NodeHost 不主动连别人 |
| [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) | NodeHost 跑的是 agent turn，所以它消费 runtime 的 run 身份 |
| [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md) | 远端执行的审批与 scope 仍在 Gateway 侧判定，NodeHost 只执行已批准的计划 |
| [Deployment](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Deployment.md) | NodeHost 自身怎么被托管（daemon / 容器）在那一页 |
| [Lifecycle](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Lifecycle.md) | 重启后如何重认领在途 launch，靠的是这里的三 label 与账本 |

## Corrections

本轮（2026-12-25）按 v2026.12.20 回核：

| 旧口径 | 实际 |
| :--- | :--- |
| `src/node-host/` 238 个文件 | **116 个非测试文件**，全目录 235 个 `.ts` |
| 三个 label 由 `node-worker-supervisor-ownership.ts` 定义 | 定义在 `node-worker-container-engine.ts`（`HOST_LABEL` / `GATEWAY_LABEL` / `LAUNCH_LABEL`）；ownership 模块只读不比写，写与判分开 |
| 预算常量未给出处 | 补五常量的**文件归属**：`node-worker-output.ts`（两个字节上限）、`node-worker-supervisor-ownership.ts`（两个停机预算）、`mcp.ts`（1 024 字符） |
| 停机阶梯未写实现 | `child-lifecycle.ts` 用 `setTimeout(() => adapter.kill("SIGKILL"), NODE_WORKER_STOP_GRACE_MS)`：SIGTERM 后 1 秒**无条件** SIGKILL，再等 4 秒确认 |

## 读这一册要记住的三件事

1. **先账本、后干活**：launch schema 就位才开始准备，否则崩了说不清进度。
2. **预算按方向分**：stdout 64 KiB 而不是 stderr 64 KiB——成功要看上下文，失败要看第一现场。
3. **收尸要靠 ownership**：pid 不足以判断归属，必须 host / gateway / launch 三个 label 齐备；否则 Gateway 重启后会杀掉别人的进程。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md) / [Deployment](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Deployment.md)
- [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) / [Lifecycle](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Lifecycle.md)
- [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md) / [Integrations](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Integrations.md)

## Source Map

| 文件 | 内容 |
| :--- | :--- |
| `src/node-host/node-worker-output.ts` | `NODE_WORKER_STDOUT_MAX_BYTES = 64 * 1024`、`NODE_WORKER_STDERR_MAX_BYTES = 4 * 1024` |
| `src/node-host/node-worker-supervisor-ownership.ts` | `NODE_WORKER_STOP_GRACE_MS = 1_000`、`NODE_WORKER_FORCE_STOP_WAIT_MS = 4_000` 与归属比对 |
| `src/node-host/node-worker-container-engine.ts` | `HOST_LABEL` / `GATEWAY_LABEL` / `LAUNCH_LABEL` 三标签定义 |
| `src/node-host/node-worker-child-lifecycle.ts` | SIGKILL 定时器与停机阶梯 |
| `src/node-host/node-worker-supervisor-recovery.ts` | 用同一宽限值为恢复探测设界 |
| `src/node-host/mcp.ts` | `NODE_MCP_ERROR_MAX_CHARS = 1_024`，以及把 NodeHost 能力暴露为 MCP tools 的入口 |
| `src/node-host/invoke-system-run.ts`（32 KB）/ `invoke-system-run-plan.ts` | 先出 plan、再执行的系统命令路径 |
| `src/node-host/node-worker-bundle-installer.ts`（28 KB）/ `node-worker-workspace.ts`（30 KB） | ② 装包与 ① 准备的幂等边界 |
| `src/node-host/connection.ts`（19.6 KB）/ `node-worker-transfer-client.ts`（25 KB） | 连接、凭据与回传通道 |

## References

- [Node.js `child_process`（stdio 管道、`detached` 与信号语义）](https://nodejs.org/api/child_process.html)
- [Windows Job Objects（进程树归属与整树终止）](https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects)
- [prctl(2)：`PR_SET_CHILD_SUBREAPER`（Linux 侧的孤儿回收锚）](https://man7.org/linux/man-pages/man2/prctl.2.html)
- [OpenClaw 官方文档：Node Host](https://github.com/openclaw/openclaw/tree/v2026.12.20/docs/nodes)
