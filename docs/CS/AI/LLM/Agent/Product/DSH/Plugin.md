## Introduction

> [!NOTE]
>
> 版本基线：**v0.2.2-rc.3**（tag `dsh-v0.2.2-rc.3`，commit `38a6a5c`，2026-11-13 发布）。本页源码片段逐字取自该 tag，结论只对该版本成立。

Cordis 回答"一个插件怎么被装上又拆掉"，本页回答上面一层：**一整个应用怎么由插件拼出来，又怎么在不重启的前提下换掉其中一块**。

多数人把"插件系统"想象成一个注册表加一个加载函数。DSH 的插件机制不止于此——它是一条从配置文件到运行中 Fiber 的完整流水线，还要解决三个更棘手的问题：

1. **一堆插件怎么被找到并按序装配？** —— Bundle / Profile / Patch 四层配置叠成一棵 entry 树，`applyEntryPatches` 逐键覆盖，`EntryGroup.update` 按 id 对账增删。
2. **装上去之后怎么安全替换？** —— 三类变化走三条路径：volatile 字段原地改引用、普通 config 走 epoch 卸载重建、代码文件走 HMR 双缓存重 import。
3. **谁有权写回配置，冲突了听谁的？** —— 运行时改树写入 journal，patch-owned 的键回写 patch、file-owned 的回写文件；文件与运行时同时改，文件胜出。

一句话主张：**插件是定义，entry 是配置中的槽位，Fiber 是槽位里跑起来的实例**；整个应用 = 一棵可寻址、可替换、可持久化的 entry 树，换实现不需要改调用方。

读完本页，你应该能回答：为什么"一切皆插件"却不能卸掉 Cordis 本身？为什么 `inject` 是顺序而不是权限？为什么改一个 config 键却要重述整段？为什么 HMR 失败能让进程回到原样？

![插件生命周期 · 从 apply 到 fiber](img/plugin-apply-lifecycle.svg)

## Source Map: What Actually Implements a Plugin

*这一章先给出地图：插件机制分散在 Cordis 与四个 vendor 包里，认清边界才知道去哪查问题。*

| 层 | 源码位置 | 职责 |
| --- | --- | --- |
| 插件原语 | `vendor/cordis/src/registry.ts` | 三种形态归一、callback 身份、启动 Fiber |
| 依赖机制 | `vendor/cordis/src/registry.ts` 的 `Inject` | 依赖声明、`@Inject` 装饰器、`Inject.resolve` |
| 装配树 | `vendor/loader/src/config/{entry,tree,group}.ts` | Entry / EntryTree / EntryGroup 的增删改查 |
| 隔离 | `vendor/loader/src/config/isolate.ts` | `isolate` / `intercept` 的 symbol realm |
| 模块解析 | `vendor/loader/src/{index,internal,resolve}.ts` | ESM/CJS import、Node internal loader、项目级 resolver |
| Patch | `vendor/include/src/{patch,journal}.ts` | 逐键覆盖、PatchIndex 归属、journal 三方对账 |
| 持久化 | `vendor/include/src/index.ts` | YAML/JSON 读写、脏读脏写循环、文件监听 |
| 热更新 | `vendor/hmr/src/index.ts` | accepted/declined 分类、双缓存清与回滚 |
| Profile | `packages/boot/app-boot/src/profile.ts` | Bundle / Profile / Patch 分层叠加 |

> 记忆锚点：插件的"生老病死"归 Cordis，`vendor/loader` 管"树怎么摆"，`vendor/include` 管"树怎么存"，`vendor/hmr` 管"代码变了怎么换"。

![插件装配流水线 · 从配置到树](img/plugin-assembly-pipeline.svg)

## What Is a Plugin: Three Shapes, One Identity

*这一章回答：写一个插件到底有几种写法，框架凭什么认出它是插件。*

插件是一个导出 `apply` 函数的 TypeScript 模块。框架加载时调用 `apply`，传入 `ctx`，通过 `ctx` 注册能力——这就是完整的插件配置：

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'hello-plugin'

export function apply(ctx: Context) {
  console.log('[hello-plugin] plugin loaded!')
}
```

Cordis 支持三种形态，由 `RegistryService.resolve()` 收敛成一个可执行的 callback（`vendor/cordis/src/registry.ts`）：

```ts
  resolve(plugin: Plugin): Function | undefined {
    // plugin.apply may throw
    try {
      if (typeof plugin === 'function') return plugin
      if (isApplicable(plugin)) return plugin.apply
    } catch {}
  }
