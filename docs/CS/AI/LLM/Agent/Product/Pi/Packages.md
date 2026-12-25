> 版本基线：v1.10.0（commit `23b38e60`，本地 `E:/Projects/pi-1.10.0`）。本册只讲包管理本身：源解析、落盘布局、按需安装、更新与回滚、资源收集与优先级。扩展怎么写、四层扩展怎么选型，见 [Extensions](/docs/CS/AI/LLM/Agent/Product/Pi/Extensions.md)。

## Introduction

Pi 的能力大半从外面装进来：Skill、Prompt Template、主题、TypeScript 扩展，最终都以「包」的形态出现在 `settings.json` 的 `packages` 里。这套装包机制 4,000 多行（`core/package-manager.ts` 3,032 行 + `package-manager-cli.ts` 1,229 行），却几乎不产生用户可见的界面——它是 Harness 里最安静、也最容易出事故的一层。

三个反直觉点先摆出来：

- **装包时机不是「用户执行 install」，而是「每次加载时解析」**。`resolve()` 会遍历配置里的每个包，盘上没有或版本不满足就现场装；装失败**不阻断启动**，只记一条 `PackageInstallFailure`。
- **peer 依赖是被主动关掉的**。扩展通过 loader 别名拿到 pi 的 API，如果真让 npm 去满足 `@earendil-works/pi-*` 的 peer，就会在包目录里装出一份陈旧副本，之后升级永远被它卡住。
- **`settings.json` 是唯一真相源，磁盘只是投影**。删掉 `~/.pi/agent/npm` 不会让包消失，下次加载会照配置再装一遍；反过来，手工 `npm i` 装进去的东西不算数。

<div style="text-align: center;">

![](./img/pi-packages-install.svg)

</div>

<p style="text-align: center;">图 1. 包管理三段式：一段字符串先被判成 npm / git / local 三型之一，再落到某个 scope 的安装根，最后才谈「包里有什么」——三态收集加六档优先级。</p>

## Three Source Kinds

`parseSource()` 只认三种前缀，判定顺序固定：

| 形态 | 判定 | 关键字段 | 备注 |
| :--- | :--- | :--- | :--- |
| `npm:foo@1.2.3` | 以 `npm:` 开头 | `spec` / `name` / `version` / `range` / `pinned` | `pinned` 由 `isExactNpmVersion()` 判定，写死版本才为真 |
| `git@host:owner/repo#ref` | `parseGitUrl()` 认得 | `host` / `path` / `ref` / `repo` | 带 `ref` 就 `checkout`，不带就跟默认分支 |
| 其余 | 落到 `local` | `path` | **认不出来也当本地路径，不报错** |

```ts
private parseSource(source: string): ParsedSource {
	if (source.startsWith("npm:")) {
		const spec = source.slice("npm:".length).trim();
		const { name, version } = this.parseNpmSpec(spec);
		return { type: "npm", spec, name, version, range: getNpmVersionRange(version), pinned: isExactNpmVersion(version) };
	}
	if (isLocalPath(source)) return { type: "local", path: source };
	const gitParsed = parseGitUrl(source);
	if (gitParsed) return gitParsed;
	return { type: "local", path: source };
}
```

最后那行 `return { type: "local", path: source }` 是刻意的宽松：拼错的包名不会在解析期报错，而是等到「路径不存在」时才发现——报错点因此后移了一步。`local` 类型的安装是空操作，只检查路径存在。

`pinned` 这个字段贯穿全篇：只有它决定一个包要不要参与 `pi update` 的版本比较。`npm:foo`（无版本）不算 pinned，`npm:foo@^1.2.0`（范围）也不算，只有 `npm:foo@1.2.3` 算。

## Where Things Land

三个 scope，三套安装根，路径各自由 `getNpmInstallRoot()` / `getGitInstallRoot()` 现算：

