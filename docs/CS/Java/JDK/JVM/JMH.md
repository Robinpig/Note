## Introduction

> [!NOTE]
> 版本基线：**JMH 1.37**（OpenJDK Code Tools 官方微基准框架，`jdk-25.0.5-ga` 同期的 OpenJDK 微基准默认版本）。JMH 不是 JVM 的一部分，而是**开发期用来量化“某个 Java 方法到底有多快”的仪器**：它用注解处理器生成测试外壳、用独立 JVM 进程隔离每次 fork、用 Blackhole 阻止死代码消除、用多轮迭代和统计量代替“一次 `System.nanoTime()` 之差”。

JMH 要解决的不是“怎么计时”，而是**怎么让计时结果不被 JIT、类加载、堆状态、CPU 频率和统计噪声污染**。手写一个 `for` 循环前后读 `nanoTime()`，看似精确，实际上测到的往往是解释执行、JIT 编译、内联、循环外提、DCE 叠加之后的残留结果；同一段代码改一行无关逻辑，数字可能变化数倍。

JMH 的三层分工很清晰：

- **编译期**：`jmh-generator-annprocess` 读取 `@Benchmark`、`@State`、`@Setup` 等注解，生成 `_jmhType` 状态包装类、`_jmhTest` 测试外壳类和 `META-INF/BenchmarkList` 注册表；
- **运行期父进程**：`Runner` 解析命令行，生成 `ActionPlan`，通过 `ForkedRunner` 为每个 fork 启动一个全新 JVM，并收集结果；
- **运行期子进程**：`ForkedMain` 反向连接父进程的 `BinaryLinkServer`，拉取 `Options`、执行 `BenchmarkHandler`，把 `IterationResult`、标准输出和异常经本地 socket 流回父进程。

## Mental Model

可以把 JMH 理解成一条“**把被测方法放进受控实验舱**”的流水线：

| 层次 | 要回答的问题 | 关键机制 | 对应图 |
| :-- | :-- | :-- | :-- |
| 问题定义 | 手写计时为什么会被 JIT 骗 | 预热分层、DCE、常量折叠、循环外提、逃逸分析 | 图 1 |
| 进程编排 | 一次基准如何变成多次独立 JVM 实验 | `Runner` → `ForkedRunner` → `ForkedMain` → `BinaryLink` | 图 2 |
| 代码生成 | 计时循环到底长什么样，状态何时创建 | 注解处理器生成 `_jmhType` / `_jmhTest`，`@State` 三作用域、`@Setup` 三级别、`Blackhole` | 图 3 |
| 测量与统计 | 四种模式怎么采、结果里的均值与 ± 区间怎么读 | 时间驱动 / 采样 / 单次循环、`SampleBuffer` HDR、99.9% 置信区间 | 图 4 |
| 工具选择 | 什么时候用 JMH，什么时候换 JFR / async-profiler | JMH / JFR / async-profiler / Arthas 的分工与工作流 | 图 5 |

一句话记住：**JMH 的核心资产不是 `@Benchmark` 注解，而是注解背后生成的那套“进程隔离 + 固定循环 + 结果消费 + 迭代统计”实验协议**。

## Version Baseline

本页以 **JMH 1.37** 源码为准，先纠正几个在旧文章里流传很广的错误/过期口径：

