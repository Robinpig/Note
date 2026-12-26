## Introduction

`src/flows/` 152 个文件、72 个非测试源文件，装的是两种"引导用户把系统弄对"的代码，表面上不像一家人，实际共用一套抽象：

| 家族 | 代表文件 | 干什么 |
| :--- | :--- | :--- |
| **体检（doctor）** | `doctor-health*.ts`、`health-check*.ts`、`doctor-*-check.ts` | 找出"哪里不对"，能修的修，修不了的给修复提示 |
| **向导（setup）** | `channel-setup.ts`（32 KB）、`model-picker.ts`（35 KB）、`search-setup.ts`（20 KB）、`memory-setup.ts`（15 KB） | 探测现状 → 给候选 → 让用户选 → 写配置 |

两者共用的东西是 **finding**：一条结构化的"发现"（严重度 + 消息 + 路径 + 修复提示 + 文档链接）。体检把它打印出来，向导把它折成"这个候选没就绪"。

这一册要讲清三件事：**检查与修复为什么必须是两个函数**、**"预算"如何决定哪些检查降级成告警**、**向导写配置时为什么不写明文**。

## Mental Model

### One Discovery, Two Uses; One Check, Three Phases

`HealthCheck` 只有两个方法：

```ts
export interface HealthCheck {
  readonly id: string;
  readonly kind: "core" | "plugin";
  readonly description: string;
  readonly source?: string;
  detect(ctx: HealthCheckContext, scope?: HealthCheckScope): Promise<readonly HealthFinding[]>;
  repair?(
    ctx: HealthRepairContext,
    findings: readonly HealthFinding[],
  ): Promise<HealthRepairResult>;
}
```

`detect` 是**只读**的：它拿 `HealthCheckContext`（`mode: "doctor" | "lint" | "fix"`、config、env、cwd、configPath），返回 finding 数组。`repair` 是可选的，拿的是 `HealthRepairContext`（`mode` 强转成 `"fix"`，外加 `dryRun` / `diff`）。

分开的理由不是风格，而是**可审计**：`openclaw doctor`（不带 `--fix`）跑的就是完整 detect 面，一条都不改；`--fix` 时才进第二段。如果 detect 里夹带写入，就永远无法回答"这次体检到底改了没有"。

执行的第三段是 `runDoctorHealthRepairs` 里的 **validation**：修完之后用同一个 `detect` 再跑一次，只带本次的 findings 作为 scope，确认"问题真的没了"。所以单个检查的完整生命周期是三段：

```
detect → （有 findings 且有 repair）→ repair → detect（带 scope）→ 剩下的才算 remaining
```

<div style="text-align: center;">

![](./img/openclaw-flows.svg)

</div>

<p style="text-align: center;">图 1. flows 的两半：左边是体检（注册表 → 贡献单元 → detect/repair/再验证三段，附预算降级），右边是向导（探测就绪度 → 候选排序 → 以引用形式写入并保留禁用状态），底部是 finding 的字段与严重度排序口径。</p>

## The Finding

```ts
export interface HealthFinding {
  readonly checkId: string;
  readonly severity: HealthFindingSeverity;
  readonly message: string;
  readonly category?: "fix-now" | "recommended" | "historical";
  readonly docsUrl?: string;
  readonly source?: string;
  readonly errorCode?: string;
  readonly path?: string;
  readonly line?: number;
  readonly column?: number;
  readonly ocPath?: string;
  readonly target?: string;
  readonly requirement?: string;
  readonly fixHint?: string;
  readonly details?: Record<string, unknown>;
}
```

字段分四组，各有用处：

- **定位**：`path` / `line` / `column`（配置文件里的位置）、`ocPath`（OpenClaw 自己的配置路径，如 `channels.discord.token`）、`target`（哪个 agent / 哪个服务）。
- **处置**：`severity` 三档（`info` / `warning` / `error`）、`category`（`fix-now` / `recommended` / `historical`）。注意 category 与 severity 正交：一条 `warning` 可能是 `historical`（旧版本残留，不必马上动）。
- **可操作性**：`fixHint`（人话修复步骤）、`docsUrl`（文档）、`requirement`（这条 finding 属于哪个"要求"，同一 requirement 的多条 finding 可以一起判）。
- **机器可读**：`errorCode`、`details`。

