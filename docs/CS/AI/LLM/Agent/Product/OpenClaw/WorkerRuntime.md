## Introduction

`packages/worker-runtime` 有 **21 个源文件**，外加一份 16.5 KB 的 `README.md`——那份 README 本身就是设计文档，里面写清了"为什么不直接用 Piscina / Tinypool"。包名 `@openclaw/worker-runtime`，版本恒 `0.0.0-private`，只依赖 `@openclaw/normalization-core`。

对外**三个入口**：

| 入口 | 给什么 | 谁用 |
| :--- | :--- | :--- |
| `@openclaw/worker-runtime` | 宿主侧调度器 `WorkerTaskPoolCore`、准入容量、池类型、错误、owned 任务 join | 宿主与上层调用方 |
| `@openclaw/worker-runtime/worker` | 任务协议 `serveOwnedWorkerTasks` 与原生段控制 | worker 线程内部 |
| `@openclaw/worker-runtime/lifecycle` | `RetainedOperation` 与 `WorkerLifecycle` 契约 | 只关心结算与生命周期的代码 |

一句话定位：**一个调度器同时服务普通计算任务与 retained 任务**。准入、输入准备、派发、宿主往返、完成、退休共用同一份实现；应用侧（谁建线程、怎么记账、内存预算、跨池算力）通过 `WorkerTaskHost` 注入。

为什么不换通用线程池，README 给了四条理由，每条都对应一类真实任务：

1. **结果可能先于资源释放**。任务返回值出来了，但它持有的 worker、输入缓冲区、数据库句柄还不能放。
2. **取消必须尊重受保护的原生操作**。正在跑的同步原生调用不能被打断，只能等它跑完。
3. **多个独立算力池要共享同一份 CPU 预算**。
4. **调用方可能压根没有 Promise 反应**——它在一段同步的 service 循环里，只能靠 `read()` 轮询。

> 原文：Replacing the scheduler with a general-purpose pool would still require this coordination around it.

三种任务入口，差别只在"谁能观察什么、谁能释放什么"：

| 入口 | 返回 | 特点 |
| :--- | :--- | :--- |
| `run()` | `Promise<Output>` | 最常用；结果与结算一次交付 |
| `runTask()` | `{ result, close() }` | **owned**：结果与保管权分离，`close()` 才 join 清理 |
| `startTask()` | `{ result, read(), service(), release() }` | **retained**：要求 `retainedTransport`，支持同步 service 推进 |

七个问题分派出去：

| 你想知道的事 | 落点 |
| :--- | :--- |
| 什么时候拒绝新任务 | `worker-task-admission.ts`：**128 个任务 / 256 MiB** + 共享算力 |
| 队列里谁先跑 | `enqueueWorkerTask`：pointRead 插到第一个 bulk 之前 |
| 内存紧张时砍谁 | `worker-task-pool-memory.ts`：`floor + growth` 的软上限 |
| 任务怎么让出 | `exchange.pressure`（yieldSignal）与 `computeCapacity.requestCheckpoints` |
| 取消为什么不能立刻停 | `worker-task-native-sections.ts`：Int32 + Atomics 的原生段计数 |
| worker 怎么退休 | `worker-task-pool-retirement.ts`：**14 种 reason** + 两段式推进 |
| 为什么返回了还不算结束 | `RetainedOperation`：`result` / `read()` / `service()` 三件套 |

## Mental Model

三个正交维度：

1. **谁拥有什么**：`WorkerTaskPoolCore` 拥有准入与结算**顺序**；`WorkerTaskHost` 拥有创建、记账、内存预算、共享算力、临时目录；worker 侧 `serveOwnedWorkerTasks` 拥有执行与资源关闭。包不 import 宿主的 `src/infra`，只依赖注入的契约。
2. **三种任务形态**：plain（一次性）→ owned（结果与保管分离）→ retained（连 Promise 反应都不需要）。同一份 `enqueue` 生成同构的 `Task` 对象，差别只在 `owner` 字段有没有、以及结算走哪条分支。
3. **三层栅栏**：准入（任务数/字节/共享算力）→ 原生段（受保护操作计数）→ 退休（14 种原因，两段式，可重试）。取消与关闭必须按这个顺序穿过三层，不能跳。

