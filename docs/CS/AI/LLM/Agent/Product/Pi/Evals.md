# Pi Evals

## Introduction

> 版本基线：本文按 **v1.10.0**（commit `23b38e60`，2026-12-11 发布）源码核验。`plan.ts` / `report.ts` / `docker.ts` / `cli.ts` 与 v1.5.2 逐字一致；v1.10.0 的变化集中在 `harness.ts` 新增 `extensions` 选项，以及新增一组 codemode 工具负载对比评测与 `lab/` 工具目录——下列片段仍成立。

`pi-evals` 是 Pi 仓库里的行为评测包，它不参与主构建链，也不测试框架自身的单元逻辑，而是把「装了文档 / 没装文档」这类条件差异变成可量化的模型行为对比。理解它的关键是先认清它的定位：**它只是 `vitest-evals` 的适配层加上一层 Docker 编排**，case 用 vitest 语法写、报告由 vitest JSON 读回，框架自己负责的是两臂配对、任务展开、lift 计算与隔离环境。

包在 `packages/evals`，源码约五个文件（`cli.ts` / `harness.ts` / `plan.ts` / `report.ts` / `docker.ts`），评测定义平铺在 `evals/`。

## Two Kinds of Eval

README 把评测分成两类，文件后缀就是约定：

```markdown
Eval definitions are flat under `evals/`:

- `*.docs.eval.ts` is a documentation-lift eval. `eval:docs` runs each case in isolated `without_docs` and `with_docs` containers and reports lift.
- Other `*.eval.ts` files are host evals. `eval:host` runs the smoke suite; `eval:audit` runs the documentation audit. They are ordinary vitest-evals suites, not paired comparisons.
```

这个区分决定了后面所有机制：**只有 `*.docs.eval.ts` 走配对比较**；`smoke.eval.ts` 和 `documentation-audit.eval.ts` 是普通的 vitest suite，没有 control/treatment 两臂，也不会算 lift。把 host eval 当成配对评测是常见误读。

## Case Identity and Task Planning

case 的名字被强制为 `<eval set> > <case>` 两段，解析时用 ` > ` 切分，多一段或少一段都直接报错；`(evalSet, caseId)` 组成身份并去重。模型身份必须包含 `provider/model`，缺任一端或带首尾斜杠都被拒绝：

```ts
export function parseDiscoveredCases(value: unknown): DiscoveredEvalCase[] {
	if (!Array.isArray(value)) throw new TypeError("Discovered eval cases must be an array.");
	const identities = new Set<string>();
	return value.map((item) => {
		if (!isRecord(item) || typeof item.name !== "string" || typeof item.file !== "string") {
			throw new TypeError("Discovered eval case is invalid.");
		}
		const [evalSet, caseId, ...extra] = item.name.split(" > ");
		if (!evalSet?.trim() || !caseId?.trim() || extra.length > 0) {
			throw new TypeError(`Documentation eval must use "<eval set> > <case>": ${item.name}`);
		}
		const identity = JSON.stringify([evalSet, caseId]);
		if (identities.has(identity)) throw new TypeError(`Duplicate eval case identity: ${item.name}`);
		identities.add(identity);
		return { file: item.file, fullName: item.name, evalSet, caseId };
	});
}
```

`createTaskPlan()` 把每个 case 展开成 `(case, variant, repetition)` 三元组，并做了一件容易被忽略的事：**相邻 repetition 交替两个变体的先后顺序**。偶数次运行把 treatment 放在前面，用来抵消「先跑的臂更热 / 更有缓存」这类顺序偏差：

