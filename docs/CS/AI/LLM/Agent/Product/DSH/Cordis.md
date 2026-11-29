## Introduction

> [!NOTE]
>
> 版本基线：**v0.2.2-rc.3**（tag `dsh-v0.2.2-rc.3`，commit `38a6a5c`，2026-11-13 发布）。本页源码片段逐字取自该 tag，结论只对该版本成立。

Cordis 是 DSH 的**插件运行时**：它不提供模型、工具或 UI，只提供"组织能力的方式"——谁提供能力、谁使用、何时启动、如何退出、不同场景加载哪组能力。DSH 把它的源码 vendored 在 `vendor/`（重映射到 `@deepseek-ai`），本地改动包含 Fiber 重入卸载加固、配置更新事务、HMR 精确监听。

几个反直觉的点：

- **"一切皆插件"不递归到元层**：根 Context 构造函数里直接 `new Fiber/ReflectService/RegistryService/EventsService/LoggerService`，这些不是插件、不可被插件卸载。可替换的是产品能力，不是让插件得以存在的机制。
- **`provide` 返回的 disposer 不是"必须手动调用才清理"**：它本身已经是 fiber effect 的 wrapper，登记进 `_disposables`；不调用，fiber 卸载照样逆序回收，调用了也是幂等触发同一个 dispose。
- **waterfall 的 `next()` 是 Koa 式"包裹剩余链"**：不调用即否决内建行为（如服务解析、配置校验），调用两次直接抛错——把它当普通观察者漏掉 `next()`，会导致"服务读不到/配置没应用"这类难定位的现象。
- **依赖图不是启动时拓扑排序，而是 epoch 反应式刷新**：`_refresh()` 把 `_revision` 与所有依赖实现的 `uid` 拼成字符串，任一 provider 换实现都会改 epoch，consumer 随之卸载重载。
- **`ctx.effect()` 的返回值是 thenable，但 `await` 它会卸载该 effect**：要等待插件启动完成，应该 `await ctx.plugin(...)`；effect 的 `.then` 在 setup 完成后主动触发 `disposeAsync()`。

## Mechanism at a Glance

```dot
digraph CordisFiberLifecycle {
  rankdir=TB;
  node [shape=box, style=rounded];

  cfg [label="cordis.yml entry\nloader: include"];
  reg [label="registry.plugin()\n创建 Fiber 实例"];
  fiber [label="Fiber 状态\nPENDING → LOADING → ACTIVE"];
  proxy [label="ReflectService Proxy\nctx.foo 沿 fiber 链解析"];
  effect [label="fiber.effect()\n注册并收集 disposer"];
  barrier [label="dependents 屏障\n等下游清空"];
  unload [label="逆序 await disposer\n进入 DISPOSED"];
  hmr [label="HMR 失败\n备份缓存回滚"];

  cfg -> reg;
  reg -> fiber;
  fiber -> proxy [label="inject 就绪"];
  proxy -> effect [label="provide / on / timer"];
  effect -> barrier [label="卸载触发"];
  barrier -> unload;
  fiber -> hmr [label="reload 失败", style=dashed];
  hmr -> fiber [label="按原 rawConfig 重建", style=dashed];
}
```

## Context: A Proxy-Backed Service Boundary

`ctx` 不是装满单例的对象，而是**经 Proxy 包装的服务解析边界**。根 Context 构造时安装内建服务并把自己包成 Proxy（`vendor/cordis/src/context.ts`）：

```ts
  /** Create the root context and install the built-in services. */
  constructor() {
    this[symbols.isolate] = Object.create(null)
    this[symbols.intercept] = Object.create(null)
    const self = new Proxy<this>(this, ReflectService.handler)
    this.root = self
    this.baseUrl = undefined
    this.fiber = new Fiber(self, {}, Object.create(null), null, () => [])
    this.reflect = new ReflectService(self)
    this.registry = new RegistryService(self)
    this.events = new EventsService(self)
    this.logger = new LoggerService(self)
    this.fiber._disposables.clear()
    return self
  }
```

读取 `ctx.foo` 时，Proxy 的 `get` 陷阱沿 fiber 链上溯、按 isolate key 找实现（`vendor/cordis/src/reflect.ts`）：

```ts
      const def = target.reflect.props[prop]
      if (def?.type === 'accessor') {
        return def.get.call(ctx, ctx[symbols.receiver], error)
      }
      // a fiber-less def site cannot declare `inject` at all, so it keeps the unchecked root access.
      const defSite = (ctx[symbols.shadow] as Context | undefined) ?? ctx
      if (!defSite.fiber.runtime) return ctx.reflect.get(prop, false)
      return ctx.events.waterfall('internal/get', ctx, prop, error, () => {
        const key = defSite[symbols.isolate][prop]
        let fiber = defSite.fiber
        while (true) {
          let impl = fiber.committed?.[prop]
          for (const provision of fiber.provisions) {
            if (provision.name === prop && provision.ctx[symbols.isolate][prop] === key) impl = provision
          }
          if (impl) return getTraceable(ctx, impl.value)
          if (prop in fiber.inject) {
            error.message = `cannot get required service "${prop}" in inactive context`
            throw error
          }
          if (!fiber.runtime) throw error
          if (fiber.parent[symbols.isolate][prop] !== key) throw error
          fiber = fiber.parent.fiber
        }
      })
```

