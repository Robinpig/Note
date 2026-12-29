## Introduction

`java.util.concurrent.Flow` 是 JDK 9 随 **JEP 266: More Concurrency Updates** 引入的**响应式流（Reactive Streams）互操作层**。它本身不是一套算子库，也不是网络协议，而是四个嵌套接口——`Flow.Publisher`、`Flow.Subscriber`、`Flow.Subscription`、`Flow.Processor`——加上一个默认缓冲大小常量和一个最小可用的 `SubmissionPublisher` 实现。

`Flow.java` 的类声明和整体形态非常克制：

```java
public final class Flow {
    private Flow() {} // uninstantiable
    // Publisher / Subscriber / Subscription / Processor 四个嵌套接口
    static final int DEFAULT_BUFFER_SIZE = 256;
    public static int defaultBufferSize() {
        return DEFAULT_BUFFER_SIZE;
    }
}
```

- `Flow` 是 `final` 且构造器私有，只承载嵌套接口与 `defaultBufferSize()`；`@since 9`，作者 Doug Lea。
- 四个接口一共**七个方法**，全部是 `void` 的“单向消息”风格：订阅关系由 `Subscriber.onSubscribe(Subscription)` 建立，流速由 `Subscription.request(long)` 控制，数据由 `Subscriber.onNext` 推送，终态由 `onError` / `onComplete` 二选一，取消由 `Subscription.cancel()` 发起。
- `Publisher` 标了 `@FunctionalInterface`（唯一抽象方法 `subscribe`），可以用 lambda 表达；`Subscriber` 有四个方法，不是函数式接口；`Subscription` 只有两个控制方法；`Processor<T,R>` 只是 `Subscriber<T>` 与 `Publisher<R>` 的空组合接口，没有任何额外方法。
- `SubmissionPublisher<T>` 是 JDK 25 `java.util.concurrent` 包里唯一内置的 `Flow.Publisher` 实现，同时实现 `AutoCloseable`；类注释强调它适合作为“提交非 null 条目并异步分发给当前订阅者”的基础实现和子类化基类，而不是完整的响应式算子框架。

一个常见误解是把 JDK 的 `java.util.concurrent.Flow` 与社区库里的 `org.reactivestreams` 当同一套类型：二者规范语义对应，但**包名与类型完全不同**，`SubmissionPublisher` 并不实现 `org.reactivestreams.Publisher`，Reactor / RxJava 的发布者通常也没有直接实现 `Flow.Publisher`。在 JDK 侧组件与这些库之间互通时需要桥接适配器；不能直接赋值或强转。

| 接口 / 类 | 方法 | 角色 |
| :-- | :-- | :-- |
| `Flow.Publisher<T>` | `subscribe(Subscriber<? super T>)` | 生产/发布入口，接受订阅者并建立 Subscription |
| `Flow.Subscriber<T>` | `onSubscribe(Subscription)`、`onNext(T)`、`onError(Throwable)`、`onComplete()` | 消费端回调，按 subscription 严格串行调用 |
| `Flow.Subscription` | `request(long n)`、`cancel()` | 订阅控制句柄：需求计数（背压）与取消 |
| `Flow.Processor<T,R>` | 继承上面两组方法 | 既是 Subscriber 又是 Publisher，用于中间变换/桥接 |
| `SubmissionPublisher<T>` | `submit` / `offer` 家族、`subscribe`、`close` 家族、监控方法、`consume` | JDK 内置的最小 Publisher 实现 |
| `Flow.defaultBufferSize()` | 返回 `256` | 选择缓冲容量/请求批量的起始建议值 |

<div style="text-align: center;">

![Flow 协议生命周期与请求/取消/终态规则](./img/flow-protocol-lifecycle-sketch.svg)

<p style="text-align: center;">图 1. Flow 协议生命周期：Publisher.subscribe 触发一次 onSubscribe(Subscription)，Subscriber 通过 request(n) 累积需求、Publisher 最多推送累计 n 个 onNext；终态 onComplete / onError 二选一，cancel 是尽力而为的提前终止；所有回调对同一 Subscription 严格串行且具有 happens-before 顺序</p>

</div>

## The Flow Contract

### Publisher and Subscriber

四个嵌套接口的源码定义非常短：

```java
@FunctionalInterface
public static interface Publisher<T> {
    public void subscribe(Subscriber<? super T> subscriber);
}
public static interface Subscriber<T> {
    public void onSubscribe(Subscription subscription);
    public void onNext(T item);
    public void onError(Throwable throwable);
    public void onComplete();
}
public static interface Subscription {
    public void request(long n);
    public void cancel();
}
public static interface Processor<T,R> extends Subscriber<T>, Publisher<R> {
}
```

`Flow.java` 的 javadoc 和接口注释规定了这些回调之间的基本契约：

1. **`onSubscribe` 是先决条件**：`Publisher.subscribe` 成功时，会先用一个新的 `Subscription` 调用 `Subscriber.onSubscribe`；只有 `onSubscribe` 返回后（准确说在被调用之后），订阅者才可以通过 `request` 开启接收、通过 `cancel` 取消。`onSubscribe` 抛出异常时行为不作保证，但可能导致订阅未建立或被取消。
2. **每个 Subscription 的回调严格串行**：`Publisher` 必须保证对同一个订阅的 `Subscriber` 方法调用按 happens-before 顺序严格有序；`Subscriber` 的接口注释也写明方法“按严格顺序调用”。因此单个 Subscriber 处理单个 Subscription 时，不需要再为 `onNext` / `onComplete` / `onError` 之间的互斥加锁或 volatile（除非一个 Subscriber 同时持有多个 Subscription，或自己把回调交给其他线程）。
3. **需求驱动推送**：`Subscription.request(n)` 把 `n` 加到当前未满足需求上；`Subscriber` 只会收到至多累计请求数量的 `onNext`。如果 `n <= 0`，`Subscriber` 会收到带 `IllegalArgumentException` 的 `onError` 信号（注意：是异步 `onError`，不是 `request` 直接抛异常）。`Long.MAX_VALUE` 可视为无限需求。
4. **终态二选一**：`onError` 表示不可恢复错误，之后该 Subscription 不再调用任何 `Subscriber` 方法；`onComplete` 表示确定不会再发消息的正常结束，之后也不再调用任何方法。两者互斥，既不应重复，也不应在终态之后混入 `onNext`。
5. **`cancel` 是尽力而为（best-effort）**：取消后仍可能收到已经在途的消息；取消后的 Subscription 不要求最终一定收到 `onComplete` 或 `onError`。
6. **`Processor` 两端都要守约**：作为 `Subscriber`，它要遵守对上游的 `request` 背压；作为 `Publisher`，它要对下游履行 `subscribe`、需求和终态协议。典型实现是在上游 `onNext` 时按下游需求转换并发布，或在内部缓冲并向上游按需 `request`。
7. **空值与非法参数**：`Publisher.subscribe(null)` 抛 `NullPointerException`；`Subscription.request(n <= 0)` 按协议最终以 `onError(IllegalArgumentException)` 通知；`SubmissionPublisher` 的发布方法对 `item == null` 直接抛 `NullPointerException`。
8. **错误处理与取消的边界**：`Subscriber` 方法自身抛出异常时，Flow 接口只保证“结果不作保证 / 可能导致订阅取消”，具体处理由实现决定；`SubmissionPublisher` 对此有明确策略（见下文）。

`Flow.Publisher` 的 javadoc 还给出了三个示例，分别代表三种典型策略：

- `OneShotPublisher`：只允许一次订阅，`subscribe` 时若已订阅则调用 `subscriber.onError(IllegalStateException)`；`request(n <= 0)` 通过执行器异步发 `onError(IllegalArgumentException)`，`request` 正数时异步发一个 `true` 再 `onComplete`。
- `SampleSubscriber<T>`：用 `bufferSize` 做批量请求。初始 `request(bufferSize)`，把 `count` 设为 `bufferSize - bufferSize / 2`；每次 `onNext` 递减 `count`，减到 0 时再 `request(count = bufferSize - bufferSize / 2)`。当 `bufferSize = 64` 时，未完成请求量保持在 32 到 64 之间，避免逐条 `request(1)` 的通信开销，也不会一次性打出无限需求。
- `UnboundedSubscriber<T>`：在 `onSubscribe` 中直接 `request(Long.MAX_VALUE)`，表示完全不需要背压，适合消费者处理速度确定跟得上的场景。

`Flow.defaultBufferSize()` 当前实现返回 `DEFAULT_BUFFER_SIZE = 256`；它不是强制默认值，只是给 `SubmissionPublisher` 构造器、`request` 批量大小和缓冲区容量选择提供一个统一参考起点（`SubmissionPublisher()` 无参构造器就使用它作为 `maxBufferCapacity`）。

### Demand Accounting and Ordering

可以把 Flow 协议看成一个非常小的状态机：

- **初始**：`Publisher.subscribe` 被调用；
- **建立**：`onSubscribe(subscription)` 只调用一次；
- **活跃**：`request(n)` 可能被调用多次，需求累计；`onNext` 每次消耗 1 个需求；`request(0)` / 负数使订阅直接进入 `onError(IllegalArgumentException)`；
- **终止**：`onComplete()` 或 `onError(t)` 只能出现一个；`cancel()` 可以在任意时刻由 Subscriber 调用，之后 Publisher 停止发送（允许在途消息和不需要终态）。

需求计数在实现里通常要防溢出。`SubmissionPublisher` 的 `request` 用饱和加法：