| scope | npm 装到 | git 装到 | 触发 |
| :--- | :--- | :--- | :--- |
| `user` | `<agentDir>/npm/node_modules/<name>` | `<agentDir>/git/<host>/<owner>/<repo>` | `pi install`（默认），`~/.pi/agent/settings.json` |
| `project` | `<cwd>/.pi/npm/node_modules/<name>` | `<cwd>/.pi/git/<host>/<owner>/<repo>` | `pi install -l`，`.pi/settings.json`，**要求项目已信任** |
| `temporary` | `<agentDir>/tmp/extensions/npm/<sha8>/` | `<agentDir>/tmp/extensions/git-<host>/<sha8>/` | `-e <source>`，不写配置 |

两个细节值得单独记住：

- **安装根会被初始化成一个私有 npm 工程**。`ensureNpmProject()` 在根目录写 `{ name: "pi-extensions", private: true }` 的 `package.json`、写一个只忽略自己的 `.gitignore`，并调 `markPathIgnoredByCloudSync()` 让云同步跳过——否则把 `~/.pi` 放进 iCloud/Dropbox 的人会看到几万个 `node_modules` 文件在同步。
- **临时目录的哈希包含 ref**。`getTemporaryDir()` 用 `sha256(prefix-suffix@ref).slice(0, 8)` 做目录名，所以同一个 git 地址的两个 ref 各自有一份 checkout，互不覆盖。

路径还有一道越界防护，任何拼出来的路径都必须落在安装根内：

```ts
private resolveManagedPath(root: string, ...parts: string[]): string {
	const resolvedRoot = resolve(root);
	const resolvedPath = resolve(resolvedRoot, ...parts);
	if (resolvedPath !== resolvedRoot && !resolvedPath.startsWith(`${resolvedRoot}${sep}`)) {
		throw new Error(`Refusing to use path outside package install root: ${resolvedPath}`);
	}
	return resolvedPath;
}
```

这段挡的是 `../..` 型的 git `path`：仓库地址里的 owner/repo 拼进路径后必须仍在 `<root>/git` 之下，否则直接抛错。**注意它只防越界，不防符号链接**——`realpathSync` 只在算 npm 安装根时用过一次，理由见下节。

## Install Time Is Resolve Time

真正的入口不是 `install()`，而是 `resolve()`：每次启动、每次刷新资源，都会跑一遍「配置 → 磁盘 → 收集」。

```ts
const needsInstall =
	!existsSync(installedPath) || !(await this.installedNpmMatchesConfiguredVersion(parsed, installedPath));
```

版本判定用的是 `semver.satisfies(installedVersion, source.range)`；配置里没写版本（无 range）时，只要装了就算满足——所以 `npm:foo` 不会每次启动都重装，想升级得显式 `pi update`。

装失败的处理是这层最重要的设计：

```ts
// A source that cannot be installed (no network, missing package, failing git prepare step)
// must not abort startup. Skip its resources, like offline mode does, and report the failure.
try {
	await this.withProgress("install", resolvedSource, `Installing ${resolvedSource}...`, () =>
		this.installParsedSource(parsed, resolvedScope));
	return true;
} catch (error) {
	installFailures.push({ source: resolvedSource, scope: resolvedScope, message: ... });
	return false;
}
```

失败被降级成 `ResolvedPaths.installFailures` 里的一个条目：这个包的资源全部跳过，其余照常加载，`pi` 仍然能起来。**代价是「装失败」和「没配这个扩展」在资源层看起来一样**，只有把 `installFailures` 打出来的地方（`pi list`、启动诊断）才分得清。

`resolve(onMissing?)` 的回调把决策权交给调用方：

| 返回 | 行为 |
| :--- | :--- |
| `"install"`（默认） | 就地装，装不上记失败 |
| `"skip"` | 跳过这个包，装都不装 |
| `"error"` | 抛异常，整次解析失败 |

非交互场景（`--print`、`json`）通常用 `"skip"`，交互 TUI 会问一次。离线模式（`isOfflineModeEnabled()`）在更前面就把安装挡掉，等价于全 `skip`。

## Temporary Sources Refresh Themselves

`-e` 装的包没有 `pi update` 路径可走（它们不在 `settings.json` 里），所以解析时自己刷：

```ts
// Temporary (-e) sources have no `pi update` path, so refresh unpinned ones on load like
// temporary git sources. Like `pi update`, install `name@latest` for unversioned specs because a bare
// `npm install name` keeps the range already saved in the temporary package.json.
const spec = parsed.version ? parsed.spec : `${parsed.name}@latest`;
```