含义：未在 `inject` 声明就读 `ctx.foo` 会报错；`ctx.get("foo")` 是不受限的显式读取（接受服务可能不存在）。**依赖声明不是权限控制**——原生 JS 插件仍在宿主进程执行，未注入 `fs` 不代表 OS 层失去文件访问。

子 Context 通过原型继承父级（不新建容器），`isolate()` 只覆盖一个 name→label 映射：

```ts
  isolate(name: string, label?: symbol) {
    const shadow = Object.create(this[symbols.isolate])
    shadow[name] = label ?? Symbol(name)
    return this.extend({ [symbols.isolate]: shadow })
  }
```

配合 loader 层的 `Realm` 把 label 稳定映射成带后缀 symbol（`vendor/loader/src/config/isolate.ts`），同名服务可在不同 realm 各自存在——这是 agent preset 能给每个会话独立工具集/提示词的基础。

## Three Scope Operators: extend / isolate / intercept

Cordis 的作用域不是新容器，而是三个**只读覆盖、父级不变**的原型算子（`vendor/cordis/src/context.ts`）：

```ts
  extend(meta = {}): this {
    const shadow = Reflect.getOwnPropertyDescriptor(this, symbols.shadow)?.value
    const self = Object.create(getTraceable(this, this))
    for (const prop of Reflect.ownKeys(meta)) {
      Object.defineProperty(self, prop, Reflect.getOwnPropertyDescriptor(meta, prop)!)
    }
    if (!shadow) return self
    return Object.assign(Object.create(self), { [symbols.shadow]: shadow })
  }
```

```ts
  isolate(name: string, label?: symbol) {
    const shadow = Object.create(this[symbols.isolate])
    shadow[name] = label ?? Symbol(name)
    return this.extend({ [symbols.isolate]: shadow })
  }
```

```ts
  intercept(name: string, config: any) {
    const intercept = Object.create(this[symbols.intercept])
    intercept[name] = config
    return this.extend({ [symbols.intercept]: intercept })
  }
```

`isolate` 只替换**一个名字**的 label；`intercept` 只叠加**一个服务**的配置片段。真正消费 intercept 的是 `Service[symbols.resolveConfig]`（`vendor/cordis/src/service.ts`）——它沿原型链逐层 `unshift`，因此**离根越近的配置越先应用，最后 `head` 覆盖**：

```ts
  [symbols.resolveConfig](base?: T, head?: T): T {
    let intercept = this.ctx[Context.intercept]
    const configs: any[] = []
    while (this.name in intercept) {
      if (Object.hasOwn(intercept, this.name)) {
        configs.unshift(intercept[this.name])
      }
      intercept = Object.getPrototypeOf(intercept)
    }
    if (base) configs.unshift(base)
    if (head) configs.push(head)
    if (this['Config']?.merge) {
      return this['Config'].merge(...configs)
    } else {
      return Object.assign({}, ...configs)
    }
  }
```

| 算子 | 改什么 | 传播方式 | DSH 里的用途 |
| :-- | :-- | :-- | :-- |
| `extend` | 任意元数据（含 symbol），可带 def/use shadow | 原型链，父级不变 | fiber 自有 `ctx`、事件 filter |
| `isolate` | 单个服务名 → 新 label | 覆盖 isolate 映射，其余名字继承 | 每个 agent realm 独立工具集/提示词 |
| `intercept` | 单个服务的配置片段 | 原型链累积，`Config.merge` 决定合并语义 | 会话级开关/限流，不改服务实现 |

`Context.is` 也不是 `instanceof`，而是 `Symbol.for('cordis.is')` 品牌（`vendor/cordis/src/context.ts` 的 `static { ... }`），所以跨 realm、跨多份 cordis 副本仍能识别 context。

## Traceable Proxies: Def Site vs Use Site

`ctx.foo.bar()` 里的 `foo` 经 `getTraceable()` 包一层代理。这层代理的关键不是日志，而是把**定义点**与**使用点**拆开（`vendor/cordis/src/utils.ts`）：

```ts
function createTraceable(ctx: Context, value: any, tracker: Tracker) {
  const defSite = (ctx[symbols.shadow] as Context | undefined) ?? ctx
  const useSite = ctx[symbols.shadow] ? Object.getPrototypeOf(ctx) as Context : ctx
  const proxy = new Proxy(value, {
    get: (target, prop, receiver) => {
      if (prop === symbols.original) return target
      if (prop === symbols.caller) return defSite
      if (prop === tracker.property) return useSite
      // ... 其余分支省略：associate / shadow 方法 / 嵌套 traceable
```

源码注释明确写了意图：**defSite 决定服务解析**（这个插件声明了哪些 `inject`），**useSite 决定 intercept、isolate 与 effect 归属**（谁在实际消费）。`tracker.associate` 让 `ctx.foo.bar` 与 `ctx['foo.bar']` 走同一个 def site；`symbols.original / caller / receiver` 是绕过代理的三个逃生口。带 `[Service.invoke]` 的服务再由 `createCallable()` 变成可调用对象——这也是 `ctx.logger(name)` 成立的原因。

## Fiber: The Ownership Unit