- **默认 fork 数不是 1**。1.37 的 `Defaults.MEASUREMENT_FORKS = 5`：如果注解、命令行、项目配置都没有覆盖，一次基准会跑 **5 个测量 fork**，每个 fork 都是全新 JVM。旧文里“默认 @Fork(1)”通常是老版本或示例项目自己写的配置，不是 1.37 的全局默认。
- **默认每轮不是 1 秒**。`Defaults.WARMUP_TIME = 10s`、`MEASUREMENT_TIME = 10s`，各 5 轮，再乘 5 个 fork；不加任何参数跑一个基准的默认耗时非常长，正式测试前先用 `-f 1 -wi 2 -i 2 -w 1s -r 1s` 做烟雾测试。
- **默认 `syncIterations = true`**，框架用 `InfraControl` 在各 worker 线程之间对齐迭代起止时刻，保证多线程基准的时间窗口一致；`-Djmh.blackhole.autoDetect` 等系统属性不是业务参数，不要混进报告。
- **`@Benchmark` 方法可以带参数**，但只能是 `@State` 类或 JMH 基础设施类（`Blackhole`、`Control`、`ThreadParams` 等），不是“完全不能有参数”；普通业务参数要通过 `@State` 字段或 `@Param` 传入。
- **`@Benchmark` 返回值由生成外壳消费**：返回 `void` 也能工作，返回非 void 时生成代码会把结果交给 `Blackhole`；但这不等于你可以省掉显式 `Blackhole`——当你要同时消费多个中间结果或数组元素时，仍需手动 `blackhole.consume(...)`。

## Why Handwritten Timing Is Unreliable

先用一个典型的朴素测量说明问题：

```java
long t0 = System.nanoTime();
long result = 0;
for (int i = 0; i < N; i++) {
    result += compute(data[i]);
}
long cost = System.nanoTime() - t0;
```

这段代码至少同时踩了四个坑：

1. **冷启动与分层编译**：前几千次调用可能还在解释执行或 C1 编译，之后才由 C2 接管；如果 `N` 不大，测到的主要是编译器预热过程。
2. **死代码消除（DCE）**：如果 `result` 没有再被使用，C2 可以证明整段计算没有可观察副作用，把循环连同对象分配一起删掉，于是“耗时 0 ns”。
3. **循环外提与常量折叠**：循环不变量会被提到循环外，能在编译期算出的表达式直接变成常量；测到的循环体可能已经不是你写的那几行。
4. **内联、去虚拟化和逃逸分析**：`final` 类型让虚调用变成静态绑定，小方法被内联后继续做常量传播；不逃逸的对象被标量替换，分配开销原地消失。这些优化本身没问题，但**如果你本意是测“带分配的路径”，就必须阻止优化把分配消掉**，否则测到的是另一段程序。

![为什么手写计时不可信](./img/jmh-why-timing-lies-sketch.svg)

<p style="text-align: center;">图 1. 手写计时的失真来源：读左侧看朴素循环会遭遇哪些 JIT 改写，读中间五张卡看预热、DCE、外提、内联与标量替换分别抹掉了什么，读底部看 JMH 用哪六道护栏把变量逐条钉死。</p>

JMH 的应对不是“加一个 `volatile`”这么简单，而是把整个实验流程标准化：**独立 fork 重置 JIT 与堆状态、固定预热轮次让代码进入稳态、生成测试外壳控制循环边界、Blackhole 给结果制造可观察副作用、多轮迭代给出置信区间**。

## Runner and Fork Architecture

JMH 运行时最重要的设计是**父进程只做编排，子进程负责执行**。主流程如下：

1. 父进程 `Runner` 解析 `Options`，从 `META-INF/BenchmarkList` 读取所有已生成的基准，按通配符过滤出 `BenchmarkListEntry`，再展开 `@Param`、模式、线程数等参数矩阵，生成 `ActionPlan`。
2. `ForkedRunner` 遍历每个基准的 fork：先跑 `warmup forks`（结果丢弃），再跑 `measurement forks`（默认 5 次）。每个 fork 都用 `ProcessBuilder` 启动一个全新 JVM。
3. 子 JVM 入口是 `ForkedMain`。它启动后**主动回连**父进程的 `BinaryLinkServer`（本地 socket），通过 `BinaryLinkClient` 完成握手，拉取 `Options`，然后把 `System.out/System.err` 重定向到链路。
4. 子进程内的 `ForkedRunner` 找到对应的生成类，创建 `BenchmarkHandler`，按迭代计划调用 `_jmhTest` 方法；每轮 `IterationResult`、异常、输出都流回父进程的 `BinaryLinkServer`。
5. 父进程汇总每个 fork 的 `IterationResult`，跨迭代和 fork 聚合成 `BenchmarkResult`，最后交给 `ResultFormat` 输出文本/CSV/JSON。

