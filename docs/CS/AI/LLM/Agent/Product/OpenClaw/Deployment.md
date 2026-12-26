## Introduction

这一页是 OpenClaw 的**部署与托管形态**：单机怎么装、容器怎么跑、多机怎么管。入口形态（CLI / TUI / 原生 app）在 [Clients](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Clients.md)，这一页只管「Gateway 这个进程被谁托管、跑在哪」。所有形态共用同一套端口模型：18789 主端口 + 18790 MCP App sandbox 延迟端口，见 [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md)。

> 版本基线：v2026.12.20（commit `23b5b23`）。路径相对 `E:/Projects/openclaw-2026.12.20`。

`src/daemon/` 154 个非测试文件（全目录 316 个 `.ts`），最大的几块正好对应四件事：**systemd scope（47 KB）**、**launchd service files（41 KB）**、**launchd runtime（30 KB）**、**schtasks（Windows 计划任务，27 KB ×3）**。也就是说「守护进程」在这里不是一个抽象概念，而是**三套平台各自的安装、启动、停机、卸载**都要自己写一遍。

<div style="text-align: center;">

![](./img/openclaw-deployment.svg)

</div>

<p style="text-align: center;">图 1. Deployment 全景：左侧三种托管形态（原生 / 容器 / 守护进程）与平台矩阵，中间是 daemon 的四件事（事务性安装、自适应堆、托管停机、身份标记），右侧是 Fleet 的退场与保留表，底部是「探测不等于生效」在端口与身份上的两次体现。</p>

## Deployment Forms

按「由内到外」分三层：

- **本地原生 + 本地 Gateway**：`apps/`（Swift）作为前端连本机 Gateway，即「个人安装独占一台设备」形态。
- **容器 / 平台**：Docker Compose 里 `openclaw-gateway`（18789 + 18790）与 `openclaw-cli` 共享 gateway 网络命名空间，安全基线是 `cap_drop: NET_RAW/NET_ADMIN`、`no-new-privileges`、只读 host 路径 pin；另有 `fly.toml`（Fly.io）与 `render.yaml`（Render）。
- **共享 vs 个人**：共享 Gateway 用于团队协作（同一 session 可承载多个人类、信用与历史），个人安装独占设备。

## Daemon: Four Jobs, Three Platforms

### 1. Transactional Install

`launchd-install.ts` 做安装 / 卸载时先 `launchctl bootout` 再把旧文件移入 `.Trash`，**带 rollback**——而不是覆盖式写 plist。理由很实际：plist 被覆盖后如果新配置起不来，没有任何东西能还原旧服务定义；先 bootout 再移动，失败时能把旧文件搬回来。

平台三套各有自己的落点与陷阱：

| 平台 | 机制 | 关键文件 |
| :--- | :--- | :--- |
| macOS | launchd LaunchAgent（`ai.openclaw.gateway`） | `launchd-install.ts` / `launchd-plist.ts` / `launchd-runtime.ts` |
| Linux | systemd user scope | `systemd-install.ts` / `systemd-scope.ts` |
| Windows | 计划任务（schtasks） | `schtasks-layout.ts` / `schtasks-runtime.ts` / `schtasks-process.ts` |

Windows 那套的复杂度常被低估：schtasks 没有 launchd 那样的 bootout 语义，也没有 systemd 的 unit 事务，**「已经装过」这件事只能靠 XML 布局比对**——所以有单独的 `schtasks-layout.ts`（27 KB）负责生成与解析。

### 2. Adaptive Heap

`gateway-heap.ts` 按可用内存算 `--max-old-space-size`，两个常量常被误读成上下界：

| 常量 | 值 | 实际作用 |
| :--- | :--- | :--- |
| `GATEWAY_HEAP_FLOOR_MIB` | **2048** | 真下界：`max(2048, 一半可用内存)` |
| `GATEWAY_HEAP_CAP_MIB` | **8192** | **不是硬上限**，见下 |

内存容量有三种来源，优先级是 `constrained` → `physical` → `unknown`：

