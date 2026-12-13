## Introduction


探讨ChannelPipeline 与 ChannelHandler 的关系

## ChannelPipeline

ChannelPipeline 是 Netty 的核心编排组件，负责组装各种 ChannelHandler，实际数据的编解码以及加工处理操作都是由 ChannelHandler 完成的。ChannelPipeline 可以理解为ChannelHandler 的实例列表——内部通过双向链表将不同的 ChannelHandler 链接在一起。当 I/O 读写事件触发时，ChannelPipeline 会依次调用 ChannelHandler 列表对 Channel 的数据进行拦截和处理。

**ChannelPipeline 是线程安全的，因为每一个新的 Channel 都会对应绑定一个新的 ChannelPipeline 一个 ChannelPipeline 关联一个 EventLoop，一个 EventLoop 仅会绑定一个线程**



下面我们看一下 ChannelPipeline 的结构图：

```java
 /**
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
  */
```

![Pipeline 的两个传播方向](img/pipeline-inbound-outbound.svg)

图读法：中间一行是静态链表结构，上下两条箭头才是运行期的两个方向；同一对 Handler 在示例里只会走其中一边。

> [!TIP]
> outbound 不是「从 Head 往后传」——它从 Tail 起反向走到 Head，最后落到 `HeadContext` 持有的 unsafe。

ChannelPipeline 中包含入站 ChannelInboundHandler 和出站 ChannelOutboundHandler 两种处理器

ChannelPipeline 中每加入一个 ChannelHandler 都会绑定一个 ChannelHandlerContext

ChannelHandlerContext 用于保存 ChannelHandler 上下文，通过 ChannelHandlerContext  我们可以知道 ChannelPipeline 和 ChannelHandler 的关联关系。ChannelHandlerContext 可以实现 ChannelHandler 之间的交互，ChannelHandlerContext 包含了 ChannelHandler  生命周期的所有事件，如 connect、bind、read、flush、write、close 等





newChannelPipeline

一个ChannelPipeline 固定有HeadContext 和 TailContext

```java
// Returns a new {@link DefaultChannelPipeline} instance.
protected DefaultChannelPipeline newChannelPipeline() {
    return new DefaultChannelPipeline(this);
}

protected DefaultChannelPipeline(Channel channel) {
    this.channel = ObjectUtil.checkNotNull(channel, "channel");
    succeededFuture = new SucceededChannelFuture(channel, null);
    voidPromise =  new VoidChannelPromise(channel, true);

    tail = new TailContext(this);
    head = new HeadContext(this);

    head.next = tail;
    tail.prev = head;
}

TailContext(DefaultChannelPipeline pipeline) {
    super(pipeline, null, TAIL_NAME, TailContext.class);
    setAddComplete();
}

HeadContext(DefaultChannelPipeline pipeline) {
    super(pipeline, null, HEAD_NAME, HeadContext.class);
    unsafe = pipeline.channel().unsafe();
    setAddComplete();
}
```

Netty 中的 IO 异步事件大体上分为两类：
- inbound事件：入站事件，比如ChannelActive 事件， ChannelRead 事件，它们会从 pipeline 的头结点 HeadContext 开始一直向后传播。
- outbound事件：出站事件，比如 write事件 以及 flush 事件，出站事件会从相反的方向从后往前传播直到 HeadContext 。最终会在 HeadContext 中完成出站事件的处理



pipeline 这样一个双向链表数据结构中的类型正是 ChannelHandlerContext ，由 ChannelHandlerContext 包裹我们自定义的 IO 处理逻辑 ChannelHandler

ChannelHandler 并不需要感知到它所处的 pipeline 中的上下文信息 不会感知和它相邻的两个 ChannelHandler 只需要专心处理好 IO 逻辑即可，关于 pipeline 的上下文信息全部封装在 ChannelHandlerContext中

ChannelHandlerContext 中维护了 pipeline 这个双向链表中的 pre 以及 next 指针，这样可以方便的找到与其相邻的 ChannelHandler ，并可以过滤出一些符合执行条件的 ChannelHandler。
正如它的命名一样， ChannelHandlerContext 正是起到了维护 ChannelHandler 上下文的一个作用。而 Netty 中的异步事件在 pipeline 中的传播靠的就是这个 ChannelHandlerContext





通过对ChannelPipeline 在不同位置添加不同类型的 ChannelHandler


### addFirst

we set the EventExecutorGroup of our workerThreadPoolExecutor for business.

```java
@Override
public final ChannelPipeline addFirst(EventExecutorGroup group, String name, ChannelHandler handler) {
    final AbstractChannelHandlerContext newCtx;
    synchronized (this) {
        checkMultiplicity(handler); // check if !h.isSharable() && h.added
        name = filterName(name, handler);

        newCtx = newContext(group, name, handler);

        addFirst0(newCtx);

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





ChannelHandlerContext 用于保存 ChannelHandler 上下文，通过 ChannelHandlerContext 我们可以知道 ChannelPipeline 和 ChannelHandler 的关联关系。ChannelHandlerContext 可以实现 ChannelHandler 之间的交互，ChannelHandlerContext 包含了 ChannelHandler 生命周期的所有事件





ChannelHandlerContext 是对 ChannelHandler 的封装，每个 ChannelHandler 都对应一个  ChannelHandlerContext，实际上 ChannelPipeline 维护的是与 ChannelHandlerContext  的关系





### fireChannelActive

```java
@Override
public final ChannelPipeline fireChannelActive() {
    AbstractChannelHandlerContext.invokeChannelActive(head);
    return this;
}

static void invokeChannelActive(final AbstractChannelHandlerContext next) {
    EventExecutor executor = next.executor();
    if (executor.inEventLoop()) {
        next.invokeChannelActive();
    } else {
        executor.execute(new Runnable() {
            @Override
            public void run() {
                next.invokeChannelActive();
            }
        });
    }
}

static void invokeChannelActive(final AbstractChannelHandlerContext next) {
    EventExecutor executor = next.executor();
    if (executor.inEventLoop()) {
        next.invokeChannelActive();
    } else {
        executor.execute(new Runnable() {
            @Override
            public void run() {
                next.invokeChannelActive();
            }
        });
    }
}
```

```java
@Override
public void channelActive(ChannelHandlerContext ctx) {
    ctx.fireChannelActive();

    readIfIsAutoRead();
}

/**
 * In HeadContext
 */