![JMH 运行架构](./img/jmh-runner-architecture-sketch.svg)

<p style="text-align: center;">图 2. JMH 运行架构：读上半部分看父进程、ForkedRunner、子进程 ForkedMain 与 BinaryLink 回传链路，读中间看单个 fork 从启动到 TearDown 的时间线，读底部看 1.37 默认值与独立 fork 的必要性。</p>

### Fork Lifecycle

`BenchmarkHandler` 在一个 fork 内按固定顺序执行：

- **启动阶段**：新 JVM 从零加载类，JIT 无历史编译记录，堆和元空间无上一基准残留；
- **Trial Setup**：执行 `@Setup(Level.Trial)`，构造 `@State` 对象（默认 `@Setup` 级别就是 `Level.Trial`）；
- **Warmup**：按 `WarmupIteration` 跑若干轮，默认 5 轮、每轮 10 秒；结果单独打印但不计入最终分数；
- **Measurement**：按 `IterationParams` 跑若干轮，默认 5 轮、每轮 10 秒；每轮产出 `IterationResult`，其中的 `Result` 才是最终聚合的原始样本；
- **Trial TearDown**：执行 `@TearDown(Level.Trial)`，关闭线程池/文件等资源，把结果与退出状态回传父进程。

为什么非得换 JVM？因为 JIT 和堆都是**跨基准污染源**：上一个基准编译出的 nmethod、内联缓存里的类型谱系、大对象残留的 TLAB/老年代分布，都会改变下一个基准的编译决策和 GC 时机。`@Fork(0)` 或 `-f 0` 虽然方便调试，但 `BaseRunner` 会明确打印警告——它可能悄悄丢掉 JVM 参数、搞乱 profiler、禁用编译器提示，**只适合排查问题，不适合正式结论**。

### Defaults in 1.37

以下数值来自 `org.openjdk.jmh.runner.Defaults`，是理解“不加参数跑 JMH 为什么这么慢”的关键：

| 配置 | 1.37 默认值 | 说明 |
| :-- | :-- | :-- |
| `BENCHMARK_MODE` | `Throughput` | 默认测每秒操作数 |
| `OUTPUT_TIMEUNIT` | `SECONDS` | 输出单位 |
| `WARMUP_ITERATIONS` | 5 | 预热轮数；`SingleShotTime` 模式为 0 |
| `WARMUP_TIME` | 10s | 每轮预热时长 |
| `MEASUREMENT_ITERATIONS` | 5 | 测量轮数；`SingleShotTime` 模式为 1 |
| `MEASUREMENT_TIME` | 10s | 每轮测量时长 |
| `MEASUREMENT_FORKS` | 5 | 测量 fork 数 |
| `WARMUP_FORKS` | 0 | 丢弃结果的预热 fork 数 |
| `THREADS` | 1 | 工作线程数 |
| `SYNC_ITERATIONS` | true | 多线程迭代起止同步 |
| `DO_GC` | false | 迭代之间是否显式 `System.gc()` |
| `OPS_PER_INVOCATION` | 1 | 一次调用折算多少操作 |
| `TIMEOUT` | 10min | 单个基准超时 |

## Generated Harness and State Model

### Why an Annotation Processor

JMH 不在运行时反射调用 `@Benchmark` 方法，而是**在编译期生成 Java 源码**：

- `MyBenchmark_jmhType`：`@State` 字段的包装类，持有状态实例、实现 `Setup`/`TearDown` 调用；
- `MyBenchmark_sum_jmhTest`：被测方法名 + 模式短标签（`thrpt` / `avgt` / `sample` / `ss`）组成的测试外壳，内部是真正的计时循环；
- `META-INF/BenchmarkList`：注册表，列出生成类名、方法签名与配置，供 `Runner` 在父进程里不加载业务类就能发现基准。

