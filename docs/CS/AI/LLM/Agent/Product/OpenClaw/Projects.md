## Introduction

`src/projects/` 13 个非测试源文件（共 17 个），把"一个 Git 仓库"变成系统里的一等对象：注册、克隆、检出互斥、目录命名、去重。

它的体量不大，但它是唯一需要**同时管数据库、文件系统与 Git 子进程**的地方——所以几乎所有复杂度都在"三者不一致时怎么办"：

| 不一致 | 例子 | 这套代码的答案 |
| :--- | :--- | :--- |
| 数据库有记录、磁盘没目录 | 用户手动删了 clone | `resolveProjectCheckout` 回落到"这不是项目" |
| 磁盘有目录、数据库没记录 | 用户手动 clone 到项目目录 | 注册时从 `remote.origin.url` 反推来源 |
| 两个请求同时克隆同一个 URL | 双击"打开项目" | 按 repoRoot 加租约，锁被占即 `ProjectCheckoutBusyError` |
| 注册过程中目录被换掉 | 并发 `git clone` 覆盖 | 写库前**再检一次 repoRoot 没变** |

## Mental Model

### Two Kinds of Projects, One List

```ts
export const WORKSPACE_PROJECT_ID_PREFIX = "workspace:";
```

- **workspace 项目**：每个 agent 的 workspace 就是一个项目，id 是 `workspace:<agentId>`，**不入库**——它由配置推导（`resolveAgentWorkspaceDir`），永远存在。
- **registered / cloned 项目**：入库（`projects` 表），带 `displayName` / `repoRoot` / `originUrl` / `source`。

列表是两者的并集：

```ts
function compareProjects(left: ProjectRegistryRecord, right: ProjectRegistryRecord): number {
  const leftName = left.displayName.toLowerCase();
  if (leftName !== rightName) return leftName < rightName ? -1 : 1;
  return left.id < right.id ? -1 : left.id > right.id ? 1 : 0;
}
```

排序键是 `displayName`（小写）+ `id`。第二键必须有，因为两个项目可以同名（不同目录下同名仓库很常见），只按名字排会让列表顺序不稳定。

**workspace 项目不入库**这个决定带来一个后果值得记住：`workspace:<agentId>` 这类 id 在数据库里查不到，任何"给我这个项目的记录"的代码都必须先判 `isWorkspaceProjectId(id)`，否则会拿到"不存在"。

### A checkout Is Identified by Its Repository Root

```ts
const checkout = await resolveProjectCheckout(requestedPath);
const origin = await runGit(checkout.repoRoot, ["config", "--get", "remote.origin.url"], {
  operation: "project.checkout",
});
```

`resolveProjectCheckout` 接受的是"用户点进来的任意路径"，返回的是**真正的仓库根**（`insideGitCheckout` / `runGit` 向上找）。这解决了三种常见输入：

- 用户点了 `repo/src/deep/module`——应该注册 `repo`；
- 用户点了 worktree 目录——应该注册 worktree 自己的根（它的 `.git` 是文件不是目录）；
- 用户点了普通文件夹——不是项目，报错。

`originUrl` 从 git config 读，而不是问用户。这样"用户在终端 clone 完之后再来登记"也能拿到正确的来源，不需要手填。

### Directory Names Derive From Titles

```ts
import { slugifyWorktreeTitle } from "../agents/worktrees/name.js";
```

克隆时目标目录名不是 URL 的最后一段（那可能是 `repo.git`、可能带 query、可能重名），而是**slug 化后的标题**。这与 worktree 命名共用同一个函数，所以同一仓库的 worktree 与项目克隆看起来是一家的。

<div style="text-align: center;">

![](./img/openclaw-projects.svg)

</div>

<p style="text-align: center;">图 1. 项目从"一条 Git URL"到"可被引用的记录"：左为两类项目与合并列表，中为克隆流程的四道超时与浅克隆警告，右为基于 repoRoot 的检出租约与注册前复检，底部是去重与不一致的处置表。</p>

## Clone: Four Timeouts and One Dedup

### The Time Budget Is Not a Single Number

```ts
const PROJECT_CLONE_TIMEOUT_MS = 30 * 60_000;
const PROJECT_GIT_NO_OUTPUT_TIMEOUT_MS = 2 * 60_000;
const PROJECT_FETCH_TIMEOUT_MS = 10 * 60_000;
const PROJECT_REF_INVENTORY_MAX_OUTPUT_BYTES = 8 * 1024 * 1024;
```