Plugin 是定义，**Fiber 是挂载实例记录**：父 Context、原始配置、依赖实现快照、生命周期状态、disposables。状态枚举（`vendor/cordis/src/fiber.ts`）：

```ts
export const enum FiberState {
  PENDING,
  LOADING,
  ACTIVE,
  FAILED,
  DISPOSED,
  UNLOADING,
}
```

配置文件条目顺序不承担启动顺序，**依赖关系才承担**——依赖未就绪时 Fiber 停在 PENDING，就绪后 LOADING→ACTIVE。Provider 换实现时，Fiber 身份变化刷新依赖 epoch，触发旧 Consumer 卸载与新重载；Cordis 维护的是随 Provider 变化刷新的运行图，不是启动一次解析完的 DI 容器。

`plugin()` 把插件归一化为 callback/runtime 并创建 Fiber（`vendor/cordis/src/registry.ts`）：

```ts
  plugin(plugin: Plugin, config?: any, getOuterStack = buildOuterStack()) {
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

## Plugin Registry: Callback Identity and Re-entrant Injection

Registry 的键是**归一化后的 callback**（`vendor/cordis/src/registry.ts`）：函数自身、对象的 `apply`、构造器都可直接挂载；同一个插件被 `plugin()` 多次时共享一个 `Plugin.Runtime`，每次调用各自持有一个 Fiber。`delete()` 会一次性 dispose 该 runtime 下所有 fiber：

```ts
  delete(plugin: Plugin) {
    const key = this.resolve(plugin)
    const runtime = key && this._internal.get(key)
    if (!runtime) return
    this._internal.delete(key)
    for (const fiber of runtime.fibers) {
      fiber.dispose()
    }
    return runtime
  }
```

`Inject.resolve()` 把数组/对象/类继承来的声明统一成 name → intercept config，并用 `symbols.checkProto` 标记需要沿原型链合并：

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

`@Inject` 装饰器在**类**上只写静态 `inject` 表；在**方法**上则会注册一个 init hook，运行期再启动一个 `ctx.inject(...)` 子 fiber，依赖变化就重跑该方法——它不是一次性取值：

```ts
    } else if (decorator.kind === 'method') {
      const inject = (value[symbols.metadata] ??= {}).inject ??= Object.create(null)
      inject[name] = config
      decorator.addInitializer(function () {
        const property = this[symbols.tracker]?.property
        ;(this[symbols.initHooks] ??= []).push(() => {
          (this.ctx as Context).inject(inject, (ctx) => {
            return value.call(property ? withProps(this, { [property]: ctx }) : this)
          })
        })
      })
    }
```

`withProps(this, { [property]: ctx })` 把方法里的 `this.ctx` 换到注入后的子 context——这是"方法级依赖"能在正确作用域里执行服务调用的关键。

## Dependency Graph: Epochs, Not a Topological Sort

每启动一个 fiber，Cordis 不按配置顺序执行，也不做一次性拓扑排序。`reflect.notify()` 找出声明了变更服务且 isolate 匹配的 fiber，逐个 `_checkImpl()`，再 `_refresh()`（`vendor/cordis/src/fiber.ts`、`reflect.ts`）：

```ts
  _checkImpl(name: string) {
    const impl = this.ctx.reflect._getImpl(name, true)
    if (!impl) return delete this._store[name]
    try {
      if (impl.check && !impl.check.call(getTraceable(this.ctx, impl.value))) {
        return delete this._store[name]
      }
    } catch (error) {
      impl.ctx.logger.error(error)
      return delete this._store[name]
    }
    this._store[name] = impl
  }

  _refresh() {
    let epoch = `${this._revision}`
    for (const name of Object.keys(this.inject)) {
      const impl = this._store[name]
      if (!impl) {
        epoch = INACTIVE
        break
      }
      epoch += ':' + impl.uid
    }
    this._setEpoch(epoch)
  }
```

```ts
  notify(names: string[], filter = (ctx: Context, name: string) => ctx[symbols.isolate][name] === this.ctx[symbols.isolate][name]) {
    for (const runtime of this.ctx.registry.values()) {
      for (const fiber of runtime.fibers) {
        let hasUpdate = false
        for (const name of names) {
          if (!(name in fiber.inject)) continue
          if (!filter(fiber.ctx, name)) continue
          hasUpdate = true
          fiber._checkImpl(name)
        }
        if (!hasUpdate) continue
        fiber._refresh()
      }
    }
    for (const name of names) {
      const self: Context = Object.create(this.ctx)
      self[symbols.filter] = (target: Context) => filter(target, name)
      this.ctx.events.emit(self, 'internal/service', name, this._getImpl(name, false)?.value)
    }
  }
```

epoch 字符串 = `_revision` + 每个依赖实现的 `uid`。**服务名相同但 provider 换了实例，uid 就变，epoch 也变**，consumer 必须卸载重来。`_setEpoch()` 还带两道闸门：`_error` 未清除的失败 fiber 不再复活（只能靠 `update()` 恢复），`inertia` 非空说明上一次切换还在跑，新 epoch 先记下不并发执行：

```ts
  private _setEpoch(epoch: string) {
    const oldEpoch = this._runner.epoch
    if (epoch === oldEpoch) return
    // a failed fiber only recovers through update(), which clears _error
    if (this._error) return
    this._runner.epoch = epoch
    if (this.inertia) return
    this._updateState(() => {
      if (epoch !== INACTIVE && oldEpoch === INACTIVE) {
        this.inertia = this._reload()
        return FiberState.LOADING
      } else {
        this.inertia = this._unload()
        return FiberState.UNLOADING
      }
    })
  }
