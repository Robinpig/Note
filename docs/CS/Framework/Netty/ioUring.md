## Introduction

io_uring 是 Linux 内核提供的**真异步 IO 接口**：应用把「想做什么」写进用户态环形队列，内核做完把结果写进另一个环形队列，两边靠内存里的环而不是系统调用交互。Netty 4.2 把它收编进正式包 `io.netty.channel.uring`，作为 epoll 之外的原生传输后端。

> 4.1 时代 io_uring 是独立孵化器项目（`io.netty.incubator.channel.uring`）。4.2 迁到主干 `io.netty.channel.uring`，并且**只以 `IoHandler` 形态存在**——包里没有 `IoUringEventLoopGroup`，也没有 `IoUringEventLoop`。事件循环本体是 transport 模块的 `SingleThreadIoEventLoop`（见 [EventLoop](/docs/CS/Framework/Netty/EventLoop.md)），io_uring 只贡献「怎么收发系统调用」这一层。

本页按「内核两个环 → Netty 怎么接上这两个环 → 一次读一次写实际做了什么 → 调优与坑」的顺序讲。

## The Two Rings

<div style="text-align: center;">

![提交队列与完成队列](./img/uring-two-rings.svg)

</div>

<p style="text-align: center;">图 1. 两个环：左边 SQ 由用户态写、内核读，右边 CQ 由内核写、用户态读；中间的 `io_uring_enter` 是唯一需要过系统调用边界的地方。</p>

| 对比项 | epoll Reactor | io_uring |
| :--- | :--- | :--- |
| 谁发起读写 | 用户线程 `read()`/`write()`，遇到 `EAGAIN` 才注册兴趣 | 内核自己执行，应用只提交描述符 |
| 系统调用次数 | 每次事件循环至少一次 `epoll_wait`，读写另算 | 一次 `io_uring_enter` 可提交 + 收割 |
| 就绪与执行 | 先拿到「可读」，再自己 `read()` | 直接提交 `recv`，内核帮你填 buffer |
| 缓冲区 | 调用时传入 | 可事先注册（buffer ring），零拷贝下发 |

「真异步」的关键差别在于：epoll 只是**就绪通知**，真正的 `recv` 仍由业务线程执行，所以要 `EAGAIN → 注册 → 再 read` 这一套。io_uring 提交的是 **`recv` 这个动作本身**，内核自己去搬数据——应用一侧没有「白读一次拿 EAGAIN」的损耗。

## Availability and Probing

io_uring 的可用性判断比 epoll 严格得多：不光要**内核版本够**，还要**逐项探测特性位**。

```java
        if (IORING_SETUP_CQ_SIZE_SUPPORTED) {
            DEFAULT_CQ_SIZE = Math.max(DEFAULT_RING_SIZE,
                    SystemPropertyUtil.getInt("io.netty.iouring.cqSize", 4096));
        } else {
            DEFAULT_CQ_SIZE = DISABLE_SETUP_CQ_SIZE;
        }
```

静态初始化做的事，按顺序是：

1. 读 `Native.kernelVersion()` 并 `Native.checkKernelVersion`，版本不够直接记 `UNAVAILABILITY_CAUSE`
2. 要求 **Java 9+**（依赖 `VarHandle` 一类的内存序能力），否则 `UnsupportedOperationException("Java 9+ is required")`
3. 建一个临时 ring，检查 `IORING_FEAT_SUBMIT_STABLE`——缺这个特性说明内核太老（低于 5.4），直接放弃
4. 用 `Native.ioUringProbe(ringBuffer.fd())` 探一堆高级特性：`sendzc`、`sendmsg_zc`、`accept multishot`、`recv multishot`、`poll add multishot`、`splice`、`register iowq workers`、`buffer ring`
5. 用 `Native.ioUringSetupSupportsFlags(...)` 逐个探 `setup` 标志：`SUBMIT_ALL`、`CQE_MIXED`、`CQSIZE`、`SINGLE_ISSUER`、`DEFER_TASKRUN`、`NO_SQARRAY`
6. `Native.checkAllIOSupported(ioUringProbe)`——**有一项必需特性缺失就整体不可用**