最后那句是踩过的坑：临时工程的 `package.json` 里已经存了旧 range，直接 `npm install foo` 等于「按旧 range 装」，永远拿不到新版本；必须显式 `foo@latest` 才会越过 range。git 临时源同理，走一次 `fetch` 到远端最新 commit。

刷新失败保留缓存（`catch {}` 静默），因为临时扩展刷不动不该影响这一次会话。

## Peer Dependencies Are Deliberately Broken

装包时的命令行参数按包管理器分三支，全部以「不解析 peer」为核心：

| 包管理器 | 装包参数 | 等价语义 |
| :--- | :--- | :--- |
| npm | `install <specs> --prefix <root> --legacy-peer-deps --no-audit --no-fund` | 不解决 peer，不跑审计建议 |
| bun | `install <specs> --cwd <root> --omit=peer` | 直接不装 peer |
| pnpm | `install <specs> --prefix <root> --config.auto-install-peers=false --config.strict-peer-dependencies=false --config.strict-dep-builds=false` | 三个开关关死 |

原文注释把理由写全了：

```ts
// Extension packages run inside pi and resolve pi APIs through loader aliases/virtual modules.
// Disable peer dependency resolution for managed installs (npm's --legacy-peer-deps, and
// equivalent bun/pnpm settings) so package managers do not install or solve host-provided
// @earendil-works/pi-* peers. Stale auto-installed pi peers can otherwise block updates.
```

推论有三条：① 扩展的 `peerDependencies` 里写 `@earendil-works/pi-coding-agent` 是**声明**，不会被真装；② 因为不装 peer，扩展运行时只能靠 loader 注入的虚拟模块拿到 pi API，`import` 裸名会失败；③ `--no-audit` 也是被逼的——`npm audit fix` 会绕开 `--legacy-peer-deps` 把 peer 装回来，所以干脆不让它给建议。

git 源还要单独再装一次它自己的依赖（`getGitDependencyInstallArgs()`），语义是 `--omit=dev --legacy-peer-deps`：只要运行时依赖，不要 devDependencies，也不要 peer。

一个容易忽略的工程细节：

```ts
// npm writes broken nested package-lock.json paths when --prefix goes through a symlink.
const installRoot = existsSync(root) ? realpathSync(root) : root;
```

`~/.pi` 被 `ln -s` 到别处时，`--prefix` 传符号链接路径会让 npm 写出带错误相对路径的嵌套 lock，下一次安装直接报错。所以真正传给包管理器的永远是解析后的真实路径。

## Update, And What `--force` Means

`pi update` 的选项是有分工的，别记混：

| 选项 | 作用 |
| :--- | :--- |
| 无参数 | 更新配置里所有**非 pinned** 的包 |
| `--extensions` | 只更新扩展包 |
| `--models` | 只更新模型目录（不是包） |
| `--self` | 更新 pi 自身（走安装器，不走包管理器） |
| `--all` | 包 + 模型 + 自身 |
| `--force` | 版本没变也重装（修「装坏了」而不是「有新版」） |
| `-a` / `-na` | 项目信任的批准 / 拒绝，可临时覆盖 |

更新流程对两种源不同：

- **npm**：先 `npm view <spec> version --json` 问注册表最新版，与盘上 `package.json` 的 `version` 比 `semver.gt`；有新版才装。无版本 spec 装的是 `name@latest`（同临时源的理由）。
- **git**：`git fetch` 后比较远端 ref 与本地 `HEAD`；有差异就 `merge`/`checkout`，并在目录里写一个 update marker 记录这次更新。

`checkForAvailableUpdates()` 是 `pi update --check` 与启动提示的后端：它并发（`UPDATE_CHECK_CONCURRENCY = 4`）检查所有非 pinned、非临时、非「自动加载增量」的包，返回 `PackageUpdate[]`。**所有检查都吞异常**——注册表连不上就当「没有更新」，因为一个查不到版本的包不该让整个 update 崩掉。

## Remove And Rollback