<div style="text-align: center;">

![](./img/openclaw-worker-runtime.svg)

</div>

<p style="text-align: center;">图 1. 一个调度器的三段栅栏：准入三预算 → 派发与宿主对话（含让出）→ 结算与退休；左下是原生段位图与 AsyncResource 归属，右下是 worker 侧 server 的会话与资源通道。</p>

一个贯穿全册的判据：**"结果出来了"和"这件事结束了"是两件事**。源码里几乎所有复杂度都在维护这个差别——`onExecutionSettled`、`slot.completions`、`artifactCleanups`、`retirementFailed` 都是它的产物。

## One Scheduler, Three Task Entries

`enqueue` 构造的 `Task` 对象有四十多个字段，把一条任务的一生全部拍平在一个结构上：

```ts
const task: Task<Input, Output> = {
  promise, resolve, reject,
  read: () => completion.operation.read(),
  id: ++this.nextTaskId,
  runInContext: captureWorkerTaskContext(),
  inputConsumed: false,
  progressNotified: false,
  executionNotified: false,
  exchangeSequence: 0,
  input,
  options: { ...options },
  abort, done: false, admitted: false,
  ...(owned ? { owner: { closed: false, retire: false } } : {}),
  inputBytes,
  enqueuedAt: performance.now(),
  transferMs: 0,
  hostWaitMs: 0,
};
```

四个 `boolean` 标记各管一处幂等：`inputConsumed`（输入只能释放一次）、`progressNotified`、`executionNotified`（结算回执只发一次）、`admitted`（准入只扣一次）。

`owned` 与 `retained` 的分岔只有一处：

```ts
startTask(input, options) {
  if (!this.ownerOptions.retainedTransport) {
    throw new WorkerTaskError("Retained tasks require their native lifetime transport", "unavailable");
  }
  const task = this.enqueue(input, options, true);
  return retainWorkerTask(task, this.ownedSettlement, () => this.service());
}
```

`retainedTransport` 指的是宿主为 worker 建的那条独立消息通道——没有它，"保留任务"就只能在 Promise 上等，那不叫 retained。

## Admission: Three Budgets Stacked

```ts
export const DEFAULT_WORKER_PENDING_TASKS = 128;
export const DEFAULT_WORKER_PENDING_BYTES = 256 * 1024 * 1024;
```

三层判定，顺序固定（`checkCapacity`）：

1. `taskCount >= maxPendingTasks` → `pool pending tasks: …`
2. `byteCount + inputBytes > maxPendingBytes` → `pool pending bytes: …`
3. 有共享算力时 `shared.admit(inputBytes)` / `shared.canAdmit(inputBytes)` → `shared compute pending …`

拒绝时的错误是 `WorkerTaskError(code: "overloaded")`，消息带标签与数字：`worker task capacity reached [task=… pool pending bytes: pendingBytes=… maxPendingBytes=… inputBytes=…]`。它还挂两个东西：

```ts
return new WorkerTaskError(message(detail), "overloaded", {
  capacityAvailable: this.waitForCapacity(inputBytes),
  recheckCapacity: () => {
    // A wakeup is a hint. Another reader may have consumed a different budget.
    const blocked = !this.closed && this.checkCapacity(inputBytes, "recheck");
    …
  },
});
```

注释那句是设计要点：**唤醒只是提示**。同一个 `capacityAvailable` 会被多个等待者共享（`waiters` 按 `inputBytes` 去重），醒来后必须重新核对，因为别人可能已经吃掉了那份预算。`waitForCapacity` 还有一条封顶：请求字节数本身就超过池上限（或超过 256 MiB 共享上限）时返回 `undefined`——这种任务**永远等不到**，不该给它一个永不 resolve 的 promise。

### pointRead Combines Two Privileges

```ts
export function enqueueWorkerTask<T extends Pick<ClassedTask, "options">>(queue: T[], task: T) {
  const firstBulk = task.options.pointRead
    ? queue.findIndex((queued) => !queued.options.pointRead)
    : -1;
  queue.splice(firstBulk === -1 ? queue.length : firstBulk, 0, task);
}
```