最后落成一个 `Throwable UNAVAILABILITY_CAUSE`，`isAvailable()` 就是 `UNAVAILABILITY_CAUSE == null`。任何异常都被 catch 住转成 cause，所以**类初始化不会把应用带崩**，只是退回到别的 transport。

### Feature Switches

探测到的特性还要再过一道**开关**，才能变成「启用」。默认值是有讲究的：

```java
        // Explicit disable RECVSEND_BUNDLE as there is a know kernel bug that will be fixed in the future:
        // See https://lore.kernel.org/io-uring/364679fa-8fc3-4bcb-8296-0877f39d6f2c@gmail.com/
        //      T/#ma949ad361d376247a16db73e741cb1043e56e6a4
        IORING_RECVSEND_BUNDLE_ENABLED = IORING_RECVSEND_BUNDLE_SUPPORTED && SystemPropertyUtil.getBoolean(
                "io.netty.iouring.recvsendBundleEnabled", false);
```

| 特性 | 系统属性 | 默认 |
| :--- | :--- | :--- |
| accept multishot | `io.netty.iouring.acceptMultiShotEnabled` | `true` |
| recv multishot | `io.netty.iouring.recvMultiShotEnabled` | `true` |
| poll add multishot | `io.netty.iouring.pollAddMultishotEnabled` | `true` |
| recv/send bundle | `io.netty.iouring.recvsendBundleEnabled` | **`false`**（已知内核 bug） |
| enter no-iowait | `io.netty.iouring.enterNoIoWaitEnabled` | `false` |

规则统一是「**探测到了 且 属性为 true 才启用**」。`recvsendBundle` 反过来默认关，注释指明了原因是一处内核 bug——**别因为「默认关」就去手动打开**，除非确认内核修了。

### Tunables

| 项 | 属性 | 默认 |
| :--- | :--- | :--- |
| SQ 环大小 | `io.netty.iouring.ringSize` | `128`，下限 `16`（`Math.max(16, ...)`） |
| CQ 环大小 | `io.netty.iouring.cqSize` | `4096`，且不小于 SQ；不支持 CQSIZE 时为 `-1`（`DISABLE_SETUP_CQ_SIZE`） |
| 待处理 op 表初始容量 | `io.netty.iouring.pendingOpsInitialCapacity` | 等于 SQ 大小；非 2 的幂会被向上取整并 warn |
| iovec 元素数 | `io.netty.iouring.numElementsIoVec` | `10 * Limits.IOV_MAX`（默认约 160 KB 内存） |
| noNative 开关 | `io.netty.transport.noNative` | `false`；置 true 可强制禁用原生传输 |

`numElementsIoVec` 的默认值来自一段注释：`IOV_MAX should be 1024 and an IOV is 16 bytes which means that by default we reserve around 160kb.`——一段共享 iovec 数组要给所有并发写复用，取小了会限制 `writev` 的批量能力。

## IoUringIoHandler

`IoUringIoHandler` 是整个后端的核心，它 `implements IoHandler`——4.2 引入的这层抽象只为两件事：**一个 `run()` 返回「这次处理了多少个 IO 事件」**，以及**让通道通过 `register()` 挂到后端上**。

一次 `run()` 的结构：

```java
    @Override
    public int run(IoHandlerContext context) {
        if (closeCompleted) {
            if (context.shouldReportActiveIoTime()) {
                context.reportActiveIoTime(0);
            }
            return 0;
        }
        SubmissionQueue submissionQueue = ringBuffer.ioUringSubmissionQueue();
        CompletionQueue completionQueue = ringBuffer.ioUringCompletionQueue();
        if (!completionQueue.hasCompletions() && context.canBlock()) {
            if (eventfdReadSubmitted == 0) {
                submitEventFdRead();
            }
            long timeoutNanos = context.deadlineNanos() == -1 ? -1 : context.delayNanos(System.nanoTime());
            submitAndWaitWithTimeout(submissionQueue, false, timeoutNanos);
        } else {
            // Even if we have some completions already pending we can still try to even fetch more.
            submitAndClearNow(submissionQueue);
        }
```

