# Pi Configuration

## Introduction

Pi 的设置不是「一个 JSON 文件读进来」这么简单。`coding-agent` 的 `SettingsManager` 把配置拆成 **global**（用户目录）与 **project**（仓库内 `.pi/`）两层，project 层只有在项目被信任时才生效；运行时合并两者的结果供全局读取，写回时却只把「本次确实改过的字段」在文件锁内合并回磁盘。这套设计同时解决了三件事：仓库级覆盖、未信任目录不加载可执行配置、多进程同时写 settings 不互相覆盖。

> 版本基线：v1.10.0（2026-12-11 发布，commit `23b38e60`），本地 `E:/Projects/pi-1.10.0`；本页结论以该版本源码为准。

## File Layout and Scope

`SettingsManager.create()` 固定了两个路径：global 是 `<agentDir>/settings.json`，project 是 `<cwd>/.pi/settings.json`（`CONFIG_DIR_NAME` 默认 `.pi`，可被包清单覆盖）：

```ts
	/** Create a SettingsManager that loads from files */
	static create(
		cwd: string,
		agentDir: string = getAgentDir(),
		options: SettingsManagerCreateOptions = {},
	): SettingsManager {
		const resolvedCwd = resolvePath(cwd);
		const resolvedAgentDir = resolvePath(agentDir);
		const storage = new FileSettingsStorage(resolvedCwd, resolvedAgentDir);
		return SettingsManager.fromStorageWithPaths(storage, options, {
			global: join(resolvedAgentDir, "settings.json"),
			project: join(resolvedCwd, CONFIG_DIR_NAME, "settings.json"),
		});
	}
```

关键点在 load 阶段：**project 未信任时直接返回空对象**，相当于整层配置不存在。这不只是「不执行扩展」——连 project settings 里的模型覆盖、工具列表、主题等声明性配置也一并失效：

```ts
	private static loadFromStorage(storage: SettingsStorage, scope: SettingsScope, projectTrusted = true): Settings {
		if (scope === "project" && !projectTrusted) {
			return {};
		}

		let content: string | undefined;
		storage.withLock(scope, (current) => {
			content = current;
			return undefined;
		});

		if (!content) {
			return {};
		}
		const settings = JSON.parse(stripBom(content));
		return SettingsManager.migrateSettings(settings);
	}
```

`tryLoadFromStorage()` 把解析异常转换成 `{ settings: {}, error }`，所以坏掉的 JSON 不会让启动崩溃，而是退化为空配置并记入 `errors` 供诊断。

## Merge and Migration

构造函数里就把两层合并成运行时视图 `this.settings = deepMergeSettings(this.globalSettings, this.projectSettings)`——project 覆盖 global，嵌套对象递归合并，数组整体替换。旧格式在读取时即时迁移，例如 `queueMode` 改名为 `steeringMode`：

```ts
	/** Migrate old settings format to new format */
	private static migrateSettings(settings: Record<string, unknown>): Settings {
		// Migrate queueMode -> steeringMode
		if ("queueMode" in settings && !("steeringMode" in settings)) {
			settings.steeringMode = settings.queueMode;
```

迁移是「读时转换、不回写」：磁盘文件保持旧格式直到某个字段被修改触发保存。

### Notices and Removed Settings (v1.7.0 / v1.10.0)

旧布尔设置 `showCacheMissNotices` 在 v1.10.0 被拆成 `notices.*` 四档（缓存未命中、cache warming、压缩成本、reasoning 丢弃）。迁移把旧布尔值广播到四项，但已在 `notices` 里显式设过的键优先保留：

```ts
		// Migrate showCacheMissNotices -> notices.*; keys already set in notices win
		if (typeof settings.showCacheMissNotices === "boolean") {
			const shown = settings.showCacheMissNotices;
			const notices = typeof settings.notices === "object" && settings.notices !== null ? settings.notices : {};
			settings.notices = {
				cacheMisses: shown,
				cacheWarming: shown,
				compactionCosts: shown,
				reasoningDrops: shown,
				...notices,
			};
		}
		delete settings.showCacheMissNotices;
```