```

`isApplicable` 就是 `typeof object === 'object' && typeof object.apply === 'function'`。三种形态与身份的关系：

| 形态 | 写法 | resolve 结果 |
| --- | --- | --- |
| 函数 | `export function apply(ctx, config)` | 函数本身 |
| 类 | `export default class MyService extends Service` | 构造函数（class 也是 function） |
| 对象 | `export default { name, inject, apply }` | `apply` 方法 |

**callback 是身份，不是 name**。`plugin()` 用 callback 作 `_internal` 的 Map key，同名插件只要 callback 不同就是两个 runtime；同名 callback 的多次 `ctx.plugin()` 共享一个 runtime、各自一个 Fiber：

```ts
  plugin(plugin: Plugin, config?: any, getOuterStack = buildOuterStack()) {
    // check if it's a valid plugin
    const callback = this.resolve(plugin)
    if (!callback) throw new Error('invalid plugin, expect function or object with an "apply" method, received ' + typeof plugin)
    this.ctx.fiber.assertActive()

    let runtime = this._internal.get(callback)
    if (!runtime) {
      let name = plugin.name
      if (name === 'apply') name = undefined
      runtime = { name, callback, fibers: new DisposableList(), Config: plugin.Config }
      this._internal.set(callback, runtime)
    }

    const fiber = new Fiber(this.ctx, config, Inject.resolve(plugin.inject), runtime, getOuterStack)
    const wrapped = Object.create(fiber) as Fiber & PromiseLike<Fiber>
    wrapped.then = (onFulfilled, onRejected) => {
      return fiber.await().then(onFulfilled, onRejected)
    }
    return wrapped
  }
```

返回值是 thenable 的 Fiber：`await ctx.plugin(...)` 才等待启动完成（`wrapped.then` 委托 `fiber.await()`）。

### Export Normalization: Why `unwrapExports` Exists

模块被 import 后，loader 先做一次 export 归一（`vendor/loader/src/index.ts`）：

```ts
  unwrapExports(exports: any) {
    if (isNullable(exports)) return exports
    exports = exports.default ?? exports
    // https://github.com/evanw/esbuild/issues/2623
    // https://esbuild.github.io/content-types/#default-interop
    if (!exports.__esModule) return exports
    return exports.default ?? exports
  }
```

这是 esbuild default-interop 的历史包袱：一个 `export default { apply }` 经 CJS/ESM 互操作后可能套两层 `default`。`unwrapExports` 把 ESM/CJS 两种导出形状统一成插件对象；`cordis:` 前缀的内建插件（如 `cordis:group`）则绕过 import，直接从 `loader.builtins` 取。

## Lifecycle: apply Only Registers, Fiber Owns Cleanup

*这一章回答：插件注册的监听、工具、定时器谁来回收，为什么不需要手写 `removeListener`。*

通过 `ctx` 注册的一切（事件监听、工具、定时器）在插件卸载时**自动清理**；需要手动管理生命周期的资源（网络连接、文件句柄）用 `ctx.effect()`，setup 与 cleanup 写在同一个 effect 里：

```ts
export function apply(ctx: Context) {
  ctx.effect(() => {
    const timer = setInterval(() => console.log('heartbeat'), 5000)
    return () => clearInterval(timer) // 插件卸载时执行
  })
}
```

真实例子——存储插件登记可撤销的 backend 注册：

```ts
export const inject = ["storage"]