private void readIfIsAutoRead() {
    if (channel.config().isAutoRead()) {
        channel.read();
    }
}
```

```java
// AbstractChannelHandlerContext#disconnect()
@Override
public ChannelFuture disconnect(final ChannelPromise promise) {
    if (!channel().metadata().hasDisconnect()) {
        // Translate disconnect to close if the channel has no notion of disconnect-reconnect.
        // So far, UDP/IP is the only transport that has such behavior.
        return close(promise);
    }
    if (isNotValidPromise(promise, false)) {
        // cancelled
        return promise;
    }

    final AbstractChannelHandlerContext next = findContextOutbound(MASK_DISCONNECT);
    EventExecutor executor = next.executor();
    if (executor.inEventLoop()) {
        next.invokeDisconnect(promise);
    } else {
        safeExecute(executor, new Runnable() {
            @Override
            public void run() {
                next.invokeDisconnect(promise);
            }
        }, promise, null, false);
    }
    return promise;
}
```

### fireChannelRegistered

`fireChannelRegistered()` 是 Channel 成功注册到 EventLoop 后由 pipeline 触发的首个入站事件，沿 `HeadContext` 向后传播，逐个调用各 `ChannelInboundHandler.channelRegistered(ctx)`。它发生在 `fireChannelActive()` 之前——只有注册完成后才会进入 active 状态。

```java
// DefaultChannelPipeline
@Override
public final ChannelPipeline fireChannelRegistered() {
    AbstractChannelHandlerContext.invokeChannelRegistered(head);
    return this;
}

static void invokeChannelRegistered(final AbstractChannelHandlerContext next) {
    EventExecutor executor = next.executor();
    if (executor.inEventLoop()) {
        next.invokeChannelRegistered();
    } else {
        executor.execute(new Runnable() {
            @Override
            public void run() {
                next.invokeChannelRegistered();
            }
        });
    }
}
```

```java
// AbstractChannel#register0()
// 注册完成后的调用序列（节选）
pipeline.fireChannelRegistered();
if (isActive()) {
    // 仅当 channel 已处于 active 才继续触发 active / autoRead
    if (firstRegistration) {
        pipeline.fireChannelActive();
    } else if (config().isAutoRead()) {
        beginRead();
    }
}
```

与 `fireChannelActive` 一样，若当前线程不是 EventLoop 线程，传播动作会被封装成 task 提交到该 EventExecutor，保证所有 handler 回调都在同一 EventLoop 线程串行执行。

## ChannelHandler

Handles an I/O event or intercepts an I/O operation, and forwards it to its next handler in its ChannelPipeline.

**Sub-types**

ChannelHandler itself does not provide many methods, but you usually have to implement one of its subtypes:

- ChannelInboundHandler to handle inbound I/O events, and
- ChannelOutboundHandler to handle outbound I/O operations.

Alternatively, the following adapter classes are provided for your convenience:

- ChannelInboundHandlerAdapter to handle inbound I/O events,
- ChannelOutboundHandlerAdapter to handle outbound I/O operations, and
- ChannelDuplexHandler to handle both inbound and outbound events

For more information, please refer to the documentation of each subtype.

**The context object**

A ChannelHandler is provided with a ChannelHandlerContext object.
A ChannelHandler is supposed to interact with the ChannelPipeline it belongs to via a context object.
Using the context object, the ChannelHandler can pass events upstream or downstream, modify the pipeline dynamically, or store the information (using AttributeKeys) which is specific to the handler.

**State management**

A ChannelHandler often needs to store some stateful information. The simplest and recommended approach is to use member variables:

```java
 public interface Message {
     // your methods here
 }

 public class DataServerHandler extends SimpleChannelInboundHandler<Message> {

     private boolean loggedIn;

      @Override
     public void channelRead0(ChannelHandlerContext ctx, Message message) {
         if (message instanceof LoginMessage) {
             authenticate((LoginMessage) message);
             loggedIn = true;
         } else (message instanceof GetDataMessage) {
             if (loggedIn) {
                 ctx.writeAndFlush(fetchSecret((GetDataMessage) message));
             } else {
                 fail();
             }
         }
     }
     ...
 }
 
```

Because the handler instance has a state variable which is dedicated to one connection, you have to create a new handler instance for each new channel to avoid a race condition where a unauthenticated client can get the confidential information:

```java
 // Create a new handler instance per channel.
 // See ChannelInitializer.initChannel(Channel).
 public class DataServerInitializer extends ChannelInitializer<Channel> {
      @Override
     public void initChannel(Channel channel) {
         channel.pipeline().addLast("handler", new DataServerHandler());
     }
 }

 
```

**Using AttributeKeys**

Although it's recommended to use member variables to store the state of a handler, for some reason you might not want to create many handler instances.
In such a case, you can use AttributeKeys which is provided by ChannelHandlerContext:

```java
 public interface Message {
     // your methods here
 }

  @Sharable
 public class DataServerHandler extends SimpleChannelInboundHandler<Message> {
     private final AttributeKey<Boolean> auth =
           AttributeKey.valueOf("auth");

      @Override
     public void channelRead(ChannelHandlerContext ctx, Message message) {
         Attribute<Boolean> attr = ctx.attr(auth);
         if (message instanceof LoginMessage) {
             authenticate((LoginMessage) o);
             attr.set(true);
         } else (message instanceof GetDataMessage) {
             if (Boolean.TRUE.equals(attr.get())) {
                 ctx.writeAndFlush(fetchSecret((GetDataMessage) o));
             } else {
                 fail();
             }
         }
     }
     ...
 }
 
```

Now that the state of the handler is attached to the ChannelHandlerContext, you can add the same handler instance to different pipelines:

```java
 public class DataServerInitializer extends ChannelInitializer<Channel> {

     private static final DataServerHandler SHARED = new DataServerHandler();

      @Override
     public void initChannel(Channel channel) {
         channel.pipeline().addLast("handler", SHARED);
     }
 }
 
