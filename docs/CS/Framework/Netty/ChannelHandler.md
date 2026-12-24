## Introduction

`ChannelPipeline` 是 Netty 唯一的事件总线：**入站事件从 head 往后走，出站动作从 tail 往前走**，两个方向最后都落在 `HeadContext` 持有的 `Unsafe` 上。链表里的节点不是 `ChannelHandler`，而是 `ChannelHandlerContext`——handler 只提供回调，节点负责"我是谁、我在哪、我该不该被执行"。

这层间接决定了很多表象：

- 同一个 handler 实例可以被多个 Channel 共享，但**每个 Channel 有各自的 ctx**，状态才不会串；
- 事件不是"遍历链表"，而是"按 `executionMask` 找下一个有资格的节点"，中间节点被直接跳过；
- 用户方法（`ctx.write` / `ctx.fireChannelRead`）看起来是转发，实际每次都重新做一次"找下一个 + 判线程"。

本文口径取自本地 `netty-4.2.22.Final`，不引行号。4.2 这一块改动很大——**静态 `invokeXxx` 全部消失**，分派逻辑搬进了 `AbstractChannelHandlerContext` 的实例方法，下文会逐条对照。

## Source Baseline

| 类 | 职责 |
| :--- | :--- |
| `ChannelPipeline` / `DefaultChannelPipeline` | 契约 + 双向链表实现；`addXxx` / `remove` / `replace` / `fireXxx`；`HeadContext`、`TailContext` |
| `AbstractChannelHandlerContext` | 链表节点：`prev`/`next`、`handlerState`、`executionMask`、`executor`；事件分派与 outbound 转发的实际实现 |
| `ChannelHandlerMask` | 把"这个 handler 会处理哪些事件"算成一个 int 位图 |
| `ChannelHandlerAdapter` | `@Sharable` 判定与 `added` 标记（防重复添加） |
| `HeadContext` / `TailContext` | 两个哨兵：前者持 `unsafe`，后者兜底并 `release` |
| `ByteToMessageDecoder` / `MessageToMessageDecoder` | 字节→消息、消息→消息的解码基类 |
| `LengthFieldBasedFrameDecoder` | 长度字段粘包/半包处理的标准实现 |
| `SimpleChannelInboundHandler` | 按类型过滤 + 自动 release 的入站适配器 |
| `ChannelInitializer` | 一次性装配 pipeline 后自删 |
| `IdleStateHandler` / `WriteTimeoutHandler` / `FlushConsolidationHandler` | 空闲检测 / 写超时 / flush 合并 |
| `AbstractTrafficShapingHandler` | 读写限速（用 `autoRead` 做暂停与恢复） |

## ChannelPipeline

### Two Sentinels

```java
    protected DefaultChannelPipeline(Channel channel) {
        this.channel = ObjectUtil.checkNotNull(channel, "channel");
        succeededFuture = new SucceededChannelFuture(channel, null);
        voidPromise = new VoidChannelPromise(channel, true);

        tail = new TailContext(this);
        head = new HeadContext(this);

        head.next = tail;
        tail.prev = head;
    }
```

构造完就只有两个节点：`head` 与 `tail` 首尾相接。`succeededFuture` / `voidPromise` 是给"不需要真实结果的出站调用"准备的复用对象——`ctx.write(msg, ctx.voidPromise())` 就不会每次 new 一个 promise。

链表的四个插入点（`addFirst0` / `addLast0` / `addBefore0` / `addAfter0`）只改四个指针，真正复杂的部分在"插入之后什么时候调 `handlerAdded`"（见 Adding Handlers）。

### The Canonical Diagram

`ChannelPipeline` 的类注释里有一张图，是理解两个方向的标准参照：

```text
 *                                                 I/O Request
 *                                            via {@link Channel} or
 *                                        {@link ChannelHandlerContext}
 *                                                      |
 *  +---------------------------------------------------+---------------+
 *  |                           ChannelPipeline         |               |
 *  |                                                  \|/              |
 *  |    +---------------------+            +-----------+----------+    |
 *  |    | Inbound Handler  N  |            | Outbound Handler  1  |    |
 *  |    +----------+----------+            +-----------+----------+    |
 *  |              /|\                                  |               |
 *  |               |                                  \|/              |
 *  |    +----------+----------+            +-----------+----------+    |
 *  |    | Inbound Handler N-1 |            | Outbound Handler  2  |    |
 *  |    +----------+----------+            +-----------+----------+    |
 *  |              /|\                                  .               |
 *  |               .                                   .               |
 *  | ChannelHandlerContext.fireIN_EVT() ChannelHandlerContext.OUT_EVT()|
 *  |        [ method call]                       [method call]         |
 *  |               .                                   .               |
 *  |               .                                  \|/              |
 *  |    +----------+----------+            +-----------+----------+    |
 *  |    | Inbound Handler  2  |            | Outbound Handler M-1 |    |
 *  |    +----------+----------+            +-----------+----------+    |
 *  |              /|\                                  |               |
 *  |               |                                  \|/              |
 *  |    +----------+----------+            +-----------+----------+    |
 *  |    | Inbound Handler  1  |            | Outbound Handler  M  |    |
 *  |    +----------+----------+            +-----------+----------+    |
 *  |              /|\                                  |               |
 *  +---------------+-----------------------------------+---------------+
 *                  |                                  \|/
 *  +---------------+-----------------------------------+---------------+
 *  |               |                                   |               |
 *  |       [ Socket.read() ]                    [ Socket.write() ]     |
 *  |                                                                   |
 *  |  Netty Internal I/O Threads (Transport Implementation)            |
 *  +-------------------------------------------------------------------+
```

图里有两点值得注意：**inbound 是"自下而上"**（编号从 1 到 N 的方向就是从 socket 读到的方向一路往上），**outbound 是"自上而下"**（1 到 M 是从业务调用出发往下直到 socket）。同一张图左侧和右侧不是同一条链路，而是同一条链表的两个遍历方向。

<div style="text-align: center;">

![Pipeline 的三层与两个方向](./img/pipeline-anatomy.svg)

</div>

<p style="text-align: center;">图 1. Pipeline 的三层分工与两个传播方向：Pipeline 只编排，Context 是带状态位的节点，Handler 才是业务；箭头才是运行期方向。</p>

### Handler vs Context

分工只有一句话，但后果很长：

| 谁 | 有什么 | 没有什么 |
| :--- | :--- | :--- |
| `ChannelHandler` | 回调方法（`channelRead` / `write` ...） | 不知道邻居是谁，不知道自己在第几位 |
| `ChannelHandlerContext` | `prev`/`next`、`handler`、`executor`、`handlerState`、`executionMask` | 不实现业务逻辑 |

所以"handler 里拿到 ctx"不是为了方便调用 pipeline，而是**为了拿到自己这个位置**：`ctx.write(msg)` 从当前位置往前发出站，`ctx.pipeline().addLast(...)` 从 pipeline 的角度插入，`ctx.channel()` 回到 Channel。

`ctx.attr(key)` 的存储位挂在 ctx 上而不是 handler 上——这正是 `@Sharable` 能安全工作的前提：共享的是 handler 实例，状态在各 ctx。

## Adding Handlers

### internalAdd

4.2 把四个插入方法合并成了一个 `internalAdd`，用 `AddStrategy` 枚举区分：

```java
    private ChannelPipeline internalAdd(EventExecutorGroup group, String name,
                                        ChannelHandler handler, String baseName,
                                        AddStrategy addStrategy) {
        final AbstractChannelHandlerContext newCtx;
        synchronized (this) {
            checkMultiplicity(handler);
            name = filterName(name, handler);

            newCtx = newContext(group, name, handler);

            switch (addStrategy) {
                case ADD_FIRST:
                    addFirst0(newCtx);
                    break;
                case ADD_LAST:
                    addLast0(newCtx);
                    break;
                case ADD_BEFORE:
                    addBefore0(getContextOrDie(baseName), newCtx);
                    break;
                case ADD_AFTER:
                    addAfter0(getContextOrDie(baseName), newCtx);
                    break;
                default:
                    throw new IllegalArgumentException("unknown add strategy: " + addStrategy);
            }

            // If the registered is false it means that the channel was not registered on an eventLoop yet.
            // In this case we add the context to the pipeline and add a task that will call
            // ChannelHandler.handlerAdded(...) once the channel is registered.
            if (!registered) {
                newCtx.setAddPending();
                callHandlerCallbackLater(newCtx, true);
                return this;
            }

            EventExecutor executor = newCtx.executor();
            if (!executor.inEventLoop()) {
                callHandlerAddedInEventLoop(newCtx, executor);
                return this;
            }
        }
        callHandlerAdded0(newCtx);
        return this;
    }
```