生成的 `_jmhTest` 方法接收 `InfraControl`、`BenchmarkParams`、`IterationParams`、`ThreadParams`、`Blackhole` 等基础设施对象，返回 `BenchmarkTaskResult`。核心测量循环被编译成类似下面的形态（`AverageTime` / `Throughput` 共用同一套时间驱动循环）：

```java
do {
    invocationProlog(control, ...);   // Invocation 级 @Setup、随机种子、状态仲裁
    if (control.volatileSpoiler) return;
    sum();                            // 你的 @Benchmark 方法，被强制内联
    operations++;
} while (!control.isDone);
result.stopTime = System.nanoTime();
```

这里有三层含义：

- **循环边界由 `InfraControl.isDone` 控制**，不是由你的 `for` 循环控制；迭代时长到期后 `isDone` 变真，循环退出，框架记录 `startTime`/`stopTime`/`operations`。
- **你的 `@Benchmark` 方法被 `CompilerControl` 标记为强制内联**，所以方法体越大、分支越多，越容易把生成循环搞成巨型方法体，影响 C2 内联预算；正确做法是让 `@Benchmark` 方法保持短小，把准备逻辑放进 `@Setup`。
- **`invocationProlog` 只在 `Level.Invocation` 或状态仲裁需要时才显著开销**；默认 `Trial`/`Iteration` 级别的 fixture 不在每次调用里执行。

![注解处理器与生成循环](./img/jmh-generated-loop-sketch.svg)

<p style="text-align: center;">图 3. 注解处理器生成测试外壳：读上方看 `@Benchmark` 如何变成 `_jmhType` / `_jmhTest` 与计时循环，读左下看 `@State` 三作用域和 `@Setup/@TearDown` 三级别，读右下看 Blackhole 的五层防护与两种模式。</p>

### State Scopes

`@State` 决定状态对象在 worker 线程之间如何共享，选错会直接改变被测语义：

| 作用域 | 实例数量 | 典型用途 | 注意点 |
| :-- | :-- | :-- | :-- |
| `Scope.Benchmark` | 所有 worker 共享同一实例 | 只读数据、共享缓存、全局计数器 | 多线程写共享字段会引入竞争，基准测的就不再是目标逻辑 |
| `Scope.Thread` | 每个 worker 线程一份 | 线程本地缓冲区、伪共享对照、无锁数据结构 | 默认最安全，能避免无意共享 |
| `Scope.Group` | 同一 `@Group` 内共享一份 | 生产者—消费者、读写线程协作 | 需要配合 `@Group` 和 `@GroupThreads` 使用 |

`@Setup` / `@TearDown` 的 `Level` 决定执行频率：

- `Level.Trial`（默认）：每个 fork 一次，适合建线程池、加载大文件、填充百万级数组；
- `Level.Iteration`：每轮迭代一次，适合重置计数器、清空每轮状态；
- `Level.Invocation`：每次 `@Benchmark` 调用前后各执行一次。Javadoc 明确警告这是“HERE BE DRAGONS”：需要给每次调用插时间戳、做状态同步仲裁，只适合单次调用超过 1ms 的场景，而且可能引入 coordinated omission 类偏差。

另外，**`@Setup` 和 `@TearDown` 可能由不同线程执行**（尤其在共享状态场景下），不要把“Setup 线程的 ThreadLocal 值”当成 TearDown 能读到的资源；需要跨阶段共享的资源应放在 `@State` 字段或受控的并发容器里。

### Blackhole

`Blackhole` 是 JMH 阻止 JIT 删除“看似无用计算”的核心工具，1.37 的实现不是简单的 `volatile` 字段，而是多层防护：