```

```dot
digraph CordisDependencyEpoch {
  rankdir=LR;
  node [shape=box, style=rounded];

  provide [label="provider.provide(name, value)\n分配 impl.uid"];
  notify [label="reflect.notify([name])\n按 isolate 过滤"];
  check [label="consumer._checkImpl(name)\nimpl.check 可用性谓词"];
  epoch [label="_refresh()\nrevision:uid1:uid2\n或 INACTIVE"];
  gate [label="_setEpoch()\n_error 阻断\ninertia 串行化"];
  reload [label="_reload()\ncommitted = {..._store}"];
  unload [label="_unload()\n等 dependents 清空"];

  provide -> notify;
  notify -> check;
  check -> epoch;
  epoch -> gate;
  gate -> reload [label="INACTIVE → 活跃"];
  gate -> unload [label="活跃 → INACTIVE / uid 变化"];
  reload -> unload [label="epoch 被新值抢占", style=dashed];
}
```

`impl.check` 是 provider 自己声明的可用性谓词：返回 false 或抛错，依赖视为缺失。这让"服务已注册但尚未就绪"（例如尚未连上模型后端）也能进入正常的 PENDING 流程。

## Effect: Registration as Reversible

一切可撤销的注册都收敛到 `Fiber.effect()`。它把执行体返回的 disposer 经 `collect` 压入局部数组，并把包装后的 wrapper 登记进 fiber 的 `DisposableList`（`vendor/cordis/src/fiber.ts`）：

```ts
    const disposables: Disposable[] = []
    let disposing = false
    let disposalTask: void | Promise<void>
    const dispose = () => {
      if (disposing) return disposalTask
      disposing = true
      let task!: void | Promise<void>
      for (const disposable of disposables.splice(0).reverse()) {
        if (task) {
          task = task.then(() => runDisposable(disposable))
        } else {
          const result = runDisposable(disposable)
          if (isObject(result) && 'then' in result) task = result as any
        }
      }
      return disposalTask = task
    }
```

执行器把同步函数、promise、同步迭代、异步迭代统一成"收集 disposer"（同文件 `_execute`）：

```ts
      const effect: Effect = runner.execute.call(this)
      if (typeof effect === 'function') {
        return runner.collect(effect)
      } else if (isNullable(effect)) {
        // return
      } else if (!isObject(effect)) {
        throw new TypeError('Invalid effect')
      } else if ('then' in effect) {
        return effect.then(safeCollect)
      } else if (Symbol.iterator in effect) {
        info.error = new Error()
        const iter = effect[Symbol.iterator]()
        while (true) {
          const result = iter.next()
          safeCollect(result.value)
          if (result.done) return
        }
      } else if (Symbol.asyncIterator in effect) {
        // ... async iterator branch awaits each yield, honoring epoch
      }
```

### Effect Wrapper: Inertia and Reentrant Unload

`Fiber.effect()` 不是"执行函数并保存返回的 disposer"这么简单。它先构造一个**可重入、可 join 的 wrapper**，并在执行插件代码**之前**就把它压入 `_disposables`——这样同步执行期间父 fiber 被卸载，也能看到并等待这个尚未完成的 effect（`vendor/cordis/src/fiber.ts`）：

```ts
export class DisposableList<T extends WeakKey> {
  private sn = 0
  private map = new Map<number, T>()
  private weak = new WeakMap<T, number>()

  get length() {
    return this.map.size
  }

  push(value: T) {
    const sn = ++this.sn
    this.map.set(sn, value)
    this.weak.set(value, sn)
    return () => this.map.delete(sn)
  }

  delete(value: T) {
    const sn = this.weak.get(value)
    if (!sn) return false
    return this.map.delete(sn)
  }