`pointRead` 不是"便宜的读"，它是三条特殊规则的开关：

| 规则 | 位置 | 效果 |
| :--- | :--- | :--- |
| 插队 | `enqueueWorkerTask` | 插到第一个非 pointRead 之前，永远先于 bulk |
| 不占字节 | `admitTask` 直接返回 `undefined` | 不消耗 256 MiB 预算 |
| 可超上限 | `workerLimit = bulkLimit() + Number(pointRead)` | 允许比软上限多开一个 worker |

代价是**禁止回调**：

```ts
if (pointRead) {
  return onRequest || onRequestSync
    ? new TypeError("Point reads carry their facts and cannot call back into the host")
    : undefined;
}
```

特权必须付代价，否则"点读"就成了绕过全部准入的后门。

### Shared Compute: A Cross-Pool CPU Budget

```ts
acquire(resume, requestCheckpoint) {
  if (active.size >= limit || (!draining && waiting.size)) {
    waiting.add(resume);
    requestCheckpoints();
    return undefined;
  }
  const permit = { requestCheckpoint };
  active.add(permit);
  return permit;
}
```

三个细节：

1. **先来后到优先于空位**。只要 `waiting` 非空，新来的也得排队——否则会饿死老等待者。
2. **`drain()` 有单飞保护**（`draining` 标记）。在 drain 过程中拿到的 permit 触发 `release` 会重入，没有这个标记会递归。
3. **`requestCheckpoints` 按需求数广播**：`let demand = waiting.size`，每成功请求一个 checkpoint 就 `--demand`，够了就停——不会把所有在跑的任务都打扰一遍。

## Memory Budget: floor Plus growth

```ts
const bulkLimit = () => (budget ? Math.min(maxWorkers, budget.floor + growth) : maxWorkers);

workerLimit(task, activeTasks) {
  const pointRead = task.options.pointRead === true;
  if (budget && !pointRead && activeTasks >= bulkLimit() && bulkLimit() < maxWorkers) {
    if (budget.admitGrowth()) {
      growth++;
    } else if (task.memoryWaitStartedAt === undefined) {
      task.memoryWaitStartedAt = performance.now();
      budget.waitStarted();
    }
  }
  return bulkLimit() + Number(pointRead);
}
```

`floor` 是宿主给的地板（当前内存允许常驻几个 worker），`growth` 是本池申请到的额外额度，**只能一个一个要**（`admitGrowth` 返回 false 就记一次内存等待并停）。回收逻辑在 `sync` 里：

```ts
const held = budget ? Math.max(0, slots - budget.floor) : 0;
if (budget && growth > held) {
  budget.releaseGrowth(growth - held);
  growth = held;
}
```

实际开着的 worker 少于"地板 + 额度"时，多余的额度立刻还回去。`budget.isCurrent() === false`（宿主换了代）则整个预算作废、`growth` 归零。

内存压力回收走另一条路：`channel("openclaw.memory.critical")`。只有 `idleTimeoutMs > 0` 时才订阅（`createWorker` 里），回收条件 `isWorkerIdleForPressure` 是"空闲 ≥ 1 秒，或 critical 直接算数"，并且跳过还有未结资源关闭的 worker。

## Dispatch: One while Loop Sets the Order

`dispatch()` 的判断顺序就是调度语义：

```
closed / rotation 中 → 不派
memory.workerLimit(nextTask, activeTasks) → 本次允许的并发数
preferredIdle（retainedTransport 时保留的空闲槽）→ 优先复用它
否则找第一个「无任务 + 未退休 + 未退休失败 + （有启动失败时必须有 worker）」的槽
找不到槽：
    bootstrap 有失败 → rejectQueued（把队列整体失败掉）
    槽数已达 workerLimit → 对「已发请求但未发出响应」的任务施加 pressure.abort()，然后 return
computeCapacity.acquire(...) → 拿不到 permit 就 return
建槽 → clearIdle → shift 任务 → memory.dispatched → activeTasks++ → 重新计时 → prepareWorkerTaskInput
```