1. **继承层级 + 布尔填充字段**：`BlackholeL0` → `BlackholeL1` → ... → `Blackhole` 多层继承，并用 `volatile boolean` 填充隔离伪共享；
2. **volatile tombstone 比较**：`consume` 里把输入值与一个永不匹配的 tombstone 比较，形成 JIT 无法证明恒假的分支；
3. **两个不同的 tombstone 做位运算**：避免编译器把比较折叠掉；
4. **禁止内联**：`@CompilerControl(CompilerControl.Mode.DONT_INLINE)` 阻止跨过程优化把副作用吸收掉；
5. **对象用弱引用保留**：`consume(Object)` 把对象放进弱引用表，定期 `evaporate()`，既防止 DCE，又不阻止 GC。

使用要点：

- `void` 方法若内部产生中间结果，显式 `blackhole.consume(result)`；
- 数组不要只 `consume(array)`，C2 可能只保留数组引用而删掉内部计算，需要逐元素消费或消费长度 + 关键元素；
- 不要把 `Blackhole` 当业务参数传进被测对象（会改变对象布局和内联行为）；
- **模式选择**：1.37 默认 `jmh.blackhole.autoDetect=true`，`CompilerHints` 检测到当前 JDK 支持编译器 blackhole 时选 `COMPILER`，由框架给子 JVM 自动加 `-XX:+UnlockDiagnosticVMOptions -XX:+UnlockExperimentalVMOptions -DcompilerBlackholesEnabled=true`；不支持时回退 `FULL_DONTINLINE`。需要排查 Blackhole 本身时可显式 `-Djmh.blackhole.mode=FULL_DONTINLINE` 或 `-Djmh.blackhole.mode=COMPILER`（后者在当前 VM 不支持时会直接报错）。

## Measurement Modes and Statistics

### Four Modes

`@BenchmarkMode` 决定生成哪套循环与结果类型：

- **Throughput（`thrpt`）**：时间驱动循环，持续调用被测方法并累计 `operations`，输出 `ops/time`。适合比较吞吐能力；多线程模式下所有 worker 的总操作数汇总后除以迭代时间。
- **AverageTime（`avgt`）**：同样时间驱动循环，用总耗时除以总操作数得到单次平均耗时（`time/op`）。适合单次耗时稳定、关注平均值的场景；它**不能代表尾延迟**，因为平均值会把长尾平均掉。
- **SampleTime（`sample`）**：时间驱动循环，但只对“随机采样命中”的调用记录前后 `nanoTime()`，样本进入 `SampleBuffer`，输出均值以及 p50/p90/p99/p99.9/p99.99 等分位数。适合关注尾延迟；要理解它可能漏掉采样窗口之外的停顿（近似 coordinated omission），而且分桶是近似的。
- **SingleShotTime（`ss`）**：只调用一次被测方法并计时，不做时间驱动循环。适合冷启动、一次性初始化、类加载等“一次就结束”的操作；默认预热轮数变为 0、测量轮数变为 1，通常需要自己显式增加预热轮数和 fork 数。

![四种模式与统计口径](./img/jmh-modes-statistics-sketch.svg)

<p style="text-align: center;">图 4. 四种测量模式与统计口径：读上半部分对比 Throughput / AverageTime / SampleTime / SingleShotTime 的循环与用途，读左下看 SampleTime 的几何抽样与 SampleBuffer 分桶，读右下看 Score 与 ±(99.9%) 置信区间怎么读。</p>

### SampleTime Internals

`SampleTime` 的生成循环里有一个很容易被忽略的细节：

```java
int targetSamples = (int) (control.getDuration(TimeUnit.MILLISECONDS) * 20);
...
rnd = (rnd * 1664525 + 1013904223);
boolean sample = (rnd & rndMask) == 0;
if (sample) time = System.nanoTime();
// 调用被测方法
if (sample) {
    buffer.add((System.nanoTime() - time) / opsPerInv);
    if (currentStride++ > targetSamples) {
        buffer.half();
        currentStride = 0;
        rndMask = (rndMask << 1) + 1;
    }
}
```