  clear() {
    const values = [...this.map.values()]
    this.map.clear()
    return values.reverse()
  }
```

`Map` 保序、`WeakMap` 提供 O(1) 按值删除、`clear()` 直接返回逆序数组——这就是"逆序回收"的数据结构基础。

```ts
const effectInertia = new WeakMap<Disposable, () => void | Promise<void>>()

function runDisposable(dispose: Disposable) {
  const result = dispose()
  return effectInertia.get(dispose)?.() ?? result
}
```

```ts
    const wrapper = defineProperty(() => {
      // A synchronous setup failure can race an owner unload that already
      // captured this wrapper but has not invoked it yet. The failed effect is
      // never returned publicly, so let that internal caller await rollback.
      if (!runner.epoch) return setupFailed ? inFlight : undefined
      runner.epoch = false
      return finalizeDisposal(() => {
        if (executing) return disposeAfter(waitForSetup())
        return task ? disposeAfter(task) : dispose()
      })
    }, symbols.effect, meta) as AsyncDisposable
    effectInertia.set(wrapper, () => inFlight)
```

```ts
    removeWrapper = this._disposables.push(wrapper)
    try {
      task = this._execute(runner)
    } catch (reason) {
      executing = false
      setupFailed = true
      runner.epoch = false
      let cleanup: void | Promise<void>
      try {
        cleanup = finalizeDisposal(dispose)
      } finally {
        rejectSetup?.(reason)
      }
      if (isObject(cleanup) && 'then' in cleanup) {
        cleanup.catch(error => this.ctx.logger.error(error))
      }
      throw reason
    }
```

三个机制叠在一起：`setupBarrier` 处理"setup 同步抛错与 owner 卸载并发"；`inFlight` 让外层 owner 能 join **别人已经发起的**清理；`symbols.effect` 上挂的 `EffectMeta` 链让 `getEffects()` 可以把嵌套 effect 的 label 树暴露给诊断工具。执行体返回的函数/迭代器/异步迭代器都归一成"收集 disposer"，异步迭代器每次 yield 前还会检查 `runner.epoch !== oldEpoch` 以放弃被抢占的加载。

**最容易踩的坑**：`wrapper.then` 被改写成"等 setup 完成后调用 `disposeAsync()`"：

```ts
    const disposeAsync = () => {
      if (!runner.epoch) return
      runner.epoch = false
      return finalizeDisposal(dispose)
    }
    wrapper.then = async (onFulfilled, onRejected) => {
      return Promise.resolve(task)
        .then(() => disposeAsync)
        .then(onFulfilled, onRejected)
    }
```

所以 `await ctx.effect(() => ...)` 的结果是**该 effect 已被卸载**；等待启动完成要用 `await ctx.plugin(...)`，后者调用的是 `fiber.await()`。

Fiber 卸载走 `_unload()`：**先等所有 dependents 清空**（不让下游在自己清理时访问已撤销服务），再逆序 await 所有 disposer（`vendor/cordis/src/fiber.ts`）：

```ts
  private async _unload() {
    while ([...this.provisions].some(impl => impl.dependents.size)) {
      await new Promise<void>((resolve) => this._release = resolve)
    }
    this._release = undefined
    await Promise.all(this._disposables.clear().map(async (dispose) => {
      try {
        await composeError(async (info) => {
          await Promise.resolve()
          info.error = new Error()
          await runDisposable(dispose)
        }, this._runner.getOuterStack)
      } catch (reason) {
        this.ctx.logger.error(reason)
      }
    }))
  }
```

这就是"先问如何撤销，再问如何注册"的运行时兑现：插件作者只在 effect 里"注册"，无需手动配对注销；fiber 是唯一所有权边界，卸载 = 逆序执行其账号下所有 effect 的 disposer。**但可逆 ≠ 事务**——disposer 只能补偿，发过的网络消息、写过的共享文件不回滚。

### Teardown Handshake: Both Sides of the Barrier

上面的 `_unload()` 只看了 consumer 一侧。完整协议是**双向引用计数**：`_reload()` 时 consumer 把提供依赖的 impl 记入 `committed`，并在每个 impl 上把自己加入 `dependents`；provider 的 `provide()` disposer 必须等 `dependents` 清空才真正撤销服务（`vendor/cordis/src/fiber.ts`、`reflect.ts`）：

```ts
  private async _reload() {
    this.committed = { ...this._store }
    for (const impl of Object.values(this.committed)) {
      if (impl.ctx.fiber === this) continue
      impl.dependents.add(this)
    }
```

```ts
      return async () => {
        if (this.store[impl.isolate] === impl) delete this.store[impl.isolate]
        this.ctx.isolate(name, impl.isolate).reflect.notify([name])
        // Retired bindings cannot gain new dependents. Wait only for their
        // cleanup, even if a fiber has left the registry or starts a new load.
        // Yield even without direct dependents so child cleanup can still
        // access the inherited service before its provision is removed.
        await new Promise<void>((resolve) => {
          impl.release = resolve
          if (!impl.dependents.size) resolve()
        })
        impl.release = undefined
        // ensure self access before dependencies cleanup
        this.ctx.fiber.provisions.delete(impl)
      }
```

consumer 清理完自己的 effects 后，再逐一从 `committed` 里摘掉自己的引用，唤醒还在等的 provider：

```ts
    // release the providers waiting for this fiber to unload
    for (const impl of Object.values(this.committed ?? {})) {
      if (!impl.dependents.delete(this) || impl.dependents.size) continue
      impl.release?.()
      impl.ctx.fiber._release?.()
    }
    this.committed = undefined
```

```dot
digraph CordisTeardownHandshake {
  rankdir=TB;
  node [shape=box, style=rounded];

  consumer [label="consumer fiber\n_setEpoch → _unload"];
  committed [label="committed 快照\n登记 impl.dependents"];
  wait [label="await _release\n等 provider 放行"];
  dispose [label="逆序 dispose\n自身 effects"];
  release [label="dependents.delete(this)\nimpl.release?.()\nprovider._release?.()"];
  provider [label="provider 的 provide disposer\n等 impl.dependents 清空"];
  remove [label="删除 store 绑定\nprovisions.delete(impl)"];

  consumer -> committed [label="_reload 时登记"];
  consumer -> wait [label="provider 未清空"];
  wait -> dispose [label="放行后"];
  dispose -> release;
  release -> provider [label="最后一个 dependent 离开"];
  provider -> remove;
}
```

注意这里的手写屏障没有超时：只要有一个 dependent 卡在清理里，上游 provider 就会一直等；反过来，provider 也不会在下游还持有 impl 时提前撤销。这是 Cordis 用复杂度换来的"热更新期间不出现悬空服务引用"。

## The Five Dispatch Modes

插件间除了服务调用，还提供类型化事件。五种模式在 `vendor/cordis/src/events.ts`：

```ts
  emit(...args: any[]) {
    const [thisArg, callbacks] = this._resolve('emit', args)
    for (const callback of callbacks) Reflect.apply(callback, thisArg, args)
  }

  async serial(...args: any[]) {
    const [thisArg, callbacks] = this._resolve('serial', args)
    for (const callback of callbacks) {
      const result = await Reflect.apply(callback, thisArg, args)
      if (isBailed(result)) return result
    }
  }

  waterfall(...args: any[]) {
    const [thisArg, callbacks] = this._resolve('waterfall', args)
    const inner = args.pop()
    const dispatch = () => {
      const callback = callbacks.shift()
      if (!callback) return inner()
      let called = false
      const next = () => {
        if (called) throw new Error('next() called multiple times')
        called = true
        return dispatch()
      }
      return Reflect.apply(callback, thisArg, [...args, next])
    }
    return dispatch()
  }
```

`parallel` 用 `Promise.allSettled` 并发、把 rejected 聚合成 `AggregateError`；`bail` 是 `serial` 的同步版。DSH 的分派：

| 模式 | 行为 | DSH 用例 |
| --- | --- | --- |
| `emit` | 同步通知，忽略返回值 | `tools/result`、`agent/status`、`session/event` |
| `parallel` | 并发等全部完成 | 广播型通知 |
| `serial` | 顺序、遇首有效结果停止 | `agent/turn-stopping`、`agent/created` |
| `bail` | `serial` 同步版 | 校验类拦截 |
| `waterfall` | 监听器拿 `next()` 包裹/改写/短路余下链 | `agent/pre-step`、`agent/request`、`llm/stream`、`tools/execute` |

**事件的持久性被刻意分层**：`agent/*`、`tools/*` 是活跃运行时的拦截（进程内、不落盘）；`turn/*`、`step/*`、`user/message`、`tool/*` 等会话事件追加日志承担恢复/fork/回放。一切皆插件 ≠ 一切皆事件。

### Event Dispatch Internals: Filter, Diagnostics, Interception

事件总线不只是 pub/sub，它同时也是 Cordis 的**拦截面**。`_resolve()` 先吃掉可选的 `thisArg` 和事件名，再按 `thisArg[Context.filter]` 过滤监听器；`internal/` 前缀事件不触发 `internal/dispatch` 观察器，避免递归（`vendor/cordis/src/events.ts`）：

```ts
  private _resolve(type: string, args: any[]) {
    const thisArg = typeof args[0] === 'object' || typeof args[0] === 'function' ? args.shift() : null
    const name: string | symbol = args.shift()
    if ((typeof name !== 'string' || !name.startsWith('internal/')) && this._hooks['internal/dispatch']?.length) {
      this.emit('internal/dispatch', type, name, args, thisArg)
    }
    const filter = thisArg?.[Context.filter]
    return [thisArg, (this._hooks[name] || [])
      .filter(hook => hook.global || !filter || filter.call(thisArg, hook.ctx)).map(hook => hook.callback)] as const
  }
```

`reflect.notify()` 正是靠这个 filter 把 `internal/service` 限定在对应 isolate 作用域；loader 也用它做 realm 级事件隔离。注册监听器本身可被 `internal/listener` 用 bail 语义接管，例如 `internal/update` 的监听器被改存到 fiber 自己的 `_hooks`，卸载时随 fiber 一起原子消失：

```ts
    this.on('internal/listener', function (this: Context, name, listener, options: EventOptions) {
      if (name === 'internal/update' && !options.global) {
        const hooks = this.fiber._hooks['internal/update'] ??= new DisposableList()
        const method = options.prepend ? 'unshift' : 'push'
        return this.fiber.effect(() => hooks[method](listener), 'ctx.on("internal/update")')
      }
    })
```

因此 `internal/get`、`internal/set`、`internal/update`、`internal/config`、`internal/listener` 都是 waterfall / bail 拦截点，而不是通知。`parallel` 用 `Promise.allSettled`，单个监听器抛错不会阻断其他监听器，但最终会抛 `AggregateError`；`emit` 则同步逐个调用，前一个抛错会中断同批后续监听器。

## Config Transaction: Resolve, Commit, Update, Publish

配置变更不是"赋值即生效"，而是四段式（`vendor/cordis/src/fiber.ts`、`events.ts`）：

1. **resolve**：`fiber.resolveConfig()` 走 `internal/config` waterfall，内建监听器用 standard-schema 校验；
2. **commit**：非 `noSave` 时 `internal/commit` emit 通知持久化层记下原始配置；
3. **update**：`internal/update` waterfall 让监听器改写配置或调用 `next()` 重启 fiber；监听器可以不调用 `next()` 直接否决重启；
4. **publish**：带守卫地更新 `effectiveConfig`。

```ts
export function resolveConfig(runtime: Plugin.Runtime, config: any) {
  if (!runtime.Config) return config
  // TODO: async validation
  const result = runtime.Config['~standard'].validate(config)
  if ('then' in result) {
    throw new TypeError('Async config validation is not supported')
  }
  if (result.issues) {
    throw new ValidationError(result.issues)
  } else {
    return result.value
  }
}
```

```ts
    this.on('internal/config', (fiber, next) => {
      const config = next()
      return fiber.runtime ? resolveConfig(fiber.runtime, config) : config
    })
```

```ts
    const configRevision = ++fiber._configRevision
    const epoch = fiber._runner.epoch
    const committed = fiber.committed
    let restarted = false
    const restart = () => {
      restarted = true
      return fiber.restart()
    }
    const publish = () => {
      if (!restarted && fiber.uid !== null && fiber._configRevision === configRevision
        && fiber._runner.epoch === epoch && fiber.committed === committed) {
        fiber._effectiveConfig = resolved
      }
    }
```

`publish()` 的四重守卫（未重启、fiber 仍在、revision 未变、epoch/committed 仍是同一对象）保证**迟到的异步 update 不能覆盖更新的运行结果**。`rawConfig` 的 setter 只保留候选并推进 `_configRevision`，不校验、不触发更新；`effectiveConfig` 也只在 publish 成功后变化。`update()` 开头还会清空 `_error`——这是失败 fiber 唯一的复活入口，和 `_setEpoch()` 里 `if (this._error) return` 正好配对。

## Loader and HMR: Failure Recovery

Loader 的 entry 导入模块后交给 registry 建 Fiber（`vendor/loader/src/config/entry.ts`）：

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
    this.fiber = this.ctx.registry.plugin(plugin, this.options.config, this.getOuterStack)
    this.moduleNamespace = moduleNamespace
  }
```

HMR 失败恢复靠"备份缓存 + 旧插件按原配置重建"（`vendor/hmr/src/index.ts`）：先备份 ESM loadCache 与 CJS require.cache 并清空，重导入或重挂载任一失败即 `rollback()` 恢复两份缓存，并 `registry.delete(attempts[filename])` + `reload(plugin, runtime)` 用旧实现按原 rawConfig 重新建 fiber。

配置持久化（include）则是"读成功才写 cache、坏文件只告警保留旧树"（`vendor/include/src/index.ts`）：

```ts
        } catch (error) {
          // Half-written files are routine while the user is editing, hence
          // only a warning. With the file in an unknown state there is nothing
          // safe to write: unless another read is due, stop here and leave
          // `dirtyWrite` set for the next trigger.
          this.persistenceError = error
          this.ctx.logger.warn(error)
          if (this.dirtyRead) continue
          return
        }
```

两者共同兑现"失败后保留最后一棵可用树"——接近配置事务，但外部副作用无法回滚，所以不等同于数据库事务。

## Comparison with Historical Precedents

- **Eclipse**：扩展点/扩展由宿主清单定义；DSH 连 agent loop 和 UI 都可替换，核心与第三方插件共享同一挂载机制。
- **OSGi**：动态服务注册表 + bundle 生命周期已有先例；Cordis 的新意是把动态依赖、作用域上下文、effect 所有权压进一个很小的进程内模型（执行单元是 Fiber——一个函数或 Service 子类即可）。
- **DI 容器**：新组合来自 **DI 与生命周期的绑定**——普通容器只构造对象，定时器/监听器/子进程仍由业务代码清理，Cordis 把注册动作收敛成 effect。

`declare module '@deepseek-ai/cordis' { interface Context { ... } }` 是声明合并：为已有接口添加 `ctx.greeter` 或事件名的类型，**不产生任何运行时接线**，插件须另行 `provide` 服务或发出事件。

## Common Misconceptions

1. **元层不是插件**：Proxy 陷阱、EffectRunner、Fiber 状态机、dispose 屏障属于 Cordis 自身，无法通过 `ctx.plugin()` 卸载或替换。
2. **失败 fiber 不会因依赖到位自动复活**：`_setEpoch` 里 `if (this._error) return` 明确阻断；失败 fiber 只能通过显式 `update()` 恢复。
3. **`FiberState` 的真相来源不是 `state` 字段**：ACTIVE/FAILED/PENDING 由 `_getState()` 依据 `uid/_error/runner.epoch` 派生，`state` 只是用于 `internal/status` 的缓存值。
4. **`emit` 并非普遍保证逐监听器隔离错误**：只有被特判的生命周期通知路径逐个 try/catch；公共 listener 抛错仍会中断同批后续 listener。
5. **依赖解析不做拓扑排序**：`_refresh()` 拼出的 epoch 串包含每个依赖 impl 的 `uid`；provider 换实例即触发 consumer 卸载重载，PENDING fiber 由 `reflect.notify()` 唤醒。
6. **`await ctx.effect(...)` 会卸载该 effect**：wrapper 的 `.then` 在 setup 完成后调用 `disposeAsync()`；等待插件启动要用 `await ctx.plugin(...)`（fiber 的 `await()`）。
7. **`ctx.get(name)` 默认只看 ACTIVE provider**：`_getImpl(name, strict=true)` 会过滤非 ACTIVE fiber，读未激活实现必须显式 `ctx.get(name, false)`。
8. **`parallel` 不因单个 listener 抛错中断**：它用 `Promise.allSettled` 等完所有监听器，最后抛 `AggregateError`；这与同步 `emit` 的中断语义相反。
9. **`@Inject` 方法装饰器不是一次性取值**：它在 init hook 里启动 `ctx.inject(...)` 子 fiber，依赖变化会卸载重跑；类上的 `inject` 才只是静态声明表。
10. **`rawConfig` / `effectiveConfig` 不是同一个东西**：前者是可更新的候选（只推进 `_configRevision`），后者经四段式 update 且通过 `publish()` 守卫才写入。

## Why This Shape

- **元层不可被插件卸载**：根 Context 在构造函数里直接 new Fiber、ReflectService、RegistryService、EventsService、LoggerService。若连"执行卸载"的机制本身也能被替换，卸载就没有可信的执行者；可替换的是产品能力，不是让插件得以存在的运行时。
- **注册即 effect**：插件只写 setup 与返回的 disposer，运行时负责逆序回收。这让热更新不必要求每个插件作者手动配对注销；代价是可逆不等于事务，已发出的网络消息与已写的共享文件无法回滚。
- **dependents 屏障**：卸载先等所有 provision 的 dependents 清空，避免下游还在用某个服务时上游先撤销它——HMR 里这类悬空引用会表现为"服务读不到"而不是明确的异常。
- **isolate 用 label 而非新容器**：同名服务在不同 realm 各绑一个 symbol，preset 才能给每个会话独立工具集与提示词，而不必为每个 preset 复制整套插件树。
- **epoch 取代拓扑排序**：配置条目顺序不承担启动顺序，依赖实现的 `uid` 才是真身份。这样 provider 可以被热替换而不必重建整棵树；代价是因果链更长，且失败 fiber 必须靠 `update()` 显式清错才能复活。
- **双向 dependents 屏障**：provider 等 consumer 的 `dependents` 清空、consumer 等 provider 放行，代价是无超时的互等——换来的是 HMR 期间不会出现"服务已撤销但下游还在用"的悬空引用。
- **事件即拦截面**：`internal/get`、`internal/set`、`internal/update`、`internal/config`、`internal/listener` 走 waterfall/bail，不调用 `next()` 即否决内建行为；普通事件才走五种通知模式。DSH 的"扩展点"大多建在这层，而不是普通 pub/sub。
- **def site 与 use site 分离**：traceable 代理让"插件在哪里定义"决定能解析哪些服务、"谁在调用"决定 intercept/isolate/effect 归属，才能把同一份服务代码装进不同 realm 而不复制插件树。

## Corrections

> [!WARNING]
>
> 按 rc.3 源码逐条证伪的四条说法：
>
> 1. `declare module '@deepseek-ai/cordis' { interface Context { ... } }` 只是 TypeScript 声明合并，**不产生任何运行时接线**，插件仍须自行 `provide` 服务或发事件。
> 2. 事件 `emit` **不普遍逐监听器隔离异常**——只有被特判的生命周期通知路径逐个 try/catch，公共 listener 抛错会中断同批后续 listener。
> 3. `await ctx.effect(...)` **不是"等 effect 就绪"**，而是触发卸载；wrapper 的 `.then` 在 setup 完成后调用 `disposeAsync()`。等待启动用 `await ctx.plugin(...)`。
> 4. `ctx.get(name)` 默认 **strict=true**，provider fiber 非 ACTIVE 时返回 `undefined`；它也不是权限检查——原生 JS 插件仍在宿主进程执行，未 `inject` 不等于 OS 层无文件访问。

## Links

- [DSH 主入口](/docs/CS/AI/LLM/Agent/Product/DSH/DSH.md)
- [DSH Agent Loop](/docs/CS/AI/LLM/Agent/Product/DSH/AgentLoop.md)
- [DSH Plugin 开发](/docs/CS/AI/LLM/Agent/Product/DSH/Plugin.md)
- [DSH Boot & Frontends](/docs/CS/AI/LLM/Agent/Product/DSH/BootAndFrontends.md)
- [TypeScript](/docs/CS/TypeScript/TypeScript.md)

## References

1. [deepseek-ai/deepseek-harness（v0.2.2-rc.3）vendor/cordis](https://github.com/deepseek-ai/deepseek-harness/tree/dsh-v0.2.2-rc.3/vendor/cordis)
2. [Cordis 框架](https://github.com/cordiverse/cordis) / [时空可组合性论文](https://arxiv.org/abs/2608.25512)
3. [Cordis 框架教程](https://deepseek-harness.github.io/deepseek-harness/develop/cordis-tutorial/)
4. [DSH 的 Cordis 插件架构](https://mp.weixin.qq.com/s/XFWvHB8ke_LjcSZ06IajsA)
5. 本页逐字片段来源：`dsh-v0.2.2-rc.3` 的 [context.ts](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/vendor/cordis/src/context.ts)、[fiber.ts](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/vendor/cordis/src/fiber.ts)、[reflect.ts](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/vendor/cordis/src/reflect.ts)、[registry.ts](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/vendor/cordis/src/registry.ts)、[events.ts](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/vendor/cordis/src/events.ts)、[service.ts](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/vendor/cordis/src/service.ts)、[utils.ts](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/vendor/cordis/src/utils.ts)