```java
public final void request(long n) {
    if (n > 0L) {
        for (;;) {
            long p = demand, d = p + n;  // saturate
            if (casDemand(p, d < p ? Long.MAX_VALUE : d))
                break;
        }
        startOnSignal(RUN | ACTIVE | REQS);
    }
    else
        onError(new IllegalArgumentException(
                    "non-positive subscription request"));
}
```

`d = p + n` 若溢出变成负数（`d < p`），就饱和到 `Long.MAX_VALUE`，而不是回绕成负需求。这个细节在 Reactive Streams 规范里对应“把需求累加截断在 `Long.MAX_VALUE`”的要求；`SubmissionPublisher` 用 CAS 循环保证并发 `request` 不丢增量。

`Subscriber` 回调的串行性不是靠 `SubmissionPublisher` 给每个回调加锁，而是由 `BufferedSubscription` 保证**同一时刻只有一个消费任务**在跑：`ctl` 里的 `RUN` 位保证最多一个 ConsumerTask；消费任务退出前会重新检查 `tail`、`demand`、`COMPLETE`，必要时由发布线程或 `request`/`onError` 等信号重新启动新任务。下面会展开这套实现。

## SubmissionPublisher Architecture

### Class Shape and Construction

`SubmissionPublisher` 的类声明、容量常量与容量取整逻辑如下：

```java
public class SubmissionPublisher<T> implements Publisher<T>, AutoCloseable {
    /** The largest possible power of two array size. */
    static final int BUFFER_CAPACITY_LIMIT = 1 << 30;
    /** Initial buffer capacity used when maxBufferCapacity is greater. */
    static final int INITIAL_CAPACITY = 32;
    /** Round capacity to power of 2, at most limit. */
    static final int roundCapacity(int cap) {
        int n = cap - 1;
        n |= n >>> 1;
        n |= n >>> 2;
        n |= n >>> 4;
        n |= n >>> 8;
        n |= n >>> 16;
        return (n <= 0) ? 1 : // at least 1
            (n >= BUFFER_CAPACITY_LIMIT) ? BUFFER_CAPACITY_LIMIT : n + 1;
    }
    ...
}
```

`roundCapacity` 的行为：

- `cap = 1` → `n = 0` → 返回 `1`；
- `cap = 2` → `n = 1` → 返回 `2`；`cap = 3` → `n = 2`，按位或后 `3` → 返回 `4`；
- 一般地，`cap` 向上取到最近的 2 的幂；最大值封顶 `1 << 30`；
- 所以 `new SubmissionPublisher<>(executor, 100)` 的 `maxBufferCapacity` 实际是 `128`，`getMaxBufferCapacity()` 返回取整后的值，不是传入的 100；传入 `0` 或负数在构造器里直接抛 `IllegalArgumentException`。

主要实例字段：

```java
BufferedSubscription<T> clients;
final ReentrantLock lock;
volatile boolean closed;
boolean subscribed;
Thread owner;
volatile Throwable closedException;
final Executor executor;
final BiConsumer<? super Subscriber<? super T>, ? super Throwable> onNextHandler;
final int maxBufferCapacity;
```

- **`clients`**：所有活跃 `BufferedSubscription` 构成的单向链表（通过 `BufferedSubscription.next` 串起）。发布循环遍历链表；订阅/取消/清理也在锁内或遍历中顺带摘除已关闭节点。链表方式让发布时遍历简单；重复订阅检查是 O(n)，但订阅频率通常远低于发布频率。
- **`lock`**：`ReentrantLock`，类注释说明它主要用来跨多个 source 线程做互斥，并在用户回调/发布操作周围建立 acquire-release 顺序；它也保证同一时刻只有一个生产者向每个 `BufferedSubscription` 写入（除了单源偏向优化）。
- **`closed` / `closedException`**：`closed` 在锁内更新，`volatile` 供无锁快路径读取；`closedException` 仅在 `closeExceptionally` 成功时写入（普通 `close` 保持 `null`）。
- **`subscribed` / `owner`**：第一个调用 `subscribe` 的线程记录为 `owner`；只要 item 提交始终来自同一个 owner 线程，就允许走 biased release 写（`QA.setRelease`）而不用 CAS；一旦其他线程发布，`owner` 被清为 `null`，之后 `unowned` 为 true，必须使用 CAS。
- **`executor`**：异步投递任务使用的执行器，构造后 final；`onNextHandler` 仅在 `Subscriber.onNext` 抛异常时使用；`maxBufferCapacity` 已经过 `roundCapacity`。

构造器：

```java
public SubmissionPublisher(Executor executor, int maxBufferCapacity,
                           BiConsumer<? super Subscriber<? super T>, ? super Throwable> handler) {
    if (executor == null)
        throw new NullPointerException();
    if (maxBufferCapacity <= 0)
        throw new IllegalArgumentException("capacity must be positive");
    this.lock = new ReentrantLock();
    this.executor = executor;
    this.onNextHandler = handler;
    this.maxBufferCapacity = roundCapacity(maxBufferCapacity);
}
public SubmissionPublisher(Executor executor, int maxBufferCapacity) {
    this(executor, maxBufferCapacity, null);
}
public SubmissionPublisher() {
    this(ForkJoinPool.asyncCommonPool(), Flow.defaultBufferSize(), null);
}
```

无参构造器的默认执行器值得单独说明：它不是直接写 `ForkJoinPool.commonPool()`，而是 `ForkJoinPool.asyncCommonPool()`。查看 JDK 25 `ForkJoinPool` 源码，这个方法返回的仍是同一个 common pool，但如果把系统属性 `java.util.concurrent.ForkJoinPool.common.parallelism` 设成了 0，它会把 common pool 的 parallelism 从 0 改成 2。因为 `SubmissionPublisher` 需要至少一个独立线程来跑消费任务；如果 common pool 并行度为 0，异步投递无法推进（或在调用线程里意外卡住）。这个“强制至少 2”的行为只针对 common pool 并行度为 0 的边界配置，不是创建新线程池。

### Subscribing and Closing

`subscribe` 在创建 `BufferedSubscription` 时只分配初始 ring buffer 数组：`min(maxBufferCapacity, INITIAL_CAPACITY = 32)` 个槽位。随后在 `lock` 内遍历 `clients`：

```java
public void subscribe(Subscriber<? super T> subscriber) {
    if (subscriber == null) throw new NullPointerException();
    ReentrantLock lock = this.lock;
    int max = maxBufferCapacity; // allocate initial array
    Object[] array = new Object[max < INITIAL_CAPACITY ?
                                max : INITIAL_CAPACITY];
    BufferedSubscription<T> subscription =
        new BufferedSubscription<T>(subscriber, executor, onNextHandler,
                                    array, max);
    lock.lock();
    try {
        if (!subscribed) {
            subscribed = true;
            owner = Thread.currentThread();
        }
        for (BufferedSubscription<T> b = clients, pred = null;;) {
            if (b == null) {
                Throwable ex;
                subscription.onSubscribe();
                if ((ex = closedException) != null)
                    subscription.onError(ex);
                else if (closed)
                    subscription.onComplete();
                else if (pred == null)
                    clients = subscription;
                else
                    pred.next = subscription;
                break;
            }
            BufferedSubscription<T> next = b.next;
            if (b.isClosed()) {   // remove
                b.next = null;
                if (pred == null)
                    clients = next;
                else
                    pred.next = next;
            }
            else if (subscriber.equals(b.subscriber)) {
                b.onError(new IllegalStateException("Duplicate subscribe"));
                break;
            }
            else
                pred = b;
            b = next;
        }
    } finally {
        lock.unlock();
    }
}
```

关键行为：

- **`owner` 初始化**：第一次 `subscribe` 时记录当前线程为 `owner`；后续如果一直由同一线程调用发布方法，可以使用无 CAS 的 `setRelease` 优化。注意 `owner` 记录的是首次订阅线程，不是“第一个发布线程”。
- **回调异步化**：`subscription.onSubscribe()` 只是在 `BufferedSubscription.ctl` 上置 `RUN | ACTIVE` 并按需向执行器提交 `ConsumerTask`；真正的 `Subscriber.onSubscribe` 回调发生在消费任务里（`subscribeOnOpen` / `consumeSubscribe`）。不过 `onSubscribe()` 的提交动作本身是在 publisher 的 `lock` 持有期间发生的。
- **已关闭 publisher 的后续订阅**：新订阅仍会先收到 `onSubscribe`，然后若 `closedException != null` 收到 `onError(ex)`，否则若 `closed` 收到 `onComplete()`；它不会挂到 `clients` 链表（因为 `clients` 已在关闭时清空）。
- **重复订阅**：遍历发现 `subscriber.equals(b.subscriber)` 时，源码对**已存在的那个订阅**调用 `b.onError(new IllegalStateException("Duplicate subscribe"))`，然后跳出；新创建的 `BufferedSubscription` 不会被挂载、也不会收到回调。javadoc 的表述“the Subscriber's onError method is invoked on the existing subscription”与这段代码一致。
- **清理已关闭节点**：遍历时若 `b.isClosed()` 为真，就把该节点从链表摘除；重复订阅检查只对未关闭的节点进行。
- **`equals` 而非 `==`**：判断是否重复订阅用的是 `subscriber.equals(b.subscriber)`；如果 Subscriber 重写了 `equals`，可能把不同实例视为重复，这是需要注意的语义点。
- **持有锁期间执行 `subscription.onSubscribe()`**：这可能触发 `executor.execute(ConsumerTask)`；构造器 javadoc 要求 Executor “supporting creation of at least one independent thread”，如果传入直接在当前线程执行任务的 Executor，消费回调可能在持锁期间同步运行（`ReentrantLock` 可重入，不至于自锁，但会改变预期时序）。

