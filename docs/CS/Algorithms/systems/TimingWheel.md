## Introduction

时间轮（Timing Wheel）是高效管理**大量定时器 / 超时**的数据结构，用「以空间换时间」的思路把 $O(n)$ 的定时器扫描降到接近 $O(1)$ 的插入 / 取消、$O(1)$ 的到期推进。代表作是 Varghese & Lauck 1987 年的论文 *Hashed and Hierarchical Timing Wheels*，后被 Netty、Kafka、ZooKeeper、Linux 内核等广泛采用。

核心观察：在网络服务器、RPC 框架、消息队列里，定时器数量可达百万级，且大多数是短超时（连接空闲、请求超时、重试延迟）。若每个定时器一个线程或每次到期都遍历全部定时器，CPU 与锁竞争会成为瓶颈。

## Simple and Hashed Timing Wheels

把时间切成固定长度的槽（slot），所有落到同一时间窗的定时器挂到同一槽的链表上，一个指针按 tick 转动，转到某槽就触发该槽全部定时器。

```
         tick ↑
   ┌───┬───┬───┬───┬───┐
   │ 0 │ 1 │ 2 │ 3 │ 4 │  每个槽挂一个超时链表
   └───┴───┴───┴───┴───┘
```

- 单轮容量 = `槽数 × tick 周期`；超时超过一轮的定时器需要额外处理（记录剩余圈数 `remainingRounds`，或重复入槽）。
- **Hashed Wheel**：用哈希（取模）把超时映射到槽，槽数固定，内存占用与槽数线性相关、与定时器数量无关；每个槽内用链表存放冲突的定时器，插入与取消均摊 $O(1)$。
- **精度与代价**：触发精度约为一个 tick，存在 [0, tick) 的提前 / 延后误差；tick 太小则指针空转与锁竞争多，tick 太大则超时不准。

## Hierarchical Timing Wheels

单轮时间跨度有限，于是借鉴「钟表时分秒」做多级滚轮：低精度（小时间单位）轮转一圈，向高精度（大时间单位）轮进位一格，像秒针走 60 格进位到分针。这样能用有限槽位表达极大时间跨度，且只需在进位时搬迁少量定时器。

例如三级时间轮：

- 秒轮：60 个槽，每槽 1 秒；跨度 60 秒；
- 分轮：60 个槽，每槽 1 分钟；跨度 1 小时；
- 时轮：24 个槽，每槽 1 小时；跨度 1 天。

插入一个 3 小时 20 分的定时器时，按「高轮仅存粗粒度、到低轮再精确」的原则放到时轮对应槽；时轮推进时把到期部分重新分配到分轮，分轮再分配到秒轮，最终在准确槽位触发。**降级 / 重插**只发生在时间轮指针进位时，均摊 $O(1)$。

**实现要点**：

- 每个槽是双向链表（便于 O(1) 取消），节点记录 `expireTime`（或剩余轮数）与原槽位置；
- 取消采用**惰性删除**：标记 cancelled，触发时跳过并清理，避免高并发下的链表锁；
- 时间轮推进通常由单个工作线程驱动（Netty 的 worker thread），业务回调在工作线程或单独线程池执行，防止慢任务阻塞指针推进。

## System Implementations

- **Netty `HashedWheelTimer`**：经典 Hashed Wheel 实现，构造参数 `tickDuration`、`wheelSize`、`ThreadFactory`；用于连接空闲检测、写超时、请求 timeout。`wheelSize` 默认 1024，实际精度受 tick 影响；不允许多个 worker 线程并发推进（`Instantiation` 检查）。
- **Kafka Purgatory（炼狱）**：用**层级时间轮**管理 produce / fetch 请求的 acks 等待、延迟操作，避免为每个请求起一个 `Timer` 线程导致线程爆炸与上下文切换。Kafka 的 `TimerTaskList` 是槽内的环形双向链表，支持按超时时间有序插入。
- **Linux 内核**：经典 timer wheel 在 `kernel/time/timer.c` 中采用多级数组 + 每 CPU 槽，低精度定时器按 5 级（不同粒度）组织；高精度定时器则使用红黑树（hrtimer）。较新的内核引入了更结构化的 timer wheel（timer wheel v2）以改善可预测性与缓存行为。

## Comparison with Other Timer Schemes

| 方案 | 插入 / 取消 | 到期扫描 | 适用 |
| :-- | :-- | :-- | :-- |
| 最小堆（`java Timer` / `DelayQueue`） | $O(\log n)$ | $O(1)$ 取最小 | 定时器少、需最早到期优先 |
| 时间轮 | 均摊 $O(1)$ | $O(1)$ 推进 | 海量短超时（网络 / IO），允许 tick 级误差 |
| 红黑树（Linux hrtimer / timerfd） | $O(\log n)$ | $O(1)$ 取最小 | 内核级高精度计时 |
| 跳表 / 分层时间轮 + 堆 | 视实现 | 视实现 | 需要兼顾精度与规模 |

> 时间轮不是「绝对精确」的调度器：它用 tick 粒度换取海量定时器的 $O(1)$ 管理；对毫秒级精度敏感的场景需减小 tick 或改用高精度堆 / 红黑树。

## Links

- [Kafka](/docs/CS/MQ/Kafka/Kafka.md)
- [Kafka Streams](/docs/CS/MQ/Kafka/Streams.md)
- [Netty EventLoop](/docs/CS/Framework/Netty/EventLoop.md)
- [Algorithms](/docs/CS/Algorithms/Algorithms.md)
- [Scheduled Task](/docs/CS/SE/Scheduled_Task.md)

## References

1. [Hashed and Hierarchical Timing Wheels: Data Structures for the Efficient Implementation of a Timer Facility](https://dl.acm.org/doi/pdf/10.1145/41457.37504)
2. [Apache Kafka, Purgatory, and Hierarchical Timing Wheels](https://www.confluent.io/blog/apache-kafka-purgatory-hierarchical-timing-wheels/)
3. Netty `HashedWheelTimer` source documentation.