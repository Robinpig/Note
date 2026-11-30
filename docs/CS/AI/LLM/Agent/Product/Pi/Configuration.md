# Pi Configuration

## Introduction

Pi 的设置不是「一个 JSON 文件读进来」这么简单。`coding-agent` 的 `SettingsManager` 把配置拆成 **global**（用户目录）与 **project**（仓库内 `.pi/`）两层，project 层只有在项目被信任时才生效；运行时合并两者的结果供全局读取，写回时却只把「本次确实改过的字段」在文件锁内合并回磁盘。这套设计同时解决了三件事：仓库级覆盖、未信任目录不加载可执行配置、多进程同时写 settings 不互相覆盖。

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

## Corrections

| 常见误述 | 源码事实 |
| :--- | :--- |
| settings 只有 `~/.pi/agent/settings.json` 一处 | 另有项目级 `.pi/settings.json`；两层深合并，project 覆盖 global |
| 未信任项目只是不加载扩展 | project 整层配置都返回 `{}`，包括纯声明性设置 |
| 改一个设置会把整份合并配置写回文件 | 只写改动字段，且在锁内基于当前磁盘内容合并；其他进程的写入不会被冲掉 |
| settings.json 解析失败会中断启动 | 退化为 `{}` 并记录 `SettingsError`，且该 scope 后续禁止写入以防覆盖原始文件 |
| 旧字段迁移会立即改写磁盘 | 读时迁移，直到该 scope 因其他改动触发保存才落盘 |

## Links

- [Pi 枢纽](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)
- [Model Resolution：模型解析与 provider 组合](/docs/CS/AI/LLM/Agent/Product/Pi/ModelResolution.md)
- [Security：项目信任与隔离](/docs/CS/AI/LLM/Agent/Product/Pi/Security.md)
- [Interaction：日常交互](/docs/CS/AI/LLM/Agent/Product/Pi/Interaction.md)
- [Session Runtime：会话运行时与压缩](/docs/CS/AI/LLM/Agent/Product/Pi/SessionRuntime.md)

## References

- [SettingsManager（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/coding-agent/src/core/settings-manager.ts)
- [Settings schema（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/coding-agent/src/core/settings-schema.ts)
- [Settings defaults（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/coding-agent/src/core/settings-defaults.ts)
- [Pi 设置文档（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/coding-agent/docs/settings.md)