`return this` 有三处，**每处都对应一个"现在还不能调 handlerAdded"的理由**：

- `!registered`：Channel 还没注册到 loop，handler 可能依赖 `channel.active()` 之类的信息，只能先挂起（`callHandlerCallbackLater` 把回调排队，首次注册时统一补调）；
- `!executor.inEventLoop()`：本次调用不在该 handler 自己的 executor 上（用了 `EventExecutorGroup` 的业务线程池），要投递过去；
- 落在 `synchronized` 块外的那次 `callHandlerAdded0`：线程对、已注册，可以当场调。

链表改动在锁内，回调在锁外——`handlerAdded` 里如果再往同一个 pipeline 加 handler，不会死锁（`synchronized` 是可重入的，但把回调放到锁外本来就避免了长时间持锁）。

### Names and Multiplicity

```java
    private static void checkMultiplicity(ChannelHandler handler) {
        if (handler instanceof ChannelHandlerAdapter) {
            ChannelHandlerAdapter h = (ChannelHandlerAdapter) handler;
            if (!h.isSharable() && h.added) {
                throw new ChannelPipelineException(
                        h.getClass().getName() +
                        " is not a @Sharable handler, so can't be added or removed multiple times.");
            }
            h.added = true;
        }
    }
```

三个要点：

- **只有 `ChannelHandlerAdapter` 及其子类被检查**。自己直接 `implements ChannelHandler` 的类会绕过这道检查——这是设计如此（自定义实现自己负责）；
- `added` 一旦置位就永不复位（`handlerRemoved` 不清它），所以"移出再添加同一个非 `@Sharable` 实例"也会抛异常。这与直觉相反，但语义是对的：**非 sharable 的实例只能属于一次装配**；
- `@Sharable` 只承诺"可以多管道共享"，不承诺"线程安全"。共享 handler 里写成员变量仍会串数据，正确姿势是把状态放 `ctx.attr`。

名字部分：`filterName` 先查重名，`generateName` 按类名生成并缓存（`nameCaches` 是 `FastThreadLocal<Map<Class<?>, String>>`）。所以 `p.addLast(new MyHandler())` 得到的名字是 `MyHandler#0` 这种形态，重名时自动变成 `MyHandler#1`。

### When handlerAdded Runs

`handlerAdded` 是"handler 真正可用"的起点，它的调用被夹在三层保护里：

```java
    final void callHandlerAdded() throws Exception {
        // We must call setAddComplete before calling handlerAdded. Otherwise if the handlerAdded method generates
        // any pipeline events ctx.handler() will miss them because the state will not allow it.
        if (setAddComplete()) {
            handler().handlerAdded(this);
        }
    }
```

注释说得很直白：**先置 `ADD_COMPLETE`，再调 `handlerAdded`**。否则 `handlerAdded` 里如果 fire 了事件，`invokeHandler()` 会因为状态还是 `ADD_PENDING` 而不进 handler，事件被静默跳过。

另一条触发路径是"注册时补调"，由 `register0` 和 `HeadContext.channelRegistered` 各触发一次（谁先到谁生效，`firstRegistration` 只放行一次）：

```java
    @Override
    public void channelRegistered(ChannelHandlerContext ctx) {
        invokeHandlerAddedIfNeeded();
        ctx.fireChannelRegistered();
    }
```

`invokeHandlerAddedIfNeeded` 内部先清 `firstRegistration`，再 `callHandlerAddedForAllHandlers()`——把注册前排队的 `PendingHandlerCallback` 依次执行。这也是 `ChannelInitializer` 能在 `handlerAdded` 里完成装配的前提（见 Built-in Handlers）。

## Event Dispatch

### fireXxx Is an Instance Method

4.1 的分派长这样：`fireChannelRead` 调静态 `invokeChannelRead(next, msg)`，静态方法判线程后调 `next.invokeChannelRead(m)`。4.2 把这些静态方法**全部删掉**，逻辑内联进实例方法：

```java
    @Override
    public ChannelHandlerContext fireChannelActive() {
        AbstractChannelHandlerContext next = findContextInbound(MASK_CHANNEL_ACTIVE);
        if (next.executor().inEventLoop()) {
            if (next.invokeHandler()) {
                try {
                    // DON'T CHANGE
                    // Duplex handlers implements both out/in interfaces causing a scalability issue
                    // see https://bugs.openjdk.org/browse/JDK-8180450
                    final ChannelHandler handler = next.handler();
                    final DefaultChannelPipeline.HeadContext headContext = pipeline.head;
                    if (handler == headContext) {
                        headContext.channelActive(next);
                    } else if (handler instanceof ChannelInboundHandlerAdapter) {
                        ((ChannelInboundHandlerAdapter) handler).channelActive(next);
                    } else {
                        ((ChannelInboundHandler) handler).channelActive(next);
                    }
                } catch (Throwable t) {
                    next.invokeExceptionCaught(t);
                }
            } else {
                next.fireChannelActive();
            }
        } else {
            next.executor().execute(this::fireChannelActive);
        }
        return this;
    }
```

这段代码浓缩了四个决定：

1. **先找下一个再判线程**：`findContextInbound` 是纯链表遍历 + 位运算，不碰 IO，所以在哪个线程上算都安全；
2. **`invokeHandler()` 为假就转发**：handler 还没 `ADD_COMPLETE`（或已移除），事件越过它继续往后走，而不是丢弃；
3. **调用点按 instanceof 分四档**：见下节；
4. **跨线程投递的是 `this::fireChannelActive`，不是 `next`**：在目标线程上会从当前节点重新 `findContextInbound` 一次。多算一遍遍历，换来的是"投递时不需要把 next 捕获成字段"，也避免了"投递瞬间链表被改动"的语义模糊。

### The Fast Path

源码里那句 `// DON'T CHANGE` 是有出处的。JDK-8180450（以及后续的 JEP 类工作）指出：**同一调用点如果反复遇到不同实现的接口方法，JIT 会退化成 megamorphic 调用，开销远高于虚方法**。pipeline 的分派点恰好是这种"永远很多人实现"的热点，所以 4.2 显式把调用点拆成四档，让最常见的两类能命中单态/双态内联：

| 档 | 判定 | 调用 |
| :--- | :--- | :--- |
| 1 | `handler == pipeline.head` | `headContext.channelActive(next)` —— 直接的具体类型调用 |
| 2 | `instanceof ChannelDuplexHandler` | duplex 是 concurrently 最常见的组合（编解码 + 业务） |
| 3 | `instanceof ChannelInboundHandlerAdapter` | 纯入站适配器，大多数业务 handler |
| 4 | 其他 | 退回 `ChannelInboundHandler` 接口调用 |

`fireChannelRead` / `fireChannelReadComplete` 的第 2 档用的是 `ChannelDuplexHandler`，`fireChannelActive` / `fireChannelWritabilityChanged` 用的是 `ChannelInboundHandlerAdapter`——差别只在于该事件在真实业务里更常出自哪种类型。

<div style="text-align: center;">

![一次入站事件的分派路径](./img/handler-dispatch.svg)

</div>

<p style="text-align: center;">图 2. 一次入站事件的分派路径：找下一个 → 判线程 → 判状态 → 四档分流；跨线程时投递回自己，在目标线程上重算一遍。</p>

### findContext and skipContext