- `targetSamples = 迭代时长(ms) × 20`，即每毫秒最多保留约 20 个样本；
- 用线性同余发生器（LCG）和掩码做几何抽样，`rndMask` 每左移一位，采样概率减半；
- 超过目标样本数时 `buffer.half()` 把所有桶计数减半、`rndMask` 收紧，保证内存有界；
- `SampleBuffer` 用 `PRECISION_BITS = 10` 的桶近似记录纳秒样本，最终 `getStatistics()` 转成 `MultisetStatistics` 计算分位数——所以 SampleTime 的 p99 是**直方图近似值**，不是逐样本全量保存的精确排序值。

### Reading Results

JMH 的文本结果里常见一行：

```text
MyBenchmark.sum  thrpt  5  123.456 ± 4.321  ops/us
```

- **Score**：跨 measurement 迭代（以及跨 fork）聚合后的主值；`Throughput` 是各迭代速率的聚合，`AverageTime` 是各迭代平均耗时的聚合，具体聚合策略由 `Result` 的 `AggregationPolicy` 决定；
- **±(99.9%)**：`Result.getConfidenceIntervalAt(0.999)` 算出的置信区间，底层假设样本近似正态分布；迭代数少、存在离群点时这个区间会过于乐观，必须结合原始迭代输出（`-v EXTRA`）判断；
- **`[Score Error]`**：CSV/XSV 里的误差列同样来自 99.9% 置信区间；
- **分位数**：`SampleTime` 额外输出 `p0.00`、`p50`、`p90`、`p95`、`p99`、`p99.9`、`p99.99` 等衍生结果，不要把不同模式的分位数混着比较。

## Benchmark Design

### A Correct Template

下面这个模板把常见错误都避开了：

```java
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 5, time = 1, timeUnit = TimeUnit.SECONDS)
@Measurement(iterations = 5, time = 1, timeUnit = TimeUnit.SECONDS)
@Fork(2)
@State(Scope.Benchmark)
public class MyBenchmark {

    @Param({"100", "1000", "10000"})
    private int size;

    private int[] data;

    @Setup(Level.Trial)
    public void setup() {
        data = new int[size];
        for (int i = 0; i < size; i++) {
            data[i] = i;
        }
    }

    @Benchmark
    public long sum() {
        long s = 0;
        for (int v : data) {
            s += v;
        }
        return s;
    }
}
```

运行：

```bash
mvn clean package
java -jar target/benchmarks.jar MyBenchmark.sum
java -jar target/benchmarks.jar MyBenchmark.sum -p size=1000 -f 2 -wi 5 -i 5
```

要点：

- 输入数据放在 `@State` + `@Setup(Level.Trial)` 里，**不要在 `@Benchmark` 方法里现场构造数据**；
- 多组参数用 `@Param` 扫描，而不是写多个几乎一样的类；
- 需要读文件、建线程池、加载类库时放 `Setup(Level.Trial)`，并在 `TearDown` 里关闭；
- `@Benchmark` 方法尽量短、无分支、无额外分配，否则生成循环的内联会受影响；
- 用 `@Fork` 固定数量（通常 2~5），不要只看一次运行的结果；
- 每个基准只测一个假设，不要把多个操作塞进同一个方法里再除。

### Common Pitfalls