```

**The `@Sharable` annotation**

In the example above which used an AttributeKey, you might have noticed the `@Sharable` annotation.

If a ChannelHandler is annotated with the `@Sharable` annotation, it means you can create an instance of the handler just once and add it to one or more ChannelPipelines multiple times without a race condition.

If this annotation is not specified, you have to create a new handler instance every time you add it to a pipeline because it has unshared state such as member variables.

This annotation is provided for documentation purpose, just like [the JCIP annotations](http://www.javaconcurrencyinpractice.com/annotations/doc/).

**Additional resources worth reading**

Please refer to the ChannelHandler, and ChannelPipeline to find out more about inbound and outbound operations, what fundamental differences they have, how they flow in a pipeline, and how to handle the operation in your application.

### LengthFieldBasedFrameDecoder

```java
// LengthFieldBasedFrameDecoder
@Override
protected final void decode(ChannelHandlerContext ctx, ByteBuf in, List<Object> out) throws Exception {
    Object decoded = decode(ctx, in);
    if (decoded != null) {
        out.add(decoded);
    }
}
```

lengthAdjustment

discardingTooLongFrame

tooLongFrameLength

bytesToDiscard

readableBytes < lengthFieldEndOffset, return null

### ChannelInitializer

#### initChannel

Only call by `handlerAdded` or `channelRegistered`.

Prevent multiple calls to initChannel().

```java
private boolean initChannel(ChannelHandlerContext ctx) throws Exception {
    if (initMap.add(ctx)) { // Guard against re-entrance.
        try {
            initChannel((C) ctx.channel());
        } catch (Throwable cause) {
            // Explicitly call exceptionCaught(...) as we removed the handler before calling initChannel(...).
            // We do so to prevent multiple calls to initChannel(...).
            exceptionCaught(ctx, cause);
        } finally {
            ChannelPipeline pipeline = ctx.pipeline();
            if (pipeline.context(this) != null) {
                pipeline.remove(this);
            }
        }
        return true;
    }
    return false;
}
```

Gets called after the ChannelHandler was added to the actual context and it's ready to handle events. If override this method ensure you call super!

```java
@Override
public void handlerAdded(ChannelHandlerContext ctx) throws Exception {
    if (ctx.channel().isRegistered()) {
        // This should always be true with our current DefaultChannelPipeline implementation.
        // The good thing about calling initChannel(...) in handlerAdded(...) is that there will be no ordering
        // surprises if a ChannelInitializer will add another ChannelInitializer. This is as all handlers will be added in the expected order.
        if (initChannel(ctx)) {
            // We are done with init the Channel, removing the initializer now.
            removeState(ctx);
        }
    }
}
```

Calls ChannelHandlerContext.fireChannelRegistered() to forward to the next ChannelInboundHandler in the ChannelPipeline. Sub-classes may override this method to change behavior.

```java
@Override
@SuppressWarnings("unchecked")
public final void channelRegistered(ChannelHandlerContext ctx) throws Exception {
    // Normally this method will never be called as handlerAdded(...) should call initChannel(...) and remove
    // the handler.
    if (initChannel(ctx)) {
        // we called initChannel(...) so we need to call now pipeline.fireChannelRegistered() to ensure we not
        // miss an event.
        ctx.pipeline().fireChannelRegistered();

        // We are done with init the Channel, removing all the state for the Channel now.
        removeState(ctx);
    } else {
        // Called initChannel(...) before which is the expected behavior, so just forward the event.
        ctx.fireChannelRegistered();
    }
}
```

### ChannelHandlerMask

每个 `ChannelHandler` 在加入 pipeline 时都会通过 `ChannelHandlerMask.mask(clazz)` 计算一个 `executionMask`（缓存于 `FastThreadLocal<WeakHashMap>`），用于快速判定该 handler 是否会处理某一类事件。`mask0()` 的算法是：初始 `mask = MASK_EXCEPTION_CAUGHT`；若实现 `ChannelInboundHandler` 则 `|= MASK_ALL_INBOUND`，若实现 `ChannelOutboundHandler` 则 `|= MASK_ALL_OUTBOUND`；随后对每个方法判断是否带 `@Skip` 注解（`isSkippable`），带则清掉对应位（`@Skip` 只能用于「只转发、什么都不做」的方法，且不被继承）。

源码：transport/src/main/java/io/netty/channel/ChannelHandlerMask.java:39-63（常量）、:76-164（mask/mask0）。

| 常量 | 值 | 对应事件 |
| --- | --- | --- |
| `MASK_EXCEPTION_CAUGHT` | `1` (`1 << 0`) | exceptionCaught |
| `MASK_CHANNEL_REGISTERED` | `1 << 1` | channelRegistered |
| `MASK_CHANNEL_UNREGISTERED` | `1 << 2` | channelUnregistered |
| `MASK_CHANNEL_ACTIVE` | `1 << 3` | channelActive |
| `MASK_CHANNEL_INACTIVE` | `1 << 4` | channelInactive |
| `MASK_CHANNEL_READ` | `1 << 5` | channelRead |
| `MASK_CHANNEL_READ_COMPLETE` | `1 << 6` | channelReadComplete |
| `MASK_USER_EVENT_TRIGGERED` | `1 << 7` | userEventTriggered |
| `MASK_CHANNEL_WRITABILITY_CHANGED` | `1 << 8` | channelWritabilityChanged |
| `MASK_BIND` | `1 << 9` | bind |
| `MASK_CONNECT` | `1 << 10` | connect |
| `MASK_DISCONNECT` | `1 << 11` | disconnect |
| `MASK_CLOSE` | `1 << 12` | close |
| `MASK_DEREGISTER` | `1 << 13` | deregister |
| `MASK_READ` | `1 << 14` | read（outbound 请求） |
| `MASK_WRITE` | `1 << 15` | write |
| `MASK_FLUSH` | `1 << 16` | flush |

入站 / 出站的组合掩码（源码 ChannelHandlerMask.java:57-63）：

```java
static final int MASK_ONLY_INBOUND =  MASK_CHANNEL_REGISTERED |
        MASK_CHANNEL_UNREGISTERED | MASK_CHANNEL_ACTIVE | MASK_CHANNEL_INACTIVE | MASK_CHANNEL_READ |
        MASK_CHANNEL_READ_COMPLETE | MASK_USER_EVENT_TRIGGERED | MASK_CHANNEL_WRITABILITY_CHANGED;
private static final int MASK_ALL_INBOUND = MASK_EXCEPTION_CAUGHT | MASK_ONLY_INBOUND;

static final int MASK_ONLY_OUTBOUND =  MASK_BIND | MASK_CONNECT | MASK_DISCONNECT |
        MASK_CLOSE | MASK_DEREGISTER | MASK_READ | MASK_WRITE | MASK_FLUSH;
private static final int MASK_ALL_OUTBOUND = MASK_EXCEPTION_CAUGHT | MASK_ONLY_OUTBOUND;
```

> [!TIP]
> `MASK_READ`/`MASK_WRITE`/`MASK_FLUSH`（位 14/15/16）属于出站掩码 `MASK_ONLY_OUTBOUND`，因为 `Channel.read()`/`write()`/`flush()` 本质是「请求底层执行」的出站操作。`MASK_EXCEPTION_CAUGHT` 同时包含在 `MASK_ALL_INBOUND` 与 `MASK_ALL_OUTBOUND` 中，因此 `exceptionCaught` 既能在入站链上向后传播，也能被出站 handler 处理。

### inbound

from head -> tail

```java
// DefaultChannelPipeline
@Override
public final ChannelPipeline fireChannelRead(Object msg) {
  AbstractChannelHandlerContext.invokeChannelRead(head, msg);
  return this;
}

// AbstractChannelHandlerContext
@Override
public ChannelHandlerContext fireChannelRead(final Object msg) {
  invokeChannelRead(findContextInbound(MASK_CHANNEL_READ), msg);
  return this;
}