```java
    private AbstractChannelHandlerContext findContextInbound(int mask) {
        AbstractChannelHandlerContext ctx = this;
        EventExecutor currentExecutor = executor();
        do {
            ctx = ctx.next;
        } while (skipContext(ctx, currentExecutor, mask, MASK_ONLY_INBOUND));
        return ctx;
    }

    private AbstractChannelHandlerContext findContextOutbound(int mask) {
        AbstractChannelHandlerContext ctx = this;
        EventExecutor currentExecutor = executor();
        do {
            ctx = ctx.prev;
        } while (skipContext(ctx, currentExecutor, mask, MASK_ONLY_OUTBOUND));
        return ctx;
    }

    private static boolean skipContext(
            AbstractChannelHandlerContext ctx, EventExecutor currentExecutor, int mask, int onlyMask) {
        // Ensure we correctly handle MASK_EXCEPTION_CAUGHT which is not included in the MASK_EXCEPTION_CAUGHT
        return (ctx.executionMask & (onlyMask | mask)) == 0 ||
                // We can only skip if the EventExecutor is the same as otherwise we need to ensure we offload
                // everything to preserve ordering.
                //
                // See https://github.com/netty/netty/issues/10067
                (ctx.executor() == currentExecutor && (ctx.executionMask & mask) == 0);
    }
```

`skipContext` 的两个条件必须理解成"或"：

- **条件一**：这个节点连"这一大类"都不具备（纯 outbound handler 遇到 inbound 事件），直接跳；
- **条件二**：executor 相同 **且** 具体事件位为 0（方法带 `@Skip`，即只转发不处理），也可跳。

关键在于条件二的 `ctx.executor() == currentExecutor`：**如果下一个节点在别的 executor 上，即使它对该事件标了 `@Skip`，也不能跳**——必须把控制权交过去，由那边再决定继续转发，否则跨 executor 的顺序就断了（issue 10067）。这是"找不到人就直接跳过"和"顺序必须保持"之间的一次明确取舍：同 executor 才谈得上跳过。

### Offloading to Another Executor

跨线程时三类载体不同：

| 操作 | 投递物 | 为什么 |
| :--- | :--- | :--- |
| 入站事件 | `this::fireXxx` / `getInvokeTasks().fireXxxTask` | 目标是"从当前节点继续往后找"；read complete、writability 用预建任务避免每次分配 |
| `write` / `writeAndFlush` | `WriteTask.newInstance(this, m, promise, flush)` | 需要携带 msg 与 promise，用 `Recycler` 复用（提交失败要 `task.cancel()` 归还，见 issue 8343） |
| 其他出站（bind/connect/close/read/flush） | `safeExecute(executor, () -> op(...), promise, ...)` | 失败要落到 promise 上 |

出站还有一个容易忽略的保险：

```java
    private ChannelPromise ensurePromiseUseCorrectExecutor(ChannelPromise promise) {
        if (promise instanceof DefaultChannelPromise && !((DefaultChannelPromise) promise).executor().inEventLoop()) {
            ChannelPromise newPromise = newPromise();
            PromiseNotifier.cascade(newPromise, promise);
```

意思是：如果调用方给的 promise 绑在别的 executor 上，就在**当前 ctx 的 executor** 上新建一个 promise，再把结果级联回原来那个。这样 outbound handler 里 `promise.addListener(...)` 的回调就和 handler 自己在同一个线程，handler 的成员变量不会被两个线程同时读写。

### invokeHandler

```java
    boolean invokeHandler() {
        // Store in local variable to reduce volatile reads.
        int handlerState = this.handlerState;
        return handlerState == ADD_COMPLETE || (!ordered && handlerState == ADD_PENDING);
    }
```

三个状态位（`INIT` / `ADD_PENDING` / `ADD_COMPLETE` / `REMOVE_COMPLETE`，后两者由 `setAddComplete` / `setRemoved` 推进）决定事件是否真的进 handler：

- `ADD_COMPLETE`：正常调用；
- `REMOVE_COMPLETE`：不调用，直接转发；
- `ADD_PENDING`：只在 `!ordered` 时调用——`ordered` 在构造时按 `executor == null || executor instanceof OrderedEventExecutor` 算出来。用普通 `EventExecutorGroup` 时线程没有严格顺序保证，此时"待添加"的 handler 也得接事件，否则会漏。

`handlerState` 是 `volatile` 的，所以方法里先读进局部变量再比较，减少一次 volatile 读——这种小优化在每次事件分派都会执行，值得。

## Head and Tail

### HeadContext

`HeadContext` 同时实现 `ChannelOutboundHandler` 与 `ChannelInboundHandler`，它是**所有出站动作的终点**：

```java
    @Override
    public void read(ChannelHandlerContext ctx) {
        unsafe.beginRead();
    }

    @Override
    public void write(ChannelHandlerContext ctx, Object msg, ChannelPromise promise) {
        unsafe.write(msg, promise);
    }

    @Override
    public void flush(ChannelHandlerContext ctx) {
        unsafe.flush();
    }
```

`bind` / `connect` / `disconnect` / `close` / `deregister` 同样是"一行转给 unsafe"，没有额外逻辑——出站 handler 链上任何一环调用 `ctx.xxx()`，最终都在这里落到 `Unsafe`。

入站这边它做的是**首尾两端的事**：

```java
    @Override
    public void channelRegistered(ChannelHandlerContext ctx) {
        invokeHandlerAddedIfNeeded();
        ctx.fireChannelRegistered();
    }

    @Override
    public void channelUnregistered(ChannelHandlerContext ctx) {
        ctx.fireChannelUnregistered();

        // Remove all handlers sequentially if channel is closed and unregistered.
        if (!channel.isOpen()) {
            destroy();
        }
    }

    @Override
    public void channelActive(ChannelHandlerContext ctx) {
        ctx.fireChannelActive();

        readIfIsAutoRead();
    }

    @Override
    public void channelInactive(ChannelHandlerContext ctx) {
        ctx.fireChannelInactive();
    }

    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) {
        ctx.fireChannelRead(msg);
    }

    @Override
    public void channelReadComplete(ChannelHandlerContext ctx) {
        ctx.fireChannelReadComplete();

        readIfIsAutoRead();
    }

    private void readIfIsAutoRead() {
        if (channel.config().isAutoRead()) {
            channel.read();
        }
    }
```

三个关键行为：

- **`channelActive` 与 `channelReadComplete` 之后各补一次 `read()`**：这是 autoRead 的"续订"点。少了这一句，autoRead 为真的通道读完一轮就停——这也是 `autoRead=false` 能实现背压的根本原因（`readIfIsAutoRead` 不再调 `read`）；
- **`channelRegistered` 里先补 `handlerAdded`**：保证注册前加入的 handler 在第一次事件到达前完成初始化；
- **`channelUnregistered` 之后如果通道已关闭，`destroy()`**：把所有 handler 逐个移出（`handlerRemoved` 依次回调），释放业务资源。这是"连接关闭后 handler 会被移出"的唯一入口，别指望 GC。

### TailContext

`TailContext` 只实现 `ChannelInboundHandler`，是"没人处理"的兜底：

```java
        @Override
        public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) {
            onUnhandledInboundException(cause);
        }

        @Override
        public void channelRead(ChannelHandlerContext ctx, Object msg) {
            onUnhandledInboundMessage(ctx, msg);
        }
```

对应的两个钩子在 pipeline 上，可以被子类覆写（`DefaultChannelPipeline` 不是 final，虽然极少被继承）：

```java
    protected void onUnhandledInboundException(Throwable cause) {
        try {
            logger.warn(
                    "An exceptionCaught() event was fired, and it reached at the tail of the pipeline. " +
                            "It usually means the last handler in the pipeline did not handle the exception.",
                    cause);
        } finally {
            ReferenceCountUtil.release(cause);
        }
    }
```

**兜底的两件事必须记住**：未消费的消息会被 `ReferenceCountUtil.release(msg)` 释放（不进 handler 就没人负责它的引用计数了），未处理的异常会打 WARN 并同样 `release(cause)`。所以"消息到 tail 被静默释放"是合法行为，不是 bug；真丢数据了要往前查谁没 `fireChannelRead`。

一个 4.2 的细节：`HeadContext.handler()` 与 `TailContext.handler()` 都 `return this`。因为分派快路径第一步就是 `handler == pipeline.head`，哨兵必须能作为自己的 handler 返回，否则这个判定永远不成立。

## Outbound Path

### write

`ctx.write(msg)` 从当前位置往前找 `MASK_WRITE`，一路到 `HeadContext.write`，最后进 `AbstractUnsafe.write`：

