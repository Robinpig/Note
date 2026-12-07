## Introduction

> [!NOTE]
>
> 版本基线：**v0.2.2-rc.3**（tag `dsh-v0.2.2-rc.3`，commit `38a6a5c`，2026-11-13 发布）。本页源码片段逐字取自该 tag，结论只对该版本成立。

DSH 把"能不能做"拆成两个正交旋钮：**审批策略**（`approval/policy`，问不问人）与**沙箱模式**（`sandbox/mode`，进程能碰什么文件）。`dsh-permission-presets` 把它们捆成具名预设，但底层始终是两个独立事件。

理解这一页只需回答三个问题：**审批怎么判定**（allowed-once 与 fail-closed）、**沙箱靠什么隔离**（策略围栏还是内核边界）、**预设如何组合**（preset 层不拥有策略）。一句话主张：**结果类型里没有"永久授权"，策略围栏也不是安全边界——能确定拒绝的门必须在事件分发之外。**

## Mechanism at a Glance

![权限双旋钮 · 审批与沙箱](img/permission-knobs.svg)

预设展开成两个旋钮：审批线决定要不要问人，沙箱线决定文件效果。两条线独立发事件，下面依次拆开。

## Approval: allowed-once and Fail-Closed

先回答审批侧：问不问人、什么结果才算放行。

`ctx.approval` 是闭合的审批 seam。结果类型把 fail-closed 写进类型系统（`packages/interaction/user-approval/src/index.ts`）：

```ts
const OUTCOMES: readonly ApprovalOutcome[] = ['allowed-once', 'rejected', 'cancelled', 'unavailable']
```

`decide()` 把 `never` 策略、异常应答者、词表外的返回值全部归一化成拒绝，绝不沉默放行：

```ts
  private async decide(req: ApprovalRequest, session: Session): Promise<ApprovalOutcome> {
    const signal = req.signal
    if (signal?.aborted) return 'cancelled'
    // The 'never' policy is decided HERE, before any dispatch: a listener
    // registered with `prepend: true` after this service mounts would sit
    // ahead of any gate LISTENER, so a listener-shaped gate cannot keep the
    // documented promise that 'never' rejects deterministically ...
    if (this.effectivePolicy(session) === 'never') return 'rejected'
    const answer: Promise<ApprovalOutcome> = Promise.resolve().then(
      () => this.ctx.waterfall(
        scopeTarget(req.agent, req.agent), 'approval/request', req,
        () => Promise.resolve<ApprovalOutcome>('unavailable'),
      ),
    ).then(
      outcome => OUTCOMES.includes(outcome) ? outcome : 'unavailable',
      () => 'unavailable',
    )
```

每个请求有品牌化 `ApprovalRequestId`，`approval/asked` 与 `approval/decided` 成对写入 session 审计日志。 consume 侧（tools 管线）只把 `allowed-once` 映射成 allow，其余拒绝（见 [Tools 的审批接线](/docs/CS/AI/LLM/Agent/Product/DSH/Tools.md)）。

## Two Forms of the Sandbox

接着回答沙箱侧：策略围栏与内核边界分别防什么。

| 形态 | 提供方 | 隔离性质 | 防什么 |
| --- | --- | --- | --- |
| **文件系统策略围栏**（fs-sandbox） | `dsh-fs-sandbox` | 策略层，不是内核边界 | 模型可控的"路径" |
| **进程沙箱**（sandbox-local） | `dsh-sandbox-local` | 真内核边界（namespace / LSM / token） | 不可信"代码"的文件效果 |

`SandboxMode` 只管**文件效果**三态：`read-only`、`workspace-write`、`danger-full-access`。网络可见性与进程可见性不在其词汇内。

### fs-sandbox: A Policy Fence, Not a Security Boundary

源码注释直白说明边界（`packages/fs/fs-sandbox/src/index.ts`）：

```
 * The fence is a policy check in TRUSTED code over a MODEL-CONTROLLED path,
 * NOT a kernel boundary ... This is containment, not a security boundary;
 * kernel-grade isolation of untrusted CODE stays `ctx.shell`'s job.
```

`checkedTarget()` 在 workspace-write 下对**新解析的路径**重新做包含判定，防止工具解析后祖先符号链接被替换（收窄 TOCTOU；残余竞态被接受）：

```ts
    const fresh = await this.resolve(target.displayPath)
    let contained = false
    for (const root of writableRoots(policy)) {
      if (await isPathUnder(fresh.targetKey, root)) {
        contained = true
        break
      }
    }
    if (!contained) {
      throw new FsError(`cannot write "${target.displayPath}": file access denied under workspace-write mode`, 'FS_SANDBOX_DENIED')
    }
    return fresh
```

错误码 `FS_SANDBOX_DENIED` 区别于内核拒绝的 `FS_PERMISSION_DENIED`。

### sandbox-local: Kernel Boundary

`SandboxProvider.confine()` 抽象只做一件事——把 argv 包成受限执行，并返回强制完整性等级（`packages/sandbox/sandbox/src/index.ts`）：

```ts
export abstract class SandboxProvider extends Service {
  abstract confine(argv: readonly string[], policy: SandboxPolicy, signal?: AbortSignal): Promise<ConfinedArgv>
}
```

平台后端的 argv 构造（`packages/sandbox/sandbox-local/src/profiles.ts`）：