```ts
const constrainedMemoryBytes = readProcessMemoryLimitBytes();
const physicalMemoryBytes = os.totalmem();
const validPhysical = Number.isSafeInteger(physicalMemoryBytes) && physicalMemoryBytes > 0;
if (
  Number.isSafeInteger(constrainedMemoryBytes) &&
  constrainedMemoryBytes > 0 &&
  (!validPhysical || constrainedMemoryBytes <= physicalMemoryBytes)
) {
  return { bytes: constrainedMemoryBytes, source: "constrained" };
}
return {
  bytes: validPhysical ? physicalMemoryBytes : null,
  source: validPhysical ? "physical" : "unknown",
};
```

cgroup 限制能读到、且不超过物理内存时用它（容器场景必须如此）；否则用 `os.totalmem()`；两者都读不到（或读到的值小于 2 MiB）就 `null`——此时**根本不注入** `--max-old-space-size`，交给 V8 默认。

真正的取值是三路上限取最小：

```ts
const availableMemoryMiB = Math.floor(memory.bytes / MEBIBYTE_BYTES);
const halfMemoryMiB = Math.floor(availableMemoryMiB / 2);
const capMiB = Math.max(GATEWAY_HEAP_CAP_MIB, Math.floor(availableMemoryMiB / 4));
const headroomCapMiB = Math.floor(availableMemoryMiB * 0.75);
maxOldSpaceSizeMiB = Math.min(
  capMiB,
  Math.max(GATEWAY_HEAP_FLOOR_MIB, halfMemoryMiB),
  headroomCapMiB,
);
```

**这里要纠正旧页的一句话。** 旧页写「cap 8192 的意义是大内存机上 Gateway 不能无限吃内存」，把它当成 8 GB 硬顶。实际 `capMiB = Math.max(8192, mem/4)`——**cap 是一个下限为 8 GB 的「四分之一内存」规则**：32 GB 机器 cap 仍是 8 GB，128 GB 机器 cap 是 32 GB。真正防「吃太多」的是另两路：`halfMemory`（不超过一半）与 `headroomCap = 0.75 × mem`。所以 8192 守的是**小机器**——它让 32 GB 机器也只拿 8 GB，属于「保守起步」而非「封顶」。

### 2′. User Arguments Always Win

堆参数有三处来源，优先级从高到低是**服务定义里的 execArgv → `NODE_OPTIONS` → 环境覆盖声明 → 计算值**：

```ts
export function resolveGatewayHeapExecArgv(
  existingCommand?: GatewayServiceCommandConfig | null,
): string[] {
  const managed = resolveManagedGatewayServiceCommand(existingCommand);
  const existing = readServiceHeapExecArgv(managed?.programArguments ?? []);
  if (
    existing.length ||
    resolveGatewayHeapNodeOptions(managed?.environment?.NODE_OPTIONS) ||
    hasGatewayServiceEnvironmentOverride(existingCommand, ["NODE_OPTIONS"])
  ) {
    return existing;
  }
  const limit = resolveGatewayHeapLimit().maxOldSpaceSizeMiB;
  return limit === null ? [] : [`--max-old-space-size=${limit}`];
}
```

一旦在服务定义或 `NODE_OPTIONS` 里写了堆参数，**计算逻辑整体让位**；`hasGatewayServiceEnvironmentOverride` 那条尤其微妙——只要有人显式声明管 `NODE_OPTIONS`，即使当前值是空的，也不再自动注入。

用户写的参数会先被 `parseHeapControls()` 归一：它用一条正则同时认 `--max-old-space-size`、`--max-old-space-size-percentage`、`--max-heap-size`（连字符与下划线两种写法都吃）、`=` 与空格两种分隔，遇到 `--` 终止符就停（**不碰入口脚本之后的 argv**），校验通过才收进 Map——**同名去重、非法丢弃**，最后统一重写成 `flag=value`。所以服务里留下的永远是一条规范化后的形式，重启比对不会因为写法差异误判成「配置变了」。

另有一处不对称值得记：`resolveGatewayHeapNodeOptions()` 在 bun runtime 兜底时会 `Math.min(GATEWAY_HEAP_CAP_MIB, limit)` 再夹一次，而 node 服务路径直接用 `limit`。也就是说 **bun 下多一道 8 GB 夹取，node 下没有**——两种 runtime 的兜底口径并不完全一致。