```java
        @Override
        public final void write(Object msg, ChannelPromise promise) {
            assertEventLoop();

            ChannelOutboundBuffer outboundBuffer = this.outboundBuffer;
            if (outboundBuffer == null) {
                try {
                    // release message now to prevent resource-leak
                    ReferenceCountUtil.release(msg);
                } finally {
                    // If the outboundBuffer is null we know the channel was closed and so
                    // need to fail the future right away. If it is not null the handling of the rest
                    // will be done in flush0()
                    // See https://github.com/netty/netty/issues/2362
                    safeSetFailure(promise,
                            newClosedChannelException(initialCloseCause, "write(Object, ChannelPromise)"));
                }
                return;
            }

            int size;
            try {
                msg = filterOutboundMessage(msg);
                size = pipeline.estimatorHandle().size(msg);
                if (size < 0) {
                    size = 0;
                }
            } catch (Throwable t) {
                try {
                    ReferenceCountUtil.release(msg);
                } finally {
                    safeSetFailure(promise, t);
                }
                return;
            }

            outboundBuffer.addMessage(msg, size, promise);
        }
```

三个分支各自的语义：

- **通道已关**（`outboundBuffer == null`）：消息立刻 `release`，promise 失败。这是 issue 2362 的修法——不释放就泄漏，不失败就永远等；
- **过滤失败**（类型不支持）：同样 `release` + 失败；
- **正常**：`filterOutboundMessage` 做类型转换（`AbstractNioByteChannel` 只接受 `ByteBuf` 与 `FileRegion`，堆内 `ByteBuf` 会被转成直接内存），`estimatorHandle` 估出待发字节数（水位线就靠它），然后 `addMessage` 入队。

**`write` 不发送数据**，只入队。真正发送在 `flush`。

### flush

```java
        @Override
        public final void flush() {
            assertEventLoop();

            ChannelOutboundBuffer outboundBuffer = this.outboundBuffer;
            if (outboundBuffer == null) {
                return;
            }

            outboundBuffer.addFlush();
            flush0();
        }
```

两步：`addFlush()` 把 `unflushedEntry` 那一段整体标成"待写"，`flush0()` 才真的往 fd 写。`addFlush` 里会给每条消息的 promise 调 `setUncancellable()`——**一旦进入待写状态就不能再取消**，取消的 promise 在这里被就地 `cancel()` 并扣减待发字节（issue 2577 的语义）。

`flush0` 有三层保护：

```java
        protected void flush0() {
            if (inFlush0) {
                // Avoid re-entrance
                return;
            }

            final ChannelOutboundBuffer outboundBuffer = this.outboundBuffer;
            if (outboundBuffer == null || outboundBuffer.isEmpty()) {
                return;
            }

            inFlush0 = true;
```

- **`inFlush0` 防重入**：`doWrite` 里如果又触发 flush（比如 handler 在写完成回调里再 flush），直接返回；
- **未激活的通道**：把待写消息统一 `failFlushed`——`isOpen()` 为真时抛 `NotYetConnectedException`，已关闭时抛 `ClosedChannelException` 且**不** fire `channelWritabilityChanged`（通道都关了，可写性事件没有意义）；
- **异常统一走 `handleWriteError`**，不在 `doWrite` 里各写一遍。

### doWrite

`NioSocketChannel.doWrite` 是"自旋 + 聚合写"的典型实现：

```java
    protected void doWrite(ChannelOutboundBuffer in) throws Exception {
        SocketChannel ch = javaChannel();
        int writeSpinCount = config().getWriteSpinCount();
        do {
            if (in.isEmpty()) {
                // All written so clear OP_WRITE
                clearOpWrite();
                // Directly return here so incompleteWrite(...) is not called.
                return;
            }

            // Ensure the pending writes are made of ByteBufs only.
            int maxBytesPerGatheringWrite = ((NioSocketChannelConfig) config).getMaxBytesPerGatheringWrite();
            ByteBuffer[] nioBuffers = in.nioBuffers(1024, maxBytesPerGatheringWrite);
            int nioBufferCnt = in.nioBufferCount();

            // Always use nioBuffers() to workaround data-corruption.
            // See https://github.com/netty/netty/issues/2761
            switch (nioBufferCnt) {
                case 0:
                    // We have something else beside ByteBuffers to write so fallback to normal writes.
                    writeSpinCount -= doWrite0(in);
                    break;
                case 1: {
                    // Only one ByteBuf so use non-gathering write
                    // Zero length buffers are not added to nioBuffers by ChannelOutboundBuffer, so there is no need
                    // to check if the total size of all the buffers is non-zero.
                    ByteBuffer buffer = nioBuffers[0];
                    int attemptedBytes = buffer.remaining();
                    final int localWrittenBytes = ch.write(buffer);
                    if (localWrittenBytes <= 0) {
                        incompleteWrite(true);
                        return;
                    }
                    adjustMaxBytesPerGatheringWrite(attemptedBytes, localWrittenBytes, maxBytesPerGatheringWrite);
                    in.removeBytes(localWrittenBytes);
                    --writeSpinCount;
                    break;
                }
                default: {
                    // Zero length buffers are not added to nioBuffers by ChannelOutboundBuffer, so there is no need
                    // to check if the total size of all the buffers is non-zero.
                    // We limit the max amount to int above so cast is safe
                    long attemptedBytes = in.nioBufferSize();
                    final long localWrittenBytes = ch.write(nioBuffers, 0, nioBufferCnt);
                    if (localWrittenBytes <= 0) {
                        incompleteWrite(true);
                        return;
                    }
                    // Casting to int is safe because we limit the total amount of data in the nioBuffers to int above.
                    adjustMaxBytesPerGatheringWrite((int) attemptedBytes, (int) localWrittenBytes,
                            maxBytesPerGatheringWrite);
                    in.removeBytes(localWrittenBytes);
                    --writeSpinCount;
                    break;
                }
            }
        } while (writeSpinCount > 0);

        if (in.isEmpty()) {
            // The last write may have drained the buffer while exhausting the write spin count.
            clearOpWrite();
        } else {
            incompleteWrite(writeSpinCount < 0);
```

四个读法：

- **`writeSpinCount` 默认 16**（`DefaultChannelConfig`）：每成功写一次减 1，耗尽就退出，把剩下的留给 `incompleteWrite` 注册 OP_WRITE，等 selector 通知"可写"再来。这是"不独占 eventLoop"的上限；
- **写完必须 `clearOpWrite`**：否则下一轮 selector 立刻又报可写，空转；4.2 在循环外补了 `if (in.isEmpty()) clearOpWrite()`——因为自旋正好耗尽时缓冲区可能已被写空，此时不该再注册 OP_WRITE；
- **聚合写有上限**（`maxBytesPerGatheringWrite`），且按上次实际写入量动态调整（`adjustMaxBytesPerGatheringWrite`）：一次写太多会让单个 Channel 占满时间片；
- **`nioBufferCnt == 0` 的兜底**走 `doWrite0`（普通 `write`，处理 `FileRegion` 之类）——`FileRegion` 走的是 `transferTo`，不经过 `ByteBuffer` 数组。

`in.removeBytes(written)` 不只是移出条目：它会按写入字节数逐个条目推进，**每完成一条就 `promise.trySuccess()`**，并按释放的字节数回调 `decrementPendingOutboundBytes`——水位线的下降与"可写"恢复都发生在这一步。

## Inbound Path

### Decoding Pipeline

入站数据先由 head 之后第一个解码器攒成帧，再逐条往后 fire。`ByteToMessageDecoder` 的一轮如下：

<div style="text-align: center;">

![ByteToMessageDecoder 的一轮解码](./img/handler-decode-loop.svg)

</div>

<p style="text-align: center;">图 3. 一轮解码：先 cumulate 攒字节，再在 callDecode 的 while 里切帧；四个出口与两个收尾动作决定"什么时候停、什么时候丢"。</p>

### ByteToMessageDecoder