关闭方法：

```java
public void close() {
    ReentrantLock lock = this.lock;
    if (!closed) {
        BufferedSubscription<T> b;
        lock.lock();
        try {
            // no need to re-check closed here
            b = clients;
            clients = null;
            owner = null;
            closed = true;
        } finally {
            lock.unlock();
        }
        while (b != null) {
            BufferedSubscription<T> next = b.next;
            b.next = null;
            b.onComplete();
            b = next;
        }
    }
}
public void closeExceptionally(Throwable error) {
    if (error == null)
        throw new NullPointerException();
    ReentrantLock lock = this.lock;
    if (!closed) {
        BufferedSubscription<T> b;
        lock.lock();
        try {
            b = clients;
            if (!closed) {  // don't clobber racing close
                closedException = error;
                clients = null;
                owner = null;
                closed = true;
            }
        } finally {
            lock.unlock();
        }
        while (b != null) {
            BufferedSubscription<T> next = b.next;
            b.next = null;
            b.onError(error);
            b = next;
        }
    }
}
```

语义与竞态：

- `close()` **返回时并不保证所有订阅者都已完成**：它只是在锁内摘掉客户端链表、标记 `closed`，然后在锁外对每个旧订阅调用 `onComplete()`。`onComplete()` 只设置 `COMPLETE | RUN | ACTIVE` 并确保消费任务运行；消费任务要等缓冲中已请求的条目消费完、队列为空时才真正回调 `Subscriber.onComplete()`。如果某个订阅者从来不 `request`，缓冲条目会一直留着，`onComplete()` 也不会送到。
- `closeExceptionally(error)` 把 `closedException` 设为 error，并在锁外对旧订阅调用 `onError(error)`；之后的新订阅同样先 `onSubscribe` 再收到这个 error。
- **close 竞态**：`closeExceptionally` 在锁内重新检查 `closed`，防止和并发的 `close()` 互相覆盖状态；`close()` 没有在锁内重新检查（注释 `no need to re-check closed here` 的依据是：即使两个 close 线程都进入锁，第二个看到 `clients == null`，不会重复遍历；但 `closed` 已被第一个设为 true）。若 `close()` 先赢，`closedException` 保持 `null`；若 `closeExceptionally` 先赢，`closedException` 为 error。
- `isClosed()` 直接返回 `volatile closed`；`getClosedException()` 返回 `closedException`（正常关闭或未关闭时为 `null`）。
- **监控辅助方法**：`hasSubscribers()`、`getNumberOfSubscribers()`、`getSubscribers()`、`isSubscribed(subscriber)` 会在锁内遍历并顺手清理已关闭节点；`getNumberOfSubscribers()` 调 `cleanAndCount()`；`getSubscribers()` 返回当前活跃 `Subscriber` 的 `ArrayList` 快照（仅用于监控，不能拿来调用 `Subscriber` 方法）；`isSubscribed` 在 `closed` 为真时直接返回 `false`。
- `close()` 和 `closeExceptionally()` 的信号发送在锁外逐个进行；发送过程中若某个 `Subscriber.onComplete` / `onError` 抛出异常，捕获后吞掉（`consumeComplete` / `consumeError` 内部 `catch (Throwable ignore)`），不会阻塞其他订阅者收到关闭信号。

### Publishing Path: submit, offer, doOffer

发布接口都汇聚到 `private int doOffer(T item, long nanos, BiPredicate<...> onDrop)`：

```java
public int submit(T item) {
    return doOffer(item, Long.MAX_VALUE, null);
}
public int offer(T item,
                 BiPredicate<Subscriber<? super T>, ? super T> onDrop) {
    return doOffer(item, 0L, onDrop);
}
public int offer(T item, long timeout, TimeUnit unit,
                 BiPredicate<Subscriber<? super T>, ? super T> onDrop) {
    long nanos = unit.toNanos(timeout);
    // distinguishes from untimed (only wrt interrupt policy)
    if (nanos == Long.MAX_VALUE) --nanos;
    return doOffer(item, nanos, onDrop);
}
```

- `submit` 用 `nanos = Long.MAX_VALUE` 作为“无超时 + 不可中断”的哨兵：它会在任意订阅者缓冲已满时**不可中断地阻塞**，直到有空间或订阅关闭/出错；返回的是最大 lag 估计（若有订阅者至少为 1，无订阅者为 0）。
- 两个 `offer` 不会无限等待：无超时版本 `nanos = 0L`；带超时版本用 `unit.toNanos(timeout)`，若恰好等于 `Long.MAX_VALUE` 则减一，目的是与 `submit` 的无超时哨兵区分开。超时转换成 `nanos <= 0` 时也不会阻塞等待，直接尝试一次投递和重试（必要时调用 drop handler）。
- 返回值语义：**非负**表示当前所有订阅者中估计的最大 lag；**负数**表示发生了丢弃，其绝对值是丢弃次数（例如 `-2` 表示两个订阅者各丢弃一次，或同一订阅者有两次丢弃计入；实现按每次失败尝试递减）。一旦已经为负，后续成功投递不会把返回值改回正数。
- 发布方法对 `item == null` 抛 `NullPointerException`；publisher 已关闭且没有订阅者时抛 `IllegalStateException("Closed")`。

`doOffer` 的实现结构：

```java
private int doOffer(T item, long nanos,
                    BiPredicate<Subscriber<? super T>, ? super T> onDrop) {
    if (item == null) throw new NullPointerException();
    int lag = 0;
    boolean complete, unowned;
    ReentrantLock lock = this.lock;
    lock.lock();
    try {
        Thread t = Thread.currentThread(), o;
        BufferedSubscription<T> b = clients;
        if ((unowned = ((o = owner) != t)) && o != null)
            owner = null;                     // disable bias
        if (b == null)
            complete = closed;
        else {
            complete = false;
            boolean cleanMe = false;
            BufferedSubscription<T> retries = null, rtail = null, next;
            do {
                next = b.next;
                int stat = b.offer(item, unowned);
                if (stat == 0) {              // saturated; add to retry list
                    b.nextRetry = null;       // avoid garbage on exceptions
                    if (rtail == null)
                        retries = b;
                    else
                        rtail.nextRetry = b;
                    rtail = b;
                }
                else if (stat < 0)            // closed
                    cleanMe = true;           // remove later
                else if (stat > lag)
                    lag = stat;
            } while ((b = next) != null);
            if (retries != null || cleanMe)
                lag = retryOffer(item, nanos, onDrop, retries, lag, cleanMe);
        }
    } finally {
        lock.unlock();
    }
    if (complete)
        throw new IllegalStateException("Closed");
    else
        return lag;
}
```

这段代码是 `SubmissionPublisher` 的**串行化核心**：

1. **全局锁保护整个发布过程**：`lock.lock()` 包住了客户端遍历、每个订阅者的 `offer`、饱和订阅者的重试、超时等待、drop handler 回调以及清理。`try/finally` 确保异常时释放锁。这与类注释“主要用锁保证多 source 线程下的顺序和 acquire-release 顺序”一致。
2. **单生产者偏向 `owner`**：`unowned = (owner != t)`；若 `owner != null` 且不是当前线程，`owner = null` 彻底关闭偏向优化。若仍是 `owner` 线程，`unowned == false`，可以走 `BufferedSubscription.offer` 里的 `QA.setRelease` 快速写；一旦多源并发，所有发布都退化为 CAS。
3. **第一轮遍历**：对每个订阅者调用 `b.offer(item, unowned)`，返回值 `stat`：
   - `stat > 0`：估计 lag，取最大值更新 `lag`；
   - `stat == 0`：缓冲区已满（饱和），把该订阅者挂到 `retries` 临时链表（通过 `nextRetry` 字段，注意没有影响主链表 `next`）；
   - `stat < 0`：订阅已关闭，标记 `cleanMe` 以后清理。
4. **第二轮重试 `retryOffer`**：只要有饱和或已关闭订阅者就进入：

```java
private int retryOffer(T item, long nanos,
                       BiPredicate<Subscriber<? super T>, ? super T> onDrop,
                       BufferedSubscription<T> retries, int lag,
                       boolean cleanMe) {
    for (BufferedSubscription<T> r = retries; r != null;) {
        BufferedSubscription<T> nextRetry = r.nextRetry;
        r.nextRetry = null;
        if (nanos > 0L)
            r.awaitSpace(nanos);
        int stat = r.retryOffer(item);
        if (stat == 0 && onDrop != null && onDrop.test(r.subscriber, item))
            stat = r.retryOffer(item);
        if (stat == 0)
            lag = (lag >= 0) ? -1 : lag - 1;
        else if (stat < 0)
            cleanMe = true;
        else if (lag >= 0 && stat > lag)
            lag = stat;
        r = nextRetry;
    }
    if (cleanMe)
        cleanAndCount();
    return lag;
}
```

`retryOffer` 的细节决定了超时、阻塞、丢弃和 handler 的语义：