两处容易读错：

- **找槽时每个候选都重新判一次 `activeTasks < workerLimit`**，因为循环体里 `activeTasks` 可能刚变。
- **让出（pressure.abort）用 `contenders` 计数**，初值是队列长度，最多只能打断这么多条——不是无差别地把所有等宿主的任务都催一遍。

## Host Conversation: Three Messages

worker 侧发三种消息给宿主，宿主回两种：

| 方向 | 消息 | 语义 |
| :--- | :--- | :--- |
| worker → host | `{status:"request", taskId, id, value}` | 请求宿主提供数据 |
| worker → host | `{status:"consumed", taskId, id}` | 回执：`id=0` 是输入已消费，`id=n` 是第 n 个响应已消费 |
| worker → host | `{status:"notification", taskId, value}` | 单向进度，不占 exchange |
| host → worker | `{taskId, responseId, input}` | 响应 |
| host → worker | `{taskId, input, nativeSections, taskContext, …}` | 派发 |

序列号是硬约束：

```ts
if (
  (!task.options.onRequest && !task.options.onRequestSync) ||
  task.exchange ||
  !Number.isSafeInteger(message.id) ||
  message.id !== task.exchangeSequence + 1
) {
  this.fail(slot, new WorkerTaskError("invalid worker exchange", "unavailable"));
  return;
}
```

**必须严格连续**，跳号即判协议违规——不是"忽略这条"，而是整条任务失败。同理 `consumed` 的 id 必须对得上当前 exchange，否则 `invalid worker consumption receipt`。

响应回来时（`accept`）顺序很重要：

```ts
const accept = (response) => {
  if (!task.done && task.deadline !== undefined && performance.now() >= task.deadline) {
    this.timeout(task);        // 已过期的响应不算数
  }
  if (task.done || slot.task !== task || slot.retiring) { …只做 onConsumed… }
  finishWorkerTaskWaits(task);
  exchange.onConsumed = response.onConsumed;
  exchange.sent = true;
  armWorkerTaskTimeout(task, response.timeoutMs, this.timeout);   // 响应可以重设预算
  slot.worker!.postMessage({ taskId, responseId: exchange.id, input: response.input }, response.transferList);
};
```

过期的响应不会"晚到也算"，但它的 `onConsumed` 仍会被调用（推到 `slot.completions` 或立刻执行）——**缓冲区必须还回去**，即使这个响应已经没用了。

## Yielding: yieldSignal and checkpoint

两条让出通道，语义不同：

| 触发 | 机制 | 能做什么 |
| :--- | :--- | :--- |
| 队列积压 | `dispatch` 里对未发出的 exchange 调 `pressure.abort()` | 让宿主把等待中的工作挪到队列尾部 |
| 共享算力紧张 | `acquire(resume, requestCheckpoint)` 的回调 | 同上，但由别的池的等待者触发 |

`pressure.signal` 就是以 `yieldSignal` 名字交给宿主回调的：

```ts
const context = {
  signal: (task.controller ??= new AbortController()).signal,
  yieldSignal: exchange.pressure.signal,
};
```

边界很硬：**让出不等于取消**。README 的原话是 `queue pressure does not grant permission to cancel its underlying work`。宿主收到 `yieldSignal` 后应该做的是"把等待中的活排到队尾再回来"，而不是终止那个操作——因为那个操作有自己的生命周期，可能已经产生了不可撤销的效果。

## Cancellation and Native Segments: Int32 Plus Atomics

`WorkerNativeSectionState` 是一个 `Int32Array`，背后是 `SharedArrayBuffer`——主线程与 worker 线程共享同一格：

```ts
const CANCELLED = 1;
const SECTION = 2;

function acquireWorkerNativeSection(state, isActive) {
  for (;;) {
    const observed = Atomics.load(state, 0);
    assertWorkerTaskActive(observed, isActive);
    if (Atomics.compareExchange(state, 0, observed, observed + SECTION) === observed) break;
  }
  let released = false;
  return () => {
    if (released) return;
    released = true;
    Atomics.sub(state, 0, SECTION);
    Atomics.notify(state, 0);
  };
}
```