严重度是可比较的：

```ts
export const HEALTH_FINDING_SEVERITY_RANK: Record<HealthFindingSeverity, number> = {
  info: 0,
  warning: 1,
  error: 2,
};
```

`exitCodeFromFindings(findings, severityMin = "warning")` 用它算退出码——默认**只要有一条 warning 就非零**。这个默认值是 CI 场景的取向：体检不该"全绿才失败"，而是"有任何需要人看一眼的东西就失败"。

## The Registry

```ts
const REGISTRY = new Map<string, HealthCheck>();

export function registerHealthCheck(check: HealthCheck): void {
  if (REGISTRY.has(check.id)) {
    throw new HealthCheckRegistrationError(check.id);
  }
  REGISTRY.set(check.id, check);
}
```

重复注册**直接抛**（`OC_DOCTOR_DUPLICATE_CHECK`），不覆盖、不静默后者优先。理由很实际：两个检查同 id 意味着报告里会出现两条来源不同的同名 finding，而 `--only <id>` / `--skip <id>` 的选择语义也会变得不可预测。

### Plugin Checks Get Degraded When Plugins Are Unavailable

```ts
for (const check of registeredChecks) {
  if (check.id.startsWith("core/doctor/") || coreIds.has(check.id)) {
    throw new HealthCheckRegistrationError(check.id);
  }
}
```

核心检查独占 `core/doctor/` 前缀。接着，对每个非 core 检查：

```ts
const unavailable = unavailablePlugins.find(
  (finding) => finding.source !== undefined && finding.source === check.source,
);
checks.push(
  unavailable
    ? {
        ...check,
        detect: async () => [{ ...unavailable, checkId: check.id }],
        repair: undefined,
      }
    : check,
);
```

这段是整块代码里最值得抄的一个模式：**提供检查的插件自己都加载失败时，不能假装检查通过**（那会得出"全绿"的错误结论），也不能让它的 detect 抛异常（那会把"插件没装"演成"检查崩了"）。正确做法是把检查替换成"一条描述插件不可用的 finding，并且去掉 repair"——因为修不了：插件没加载，谁来修它的检查？

`repair: undefined` 这一半同样重要。保留 repair 会让 `--fix` 尝试调用一个不可用插件提供的函数。

## Detect, Repair, Re-validate

### A Throwing detect Does Not Abort the Checkup

```ts
try {
  checkFindings = await phase("check", () => check.detect(checkContext));
} catch (err) {
  const cause = scrubDoctorErrorMessage(err);
  outcome.warnings.push(`${check.id} detect failed: ${cause}`);
  const inspectionFailure: HealthFinding = {
    checkId: check.id,
    severity: "warning",
    category: "fix-now",
    message: `Doctor could not complete ${check.description}: ${cause}`,
    fixHint:
      "Inspect the reported cause and correct the failed prerequisite, then rerun openclaw doctor. This check has not established its health.",
    ...
```

三个细节：

1. 错误消息先过 `scrubDoctorErrorMessage`——异常里可能带密钥或绝对路径，进报告前要洗。
2. 失败被转成**一条 finding**，而不是 warning 字段里的一句话。因为报告是给人看的清单，"某个检查没跑完"必须出现在清单里，否则用户会以为这条检查通过了。
3. 文案明确写 `This check has not established its health.`——"没查出来"不等于"健康"，这句话是整个体检语义的地基。

### The Three Meanings of dryRun

```ts
if (result.config !== undefined && opts.dryRun !== true) {
  outcome.config = result.config;
}
if (opts.dryRun === true) {
  continue;
}
```

`dryRun` 时：repair 照常被调用（这样才能算出 `diffs` / `effects` 给用户看），但**不改内存里的 config**，也**不做再验证**。再验证被跳过是因为它依赖"已应用"的状态——在没应用的情况下重跑 detect，只会得出原来的 finding，徒增噪音。

### All Three repair Outcomes Are Ledgered

```ts
const status = result.status ?? "repaired";
if (status !== "repaired") {
  outcome.warnings.push(
    `${check.id} repair ${status}${result.reason ? `: ${result.reason}` : ""}`,
  );
  continue;
}
```