```ts
export function createTaskPlan(
	cases: readonly DiscoveredEvalCase[],
	model: string,
	runsPerVariant: number,
): EvalTask[] {
	if (!model.includes("/") || model.startsWith("/") || model.endsWith("/")) {
		throw new TypeError("Model identity must contain a provider and model.");
	}
	if (!Number.isSafeInteger(runsPerVariant) || runsPerVariant < 1) {
		throw new TypeError("Runs per variant must be a positive integer.");
	}
	const tasks: EvalTask[] = [];
	for (let runNumber = 1; runNumber <= runsPerVariant; runNumber += 1) {
		const variants: DocumentationVariant[] =
			runNumber % 2 === 1 ? ["without_docs", "with_docs"] : ["with_docs", "without_docs"];
		for (const variant of variants) tasks.push({ ...evalCase, variant, model, runNumber });
	}
	return tasks;
}
```

默认每个变体只跑一次；README 明确提示，要测稳定性必须显式增加 `--runs-per-variant`。

## Harness and Isolation

`harness.ts` 把 coding-agent 的真实会话能力接进 `vitest-evals` 的 `createHarness`。输入不只是字符串 prompt，还支持 `{ type: "reload" }` 步骤，因此评测可以覆盖「改了插件后热重载」这类 Agent 行为：

```ts
export type PiCodingAgentInput = string | Array<{ type: "prompt"; content: string } | { type: "reload" }>;
```

harness 在临时目录里搭 workspace（可注入 `workspaceFiles`）、可替换 system prompt、使用内存凭据存储，并把一次 run 的 transcript event、metadata 和 usage 汇总成可报告的观测值。两个变体由 `docker.ts` 构建成独立镜像后各跑一臂，`requireEvalAuthFile()` 要求显式提供 provider 的鉴权文件——评测不会偷偷复用开发者本机登录态。

## Report and Lift

`report.ts` 读回 vitest JSON，按 `(evalSet, caseId, runNumber)` 配对两个变体，再计算通过率差。lift 是**百分点差**（`difference(treatment, control)`），不是比值；无法配对或分数缺失的 run 记为 blocked，不进入计算：

```ts
				controlPassRate,
				treatmentPassRate,
				lift:
					controlPassRate === null || treatmentPassRate === null
						? null
						: difference(treatmentPassRate, controlPassRate),
				flags: comparisonFlags(pairs, controlPassRate, treatmentPassRate),
```

`comparisonFlags()` 给每个 eval set 打上解释性标记。这里有个细节：**flaky 的判定粒度是 `(caseId, variant)` 的多轮得分集合**，只要同一身份在不同 run 中出现过「通过 / 不通过」两种结果就打 flaky，而不是看两臂之间是否一致：

```ts
function comparisonFlags(pairs: readonly Pair[], controlPassRate: number | null, treatmentPassRate: number | null) {
	const flags: Array<"no-lift" | "negative-delta" | "control-saturated" | "treatment-saturated" | "flaky"> = [];
	if (controlPassRate !== null && treatmentPassRate !== null) {
		if (controlPassRate === treatmentPassRate) flags.push("no-lift");
		if (treatmentPassRate < controlPassRate) flags.push("negative-delta");
		if (controlPassRate === 1) flags.push("control-saturated");
		if (treatmentPassRate === 1) flags.push("treatment-saturated");
	}
	const outcomes = new Map<string, Set<string>>();
	for (const pair of pairs) {
		const key = JSON.stringify([pair.control.caseId, pair.control.variant]);
		const control = outcomes.get(key) ?? new Set<string>();
		control.add(String(pair.control.score >= 1));
		outcomes.set(key, control);
		const treatmentKey = JSON.stringify([pair.treatment.caseId, pair.treatment.variant]);
		const treatment = outcomes.get(treatmentKey) ?? new Set<string>();
		treatment.add(String(pair.treatment.score >= 1));
		outcomes.set(treatmentKey, treatment);
	}
	if ([...outcomes.values()].some((values) => values.size > 1)) flags.push("flaky");
	return flags;
}
```

除了通过率，报告还配对统计 token、工具调用数、耗时和估算成本。饱和标记很重要：control 或 treatment 通过率已是 100% 时，这一组数据没有区分力，继续解读 lift 会误导。