对应的默认值（`settings-defaults.ts`）四项都关，且 `getNotices()` 会把默认值补齐后返回，`setNotice(key, shown)` 只改一个键——所以改一项不会把其他项从「跟随默认」变成显式值：

```ts
	notices: {
		cacheMisses: false,
		cacheWarming: false,
		compactionCosts: false,
		reasoningDrops: false,
	},
```

v1.7.0 则**移除**了安装遥测：`enableInstallTelemetry` 设置与 `getEnableInstallTelemetry()` / `setEnableInstallTelemetry()` 一起从 schema、默认值和 `SettingsManager` 里删掉（旧文件里残留的该字段被静默忽略）。`pi-telemetry` 包本身仍在，与这项设置无关。

**Why This Shape**：把一个笼统的布尔开关拆成四个具名 notice，是为了让用户精确控制哪类转录提示要显示；迁移时「显式值优先、其余广播旧值」避免升级后覆盖用户刚设过的子项。移除安装遥测设置则是产品决策的落地——当上报端点下线，保留一个空转的开关只会误导用户。两者都沿用「读时迁移、不回写」的既有策略，升级不会破坏旧 settings 文件。

## Modification Tracking and Persistence

这是整个机制最容易被低估的部分。`SettingsManager` 不保存整份合并结果，而是维护两组改动集合：`modifiedFields` / `modifiedNestedFields`（global）与对应的 `modifiedProjectFields` / `modifiedProjectNestedFields`（project）。写回时在文件锁内**重新读一遍当前磁盘内容**，只把改动过的顶层字段或嵌套键加盖到最新内容上：

```ts
	private persistScopedSettings(
		scope: SettingsScope,
		snapshotSettings: Settings,
		modifiedFields: Set<keyof Settings>,
		modifiedNestedFields: Map<keyof Settings, Set<string>>,
	): void {
		this.storage.withLock(scope, (current) => {
			const currentFileSettings = current
				? SettingsManager.migrateSettings(JSON.parse(stripBom(current)) as Record<string, unknown>)
				: {};
			const mergedSettings: Settings = { ...currentFileSettings };
			for (const field of modifiedFields) {
				const value = snapshotSettings[field];
				if (modifiedNestedFields.has(field) && typeof value === "object" && value !== null) {
					const nestedModified = modifiedNestedFields.get(field)!;
					const baseNested = (currentFileSettings[field] as Record<string, unknown>) ?? {};
					const inMemoryNested = value as Record<string, unknown>;
					const mergedNested = { ...baseNested };
					for (const nestedKey of nestedModified) {
						mergedNested[nestedKey] = inMemoryNested[nestedKey];
					}
					(mergedSettings as Record<string, unknown>)[field] = mergedNested;
				} else {
					(mergedSettings as Record<string, unknown>)[field] = value;
				}
			}

			return JSON.stringify(mergedSettings, null, 2);
		});
	}
```

这样做的直接后果：**另一个进程在会话期间往 settings.json 写入的字段不会被覆盖掉**。`proper-lockfile` 提供文件锁，`writeQueue` 把本进程的写操作串行化（`enqueueWrite`），两者叠加形成「跨进程 + 进程内」双层保护。

## Error Suppression

加载失败的 scope 会记住错误，并且**禁止写入该 scope**——避免把一份解析失败的文件用「空配置 + 少量改动」覆盖掉，那样用户原始数据会丢失：

```ts
	private save(): void {
		this.settings = deepMergeSettings(this.globalSettings, this.projectSettings);

		if (this.globalSettingsLoadError) {
			return;
		}

		const snapshotGlobalSettings = structuredClone(this.globalSettings);
		const modifiedFields = new Set(this.modifiedFields);
		const modifiedNestedFields = this.cloneModifiedNestedFields(this.modifiedNestedFields);

		this.enqueueWrite("global", () => {
			this.persistScopedSettings("global", snapshotGlobalSettings, modifiedFields, modifiedNestedFields);
		});
	}
```