注意同名异主：`gateway-heap.ts`（启动预算）与 [Observability](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Observability.md) 的 `diagnostic-heap-profile.ts`（运行期采样快照）不是一回事。

### 3. Managed Shutdown

`hosted-stop.ts` 在停机前做两件校验：读 `/proc/<pid>/cgroup` 确认进程身份与 cgroup 归属，并**区分监督者**——由外部 supervisor 托管时**拒绝自停**。

为什么这一条重要：容器里 PID 1 退出即整个容器结束，如果 Gateway 在被外部 supervisor 管理时还自己 `process.exit()`，就会造成「重启循环里没人管」的假死。拒绝自停把停机权交回 supervisor，是**所有权优先于便利**的典型。

### 4. Identity Marker

守护进程要能被「认出来」，否则 doctor、update、uninstall 都会误判。标记是一组常量：

| 常量 | 值 |
| :--- | :--- |
| `GATEWAY_LAUNCH_AGENT_LABEL` | `ai.openclaw.gateway` |
| `GATEWAY_SERVICE_MARKER` | `openclaw` |
| `EXTRA_MARKERS` | `["openclaw", "clawdbot"]` |
| `DURABLE_PROCESS_LAUNCHD_LABEL_PREFIX` | `ai.openclaw.durable-proc.` |

`clawdbot` 是**旧品牌遗留标记**：改名之后老装机上的服务仍在，扫描时必须一起认，否则「升级后出现两个 Gateway 抢端口」。`NODE_SERVICE_KIND = "node"` + `NODE_SERVICE_DESCRIPTION = "OpenClaw Node Host"` 则让同一套 daemon 机制也能托管 [NodeHost](/docs/CS/AI/LLM/Agent/Product/OpenClaw/NodeHost.md)——**一个 daemon 装两种服务**。

服务进程还会被注入 `OPENCLAW_GATEWAY_SERVICE_PID` 一类环境变量，配合 `GATEWAY_SERVICE_SELECTOR_ENV_KEYS` 做「这个 pid 是不是我们起的那个」的判定；`GATEWAY_NODE_PREFIX_SKEW` / `GATEWAY_NODE_VERSION_MISSING` / `GATEWAY_NODE_VERSION_INSPECT_FAILED` 三个错误码专门描述「服务用的 node 版本和当前不一致」的三种成因。

## Fleet: Retired, Only a Reserved Table Left

旧版这一页写了一整节 `src/fleet/`：`FleetCellRecord`、`reserveFleetCell` 单写锁分配 hostPort、`state_leases` 操作租约……

**v2026.12.20 里 `src/fleet/` 目录不存在**。唯一残留是状态库 schema 兼容清单：

```
RETAINED_STATE_TABLES = ["fleet_cells"]
```

也就是说：表还留着（老库升级时不能炸），但**再没有代码往里写 cell**。多机形态现在由「容器 + 各自独立 Gateway」承担，而不是由一个 fleet 控制器统一编排。

这条修正影响不小：任何按 `src/fleet/` 找代码、或指望 `reserveFleetCell` 做端口分配的读法，在 v2026.12.20 上都会落空。

## Probing Is Not Applying

整页有一条反复出现的判据，值得单独拎出来：

- **端口**：容器创建时做端口探测，但代码明确标注 **TOCTOU 间隙**——runtime bind 才是权威。
- **身份**：`assertDatabasePathIdentity`（见 [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)）在读到时比对，而不是信任路径字符串。
- **服务**：`inspect-markers` 扫出来的「像是我们的服务」还要再过 cgroup / pid 校验才算。

三次都是同一句话：**观察到的东西不等于已生效的东西**。

## Corrections