```java
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object input) throws Exception {
        if (decodeState == STATE_INIT) {
            do {
                if (input instanceof ByteBuf) {
                    selfFiredChannelRead = true;
                    CodecOutputList out = CodecOutputList.newInstance();
                    try {
                        first = cumulation == null;
                        cumulation = cumulator.cumulate(ctx.alloc(),
                                first ? EMPTY_BUFFER : cumulation, (ByteBuf) input);
                        callDecode(ctx, cumulation, out);
                    } catch (DecoderException e) {
                        throw e;
                    } catch (Exception e) {
                        throw new DecoderException(e);
                    } finally {
                        try {
                            if (cumulation != null && !cumulation.isReadable()) {
                                numReads = 0;
                                try {
                                    cumulation.release();
                                } catch (IllegalReferenceCountException e) {
                                    //noinspection ThrowFromFinallyBlock
                                    throw new IllegalReferenceCountException(
                                            getClass().getSimpleName() +
                                                    "#decode() might have released its input buffer, " +
                                                    "or passed it down the pipeline without a retain() call, " +
                                                    "which is not allowed.", e);
                                }
                                cumulation = null;
                            } else if (++numReads >= discardAfterReads) {
                                // We did enough reads already try to discard some bytes, so we not risk to see a OOME.
                                // See https://github.com/netty/netty/issues/4275
                                numReads = 0;
                                discardSomeReadBytes();
                            }

                            int size = out.size();
                            firedChannelRead |= out.insertSinceRecycled();
                            fireChannelRead(ctx, out, size);
                        } finally {
                            out.recycle();
                        }
                    }
                } else {
                    ctx.fireChannelRead(input);
                }
            } while (inputMessages != null && (input = inputMessages.poll()) != null);
        } else {
            // Reentrant call. Bail out here and let original call process our message.
            if (inputMessages == null) {
                inputMessages = new ArrayDeque<>(2);
            }
            inputMessages.offer(input);
        }
    }
```

重点：

- **`decodeState != STATE_INIT` 时排队而不是报错**。4.1 在这种重入场景会抛异常，4.2 改成把消息塞进 `inputMessages`，由外层那次 `channelRead` 的 `do-while` 排空（所以外边是个循环而不是单次调用）；
- **`finally` 里先判断"攒空了"再判断"读了 16 次"**：空了就 `release` 并置 `null`（下一轮重新开始攒），否则累计 `numReads`，满 16 次就 `discardSomeReadBytes()` 压缩已读部分（防止长期半包把 buffer 前缀撑爆，issue 4275）；
- **`fireChannelRead(ctx, out, size)` 在 finally 里**：解出的帧一定要下发，即使本轮的 cumulate 或 decode 抛了异常也已经 `throw` 出去了，这里只负责已产出的部分；
- **`CodecOutputList` 是 Recycler 池化对象**，`out.recycle()` 必须调，否则池失效、GC 压力回到常态。

一个硬约束写在注释里：**`decode` 不允许 release 输入 buffer，也不允许把 buffer 不 `retain` 就往下传**——上面的 `IllegalReferenceCountException` 就是给这两种错误准备的诊断信息。

### callDecode

```java
    protected void callDecode(ChannelHandlerContext ctx, ByteBuf in, List<Object> out) {
        try {
            while (in.isReadable()) {
                final int outSize = out.size();

                if (outSize > 0) {
                    fireChannelRead(ctx, out, outSize);
                    out.clear();

                    // Check if this handler was removed before continuing with decoding.
                    // If it was removed, it is not safe to continue to operate on the buffer.
                    //
                    // See:
                    // - https://github.com/netty/netty/issues/4635
                    if (ctx.isRemoved()) {
                        break;
                    }
                }

                int oldInputLength = in.readableBytes();
                decodeRemovalReentryProtection(ctx, in, out);

                // Check if this handler was removed before continuing the loop.
                // If it was removed, it is not safe to continue to operate on the buffer.
                //
                // See https://github.com/netty/netty/issues/1664
                if (ctx.isRemoved()) {
                    break;
                }

                if (out.isEmpty()) {
                    if (oldInputLength == in.readableBytes()) {
                        break;
                    } else {
                        continue;
                    }
                }

                if (oldInputLength == in.readableBytes()) {
                    throw new DecoderException(
                            StringUtil.simpleClassName(getClass()) +
                                    ".decode() did not read anything but decoded a message.");
                }

                if (isSingleDecode()) {
                    break;
                }
            }
        } catch (DecoderException e) {
            throw e;
        } catch (Exception cause) {
            throw new DecoderException(cause);
        }
    }
```

循环的四个出口，用一个"读了多少字节 + 产出了几条"的二维判断就能说清：

| 情况 | 条件 | 结果 |
| :--- | :--- | :--- |
| 半包 | 没产出 且 没读字节 | `break`，等下一批数据 |
| 解出帧且推进了 | 有产出 且 读了字节 | 继续下一轮（`singleDecode` 则 break） |
| 推进了但没产出 | 没产出 但读了字节 | `continue`（跳过头/吃掉了无效字节） |
| 产出了却没推进 | 有产出 且 没读字节 | 抛 `DecoderException`——解码器写错了 |

`ctx.isRemoved()` 检查出现两次（`fireChannelRead` 之后、`decode` 之后），因为 handler 可能在自己的回调里被移除，此时 `cumulation` 已被 `handlerRemoved` 处理，继续碰它是 use-after-free（issue 1664 / 4635）。

### Cumulators

```java
    public static final Cumulator MERGE_CUMULATOR = new Cumulator() {
        @Override
        public ByteBuf cumulate(ByteBufAllocator alloc, ByteBuf cumulation, ByteBuf in) {
            if (cumulation == in) {
                // when the in buffer is the same as the cumulation it is doubly retained, release it once
                in.release();
                return cumulation;
            }
            if (!cumulation.isReadable() && in.isContiguous()) {
                // If cumulation is empty and input buffer is contiguous, use it directly
                cumulation.release();
                return in;
            }
            try {
                final int required = in.readableBytes();
                if (required > cumulation.maxWritableBytes() ||
                    required > cumulation.maxFastWritableBytes() && cumulation.refCnt() > 1 ||
                    cumulation.isReadOnly()) {
                    // Expand cumulation (by replacing it) under the following conditions:
                    // - cumulation cannot be resized to accommodate the additional data
                    // - cumulation can be expanded with a reallocation operation to accommodate but the buffer is
                    //   assumed to be shared (e.g. refCnt() > 1) and the reallocation may not be safe.
                    return expandCumulation(alloc, cumulation, in);
                }
                cumulation.writeBytes(in, in.readerIndex(), required);
                in.readerIndex(in.writerIndex());
                return cumulation;
            } finally {
                // We must release in all cases as otherwise it may produce a leak if writeBytes(...) throw
                // for whatever release (for example because of OutOfMemoryError)
                in.release();
            }
        }
    };
```

`MERGE_CUMULATOR` 是默认，三次"能省则省"：攒的为空就直接接管输入（零拷贝）、能原地扩就 `writeBytes`、扩不动或 buffer 只读/被共享才 `expandCumulation` 换新 buffer。**`in` 在所有分支都被 release**，`finally` 里那句是为了 `writeBytes` 抛 `OOM` 时也不漏。

`COMPOSITE_CUMULATOR` 用 `CompositeByteBuf` 拼视图，零拷贝但索引更贵。经验法则：**协议头里带长度字段、帧通常一次能读全的，用 MERGE 更快；帧边界横跨很多次读、内存紧张时，COMPOSITE 才划算**。源码注释也提醒它"可能比 MERGE 慢"。

### LengthFieldBasedFrameDecoder

四个参数决定切法：

| 参数 | 含义 | 默认 |
| :--- | :--- | :--- |
| `lengthFieldOffset` | 长度字段相对帧头的偏移 | 0 |
| `lengthFieldLength` | 长度字段字节数（1/2/3/4/8） | — |
| `lengthAdjustment` | 长度值的补偿量（长度含头且为正时通常为负） | 0 |
| `initialBytesToStrip` | 解出后丢弃的前导字节数 | 0 |
| `maxFrameLength` | 单帧上限，超了进入丢弃模式 | — |
| `failFast` | 超长帧是否首次发现就抛 | true |