| 反模式 | 后果 | 正确做法 |
| :-- | :-- | :-- |
| 直接 `System.nanoTime()` 包 `for` 循环 | 测到冷启动或被 JIT 改写后的残留 | 用 JMH fork + warmup + 生成循环 |
| 计算结果没人用 | C2 做 DCE，耗时接近 0 | 返回结果或显式 `Blackhole.consume` |
| `@Benchmark` 里 `new` 大对象且对象不逃逸 | 逃逸分析做标量替换，分配消失 | 要测分配就阻止标量替换，或测真实逃逸路径并观察 GC 分配速率 |
| 多线程共享 `Scope.Benchmark` 的可变字段 | 竞争/伪共享混入测量，结果不可解释 | 用 `Scope.Thread` 或 `@Group`，或明确把竞争当作被测目标 |
| 用 AverageTime 推 P99 | 均值掩盖长尾，结论错误 | 尾延迟用 `SampleTime`，关注 `p99`/`p99.9` |
| 用 `@Fork(0)` 跑正式结果 | JIT、堆、JVM 参数全被污染 | 正式测试保持独立 fork，`@Fork(0)` 只用于调试 |
| 在共享 CI/开发机上测正式数据 | 噪声、降频、GC、其他进程抢占 | 固定 CPU 绑定/隔离核，记录环境，报告置信区间 |
| 一个 `@Benchmark` 方法里跑多种参数 | 参数间共享 JIT profile，互相内联污染 | 用 `@Param` 生成独立基准，让 Runner 按参数 fork |
| 只跑一次就下结论 | 单点噪声被当成差异 | 多 fork、多迭代，看置信区间与分布 |
| 拿 JMH 做服务级压测 | 负载模型、连接池、网络时序都不对 | JMH 测方法，服务压测用专业压测工具（wrk/JMeter/Gatling 等） |

## JMH and Other Tools

JMH 不是性能诊断的万能工具，它只回答“**这段代码在开发期受控环境里大概多快**”。线上问题需要另一类工具：

| 工具 | 解决的问题 | 数据来源 | 典型开销 | 适用阶段 |
| :-- | :-- | :-- | :-- | :-- |
| **JMH** | 方法/算法/数据结构有多快，改一行代码有没有收益 | 生成测试外壳 + 多轮迭代统计 | 运行时间长，但不影响业务进程 | 开发期、选型、回归基准 |
| **JFR** | 线上为什么慢：GC 停顿、锁竞争、IO、分配热点、方法采样栈 | JVM 内置事件流（`jdk.ExecutionSample`、`jdk.ObjectAllocationSample` 等） | 低开销（通常 <1%），可长期开启 | 生产环境、故障复盘 |
| **async-profiler** | CPU 热点、分配、锁、perf 事件火焰图 | 采样（perf/ctimer），支持 Java 栈与 native 栈 | 低开销，需加载 agent | 测试/预发/生产诊断 |
| **Arthas** | 线上方法耗时、参数/返回值、调用栈、类加载 | 字节码增强 + 诊断命令 | 按命令而定，`trace` 有增强开销 | 测试/预发/线上排查 |

选择顺序可以记成：

1. **线上变慢**：先 JFR 看 GC/锁/IO/分配，再用 async-profiler 看 CPU 火焰图，Arthas 做单方法追踪；
2. **怀疑某个热点方法**：先从 JFR/火焰图定位方法，再回开发期写 JMH 微基准做对照优化；
3. **优化后验证**：JMH 跑 before/after，多 fork 多迭代看置信区间；
4. **服务端整体容量**：用压测工具而不是 JMH。

![工具选择与工作流](./img/jmh-decision-guide-sketch.svg)

<p style="text-align: center;">图 5. 工具选择与 JMH 标准工作流：读上方看 JMH / JFR / async-profiler 的分工，读中间看写基准到报结果五步，读底部看常用命令与六个把结论跑废的反模式。</p>

### Official Benchmarks in OpenJDK

OpenJDK 源码的 `test/micro/` 目录下自带一批官方微基准（如 `org.openjdk.bench.java.util.*`、`java.lang.*` 等），构建 microbenchmark 镜像后会产出 `micro/benchmarks.jar`，可以直接：

```bash
java -jar /path/to/test-image/micro/benchmarks.jar -l | head
java -jar /path/to/test-image/micro/benchmarks.jar org.openjdk.bench.java.util.HashMapBench
```

这些基准本身也是 JMH 使用方法的最佳样例：看它们如何组织 `@State`、如何用 `@Setup` 准备数据、如何用 `Blackhole` 防止 DCE、如何用 `@Param` 扫描规模，比读零散教程更有价值。

## Practical Checklist