```ts
export function bwrapProfileArgs(policy: SandboxPolicy): string[] {
  const args = ['--ro-bind', '/', '/', '--dev', '/dev', '--unshare-pid', '--proc', '/proc', '--die-with-parent']
  if (policy.mode === 'workspace-write') {
    args.push('--tmpfs', '/tmp')
    for (const root of workspaceWritableRoots(policy)) args.push('--bind', root, root)
  }
  return args
}

export function landlockProfileArgs(policy: SandboxPolicy): string[] {
  const readWrite = ['/dev/null']
  if (policy.mode === 'workspace-write') {
    readWrite.push('/tmp', ...workspaceWritableRoots(policy))
  }
  return landlockGrantArgs({ readOnly: ['/'], readWrite })
}
```

macOS 用 Seatbelt 的 SBPL 规则（`(deny file-write*)` + 白名单 subpath），Windows 用受限令牌 ACL。完整性等级 `full` / `partial` 由后端上报，要求绝对边界的消费方必须拒绝 `partial`。消费方按后端方言的 `denialSignatures`（bwrap 的 EROFS、Landlock 的 EACCES、Seatbelt 的 EPERM）从 stderr 区分"沙箱正常工作但拦了命令"与"runner 本身故障"。

**fail-closed 贯穿全局**：没有可用后端时 `ctx.sandbox.confine()` 抛 `SANDBOX_UNAVAILABLE`，绝不静默无隔离透传；escalation 要求严格更宽的 mode + 审批，且只在本次调用生效。

## Permission Preset Layer

最后回答组合层：具名 preset 如何落到两个 knob 上。

`dsh-permission-presets` 把两个旋钮捆成具名预设（`packages/interaction/permission-presets/src/index.ts`）：

```ts
  private apply(session: Session, name: string, setApproval: (policy: ApprovalPolicy) => void): void {
    const spec = this.resolve(name)
    if (name === AUTO_PRESET) this.autoAdmit?.()
    const current = this.current(session)
    // ...
    if (current !== name) session.append('permission/preset', { preset: name })
    updateKnobs()
  }
```

默认两项：`workspace-write`（workspace-write + ask）与 `danger-full-access`（danger-full-access + never）；`custom` / `auto` 是保留名。切换写 `permission/preset` 事件，再经各 knob 的 setter 落到 `sandbox/mode` 与 `approval/policy`——该层不拥有执行策略，只做组合。进程树收尾见 [Subprocess](/docs/CS/AI/LLM/Agent/Product/DSH/Subprocess.md)。

## Common Misconceptions

| 容易以为 | 源码事实 |
| --- | --- |
| 存在"永久授权" | `ApprovalOutcome` 只有 allowed-once / rejected / cancelled / unavailable，没有 allow-always 或规则存储 |
| fs-sandbox 是安全边界 | 它只是受信代码对模型可控路径做规范化与包含判定，源码注释明确写着 NOT a kernel boundary |
| `never` 由某个监听器把关 | 后注册 `prepend: true` 的监听器会排在任何门之前；服务在 waterfall 分发前就返回 `rejected` |
| `SandboxMode` 管网络与进程 | 它只有 read-only / workspace-write / danger-full-access 三态，只管文件效果 |

## Why This Shape

前面回答"是什么"，这一节回答"为什么只能这样"。每条都是一次取舍。

1. **审批与沙箱正交**：一个回答要不要问人，一个回答进程能碰什么文件。代价是客户端要同时设置两个 knob；收益是预设只做组合、不拥有执行策略，两层可以独立演进。
2. **类型层消除永久授权**：`ApprovalOutcome` 只有 allowed-once、rejected、cancelled、unavailable。代价是每次都要重新问；收益是没有规则存储与授权持久化，攻击面少一大块。
3. **`never` 在 waterfall 之外判定**：后注册 `prepend: true` 的监听器会排在任何门之前。代价是策略不能靠插件扩展；收益是确定拒绝不依赖监听器注册顺序，不会被绕过。
4. **两层沙箱分工**：fs-sandbox 做路径规范化与包含判定，sandbox-local 做内核隔离。代价是要理解两套错误码与完整性等级；收益是不把策略检查误当内核边界，且无后端时一律 fail-closed。

## Corrections

> [!WARNING]
>
> `SandboxMode` 只有 read-only、workspace-write、danger-full-access 三态，网络可见性与进程可见性不在其词汇内。`FS_SANDBOX_DENIED`（策略围栏）与 `FS_PERMISSION_DENIED`（内核拒绝）是两个不同错误码；要求绝对边界的消费方必须拒绝后端上报的 `partial` 完整性等级。

## Links

- [DSH 主入口](/docs/CS/AI/LLM/Agent/Product/DSH/DSH.md)
- [权限与沙箱理论（通用机制）](/docs/CS/AI/LLM/Agent/Theory/Permission.md)
- [DSH 工具层](/docs/CS/AI/LLM/Agent/Product/DSH/Tools.md)
- [DSH Subprocess 子进程管理](/docs/CS/AI/LLM/Agent/Product/DSH/Subprocess.md)
- [DSH Agent Loop](/docs/CS/AI/LLM/Agent/Product/DSH/AgentLoop.md)

## References

1. [deepseek-ai/deepseek-harness（v0.2.2-rc.3）sandbox](https://github.com/deepseek-ai/deepseek-harness/tree/dsh-v0.2.2-rc.3/packages/sandbox)
2. [subsystems/approval.md](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/docs/subsystems/approval.md)
3. [subsystems/sandbox.md](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/docs/subsystems/sandbox.md)