`status` 缺省视为 `repaired`；`skipped`（用户拒绝、条件不满足）与 `failed` 都进 warnings 并跳过再验证。而修完之后如果还剩 findings：

```ts
if (validationFindings.length > 0) {
  outcome.warnings.push(`${check.id} repair left ${validationFindings.length} finding(s)`);
}
```

"修了但没修干净"必须显式说出来——它是最容易被忽略的状态，用户看到"已修复"就走了，实际上还剩两条。

## Lint: Check Only, Never Fix

`runDoctorLintChecks` 是同一套检查的另一种跑法：**只 detect，永不 repair**，并且支持三档选择。

```ts
const selected = all.filter((c) => {
  if (only.size > 0 && !only.has(c.id)) {
    return false;
  }
  if (only.size === 0 && !includeDefaultDisabled && !isHealthCheckEnabledByDefault(c)) {
    return false;
  }
  return !skip.has(c.id);
});
```

选择语义的三条规则：

- `--only` 非空时**只跑点名的**（`includeDefaultDisabled` 也不再影响：点名了就一定跑）；
- `--only` 为空时，`defaultEnabled: false` 的检查默认跳过，除非 `--all`；
- `--skip` 永远赢。

`--only` 写错 id 时不是静默忽略，而是产出一条 error finding：

```ts
if (!allIds.has(id)) {
  message = `Unknown health check id selected by --only: ${id}.`;
} else if (selected.length === 0 && skip.has(id)) {
  message = `Health check ${id} cannot be selected by --only and excluded by --skip.`;
}
```

第二条处理的是自相矛盾的输入（同一个 id 既 only 又 skip），把它当错误而不是"skip 优先"——否则用户会以为检查跑了。

### Ordering and Exit Codes

```ts
function compareFindings(a: HealthFinding, b: HealthFinding): number {
  const sevDelta =
    HEALTH_FINDING_SEVERITY_RANK[b.severity] - HEALTH_FINDING_SEVERITY_RANK[a.severity];
  if (sevDelta !== 0) return sevDelta;
  const idDelta = a.checkId.localeCompare(b.checkId);
  if (idDelta !== 0) return idDelta;
  return (a.path ?? "").localeCompare(b.path ?? "");
}
```

排序键三档：**严重度降序 → checkId → path**。第一档决定人先看什么，后两档保证同样输入永远同样输出（CI diff 不会因为执行顺序抖动）。

### One Exception: Degraded Is Not an Error

```ts
const aborted =
  err instanceof OpenClawStateLeaseAcquisitionError && err.outcome.kind === "aborted"
    ? err.outcome
    : undefined;
findings.push({
  checkId: check.id,
  severity: aborted ? "info" : "error",
  ...(aborted ? { errorCode: "OPENCLAW_STATE_LEASE_ABORTED" } : {}),
  ...
```

状态库租约被调用方的 signal 中止时，降成 `info` 而不是 `error`。这是"用户主动取消"与"检查真出错"的区分：前者不是故障，不该让 CI 变红。

## Contributions And The Update Budget

### Contribution Units

体检不是一个巨型函数，而是一组 `DoctorHealthContribution`：

```ts
export type DoctorHealthContribution = {
  id: string;
  label: string;
  required?: true;
  updateWork?: DoctorUpdateWork;
  healthChecks: readonly DoctorHealthCheck[];
  healthCheckIds: readonly string[];
  pending?: DoctorContributionPending;
  placement?: "after-restart";
  backgroundReport?: {
    during: "doctor:database-engine" | "doctor:db-bloat";
    prepare: (ctx: DoctorHealthFlowContext) => Promise<() => void | Promise<void>>;
  };
  run: (ctx: DoctorHealthFlowContext) => Promise<void>;
};
```

四件事值得说：