一个 `int32` 同时装两种信息：**最低位是取消标志，其余位是正在进行的原生段计数**（`+2` 每次）。所以：

- `cancelWorkerNativeSections` = `Atomics.or(state, 0, CANCELLED)` + `notify`
- `areWorkerNativeSectionsSettled` = `Atomics.load(state, 0) < SECTION`（取消位置 1 后计数位仍在，只要没有段就是 `< 2`）
- `waitForWorkerNativeSections` 用 `Atomics.waitAsync` 循环等到计数清零

为什么必须是共享内存：worker 正在执行一段**同步**原生调用时，事件循环是停的，`postMessage` 送不进去。只有共享一格里的一位，才能被主线程"写进去"、被 worker 在下一个检查点上"读出来"。

`runNativeSection` 的顺序也是刻意的：

```ts
runNativeSection: async (operation) => {
  const release = acquireWorkerNativeSection(state, isActive);
  let result;
  try { result = await operation(); } finally { release(); }
  throwIfCancelled();     // 跑完了也要再查一次
  return result;
},
```

**释放之后再查一次取消**：一段受保护操作可能跑完了，但期间已经被取消——这时返回值不能当成功交付。

## Retirement: 14 Reasons, Two-Phase Progress

```ts
export type WorkerRetirementReason =
  | "idle_timeout" | "memory_pressure" | "closed" | "eviction" | "idle-expiry"
  | "dispose" | "shutdown" | "crash" | "gc-thrash" | "gc-storm" | "rotation"
  | "cancelled" | "failure" | "exit";
```

`startRetire` 的 `advance` 是一个显式状态推进器（不是 async 函数），每一步都可以中断再续——因为必须能被 `service()` 从外部推动：

```
slot.creating            → 等（worker 还在建）
nativeSections 未结算     → 等（受保护操作还在跑）
flushWorkerDiagnostics   → 等
native.stop() 或 worker.terminate()  → 等
host.workerStopped       → 等
slot.retired = true
releaseResources()       → 记进 artifactCleanups，不阻塞退休
removeAllListeners / slots.delete / 执行 slot.completions
dispatch()
```

失败路径：`slot.retirementFailed = true`，清掉 `slot.retiring`，调 `onRetirementFailure`，然后 `retryFailedRetirements()` 可以重试——**退休失败不丢保管权**，这是能重试的前提。

### idle: A Five-Minute Warm Window

```ts
const WORKER_WARM_WINDOW_MS = 5 * 60_000;

const timeoutMs = burst
  ? warmBurstSlot === slot ? idleMs * 3 : idleMs
  : warmSlot === slot ? Math.max(idleMs, WORKER_WARM_WINDOW_MS) : idleMs;
```

规则读起来像一个经验曲线：**刚退休过一个 worker 的 5 分钟内，新空闲的那个算"暖槽"，给它 `max(idleMs, 5min)`**——因为刚过一轮 GC/重建，再砍就是纯粹浪费启动成本。burst 槽（除主槽以外的）拿 `idleMs × 3`。

`retainOneIdleWorker` 时还有一条：只保留**最新**的空闲槽，第二个空闲下来的槽进来的瞬间，前一个立刻退休。

### rotation: Generational Handover

```ts
startRotate() {
  const rotationSlots = [...slots];
  const tasks = rotationSlots.flatMap((slot) => (slot.task ? [slot.task] : []));
  // 1. 等所有在飞任务读出来不再是 pending
  // 2. 全部 startRetire(slot, "rotation")
  // 3. startJoinArtifacts() 等资源清理
  // 4. rotation = undefined; onRotationComplete(); dispatch()
}
```

`dispatchAllowed` 是 `rotation === undefined && !rotationFailed`——换代期间**整个池停止派发**，这是 `rotate()` 能保证"新一代全是新 worker"的关键。换代成功还会 `bootstrap.reset()`，把之前 latch 住的启动失败清掉。

## Settlement: Three Different Things