- [ ] 基准类只测一个假设，方法体短小，输入在 `@Setup(Level.Trial)` 准备；
- [ ] 用 `@Param` 扫参数，不要手动复制多个近乎相同的基准类；
- [ ] 结果被返回或 `Blackhole.consume`，数组逐元素处理；
- [ ] `@State` 作用域与线程数匹配，明确是否测共享竞争；
- [ ] 正式结果不跑 `@Fork(0)`，默认或显式 `@Fork(2~5)`；
- [ ] 先 `-f 1 -wi 2 -i 2 -w 1s -r 1s` 做烟雾测试，再跑正式参数；
- [ ] `-v EXTRA` 检查预热末轮与测量轮是否收敛，未收敛就加 `@Warmup`；
- [ ] 报告带 JMH 版本、JDK 版本、CPU/核数、fork 数、warmup/measurement 配置；
- [ ] 尾延迟用 `SampleTime`，不拿 `AverageTime` 冒充 P99；
- [ ] 线上诊断用 JFR / async-profiler / Arthas，不用 JMH 代替线上观测。

## Links

- [JVM](/docs/CS/Java/JDK/JVM/JVM.md)
- [JIT](/docs/CS/Java/JDK/JVM/JIT.md)
- [C2](/docs/CS/Java/JDK/JVM/c2.md)
- [GC](/docs/CS/Java/JDK/JVM/GC/GC.md)
- [Serviceability](/docs/CS/Java/JDK/JVM/Serviceability.md)
- [JMH Samples](https://github.com/openjdk/jmh/tree/1.37/jmh-samples/src/main/java/org/openjdk/jmh/samples)

## References

- [OpenJDK JMH 1.37](https://github.com/openjdk/jmh/tree/1.37)
- [JMH 官方 Samples（1.37）](https://github.com/openjdk/jmh/tree/1.37/jmh-samples/src/main/java/org/openjdk/jmh/samples)
- [Defaults.java（JMH 1.37）](https://github.com/openjdk/jmh/blob/1.37/jmh-core/src/main/java/org/openjdk/jmh/runner/Defaults.java)
- [Runner.java（JMH 1.37）](https://github.com/openjdk/jmh/blob/1.37/jmh-core/src/main/java/org/openjdk/jmh/runner/Runner.java)
- [ForkedMain.java（JMH 1.37）](https://github.com/openjdk/jmh/blob/1.37/jmh-core/src/main/java/org/openjdk/jmh/runner/ForkedMain.java)
- [BenchmarkHandler.java（JMH 1.37）](https://github.com/openjdk/jmh/blob/1.37/jmh-core/src/main/java/org/openjdk/jmh/runner/BenchmarkHandler.java)
- [BenchmarkGenerator.java（JMH 1.37）](https://github.com/openjdk/jmh/blob/1.37/jmh-core/src/main/java/org/openjdk/jmh/generators/core/BenchmarkGenerator.java)
- [Blackhole.java（JMH 1.37）](https://github.com/openjdk/jmh/blob/1.37/jmh-core/src/main/java/org/openjdk/jmh/infra/Blackhole.java)
- [SampleBuffer.java（JMH 1.37）](https://github.com/openjdk/jmh/blob/1.37/jmh-core/src/main/java/org/openjdk/jmh/util/SampleBuffer.java)
- [Result.java（JMH 1.37）](https://github.com/openjdk/jmh/blob/1.37/jmh-core/src/main/java/org/openjdk/jmh/results/Result.java)
- [Scope.java（JMH 1.37）](https://github.com/openjdk/jmh/blob/1.37/jmh-core/src/main/java/org/openjdk/jmh/annotations/Scope.java)
- [Level.java（JMH 1.37）](https://github.com/openjdk/jmh/blob/1.37/jmh-core/src/main/java/org/openjdk/jmh/annotations/Level.java)
- [Mode.java（JMH 1.37）](https://github.com/openjdk/jmh/blob/1.37/jmh-core/src/main/java/org/openjdk/jmh/annotations/Mode.java)