- `if (nanos > 0L) r.awaitSpace(nanos);`：`submit` 的 `Long.MAX_VALUE` 会进入 `awaitSpace` 做不可中断阻塞；带正超时的 `offer` 最多等待到截止时间；`offer(item, onDrop)` 的 `nanos = 0` 以及超时非正的 `offer` 不等待。
- `r.retryOffer(item)`：不再扩容、不使用偏向优化，直接在 ring buffer 的 `tail` 槽位做一次 `QA.compareAndSet(a, (cap-1)&t, null, item)`。如果失败（仍满）则 `stat == 0`。
- 若 `stat == 0` 且 `onDrop != null`，调用 `onDrop.test(r.subscriber, item)`；返回 `true` 时再尝试一次 `retryOffer(item)`。**drop handler 在 publisher 的 `lock` 持有期间执行**，所以 javadoc 明确说：handler 执行期间其他线程对本类方法的调用会被阻塞；handler 里不应做慢操作或再调用 publisher 的阻塞发布方法（虽然 `ReentrantLock` 可重入，但重入会破坏外层遍历/重试状态的假设）。
- 若 handler 为空或返回 `false`，或第二次重试仍失败，则记一次丢弃：`lag = (lag >= 0) ? -1 : lag - 1`；负数持续累加，最终作为 `offer` 的负数返回值。
- 若 `stat < 0` 说明订阅已关闭，后续由 `cleanAndCount()` 从主链表摘除；注意 `cleanAndCount` 的返回值在这里被丢弃，只做清理。
- **异常传播**：如果 `onDrop.test` 抛异常，或在 `tryStart` 中 `executor.execute` 抛 `RuntimeException`/`Error`，异常会从 `doOffer` 抛出（`finally` 释放锁）；此时可能只有部分订阅者收到了该 item。类注释建议这种场景下调用 `closeExceptionally`，把 publisher 整体置为异常关闭，避免后续继续处于不一致状态。
- **返回值不是精确同步信号**：返回值里的 lag 只是估计值，监控用途；类注释明确说估计值可能陈旧或不准确，不可用于同步控制。

<div style="text-align: center;">

![SubmissionPublisher 对象结构与发布/订阅路径](./img/flow-submission-structure-sketch.svg)

<p style="text-align: center;">图 2. SubmissionPublisher 的结构：Publisher 持有单链表 clients、全局 ReentrantLock、closed/closedException 与 owner 偏向标记；每个 BufferedSubscription 独立持有环形数组、ctl 状态位、demand 与订阅者；发布时在锁内先 offer 全部订阅者，饱和者进入 retries 链表，再按 nanos 等待/重试/调用 onDrop，成功后计算最大 lag、丢弃时返回负数</p>

</div>

## BufferedSubscription: Ring Buffer and Control State

### Fields, ctl Bits, and VarHandles

`BufferedSubscription<T>` 是 `SubmissionPublisher` 的每个订阅者状态机，同时实现 `Flow.Subscription` 和 `ForkJoinPool.ManagedBlocker`：

```java
@jdk.internal.vm.annotation.Contended
static final class BufferedSubscription<T>
    implements Subscription, ForkJoinPool.ManagedBlocker {
    long timeout;                      // Long.MAX_VALUE if untimed wait
    int head;                          // next position to take
    int tail;                          // next position to put
    final int maxCapacity;             // max buffer size
    volatile int ctl;                  // atomic run state flags
    Object[] array;                    // buffer
    final Subscriber<? super T> subscriber;
    final BiConsumer<? super Subscriber<? super T>, ? super Throwable> onNextHandler;
    Executor executor;                 // null on error
    volatile Thread waiter;            // blocked producer thread
    Throwable pendingError;            // holds until onError issued
    BufferedSubscription<T> next;      // used only by publisher
    BufferedSubscription<T> nextRetry; // used only by publisher
    @jdk.internal.vm.annotation.Contended("c") // segregate
    volatile long demand;              // # unfilled requests
    @jdk.internal.vm.annotation.Contended("c")
    volatile int waiting;              // nonzero if producer blocked
    ...
}
```

字段布局和注释有几层设计意图：

- **每个订阅者独立 ring buffer**：`array` 初始长度为 `min(maxCapacity, 32)`，按需翻倍到 `maxCapacity`；每个订阅者的容量独立受限，避免慢订阅者把快订阅者的进度拖成全局瓶颈（代价是各订阅者各自占用缓冲内存）。
- **`head` / `tail` 单写者**：`head` 只由消费端写，`tail` 只由生产端写；数组元素通过 `QA` VarHandle 的 CAS/getAndSet 同步。因为 `SubmissionPublisher` 的 `lock` 保证同一时刻只有一个生产者向某个 `b` 写入，消费者最多只有一个活跃任务，所以这是“单生产者单消费者（SPSC）+ 动态扩容”的专用环形缓冲区。
- **`@Contended`**：类本身标注 `@Contended`，减少多个 `BufferedSubscription` 实例之间的伪共享；`demand` 与 `waiting` 又用 `@Contended("c")` 与其余字段隔离，因为生产者和消费者会频繁访问这两者，而 `ctl`、数组元素、`tail`/`head` 的访问模式不同。
- **`executor` 置 `null` 表示错误已发生**：`closeOnError` 把 `executor = null`，随后 `tryStart` 不再提交新任务；`subscriber` 字段 final 但源码中仍做 `s != null` 检查，属于防御/代码复用风格。
- **`pendingError`**：`onError(ex)` 可能先于消费任务观察到 `ERROR` 位；先把异常存在 `pendingError`，消费任务进入 `closeOnError` 时再取出发给 `Subscriber.onError`。
- **`waiter` / `waiting`**：因为 publisher 锁保证同一时刻最多一个生产者阻塞在某个订阅者上，不需要单独的 wait node；直接把 ManagedBlocker 字段放在 `BufferedSubscription` 本身。

`ctl` 位定义：

```java
static final int CLOSED   = 0x01;  // if set, other bits ignored
static final int ACTIVE   = 0x02;  // keep-alive for consumer task
static final int REQS     = 0x04;  // (possibly) nonzero demand
static final int ERROR    = 0x08;  // issues onError when noticed
static final int COMPLETE = 0x10;  // issues onComplete when done
static final int RUN      = 0x20;  // task is or will be running
static final int OPEN     = 0x40;  // true after subscribe
static final long INTERRUPTED = -1L; // timeout vs interrupt sentinel
```

| 位 | 值 | 含义 |
| :-- | --: | :-- |
| `CLOSED` | `0x01` | 已关闭/已终止；置位后其他位视为忽略 |
| `ACTIVE` | `0x02` | 消费任务的 keep-alive：生产者可刷新，避免每条消息都创建新任务 |
| `REQS` | `0x04` | 当前（可能）存在非零 demand |
| `ERROR` | `0x08` | 需要向订阅者发出 `onError`（或被 cancel 抑制） |
| `COMPLETE` | `0x10` | 需要发出 `onComplete` |
| `RUN` | `0x20` | 消费任务正在运行或已排队等待运行 |
| `OPEN` | `0x40` | `onSubscribe` 已经触发/正在触发，保证只回调一次 |
| `INTERRUPTED` | `-1L`（`timeout` 哨兵） | 阻塞期间被中断，和普通超时区分 |

三个 VarHandle 负责并发访问：

```java
static final VarHandle CTL;
static final VarHandle DEMAND;
static final VarHandle QA;
static {
    MethodHandles.Lookup l = MethodHandles.lookup();
    CTL = MhUtil.findVarHandle(l, "ctl", int.class);
    DEMAND = MhUtil.findVarHandle(l, "demand", long.class);
    QA = MethodHandles.arrayElementVarHandle(Object[].class);
    // Reduce the risk of rare disastrous classloading in first call to
    // LockSupport.park: https://bugs.openjdk.org/browse/JDK-8074773
    ...
}
```

`CTL` 用于状态位原子修改（`getAndBitwiseOr`、`weakCompareAndSet`、`compareAndSet`）；`DEMAND` 用于 `demand` 的饱和 CAS 与 `getAndAdd`；`QA` 是 `Object[]` 元素句柄，用于环形槽位的 `setRelease`、`compareAndSet`、`getAndSet`、`getAcquire`。静态块还顺手触发了 `LockSupport` 的类加载，注释给出的原因是降低首次 `LockSupport.park` 时罕见类加载灾难的风险（JDK-8074773）。

### Offer and Grow

生产者写入 ring buffer 的入口是 `offer(T item, boolean unowned)`：

```java
final int offer(T item, boolean unowned) {
    Object[] a;
    int stat = 0, cap = ((a = array) == null) ? 0 : a.length;
    int t = tail, i = t & (cap - 1), n = t + 1 - head;
    if (cap > 0) {
        boolean added;
        if (n >= cap && cap < maxCapacity) // resize
            added = growAndOffer(item, a, t);
        else if (n >= cap || unowned)      // need volatile CAS
            added = QA.compareAndSet(a, i, null, item);
        else {                             // can use release mode
            QA.setRelease(a, i, item);
            added = true;
        }
        if (added) {
            tail = t + 1;
            stat = n;
        }
    }
    return startOnOffer(stat);
}
```

逐步看：