`pi remove` 做三件事：删安装目录、删 update marker、**往上清理空父目录**。

```ts
private async removeGit(source: GitSource, scope: SourceScope): Promise<void> {
	const targetDir = this.getGitInstallPath(source, scope);
	rmSync(targetDir, { recursive: true, force: true });
	rmSync(this.getGitUpdateMarkerPath(targetDir), { force: true });
	this.pruneEmptyGitParents(targetDir, this.getGitInstallRoot(scope));
}
```

`pruneEmptyGitParents()` 从 `.../git/host/owner/` 一路往上，遇到空目录就删，删到安装根为止——不这么做，装删几十个 git 包之后 `~/.pi/agent/git/` 里会留下一堆只有一个空 `owner` 目录的骨架。

**git 装失败会整体回滚**：

```ts
} catch (error) {
	rmSync(targetDir, { recursive: true, force: true });
	this.pruneEmptyGitParents(targetDir, gitRoot);
	throw error;
}
```

理由很直接：`git clone` 成功但 `npm install`（装包自身依赖）失败时，目录里是一个「看起来装好了、其实缺依赖」的半成品。下次启动 `existsSync(installedPath)` 会判为已装，于是永远不修。删干净才能让下一次解析重新尝试。

npm 侧没有等价回滚：`npm install` 失败时 node_modules 里可能留下部分包。这是一种取舍——npm 自己维护 lock 与树结构，外部强行删目录容易把后续安装搞得更乱。

## Settings Are The Source Of Truth

`settings.json` 的 `packages` 有两种写法，解析时都要认：

```jsonc
{
  "packages": [
    "npm:some-extension",                       // 字符串：全量加载
    { "source": "npm:big-suite",                // 对象：带 filter
      "autoload": false,
      "skills": ["skills/review.md", "!skills/legacy/**"] }
  ]
}
```

字符串即「按包自己的 manifest 或约定目录全量收」；对象多了 `autoload` 与四类资源各自的 pattern 数组。`listConfiguredPackages()` 里的 `filtered` 字段就是「这条是对象还是字符串」。

项目级与用户级同名时，**项目级赢**：`dedupePackages()` 按包身份去重，先收项目、再收用户，重复的丢掉后者。写入侧也是一对一——`addSourceToSettings()` 会先按「匹配键」找是否已存在（`packageSourcesMatch()`），存在就原地替换而不是追加，避免同一条配置写两遍。

`install` 与 `installAndPersist` 是两个动作，命令行用的是后者：先装，装成功才写配置。**装载失败不会留下一条指向空文件的配置**。

## Resource Collection

装好之后才谈「这个包里有什么」。收集按三态走，优先级从高到低：

1. **`package.json` 的 `pi` 字段**（`readPiManifest()`）：`extensions` / `skills` / `prompts` / `themes` / `changelogPath`。有就按它列出的条目收，不再看目录。
2. **约定目录**：包根下的 `extensions/` `skills/` `prompts/` `themes/`，四个都存在就全量收，默认全启用。
3. **`settings.json` 的 filter**：一旦配置了 filter，就只听 filter 的，manifest 与约定目录都退居其次。

filter 的三种形态容易混，这里拆开：

| 配置 | 语义 |
| :--- | :--- |
| `autoload: false` + 空 patterns | 该类型**全部关掉**（`applyPackageDeltaFilter` 直接 return，一条资源都不入） |
| `autoload: false` + patterns | 只收 patterns 命中的，命中即启用（增量开） |
| `autoload` 缺省 + patterns 且为空数组 | 该类型全部收进来但**标为禁用**（`applyPackageFilter` 显式全关） |
| `autoload` 缺省 + patterns 非空 | 白名单：命中启用，未命中禁用 |

条目的写法支持三种前缀：裸路径 / glob 是「包含」，`!` 是排除，`+` `-` 是显式覆盖。`applyPatterns()` 与 `applyAutoloadDisabledPatterns()` 是两套实现，前者算「最终启用集合」，后者算「逐文件启用状态」——差别的来源就是上面那个「收进来但禁用」的第四行。

收集完还要解决同名冲突。`resourcePrecedenceRank()` 给每条资源算一个 rank，**小者先赢**：