| 事实 | 谁记录 | 释放了什么 |
| :--- | :--- | :--- |
| 任务结果 | `task.resolve/reject` | 什么都没释放 |
| 执行回执 | `onExecutionSettled({ retired })` | 执行槽位 |
| 资源释放 | `close()` / `release()` 或 `artifactCleanups` | worker、临时目录、数据库句柄 |

`finish()` 是所有结束路径的汇合点，它先做账再分支：

```ts
const { slot, complete, resolveFailure } = createWorkerTaskCompletion(
  task, this.completion, error, value, { budget: this.memory.budget, retire },
);
if (task.owner) {
  if (!error) task.resolve(value as Output);
  else if (!resolveFailure || task.preparation) task.reject(resolveFailure?.() ?? error);
  if (error || retire) void closeOwnedWorkerTask(task, this.ownedSettlement).catch(() => undefined);
  return;                      // owned：resolve 之后还要走 close
}
if (slot) {
  slot.task = undefined;
  this.activeTasks--;
  if (retire) {
    (slot.completions ??= []).push(complete);
    void this.retirement.retire(slot, "failure").catch(…);
    return;                    // 普通任务但要求退休：complete 延后到退休完成
  }
}
complete();
this.dispatch();
if (slot && !slot.task && !slot.retiring) this.idle(slot);
```

**`slot.completions` 是个延后队列**：槽要退休时，任务的 `complete` 不立刻执行，而是推到槽上，等 `startRetire` 走完 `slots.delete` 前统一触发。这样"输入释放"发生在 worker 确实停掉之后。

### The Special Path When preparation Is Incomplete

输入可以是工厂函数（`() => Input | Promise<Input>`），所以 `finish` 可能在准备还没完时就被调用（超时、取消）。此时：

```ts
const cleanup = Promise.withResolvers<void>();
completion.preparationCleanups.set(task, cleanup.promise);
…
void preparation.promise.then(() => {
  const failure = complete();
  completion.preparationCleanups.delete(task);
  completion.releaseAdmission(task);   // 准入在准备结束后才释放
  cleanup.resolve();
});
```

**准入一直持有到准备结束**：否则"取消 → 立刻释放字节预算 → 新任务进来"会让实际内存峰值翻倍。

### RetainedOperation: Progress Without a Promise Reaction

```ts
export type RetainedOperation<T> = {
  readonly result: Promise<T>;
  read(): RetainedOutcome<T>;      // pending | fulfilled | rejected
  service(): void;                 // 请推进一次
};
```

`driveRetainedOperation` 是它所有组合子（`map` / `flatMap` / `finally`）的底座，核心是一个 `servicing` 重入锁：

```ts
function service() {
  if (servicing || completion.operation.read().status !== "pending") return;
  servicing = true;
  try { advance(completion, serviceInContext); }
  catch (error) { completion.reject(onError ? onError(error) : error); }
  finally { servicing = false; }
}
```

`flatMap` / `finally` 里都保留了 `child` 引用，并且 `void child.result.then(service, service)` ——**Promise 只是"再来推一次"的通知，不是唯一的推进路径**。这就是"宿主在同步循环里也能推进结算"的实现方式。

## Async Context: A Warm Worker Must Not Cling to Its First Caller

两层上下文，来源不同：

```ts
const runInWorkerPoolContext = AsyncLocalStorage.snapshot();       // 池级
export function captureWorkerTaskContext() {                        // 任务级
  const context = new AsyncResource("OpenClaw.WorkerTask");
  return (operation) => context.runInAsyncScope(operation);
}
```

| 阶段 | 用哪个 context | 理由 |
| :--- | :--- | :--- |
| 输入准备、宿主回调、取消观察、结算回调 | 任务 context | 这些是"调用方的事" |
| 建 worker、idle 定时器、退休 | 池 context | 热 worker 不能永久持有第一个调用方的上下文 |

释放时的关键一行在 `ownedSettlement.release` 里：

```ts
task.runInContext = runInWorkerPoolContext;
```

**把任务的 context runner 换回池级**，这样 handle 还能被读（`read()`），但调用方可以被 GC。README 明确要求：不要共享闭包捕获那个 `AsyncResource`，也不要手动 destroy——自动 destroy 由 GC 提供，它只是"上下文不再可达"的通知，**不是**执行或资源释放的回执。