三个要点：

- **`hasCompletions()` + `canBlock()` 决定要不要阻塞**。已经有完成事件就绝不阻塞，先把它们收干净——这是延迟优先的选择
- **阻塞前必须先挂一个 eventfd 读**（`submitEventFdRead`）。这是 io_uring 版的「wakeup」：别的线程要唤醒这个 loop，就往 eventfd 写一个 8 字节；若没有挂着的读，写进去也没人收
- **`timeoutNanos` 由 context 的 deadline 换算**，`-1` 表示不设超时。定时任务（`schedule`）就是靠这个超时兜住的，不是靠单独一个 timerfd

### Registrations and Tokens

每个 channel 都持有一个 `IoRegistration`，其 id 由 `nextRegistrationId` 发放，**从 1 开始**。

- `INVALID_ID = 0` 是「没注册」的哨兵
- token 1 和 token 2 被 `EVENTFD_TOKEN` 与 `RINGFD_TOKEN` 占掉（`PendingOpMap.token(1)` / `token(2)`），所以普通 op 的 id 天然不会撞上这两个内部事件
- `PendingOpMap` 记录「已提交但还没回收」的 op，`shutdown` 时要等它清空（详见 `destroy()` 与 `drainEventFd()`）

这套 id 编码同时解决两件事：**CQE 回来后知道该找谁**（`udata` 里塞的就是 token），以及**关闭时知道还有多少 op 在外面**。

## Completions

### Harvesting the CQ

```java
    long process(CompletionCallback callback) {
        if (closed) {
            return 0;
        }
        int tail = (int) INT_HANDLE.getVolatile(ktail, 0);
        try {
            int total = 0;
            int realIo = 0;
            while (ringHead != tail) {
                int cqeIdx = cqeIdx(ringHead, ringMask);
                int cqePosition = cqeIdx * cqeLength;

                long udata = completionQueueArray.getLong(cqePosition + CQE_USER_DATA_FIELD);
                int res = completionQueueArray.getInt(cqePosition + CQE_RES_FIELD);
                int flags = completionQueueArray.getInt(cqePosition + CQE_FLAGS_FIELD);

                ringHead++;
                final ByteBuffer extraCqeData;
                if ((flags & Native.IORING_CQE_F_32) != 0) {
                    extraCqeData = extraCqeData(cqeIdx + 1);
                    // We used mixed mode and this was a 32 byte CQE, let's increment the head once more.
                    ringHead++;
                } else if (cqeLength == Native.CQE32_SIZE) {
                    extraCqeData = extraCqeData(cqeIdx);
                } else {
                    extraCqeData = null;
                }
                // Check if we should just skip it.
                if ((flags & Native.IORING_CQE_F_SKIP) == 0) {
                    total++;
                    if (callback.handle(res, flags, udata, extraCqeData)) {
                        realIo++;
                    }
```

读这段要注意四个细节：

- **返回值是打包的 `long`**：高 32 位是「CQE 总数」，低 32 位是「真正的 IO 完成数」。分开计数是为了让事件循环区分「只是内部事件」和「真的有 IO 进展」——前者不该算作 IO 活跃时间
- **`IORING_CQE_F_32` 表示混合模式下的 32 字节 CQE**，占了两个槽位，所以 `ringHead++` 要加两次；这时额外数据（比如 `recv` 的 `big_cqe`）从相邻位置取
- **`IORING_CQE_F_SKIP` 的 CQE 要跳过**：内核标记「这条不值得处理」，只推进 head 不回调
- **`while (ringHead == tail)` 时重读 tail**：处理一条 CQE 的过程中可能触发新的提交（`io_uring_enter`），tail 会变。不重读就会漏掉刚产生的完成事件

`finally` 里的 `INT_HANDLE.setRelease(khead, 0, ringHead)` 是必须的：**先读完 CQE 内容，再把 head 发布给内核**，用 release 保证顺序。写反了内核可能覆盖正在读的槽位。