static void invokeChannelRead(final AbstractChannelHandlerContext next, Object msg) {
    final Object m = next.pipeline.touch(ObjectUtil.checkNotNull(msg, "msg"), next);
    EventExecutor executor = next.executor();
    if (executor.inEventLoop()) {
        next.invokeChannelRead(m);
    } else {
        executor.execute(new Runnable() {
            @Override
            public void run() {
                next.invokeChannelRead(m);
            }
        });
    }
}


private void invokeChannelRead(Object msg) {
  if (invokeHandler()) {
    try {
      ((ChannelInboundHandler) handler()).channelRead(this, msg);
    } catch (Throwable t) {
      invokeExceptionCaught(t);
    }
  } else {
    fireChannelRead(msg);
  }
}
```

Makes best possible effort to detect if ChannelHandler.handlerAdded(ChannelHandlerContext) was called yet. If not return false and if called or could not detect return true. If this method returns false we will not invoke the ChannelHandler but just forward the event. This is needed as DefaultChannelPipeline may already put the ChannelHandler in the linked-list but not called ChannelHandler.handlerAdded(ChannelHandlerContext).

```java
private boolean invokeHandler() {
    // Store in local variable to reduce volatile reads.
    int handlerState = this.handlerState;
    return handlerState == ADD_COMPLETE || (!ordered && handlerState == ADD_PENDING);
}
```

```java
// AbstractChannelHandlerContext
@Override
public ChannelHandlerContext fireChannelRead(final Object msg) {
  invokeChannelRead(findContextInbound(MASK_CHANNEL_READ), msg);
  return this;
}