保存前还会 `structuredClone` 快照改动集合，避免异步写队列执行时又读到已经变化的内存状态。

## Startup Repairs: `migrations.ts`

枢纽页原来把这里记成「格式升级经 `migrations.ts`」——**它不是版本化迁移**。全文件 315 行，没有版本号、没有 schema 版本表、没有降级提示，只有五个**幂等的一次性修补**，在 `runMigrations(cwd)` 里按固定顺序跑一遍：

| 函数 | 做什么 | 判据 / 落点 |
| :--- | :--- | :--- |
| `migrateAuthToAuthJson()` | 把 `oauth.json` 与 `settings.json` 里的 `apiKeys` 并进 `auth.json` | **`auth.json` 已存在就整体跳过**；`oauth.json` 改名成 `oauth.json.migrated` 而不是删除；`auth.json` 以 `mode: 0o600` 写 |
| `migrateSessionsFromAgentRoot()` | 把误落在 `~/.pi/agent/*.jsonl` 的会话移进 `sessions/<encoded-cwd>/` | 读文件第一行 header 的 `type === "session"` 与 `cwd`；目录名编码与 `session-manager.ts` 同一套；目标已存在就跳过 |
| `migrateToolsToBin()` | `tools/{fd,rg}` → `bin/` | 目标已存在则删旧文件；两个都失败就静默放弃 |
| `migrateKeybindingsConfigFile()` | 重写 `keybindings.json` 的旧键位格式 | `migrateKeybindingsConfig()` 返回 `migrated: false` 就不写盘 |
| `migrateExtensionSystem(cwd)` | `commands/` → `prompts/`（global 与 project 各一遍），并收集 `hooks/`、`tools/` 的弃用警告 | 只在 `commands/` 存在且 `prompts/` 不存在时改名；警告要用户按键确认 |

三条由此得出的判断：

1. **迁移的判据全是「目标是否存在」，不是版本比较**。所以重复启动是安全的，但也是**单向的**：`oauth.json` 已被改名、`settings.apiKeys` 已被 `delete`，旧版 Pi 回不去。降级打开新版配置不会报错——不认识的字段被忽略，但被搬走的凭证仍在 `auth.json` 里，旧版不会去读。
2. **失败一律吞掉**（每个 `try` 都只带注释 `// Skip on error`），只在成功时打一行绿字。所以「迁移没生效」在日志里通常表现为**什么都没有**，要自己按上表核对文件是否存在。
3. **它只动目录布局与凭证归并，不动 settings 语义**。settings 的字段级迁移是读时完成的（`migrateSettings()`，见上一节），两套机制分工清楚：一个修文件位置，一个修字段含义。

## Paths and Identity: `config.ts`

另一个被低估的 697 行文件。它不解析设置，只回答「东西放哪」——但答案里有两条硬规则。

**第一条：应用名与配置目录来自包清单，不是硬编码。** `APP_NAME`、`APP_TITLE`、`CONFIG_DIR_NAME` 都从 `package.json` 的 `piConfig` 读（`piConfig.name`、`piConfig.configDir`），缺省才是 `pi` / `π` / `.pi`。由此派生环境变量名 `PI_CODING_AGENT_DIR`、`PI_CODING_AGENT_SESSION_DIR`（`${APP_NAME.toUpperCase()}_…`）。所以 fork 换个包名，配置文件位置、会话目录、调试日志名会**整套跟着换**——两个 fork 可以并排跑而互不串档。

**第二条：路径函数绝不能被缓存成模块级常量。** 源码里有一段显式警告：

```ts
// Read these when needed, never into a module-level constant. main() applies --agent-dir by setting
// PI_CODING_AGENT_DIR after every module has loaded, so a value cached at load silently keeps ~/.pi/agent with the
// flag, and pi mixes two profiles (for example credentials from the wrong auth.json).
```

