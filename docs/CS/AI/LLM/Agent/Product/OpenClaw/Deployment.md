# Deployment

## Introduction

这一页是 OpenClaw 的**部署与托管形态**：单机怎么装、容器怎么跑、多机怎么管。入口形态（CLI / TUI / 原生 app）在 [Clients](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Clients.md)，这一页只管「Gateway 这个进程被谁托管、跑在哪」。所有形态共用同一套端口模型：18789 主端口 + 18790 MCP App sandbox 延迟端口，见 [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md)。

`src/daemon/` 326 个文件，最大的四块正好对应四件事：**systemd scope（47 KB）**、**launchd service files（41 KB）**、**launchd runtime（30 KB）**、**schtasks（Windows 计划任务，27 KB ×3）**。也就是说「守护进程」在这里不是一个抽象概念，而是**三套平台各自的安装、启动、停机、卸载**都要自己写一遍。

<div style="text-align: center;">

![](./img/openclaw-deployment.svg)

</div>

<p style="text-align: center;">图 1. Deployment 全景：左侧三种托管形态（原生 / 容器 / 守护进程）与平台矩阵，中间是 daemon 的四件事（事务性安装、自适应堆、托管停机、身份标记），右侧是 Fleet 的退场与保留表，底部是「探测不等于生效」在端口与身份上的两次体现。</p>

## Deployment Forms

按「由内到外」分三层：

- **本地原生 + 本地 Gateway**：`apps/`（Swift）作为前端连本机 Gateway，即「个人安装独占一台设备」形态。
- **容器 / 平台**：Docker Compose 里 `openclaw-gateway`（18789 + 18790）与 `openclaw-cli` 共享 gateway 网络命名空间，安全基线是 `cap_drop: NET_RAW/NET_ADMIN`、`no-new-privileges`、只读 host 路径 pin；另有 `fly.toml`（Fly.io）与 `render.yaml`（Render）。
- **共享 vs 个人**：共享 Gateway 用于团队协作（同一 session 可承载多个人类、信用与历史），个人安装独占设备。

## Daemon：四件事，三套平台

### ① 事务性安装

`launchd-install.ts` 做安装 / 卸载时先 `launchctl bootout` 再把旧文件移入 `.Trash`，**带 rollback**——而不是覆盖式写 plist。理由很实际：plist 被覆盖后如果新配置起不来，没有任何东西能还原旧服务定义；先 bootout 再移动，失败时能把旧文件搬回来。

平台三套各有自己的落点与陷阱：

| 平台 | 机制 | 关键文件 |
| :--- | :--- | :--- |
| macOS | launchd LaunchAgent（`ai.openclaw.gateway`） | `launchd-install.ts` / `launchd-plist.ts` / `launchd-runtime.ts` |
| Linux | systemd user scope | `systemd-install.ts` / `systemd-scope.ts` |
| Windows | 计划任务（schtasks） | `schtasks-layout.ts` / `schtasks-runtime.ts` / `schtasks-process.ts` |

Windows 那套的复杂度常被低估：schtasks 没有 launchd 那样的 bootout 语义，也没有 systemd 的 unit 事务，**「已经装过」这件事只能靠 XML 布局比对**——所以有单独的 `schtasks-layout.ts`（27 KB）负责生成与解析。

### ② 自适应堆

`gateway-heap.ts` 按可用内存算 `--max-old-space-size`，两个硬边界：

| 常量 | 值 |
| :--- | :--- |
| `GATEWAY_HEAP_FLOOR_MIB` | **2048** |
| `GATEWAY_HEAP_CAP_MIB` | **8192** |

内存容量有三种来源，优先级是 `constrained` → `physical` → `unknown`：cgroup 限制能读到且不超过物理内存时用它（容器场景必须如此），否则用 `os.totalmem()`，都读不到就 `null`（不给 `--max-old-space-size`，交给 V8 默认）。

floor 2048 的意义是「小内存机不能因为算出来太小而起不来」；cap 8192 的意义是「大内存机上 Gateway 不能无限吃内存」——**一个防起不来，一个防吃太多**，两个边界服务的是相反的事故。

注意同名异主：`gateway-heap.ts`（启动预算）与 [Observability](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Observability.md) 的 `diagnostic-heap-profile.ts`（运行期采样快照）不是一回事。

### ③ 托管停机