| 旧口径 | v2026.12.20 实际 |
| :--- | :--- |
| `src/fleet/` 管多机 cell（FleetCellRecord / reserveFleetCell / state_leases 租约） | **目录已不存在**；仅 `fleet_cells` 作为 `RETAINED_STATE_TABLES` 保留以兼容 schema，无写入方 |
| daemon 只讲 macOS launchd | 三套平台并列：launchd（41 KB）、systemd（47 KB scope）、schtasks（Windows，27 KB ×3） |
| 自适应堆只给 floor / cap | 另有三种容量来源优先级 constrained → physical → unknown，unknown 时不注入参数 |
| 未提旧品牌标记 | `EXTRA_MARKERS` 含 `clawdbot`，改名后老服务仍需被认出 |
| `GATEWAY_HEAP_CAP_MIB = 8192` 是「大内存机上的硬上限」 | **不是硬上限**：`capMiB = max(8192, mem/4)`，它守的是小机器；防吃太多靠 `max(2048, mem/2)` 与 `0.75 × mem` 两路 |
| 堆参数只讲「自动算」 | 三处来源有优先级：服务 execArgv → `NODE_OPTIONS` → 环境覆盖声明 → 计算值；`parseHeapControls()` 归一去重后才落盘 |
| `src/daemon/` 326 个文件 | **154 个非测试文件**（全目录 316 个 `.ts`） |

## 读这一册要记住的三件事

1. **daemon 不是抽象，是三套平台各写一遍。** launchd（41 KB service files + 30 KB runtime）、systemd（47 KB scope）、schtasks（27 KB ×3）；Windows 没有 bootout 语义，「装过没」只能靠 XML 布局比对。
2. **堆参数用户优先，8192 不是天花板。** 显式写了 `--max-old-space-size` 或 `NODE_OPTIONS`，计算整体让位；没写时才取 `min(max(8192, mem/4), max(2048, mem/2), 0.75×mem)`。
3. **托管权优先于便利。** `hosted-stop.ts` 在外部 supervisor 托管时拒绝自停，看不到 cgroup 归属就不动手——宁可让 supervisor 停，也不让进程自己猜。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md) / [Clients](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Clients.md)
- [NodeHost](/docs/CS/AI/LLM/Agent/Product/OpenClaw/NodeHost.md) / [Lifecycle](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Lifecycle.md)
- [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md) / [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)

## Source Map

| 文件 | 内容 |
| :--- | :--- |
| `src/daemon/gateway-heap.ts`（5.9 KB） | `readMemoryCapacity()`、三路上限取最小、`parseHeapControls()` 归一去重、`resolveGatewayHeapNodeOptions` / `resolveGatewayHeapExecArgv` 两条兜底路径 |
| `src/daemon/systemd-scope.ts`（47 KB）/ `systemd-install.ts`（29 KB）/ `systemd-definition-mutation.ts`（25 KB） | Linux user scope 的安装与就地改写 |
| `src/daemon/launchd-service-files.ts`（41 KB）/ `launchd-runtime.ts`（30 KB）/ `launchd-plist.ts`（17 KB）/ `launchd-install.ts`（15 KB） | bootout → `.Trash` → 带 rollback 的安装 |
| `src/daemon/schtasks-layout.ts` / `schtasks-runtime.ts` / `schtasks-process.ts`（各 27 KB） | Windows 计划任务的 XML 布局生成与解析 |
| `src/daemon/hosted-stop.ts`（8.3 KB） | 读 `/proc/<pid>/cgroup` 确认归属，外部 supervisor 托管时拒绝自停 |
| `src/daemon/inspect-markers.ts`（12 KB） | 服务识别标记扫描 |
| `src/daemon/node-service.ts`（3.3 KB） | `NODE_SERVICE_KIND` / `NODE_SERVICE_DESCRIPTION`，同一套 daemon 托管 Node Host |
| `src/state/openclaw-state-schema.sql` | `RETAINED_STATE_TABLES = ["fleet_cells"]` 的 schema 侧依据 |

## References

- [systemd.exec(5)（`ExecStart`、`Environment`、资源控制的完整字段）](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)
- [systemd.service(5)（`Restart=` 与退出码语义）](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
- [systemd-run(1)（transient unit 与 user scope 的建立方式）](https://www.freedesktop.org/software/systemd/man/latest/systemd-run.html)
- [launchd.plist(5)（`KeepAlive`、`RunAtLoad`、`StandardOutPath`）](https://www.manpagez.com/man/5/launchd.plist/)
- [schtasks create（Windows 计划任务的 XML 与触发器）](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks-create)
- [Node.js CLI：堆上限与 `--max-semi-space-size`](https://nodejs.org/api/cli.html)