| rank | 来源 |
| :--- | :--- |
| 0 | 项目 + `settings.json` 里点名 |
| 1 | 项目 + 自动发现 |
| 2 | 用户 + `settings.json` 里点名 |
| 3 | 用户 + 自动发现 |
| 4 | 包里的资源 |
| 5 | 内置扩展（`builtin:`） |

```ts
function resourcePrecedenceRank(m: PathMetadata): number {
	// Built-in extensions load after file and package extensions, whichever scope enables them.
	if (m.source === "builtin") return 5;
	if (m.origin === "package") return 4;
	const scopeBase = m.scope === "project" ? 0 : 2;
	return scopeBase + (m.source === "local" ? 0 : 1);
}
```

结论一句话：**装再多包，也压不过项目里手写的同名文件**。这也是为什么「包里的扩展不生效」十有八九是被项目里的同名资源挡住了，而不是装失败——两者的表现都是「没反应」，只有 `installFailures` 与 rank 两张表能分开。

## Trust Gate

项目级装包要过信任闸：`assertProjectTrustedForScope("project")` 在四处被调用（npm 根、git 根、baseDir、install/remove 入口）。未信任时直接抛错，而不是静默跳过。

这道闸的位置说明设计意图：**读**项目级资源（已存在的 `.pi/extensions`）可以宽松——有信任检查兜在 loader 那一层；但**写**项目级目录（往 `.pi/npm` 里装东西）必须显式可信，否则 clone 一个陌生仓库、`pi` 一启动就会往你打开的目录里写 `node_modules` 并执行 `postinstall` 之外的 prepare 逻辑。信任模型本身见 [Security](/docs/CS/AI/LLM/Agent/Product/Pi/Security.md)。

## The Installer's Own Lock

`packages/coding-agent/install-lock/` 不是运行时的东西，是**安装器与更新器**的锁文件根：

```json
{
	"name": "@earendil-works/pi-coding-agent-install",
	"version": "1.10.0",
	"private": true,
	"description": "Lockfile root used by the Pi installer and updater.",
	"dependencies": { "@earendil-works/pi-coding-agent": "1.10.0" },
	"overrides": { "protobufjs": "7.6.6" }
}
```

`install.sh` / `install.ps1` 在这个目录里 `npm ci`，把 pi 自己和它的传递依赖全部钉死；`overrides` 用来压掉某条间接依赖的已知问题版本。`pi update --self` 走的是同一份 lock，所以「脚本安装的 pi」升级后依赖树仍然可复现。npm 直装的路径不受它管——这就是官方文档反复推荐脚本安装的原因。

## Not Verified

- 三种包管理器（npm / bun / pnpm）的实际行为只按源码参数推断，**没有逐个跑过安装**；尤其 pnpm 的三个 `--config.*` 开关在 pnpm 9/10 上的确切语义可能不同。
- `pi update --self` 与安装器脚本的交互只读了 `install-lock` 的声明，没验证「脚本装的 pi + npm 装的包」混用时的升级路径。
- Windows 上 `git clone` 到 `~/.pi/agent/git/<host>/<owner>/<repo>` 的长路径行为未验证。

## Links

- [Extensions](/docs/CS/AI/LLM/Agent/Product/Pi/Extensions.md) — 四层扩展的选型与写法
- [Configuration](/docs/CS/AI/LLM/Agent/Product/Pi/Configuration.md) — `settings.json` 双层结构与持久化
- [Security](/docs/CS/AI/LLM/Agent/Product/Pi/Security.md) — project trust 的判定链
- [Events](/docs/CS/AI/LLM/Agent/Product/Pi/Events.md) — 扩展能挂的钩子
- [Pi](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md) — 12 个包的分层

## References

- [core/package-manager.ts (v1.10.0)](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/package-manager.ts)
- [package-manager-cli.ts (v1.10.0)](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/package-manager-cli.ts)
- [core/pi-manifest.ts (v1.10.0)](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/pi-manifest.ts)
- [install-lock/package.json (v1.10.0)](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/install-lock/package.json)
- [Pi package gallery](https://pi.dev/packages)