## Timeouts: Two Start Points and a Host Budget

```ts
task.deadline = Math.min(
  task.options.hostTimeout !== "owner" && task.options.timeoutMs !== undefined
    ? (task.deadline ??
        (task.options.timeoutFrom === "dispatch" ? now : task.enqueuedAt) +
          resolveTimerTimeoutMs(task.options.timeoutMs, 60_000))
    : Infinity,
  now + resolveTimerTimeoutMs(timeoutMs, 60_000),
);
```

- **默认从入队算**（`enqueuedAt`）；`timeoutFrom: "dispatch"` 从拿到槽位算。两种都在 `dispatch` 和 `enqueue` 各调一次 `armWorkerTaskTimeout`，靠 `from` 参数过滤。
- **`hostTimeout: "owner"`**：宿主请求期间清掉 timer（`clearTimeout(task.timer); task.deadline = undefined;`），响应回来再用 `response.timeoutMs` 重新武装。Code Mode 就是这么用的——它的审批暂停不该计入任务预算。
- **`Math.min` 保证只收紧不放松**：响应能缩短预算，不能延长。

超时错误的 `stage` 是推断出来的，不是记的：

```ts
const stage = slot.ready === false ? "startup"
  : task?.exchange ? "exchange"
  : progressObserved ? "running"
  : "unconfirmed";
```

`progressObserved` = `ready === true || inputConsumed || progressNotified || exchangeSequence > 0`。宿主回调超时还会额外打一条警告码：

```ts
process.emitWarning(error.message, { code: "WORKER_HOST_CALLBACK_TIMEOUT" });
```

操作名有白名单式校验（`/^[a-zA-Z][a-zA-Z0-9._:-]{0,95}$/`），`unknown` 会退成 worker 文件名（截断 96 字符）——**警告里永不带请求载荷**。

## Worker Side: One Session at a Time

`serveOwnedWorkerTasks` 用一个 `active` 变量把并发钉死：

```ts
if (active) {
  throw new Error("overlapping worker tasks");
}
```

一个 worker 同时只服务一条任务，这是池调度的前提（池按"槽 = worker"记账）。

### The Synchronous Fast Path

```ts
if (synchronousHandler && !message.interactive && pendingResourceClosures === 0) {
  control.throwIfCancelled();
  host.installTaskContext(message.taskContext);
  const value = synchronousHandler(message.input);
  active = undefined;
  reply(task, value);
  …
}
```

`handler` 传对象（`{ synchronousStateless }`）而不是函数时，纯同步任务可以完全不进微任务队列——省掉一次 tick，也省掉 `observeWorkerTaskCancellation` 的开销。三个条件缺一不可：有同步实现、不是交互式（不需要 channel）、没有待结的资源关闭。

### Resource Shutdown Uses a Dedicated Port

任务消息流和资源关闭消息流是两条通道：

```ts
worker.postMessage({ closeResource: true, key, resourcePort: port2 }, [port2]);
```

worker 侧收到后，用 `resourcePort` 回执 `{ ok: true }` 或 `{ ok: false, error, detail }`。宿主侧 `startCloseWorkerTaskResources` 里同时监听三件事：`message`（回执）、`close`（端口断了 → 走退休）、`exit`（worker 没了 → 直接算完成）。三条路都指向同一个 `finish()`，靠 `settled` 标记幂等。

`closesBesideExecution(key)` 决定这次资源关闭要不要排在当前执行后面：返回 true 就**不等** `execution`，与执行并行。

### retireOnError: When a Whole Worker Retires

```ts
const fail = (task, error) => {
  if (options.retireOnError) { retiring = true; return; }   // 不回复 failed
  postTaskMessage(port, { status: "failed", taskId: task.taskId, error: … });
};
```

`retireOnError` 的语义是"这次失败让原生状态不可信"：

1. **不发布可复用的 failed 响应**（避免宿主以为这只 worker 还能接活）
2. 等所有 `resourceClosures`（在 execution promise 之外等，避免自己等自己）
3. 调 `host.onRetire?.()`
4. 关任务端口与启动端口（同一个端口时只关一次）
5. `process.exitCode = 1`