四个预算各管一件事：

- **总克隆 30 分钟**：大仓库（含历史、LFS）确实要这么久，卡太紧会把合法操作杀掉。
- **无输出 2 分钟**：真正的卡死判定。`git` 正常工作时会持续往 stderr 打字（`Receiving objects: 43%`），**两分钟一个字都没有 = 挂在网络上**，此时总超时还早，但继续等没有意义。
- **fetch 10 分钟**：增量刷新比全量克隆短得多，用独立预算。
- **引用清单 8 MiB**：`git ls-remote` 的输出可能极大（几万个 ref 的 monorepo），超过就截断/失败，而不是把 8 MiB 塞进内存再解析。

### Dedup Keys on the Normalized URL

```ts
import { findProjectsByCanonicalGitUrl } from "./project-registry.js";
```

同一个仓库有太多写法：`https://github.com/o/r`、`https://github.com/o/r.git`、`git@github.com:o/r.git`、带尾斜杠、大小写不同。按**规范化之后**的 URL 查已有项目，才能做到"再次克隆同一个仓库时复用已有目录，而不是造出第二份"。

这也是 `project-git-url.ts`（`parseProjectGitUrl`）存在的理由：它同时负责**校验**（只接受它认识的 URL 形状，挡住 `file://` 与本地路径注入）与**规范化**（生成去重用的键）。

### Shallow Clones Are Announced

```ts
import { warnIfProjectCloneShallow } from "./project-clone-preparation.runtime.js";
```

为了快，克隆可能走浅克隆。浅克隆的代价是"没有历史"——某些操作（`git log`、`blame`、`rebase` 到旧提交）会失效，而且**失败方式很隐蔽**（不是报错，是"这个提交不存在"）。所以浅克隆之后必须主动 warn，并在需要时 `unshallowProjectCheckout()`。

### Three Post-Clone Steps

```ts
cloneProjectCheckout,
configureProjectCheckoutMaintenance,
ensureProjectCheckoutCommit,
prepareProjectCheckoutDefaultBase,
refreshProjectCheckout,
```

按顺序读就是流程：**克隆 → 配维护 → 确认提交在 → 准备默认基线 → 刷新**。

`configureProjectCheckoutMaintenance` 写的是 `PROJECT_MAINTENANCE_CONFIG`（`git maintenance` 的自动 gc / 预取调度）。不配这个，长期使用的项目目录会累积到几十 GB 的松散对象，而用户不会知道该手动 `git gc`。

### Every git Operation Starts Under a Lease

```ts
function projectLeaseStarter(
  leases: readonly OpenClawStateAsyncLeaseContext[],
  startRun?: GitOperationStarter,
): GitOperationStarter {
  return async <T>(run: () => T): Promise<Awaited<T>> => {
    for (const lease of leases) {
      await lease.assertOwned();
    }
    const start = () => {
      for (const lease of leases) {
        lease.assertCurrent();
      }
      ...
```

逐个 `assertOwned()` 之后再放 git 子进程跑。这是"重试发生在租约之内"的实现：`GitOperationStarter` 允许 git 操作带重试（网络抖动、镜像切换），但**每次重试都要重新确认租约还在自己手上**——否则一次长重试会在租约失效后继续改动一个已经不属于你的目录。

## Checkout: One Lock per Directory Name

```ts
const PROJECT_CHECKOUT_LEASE_MS = 30_000;
const PROJECT_CHECKOUT_WAIT_MS = 30_000;

export async function withProjectCheckoutLifecycle<T>(repoRoot, options, run) {
  ...
  return await withOpenClawStateLeaseAsync(
    {
      scope: "projects.checkout",
      key: repoRoot,
      signal: options.signal,
      leaseMs: PROJECT_CHECKOUT_LEASE_MS,
      waitMs: options.waitMs ?? PROJECT_CHECKOUT_WAIT_MS,
      leaseLabel: "project checkout lease",
      operationLabel: options.operation ?? "projects.checkout.lifecycle",
    },
    ...
```

四个选择值得逐个说：