```java
    protected Object decode(ChannelHandlerContext ctx, ByteBuf in) throws Exception {
        long frameLength = 0;
        if (frameLengthInt == -1) { // new frame

            if (discardingTooLongFrame) {
                discardingTooLongFrame(in);
            }

            if (in.readableBytes() < lengthFieldEndOffset) {
                return null;
            }

            int actualLengthFieldOffset = in.readerIndex() + lengthFieldOffset;
            frameLength = getUnadjustedFrameLength(in, actualLengthFieldOffset, lengthFieldLength, byteOrder);

            if (frameLength < 0) {
                failOnNegativeLengthField(in, frameLength, lengthFieldEndOffset);
            }

            frameLength += lengthAdjustment + lengthFieldEndOffset;

            if (frameLength < lengthFieldEndOffset) {
                failOnFrameLengthLessThanLengthFieldEndOffset(in, frameLength, lengthFieldEndOffset);
            }

            if (frameLength > maxFrameLength) {
                exceededFrameLength(in, frameLength);
                return null;
            }
            // never overflows because it's less than maxFrameLength
            frameLengthInt = (int) frameLength;
        }
        if (in.readableBytes() < frameLengthInt) { // frameLengthInt exist , just check buf
            return null;
        }
        if (initialBytesToStrip > frameLengthInt) {
            // Reset the state before failing so the next frame is decoded again. Use frameLengthInt, as frameLength
            // is 0 if the length field was decoded by a previous call.
            int frameLengthToSkip = frameLengthInt;
            frameLengthInt = -1;
            failOnFrameLengthLessThanInitialBytesToStrip(in, frameLengthToSkip, initialBytesToStrip);
        }
        in.skipBytes(initialBytesToStrip);

        // extract frame
        int readerIndex = in.readerIndex();
        int actualFrameLength = frameLengthInt - initialBytesToStrip;
        ByteBuf frame = extractFrame(ctx, in, readerIndex, actualFrameLength);
        in.readerIndex(readerIndex + actualFrameLength);
        frameLengthInt = -1; // start processing the next frame
        return frame;
    }
```

`frameLengthInt` 是这个类最容易被忽略的状态：**长度字段只解析一次**，跨 `channelRead` 调用记住"这一帧到底多长"，下次进来直接比对 `readableBytes()`。这样半包场景下不必反复重算长度字段，也避免了"buffer 已部分消费后再解析偏移算错"的问题。代价是**这个字段必须在使用前后可靠复位**——所以看到它出现在 `-1` 之外的赋值处，都是在维护这个状态机。

超长帧的处理不是立即抛，而是进入 `discardingTooLongFrame` 丢弃模式：`bytesToDiscard` 记下还差多少字节要丢，每次 `discardingTooLongFrame(in)` 丢一部分，丢完（`bytesToDiscard == 0`）再按 `failFast` 决定抛 `TooLongFrameException`。`failFast = true` 时首次发现就抛，`false` 时等整帧丢完再抛。

### MessageToMessageDecoder

`MessageToMessageDecoder<I>` 是"一条消息转一条（或零条）消息"，典型用途是反序列化：

```java
        p.addLast(new ProtobufVarint32FrameDecoder());
        p.addLast(new ProtobufDecoder(WorldClockProtocol.LocalTimes.getDefaultInstance()));

        p.addLast(new ProtobufVarint32LengthFieldPrepender());
        p.addLast(new ProtobufEncoder());
```

这段来自 Netty 的 world clock 示例：**解码器在前、编码器在后**，顺序由"出站是反向遍历"保证——`p.addLast` 加进来的编码器在处理出站时先于解码器被访问。所以装配 pipeline 时脑子里要同时维护两条顺序：加入顺序 = 入站顺序，加入顺序的反向 = 出站顺序。

## Built-in Handlers

### SimpleChannelInboundHandler

```java
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) throws Exception {
        boolean release = true;
        try {
            if (acceptInboundMessage(msg)) {
                @SuppressWarnings("unchecked")
                I imsg = (I) msg;
                channelRead0(ctx, imsg);
            } else {
                release = false;
                ctx.fireChannelRead(msg);
            }
        } finally {
            if (autoRelease && release) {
                ReferenceCountUtil.release(msg);
            }
        }
    }
```

三个语义点：

- `autoRelease` 默认 `true`（无参构造即 `this(true)`），所以"进了 `channelRead0` 就交给它管引用计数，方法返回后自动 `release`"；
- **要把消息继续传给后面的 handler，必须自己 `ReferenceCountUtil.retain(msg)`**，否则 `finally` 会把它释放掉，后面拿到的是 `refCnt = 0` 的 buffer；
- 类型不匹配时 `release = false` 并直接转发，由后续 handler（或 tail）负责释放。

`acceptInboundMessage` 靠 `TypeParameterMatcher` 从泛型 `I` 推断——所以**匿名内部类或 lambda 里用 `SimpleChannelInboundHandler` 会导致类型推断失败**，需要用带 `Class` 的构造器显式指定消息类型。

### ChannelInitializer

```java
    private boolean initChannel(ChannelHandlerContext ctx) throws Exception {
        if (initMap.add(ctx)) { // Guard against re-entrance.
            try {
                initChannel((C) ctx.channel());
            } catch (Throwable cause) {
                // Explicitly route the failure into the pipeline. Re-entrance is guarded by
                // the initMap.add(ctx) check above; the finally block below removes the handler.
                exceptionCaught(ctx, cause);
            } finally {
                if (!ctx.isRemoved()) {
                    ctx.pipeline().remove(this);
                }
            }
            return true;
        }
        return false;
    }
```

`initMap` 是 `ConcurrentHashMap.newKeySet()`，因为一个 `ChannelInitializer` 通常被所有 Channel 共享——用 `Set<ChannelHandlerContext>` 比挂在 `Attribute` 上省内存（源码注释明确写了这点）。

`initChannel` 返回 `true` 表示"这次是我做的初始化"，调用方（`handlerAdded` 或 `channelRegistered`）随后 `removeState(ctx)` 清理；返回 `false` 表示已经初始化过（重入或多线程竞争），只转发。`finally` 里 `remove(this)` 让 initializer **装配完就自删**——这也是为什么 `channelRegistered` 里还要补一次 `pipeline().fireChannelRegistered()`：initializer 自己把 `channelRegistered` 吃掉了一次，必须补发，否则后面的 handler 收不到。

默认 `exceptionCaught` 是"打 WARN + `ctx.close()`"：初始化失败绝不能让一条半装配的通道继续跑。

### FlushConsolidationHandler

默认参数：`DEFAULT_EXPLICIT_FLUSH_AFTER_FLUSHES = 256`，`consolidateWhenNoReadInProgress = false`。

```java
    @Override
    public void flush(ChannelHandlerContext ctx) throws Exception {
        if (readInProgress) {
            // If there is still a read in progress we are sure we will see a channelReadComplete(...) call. Thus
            // we only need to flush if we reach the explicitFlushAfterFlushes limit.
            if (++flushPendingCount == explicitFlushAfterFlushes) {
                flushNow(ctx);
            }
        } else if (consolidateWhenNoReadInProgress) {
            // Flush immediately if we reach the threshold, otherwise schedule
            if (++flushPendingCount == explicitFlushAfterFlushes) {
                flushNow(ctx);
            } else {
                scheduleFlush(ctx);
            }
        } else {
            // Always flush directly
            flushNow(ctx);
        }
    }
```

三种形态：

- **读循环中**（`readInProgress` 为真）：不立刻 flush，反正 `channelReadComplete` 会来；
- **不在读循环且允许合并**（构造参数为 `true`）：先 `submit(flushTask)` 让出一次，高吞吐下可把多次 flush 合成一次；到 256 次则强制 flush；
- **不在读循环且不允许合并**（默认）：直接 flush，行为与不加这个 handler 完全一致。

**它必须放在 pipeline 的第一个位置**（源码注释原话），因为它拦的是"出站 flush 请求"，放后面就只能拦到自己之后的那些了。另外通道变为不可写时也会触发一次已挂起的 flush，避免消息卡在中间。

### WriteTimeoutHandler

```java
    @Override
    public void write(ChannelHandlerContext ctx, Object msg, ChannelPromise promise) throws Exception {
        if (timeoutNanos > 0) {
            promise = promise.unvoid();
            scheduleTimeout(ctx, promise);
        }
        ctx.write(msg, promise);
    }
```

`promise.unvoid()` 是关键：如果调用方传的是 `voidPromise()`（没有结果可查），写超时就无处通知，所以这里换成一个真实的 promise。`timeoutNanos` 有下限 `MIN_TIMEOUT_NANOS`（1 ms），0 表示禁用。