### Dispatch

<div style="text-align: center;">

![一条 CQE 的去向](./img/uring-cqe-dispatch.svg)

</div>

<p style="text-align: center;">图 2. 一条 CQE 的去向：先按 token 找到注册项，再落进通道的读/写/接受分支；token 1、2 被内部 eventfd 与 ring fd 保留。</p>

`handle(res, flags, udata, ...)` 按 `udata` 解出 token，走快慢两路：

- **快路径**（`handleFastPath`）：最常见的读写完成，直接拿到注册项，不走 map 查找
- **慢路径**（`handleSlowPath`）：需要查 `registrations`、或属于 eventfd / ringfd 这类内部事件
- `WAKEUP_CLOSED = 1 << 30` 是「唤醒后立刻发现要关闭」的哨兵值

`processCompletionsAndHandleOverflow` 把上面流程包成一个最多 128 轮的循环：

```java
    private int processCompletionsAndHandleOverflow(SubmissionQueue submissionQueue, CompletionQueue completionQueue,
                                         CompletionCallback callback) {
        int ioCompletions = 0;
        for (int i = 0; i < 128; i++) {
            long packed = completionQueue.process(callback);
            int total = (int) (packed >>> 32);
            ioCompletions += (int) packed;
            int sqFlags = submissionQueue.flags();
            if ((sqFlags & Native.IORING_SQ_CQ_OVERFLOW) != 0) {
                logger.warn("CompletionQueue overflow detected, consider increasing size: {} ",
                        completionQueue.ringEntries);
            }
            if (total == 0) {
                if (!needSubmit(sqFlags)) {
                    break;
                }
                submitAndClearNow0(submissionQueue);
            }
        }
        return ioCompletions;
    }
```

- **128 轮**是给「回调里又提交了新 op」留的余量：一轮收完可能又有新的完成事件冒出来，不重试就会把它们积压到下一轮
- **`IORING_SQ_CQ_OVERFLOW` 只 warn 不处理**：内核在 CQ 满时会丢完成事件并置这个标志，唯一解药是调大 `cqSize`。看到这条日志说明**已经有事件丢了**，不是「可能要丢」
- **`needSubmit` 判 `sqFlags & (IORING_SQ_CQ_OVERFLOW | IORING_SQ_TASKRUN)`**：`TASKRUN` 表示内核有延迟任务待执行，必须再 `enter` 一次才推进

### Submission

`submitAndClearNow0` 提交后立刻 `iovArray.clear()`，注释引用 man 手册说明「提交后即视为 stable，可以复用」。这是 `IORING_FEAT_SUBMIT_STABLE` 的直接收益：不用等完成就能复用同一段 iovec 内存。

SQ 满了怎么办？

- `submitIfFullAndGetRemaining()`：`remaining() == 0` 就先提交一轮再返回剩余，**若提交了 0 个则抛 `IllegalStateException("Submission queue is full and no submissions were accepted")`**。这是硬失败，说明环太小或内核拒绝接收
- 正常路径不开异常：写 op 前先问剩余，不够就先提交

## Provided Buffer Ring

`recv` 的经典痛点是「缓冲区得由应用提供」。io_uring 的解法是**预注册一组 buffer**，内核自己从环里取：

- `IoUringBufferRingConfig` 描述一组 buffer ring：group id、ring 大小、每块 buffer 大小、分配器
- `IoUringIoHandlerConfig.setBufferRingConfig(...)` 把若干组挂到 handler 上；`initialize()` 里遍历 `bufferRing.initialize()` 全部填满
- 通道侧用 `IoUringChannelOption.IO_URING_BUFFER_GROUP_ID` 选组
- 分配器默认是 `IoUringAdaptiveBufferRingAllocator`（自适应，按实际收到的报文长度调整块大小），另有 `IoUringFixedBufferRingAllocator`

buffer 用完会被回收再挂回环里；`IoUringBufferRingExhaustedEvent` 是「环被耗尽」的信号，需要业务侧关注——耗尽意味着**内核拿不到 buffer，读会停**，直到有 buffer 归还。