## Injectable Extensions and Loadout Evals (v1.10.0)

v1.10.0 给 harness 选项加了一个 `extensions` 字段，让 host eval 能显式注入扩展（如 Pi 内置的 `codemode`），而隔离运行默认不加载任何其它扩展（`packages/evals/src/harness.ts`）：

```ts
	/** Extensions to load, such as pi's built-in `codemode`; an isolated run loads no others. */
	extensions?: readonly InlineExtension[];
```

配套地，创建 extension factories 处从空数组改为展开传入项（`const extensionFactories: InlineExtension[] = [...(options.extensions ?? [])];`），并在隔离运行时校验没有意外扩展被加载。新增的 `evals/codemode-tools.eval.ts` 就用这个能力做**工具负载对比**：同一个任务在「codemode + `api()` 查找」与「`tool_search`」两种 loadout 下跑，任务需要跨 11 个无关 namespace 才能取到分页发票、按 slug 寻址账户、整数分金额等细节；第三种变体把这些契约从工具描述移进参数描述。README 明确它属于 host eval（`--project host`）、不是 documentation-lift 配对评测，因此仍不计算 lift，只看正确率与用量。

**Why This Shape**：把扩展注入做成 harness 选项而非写死，是因为要对比的不是「文档有无」而是「工具暴露形态」——codemode 与 tool_search 是两种正交的 loadout，需要一个干净的开关来切换，同时保证隔离容器里不混入开发者本机的扩展。`lab/` 目录则收录了这批对比用的工具目录（Atlassian / AWS / GitHub / Gitlab 等），让负载评测有可复用的真实 schema 语料。

## Corrections

| 常见误述 | 源码事实 |
| :--- | :--- |
| `pi-evals` 是一套自研评测 runner | 它是 `vitest-evals` 的适配层 + Docker 编排，case 就是 vitest suite，报告读 vitest JSON |
| 所有 `*.eval.ts` 都做文档有无的配对比较 | 只有 `*.docs.eval.ts` 是 documentation-lift；host smoke 与 documentation audit 是普通 suite |
| lift 是「提升倍数」 | 是 treatment 与 control 通过率的百分点差；无法配对时为 `null` |
| flaky 指两臂结果不一致 | 指同一 `(caseId, variant)` 跨 run 出现不同通过结果 |
| 默认多跑几轮取平均 | 默认每臂一轮；稳定性测量要显式 `--runs-per-variant` |
| 评测直接复用本机登录态 | `requireEvalAuthFile()` 要求显式提供鉴权文件，两臂在隔离容器里跑 |
| 隔离运行会自动加载 Pi 内置扩展 | v1.10.0 的 harness 默认不加载其它扩展；`codemode` 这类需显式经 `options.extensions` 注入 |
| `codemode-tools.eval.ts` 是 documentation-lift 评测 | 它是 host eval，对比 codemode / `tool_search` 负载的正确率与用量，不计算 lift |

## Links

- [Pi 枢纽](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)
- [Session Runtime：会话运行时与压缩](/docs/CS/AI/LLM/Agent/Product/Pi/SessionRuntime.md)
- [Context：上下文与压缩策略](/docs/CS/AI/LLM/Agent/Product/Pi/Context.md)
- [Providers：Provider 与模型目录](/docs/CS/AI/LLM/Agent/Product/Pi/Providers.md)
- [Experimental Apps：p2/p3 实验设计](/docs/CS/AI/LLM/Agent/Product/Pi/ExperimentalApps.md)

## References

- [pi-evals README（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/evals/README.md)
- [Harness 适配层（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/evals/src/harness.ts)
- [任务计划（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/evals/src/plan.ts)
- [报告与 lift（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/evals/src/report.ts)
- [Docker 编排（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/evals/src/docker.ts)
- [codemode 工具负载评测（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/evals/evals/codemode-tools.eval.ts)