也就是说 `--agent-dir` 是在所有模块加载**之后**才写进环境变量的，任何在模块初始化期算出的路径都会停留在旧值——症状是「用了 `--agent-dir`，但凭证从主 profile 的 `auth.json` 读」。`usesDefaultAgentDir()` 专门用于判断当前是否还在默认目录上（比较 normalized 路径）。

其余路径全是 `getAgentDir()` 的简单派生：`models.json`、`auth.json`、`settings.json`、`tools/`、`bin/`、`prompts/`、`sessions/`、`themes/`、`<app>-debug.log`。另有安装态识别（`detectInstallMethod()`：bun-binary / npm / pnpm / yarn / bun）与自更新命令生成（`getSelfUpdateCommand()`）——这解释了为什么 `pi update` 在 Nix 装的 Pi 上会给出「请用 nix profile upgrade」这类指令，而不是硬试。

<div style="text-align: center;">

![](./img/pi-startup-config.svg)

</div>

<p style="text-align: center;">图 1. 启动时的两件事：`migrations.ts` 五步幂等修补（只认「目标是否存在」），`config.ts` 按包清单与应用名解析出全部路径。</p>

## Corrections

| 常见误述 | 源码事实 |
| :--- | :--- |
| settings 只有 `~/.pi/agent/settings.json` 一处 | 另有项目级 `.pi/settings.json`；两层深合并，project 覆盖 global |
| 未信任项目只是不加载扩展 | project 整层配置都返回 `{}`，包括纯声明性设置 |
| 改一个设置会把整份合并配置写回文件 | 只写改动字段，且在锁内基于当前磁盘内容合并；其他进程的写入不会被冲掉 |
| settings.json 解析失败会中断启动 | 退化为 `{}` 并记录 `SettingsError`，且该 scope 后续禁止写入以防覆盖原始文件 |
| 旧字段迁移会立即改写磁盘 | 读时迁移，直到该 scope 因其他改动触发保存才落盘 |
| `showCacheMissNotices` 仍是当前开关 | v1.10.0 迁移为 `notices.*` 四档，显式设置的子键优先，旧字段被删除 |
| `enableInstallTelemetry` 还能关闭安装上报 | v1.7.0 已移除该设置及相关 getter/setter；`pi-telemetry` 包不受影响 |
| `migrations.ts` 是按版本号走的 schema 迁移 | 没有版本号：五个幂等修补，判据是「目标文件/目录是否存在」，且不可逆（`oauth.json` 改名、`apiKeys` 已删） |
| 迁移失败会提示用户 | 全部 `try` 静默吞错，只在成功时打一行绿字；「没生效」通常表现为日志里什么都没有 |
| 配置目录写死 `~/.pi/agent` | `CONFIG_DIR_NAME` / `APP_NAME` 来自 `package.json` 的 `piConfig`，`--agent-dir` 或 `<APP>_CODING_AGENT_DIR` 可整体改道 |
| 路径常量可以在模块加载时算一次 | 源码明确禁止：`--agent-dir` 在所有模块加载后才生效，缓存会导致「用了 `--agent-dir` 却读到主 profile 的凭证」 |

## Links

- [Pi 枢纽](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)
- [Model Resolution：模型解析与 provider 组合](/docs/CS/AI/LLM/Agent/Product/Pi/ModelResolution.md)
- [Security：项目信任与隔离](/docs/CS/AI/LLM/Agent/Product/Pi/Security.md)
- [Interaction：日常交互](/docs/CS/AI/LLM/Agent/Product/Pi/Interaction.md)
- [Session Runtime：会话运行时与压缩](/docs/CS/AI/LLM/Agent/Product/Pi/SessionRuntime.md)

## References

- [SettingsManager（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/settings-manager.ts)
- [启动修补（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/migrations.ts)
- [路径与安装态（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/config.ts)
- [Settings schema（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/settings-schema.ts)
- [Settings defaults（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/settings-defaults.ts)
- [Pi 设置文档（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/settings.md)