- `a.length` 总是 2 的幂（初始 `min(max,32)`，`max` 也经过 `roundCapacity`），所以 `i = t & (cap - 1)` 取模。
- `n = tail + 1 - head` 是“放入当前 item 之后”的估计元素个数。若 `n >= cap && cap < maxCapacity`，说明放不下了且还可扩容，调用 `growAndOffer(item, a, t)`。
- 若 `n >= cap`（已经达到 `maxCapacity`）或者 `unowned == true`（当前线程不是被信任的单源 owner），必须用 `QA.compareAndSet(a, i, null, item)`：槽位必须还是 `null` 才算成功；满时 CAS 失败，`added=false`，`stat=0` 表示饱和。
- 只有在仍有余量、且 `unowned == false` 时才允许 `QA.setRelease(a, i, item)` 并直接认为成功——这就是 owner 偏向优化省掉的 CAS；`setRelease` 仍提供释放语义，使消费者通过 `getAndSet` 能安全看到 item。
- 成功后 `tail = t + 1`（tail 只由生产者修改），`stat = n` 作为估计 lag；失败则 `stat` 保持 0。
- 最后调用 `startOnOffer(stat)`：如果当前没有活跃任务且存在需求（`REQS` 已置位而 `ACTIVE` 未置位），尝试启动消费任务；若订阅已置 `CLOSED`，把 `stat` 改成 `-1` 通知 publisher 该订阅已关闭。

扩容逻辑：

```java
final boolean growAndOffer(T item, Object[] a, int t) {
    int cap = 0, newCap = 0;
    Object[] newArray = null;
    if (a != null && (cap = a.length) > 0 && (newCap = cap << 1) > 0) {
        try {
            newArray = new Object[newCap];
        } catch (OutOfMemoryError ex) {
        }
    }
    if (newArray == null)
        return false;
    else {                                // take and move items
        int newMask = newCap - 1;
        newArray[t-- & newMask] = item;
        for (int mask = cap - 1, k = mask; k >= 0; --k) {
            Object x = QA.getAndSet(a, t & mask, null);
            if (x == null)
                break;                    // already consumed
            else
                newArray[t-- & newMask] = x;
        }
        array = newArray;
        VarHandle.releaseFence();         // release array and slots
        return true;
    }
}
```

- 新容量翻倍；若 `new Object[newCap]` 抛出 `OutOfMemoryError`，捕获后返回 `false`，等价于本次投递失败（publisher 会走重试/丢弃逻辑）。
- 复制时从旧 `tail` 往前遍历旧数组：`newArray[t-- & newMask] = item` 放入新 item；随后 `k` 从 `cap - 1` 到 0，用 `QA.getAndSet` 把旧槽位逐个取出置 `null`，`x == null` 就停止（说明该位置已被消费者取走或从未使用）；否则写到新数组对应位置。
- 扩容过程会**取走旧槽位并清空**，所以消费者不会在扩容后从旧数组再次读到同一 item；`array = newArray; VarHandle.releaseFence();` 之后新数组对新消费者可见。
- `maxCapacity` 是构造时 `roundCapacity` 的结果，因此 `newCap` 不会超过上限；容量上限 `1 << 30` 是在防止溢出/内存爆炸。

重试版本则简单得多，不做扩容和偏向优化：

```java
final int retryOffer(T item) {
    Object[] a;
    int stat = 0, t = tail, h = head, cap;
    if ((a = array) != null && (cap = a.length) > 0 &&
        QA.compareAndSet(a, (cap - 1) & t, null, item))
        stat = (tail = t + 1) - h;
    return startOnOffer(stat);
}
```

成功后 `stat = (tail + 1) - head`（放入后的 lag）；失败保持 0，随后 `retryOffer` 外层会调用 drop handler 或计丢弃。

`startOnOffer` 与 `tryStart`：

```java
final int startOnOffer(int stat) {
    int c; // start or keep alive if requests exist and not active
    if (((c = ctl) & (REQS | ACTIVE)) == REQS &&
        ((c = getAndBitwiseOrCtl(RUN | ACTIVE)) & (RUN | CLOSED)) == 0)
        tryStart();
    else if ((c & CLOSED) != 0)
        stat = -1;
    return stat;
}
final void tryStart() {
    try {
        Executor e;
        ConsumerTask<T> task = new ConsumerTask<T>(this);
        if ((e = executor) != null)   // skip if disabled on error
            e.execute(task);
    } catch (RuntimeException | Error ex) {
        getAndBitwiseOrCtl(ERROR | CLOSED);
        throw ex;
    }
}
```

- 只有当 `REQS` 已置位且 `ACTIVE` 未置位时才会尝试启动/保活：原子地 `getAndBitwiseOr(RUN | ACTIVE)`；如果返回的旧 `ctl` 里 `RUN` 和 `CLOSED` 都没置位，说明当前没有任务在跑，提交新的 `ConsumerTask`。
- 如果已经没有需求（`REQS` 未置位），offer 只把 item 放进缓冲区，不会启动空转的消费任务；等 Subscriber 调 `request` 时再由 `startOnSignal` 启动。
- 如果已经 `CLOSED`，`stat` 被改成 `-1`，让 publisher 在遍历时把该订阅者列为清理对象。
- `tryStart` 中如果 `executor.execute` 抛出 `RuntimeException` 或 `Error`，先把 `ctl` 置 `ERROR | CLOSED`，再重新抛出；这样订阅不会停留在“看似正常但永远没人消费”的状态，异常交给调用发布方法的线程处理（javadoc 要求调用方据此考虑 `closeExceptionally`）。

### Subscription Control: request, cancel, onError, onComplete

`Flow.Subscription` 的两个方法以及内部信号方法都是通过 `ctl` 位来驱动消费任务：

```java
public final void cancel() {
    onError(null);
}
public final void onError(Throwable ex) {
    int c; Object[] a;      // to null out buffer on async error
    if (ex != null)
        pendingError = ex;  // races are OK
    if (((c = getAndBitwiseOrCtl(ERROR | RUN | ACTIVE)) & CLOSED) == 0) {
        if ((c & RUN) == 0)
            tryStart();
        else if ((a = array) != null)
            Arrays.fill(a, null);
    }
}
final void onSubscribe() {
    startOnSignal(RUN | ACTIVE);
}
final void onComplete() {
    startOnSignal(RUN | ACTIVE | COMPLETE);
}
```

要点：

- **`cancel()` 被实现为 `onError(null)`**：设置 `ERROR | RUN | ACTIVE`，若消费任务不在跑则启动它；如果已经在跑，`onError` 立即把 `array` 填 `null`（尽快释放被缓冲元素占用的内存/引用，缩短终止延迟）。消费任务看到 `ERROR` 后会走 `closeOnError(s, null)`：此时 `pendingError` 为 `null`，`consumeError` 只在 `ex != null` 时调用 `s.onError(ex)`，所以 **cancel 不向订阅者发送 `onError`**。
- **`onComplete()`** 只置 `COMPLETE`；是否立即结束取决于缓冲区是否已排空以及是否还有满足终态的条件（见 `consume`）。
- **`onError(ex)`** 先保存 `pendingError`（允许与消费端竞态），再置 `ERROR | RUN | ACTIVE`；如果消费任务已经在运行，直接清空数组加速终止（不再把剩余 item 交给 `Subscriber.onNext`）；如果任务没在跑，启动任务由它来发出 `onError(ex)`。如果已经 `CLOSED`，本次信号被忽略（但源码在检查 closed 之前已经写入 `pendingError`，属于无害的竞态写法）。
- **`request(n <= 0)`** 不直接抛异常，而是调用 `onError(new IllegalArgumentException("non-positive subscription request"))`，最终由消费任务异步回调 `Subscriber.onError` 并关闭订阅；这符合 Flow 对 `request` 的 void 签名和 Reactive Streams 的错误信号规则。
- `onSubscribe()` 和 `onComplete()` 使用 `startOnSignal(RUN | ACTIVE ...)`，与 `startOnOffer` 不同：它们不检查 `REQS`，因为 `onSubscribe` 必须无条件送达，`onComplete` 即使没有 demand 也要（在条件满足时）运行消费任务检查状态。

### Consumer Task and consume Loop

异步消费任务的载体是 `ConsumerTask`：

```java
@SuppressWarnings("serial")
static final class ConsumerTask<T> extends ForkJoinTask<Void>
    implements Runnable, CompletableFuture.AsynchronousCompletionTask {
    final BufferedSubscription<T> consumer;
    ConsumerTask(BufferedSubscription<T> consumer) {
        this.consumer = consumer;
    }
    public final Void getRawResult() { return null; }
    public final void setRawResult(Void v) {}
    public final boolean exec() { consumer.consume(); return false; }
    public final void run() { consumer.consume(); }
}
```

类注释说明这个同时声明 `Runnable` 和 `ForkJoinTask` 的技巧：当执行器是 `ForkJoinPool` 时，`ForkJoinPool.execute(Runnable)` 会检查 `task instanceof ForkJoinTask`，直接把它作为 ForkJoinTask 提交，避免再包一层 `RunnableExecuteAction` 的开销；对其他 Executor 它就是一个普通 `Runnable`。同时实现 `CompletableFuture.AsynchronousCompletionTask` 只是标记这类异步完成任务，不影响普通 Executor。`exec()` 和 `run()` 都只调用 `consumer.consume()`，状态机完全由 `BufferedSubscription.ctl` 管理；`exec()` 返回 `false`，不使用 ForkJoinTask 的完成值语义。

消费核心 `consume()`：

```java
final void consume() {
    Subscriber<? super T> s;
    if ((s = subscriber) != null) {          // hoist checks
        subscribeOnOpen(s);
        long d = demand;
        for (int h = head, t = tail;;) {
            int c, taken; boolean empty;
            if (((c = ctl) & ERROR) != 0) {
                closeOnError(s, null);
                break;
            }
            else if ((taken = takeItems(s, d, h)) > 0) {
                head = h += taken;
                d = subtractDemand(taken);
            }
            else if ((d = demand) == 0L && (c & REQS) != 0)
                weakCasCtl(c, c & ~REQS);    // exhausted demand
            else if (d != 0L && (c & REQS) == 0)
                weakCasCtl(c, c | REQS);     // new demand
            else if (t == (t = tail)) {      // stability check
                if ((empty = (t == h)) && (c & COMPLETE) != 0) {
                    closeOnComplete(s);      // end of stream
                    break;
                }
                else if (empty || d == 0L) {
                    int bit = ((c & ACTIVE) != 0) ? ACTIVE : RUN;
                    if (weakCasCtl(c, c & ~bit) && bit == RUN)
                        break;               // un-keep-alive or exit
                }
            }
        }
    }
}
```