`hosted-stop.ts` 在停机前做两件校验：读 `/proc/<pid>/cgroup` 确认进程身份与 cgroup 归属，并**区分监督者**——由外部 supervisor 托管时**拒绝自停**。

为什么这一条重要：容器里 PID 1 退出即整个容器结束，如果 Gateway 在被外部 supervisor 管理时还自己 `process.exit()`，就会造成「重启循环里没人管」的假死。拒绝自停把停机权交回 supervisor，是**所有权优先于便利**的典型。

### ④ 身份标记

守护进程要能被「认出来」，否则 doctor、update、uninstall 都会误判。标记是一组常量：

| 常量 | 值 |
| :--- | :--- |
| `GATEWAY_LAUNCH_AGENT_LABEL` | `ai.openclaw.gateway` |
| `GATEWAY_SERVICE_MARKER` | `openclaw` |
| `EXTRA_MARKERS` | `["openclaw", "clawdbot"]` |
| `DURABLE_PROCESS_LAUNCHD_LABEL_PREFIX` | `ai.openclaw.durable-proc.` |

`clawdbot` 是**旧品牌遗留标记**：改名之后老装机上的服务仍在，扫描时必须一起认，否则「升级后出现两个 Gateway 抢端口」。`NODE_SERVICE_KIND = "node"` + `NODE_SERVICE_DESCRIPTION = "OpenClaw Node Host"` 则让同一套 daemon 机制也能托管 [NodeHost](/docs/CS/AI/LLM/Agent/Product/OpenClaw/NodeHost.md)——**一个 daemon 装两种服务**。

服务进程还会被注入 `OPENCLAW_GATEWAY_SERVICE_PID` 一类环境变量，配合 `GATEWAY_SERVICE_SELECTOR_ENV_KEYS` 做「这个 pid 是不是我们起的那个」的判定；`GATEWAY_NODE_PREFIX_SKEW` / `GATEWAY_NODE_VERSION_MISSING` / `GATEWAY_NODE_VERSION_INSPECT_FAILED` 三个错误码专门描述「服务用的 node 版本和当前不一致」的三种成因。

## Fleet：已退场，只剩一张保留表

旧版这一页写了一整节 `src/fleet/`：`FleetCellRecord`、`reserveFleetCell` 单写锁分配 hostPort、`state_leases` 操作租约……

**v2026.12.20 里 `src/fleet/` 目录不存在**。唯一残留是状态库 schema 兼容清单：

```
RETAINED_STATE_TABLES = ["fleet_cells"]
```

也就是说：表还留着（老库升级时不能炸），但**再没有代码往里写 cell**。多机形态现在由「容器 + 各自独立 Gateway」承担，而不是由一个 fleet 控制器统一编排。

这条修正影响不小：任何按 `src/fleet/` 找代码、或指望 `reserveFleetCell` 做端口分配的读法，在 v2026.12.20 上都会落空。

## 探测不等于生效

整页有一条反复出现的判据，值得单独拎出来：

- **端口**：容器创建时做端口探测，但代码明确标注 **TOCTOU 间隙**——runtime bind 才是权威。
- **身份**：`assertDatabasePathIdentity`（见 [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)）在读到时比对，而不是信任路径字符串。
- **服务**：`inspect-markers` 扫出来的「像是我们的服务」还要再过 cgroup / pid 校验才算。

三次都是同一句话：**观察到的东西不等于已生效的东西**。

## 相对旧页的修正

| 旧口径 | v2026.12.20 实际 |
| :--- | :--- |
| `src/fleet/` 管多机 cell（FleetCellRecord / reserveFleetCell / state_leases 租约） | **目录已不存在**；仅 `fleet_cells` 作为 `RETAINED_STATE_TABLES` 保留以兼容 schema，无写入方 |
| daemon 只讲 macOS launchd | 三套平台并列：launchd（41 KB）、systemd（47 KB scope）、schtasks（Windows，27 KB ×3） |
| 自适应堆只给 floor / cap | 另有三种容量来源优先级 constrained → physical → unknown，unknown 时不注入参数 |
| 未提旧品牌标记 | `EXTRA_MARKERS` 含 `clawdbot`，改名后老服务仍需被认出 |

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md) / [Clients](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Clients.md)
- [NodeHost](/docs/CS/AI/LLM/Agent/Product/OpenClaw/NodeHost.md) / [Lifecycle](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Lifecycle.md)
- [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md) / [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)