写侧也有对应的零拷贝能力：`IO_URING_WRITE_ZERO_COPY_THRESHOLD` 控制多大的写才走 `sendzc`（`IORING_SEND_ZC_SUPPORTED` 探测通过才可用）。

## Channel Side

### The Read Path

`doBeginRead()` 只做标记，真正提交在 `doBeginReadNow()`：

```java
    private void doBeginReadNow() {
        if (inputClosedSeenErrorOnRead) {
            // We did see an error while reading and so closed the input.
            return;
        }
        if (!isPollInFirst() ||
                // If the socket was not empty, and we stopped reading we need to ensure we just force the
                // read as POLLIN might be edge-triggered (in case of POLL_ADD_MULTI).
                socketHasMoreData) {
            // If the socket is blocking we will directly call scheduleFirstReadIfNeeded() as we can use FASTPOLL.
            ioUringUnsafe().scheduleFirstReadIfNeeded();
        } else if ((ioState & POLL_IN_SCHEDULED) == 0) {
            ioUringUnsafe().schedulePollIn();
```

「先 poll 还是直接 recv」由通道类型决定：

```java
    @Override
    boolean isPollInFirst() {
        return bufferRing == null || !bufferRing.isUsable();
    }
```

- **没有可用 buffer ring → 先 `poll_add`**。因为 `recv` 需要一个 buffer，buffer 得省着用；先确认可读再取 buffer，避免「为了一个可能为空的 socket 占一块 buffer」
- **有 buffer ring → 直接 `recv`**。内核会从 buffer ring 里自己取，`recv` 空转也不亏
- **`socketHasMoreData` 时强制 recv**。`POLL_ADD_MULTI` 是边沿触发的，如果上一轮读到了数据但没读干净，再 poll 可能等不到新事件——必须直接再 `recv` 一次
- **服务端通道的 `isPollInFirst()` 恒为 `false`**：accept 不涉及 buffer ring 的那套权衡

`doBeginRead` 里的 `inReadComplete` 标记也值得注意：`readComplete` 回调里可能自己又发起读，此时只置 `readPending` 不立即提交，等回调结束再统一处理，避免重入。

### The Write Path

写侧按目标分成几套 op（都来自 `IoUringIoOps` 的静态工厂）：

| 场景 | op | 备注 |
| :--- | :--- | :--- |
| 普通 TCP 小包 | `newSend` / `newSendmsg` | 走共享 iovec 数组 |
| 大块写、零拷贝 | `newSendZc` / `newSendmsgZc` | 需 `IORING_SEND_ZC_SUPPORTED` |
| 文件传输 | `newSplice` | 需 `IORING_SPLICE_SUPPORTED`，`IoUringFileRegion` 走这条 |
| UDP | `newSendmsg` + `MsgHdr` | 地址固化在 `SockaddrIn` |
| 关闭 | `newClose` / `newShutdown` | — |

`newWritev` 把多个 `ByteBuf` 拼成一个 iovec 批量发；`IoUringSharedIovArray` 是那份共享 iovec 数组的持有者，容量由 `numElementsIoVec` 决定。**它不能跨提交复用**——这也是每次 `submitAndClearNow0` 都要 `clear()` 的原因。

### Proactor Lanes

<div style="text-align: center;">

![一个 loop 一条 io_uring](./img/uring-proactor-lanes.svg)

</div>

<p style="text-align: center;">图 3. Proactor 分道：每个 `SingleThreadIoEventLoop` 各持一个 `IoUringIoHandler`（各自一条 ring），IO 线程不阻塞，只有提交与收割。</p>

Netty 的模型仍是「一个 loop 一个线程」，io_uring 没有改这一点：

- 每个 `SingleThreadIoEventLoop` 有一个 `IoUringIoHandler`，即**一条独立的 ring**
- 同一 loop 上的所有 channel 共用这条 ring；跨 loop 的 channel **不共享**，这是无锁设计的前提
- 提交与收割都在 loop 线程里做，所以 SQ/CQ 的 head/tail 不需要跨线程同步
- 跨线程唤醒走 eventfd（见上文 `submitEventFdRead`），而不是 `wakeup` 管道