export function apply(ctx, config) {
  const backend = new JsonStorageBackend(config.root)

  ctx.effect(() => {
    const unregister = ctx.storage.backend.register("json", backend)
    return async () => {
      unregister()
      await backend.close()
    }
  })

  ctx.provide("storageBackend:json", backend)
}
```

`provide` 返回的 disposer 已是 fiber effect 的 wrapper：不调用，fiber 卸载照样逆序回收；调用了也是幂等触发同一个 dispose。这就是"先问如何撤销，再问如何注册"——fiber 是唯一所有权边界，卸载 = 逆序执行其账号下所有 effect 的 disposer。**但可逆 ≠ 事务**：已发出的网络消息、写过的共享文件不回滚。

### Tool Registration Contract

工具插件的 effect 模式没变，但注册契约在 rc.3 已收紧。`register()` 在注册时校验 `output`，缺了直接抛错，返回的是 disposer（`packages/core/tools/src/index.ts`）：

```ts
  register(definition: ToolDefinition, options: ToolRegistrationOptions = {}): () => void {
    const name = definition.name
    const output = (definition as Partial<ToolDefinition>).output
    if (output === undefined || typeof output !== 'object'
      || typeof output.render !== 'function'
      || (output.presentationMeta !== undefined && typeof output.presentationMeta !== 'function')) {
      throw new TypeError(`tool "${name}" must declare output { schema, render, presentationMeta? }`)
    }
    assertSupportedJsonSchema(output.schema)
    const timeoutMs = definition.timeoutMs
    if (timeoutMs !== undefined
      && (!Number.isFinite(timeoutMs) || timeoutMs <= 0)) {
      throw new TypeError(`tool "${name}" timeoutMs must be a positive finite number`)
    }
```

`ToolOutputDefinition` 要求 `schema` 与纯函数 `render(args, value)`，`presentationMeta` 可选（`packages/core/tools/src/contracts.ts`）。合法写法：

```ts
export const name = 'my-tool-plugin'
export const inject = ['tools']

export function apply(ctx: Context) {
  ctx.effect(() => ctx.tools.register({
    name: 'run_my_command',
    description: 'Runs my custom build command',
    parameters: { type: 'object', properties: { target: { type: 'string' } }, required: ['target'] },
    output: {
      schema: { type: 'object', properties: { target: { type: 'string' } } },
      render: (_args, value) => [{ type: 'text', text: JSON.stringify(value) }],
    },
    timeoutMs: 120000,
    execute: async (args, exec) => {
      // 必须观察 exec.signal；引擎不会硬杀忽略信号的实现
      return { target: args.target, aborted: exec.signal.aborted }
    },
  }))
}
```

这里没有沿用旧示例里的 `ctx.shell.bash(...)`：shell 调用要经 `ctx.shell` 的 seam 与沙箱边界，见 [DSH Subprocess](/docs/CS/AI/LLM/Agent/Product/DSH/Subprocess.md)。

## inject: Ordering, Not Permission

*这一章回答：依赖声明到底保证了什么，不声明 `fs` 是否就没有文件访问权。*

需要其他服务（如 `tools`、`llm`、`fs`）时声明 `inject`，框架确保依赖服务就绪后才加载插件：

```ts
export const name = 'my-tool-plugin'
export const inject = ['tools']

export function apply(ctx: Context) {
  ctx.tools.register(/* ... */) // ctx.tools 已就绪
}
```

`Inject.resolve()` 把数组、对象、继承链三种声明归一成 `服务名 → intercept 配置` 的 map（`vendor/cordis/src/registry.ts`）：

```ts
  export function resolve(inject: Inject | null | undefined, result: Dict = Object.create(null)) {
    if (!inject) return result
    if (Array.isArray(inject)) {
      for (const name of inject) {
        result[name] = null
      }
    } else if (Reflect.has(inject, symbols.checkProto)) {
      Object.assign(result, resolve(Object.getPrototypeOf(inject)))
      for (const name of Object.keys(inject)) {
        result[name] = inject[name] ?? null
      }
    } else {
      for (const name of Object.keys(inject)) {
        result[name] = inject[name] ?? null
      }
    }
    return result
  }
```

`checkProto` 分支服务于 `@Inject` 类装饰器：子类 `inject` 对象的原型指向父类，解析时先递归合并父类依赖——装饰器的依赖是累积的，不会覆盖父类。方法装饰器则把调用包成 `ctx.inject()`，延迟到服务就绪才执行。

**依赖约束 ≠ 权限控制**：原生 JS 插件仍在宿主进程执行，未注入 `fs` 不代表 OS 层失去文件访问。`inject` 只控制启动顺序和依赖解析时机；安全边界只能由沙箱提供。

## Assembly: Four Layers Become One Entry Tree

*这一章回答：进程启动时，散落在 npm 包、profile 目录和命令行里的配置，怎么变成一棵能挂载的树。*

三层配置概念决定了插件如何被装配（`packages/boot/app-boot/src/profile.ts`）：

- **Bundle**：npm 包，manifest 声明 `"dsh": { "bundle": { "patch": "./cordis.patch.yml" } }`，分发一组 patch 片段与插件代码
- **Profile**：`$DSH_HOME/profiles/<name>` 目录，`dsh.profile.bundles` 决定按什么顺序堆叠哪些 Bundle（内置 `web` 与 `headless`）
- **Patch**：替换或插入配置条目，用于用户配置和命令行覆盖

`composeEntries()` 从空数组起，把各层 patch 依次叠成最终 entry list：

```ts
export function composeEntries(
  layers: readonly PatchOptions[][], warn: (message: string) => void = () => {},
): EntryOptions[] {
  return applyEntryPatches([], structuredClone(layers.flat()), (message: string, ...args: unknown[]) => {
    let index = 0
    warn(message.replace(/%C/g, () => JSON.stringify(args[index++])))
  })
}
```

Loader 的叠加顺序：

```
空 entry list
→ Profile 声明的 Bundle（每个 bundle 的 patch 按声明顺序）
→ Profile 自身 cordis.patch.yml
→ Harness home 下的 patch
→ 命令行 --patch
→ （关 telemetry 时）launcher 叠加 override
```

Bundle 解析是**双锚点**：先从 dsh 安装目录解析，再从 profile 目录解析。这保证 `@deepseek-ai/dsh-base` 这类内置 bundle 永远来自运行中的同一份安装，而不是 profile 里的同名副本。profile 自己的 `node_modules` 用 hoisted linker，让外部插件共享安装里唯一的 cordis 实例——避免"两份 cordis、两套 Fiber"导致服务对不上。

### Patch Semantics: Key-Level Overlay, Not Whole-Block Replace

`applyPatches()` 先 `structuredClone` 整棵树，再按 id 定位目标，**逐键覆盖**（`vendor/include/src/patch.ts`）：

```ts
    const target = entryMap.get(id)
    if (!target) {
      warn('patch: entry %C not found', id)
      continue
    }

    if (name && name !== target.name) {
      warn('patch: name mismatch for %C (expected %C, got %C), skipping', id, target.name, name)
      continue
    }

    for (const [key, value] of Object.entries(overrides)) {
      if (key === 'id') continue
      target[key] = value
    }
```

准确说法是：**entry 的字段是键级覆盖，`config` 这个键的值整体替换**。所以覆盖一个配置键要重述整段 config——因为 `config` 作为一个整体被赋值，而不是深合并。代价换来的是确定性：数组、表达式、删除语义都不用发明合并规则；`name` 还充当拼写校验，写错就跳过并告警，避免悄悄挂错对象。

`insert` 分支可带 id 把条目插进指定 group：`- insert: { id: <group-id>, ... }`；没有 id 就追加到根。patch 路径必须是绝对路径；patch 文件只贡献配置，不改变 loader 解析模块路径的 profile 目录。

### EntryGroup.update: Reconcile by id

树侧收到新 entry list 后，`EntryGroup.update()` 按 id 做增量对账（`vendor/loader/src/config/group.ts`）：

```ts
  async update(config: EntryOptions[]) {
    const oldConfig = this.data as EntryOptions[]
    this.data = config
    const oldMap = Object.fromEntries(oldConfig.map(options => [options.id, options]))
    const newMap = Object.fromEntries(config.map(options => [options.id ?? Symbol('anonymous'), options]))

    // update inner plugins
    const ids = Reflect.ownKeys({ ...oldMap, ...newMap }) as string[]
    await Promise.all(ids.map(async (id) => {
      if (newMap[id]) {
        await this.create(newMap[id]).catch((error) => {
          this.ctx.logger.error(error)
        })
      } else {
        this.remove(id)
      }
    }))
  }
```

`Promise.all` 并发启动所有条目，单个失败只记日志、不影响其他条目；消失的 id 走 `remove`。`remove` 有个关键顺序：

```ts
  remove(id: string, isDispose = false) {
    const entry = this.tree.store[id]
    if (!entry || entry.parent !== this) return
    // Unregister before disposal so Loader can distinguish removal from self-disposal.
    delete this.tree.store[id]
    entry.fiber?.dispose()
    if (!isDispose) {
      this.unlink(entry.options)
    }
    this.context.emit('loader/partial-dispose', entry, entry.options, false)
  }
```

**先从 store 注销、再 dispose**，是为了让 Loader 在 `internal/plugin` 自销毁事件里区分"插件自己调用 `ctx.fiber.dispose()`"和"loader 主动删除"——前者应写回 `disabled: true`，后者不应。Loader 用八个 case 逐层排除（Fiber 刚创建、未被 loader 跟踪、子插件、HMR 正在替换、整棵树在卸载、父级在卸载、已被 loader 注销、entry 已 disabled），只有真正的自销毁落到写回分支（`vendor/loader/src/index.ts`）。

### Entry.init: From Config to Running Fiber

每个 entry 持有一个扩展出来的 Context（带 `Entry.key` 标记），`id` 会拼接父树路径形成全局地址。`_init()` 把配置槽位变成活实例（`vendor/loader/src/config/entry.ts`）：

```ts
  private async _init() {
    let moduleNamespace: unknown
    try {
      moduleNamespace = await this.parent.tree.import(this.options.name, this.getOuterStack)
    } catch (error) {
      this.ctx.logger.error(error)
      return
    }
    const plugin = this.loader.unwrapExports(moduleNamespace)
    await this._patchContext([])
    this.loader.showLog(this, 'apply')
    this.fiber = this.ctx.registry.plugin(plugin, this.options.config, this.getOuterStack)
    this.moduleNamespace = moduleNamespace
  }
```

`_initTask` 去重并发的 init 调用；`await fiber` 后 `reflect.notify(['loader'])` 唤醒等待 loader 的插件。`Loader.Intercept.await` 决定依赖 loader 的插件是否要等所有 entry 加载完——这就是"配置即装配"的运行时兑现：整棵树起来之前，下游保持 PENDING。

模块解析有三条路（`vendor/loader/src/config/tree.ts`）：`cordis:` 走内建表；Node internal loader 可用时走 `internal.import`（支持缓存清理与 HMR）；否则相对路径用 `new URL(name, baseUrl)`，裸包名经 `createResolve()` 在项目包作用域里生成 `.cordis/resolve.mjs` helper，用 `import.meta.resolve` 解析。`ModuleLoader.fromInternal()` 按 API 形状（有 `getOrCreateModuleJob` 即 v2，有 `getModuleJobForImport` 即 v1）分类，而不是按 Node 版本号——避免把 24.0–24.11 误判成 v2。

## isolate: Swap Implementations Without Copying the Tree

*这一章回答：给每个会话私有文件系统时，为什么要复制符号而不是复制插件。*

`isolate` 用 label 映射成带后缀的 symbol（`vendor/loader/src/config/isolate.ts`）：

```ts
  access(key: string, create = false) {
    if (create) {
      return this.store[key] ??= Symbol(`${key}${this.suffix}`)
    } else {
      return this.store[key] ?? Symbol(`${key}${this.suffix}`)
    }
  }
```

`LocalRealm` 的后缀是 `#<entry-id>`，每个 entry 私有；`GlobalRealm` 的后缀是 `@<label>`，同名 label 的 entry 共享。`loader/patch-context`  waterfall 里分七步处理隔离变化：生成新 isolate map → 计算 symbol diff → 设置新原型 → reload fiber → 把 provider 实现搬到新 symbol → `reflect.notify` 定向刷新依赖者 → 清理 delimiter。垃圾收集在 `partial-dispose` 时按 label 扫描所有 entry，没人引用就删 realm。

典型组合是 `agent.cordis.yml` 里的三角色模式：

```yaml
- id: filesystem
  name: cordis:group
  group: true

  # 为这棵子树创建私有的 fs service realm
  isolate:
    fs: true

  config:
    # Consumer：tools 或当前 realm 的 fs 缺失时，Fiber 保持 PENDING
    - id: editor
      name: '@deepseek-ai/dsh-tool-str-replace-editor'
      inject: [tools, fs]
      config:
        maxOutputChars: 16000

    # Provider：在上面的私有 realm 中发布 ctx.fs
    - id: fs-provider
      name: '@deepseek-ai/dsh-fs-local'
      config:
        cwd: !!js process.env.DSH_CWD ?? process.cwd()
```

**Service Definition**（`ctx.fs` 的稳定协议）→ **Provider**（`dsh-fs-local` 的实现）→ **Consumer**（`dsh-tool-str-replace-editor` 把能力变成模型可见工具）。底层从本机文件系统换成沙箱时，模型工具和 Agent Loop 都不用变——因为 Consumer 只认 symbol 背后的协议。

`!!js` 表达式是 YAML 里的可执行节点，在 `internal/config` 阶段由 `interpolate()` 对 loader context 求值（`vendor/loader/src/config/utils.ts`）：

```ts
export function interpolate(ctx: object, value: any) {
  if (isJsExpr(value)) {
    return evaluate(ctx, value.__jsExpr)
  } else if (!value || typeof value !== 'object') {
    return value
  } else if (Array.isArray(value)) {
    return value.map(item => interpolate(ctx, item))
  } else {
    return valueMap(value, item => interpolate(ctx, item))
  }
}
```

注意 `evaluate` 用 `new Function` + `with (ctx) eval(expr)`——表达式在 loader context 作用域里执行，写的是 JS 而非受限 DSL。

![插件更新决策 · volatile / 配置 / 代码](img/plugin-update-decision.svg)

## Update: Three Paths for Three Kinds of Change

*这一章回答：改一个值、换一段配置、改一行代码，分别走什么路径，代价多大。*

### Path 1 — volatile-only: Commit Into the Running Fiber

`Entry.update()` 比对新旧 options，只有 `config` 一个键变化、Fiber 处于 ACTIVE、上下文原型未变、且差异全是 schema 标记的 volatile 字段时，走轻量路径（`vendor/loader/src/config/entry.ts`）：

```ts
    if (this.fiber?.uid) {
      const changes = Object.keys({ ...this.options, ...legacy })
        .filter(key => !deepEqual(this.options[key], legacy[key], key === 'config'))
      // Only an active fiber in an unchanged context takes volatile-only config changes without a remount.
      const volatileOnly = changes.length === 1 && changes[0] === 'config'
        && this.fiber.state === FiberState.ACTIVE && Object.getPrototypeOf(this.ctx) === this.parent.ctx
        && equalExceptVolatile(legacy.config, this.options.config, this.fiber.runtime?.Config)
      if (volatileOnly) this.fiber.rawConfig = this.options.config
      const pending = volatileOnly && this._commitVolatile() ? [] : changes
      if (!pending.length && !force) return
```

`_commitVolatile()` 解析新 config、对比有效值：`resolveConfig` 抛错就记警告并保持运行中的引用不变；普通值也变了就退化成常规更新；只有 volatile 引用变化时才 `updateVolatile` 逐路径写入，并向该 Fiber 发 `loader/volatile-update`（监听器抛错不影响已提交的值）。`equalExceptVolatile()` 用 schema 的 `meta.volatile` 标记判定（`vendor/loader/src/config/diff.ts`）——volatile 字段天生不参与"是否需要重启"的比较。

### Path 2 — ordinary config: epoch Rebuild

普通 config 变化（或依赖、隔离变化）走 `_patchContext(pending)`：`fiber.update(config, true)` 触发 epoch 变化 → 依赖图刷新 → 按 Cordis 的双向屏障先卸载 consumer、再重建 provider → `reflect.notify`。这一层机制在 [Cordis](/docs/CS/AI/LLM/Agent/Product/DSH/Cordis.md) 的 epoch 章节讲透，本页只强调触发点：**entry 的 `patch-context` waterfall 是配置变更进入依赖图的唯一入口**，插件可以在这里拦截或改写上下文。

### Path 3 — code change: HMR with Rollback

`vendor/hmr` 用 Chokidar 监听文件，先把变化文件分成 accepted（应重载）与 declined（不应重载）：直接改的 stashed 文件是 accepted；external（CLI worker 入口的依赖树）是 declined；一个文件只要有一个 accepted 下游就 accepted，全部下游 declined 就 declined（`vendor/hmr/src/index.ts`）。

重载前**先备份再清空两套缓存**——ESM `loadCache` 与 CJS `Module._cache`（Node 24 里经 `import()` 加载的 CJS 同时出现在两套缓存，只清一套会读到陈旧模块）。用 `Map.prototype.delete.call` 而不是 `.delete()`，因为 Node 24 的 `LoadCache.delete` 只把 type 槽设为 undefined，不真正移除条目。失败则回滚：

```ts
    const rollback = () => {
      for (const filename in esmBackup) {
        Map.prototype.set.call(this.internal.loadCache, filename, esmBackup[filename])
      }
      for (const filepath in cjsBackup) {
        require.cache[filepath] = cjsBackup[filepath]
      }
    }
```

主循环里：先 `registry.delete(oldPlugin)` 卸载旧插件，再用新导出的 plugin 按原 `rawConfig` 重建 fiber 并恢复 `entry` 归属；任何一步抛错就回滚缓存、重新注册旧插件，进程回到原样。这正是"可逆注册"在热更新场景的价值——**失败恢复靠的是能重建，不是靠事务回滚**。

## Persistence: Journal, Three-Way Reconcile, File Wins

*这一章回答：运行时改的配置怎么落盘，文件被外部编辑器改了怎么办。*

`Include extends EntryTree`，把 entry 树持久化到 YAML/JSON。树侧每次变更经 `commit()` 写入 journal（`vendor/include/src/index.ts`）：

```ts
  commit(change: EntryChange) {
    this.context.emit('loader/config-update')
    const parent = change.group === this.root ? null : change.group.ctx.fiber.entry!.options.id
    record(this.journal, change, parent)
    this.dirtyWrite = true
    this._drain()
  }
```

journal 按 entry id 记 remove / upsert，多次变更用 `mergeRecords` 折叠——创建后又删除的 entry 不留痕迹。读写用一个串行 `_loop`：`dirtyRead` 触发重读文件，`dirtyWrite` 触发写回；文件在写入前被别人改了，就先读再合并，不覆盖外部修改。半写文件在编辑过程中是常态，所以读失败只记警告、不立刻写回。

写回时用 `PatchIndex` 判断每个键的归属：patch-owned 的键写进对应 patch（last-wins），insert 进来的整条写进 insert 列表，file-owned 的写进文件。三方对账 `reconcile()` 处理文件与运行时同时修改（`vendor/include/src/journal.ts`）：

```ts
      const bv = b?.options[key]
      const tv = t.options[key]
      if (deepEqual(bv, tv) || deepEqual(tv, record.changes[key])) continue
      conflicts.push({ id, reason: `key "${key}" modified both in file and at runtime` })
      delete record.changes[key]
```

**文件胜出**：冲突键从 journal 里丢弃，树跟随文件，并记录一条 error 日志。写入用临时文件 + `rename` 原子替换；Windows 上杀毒软件短暂持有文件导致 rename 失败时，做有界重试（`EACCES`/`EPERM`/`EBUSY`）。

## Development Workflow: From Zero to Loaded Plugin

1. **克隆源码** + `pnpm install`（参见 [Installation](/docs/CS/AI/LLM/Agent/Product/DSH/DSH.md?id=installation)）
2. **创建插件模块**：TypeScript 文件，导出 `name`、可选的 `inject` 和 `apply`
3. **在 `apply` 中实现功能**：用 `ctx.effect()` 管理资源生命周期
4. **创建 patch YAML**：`- insert:` 条目引用插件路径（绝对路径）
5. **启动验证**：`pnpm dsh web --patch <your-patch.yml>`，看终端输出
6. **dump-config 排障**：`dsh --dump-config` 查看最终的插件配置树

Web UI 覆盖层的最小例子（`scratch-plugin/cordis.yml`）：

```yaml
- insert:
    - id: hello
      name: '/absolute/path/to/deepseek-harness/scratch-plugin/src/my-plugin.ts'
```

```
pnpm dsh web --patch ./scratch-plugin/cordis.yml
```

打开 `http://127.0.0.1:3080`，启动时终端打印 `[hello-plugin] plugin loaded!`。

## Why This Shape

每条都是"收益 + 代价"成对，避免把设计选择说成免费午餐。

- **配置即装配（entry 树）**：换实现、加能力、调参数都写配置，调用方只认 symbol 协议；代价是 `config` 整块覆盖，改一个键要重述整段。
- **callback 作身份**：同名插件多实例可共存、HMR 能按 callback 精确替换；代价是匿名箭头函数每次新建 callback 都会变成"新插件"，必须稳定导出。
- **inject 只管顺序**：依赖不齐就 PENDING，不阻塞其他插件；代价是它不提供安全边界，未注入 `fs` 仍能访问文件——安全要靠沙箱。
- **isolate 换 symbol 不换树**：每个会话私有 fs 不必复制整套插件；代价是 realm 里有 symbol diff 与 GC 的复杂度，排障要看 label 后缀。
- **三条更新路径分级**：volatile 原地改、普通 config 重建、代码 HMR 全链路，代价是开发者必须理解字段的 volatile 标记才能预测热更新行为。
- **文件胜出的三方对账**：外部编辑器与运行时改动不会互相覆盖；代价是冲突键被静默丢弃（有日志），运行时那次修改白做。

## Common Misconceptions: 速查表

| 误解 | 事实 |
| --- | --- |
| `patch` 按 id **整块替换** entry | entry 字段**逐键覆盖**；只有 `config` 这个键的值整体替换 ★ |
| `inject` 是权限控制 | 只控制启动顺序；原生 JS 插件仍能访问宿主 API ★ |
| `ctx.tools.register()` 返回带 `unregister()` 的对象 | rc.3 返回 `() => void` disposer，缺 `output` 直接抛 `TypeError` ★ |
| `await ctx.effect()` 等待 effect 完成 | 实际会卸载该 effect；等插件启动用 `await ctx.plugin()` ★ |
| 自销毁的插件不会改配置文件 | 真正的 `ctx.fiber.dispose()` 会写回 `disabled: true`；loader 主动删除不会 |
| HMR 失败会导致进程半死 | 双缓存回滚 + 重新注册旧插件，回到原样 |
| 安全边界由 `inject` 提供 | 由沙箱提供；inject 完全在宿主进程内 |
| HMR 清缓存只需清 ESM | CJS 也要清（Node 24 经 `import()` 加载的 CJS 两套缓存都有） |
| `isolate.fs: true` 复制了整套插件 | 只给 fs symbol 加 `#entry-id` 后缀，实现可在 realm 间搬迁 |
| 列出 `inject` 就能读到服务 | 依赖缺失时 Fiber 保持 PENDING，不是立即抛错 |
| 配置文件冲突时运行时改动优先 | 文件胜出，冲突键从 journal 丢弃 |

★ 标记有源码级证伪，见 Corrections。

## Corrections

> [!WARNING]
>
> 1. **patch 不是整块替换**：`applyPatches()` 对 `overrides` 的每个键单独赋值（`vendor/include/src/patch.ts` 的 `for (const [key, value] of Object.entries(overrides))`）。准确说法是"字段级覆盖 + config 整体替换"。本页、枢纽页 DSH.md 与 BootAndFrontends.md 曾写"按 id 整块替换"，均已纠正。
> 2. **工具注册契约已收紧**：`ctx.tools.register()` 在 rc.3 强制要求 `output: { schema, render, presentationMeta? }`，返回 `() => void` 而非 `{ unregister() }`；早期示例 `registration.unregister()` 写法已失效。
> 3. **`await ctx.effect()` 会卸载 effect**：effect 的 thenable 在 setup 完成后主动触发 `disposeAsync()`；等待插件启动应 `await ctx.plugin(...)`（`plugin()` 的 `wrapped.then` 委托 `fiber.await()`）。
> 4. **`inject` 不提供隔离**：未注入 `fs` 的原生 JS 插件仍能 `require('fs')`；真正的隔离由 `isolate` symbol realm 与沙箱边界提供，前者换服务实现、后者限制 OS 访问。
> 5. **旧资料里的 `https://deepseek-ai/deepseek-harness/blob/...` 不是有效 URL**；仓库地址见本页 References。

## Links

- [DSH 主入口](/docs/CS/AI/LLM/Agent/Product/DSH/DSH.md)
- [DSH Cordis 微内核（effect / fiber / isolate 细节）](/docs/CS/AI/LLM/Agent/Product/DSH/Cordis.md)
- [DSH 工具层（插件注册的具体接口）](/docs/CS/AI/LLM/Agent/Product/DSH/Tools.md)
- [Cordis 教程（开发环境搭建）](https://deepseek-harness.github.io/deepseek-harness/develop/cordis-tutorial/)
- [第一个插件（官方教程）](https://deepseek-harness.github.io/deepseek-harness/develop/basic/)

## References

- [插件配置](https://deepseek-harness.github.io/deepseek-harness/develop/basic/config)
- [开发一个工具](https://deepseek-harness.github.io/deepseek-harness/develop/basic/tool)
- [DSH 的 Cordis 插件架构](https://mp.weixin.qq.com/s/XFWvHB8ke_LjcSZ06IajsA)
- [registry.ts — 插件形态归一与 Fiber 启动](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/vendor/cordis/src/registry.ts)
- [loader/index.ts — Loader 服务与 export 归一](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/vendor/loader/src/index.ts)
- [loader/config/entry.ts — Entry 生命周期与 volatile 更新](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/vendor/loader/src/config/entry.ts)
- [loader/config/group.ts — 按 id 对账](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/vendor/loader/src/config/group.ts)
- [loader/config/isolate.ts — symbol realm](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/vendor/loader/src/config/isolate.ts)
- [include/patch.ts — patch 逐键覆盖语义](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/vendor/include/src/patch.ts)
- [include/journal.ts — 三方对账](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/vendor/include/src/journal.ts)
- [hmr/index.ts — 热更新与回滚](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/vendor/hmr/src/index.ts)
- [profile.ts — Bundle / Profile / Patch 分层](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/packages/boot/app-boot/src/profile.ts)