private AbstractChannelHandlerContext findContextInbound(int mask) {
    AbstractChannelHandlerContext ctx = this;
    EventExecutor currentExecutor = executor();
    do {
        ctx = ctx.next;
    } while (skipContext(ctx, currentExecutor, mask, MASK_ONLY_INBOUND));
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

`skipContext` 返回 `true` 表示「应跳过该 ctx」，其逻辑等价于两个条件的「或」：

1. `(executionMask & (onlyMask | mask)) == 0`：该 handler 连这一大类事件都不具备执行资格（比如纯 outbound handler 对 inbound 事件），无论 executor 是否相同直接跳过；
2. `executor == currentExecutor && (executionMask & mask) == 0`：处于**同一** `EventExecutor` 且该**具体事件位**为 0（方法被 `@Skip` 或不属于该接口实现），可安全跳过。

若 handler 处于**不同** executor 且具体事件位为 0，则条件 1 可能为 `false`（它还有别的 inbound 位）、条件 2 为 `false`（executor 不同），`skipContext` 返回 `false` → 必须 `invoke` 该 ctx（即便方法被 `@Skip` 也只做转发），以跨 executor 保证事件顺序（issue #10067）。

`findContextInbound` 从当前 ctx 沿 `next` 向后（朝 Tail）移动、`findContextOutbound` 沿 `prev` 向前（朝 Head）移动，二者都靠 `skipContext` 过滤出下一个真正会处理事件的 handler，因此天然形成了 **inbound: Head → Tail、outbound: Tail → Head** 的传递方向（源码 transport/src/main/java/io/netty/channel/AbstractChannelHandlerContext.java:927-954）。
```

#### HeadContext

HeadContext 既是 Inbound 处理器，也是 Outbound 处理器。它分别实现了 ChannelInboundHandler 和 ChannelOutboundHandler。网络数据写入操作的入口就是由 HeadContext 节点完成的。HeadContext 作为  Pipeline 的头结点负责读取数据并开始传递 InBound 事件，当数据处理完成后，数据会反方向经过 Outbound 处理器，最终传递到 HeadContext，所以 HeadContext 又是处理 Outbound 事件的最后一站

```java
final class HeadContext extends AbstractChannelHandlerContext
        implements ChannelOutboundHandler, ChannelInboundHandler {

    private final Unsafe unsafe;

    HeadContext(DefaultChannelPipeline pipeline) {
        super(pipeline, null, HEAD_NAME, HeadContext.class);
        unsafe = pipeline.channel().unsafe();
        setAddComplete();
    }

  final boolean setAddComplete() {
    for (;;) {
      int oldState = handlerState;
      if (oldState == REMOVE_COMPLETE) {
        return false;
      }
      // Ensure we never update when the handlerState is REMOVE_COMPLETE already.
      // oldState is usually ADD_PENDING but can also be REMOVE_COMPLETE when an EventExecutor is used that is not
      // exposing ordering guarantees.
      if (HANDLER_STATE_UPDATER.compareAndSet(this, oldState, ADD_COMPLETE)) {
        return true;
      }
    }
  }
}
```

```java
@Override
public void bind(
        ChannelHandlerContext ctx, SocketAddress localAddress, ChannelPromise promise) {
    unsafe.bind(localAddress, promise);
}
```

```java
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

Make sure use same EventLoop

```java
abstract class AbstractChannelHandlerContext implements ChannelHandlerContext, ResourceLeakHint {
    static void invokeChannelRead(final AbstractChannelHandlerContext next, Object msg) {
        final Object m = next.pipeline.touch(ObjectUtil.checkNotNull(msg, "msg"), next);
        EventExecutor executor = next.executor();
        if (executor.inEventLoop()) {
            next.invokeChannelRead(m);
        } else {
            executor.execute(new Runnable() {
                @Override
                public void run() {
                    next.invokeChannelRead(m);
                }
            });
        }
    }
}
```

```java
// HeadContext
public void channelRead(ChannelHandlerContext ctx, Object msg) {
    ctx.fireChannelRead(msg);
}
```

```java
abstract class AbstractChannelHandlerContext implements ChannelHandlerContext, ResourceLeakHint {
    public ChannelHandlerContext fireChannelRead(final Object msg) {
        invokeChannelRead(findContextInbound(MASK_CHANNEL_READ), msg);
        return this;
    }

    private AbstractChannelHandlerContext findContextInbound(int mask) {
        AbstractChannelHandlerContext ctx = this;
        EventExecutor currentExecutor = executor();
        do {
            ctx = ctx.next;
        } while (skipContext(ctx, currentExecutor, mask, MASK_ONLY_INBOUND));
        return ctx;
    }
}
```

#### HeadContext#write

数据将会在 Pipeline 中一直寻找 Outbound 节点并向前传播，直到 Head 节点结束，由 Head 节点完成最后的数据发送

```java
// HeadContext
@Override
public void write(ChannelHandlerContext ctx, Object msg, ChannelPromise promise) {
    unsafe.write(msg, promise);
}
```

Head 节点是通过调用 unsafe 对象完成数据写入的，unsafe 对应的是 NioSocketChannelUnsafe 对象实例，最终调用到 AbstractChannel 中的 write 方法

该方法有两个重要的点需要指出：

1. filterOutboundMessage 方法会对待写入的 msg 进行过滤，如果 msg 使用的不是 DirectByteBuf，那么它会将 msg 转换成 DirectByteBuf。
2. ChannelOutboundBuffer 可以理解为一个缓存结构，从源码最后一行 outboundBuffer.addMessage 可以看出是在向这个缓存中添加数据，所以 ChannelOutboundBuffer 才是理解数据发送的关键。

> 只调用 write 方法，数据并不会被真正发送出去，而是存储在 ChannelOutboundBuffer 的缓存内

```java
// AbstractChannel.AbstractUnsafe
@Override
public final void write(Object msg, ChannelPromise promise) {
    assertEventLoop();

    ChannelOutboundBuffer outboundBuffer = this.outboundBuffer;
    if (outboundBuffer == null) {
        try {
            // release message now to prevent resource-leak
            ReferenceCountUtil.release(msg);
        } finally {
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
#### filterOutboundMessage
filterOutboundMessage 方法 取决于具体Channel的实现 以常用的NioByteChannel为例 只会接受 ByteBuf 类型以及 FileRegion 类型的 msg 数据 同时会将 heap buffer 转换成 direct buffer

> FileRegion 是Netty定义的用来通过零拷贝的方式网络传输文件数据


```java
public abstract class AbstractNioByteChannel extends AbstractNioChannel {
    @Override
    protected final Object filterOutboundMessage(Object msg) {
        if (msg instanceof ByteBuf) {
            ByteBuf buf = (ByteBuf) msg;
            if (buf.isDirect()) {
                return msg;
            }

            return newDirectBuffer(buf);
        }

        if (msg instanceof FileRegion) {
            return msg;
        }

        throw new UnsupportedOperationException(
            "unsupported message type: " + StringUtil.simpleClassName(msg) + EXPECTED_TYPES);
    }
}
```



pipeline 中会有一个 estimatorHandle 专门用来计算待发送 ByteBuffer 的大小。这个 estimatorHandle 会在 pipeline 对应的 Channel 中的配置类创建的时候被初始化

```java
public class DefaultChannelPipeline implements ChannelPipeline {
    private volatile MessageSizeEstimator.Handle estimatorHandle;

    final MessageSizeEstimator.Handle estimatorHandle() {
        MessageSizeEstimator.Handle handle = estimatorHandle;
        if (handle == null) {
            handle = channel.config().getMessageSizeEstimator().newHandle();
            if (!ESTIMATOR.compareAndSet(this, null, handle)) {
                handle = estimatorHandle;
            }
        }
        return handle;
    }
}
```

#### SimpleChannelInboundHandler

`SimpleChannelInboundHandler` 在 `channelRead` 中按类型匹配后调用用户实现的 `channelRead0`，并在 `finally` 中按 `autoRelease` 释放 `msg`：

```java
// SimpleChannelInboundHandler
@Override
public void channelRead(ChannelHandlerContext ctx, Object msg) throws Exception {
    boolean release = true;
    try {
        if (acceptInboundMessage(msg)) {
            I imsg = (I) msg;
            channelRead0(ctx, imsg);          // 用户逻辑
        } else {
            release = false;
            ctx.fireChannelRead(msg);          // 类型不匹配，直接向后传递，不释放
        }
    } finally {
        if (autoRelease && release) {
            ReferenceCountUtil.release(msg);   // 处理过的 msg 在此被 release（referenceCount -1）
        }
    }
}
```

关键点：

- `autoRelease` 默认 `true`（无参构造器 `SimpleChannelInboundHandler()` 即 `this(true)`），构造时也可显式指定；`acceptInboundMessage` 借助 `TypeParameterMatcher` 判断 `msg` 是否匹配泛型 `I`。源码：transport/src/main/java/io/netty/channel/SimpleChannelInboundHandler.java:42-109。
- 若 `msg` 匹配类型并被 `channelRead0` 消费，方法返回后即被 `ReferenceCountUtil.release(msg)` 释放——这与 `read()` 之后对象进入 pipeline、以及 `TailContext` 对未消费 msg 兜底 `release` 的语义一致（见上方 `#### TailContext`）。
- 若要把 `msg` 继续传给后续 handler，必须在 `channelRead0` 内调用 `ReferenceCountUtil.retain(msg)` 提升引用计数，否则消息会在 `finally` 被提前释放，导致后续 `use-after-free`。
- 类型不匹配时 `release = false` 并 `fireChannelRead` 向后传递，由后续 handler 或 `TailContext` 负责释放。

### outbound

tail -> head

#### TailContext

```java
// A special catch-all handler that handles both bytes and messages.
final class TailContext extends AbstractChannelHandlerContext implements ChannelInboundHandler {

    TailContext(DefaultChannelPipeline pipeline) {
        super(pipeline, null, TAIL_NAME, TailContext.class);
        setAddComplete();
    }
}
```

Called once a message hit the end of the ChannelPipeline without been handled by the user in ChannelInboundHandler.channelRead(ChannelHandlerContext, Object).
This method is responsible to call **ReferenceCountUtil.release(Object)** on the given msg at some point.

```java
 @Override
        public void channelRead(ChannelHandlerContext ctx, Object msg) {
            onUnhandledInboundMessage(ctx, msg);
        }

 protected void onUnhandledInboundMessage(ChannelHandlerContext ctx, Object msg) {
        onUnhandledInboundMessage(msg);
        if (logger.isDebugEnabled()) {
            logger.debug("Discarded message pipeline : {}. Channel : {}.",
                         ctx.pipeline().names(), ctx.channel());
        }
    }

protected void onUnhandledInboundMessage(Object msg) {
    try {
			// log
    } finally {
        ReferenceCountUtil.release(msg);
    }
}
```



TailContext 提供了兜底的异常处理逻辑





##### addMessage

ChannelOutboundBuffer 包含三个非常重要的指针：第一个被写到缓冲区的节点 flushedEntry、第一个未被写到缓冲区的节点 unflushedEntry和最后一个节点 tailEntry

```java
public final class ChannelOutboundBuffer {
    public void addMessage(Object msg, int size, ChannelPromise promise) {
        Entry entry = Entry.newInstance(msg, size, total(msg), promise);
        if (tailEntry == null) {
            flushedEntry = null;
        } else {
            Entry tail = tailEntry;
            tail.next = entry;
        }
        tailEntry = entry;
        if (unflushedEntry == null) {
            unflushedEntry = entry;
        }

        // increment pending bytes after adding message to the unflushed arrays.
        // See https://github.com/netty/netty/issues/1619
        incrementPendingOutboundBytes(entry.pendingSize, false);
    }
}
```

第一次调用 write，因为链表里只有一个数据，所以 unflushedEntry 和 tailEntry 指针都指向第一个添加的数据 msg1。flushedEntry 指针在没有触发 flush 动作时会一直指向 NULL。

第二次调用 write，tailEntry 指针会指向新加入的 msg2，unflushedEntry 保持不变。

第 N 次调用 write，tailEntry 指针会不断指向新加入的 msgN，unflushedEntry 依然保持不变，unflushedEntry 和 tailEntry 指针之间的数据都是未写入 Socket 缓冲区的。

每次写入数据后都会调用 incrementPendingOutboundBytes 方法判断缓存的水位线





### exception

> [!TIP]
>
> 入站异常事件沿 inbound 方向（Head → Tail）向后传播，与 handler 添加顺序一致；出站异常一般不走 `exceptionCaught`，而是通过 `ChannelFuture`/`ChannelPromise` 通知调用方。

`fireExceptionCaught` 从 `HeadContext` 起步，借助 `findContextInbound(MASK_EXCEPTION_CAUGHT)` 寻找下一个具备异常执行资格的 handler（源码 transport/src/main/java/io/netty/channel/AbstractChannelHandlerContext.java:268-284）：

```java
// AbstractChannelHandlerContext
@Override
public ChannelHandlerContext fireExceptionCaught(final Throwable cause) {
    AbstractChannelHandlerContext next = findContextInbound(MASK_EXCEPTION_CAUGHT);
    ObjectUtil.checkNotNull(cause, "cause");
    if (next.executor().inEventLoop()) {
        next.invokeExceptionCaught(cause);
    } else {
        next.executor().execute(() -> next.invokeExceptionCaught(cause));
    }
    return this;
}
```

`HeadContext.exceptionCaught` 只是 `ctx.fireExceptionCaught(cause)` 继续向后传；当异常抵达 `TailContext` 仍无人处理时，`TailContext.exceptionCaught` 调用 `onUnhandledInboundException(cause)`——打印 WARN 日志并 `ReferenceCountUtil.release(cause)` 释放（源码 transport/src/main/java/io/netty/channel/DefaultChannelPipeline.java:929-940、:1351-1353、:1213-1222）。

因此排查异常时，推荐在 pipeline 末端（Tail 之前）放置统一异常处理器（`ChannelDuplexHandler`/`ChannelInboundHandler` 重写 `exceptionCaught`，处理完后 `ctx.fireExceptionCaught(cause)` 继续传播，或按需吞掉）。



### flush

flush 的核心逻辑主要分为两个步骤：addFlush 和 flush0

```java
protected abstract class AbstractUnsafe implements Unsafe {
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
}
```


#### addFlush

Add a flush to this ChannelOutboundBuffer. This means all previous added messages are marked as flushed and so you will be able to handle them.

```java
public final class ChannelOutboundBuffer {
    public void addFlush() {
        // There is no need to process all entries if there was already a flush before and no new messages
        // where added in the meantime.
        //
        // See https://github.com/netty/netty/issues/2577
        Entry entry = unflushedEntry;
        if (entry != null) {
            if (flushedEntry == null) {
                // there is no flushedEntry yet, so start with the entry
                flushedEntry = entry;
            }
            do {
                flushed++;
                if (!entry.promise.setUncancellable()) {
                    // Was cancelled so make sure we free up memory and notify about the freed bytes
                    int pending = entry.cancel();
                    decrementPendingOutboundBytes(pending, false, true);
                }
                entry = entry.next;
            } while (entry != null);

            // All flushed so reset unflushedEntry
            unflushedEntry = null;
        }
    }
}
```


#### flush0
```java
protected abstract class AbstractUnsafe implements Unsafe {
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

        // Mark all pending write requests as failure if the channel is inactive.
        if (!isActive()) {
            try {
                // Check if we need to generate the exception at all.
                if (!outboundBuffer.isEmpty()) {
                    if (isOpen()) {
                        outboundBuffer.failFlushed(new NotYetConnectedException(), true);
                    } else {
                        // Do not trigger channelWritabilityChanged because the channel is closed already.
                        outboundBuffer.failFlushed(newClosedChannelException(initialCloseCause, "flush0()"), false);
                    }
                }
            } finally {
                inFlush0 = false;
            }
            return;
        }

        try {
            doWrite(outboundBuffer);
        } catch (Throwable t) {
            handleWriteError(t);
        } finally {
            inFlush0 = false;
        }
    }
}
```

##### doWrite

该方法负责将数据真正写入到 Socket 缓冲区


根据自旋锁次数重复调用 doWriteInternal 方法发送数据，每成功发送一次数据，自旋锁的次数 writeSpinCount 减 1，当 writeSpinCount 耗尽，那么 doWrite 操作将会被暂时中断


```java
public class NioSocketChannel extends AbstractNioByteChannel implements io.netty.channel.socket.SocketChannel {
    protected void doWrite(ChannelOutboundBuffer in) throws Exception {
        SocketChannel ch = javaChannel();
        /*
         * Returns the maximum loop count for a write operation until WritableByteChannel.write(ByteBuffer) returns a non-zero value. 
         * It is similar to what a spin lock is used for in concurrency programming. 
         * It improves memory utilization and write throughput depending on the platform that JVM runs on. 
         * The default value is 16.
         */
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

        incompleteWrite(writeSpinCount < 0);
    }

}
```



ChannelDuplexHandler which consolidates Channel.flush() / ChannelHandlerContext.flush() operations
(which also includes Channel.writeAndFlush(Object) / Channel.writeAndFlush(Object, ChannelPromise)
and ChannelOutboundInvoker.writeAndFlush(Object) / ChannelOutboundInvoker.writeAndFlush(Object, ChannelPromise)).

Flush operations are generally speaking expensive as these may trigger a syscall on the transport level.
Thus it is in most cases (where write latency can be traded with throughput) a good idea to try to minimize flush operations as much as possible.

If a read loop is currently ongoing, flush(ChannelHandlerContext) will not be passed on to the next ChannelOutboundHandler in the ChannelPipeline,
as it will pick up any pending flushes when channelReadComplete(ChannelHandlerContext) is triggered.
If no read loop is ongoing, the behavior depends on the consolidateWhenNoReadInProgress constructor argument:

- if false, flushes are passed on to the next handler directly;
- if true, the invocation of the next handler is submitted as a separate task on the event loop. Under high throughput,
  this gives the opportunity to process other flushes before the task gets executed, thus batching multiple flushes into one.

If explicitFlushAfterFlushes is reached the flush will be forwarded as well (whether while in a read loop, or while batching outside of a read loop).

If the Channel becomes non-writable it will also try to execute any pending flush operations.

> The FlushConsolidationHandler should be put as first ChannelHandler in the ChannelPipeline to have the best effect.

```java
public class FlushConsolidationHandler extends ChannelDuplexHandler {
    private final int explicitFlushAfterFlushes;
    private final boolean consolidateWhenNoReadInProgress;
    private final Runnable flushTask;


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

    private void scheduleFlush(final ChannelHandlerContext ctx) {
        if (nextScheduledFlush == null) {
            // Run as soon as possible, but still yield to give a chance for additional writes to enqueue.
            nextScheduledFlush = ctx.channel().eventLoop().submit(flushTask);
        }
    }

    @Override
    public void channelReadComplete(ChannelHandlerContext ctx) throws Exception {
        // This may be the last event in the read loop, so flush now!
        resetReadAndFlushIfNeeded(ctx);
        ctx.fireChannelReadComplete();
    }
  
    private void resetReadAndFlushIfNeeded(ChannelHandlerContext ctx) {
        readInProgress = false;
        flushIfNeeded(ctx);
    }
}
```

## Frame detection

如何支持与自定义协议

### ByteToMessageDecoder
ByteToMessageDecoder decodes bytes in a stream-like fashion from one ByteBuf to an other Message type.

Generally frame detection should be handled earlier in the pipeline by adding a `DelimiterBasedFrameDecoder`, `FixedLengthFrameDecoder`, `LengthFieldBasedFrameDecoder`, or `LineBasedFrameDecoder`.

If a custom frame decoder is required, then one needs to be careful when implementing one with ByteToMessageDecoder. Ensure there are enough bytes in the buffer for a complete frame by checking ByteBuf.readableBytes().
If there are not enough bytes for a complete frame, return without modifying the reader index to allow more bytes to arrive.

To check for complete frames without modifying the reader index, use methods like ByteBuf.getInt(int). One MUST use the reader index when using methods like ByteBuf.getInt(int).
For example calling in.getInt(0) is assuming the frame starts at the beginning of the buffer, which is not always the case. Use in.getInt(in.readerIndex()) instead.

> [!TIP]
> Be aware that sub-classes of ByteToMessageDecoder MUST NOT annotated with <font color='red'>@Sharable</font>.
>
> Some methods such as <font color='red'>ByteBuf.readBytes(int)</font> will cause a memory leak if the returned buffer is not released or added to the out List.
> Use derived buffers like <font color='blue'>ByteBuf.readSlice(int)</font> to avoid leaking memory.

channelRead -> callDecode -> decodeRemovalReentryProtection -> decode

#### LengthFieldBased



#### cumulate

cumulate before callDecode

```java
 public interface Cumulator {
        ByteBuf cumulate(ByteBufAllocator alloc, ByteBuf cumulation, ByteBuf in);
}
```

- memcopy default
- composite

Be aware that CompositeByteBuf use a more complex indexing implementation so depending on your use-case and the decoder implementation this may be slower than just use the MERGE_CUMULATOR.

### MessageToMessageDecoder

MessageToMessageDecoder decodes from one message to an other message.


```java

public class WorldClockClientInitializer extends ChannelInitializer<SocketChannel> {

    private final SslContext sslCtx;

    public WorldClockClientInitializer(SslContext sslCtx) {
        this.sslCtx = sslCtx;
    }

    @Override
    public void initChannel(SocketChannel ch) {
        ChannelPipeline p = ch.pipeline();
        if (sslCtx != null) {
            p.addLast(sslCtx.newHandler(ch.alloc(), WorldClockClient.HOST, WorldClockClient.PORT));
        }

        p.addLast(new ProtobufVarint32FrameDecoder());
        p.addLast(new ProtobufDecoder(WorldClockProtocol.LocalTimes.getDefaultInstance()));

        p.addLast(new ProtobufVarint32LengthFieldPrepender());
        p.addLast(new ProtobufEncoder());

        p.addLast(new WorldClockClientHandler());
    }
}
```

## Traffic

- ChannelTrafficShapingHandler
- GlobalTrafficShapingHandler
- GlobalChannelTrafficShapingHandler

set autoRead = false and schedule ReopenReadTimerTask

```java
public abstract class AbstractTrafficShapingHandler extends ChannelDuplexHandler {
  @Override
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
        }
      }
    }
    informReadOperation(ctx, now);
    ctx.fireChannelRead(msg);
  }
}
```

## Idle

### IdleStateHandler

IdleStateHandler triggers an IdleStateEvent when a Channel has not performed read, write, or both operation for a while.

Supported idle states:


| Property       | Meaning                                                                                                                                                                      |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| readerIdleTime | an IdleStateEvent whose state is IdleState.READER_IDLE will be triggered when no read was performed for the specified period of time.<br />Specify 0 to disable.             |
| writerIdleTime | an IdleStateEvent whose state is IdleState.WRITER_IDLE will be triggered when no write was performed for the specified period of time.<br />Specify 0 to disable.            |
| allIdleTime    | an IdleStateEvent whose state is IdleState.ALL_IDLE will be triggered when neither read nor write was performed for the specified period of time.<br />Specify 0 to disable. |

```java
public class IdleStateHandler extends ChannelDuplexHandler {
    public IdleStateHandler(
            long readerIdleTime, long writerIdleTime, long allIdleTime,
            TimeUnit unit) {
        this(false, readerIdleTime, writerIdleTime, allIdleTime, unit);
    }

    // This method will be invoked only if this handler was added before channelActive() event is fired.
    private void initialize(ChannelHandlerContext ctx) {
      // Avoid the case where destroy() is called before scheduling timeouts.
      // See: https://github.com/netty/netty/issues/143
      switch (state) {
        case 1:
        case 2:
          return;
        default:
          break;
      }
  
      state = 1;
      initOutputChanged(ctx);
  
      lastReadTime = lastWriteTime = ticksInNanos();
      if (readerIdleTimeNanos > 0) {
        readerIdleTimeout = schedule(ctx, new ReaderIdleTimeoutTask(ctx),
                readerIdleTimeNanos, TimeUnit.NANOSECONDS);
      }
      if (writerIdleTimeNanos > 0) {
        writerIdleTimeout = schedule(ctx, new WriterIdleTimeoutTask(ctx),
                writerIdleTimeNanos, TimeUnit.NANOSECONDS);
      }
      if (allIdleTimeNanos > 0) {
        allIdleTimeout = schedule(ctx, new AllIdleTimeoutTask(ctx),
                allIdleTimeNanos, TimeUnit.NANOSECONDS);
      }
    }
}
```

override userEventTriggered method and reply IdleStateEvent


| IdleState   | Task                  | Handler            | Handler Description                                                                  |
| ------------- | ----------------------- | -------------------- | -------------------------------------------------------------------------------------- |
| READER_IDLE | ReaderIdleTimeoutTask | ReadTimeoutHandler | Raises a ReadTimeoutException when no data was read within a certain period of time. |
| WRITER_IDLE | WriterIdleTimeoutTask |                    |                                                                                      |
| ALL_IDLE    | AllIdleTimeoutTask    |                    |                                                                                      |

WriteTimeoutHandler Raises a WriteTimeoutException when a write operation cannot finish in a certain period of time.


```java
private abstract static class AbstractIdleTask implements Runnable {
  private final ChannelHandlerContext ctx;
  AbstractIdleTask(ChannelHandlerContext ctx) {
    this.ctx = ctx;
  }
  @Override
  public void run() {
    if (!ctx.channel().isOpen()) {
      return;
    }
    run(ctx);
  }
  protected abstract void run(ChannelHandlerContext ctx);
}
```
ReaderIdleTimeoutTask
```java
private final class ReaderIdleTimeoutTask extends AbstractIdleTask {
    @Override
    protected void run(ChannelHandlerContext ctx) {
        long nextDelay = readerIdleTimeNanos;
        if (!reading) {
            nextDelay -= ticksInNanos() - lastReadTime;
        }

        if (nextDelay <= 0) {
            // Reader is idle - set a new timeout and notify the callback.
            readerIdleTimeout = schedule(ctx, this, readerIdleTimeNanos, TimeUnit.NANOSECONDS);

            boolean first = firstReaderIdleEvent;
            firstReaderIdleEvent = false;

            try {
                IdleStateEvent event = newIdleStateEvent(IdleState.READER_IDLE, first);
                channelIdle(ctx, event);
            } catch (Throwable t) {
                ctx.fireExceptionCaught(t);
            }
        } else {
            // Read occurred before the timeout - set a new timeout with shorter delay.
            readerIdleTimeout = schedule(ctx, this, nextDelay, TimeUnit.NANOSECONDS);
        }
    }
}
```

WriterIdleTimeoutTask
```java
private final class WriterIdleTimeoutTask extends AbstractIdleTask {
    @Override
    protected void run(ChannelHandlerContext ctx) {
        long lastWriteTime = IdleStateHandler.this.lastWriteTime;
        long nextDelay = writerIdleTimeNanos - (ticksInNanos() - lastWriteTime);
        if (nextDelay <= 0) {
            // Writer is idle - set a new timeout and notify the callback.
            writerIdleTimeout = schedule(ctx, this, writerIdleTimeNanos, TimeUnit.NANOSECONDS);

            boolean first = firstWriterIdleEvent;
            firstWriterIdleEvent = false;

            try {
                if (hasOutputChanged(ctx, first)) {
                    return;
                }

                IdleStateEvent event = newIdleStateEvent(IdleState.WRITER_IDLE, first);
                channelIdle(ctx, event);
            } catch (Throwable t) {
                ctx.fireExceptionCaught(t);
            }
        } else {
            // Write occurred before the timeout - set a new timeout with shorter delay.
            writerIdleTimeout = schedule(ctx, this, nextDelay, TimeUnit.NANOSECONDS);
        }
    }
}
```
hasOutputChanged
```java
public class IdleStateHandler extends ChannelDuplexHandler {
  private boolean hasOutputChanged(ChannelHandlerContext ctx, boolean first) {
    if (observeOutput) {

      // We can take this shortcut if the ChannelPromises that got passed into write()
      // appear to complete. It indicates "change" on message level and we simply assume
      // that there's change happening on byte level. If the user doesn't observe channel
      // writability events then they'll eventually OOME and there's clearly a different
      // problem and idleness is least of their concerns.
      if (lastChangeCheckTimeStamp != lastWriteTime) {
        lastChangeCheckTimeStamp = lastWriteTime;

        // But this applies only if it's the non-first call.
        if (!first) {
          return true;
        }
      }

      Channel channel = ctx.channel();
      Unsafe unsafe = channel.unsafe();
      ChannelOutboundBuffer buf = unsafe.outboundBuffer();

      if (buf != null) {
        int messageHashCode = System.identityHashCode(buf.current());
        long pendingWriteBytes = buf.totalPendingWriteBytes();

        if (messageHashCode != lastMessageHashCode || pendingWriteBytes != lastPendingWriteBytes) {
          lastMessageHashCode = messageHashCode;
          lastPendingWriteBytes = pendingWriteBytes;

          if (!first) {
            return true;
          }
        }

        long flushProgress = buf.currentProgress();
        if (flushProgress != lastFlushProgress) {
          lastFlushProgress = flushProgress;
          return !first;
        }
      }
    }

    return false;
  }
}
```
## TimeoutHandler

#### WriteTimeoutHandler



```java
private final class WriteTimeoutTask implements Runnable, ChannelFutureListener {
  @Override
  public void run() {
    // Was not written yet so issue a write timeout
    // The promise itself will be failed with a ClosedChannelException once the close() was issued
    // See https://github.com/netty/netty/issues/2159
    if (!promise.isDone()) {
      try {
        writeTimedOut(ctx);
      } catch (Throwable t) {
        ctx.fireExceptionCaught(t);
      }
    }
    removeWriteTimeoutTask(this);
  }
}
```

## Filter

## Log

- The default factory is *Slf4JLoggerFactory*.
- If SLF4J is not available, *Log4JLoggerFactory* is used.
- If Log4J is not available, *JdkLoggerFactory* is used.
-

You can change it to your preferred logging framework before other Netty classes are loaded: `InternalLoggerFactory.setDefaultFactory(Log4JLoggerFactory.INSTANCE)`;

> [!NOTE]
>
> The new default factory is effective only for the classes which were loaded after the default factory is changed.
> Therefore, setDefaultFactory(InternalLoggerFactory) should be called as early as possible and shouldn't be called more than once.



## Tuning

异常事件的处理顺序与 ChannelHandler 的添加顺序相同，会依次向后传播，与 Inbound 事件和 Outbound 事件无关



在 Netty  应用开发的过程中，良好的异常处理机制会让排查问题的过程事半功倍。所以推荐用户对异常进行统一拦截，然后根据实际业务场景实现更加完善的异常处理机制。通过异常传播机制的学习，我们应该可以想到最好的方法是在 ChannelPipeline 自定义处理器的末端添加统一的异常处理器



```java
public class ExceptionHandler extends ChannelDuplexHandler {

    @Override

    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) {

        if (cause instanceof RuntimeException) {

            System.out.println("Handle Business Exception Success.");

        }

    }

}

```





## Links

- [Netty](/docs/CS/Framework/Netty/Netty.md)
- [Channel](/docs/CS/Framework/Netty/Channel.md)
- [EventLoop](/docs/CS/Framework/Netty/EventLoop.md)
- [ByteBuf](/docs/CS/Framework/Netty/ByteBuf.md)
- [Bootstrap](/docs/CS/Framework/Netty/Bootstrap.md)
- [HashedWheelTimer](/docs/CS/Framework/Netty/HashedWheelTimer.md)