- **锁的键是 `repoRoot`**，不是项目 id。因为两个不同 id 可以指向同一目录（一个 `registered`、一个 `cloned`），而目录只有一个；按 id 加锁挡不住它们互相踩。
- **scope 是 `projects.checkout`**，与其它租约（状态库迁移、transcript 导出）分开命名空间，不会互相阻塞。
- **租约 30 秒、等待 30 秒**：git 操作可能超过 30 秒，所以租约要能被续（由 `withOpenClawStateLeaseAsync` 内部续期机制处理）；等待 30 秒是"用户愿意为一个操作排队的上限"。
- **`waitMs: 0` 是一种特殊语义**：

```ts
if (!entered && options.waitMs === 0 && error instanceof OpenClawStateLeaseError &&
    error.code === "OPENCLAW_STATE_LEASE_HELD") {
  throw new ProjectCheckoutBusyError(error);
}
```

不排队、直接告诉调用方"忙"。这是给 UI 的探测路径用的（比如"这个项目现在能不能操作"），它不该占住 30 秒去等一把锁。

`ProjectCheckoutBusyError` 继承 `OpenClawStateLeaseError` 并透传 `code`，所以上层既能按"忙"处理，也能按通用的租约错误处理。

## Register: One More Check Before Writing

```ts
export async function registerPreparedProjectRegistry(prepared, leases, context, onRegistered?, assertCurrent?) {
  const current = await resolveProjectCheckout(prepared.project.repoRoot);
  if (current.repoRoot !== prepared.project.repoRoot) {
    throw new ProjectCheckoutError(
      `project checkout changed while registering: ${prepared.requestedPath}`,
    );
  }
  ...
  return await runWithOpenClawStateLeasesWorker(
    leases,
    context,
    async (scope, identities) => {
      const project = await scope.execute({
        type: "projects.insert",
        input: { project: prepared.project, leases: identities },
      });
```

两处防护：

1. **复检 repoRoot**：`prepare` 阶段解析出的根，到 `insert` 之前可能已经变了（目录被删后重建、被换成另一个仓库的 clone）。变了就报错，而不是把旧路径写进库。
2. **`leases: identities` 随 insert 一起提交**：数据库层知道"这条记录是在哪把锁下写进去的"，可以在事务内校验锁仍有效。`beforeCommit: assertCurrent` 则保证提交那一刻调用方还没失权。

`onRegistered` 是个回调而不是返回值，这让"注册成功后要做什么"（发事件、刷新缓存）不必塞进这一个函数。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| workspace 项目也存库 | 不入库，id 为 `workspace:<agentId>`，由配置推导；查库前必须判前缀 |
| 项目 id 是仓库路径 | 三类来源三种身份：`workspace:` 前缀、库里记录 id、磁盘路径（不是 id） |
| 用户给的路径就是项目根 | 一律 `resolveProjectCheckout` 向上找真正的仓库根 |
| origin URL 要用户填 | 从 `git config --get remote.origin.url` 读 |
| 去重按 URL 字符串 | 按 `parseProjectGitUrl` 规范化后的键去重（`.git` / 协议 / 大小写差异都归一） |
| 克隆只有一个超时 | 总克隆 30 min、无输出 2 min、fetch 10 min、ref 清单 8 MiB 四个独立预算 |
| 浅克隆没有代价 | 历史缺失会让 `log`/`blame`/旧提交 rebase 以"提交不存在"的方式失败，必须 warn 并可 `unshallow` |
| 锁按项目 id 加 | 按 `repoRoot` 加（两个 id 可指同一目录），scope `projects.checkout`，30 s 租约 / 30 s 等待 |
| 锁被占总是排队 | `waitMs: 0` 时直接抛 `ProjectCheckoutBusyError`（探测路径不排队） |
| 注册就是把准备好的数据插库 | 插之前复检 `repoRoot` 未变，且把租约身份随记录一起提交 |

## 读这一册要记住的三件事
1. **身份先于路径**：一个 checkout 的身份是"仓库根"，用户给的任何路径都要先解析成根；workspace 项目与库内项目是两种身份，靠 `workspace:` 前缀区分。
2. **并发靠目录名的锁，不靠项目 id**：`scope: projects.checkout` + `key: repoRoot`，30 秒租约；`waitMs: 0` 表示"只想问忙不忙"。
3. **写库前必须复检**：`prepare → 复检 repoRoot → 带租约身份插入`，任何一步发现世界变了就失败，而不是写进一条已经过时的记录。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md)
- [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)
- [Process](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Process.md)
- [Tools](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Tools.md)
- [Boards](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Boards.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [Projects and workspaces](https://docs.openclaw.ai/projects)
- [git maintenance](https://git-scm.com/docs/git-maintenance)