普通失败则相反：回 `failed`，worker 继续服务下一条。

### requiresReady: A Latch for Startup Failure

私有 served transport 会在 host 上声明 `requiresReady`，worker 侧只在**装好消息监听器之后**才 `onReady()`：

```ts
if (!receivedStartup) {
  receivedStartup = true;
  const taskPort = host.selectStartupPort?.(message);
  if (taskPort) {
    port.off("message", receive);
    port = taskPort;                    // 专用任务端口
    host.initialize(port);
    port.on("message", receive);
    host.onReady?.();
    return;
  }
}
```

`bootstrap.fail()` 会把错误 latch 住，并且**只在没有健康 ready 槽时才让新提交直接失败**：

```ts
const admissionError = () =>
  failure && ![...slots].some((slot) => slot.ready === true && !slot.retiring && !slot.retirementFailed)
    ? failure : undefined;
```

健康的兄弟槽继续服务，新任务不会反复试着建 worker；`rotate()` 成功或新建池会 `reset()` 清掉 latch。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| 默认并发就是 CPU 核数 | `maxWorkers = host.maxWorkers ?? options.maxWorkers ?? availableParallelism()`——宿主可以覆盖，且内存预算还会再压一层 |
| `pointRead` 只是"便宜的读" | 它是三重特权（插队、不占字节、可超上限 1）加一条禁令（禁止 host 回调） |
| 池上限只有一个数 | 任务数 128、字节 256 MiB、共享算力 limit 三层，逐层判 |
| 取消任务就立刻停 worker | 取消先关原生段准入，受保护操作跑完（`< SECTION`）才停 |
| 结果 resolve 了就算结束 | owned/retained 的 result 与保管权分离，`close()`/`release()` 才 join 清理 |
| idle 超时是个固定值 | 5 分钟暖窗内 `max(idleMs, 5min)`，burst 槽 `idleMs × 3`，内存压力 1 秒门槛 |
| 超时只有一种起算 | `timeoutFrom: "enqueue"`（默认）与 `"dispatch"` 两种；`hostTimeout: "owner"` 期间不计时 |
| 队列压力等于取消任务 | 只是 `yieldSignal` 检查点请求，无权取消宿主操作本身 |
| 资源关闭和任务结果同一条通道 | 资源关闭用独立 `MessagePort` + `{ok}` 回执，与任务流分开 |
| 任务失败就整只 worker 退役 | 普通失败回 `failed` 继续服务；只有 `retireOnError` 才退役 |
| 退休失败就只能放弃 | `retirementFailed` 保留保管权，`retryFailedRetirements()` 可重试 |

## 读这一册要记住的三件事
1. **准入有三层，特权有代价**：128 / 256 MiB / 共享算力；`pointRead` 换来的插队与超限，代价是禁止任何宿主回调。
2. **取消是两段式，原生段是位图**：`CANCELLED=1` / `SECTION=2` 挤在同一个 `Int32` 里，共享给 worker 线程——因为同步原生调用期间 `postMessage` 送不进去。
3. **结算 ≠ 结果**：`onExecutionSettled`、`slot.completions`、`artifactCleanups`、`retirementFailed` 四个结构分别在维护"执行结束了"与"资源真的释放了"之间的差。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md)
- [Worker](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Worker.md)
- [IdProtocol](/docs/CS/AI/LLM/Agent/Product/OpenClaw/IdProtocol.md)
- [AiCore](/docs/CS/AI/LLM/Agent/Product/OpenClaw/AiCore.md)
- [MemoryHostSdk](/docs/CS/AI/LLM/Agent/Product/OpenClaw/MemoryHostSdk.md)
- [PluginSDK](/docs/CS/AI/LLM/Agent/Product/OpenClaw/PluginSDK.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [Node.js worker_threads](https://nodejs.org/api/worker_threads.html)
- [Atomics.waitAsync](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Atomics/waitAsync)
- [AsyncResource](https://nodejs.org/api/async_context.html)
- [Piscina](https://github.com/piscinajs/piscina)
- [Tinypool](https://github.com/tinylibs/tinypool)