逐块解释这个循环：

1. **`subscribeOnOpen(s)`**：通过 `OPEN` 位的原子检查保证 `Subscriber.onSubscribe(this)` 只调用一次。若 `onSubscribe` 抛异常，`consumeSubscribe` 捕获后调用 `closeOnError(s, ex)`，即关闭订阅并尝试发 `onError(ex)`；回到循环后会立刻看到 `ERROR` 位并退出。
2. **错误优先**：每轮先看 `ERROR` 位；有错立即 `closeOnError(s, null)` 并退出，即使缓冲里还有数据也不再投递（`Arrays.fill(array, null)` 在 `onError` 里已经清过数组；`closeOnError` 再清引用/signal waiter）。
3. **批量消费 `takeItems`**：

```java
final int takeItems(Subscriber<? super T> s, long d, int h) {
    Object[] a;
    int k = 0, cap;
    if ((a = array) != null && (cap = a.length) > 0) {
        int m = cap - 1, b = (m >>> 3) + 1; // min(1, cap/8)
        int n = (d < (long)b) ? (int)d : b;
        for (; k < n; ++h, ++k) {
            Object x = QA.getAndSet(a, h & m, null);
            if (waiting != 0)
                signalWaiter();
            if (x == null)
                break;
            else if (!consumeNext(s, x))
                break;
        }
    }
    return k;
}
```

- `cap` 是 2 的幂；`b = (m >>> 3) + 1` 实际是 `max(1, cap / 8)`（源码行末注释 `min(1, cap/8)` 与代码相反，读代码即可）。
- 一次 `takeItems` 最多取 `min(demand, b)` 个：`d` 是当前需求，`b` 是每批上限。当 `cap = 32` 时 `b = 4`，即每次循环最多连续回调 4 个 `onNext` 才回到外层更新 `head` 和 `demand`。这解释了类注释里的“消费者只周期性更新其他字段”，代价是 `estimateLag` / `estimateMinimumDemand` 可能偏陈旧，陈旧幅度受批大小限制（满容量时最多约 1/8 = 12.5%）。
- 每个槽位用 `QA.getAndSet(a, h & m, null)` 取出并清空；取到 `null` 说明生产者尚未填入该位置，立即停止本批。`if (waiting != 0) signalWaiter();` 一旦发现被阻塞的生产者就调用 `signalWaiter()`，让生产者尽快看到空槽位并继续发布。
- `consumeNext(s, x)` 负责 `s.onNext(y)`；如果抛异常，调用 `handleOnNext(s, ex)` 并返回 `false` 终止本批：

```java
final boolean consumeNext(Subscriber<? super T> s, Object x) {
    try {
        @SuppressWarnings("unchecked") T y = (T) x;
        if (s != null)
            s.onNext(y);
        return true;
    } catch (Throwable ex) {
        handleOnNext(s, ex);
        return false;
    }
}
final void handleOnNext(Subscriber<? super T> s, Throwable ex) {
    BiConsumer<? super Subscriber<? super T>, ? super Throwable> h;
    try {
        if ((h = onNextHandler) != null)
            h.accept(s, ex);
    } catch (Throwable ignore) {
    }
    closeOnError(s, ex);
}
```

`onNext` 抛异常时的完整链条：捕获 `Throwable` → 若构造器传了 `onNextHandler`，先调用 `handler.accept(s, ex)`（handler 自己抛的异常被吞掉）→ 再 `closeOnError(s, ex)` 置 `ERROR | CLOSED`、清空执行器引用、`signalWaiter()`、调用 `s.onError(ex)`（若 `s.onError` 再抛异常也被吞掉）。注意 `onNextHandler` 只服务 `onNext` 异常；`onSubscribe`、`onError`、`onComplete` 抛出的异常不会进入这个 handler。
4. **需求与 `REQS` 位同步**：`takeItems` 取走 `taken` 个后，外层 `d = subtractDemand(taken)`（`DEMAND.getAndAdd(this, -taken)`）更新本地需求；`d == 0` 且有 `REQS` 位时用弱 CAS 清 `REQS`；`d != 0` 但 `REQS` 未置位时用弱 CAS 置 `REQS`。这样生产者在 `startOnOffer` 时能快速判断是否需要启动/保活消费任务。
5. **稳定性检查与退出**：当没有错误、没有可消费条目、需求状态也一致后，`else if (t == (t = tail))` 把本地 `t` 与当前 `tail` 比较；若 `tail` 变了（生产者在刚才窗口里放入了新 item），`t == tail` 为假，循环重新扫描，避免“刚好在检查空之后生产者写入、任务却退出”的丢唤醒。若 `tail` 稳定：
   - `empty = (t == h)` 且 `COMPLETE` 已置位：调用 `closeOnComplete(s)` 发送 `onComplete` 并退出；注意这要求队列为空（所有缓冲条目已被取走/消费），所以即使 publisher 已 `close()`，只要还有未消费条目且 subscriber 不请求，`onComplete` 会继续等待，直到条目被消费完（或订阅被取消/出错）。
   - 若队列为空或 `d == 0`：确定要清理的位：有 `ACTIVE` 就先清 `ACTIVE`（keep-alive 续命结束，循环再转一圈看是否有新工作/新需求）；否则清 `RUN`；弱 CAS 成功且清的是 `RUN` 时退出任务。`ACTIVE` 的作用正是避免每个 item 都创建/调度一个 `ConsumerTask`：生产者可在 `startOnOffer` 中刷新 `ACTIVE`，让现有任务多转一圈；一旦无工作，任务先清 `ACTIVE`，再在下一轮确认无新工作后清 `RUN` 退出。若任务退出后又有新 item/request，`startOnSignal` / `startOnOffer` 看到 `RUN` 已清就会提交新的 `ConsumerTask`。
6. **终止回调**：

```java
final void closeOnComplete(Subscriber<? super T> s) {
    if ((getAndBitwiseOrCtl(CLOSED) & CLOSED) == 0)
        consumeComplete(s);
}
final void consumeComplete(Subscriber<? super T> s) {
    try {
        if (s != null)
            s.onComplete();
    } catch (Throwable ignore) {
    }
}
final void closeOnError(Subscriber<? super T> s, Throwable ex) {
    if ((getAndBitwiseOrCtl(ERROR | CLOSED) & CLOSED) == 0) {
        if (ex == null)
            ex = pendingError;
        pendingError = null;  // detach
        executor = null;      // suppress racing start calls
        signalWaiter();
        consumeError(s, ex);
    }
}
final void consumeError(Subscriber<? super T> s, Throwable ex) {
    try {
        if (ex != null && s != null)
            s.onError(ex);
    } catch (Throwable ignore) {
    }
}
```

`closeOnComplete` / `closeOnError` 都通过 `getAndBitwiseOrCtl` 检查 `CLOSED` 位，保证终止回调最多执行一次；`closeOnError` 会 `signalWaiter()` 唤醒可能在等缓冲空间的生产者，并清掉 `executor` 防止竞态的 `tryStart` 再提交任务；`onError` / `onComplete` 回调抛出的异常被吞掉（`catch (Throwable ignore)`），不会继续传播给执行器线程或发布线程。

<div style="text-align: center;">

![BufferedSubscription 的 ctl 状态位、环形缓冲区与消费循环](./img/flow-buffered-state-sketch.svg)

<p style="text-align: center;">图 3. BufferedSubscription 状态机：ctl 位（RUN/ACTIVE/REQS/COMPLETE/ERROR/CLOSED/OPEN）驱动 ConsumerTask；takeItems 每批最多 max(1, cap/8) 个并周期更新 head/demand；ACTIVE 为 keep-alive、无工作时先清 ACTIVE 再清 RUN 退出；COMPLETE 需队列清空后才回调 onComplete；ERROR/cancel 立即关闭并 signalWaiter；阻塞生产者通过 waiter/waiting 与 ManagedBlocker 等待空槽位</p>

</div>

## Backpressure, Blocking, and Estimates

### Producer Blocking: ManagedBlocker and Interrupt Policy

当发布线程发现某个订阅者缓冲区已满，且 `nanos > 0`（`submit` 或正超时 `offer`）时，`retryOffer` 调用 `r.awaitSpace(nanos)`：

```java
public final boolean isReleasable() {
    Object[] a; int cap;
    return ((ctl & CLOSED) != 0 ||
            ((a = array) != null && (cap = a.length) > 0 &&
             QA.getAcquire(a, (cap - 1) & tail) == null));
}
final void awaitSpace(long nanos) {
    if (!isReleasable()) {
        ForkJoinPool.helpAsyncBlocker(executor, this);
        if (!isReleasable()) {
            timeout = nanos;
            try {
                ForkJoinPool.managedBlock(this);
            } catch (InterruptedException ie) {
                timeout = INTERRUPTED;
            }
            if (timeout == INTERRUPTED)
                Thread.currentThread().interrupt();
        }
    }
}
public final boolean block() {
    long nanos = timeout;
    boolean timed = (nanos < Long.MAX_VALUE);
    long deadline = timed ? System.nanoTime() + nanos : 0L;
    while (!isReleasable()) {
        if (Thread.interrupted()) {
            timeout = INTERRUPTED;
            if (timed)
                break;
        }
        else if (timed && (nanos = deadline - System.nanoTime()) <= 0L)
            break;
        else if (waiter == null)
            waiter = Thread.currentThread();
        else if (waiting == 0)
            waiting = 1;
        else if (timed)
            LockSupport.parkNanos(this, nanos);
        else
            LockSupport.park(this);
    }
    waiter = null;
    waiting = 0;
    return true;
}
```