- **`healthChecks` 与 `run` 是两种粒度**：检查产出 finding（写进报告），`run` 做那些"不是检查、但要执行"的动作（迁移、重写配置、重启服务）。一个贡献可以只有 run 没有 check。
- **`placement: "after-restart"`**：有些检查必须在 Gateway 重启后才能做（比如"重启后端口是否起来了"）。它不是"稍后执行"，而是被排到 `afterRestartContributions` 那一批。
- **`backgroundReport`**：数据库引擎与膨胀检查跑得慢，可以在后台跑，同时 `prepare` 返回一个清理函数（医生结束时调用，用来释放句柄）。
- **`pending`**：`"diagnostic-only"` 或者一个函数，返回"还有什么没做"（`DoctorMaintenancePending`）。这让 `doctor` 能在结尾说"你还有 N 项维护没完成"，而不是把 maintenance 塞进这一次运行。

`required: true` 的贡献不能跳过——它们是体检的骨架（读配置、判 config 是否有效），后续贡献都依赖它们的结果。

### The Budget: Where 298 Seconds Comes From

```ts
const PUBLISHED_VALIDATION_WORK_MS = 298_000;
const COMMAND_SPAWN_MARGIN_MS = 10_000;
const COMMAND_VALIDATION_WORK_MS = PUBLISHED_VALIDATION_WORK_MS - COMMAND_SPAWN_MARGIN_MS;
const INSPECTION_WINDOW_MS = PUBLISHED_VALIDATION_WORK_MS / 2;
const AGENT_INSPECTION_ALLOWANCE_MS = 2_000;
const RUN_INSPECTION_ALLOWANCE_MS = 5_000;
```

这套预算只在"更新流程里跑 doctor"时生效（`resolveUpdateRehearsalRoot` 或 `isUpdateDoctorLintPass` 为真），平时 `resolveDoctorUpdateBudget` 返回 `undefined`，检查不受限。

298,000 ms 是**已公开的验证工作时长**（不到 5 分钟）。派生三个数：

- 命令实际可用 = 298 s − 10 s（进程启动开销）；
- 单个 run 级检查窗口 = 298 s / 2 = 149 s；
- 单次检查允许量：run 级 5 s、agent 级 2 s × agent 数。

准入判断：

```ts
const allowance =
  scope === "agent"
    ? Math.max(1, budget.agentCount) * AGENT_INSPECTION_ALLOWANCE_MS
    : RUN_INSPECTION_ALLOWANCE_MS;
if (
  Date.now() + allowance <= budget.inspectionDeadlineMs &&
  checks.every((check) => !budget.deferred.has(check.id))
) {
  return true;
}
```

两个条件同时成立才准入：**剩余时间够这次检查花**、**这批检查里没有被推迟过的**。第二个条件容易被忽略——一旦某检查在时间紧时被推迟，它在同一次运行里就不再重试（`budget.deferred` 是 Map，按键记住），避免"反复尝试—反复超时"。

被推迟的检查会变成一条 finding：

```ts
budget.deferred.set(check.id, {
  checkId: check.id,
  source: "doctor",
  severity: "warning",
  errorCode: "update-inspection-deferred",
  requirement: "update-validation-budget",
  message: `${check.label} deferred until after activation: ${budget.agentCount} agent scopes need a ${allowance}ms inspection allowance, with ${Math.max(0, budget.inspectionDeadlineMs - Date.now())}ms remaining in the ${budget.phase} inspection window (${budget.source}).`,
  fixHint: "Run `openclaw doctor --fix` after activation to complete deferred checks and repairs.",
});
```

这条 finding 的信息量很大：谁的检查、为什么推迟、多少 agent、允许多久、还剩多久、当前阶段与预算来源。**降级必须自带可解释性**，否则用户只会看到"有些检查没跑"。

## Wizard Flows

### Three Steps: Probe, Order, Apply

以搜索提供方为例（`search-setup.ts`）：

**第一步，就绪度判定**：

```ts
function providerIsReady(
  config: OpenClawConfig,
  authStore: AuthProfileStore,
  entry: Pick<PluginWebSearchProviderEntry, "id" | "authProviderId" | "envVars" | "requiresCredential">,
): boolean {
  if (entry.requiresCredential === false) {
    return true;
  }
  if (entry.authProviderId && hasAuthProfileForProvider({ provider: entry.authProviderId, authStore })) {
    return true;
  }
  return hasExistingKey(config, entry.id) || hasKeyInEnv(entry);
}
```