```java
    private void scheduleTimeout(final ChannelHandlerContext ctx, final ChannelPromise promise) {
        // Schedule a timeout.
        final WriteTimeoutTask task = new WriteTimeoutTask(ctx, promise);
        task.scheduledFuture = ctx.executor().schedule(task, timeoutNanos, TimeUnit.NANOSECONDS);

        if (!task.scheduledFuture.isDone()) {
            addWriteTimeoutTask(task);

            // Cancel the scheduled timeout if the flush promise is complete.
            promise.addListener(task);
        }
    }
```

每个待写消息一个 `WriteTimeoutTask`，串在一条**双向链表**上（`lastTask` 指向尾），`handlerRemoved` 时统一 `cancel` 并清链——否则 handler 移出后定时任务还会跑，`writeTimedOut` 会关一条已经没人管的通道。

`WriteTimeoutTask.operationComplete` 里有个细节：promise 完成时如果**不在** eventLoop 上，不能直接改链表，要 `ctx.executor().execute(this)` 把"移除自己"投递回去（issue 11053）——链表只能由 loop 线程改。

### IdleStateHandler

```java
    @Override
    public void handlerAdded(ChannelHandlerContext ctx) throws Exception {
        this.ticker = ctx.executor().ticker();
        if (ctx.channel().isActive() && ctx.channel().isRegistered()) {
            // channelActive() event has been fired already, which means this.channelActive() will
            // not be invoked. We have to initialize here instead.
            initialize(ctx);
        } else {
            // channelActive() event has not been fired yet.  this.channelActive() will be invoked
            // and initialization will occur there.
        }
    }
```

三个初始化入口（`handlerAdded` / `channelRegistered` / `channelActive`）覆盖"handler 加得早或加得晚"两种情况，`initialize` 自己用 `state` 做幂等。`ticker` 取自 `ctx.executor().ticker()`，所以定时精度跟 eventLoop 一致，而不是 `System.nanoTime()`。

```java
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) throws Exception {
        if (readerIdleTimeNanos > 0 || allIdleTimeNanos > 0) {
            reading = true;
            firstReaderIdleEvent = firstAllIdleEvent = true;
        }
        ctx.fireChannelRead(msg);
    }

    @Override
    public void channelReadComplete(ChannelHandlerContext ctx) throws Exception {
        if ((readerIdleTimeNanos > 0 || allIdleTimeNanos > 0) && reading) {
            lastReadTime = ticker.nanoTime();
            reading = false;
        }
        ctx.fireChannelReadComplete();
    }
```

**读空闲的时间戳是在 `channelReadComplete` 更新，不是在 `channelRead`**：`channelRead` 只置 `reading = true`。因此"长时间持续读、但一次 read loop 迟迟不结束"不会被判为读空闲——这正好符合"空闲 = 没有数据到达"的语义。

`observeOutput` 打开时，写空闲判定会额外检查"输出是否真的在推进"（`hasOutputChanged` 比较 `outboundBuffer` 当前条目、待发字节数、`currentProgress`）：

```java
                long flushProgress = buf.currentProgress();
                if (flushProgress != lastFlushProgress) {
                    lastFlushProgress = flushProgress;
                    return !first;
                }
```

这就是大文件传输场景下"写空闲误报"的解药：对端接收慢、`OP_WRITE` 还没就绪，但字节确实在慢慢往外走，`currentProgress` 会变，于是不触发 `WRITER_IDLE`。

4.2 还多了两个公开方法 `resetReadTimeout()` / `resetWriteTimeout()`，用于业务侧"我刚收到心跳，把计时清零"，注释明确要求**必须在 eventLoop 上调用**（这个 handler 不是线程安全的）。

### Idle vs Write Timeout

- `IdleStateHandler`：**没有发生读写**（事件驱动，通过 `IdleStateEvent` 通知 `userEventTriggered`）；
- `WriteTimeoutHandler`：**发生了写但没写完**（挂在单条消息的 promise 上，`writeTimedOut` 默认抛 `WriteTimeoutException`）。

两者互补：前者抓"连接静默"，后者抓"某条消息卡住"。

## Traffic

限速不是"阻塞写"，而是**用 `autoRead` 暂停读**：

```java
    public void channelRead(final ChannelHandlerContext ctx, final Object msg) throws Exception {
        long size = calculateSize(msg);
        long now = TrafficCounter.milliSecondFromNano();
        if (size > 0) {
            // compute the number of ms to wait before reopening the channel
            long wait = trafficCounter.readTimeToWait(size, readLimit, maxTime, now);
            wait = checkWaitReadTime(ctx, wait, now);
            if (wait >= MINIMAL_WAIT) { // At least 10ms seems a minimal
                // time in order to try to limit the traffic
                // Only AutoRead AND HandlerActive True means Context Active
                Channel channel = ctx.channel();
                ChannelConfig config = channel.config();
                if (logger.isDebugEnabled()) {
                    logger.debug("Read suspend: " + wait + ':' + config.isAutoRead() + ':'
                            + isHandlerActive(ctx));
                }
                if (config.isAutoRead() && isHandlerActive(ctx)) {
                    config.setAutoRead(false);
                    channel.attr(READ_SUSPENDED).set(true);
                    // Create a Runnable to reactive the read if needed. If one was create before it will just be
                    // reused to limit object creation
                    Attribute<Runnable> attr = channel.attr(REOPEN_TASK);
                    Runnable reopenTask = attr.get();
                    if (reopenTask == null) {
                        reopenTask = new ReopenReadTimerTask(ctx);
                        attr.set(reopenTask);
                    }
                    ctx.executor().schedule(reopenTask, wait, TimeUnit.MILLISECONDS);
```

四个要点：

- **只有 `autoRead` 为真且 handler 在自己的 ctx 上活跃时才暂停**：用户自己管着 `read()` 的话，限速器不越权；
- **`READ_SUSPENDED` 标记挂在 Channel 上**，`REOPEN_TASK` 复用同一个 `Runnable`（省对象创建），多个读事件只会调度一次；
- 恢复由 `ReopenReadTimerTask` 到点后 `setAutoRead(true)` 完成——回到 `Channel` 那一层，`setAutoRead(true)` 会顺手 `channel.read()`；
- 检查周期默认 `DEFAULT_CHECK_INTERVAL = 1000` ms，由 `TrafficCounter` 定时任务算速率，`writeLimit` / `readLimit` 为 0 表示不限。

写方向的限速更绕：不能暂停生产者，只能推迟 flush 或让写入的 promise 延迟完成（`AbstractTrafficShapingHandler` 的 `write` 会按 `writeTimeToWait` 把任务 `schedule` 出去）。**读方向能暂停，写方向只能排队**——这是 TCP 单向背压不对称的根本原因。

## Exceptions

### exceptionCaught

```java
    @Override
    public ChannelHandlerContext fireExceptionCaught(final Throwable cause) {
        AbstractChannelHandlerContext next = findContextInbound(MASK_EXCEPTION_CAUGHT);
        ObjectUtil.checkNotNull(cause, "cause");
        if (next.executor().inEventLoop()) {
            next.invokeExceptionCaught(cause);
        } else {
            try {
                next.executor().execute(() -> next.invokeExceptionCaught(cause));
            } catch (Throwable t) {
                if (logger.isWarnEnabled()) {
                    logger.warn("Failed to submit an exceptionCaught() event.", t);
                    logger.warn("The exceptionCaught() event that was failed to submit was:", cause);
                }
            }
        }
        return this;
    }
```

两点特殊：

- **用 `MASK_EXCEPTION_CAUGHT` 找的是"入站方向"**，所以异常沿 Head → Tail 走，与 handler 添加顺序一致。`MASK_EXCEPTION_CAUGHT` 同时被算进 `MASK_ALL_INBOUND` 与 `MASK_ALL_OUTBOUND`，所以纯出站 handler 也能接异常；
- **投递失败要打两条日志**：一条是"提交失败"的原因，一条是被丢掉的那个异常本身——否则异常就彻底消失了。

异常在 handler 里抛出时会自动转成事件：`invokeChannelRead` 之类的外层 `catch (Throwable t) { next.invokeExceptionCaught(t); }`。也就是说**handler 抛异常不会中断链路，只会多一个异常事件**，链路继续往后走当前这条事件——这是"一个 handler 出错不影响其他 handler"的设计，但也会导致"异常发生后还在处理同一个 msg"的怪异现象。