这套阻塞协议的读法：

1. **`isReleasable()`**：两个条件之一即认为可返回——订阅已 `CLOSED`，或者 `tail` 对应槽位 `array[(cap-1)&tail]` 通过 `QA.getAcquire` 读到 `null`（说明消费者已经取走旧元素，有空位可写）。它同时是 `ForkJoinPool.ManagedBlocker` 的合同方法。
2. **先帮助再阻塞**：`ForkJoinPool.helpAsyncBlocker(executor, this)` 如果当前线程或其执行器是 ForkJoinPool，会尝试帮助执行异步阻塞任务（例如该订阅者的 ConsumerTask），这样可能在真正 `park` 前就把缓冲区消费出空位，避免池内线程互相等待造成饥饿。
3. **`ManagedBlocker` 的妙用**：`BufferedSubscription` 自己实现 `ManagedBlocker`，`block()` 里用 `waiter`/`waiting` 两字段与消费者握手，而不是新建 wait node；`waiting` 置 1 后消费者在 `takeItems` 里看到 `waiting != 0` 就 `signalWaiter()`（清零 `waiting`、`unpark(waiter)`）。这样即使生产者在 `park` 前一刻消费者刚好清空槽位，也有 `while (!isReleasable())` 循环和 `waiting` 双检查兜底。
4. **`submit` 不可中断**：`submit` 传入 `timeout = Long.MAX_VALUE`，`timed = (nanos < Long.MAX_VALUE)` 为 `false`。在 `block()` 中若 `Thread.interrupted()` 为 true，会设置 `timeout = INTERRUPTED`，但 `if (timed) break` 不成立，循环继续（中断状态已被清除），直到 `isReleasable()` 为真（有空间或订阅关闭）才返回；随后 `awaitSpace` 看到 `timeout == INTERRUPTED` 再 `Thread.currentThread().interrupt()` 恢复中断位。所以 `submit` 不会抛 `InterruptedException`，而是**在返回时把中断状态还给你**。这与 javadoc “blocking uninterruptibly while resources ... unavailable” 一致（注意它只保证缓冲资源可用或订阅关闭，不保证被投递的 item 一定被消费，也不保证订阅最终成功）。

5. **带超时 `offer` 可被超时/中断唤醒**：`timed == true`；中断或 `deadline - now <= 0` 时 `break`，`awaitSpace` 恢复中断位。`retryOffer` 随后仍会再调用一次 `r.retryOffer(item)`（可能刚好有空位而成功），若仍失败且 `onDrop != null`，调用 handler——handler 可以通过 `Thread.currentThread().isInterrupted()` 区分“被中断”与“超时”（javadoc 明确提示这一点），若 handler 返回 `true` 还会再试一次。`offer` 方法签名不抛 `InterruptedException`，被中断时表现为“可能丢弃并在返回后保留中断位”。
6. **`nanos == Long.MAX_VALUE` 的区分**：无参 `SubmissionPublisher()` 的 `submit` 使用该哨兵；带超时 `offer` 如果换算结果恰好是 `Long.MAX_VALUE`，源码会 `--nanos`，否则会被 `timed = nanos < Long.MAX_VALUE` 误判为不可中断的 `submit` 语义。这是一个边界修正，不是“超时永远到不了 Long.MAX_VALUE”。
7. **`block()` 的 `Thread.interrupted()` 会清中断位**：无论 timed 与否，每轮循环开头调用 `Thread.interrupted()` 都会清除当前线程的中断标志；恢复动作只在 `awaitSpace` 末尾统一做一次 `Thread.currentThread().interrupt()`。因此不要在 `block()` 调用期间期待中断状态一直保持。
8. **publisher 锁与阻塞的关系**：`awaitSpace` 在 `doOffer` 的 `lock.lock()` 保护区内被调用；也就是说某个订阅者缓冲满导致发布线程阻塞时，其他线程调用 `submit` / `offer` / `subscribe` / `close` / `getSubscribers` 等需要 `lock` 的方法都会被阻塞。消费者任务不获取 publisher 锁，所以通常能继续消费释放空间；但如果执行器线程被耗尽或 `onNext` 自身阻塞/再次调用 `submit`，就可能出现生产者持锁等待、消费无法推进的活性问题，需要避免在回调里同步阻塞调用同一个 publisher。

### Estimates and Monitoring

`estimateMinimumDemand()` 与 `estimateMaximumLag()` 都用 publisher 的 `lock` 遍历 `clients`，并顺手摘除已关闭的订阅：

- `estimateMaximumLag()`：对每个活跃订阅者取 `b.estimateLag()`（`ctl & CLOSED` 则返回 -1；否则 `tail - head`，负值归零），返回最大值；
- `estimateMinimumDemand()`：对每个订阅者取 `d = b.demand - n`（`demand` 是未满足请求数，`n` 是估计的已缓冲未消费数，两者相减近似“已请求但尚未生产”的最小未满足需求），取所有订阅者的最小值，无订阅者返回 0；
- 由于消费者按批更新 `head` 和 `demand`，这两个估计值可能滞后，滞后量最多约为 buffer 容量的 1/8；类注释和 javadoc 都强调它们**只用于监控/启发式调节，不可用于同步控制**。`submit` / `offer` 返回值里的 lag 同样来自 `tail - head` 估计，也不是精确共识。
- `getSubscribers()` 返回当前活跃订阅者的快照；`getNumberOfSubscribers()` 会清理已关闭节点；`hasSubscribers()` 在清理到第一个非关闭节点时提前返回 true；`isSubscribed` 使用 `equals` 判断，且在 `closed` 时直接返回 false。

### consume(Consumer) Shortcut

`consume(Consumer<? super T> consumer)` 把“订阅、无限请求、逐项消费、完成后结束”的常见模式封装成一个 `CompletableFuture<Void>`：

```java
public CompletableFuture<Void> consume(Consumer<? super T> consumer) {
    if (consumer == null)
        throw new NullPointerException();
    CompletableFuture<Void> status = new CompletableFuture<>();
    subscribe(new ConsumerSubscriber<T>(status, consumer));
    return status;
}
static final class ConsumerSubscriber<T> implements Subscriber<T> {
    final CompletableFuture<Void> status;
    final Consumer<? super T> consumer;
    Subscription subscription;
    public final void onSubscribe(Subscription subscription) {
        this.subscription = subscription;
        status.whenComplete((v, e) -> subscription.cancel());
        if (!status.isDone())
            subscription.request(Long.MAX_VALUE);
    }
    public final void onError(Throwable ex) {
        status.completeExceptionally(ex);
    }
    public final void onComplete() {
        status.complete(null);
    }
    public final void onNext(T item) {
        try {
            consumer.accept(item);
        } catch (Throwable ex) {
            subscription.cancel();
            status.completeExceptionally(ex);
        }
    }
}
```

- `onSubscribe` 立即注册 `whenComplete` 取消回调（无论正常完成、异常还是外部 `cancel(true)` 都调用 `subscription.cancel()`），然后如果状态未完成就 `request(Long.MAX_VALUE)` 拉满。
- 消费者 `consumer.accept` 抛出 `Throwable` 时：先 `subscription.cancel()` 停止上游，再 `status.completeExceptionally(ex)`；返回的 `CompletableFuture` 异常完成。
- 上游 `onError` 使 CF 异常完成；`onComplete` 使 CF 正常完成 `null`。
- 调用方若取消返回的 CF，会通过 `whenComplete` 取消底层订阅，不再处理后续 item。注意 `ConsumerSubscriber.onNext` 中若 `consumer.accept` 抛异常，`cancel()` 是同步调用内部 `onError(null)`，随后 CF 异常完成；由于 `onNext` 由消费任务调用，抛异常前 `cancel` 已经把 `array` 清空并置 `ERROR`，当前 `consumeNext` 再 return false，消费循环退出。

### Processor and Transform Example

JDK 源码里的 `TransformProcessor` 展示了 `Flow.Processor` 的最小实现：继承 `SubmissionPublisher<T>` 获得发布能力，同时实现 `Flow.Processor<S,T>` 作为上游订阅者：

```java
class TransformProcessor<S,T> extends SubmissionPublisher<T>
    implements Flow.Processor<S,T> {
    final Function<? super S, ? extends T> function;
    Flow.Subscription subscription;
    TransformProcessor(Executor executor, int maxBufferCapacity,
                       Function<? super S, ? extends T> function) {
        super(executor, maxBufferCapacity);
        this.function = function;
    }
    public void onSubscribe(Flow.Subscription subscription) {
        (this.subscription = subscription).request(1);
    }
    public void onNext(S item) {
        subscription.request(1);
        submit(function.apply(item));
    }
    public void onError(Throwable ex) { closeExceptionally(ex); }
    public void onComplete() { close(); }
}
```