就绪有三条路：不需要凭证（本地/托管）、有对应 auth profile、配置里已有密钥或环境变量里有。三选一为真就算就绪——**用户不该因为"没配置"而看到一个已可用的提供方被标灰**。

**第二步，候选排序**：过滤 `onboardingScopes.includes("text-inference")`，按 label、再按 id 排序。插件未启用的条目不会进候选（`resolveEffectiveEnableState(...).enabled`）。

**第三步，应用**：写配置时敏感值**不写明文**：

```ts
function buildSearchEnvRef(config: OpenClawConfig, provider: SearchProvider): SecretRef {
  const entry = ...;
  const resolvedEnvVar =
    entry?.envVars.find((k) => Boolean(normalizeOptionalString(process.env[k]))) ??
    entry?.envVars[0];
  if (!resolvedEnvVar) {
    throw new Error(
      `No env var mapping for search provider "${provider}" at ${entry?.credentialPath ?? "unknown path"} in secret-input-mode=ref.`,
    );
  }
  return { source: "env", provider: DEFAULT_SECRET_PROVIDER_ALIAS, id: resolvedEnvVar };
}
```

在 `secret-input-mode=ref` 下，向导写进配置的是 `{source: "env", provider: "default", id: "<变量名>"}`——这与 Secrets 那册的引用契约是同一套。优先选"当前环境里真的有值"的那个变量名，没有就退到第一个声明的——**引用要指向一个真实存在的变量，否则写进去等于配了个永远解析不出的引用**。

### User Disablement Is Preserved

```ts
function preserveDisabledState(original: OpenClawConfig, result: OpenClawConfig): OpenClawConfig
```

向导的职责是"把选中的东西配好"，不是"顺手把别的东西打开"。用户之前显式关掉的提供方，在向导写完之后必须还是关的——否则每跑一次向导，就会有一批用户主动停用的功能被静默复活。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| `doctor` 会顺手修 | 不带 `--fix` 只 detect；repair 在独立上下文里，且 `dryRun` 时不改 config、不做再验证 |
| 检查抛异常会导致体检失败 | 异常被转成一条 `warning` finding，文案明确"该检查未确立健康" |
| 插件加载失败时它的检查会通过 | 被替换成"插件不可用"的 finding，且 `repair` 被清空——修不了，也不伪装成能修 |
| `--only` 与 `--skip` 冲突时 skip 优先 | 产出一条 `core/doctor/lint-selection` 的 error finding，不静默 |
| 退出码只看 error | 默认 `severityMin: "warning"`，一条 warning 就会非零 |
| 租约中止也算故障 | `OPENCLAW_STATE_LEASE_ABORTED` 降级为 `info`（用户主动取消不是错） |
| 更新期 doctor 会跑完整检查 | 有 298 s 预算，超预算的检查被 defer 成 `update-inspection-deferred` warning，并提示事后跑 `--fix` |
| 被 defer 的检查会在同一轮重试 | `budget.deferred` 按键记住，同一轮不再尝试 |
| 向导会把密钥明文写进配置 | `secret-input-mode=ref` 下写 `{source, provider, id}`，且优先指向环境里真有值的变量 |
| 跑向导会打开所有能用的功能 | `preserveDisabledState`：用户显式关掉的保持关闭 |

## 读这一册要记住的三件事
1. **查与修分家，修完要再验**：`detect` 只读、`repair` 在 `mode: "fix"` 的独立上下文里、修完用同一个 `detect` 带 scope 复跑；"修了但没修干净"会显式记 warning。
2. **降级必须自带解释**：插件不可用→替换成 finding 并去掉 repair；超预算→`update-inspection-deferred` 带上 agent 数、允许量、剩余时间、预算来源；异常→"该检查未确立健康"。
3. **向导写引用不写明文**：`{source, provider, id}` 优先指向环境里真存在的变量，并保留用户原有的禁用状态。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Lifecycle](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Lifecycle.md)
- [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md)
- [Secrets](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Secrets.md)
- [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md)
- [Worker](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Worker.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [Doctor: understanding findings](https://docs.openclaw.ai/cli/doctor/running#understanding-findings)
- [Web search setup](https://docs.openclaw.ai/tools/web)