由此带来的一个非直觉后果：**`ringSize` 是按 loop 计的**。100 个 loop、每 loop 128 的 SQ，总内存与内核资源消耗是 100 份。

## Tuning

| 症状 | 调什么 |
| :--- | :--- |
| 日志出现 `CompletionQueue overflow detected` | 调大 `io.netty.iouring.cqSize`（默认 4096，且不会小于 ringSize） |
| `Submission queue is full and no submissions were accepted` | 调大 `io.netty.iouring.ringSize`，或减少同 loop 上的并发连接 |
| 高并发小包吞吐上不去 | 确认 buffer ring 生效（`IO_URING_BUFFER_GROUP_ID` + 足够大的 ring），让读走「直接 recv」 |
| 大文件传输 CPU 高 | 确认 `splice` 可用；`IoUringFileRegion` 才走 splice，`ByteBuf` 走不到 |
| 关闭时卡住 | 看 `PendingOpMap` 是否还有未回收 op，`destroy` 会等它清空 |

## Pitfalls

- **Java 8 环境直接不可用**：`Java 9+ is required`，且是类初始化时就判定的
- **内核低于 5.4（无 `SUBMIT_STABLE`）不可用**：报 `IORING_FEAT_SUBMIT_STABLE not supported!`
- **把 io_uring 当成「一定比 epoll 快」**：短连接、低并发下差异很小，甚至因提交开销略慢；它的优势在高并发与批量 IO
- **调 `noNative=true` 排查问题时忘了改回来**：所有原生传输一起失效
- **改 `ringSize` 后仍报 SQ 满**：`ringSize` 有下限 16，但真正瓶颈常是「同 loop 上的连接数 × 每连接 pending op」
- **`process` 的返回值当成「事件数」用**：它是打包值，低 32 位才是 IO 完成数
- **buffer ring 耗尽后没处理 `IoUringBufferRingExhaustedEvent`**：读会静默停住，表现为「连接还在但不再收数据」
- **手动打开 `recvsendBundleEnabled`**：默认关闭是因为已知内核 bug，不是保守

## Version Changes

相对 4.1 孵化器版本，4.2 的变化集中在形态而非算法：

- **包名去 incubator**，进入正式 `io.netty.channel.uring`
- **只保留 `IoHandler` 形态**，不再有独立的 `IoUringEventLoopGroup` / `IoUringEventLoop`，事件循环统一为 `SingleThreadIoEventLoop`
- **`tp` 加速选项上移**：`IoUringChannelOption.TCP_FASTOPEN` 直接等于 `ChannelOption.TCP_FASTOPEN`（见 [TPO](/docs/CS/Framework/Netty/TPO.md)）
- **定制 in `IoUringIoHandlerConfig`**：`ringSize`、`cqSize`、`maxBoundedWorker`、`maxUnboundedWorker`、`singleIssuer`、buffer ring 组
- **特性开关体系化**：所有高级特性都有 `io.netty.iouring.*Enabled` 属性，默认值按内核 bug 情况取舍

## Links

- [Netty](/docs/CS/Framework/Netty/Netty.md)
- [Transport](/docs/CS/Framework/Netty/Transport.md)
- [EventLoop](/docs/CS/Framework/Netty/EventLoop.md)
- [TPO](/docs/CS/Framework/Netty/TPO.md)
- [Framework 总索引](/docs/CS/Framework/README.md)

## References

1. [io_uring man pages](https://man7.org/linux/man-pages/man7/io_uring.7.html)
2. [Efficient IO with io_uring (Jens Axboe)](https://kernel.dk/io_uring.pdf)
3. [Netty 4.2 Javadoc - IoUring](https://netty.io/4.2/api/io/netty/channel/uring/IoUring.html)
4. [Netty 4.2 Javadoc - IoUringIoHandlerConfig](https://netty.io/4.2/api/io/netty/channel/uring/IoUringIoHandlerConfig.html)