这里为了简单每次只向上游 `request(1)`；生产级实现通常会按自身缓冲区可用量、`estimateMaximumLag` 或批量大小来请求，避免上游与下游速度不匹配。映射函数抛异常时应转换为 `closeExceptionally` 或下游错误信号，否则会破坏处理器两端的状态一致性。

## Reactor, RxJava, and the Broader Ecosystem

分工可以概括为：

- **JDK `Flow`**：只定义标准接口和最小实现 `SubmissionPublisher`，随 JDK 发布、零外部依赖，适合库边界或简单内部事件分发；
- **`SubmissionPublisher`**：一个带每订阅者缓冲、背压等待/丢弃、异步消费任务和基本监控的实现，不是完整的响应式算子库（没有 `map` / `flatMap` / `window` / scheduler 等）；
- **Reactor / RxJava**：完整算子生态，实现的是社区 `org.reactivestreams.*` 接口，而不是 JDK `Flow.*`；与 `Flow`/`SubmissionPublisher` 互通通常需要桥接适配器（把 `Publisher`/`Subscriber`/`Subscription` 的类型和信号语义对齐），不能直接强转；
- **选择**：要算子组合和复杂调度，用 Reactor / RxJava；要在 JDK 内暴露一个背压感知的事件源、又不想引入依赖，用 `Flow` 接口；需要具体实现时 `SubmissionPublisher` 可作为起点或子类基类（如加上周期生成、源头变换）。

## LTS Differences

`Flow` 与 `SubmissionPublisher` 自 JDK 9 引入，公开 API 在后继 LTS 中没有增加新接口或重载；JDK 25 与早期实现的主要差异在内部同步机制与执行器细节（以 `jdk-25.0.5-ga` 源码为准）：

| LTS | Flow / SubmissionPublisher 相关情况 |
| :-- | :-- |
| 8 | 不存在 `java.util.concurrent.Flow` 与 `SubmissionPublisher`；响应式流互操作需依赖外部库（如 Reactive Streams、Reactor、RxJava） |
| 9 | 随 JEP 266 引入：`Flow` 四个嵌套接口、`Flow.defaultBufferSize()`（当前返回 256）与 `SubmissionPublisher`；`@since 9` |
| 11 | 公共 API 不变；`Flow` 仍是接口标准 + `SubmissionPublisher` 实现；没有算子库、网络协议或分布式消息组件 |
| 17 | 公共 API 不变；`SubmissionPublisher` 仍是 `AutoCloseable` 的 `Flow.Publisher` 实现，默认使用 ForkJoin common pool 异步投递 |
| 21 | 公共 API 不变；虚拟线程转正后，`SubmissionPublisher` 的异步消费任务同样可运行在基于虚拟线程的执行器上；本页的 `@Contended` / `ManagedBlocker` / `ctl` 状态机口径以 JDK 25 源码为准 |
| 25 | 本篇基线 `jdk-25.0.5-ga`：`Flow.DEFAULT_BUFFER_SIZE = 256`；`SubmissionPublisher` 使用 `MhUtil.findVarHandle` 获取 `CTL` / `DEMAND` 和 `QA = MethodHandles.arrayElementVarHandle(Object[].class)`；`BufferedSubscription` 标注 `@Contended`，`demand`/`waiting` 使用 `@Contended("c")`；默认构造器调用 `ForkJoinPool.asyncCommonPool()`（common pool parallelism 为 0 时提升到 2）；`ConsumerTask` 同时实现 `Runnable`、`ForkJoinTask`、`CompletableFuture.AsynchronousCompletionTask` |

说明：JDK 8/11/17/21 的完整源码不在本仓库基线的逐行核对范围内，表中旧 LTS 行只描述公共 API 与高层行为；不要把 JDK 25 的字段布局、`asyncCommonPool` 等实现细节反推到旧版本。

## Pitfalls Checklist

1. **`Flow` 与 `org.reactivestreams` 不是同一套类型**：`java.util.concurrent.Flow.Publisher` 和 `org.reactivestreams.Publisher` 不能直接赋值；`SubmissionPublisher` 也不是 `org.reactivestreams.Publisher`。跨生态请使用适配器。
2. **`request(n <= 0)` 不抛异常**：它会让订阅异步收到 `onError(IllegalArgumentException)` 并终止；不要依赖捕获 `request` 抛出的异常。`request(Long.MAX_VALUE)` 是无限需求，`SubmissionPublisher` 内部会饱和累加防溢出。
3. **`submit` 阻塞不可中断**：它等待期间捕获并清除中断，返回前再恢复中断位，不抛 `InterruptedException`。需要可被中断/超时的发布，用带超时 `offer` 并在返回后检查中断状态，或给 `offer` 传 `onDrop` 处理丢弃。
4. **带超时 `offer` 返回负数表示丢弃次数，不是异常**：负数绝对值是丢弃计数；`onDrop` 返回 `true` 时只重试一次；`onDrop` 在 publisher 全局 `lock` 内执行，异常会向外抛出且可能导致部分订阅者未收到 item，必要时调用 `closeExceptionally`。
5. **`offer` 超时 `Long.MAX_VALUE` 会被减一**：源码用 `Long.MAX_VALUE` 区分 `submit` 的不可中断无超时等待，带超时 `offer` 若换算正好等于该值会改成 `Long.MAX_VALUE-1`，以保持“有时间限制、可被中断”的语义。
6. **`submit` 返回的 lag 是估计值，不是精确同步信号**：消费者按批更新 `head`/`demand`，估计值最多滞后约 buffer 容量的 1/8；`estimateMaximumLag` / `estimateMinimumDemand` 同样只适合监控，不可用于 `if`/`await` 级别的同步控制。
7. **全局锁下的阻塞/回调副作用**：`doOffer` 全程持有 publisher 的 `ReentrantLock`，包括等待缓冲空间和调用 `onDrop`；慢 `Subscriber` 或慢 drop handler 会阻塞其他线程的 `submit`/`offer`/`subscribe`/`close`/监控方法。避免在 `onDrop` 或 `Subscriber.onNext` 中同步调用同一个 publisher 的阻塞发布方法，也不要让单线程执行器同时承担生产者阻塞与消费任务，否则可能活性死锁。
8. **容量会取整且不一定等于传入值**：`maxBufferCapacity` 向上取到 2 的幂，最大 `1 << 30`，`getMaxBufferCapacity()` 返回取整后的值；每个订阅者初始数组只有 `min(maxBufferCapacity, 32)`，之后按需翻倍，所以 `request` 很大不会立即分配大数组，但也不意味着 `request` 会触发扩容。
9. **`cancel()` 不发送 `onError`，且是尽力而为**：`cancel` 等价于 `onError(null)`，只关闭订阅并清空缓冲，不会回调 `Subscriber.onError`；取消后仍可能收到已经在途的消息，且不保证收到 `onComplete` / `onError`。
10. **`onNext` 异常与其它回调异常的策略不同**：`onNext` 抛异常会先调用构造器传入的 `onNextHandler`（若有），再取消订阅并向 Subscriber 发 `onError(ex)`；`onSubscribe` 抛异常会取消并尝试发 `onError`；`onComplete` / `onError` / `onNextHandler` 自身抛出的异常被吞掉。handler 只影响 `onNext`。
11. **重复订阅错误发给已存在的订阅**：`subscribe` 发现 `subscriber.equals(existing)` 时，对已有订阅调用 `onError(new IllegalStateException("Duplicate subscribe"))`，新传入的订阅者不会被挂载、也收不到该错误；如果 Subscriber 重写了 `equals`，需格外小心。
12. **`close()` 返回不代表订阅者已完成**：`close()` 只标记关闭并异步触发 `onComplete`；若 subscriber 不 `request`，缓冲里剩余 item 不会被消费，`onComplete` 也不会送达。需要立即终止可用 `closeExceptionally` 或让订阅者 `cancel`。`close` 与 `closeExceptionally` 竞态时先赢者决定是否设置 `closedException`。
13. **`consume(Consumer)` 的 CompletableFuture 取消也会取消订阅**：返回的 CF 异常完成可能来自上游 `onError` 或 consumer 抛异常；consumer 抛异常时会先 `subscription.cancel()` 再完成 CF；`ConsumerSubscriber.onSubscribe` 中会注册 `whenComplete` 取消订阅，因此不要在拿到 CF 前就依赖订阅保持活跃。
14. **监控方法会清理已关闭订阅**：`getSubscribers`、`getNumberOfSubscribers`、`hasSubscribers`、`isSubscribed` 在遍历时会顺手摘除 `isClosed()` 的 `BufferedSubscription`，不要把它们当成绝对无副作用的只读快照（虽然外部观察通常无感）。

## Links

- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)
- [CompletableFuture](/docs/CS/Java/JDK/Concurrency/CompletableFuture.md)
- [ForkJoinPool](/docs/CS/Java/JDK/Concurrency/ForkJoinPool.md)
- [ThreadPoolExecutor](/docs/CS/Java/JDK/Concurrency/ThreadPoolExecutor.md)
- [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md)

## References

- [OpenJDK jdk25u: Flow.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/Flow.java)
- [OpenJDK jdk25u: SubmissionPublisher.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/SubmissionPublisher.java)
- [JEP 266: More Concurrency Updates](https://openjdk.org/jeps/266)
- [Java SE 25 API: java.util.concurrent.Flow](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Flow.html)
- [Java SE 25 API: java.util.concurrent.SubmissionPublisher](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/SubmissionPublisher.html)
- [Reactive Streams 1.0 Specification (reactive-streams-jvm)](https://github.com/reactive-streams/reactive-streams-jvm/blob/v1.0.4/README.md)