### Outbound Failures Go to the Promise

出站失败**不走** `exceptionCaught`，而是落到 promise：

```java
    private static void notifyOutboundHandlerException(Throwable cause, ChannelPromise promise) {
        // Only log if the given promise is not of type VoidChannelPromise as tryFailure(...) is expected to return
        // false.
        PromiseNotificationUtil.tryFailure(promise, cause, promise instanceof VoidChannelPromise ? null : logger);
    }
```

如果调用方传了 `voidPromise()`，日志都不打（`tryFailure` 对 void promise 本来就会返回 false）——**用 voidPromise 就等于放弃了出站失败的可见性**。排查"写了没出去"时，先看调用方是不是用了 `voidPromise()`。

## Logging

### InternalLoggerFactory

Netty 内部日志不直接依赖具体框架，而是按顺序探测：

```java
    private static InternalLoggerFactory newDefaultFactory(String name) {
        InternalLoggerFactory f = useSlf4JLoggerFactory(name);
        if (f != null) {
            return f;
        }

        f = useLog4J2LoggerFactory(name);
        if (f != null) {
            return f;
        }

        f = useLog4JLoggerFactory(name);
        if (f != null) {
            return f;
        }

        return useJdkLoggerFactory(name);
    }
```

顺序是 **SLF4J → Log4J2 → Log4J → JDK**（4.2 相比旧版多了一档 Log4J2）。探测方式是 `try { f.newInstance(name).debug(...) } catch (LinkageError | Exception) { return null }`——**用一个真实的 logger 打一条 debug 来验证可用**，所以"类在但绑定坏了"也能被识别。

想让 Netty 用指定框架，在**任何 Netty 类被加载之前**调 `InternalLoggerFactory.setDefaultFactory(Log4J2LoggerFactory.INSTANCE)`。

`setDefaultFactory` 只影响之后加载的类，且不该调多次——这是它把 `defaultFactory` 设为 `static` 字段的副作用。

## Common Pitfalls

1. **以为 pipeline 会遍历所有 handler**。实际是"按 mask 找下一个有资格的"，`@Skip` 与接口实现决定位图；链表里在、但没资格，就等于不在。
2. **非 `@Sharable` 的 handler 复用一次再添加**。`added` 永不复位，第二次添加直接抛 `ChannelPipelineException`；`@Sharable` 也只保证可共享，不保证线程安全。
3. **在 `handlerAdded` 之前就往 handler 里写状态**。`invokeHandler()` 会因 `ADD_PENDING` 返回 false，事件被越过，handler 里的初始化逻辑永远等不到第一次事件。
4. **`SimpleChannelInboundHandler` 里把 msg 往下传却不 `retain`**。`finally` 会 `release`，下游拿到已释放的 buffer。
5. **以为 `ctx.fireChannelRead` 是"交给下一个 handler"**。它是"从当前节点往后找下一个有资格的节点"，如果当前节点之后都是纯出站 handler，消息会一路到 tail 被释放。
6. **在 `channelRead` 里调 `sync()`**。loop 内同步等待 → `BlockingOperationException`（见 [Channel](/docs/CS/Framework/Netty/Channel.md?id=unsafe)）。
7. **`FlushConsolidationHandler` 放在 pipeline 末尾**。它拦不到前面的 flush 请求，等于没加。
8. **`ByteToMessageDecoder` 子类标 `@Sharable`**。它有 `cumulation` 状态，共享必然串数据；源码注释明确禁止。
9. **`decode` 里 `release` 输入 buffer 或把 buffer 不 `retain` 传下去**。会触发 `IllegalReferenceCountException`，报错信息就是为此写的。
10. **`LengthFieldBasedFrameDecoder` 的 `maxFrameLength` 设成 `Integer.MAX_VALUE`**。等于关掉了超长帧保护，一个伪造的长度字段就能把连接拖死。

## Version Changes

| 4.1 的形态 | 4.2.22 实际 |
| :--- | :--- |
| `DefaultChannelPipeline.fireXxx` 调静态 `AbstractChannelHandlerContext.invokeXxx(next, ...)` | 静态 `invokeXxx` 全部删除，逻辑内联进 `fireXxx` 实例方法 |
| 分派点直接调 `((ChannelInboundHandler) handler).channelXxx(...)` | 四档 instanceof 分流（HeadContext / Duplex / Adapter / 接口），避开 JDK-8180450 |
| `addFirst/addLast/addBefore/addAfter` 四份几乎重复的代码 | 合并为 `internalAdd(..., AddStrategy)` |
| `ByteToMessageDecoder` 重入 `channelRead` 直接抛异常 | 消息进 `inputMessages` 队列，由外层循环排空 |
| `LengthFieldBasedFrameDecoder` 每次重新解析长度字段 | `frameLengthInt` 跨调用缓存已解析的帧长 |
| 跨 executor 投递时捕获 `next` | 投递 `this::fireXxx`，在目标线程重新解析下一个节点 |
| 旧版无出站 promise 线程校正 | 新增 `ensurePromiseUseCorrectExecutor`，promise 与其 listener 落到 ctx 的 executor |
| `HeadContext/TailContext` 不是自己的 handler | 两者 `handler()` 都 `return this`，供快路径比较 |
| `InternalLoggerFactory` 探测 SLF4J → Log4J → JDK | 增加 Log4J2 一档，位于 Log4J 之前 |
| `IdleStateHandler` 只有 `observeOutput` 相关能力 | 新增 `resetReadTimeout()` / `resetWriteTimeout()` |

> [!NOTE]
>
> 左列是"常见旧写法/旧认知"，本机只有 4.2.22 源码，左列无法逐字复核；右列每一项都能在 4.2.22 找到对应实现、字段或注释。

## Links

- [Netty 总纲](/docs/CS/Framework/Netty/Netty.md)
- [Channel 与 Unsafe](/docs/CS/Framework/Netty/Channel.md?id=unsafe)
- [Bootstrap 与装配](/docs/CS/Framework/Netty/Bootstrap.md?id=channelinitializer)
- [EventLoop 与线程模型](/docs/CS/Framework/Netty/EventLoop.md?id=the-run-loop)
- [ByteBuf 与出站缓冲](/docs/CS/Framework/Netty/ByteBuf.md?id=outbound-buffer)
- [编解码总览](/docs/CS/Framework/Netty/Codec.md)
- [定时器与时间轮](/docs/CS/Framework/Netty/HashedWheelTimer.md)

## References

- Netty 4.2.22.Final 源码：`transport/src/main/java/io/netty/channel/{ChannelPipeline,DefaultChannelPipeline,AbstractChannelHandlerContext,ChannelHandlerMask,ChannelHandlerAdapter,ChannelInitializer,SimpleChannelInboundHandler}.java`
- Netty 4.2.22.Final 源码：`transport/src/main/java/io/netty/channel/AbstractChannel.java`（`AbstractUnsafe.write/flush/flush0`）、`channel/socket/nio/NioSocketChannel.java`（`doWrite`）
- Netty 4.2.22.Final 源码：`codec-base/src/main/java/io/netty/handler/codec/{ByteToMessageDecoder,LengthFieldBasedFrameDecoder,MessageToMessageDecoder}.java`
- Netty 4.2.22.Final 源码：`handler/src/main/java/io/netty/handler/{timeout/IdleStateHandler,timeout/WriteTimeoutHandler,flush/FlushConsolidationHandler,traffic/AbstractTrafficShapingHandler}.java`
- Netty 4.2.22.Final 源码：`common/src/main/java/io/netty/util/internal/logging/InternalLoggerFactory.java`
- Netty issue：#1664 / #4635（handler 移除后继续解码）、#2577（addFlush 与 promise 取消）、#2761（聚合写的数据损坏）、#4275（cumulation 膨胀）、#8343（WriteTask 提交失败）、#10067（跨 executor 顺序）、#11053（写超时链表线程安全）
- JDK-8180450：接口调用点的 megamorphic 退化（源码 `DON'T CHANGE` 注释的出处）
- Netty 官方文档 *ChannelHandler*、*ChannelPipeline*、*ByteToMessageDecoder* 类注释
