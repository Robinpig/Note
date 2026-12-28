## Introduction

`java.util.stream` 是 JDK 8 引入的流式计算层（[JSR 335](https://jcp.org/en/jsr/detail?id=335) 的 Lambda 项目一系，最终随 JDK 8 发布）。它和 `Collection` 的分工只有一句话：**集合负责存储与遍历，Stream 负责把「对一批数据的计算」描述成一条可以顺序或并行执行的流水线**。

一条流式调用在运行时由三段构成：

- **数据源（Source）**：一个 `Spliterator`，或者一个按需生成 `Spliterator` 的 `Supplier`；`Collection.stream()` / `parallelStream()` 的默认实现就是 `StreamSupport.stream(spliterator(), false/true)`。
- **中间操作（Intermediate Operation）**：每个操作只是向管道链尾追加一个 stage 对象，记录「怎么处理元素」（`Sink` 工厂）和「改写了哪些特征」（`StreamOpFlag`），**不会遍历任何元素**。
- **终止操作（Terminal Operation）**：调用 `evaluate(...)`，此时才一次性把中间各 stage 的 `Sink` 从后往前套成一条链，把源 `Spliterator` 里的元素推过去；并行流则换成把 `Spliterator` 递归切分、交给 `ForkJoinPool` 的任务。

因此 `Stream` 有三条与集合截然不同的行为契约，读源码时先记住它们：

| 契约 | 含义 | 源码里的落点 |
| :-- | :-- | :-- |
| 不存储、不修改源 | 元素来自源 `Spliterator`，中间操作只把结果写进下游 | 源字段在 `AbstractPipeline` 的 head stage 上 |
| 惰性求值 | 中间操作只建 stage，终止操作才触发遍历 | `AbstractPipeline` 构造函数；`evaluate(...)` |
| 一次性消费 | 一个 `Stream` 只能消费一次，复用抛 `IllegalStateException` | `linkedOrConsumed` 标志 |

<div style="text-align: center;">

![Stream 流水线：源 Spliterator → Head → 中间 stage 链 → 终止操作，求值前只建链](./img/stream-pipeline-sketch.svg)

</div>

<p style="text-align: center;">图 1. Stream 流水线：源 Spliterator → Head → 中间 stage 链 → 终止操作：上半是链式调用与 stage 对象的对应，下半是终止操作时从右往左 wrap 出的 Sink 链。</p>


## Pipeline as Linked Stages

整个 `java.util.stream` 包的骨架是抽象类 `AbstractPipeline<E_IN, E_OUT, S>`。它有三个角色：`ReferencePipeline` 实现引用类型 `Stream<T>`，`IntPipeline` / `LongPipeline` / `DoublePipeline` 实现三种原始类型流；每个具体 stage 又是这三个类的内部子类 `Head` / `StatelessOp` / `StatefulOp`。

stage 之间用双向链表串起来：`sourceStage` 指回头节点（源站），`previousStage` 指向上游，`nextStage` 指向下游。`depth` 是当前 stage 到「本段起点」（顺序流是源，并行流是上一个有状态操作）之间的步数，后面做并行切分和 Sink 套链都靠它判断边界。

```java
abstract class AbstractPipeline<E_IN, E_OUT, S extends BaseStream<E_OUT, S>>
        extends PipelineHelper<E_OUT> implements BaseStream<E_OUT, S> {
    private static final String MSG_STREAM_LINKED = "stream has already been operated upon or closed";
    private static final String MSG_CONSUMED = "source already consumed or closed";

    @SuppressWarnings("rawtypes")
    private final AbstractPipeline sourceStage;

    @SuppressWarnings("rawtypes")
    protected final AbstractPipeline previousStage;

    protected final int sourceOrOpFlags;

    @SuppressWarnings("rawtypes")
    private AbstractPipeline nextStage;

    private int depth;

    private int combinedFlags;

    private Spliterator<?> sourceSpliterator;

    private Supplier<? extends Spliterator<?>> sourceSupplier;

    private boolean linkedOrConsumed;

    private Runnable sourceCloseAction;

    private boolean parallel;
```

新增一个中间 stage 时，构造函数做三件事：给上游打上 `linkedOrConsumed = true`（上游流对象从此作废）、串好双向指针、把新 stage 的 `opFlags` 与上游的 `combinedFlags` 合并、`depth` 加一。`sourceStage` 从上游继承，所以任意 stage 都能一步找回源。

```java
AbstractPipeline(AbstractPipeline<?, E_IN, ?> previousStage, int opFlags) {
    if (previousStage.linkedOrConsumed)
        throw new IllegalStateException(MSG_STREAM_LINKED);
    previousStage.linkedOrConsumed = true;
    previousStage.nextStage = this;

    this.previousStage = previousStage;
    this.sourceOrOpFlags = opFlags & StreamOpFlag.OP_MASK;
    this.combinedFlags = StreamOpFlag.combineOpFlags(opFlags, previousStage.combinedFlags);
    this.sourceStage = previousStage.sourceStage;
    this.depth = previousStage.depth + 1;
}
```

这段代码同时解释了两件常被误解的事：

- **流不能被复用**：`stream.filter(...)` 这个调用会让原来的 `stream` 对象 `linkedOrConsumed` 置真，之后再对原对象做任何中间/终止操作都抛 `"stream has already been operated upon or closed"`。
- **并行与否记在 head 上**：`isParallel()` 读的是 `sourceStage.parallel`，所以 `stream.parallel()` 只是把源站的布尔开关置上，并不真的启动线程。

## From Operation to Stage

以 `ReferencePipeline.filter` 和 `map` 为例。每个中间操作返回的都是一个 `StatelessOp` 匿名子类：它只重写 `opWrapSink(int flags, Sink downstream)`，等终止操作来调用时才把「这段逻辑」包成一个 `Sink`。`filter` 声明 `NOT_SIZED`（过滤后元素个数不再可知），并把下游 `begin` 的 size 改为 `-1`；`map` 声明 `NOT_SORTED | NOT_DISTINCT`。

```java
public final Stream<P_OUT> filter(Predicate<? super P_OUT> predicate) {
    Objects.requireNonNull(predicate);
    return new StatelessOp<>(this, StreamShape.REFERENCE,
            StreamOpFlag.NOT_SIZED) {
        @Override
        Sink<P_OUT> opWrapSink(int flags, Sink<P_OUT> sink) {
            return new Sink.ChainedReference<>(sink) {
                @Override
                public void begin(long size) {
                    downstream.begin(-1);
                }

                @Override
                public void accept(P_OUT u) {
                    if (predicate.test(u))
                        downstream.accept(u);
                }
            };
        }
    };
}
```

```java
public final <R> Stream<R> map(Function<? super P_OUT, ? extends R> mapper) {
    Objects.requireNonNull(mapper);
    return new StatelessOp<>(this, StreamShape.REFERENCE,
            StreamOpFlag.NOT_SORTED | StreamOpFlag.NOT_DISTINCT) {
        @Override
        Sink<P_OUT> opWrapSink(int flags, Sink<R> sink) {
            return new Sink.ChainedReference<>(sink) {
                @Override
                public void accept(P_OUT u) {
                    downstream.accept(mapper.apply(u));
                }
            };
        }
    };
}
```

到这里还没有执行任何用户函数。`mapToInt` 的特别之处是它返回 `new IntPipeline.StatelessOp<>(...)`，把一个引用流 stage 接进了原始类型管道；`IntPipeline` / `LongPipeline` / `DoublePipeline` 各自维护一条 `StreamShape.INT_VALUE/LONG_VALUE/DOUBLE_VALUE` 的 stage 链，直到 `boxed()` 才回到引用流。

### Head, StatelessOp, StatefulOp

`ReferencePipeline` 尾部（其余三种 shape 同构）定义了三种 stage：

- `Head<E_IN, E_OUT>`：源站，`opWrapSink` 直接抛 `UnsupportedOperationException`（源不包 Sink，源负责喂元素）。它还特化了两条捷径：顺序的 `forEach` / `forEachOrdered` 不走 Sink 链，直接 `sourceStageSpliterator().forEachRemaining(action)`。
- `StatelessOp`：`opIsStateful()` 返回 `false`；每个元素独立处理，不跨元素保存状态。
- `StatefulOp`：`opIsStateful()` 返回 `true`；必须实现 `opEvaluateParallel(...)`，声明 `sorted` / `distinct` / `limit` / `skip` 等操作在并行时如何切段求值。

`distinct` / `sorted` / `limit` / `skip` / `takeWhile` / `dropWhile` 都不在 `ReferencePipeline` 里写逻辑，而是交给专门的 op 类：`DistinctOps.makeRef`、`SortedOps.makeRef`、`SliceOps.makeRef`、`WhileOps`。以 `limit` 为例，`SliceOps.makeRef(upstream, skip, limit)` 返回带 `IS_SHORT_CIRCUIT` 标志的 `StatefulOp`，并把 `skip + limit` 算成 `sliceFence`，给源 `Spliterator` 套一层 `SliceSpliterator`。

## Sink Chain Assembly

### Sink Interface

`Sink` 是内部接口，是「沿着 stage 传递元素」的载体：它继承 `Consumer`，另加三个生命周期/控制方法和一个原始类型重载族。

```java
interface Sink<T> extends Consumer<T> {
    default void begin(long size) {}

    default void end() {}

    default boolean cancellationRequested() {
        return false;
    }

    default void accept(int value) {
        throw new IllegalStateException("called wrong accept method");
    }
    // accept(long) / accept(double) 同构
```

`begin(long size)` 在遍历开始前调用，告诉下游本次要推多少元素（未知传 `-1`）；`end()` 通知全部元素已推完，有状态 Sink 在这时把缓存吐给下游；`cancellationRequested()` 是短路信号，由最下游的短路操作（`anyMatch`、`findFirst`、`limit` 等）向上游传递。`ChainedReference<T, E_OUT>` 提供默认透传：

```java
abstract static class ChainedReference<T, E_OUT> implements Sink<T> {
    protected final Sink<? super E_OUT> downstream;

    public ChainedReference(Sink<? super E_OUT> downstream) {
        this.downstream = Objects.requireNonNull(downstream);
    }

    @Override
    public void begin(long size) {
        downstream.begin(size);
    }

    @Override
    public void end() {
        downstream.end();
    }

    @Override
    public boolean cancellationRequested() {
        return downstream.cancellationRequested();
    }
}
```

`Sink.OfInt` / `OfLong` / `OfDouble` 是原始类型特化：它们同时实现 `IntConsumer` 等接口，并把装箱版本的 `accept(Integer)` 重抽象回到 `accept(int)`，在 `Tripwire.ENABLED` 时对走错重载的调用报警。

### wrapSink: Chaining from Right to Left

终止操作调用 `wrapSink(terminalSink)`，`AbstractPipeline` 从当前 stage 沿 `previousStage` 往回走到本段第一个 stage（`depth > 0` 为止），依次调用每个 stage 的 `opWrapSink(previousStage.combinedFlags, sink)`，于是终端 Sink 变成最下游，源一端的 Sink 是最外层。

```java
final <P_IN, S extends Sink<E_OUT>> S wrapAndCopyInto(S sink, Spliterator<P_IN> spliterator) {
    copyInto(wrapSink(Objects.requireNonNull(sink)), spliterator);
    return sink;
}

final <P_IN> void copyInto(Sink<P_IN> wrappedSink, Spliterator<P_IN> spliterator) {
    Objects.requireNonNull(wrappedSink);

    if (!StreamOpFlag.SHORT_CIRCUIT.isKnown(getStreamAndOpFlags())) {
        wrappedSink.begin(spliterator.getExactSizeIfKnown());
        spliterator.forEachRemaining(wrappedSink);
        wrappedSink.end();
    }
    else {
        copyIntoWithCancel(wrappedSink, spliterator);
    }
}

final <P_IN> boolean copyIntoWithCancel(Sink<P_IN> wrappedSink, Spliterator<P_IN> spliterator) {
    @SuppressWarnings("rawtypes")
    AbstractPipeline p = AbstractPipeline.this;
    while (p.depth > 0) {
        p = p.previousStage;
    }

    wrappedSink.begin(spliterator.getExactSizeIfKnown());
    boolean cancelled = p.forEachWithCancel(spliterator, wrappedSink);
    wrappedSink.end();
    return cancelled;
}
```

`copyInto` 是顺序执行的发动机：没有短路操作时，直接 `spliterator.forEachRemaining(wrappedSink)`，每个元素穿过整条 Sink 链；有短路操作时换成 `forEachWithCancel`，每推一个元素前检查 `cancellationRequested()`。

```java
final <P_IN> Sink<P_IN> wrapSink(Sink<E_OUT> sink) {
    Objects.requireNonNull(sink);

    for ( @SuppressWarnings("rawtypes") AbstractPipeline p=AbstractPipeline.this; p.depth > 0; p=p.previousStage) {
        sink = p.opWrapSink(p.previousStage.combinedFlags, sink);
    }
    return (Sink<P_IN>) sink;
}
```

注意 `opWrapSink` 收到的 `flags` 是本 stage 上游的 `combinedFlags`：有状态操作（如 `sorted`）要看上游是否已经排序，才能决定并行归并时用哪种合并策略。

## Operation Flags

`StreamOpFlag` 把「流有哪些特征」压缩进一个 `int`。设计是**每个标志占两位**：一位表示「被打上（set）」，一位表示「被清掉（clear）」，两位都不置则代表**沿袭（preserve）**；因此一个中间操作只需要声明自己注入或清除了哪些特征，没声明的自动透传。枚举值的位置与 `Spliterator` 常量严格对齐（`Spliterator.DISTINCT = 1`、`SORTED = 4`、`ORDERED = 0x10`、`SIZED = 0x40`、`SUBSIZED = 0x4000` 等），`StreamOpFlag` 里每个 flag 的 `position` 乘 2 得到位偏移。

```java
DISTINCT(0,
         set(Type.SPLITERATOR).set(Type.STREAM).setAndClear(Type.OP)),

SORTED(1,
       set(Type.SPLITERATOR).set(Type.STREAM).setAndClear(Type.OP)),

ORDERED(2,
        set(Type.SPLITERATOR).set(Type.STREAM).setAndClear(Type.OP).clear(Type.TERMINAL_OP)
                .clear(Type.UPSTREAM_TERMINAL_OP)),

SIZED(3,
      set(Type.SPLITERATOR).set(Type.STREAM).clear(Type.OP)),
```

与之配套的两个变换：`combineOpFlags(newFlags, prevCombined)` 把新操作对每个特征的「设置/清除/保留」覆盖到累计值上；`toStreamFlags(combined)` 把「两位编码」还原成普通的标志位集合供查询（`isKnown`、`isKnown(StreamOpFlag)`）。

```java
static int combineOpFlags(int newStreamOrOpFlags, int prevCombOpFlags) {
    // 0x01 or 0x10 nibbles are transformed to 0x11
    // 0x00 nibbles remain unchanged
    // Then all the bits are flipped
    // Then the result is logically or'ed with the operation flags.
    return (prevCombOpFlags & StreamOpFlag.getMask(newStreamOrOpFlags)) | newStreamOrOpFlags;
}

static int toStreamFlags(int combOpFlags) {
    // By flipping the nibbles 0x11 become 0x00 and 0x01 become 0x10
    // Shift left 1 to restore set flags and mask off anything other than the set flags
    return ((~combOpFlags) >> 1) & FLAG_MASK_IS & combOpFlags;
}
```

这些标志不是装饰，它们直接决定执行路径：

- `SIZED` 为真且 `size >= 0` 时，`Nodes.collect` 预分配数组并行填充（见后文），`count()` 可以直接返回 `exactOutputSizeIfKnown`，不遍历元素。
- `SHORT_CIRCUIT` 为真时，`copyInto` 与平行任务改走可取消路径。
- `ORDERED` 为假时，`collect` 允许并发容器快路径，`forEach` 可用任意顺序。
- `SUBSIZED` 是并行切分能按已知大小派发的前提，`Nodes.collect` 与 `SliceOps` 都会显式检查它。

## Stateful Operations and Parallel Slicing

顺序流里所有 stage 共用一套 Sink 链，有状态操作只是在 `opWrapSink` 里返回一个带缓存的 Sink（例如 `sorted` 用一个 `Node` 收集全部元素，在 `end()` 时排序再推给下游）。并行流不能这样：多个线程同时推元素给同一个有状态 Sink 会破坏语义，所以有状态操作是并行管道的**分段屏障**。

`AbstractPipeline.sourceSpliterator(...)` 在并行且链上有有状态操作时，会从头到尾扫一遍 stage：遇到第一个 `opIsStateful()` 的 stage，就把它之前的链**先并行算完**，用 `opEvaluateParallelLazy(u, spliterator)` 生成一个「结果已经是有状态操作输出」的新 `Spliterator`，然后把 `depth` 归零、重新计算累计标志，继续往后的 stage。同时，若该有状态 stage 自带短路标志（如 `limit`），它会把这个标志从后续段的标志里清掉，避免后面误走取消路径。

```java
if (isParallel() && hasAnyStateful()) {
    // Adapt the source spliterator, evaluating each stateful op
    // in the pipeline up to and including this pipeline stage.
    // The depth and flags of each pipeline stage are adjusted accordingly.
    int depth = 1;
    for (@SuppressWarnings("rawtypes") AbstractPipeline u = sourceStage, p = sourceStage.nextStage, e = this;
         u != e;
         u = p, p = p.nextStage) {

        int thisOpFlags = p.sourceOrOpFlags;
        if (p.opIsStateful()) {
            depth = 0;

            if (StreamOpFlag.SHORT_CIRCUIT.isKnown(thisOpFlags)) {
                thisOpFlags = thisOpFlags & ~StreamOpFlag.IS_SHORT_CIRCUIT;
            }

            spliterator = p.opEvaluateParallelLazy(u, spliterator);

            thisOpFlags = spliterator.hasCharacteristics(Spliterator.SIZED)
                    ? (thisOpFlags & ~StreamOpFlag.NOT_SIZED) | StreamOpFlag.IS_SIZED
                    : (thisOpFlags & ~StreamOpFlag.IS_SIZED) | StreamOpFlag.NOT_SIZED;
        }
        p.depth = depth++;
        p.combinedFlags = StreamOpFlag.combineOpFlags(thisOpFlags, u.combinedFlags);
    }
}
```

判断「本段有没有有状态操作」与「整条链是否短路」的两个辅助方法同样遍历链表：

```java
protected final boolean hasAnyStateful() {
     var result = false;
     for (var u = sourceStage.nextStage;
          u != null && !(result = u.opIsStateful()) && u != this;
          u = u.nextStage) {
     }
     return result;
}

protected final boolean isShortCircuitingPipeline() {
    for (var u = sourceStage.nextStage; u != null; u = u.nextStage) {
        if (StreamOpFlag.SHORT_CIRCUIT.isKnown(u.combinedFlags))
            return true;
    }
    return false;
}
```

这解释了一个常见困惑：并行流上 `.limit(10)` 并不总是比顺序流快，因为 `limit` 是 `StatefulOp`，上游的全部计算必须先完成（`opEvaluateParallelLazy` 内部仍按分段并行），它并不会「像顺序流那样拿到 10 个就停」；只有在顺序流里 `limit` 才真正短路。

## Terminal Operations

所有终止操作最终都落到 `AbstractPipeline.evaluate(TerminalOp)`；`evaluate` 先检查并置位 `linkedOrConsumed`，然后按 `parallel` 分派到 `TerminalOp.evaluateSequential` 或 `evaluateParallel`，同时通过 `sourceSpliterator(terminalOp.getOpFlags())` 把源（或并行分段后的源）取出来。

```java
final <R> R evaluate(TerminalOp<E_OUT, R> terminalOp) {
    assert getOutputShape() == terminalOp.inputShape();
    if (linkedOrConsumed)
        throw new IllegalStateException(MSG_STREAM_LINKED);
    linkedOrConsumed = true;

    return isParallel()
           ? terminalOp.evaluateParallel(this, sourceSpliterator(terminalOp.getOpFlags()))
           : terminalOp.evaluateSequential(this, sourceSpliterator(terminalOp.getOpFlags()));
}
```

`TerminalOp` 按「结果怎么累计」分成几族：`ForEachOps`（无返回值，返回 `Void`）、`MatchOps` / `FindOps`（短路，借 `Sink.cancellationRequested`）、`ReduceOps`（带累加器）、`Nodes.collect`（把结果收集成数组）。它们在顺序路径上几乎都只是 `helper.wrapAndCopyInto(sink, spliterator)` 的不同 Sink；差异在并行路径的任务类。

### collect: Collector and the Two Paths

`ReferencePipeline.collect(Collector)` 有一个重要的优化分支：如果流是并行的，Collector 是 `CONCURRENT` 且（流无序或者 Collector 是 `UNORDERED`），就直接拿 `supplier.get()` 的单个容器，用 `forEach` 并发往里塞；否则退回 `ReduceOps.makeRef(collector)`，走分段归并。最后一步只在 Collector 不是 `IDENTITY_FINISH` 时才调 `finisher`。

```java
public <R, A> R collect(Collector<? super P_OUT, A, R> collector) {
    A container;
    if (isParallel()
            && (collector.characteristics().contains(Collector.Characteristics.CONCURRENT))
            && (!isOrdered() || collector.characteristics().contains(Collector.Characteristics.UNORDERED))) {
        container = collector.supplier().get();
        BiConsumer<A, ? super P_OUT> accumulator = collector.accumulator();
        forEach(u -> accumulator.accept(container, u));
    }
    else {
        container = evaluate(ReduceOps.makeRef(collector));
    }
    return collector.characteristics().contains(Collector.Characteristics.IDENTITY_FINISH)
           ? (R) container
           : collector.finisher().apply(container);
}
```

`ReduceOps.makeRef(Collector)` 把 Collector 的四个函数折叠进一个 `ReducingSink`（继承 `Box<I>` 存单个累加值）：`begin` 里 `state = supplier.get()`，`accept` 里 `accumulator.accept(state, t)`，`combine` 里 `state = combiner.apply(state, other.state)`。`UNORDERED` 特征会变成 `StreamOpFlag.NOT_ORDERED`，影响下游顺序约束。

```java
public static <T, I> TerminalOp<T, I>
makeRef(Collector<? super T, I, ?> collector) {
    Supplier<I> supplier = Objects.requireNonNull(collector).supplier();
    BiConsumer<I, ? super T> accumulator = collector.accumulator();
    BinaryOperator<I> combiner = collector.combiner();
    class ReducingSink extends Box<I>
            implements AccumulatingSink<T, I, ReducingSink> {
        @Override
        public void begin(long size) {
            state = supplier.get();
        }

        @Override
        public void accept(T t) {
            accumulator.accept(state, t);
        }

        @Override
        public void combine(ReducingSink other) {
            state = combiner.apply(state, other.state);
        }
    }
    return new ReduceOp<T, I, ReducingSink>(StreamShape.REFERENCE) {
        @Override
        public ReducingSink makeSink() {
            return new ReducingSink();
        }

        @Override
        public int getOpFlags() {
            return collector.characteristics().contains(Collector.Characteristics.UNORDERED)
                   ? StreamOpFlag.NOT_ORDERED
                   : 0;
        }
    };
}
```

`ReduceOp` 是 `reduce` / `collect` / `count` 的共用基类。顺序路径 `helper.wrapAndCopyInto(makeSink(), spliterator).get()`；并行路径创建 `ReduceTask` 并 `invoke()`，归并阶段由 `onCompletion` 把左右子任务的 `localResult` 依次 `combine`。

```java
public <P_IN> R evaluateSequential(PipelineHelper<T> helper,
                                   Spliterator<P_IN> spliterator) {
    return helper.wrapAndCopyInto(makeSink(), spliterator).get();
}

public <P_IN> R evaluateParallel(PipelineHelper<T> helper,
                                 Spliterator<P_IN> spliterator) {
    return new ReduceTask<>(this, helper, spliterator).invoke().get();
}
```

### toList / toArray / anyMatch / count

`toList()` 是 JDK 16 新增的 `Stream` 默认方法，`ReferencePipeline` 的实现是「先 `toArray()` 再让 `Collections` 内部工厂直接包一层不可变列表」：

```java
public List<P_OUT> toList() {
    return SharedSecrets.getJavaUtilCollectionAccess().listFromTrustedArrayNullsAllowed(this.toArray());
}
```

`toArray()` 走 `evaluateToArrayNode(generator)`：如果并行且最后一个 stage 是有状态操作，直接把 `depth` 置 0、跳过普通收集步骤，调该 stage 的 `opEvaluateParallel`；否则 `evaluate(sourceSpliterator(0), true, generator)`，并行时 `Nodes.collect` 产出 `Node` 再 `flatten` 成数组。它允许 `null` 元素，和 `Stream.toList()`「允许 null、不可变、随机访问」的契约一致。

短路终止操作 `anyMatch` / `allMatch` / `noneMatch` 用 `MatchOps.makeRef(predicate, MatchKind.ANY/ALL/NONE)`；`findFirst` / `findAny` 用 `FindOps.makeRef(true/false)`；`count()` 用 `ReduceOps.makeRefCounting()`，其 `evaluateSequential` / `evaluateParallel` 先看 `exactOutputSizeIfKnown`，已知就直接返回长度。

## Parallel Evaluation with CountedCompleter

并行流的执行框架是 `ForkJoinPool.commonPool()` 上的 `CountedCompleter` 子类。`AbstractTask` 是所有 `ReduceTask` / `CollectorTask` 的基类；`ForEachTask` 因为不需要汇总结果，单独实现了一个更精简的版本。

### AbstractTask: Splitting and Thresholds

`AbstractTask` 有三条关键规则：

1. **叶子目标大小**：`LEAF_TARGET = ForkJoinPool.getCommonPoolParallelism() << 2`，即默认按「并行度 × 4」过度切分，叶子任务约每核 4 个，用少量调度开销换负载均衡。如果当前线程属于别的 `ForkJoinPool`（例如自定义 pool 里调用 parallelStream），则用该 pool 的并行度计算。
2. **只在必要时切**：`compute()` 是循环而非递归：只要 `sizeEstimate > sizeThreshold` 且 `trySplit()` 成功，就建左右子任务，一个 `fork()` 出去，当前线程继续循环处理另一个，避免深递归。
3. **左右交替**：`forkRight` 每次取反，避免在源明显不均时总是让同一侧留在当前线程、另一侧排进队列。

```java
private static final int LEAF_TARGET = ForkJoinPool.getCommonPoolParallelism() << 2;

public static int getLeafTarget() {
    Thread t = Thread.currentThread();
    if (t instanceof ForkJoinWorkerThread) {
        return ((ForkJoinWorkerThread) t).getPool().getParallelism() << 2;
    }
    else {
        return LEAF_TARGET;
    }
}

public static long suggestTargetSize(long sizeEstimate) {
    long est = sizeEstimate / getLeafTarget();
    return est > 0L ? est : 1L;
}
```

```java
public void compute() {
    Spliterator<P_IN> rs = spliterator, ls; // right, left spliterators
    long sizeEstimate = rs.estimateSize();
    long sizeThreshold = getTargetSize(sizeEstimate);
    boolean forkRight = false;
    @SuppressWarnings("unchecked") K task = (K) this;
    while (sizeEstimate > sizeThreshold && (ls = rs.trySplit()) != null) {
        K leftChild, rightChild, taskToFork;
        task.leftChild  = leftChild = task.makeChild(ls);
        task.rightChild = rightChild = task.makeChild(rs);
        task.setPendingCount(1);
        if (forkRight) {
            forkRight = false;
            rs = ls;
            task = leftChild;
            taskToFork = rightChild;
        }
        else {
            forkRight = true;
            task = rightChild;
            taskToFork = leftChild;
        }
        taskToFork.fork();
        sizeEstimate = rs.estimateSize();
    }
    task.setLocalResult(task.doLeaf());
    task.tryComplete();
}
```

`ReduceTask` 实现 `doLeaf` 与 `onCompletion`：叶子把本段 `Spliterator` 通过 `helper.wrapAndCopyInto(op.makeSink(), spliterator)` 归约成 `AccumulatingSink`；内部节点在 `onCompletion` 里把左、右子结果 `combine` 起来。

```java
protected S doLeaf() {
    return helper.wrapAndCopyInto(op.makeSink(), spliterator);
}

public void onCompletion(CountedCompleter<?> caller) {
    if (!isLeaf()) {
        S leftResult = leftChild.getLocalResult();
        leftResult.combine(rightChild.getLocalResult());
        setLocalResult(leftResult);
    }
    super.onCompletion(caller);
}
```

### ForEachTask: A Cancellation-Aware Variant

`ForEachTask` 不保留子任务引用（`void` 结果不需要合并），所以它自己在 `compute()` 里循环切分、`fork()`、最后 `propagateCompletion()`。与 `AbstractTask` 最大的不同是多了一层短路检查：`isShortCircuit` 为真时，每次循环前看 `taskSink.cancellationRequested()`，下游说停就停，不再切分剩余部分；叶子调用 `helper.copyInto(taskSink, rightSplit)`，正是顺序路径里那个 `copyInto`。

```java
public void compute() {
    Spliterator<S> rightSplit = spliterator, leftSplit;
    long sizeEstimate = rightSplit.estimateSize(), sizeThreshold;
    if ((sizeThreshold = targetSize) == 0L)
        targetSize = sizeThreshold = AbstractTask.suggestTargetSize(sizeEstimate);
    boolean isShortCircuit = StreamOpFlag.SHORT_CIRCUIT.isKnown(helper.getStreamAndOpFlags());
    boolean forkRight = false;
    Sink<S> taskSink = sink;
    ForEachTask<S, T> task = this;
    while (!isShortCircuit || !taskSink.cancellationRequested()) {
        if (sizeEstimate <= sizeThreshold ||
            (leftSplit = rightSplit.trySplit()) == null) {
            task.helper.copyInto(taskSink, rightSplit);
            break;
        }
        ForEachTask<S, T> leftTask = new ForEachTask<>(task, leftSplit);
        task.addToPendingCount(1);
        ForEachTask<S, T> taskToFork;
        if (forkRight) {
            forkRight = false;
            rightSplit = leftSplit;
            taskToFork = task;
            task = leftTask;
        }
        else {
            forkRight = true;
            taskToFork = leftTask;
        }
        taskToFork.fork();
        sizeEstimate = rightSplit.estimateSize();
    }
    task.spliterator = null;
    task.propagateCompletion();
}
```

### Nodes.collect: Preallocated Array or Concatenation Tree

并行流的中间「收集成 `Node`」由 `Nodes.collect` 完成。它先看 `exactOutputSizeIfKnown`（只有 `SIZED` 且上游 size 已知时才非负）与源 `Spliterator` 的 `SUBSIZED` 特征：两者都满足，就预先 `generator.apply((int) size)` 开辟数组，让 `SizedCollectorTask` 的叶子把元素**按各自偏移并发写进同一数组**，没有归并成本；否则用 `CollectorTask` 生成 `ConcNode` 拼接树（形状与切分树一致），最后需要时再 `flatten`。

```java
public static <P_IN, P_OUT> Node<P_OUT> collect(PipelineHelper<P_OUT> helper,
                                                Spliterator<P_IN> spliterator,
                                                boolean flattenTree,
                                                IntFunction<P_OUT[]> generator) {
    long size = helper.exactOutputSizeIfKnown(spliterator);
    if (size >= 0 && spliterator.hasCharacteristics(Spliterator.SUBSIZED)) {
        if (size >= MAX_ARRAY_SIZE)
            throw new IllegalArgumentException(BAD_SIZE);
        P_OUT[] array = generator.apply((int) size);
        new SizedCollectorTask.OfRef<>(spliterator, helper, array).invoke();
        return node(array);
    } else {
        Node<P_OUT> node = new CollectorTask.OfRef<>(helper, generator, spliterator).invoke();
        return flattenTree ? flatten(node, generator) : node;
    }
}
```

<div style="text-align: center;">

![并行求值：CountedCompleter 任务如何切分 Spliterator，叶子结果再按树合并](./img/stream-parallel-task-sketch.svg)

</div>

<p style="text-align: center;">图 2. 并行求值：CountedCompleter 任务如何切分 Spliterator，叶子结果再按树合并：左侧是 compute 循环的左右交替 fork，右侧对应 Split → LeafSink → combine/ConcNode 两条汇总路径。</p>


## Source Model

流的源由 `StreamSupport.stream(spliterator, parallel)` 创建，它把 `Spliterator` 的 `characteristics()` 转换成 `StreamOpFlag` 作为 head stage 的 `sourceFlags`，并把 `parallel` 存到 head：

```java
public static <T> Stream<T> stream(Spliterator<T> spliterator, boolean parallel) {
    Objects.requireNonNull(spliterator);
    return new ReferencePipeline.Head<>(spliterator,
                                        StreamOpFlag.fromCharacteristics(spliterator),
                                        parallel);
}
```

`Spliterator` 的八个特征直接决定能开哪些优化（[Collection 枢纽的 Spliterator 一节](/docs/CS/Java/JDK/Collection/Collection.md?id=spliterator)有接口全貌）：

| 特征位 | 值 | 对 Stream 的意义 |
| :-- | :-- | :-- |
| `DISTINCT` | `0x00000001` | 去重可省（`distinct` 在有序去重流上可跳过 `HashSet` 之外的额外判断） |
| `SORTED` | `0x00000004` | `sorted()` 可省（但带自定义 Comparator 的 SORTED 不会映射成 `StreamOpFlag.SORTED`） |
| `ORDERED` | `0x00000010` | 是否保留遇见顺序，决定能否用无序收集快路径 |
| `SIZED` | `0x00000040` | 个数精确可知，`count()` 可不遍历、`toArray` 可预分配 |
| `NONNULL` | `0x00000100` | 元素非空 |
| `IMMUTABLE` | `0x00000400` | 源不可变，可安全并发遍历 |
| `CONCURRENT` | `0x00001000` | 源自身支持并发修改，允许弱一致遍历 |
| `SUBSIZED` | `0x00004000` | 切分后的子 Spliterator 也满足 `SIZED`，并行预分配的前提 |

`fromCharacteristics` 还做了一个小修正：如果 `SORTED` 特征同时带有非空 `Comparator`（即排序不是自然序），**不**把它转成 `StreamOpFlag.SORTED`，因为流内部只维护「自然有序」这一位，不保存 Comparator。这也是为什么对自定义比较器的流再调用 `sorted()` 不会走「已排序」快路径。

源的常见工厂：`Collection.stream()` / `parallelStream()` 默认基于 `spliterator()`；`Arrays.stream(array)` 用 `Spliterators.spliterator(array, ...)`；`Stream.of(T...)` 用 `Arrays.stream`；`Stream.iterate` / `Stream.generate` 用无限 `Spliterators.AbstractSpliterator`（因此 `SIZED` 为假，`limit` 是必需的分界）。

## Gatherers

JDK 24 起 `Stream` 多了一个中间操作 `gather(Gatherer)`（[JEP 485](https://openjdk.org/jeps/485)）。它的动机是补齐 `Stream` 原有中间操作表达不了的两类模式：**一对一或一对多、带状态的流式转换**（滑动窗口、前缀扫描、`fold`、并发映射）。`Collector` 是终止操作、只能拿到全量数据后归约；`Gatherer` 则是中间操作，可以边吃元素边往下游推送 0 到 N 个元素。

`Gatherer<T, A, R>` 由四个函数组成，只有 `integrator` 是抽象方法，其余有默认实现：

```java
public interface Gatherer<T, A, R> {
    default Supplier<A> initializer() {
        return defaultInitializer();
    };

    Integrator<A, T, R> integrator();

    default BinaryOperator<A> combiner() {
        return defaultCombiner();
    }

    default BiConsumer<A, Downstream<? super R>> finisher() {
        return defaultFinisher();
    }
    // andThen(...) 组合
}
```

- `initializer`：为一次「求值」创建私有状态 `A`（可缺省，即无状态）。
- `integrator`：`(state, element, downstream) -> boolean`，返回 `false` 表示短路，不再接收元素。
- `combiner`：并行分段时合并两个状态；缺省实现返回 `null`，表示**不支持并行**（并行流下会退化为顺序或抛错，由实现约定）。
- `finisher`：输入结束后把状态里剩余的数据推给下游（例如 `windowFixed` 在流末尾把不满一窗的尾巴吐出）。
- `andThen`：把两个 Gatherer 串成一个复合 Gatherer（`Gatherers.Composite.of`），下游的 `push` 直接成为另一个的输入。

`Stream.gather` 在 `Stream` 接口里是默认方法，普通实现用 `StreamSupport.stream(spliterator(), isParallel()).gather(gatherer).onClose(this::close)` 把兼容性兜住；`ReferencePipeline` 覆写为 `GathererOp.of(this, gatherer)`。`GathererOp.of` 有一个重要的小优化：**连续两个 `gather` 会被融合成一个 `andThen` 组合 Gatherer**，中间不再产生额外的 stage 与 Sink：

```java
static <P_IN, P_OUT extends T, T, A, R> Stream<R> of(
        ReferencePipeline<P_IN, P_OUT> upstream,
        Gatherer<T, A, R> gatherer) {
    // When attaching a gather-operation onto another gather-operation,
    // we can fuse them into one
    if (upstream.getClass() == GathererOp.class) {
        return new GathererOp<>(
                ((GathererOp<P_IN, Object, P_OUT>) upstream).gatherer.andThen(gatherer),
                (GathererOp<?, ?, P_IN>) upstream);
    } else {
        return new GathererOp<>(
                (ReferencePipeline<?, T>) upstream,
                gatherer);
    }
}
```

`Gatherers` 工具类提供了一批开箱即用的实现：`windowFixed(int)`（固定大小窗口）、`windowSliding(int)`（滑动窗口）、`fold(Supplier, BiFunction)`（把整个流折成一个元素）、`scan(Supplier, BiFunction)`（前缀扫描，每步输出当前累计值）、`mapConcurrent(int, Function)`（最多 N 个并发任务做一对一映射，结果按输入顺序输出）。

两个边界要记住：**只有引用流有 `gather`**，`IntStream` / `LongStream` / `DoubleStream` 没有对应方法（需要先 `boxed()`，或用 `mapMulti` 做同类的一对多）；`Gatherer` 是中间操作，遇到 `limit` 这类短路下游时，integrator 的 `downstream.push` 返回 `false`，应停止推送并把 `integrate` 返回 `false`。

`Gatherer` 之前，JDK 16 新增的 `mapMulti(BiConsumer<? super T, ? super Consumer<R>>)` 已经能表达无状态的一对多；`Stream.mapMulti` 的默认实现同样是 `StreamSupport.stream(...)` 兼容，由 `ReferencePipeline` 覆写为基于 `ChainedReference` 的 `StatelessOp`，注意它把下游 `begin(-1)` 且带 `NOT_SORTED | NOT_DISTINCT | NOT_SIZED`。

## Primitive Streams

`IntStream` / `LongStream` / `DoubleStream` 不是 `Stream<Integer>` 的别名，而是独立的接口与管道（`IntPipeline` / `LongPipeline` / `DoublePipeline`），节点类型是 `IntNode` / `LongNode` / `DoubleNode`，Sink 对应 `Sink.OfInt` 等。这样 `range(0, n).sum()`、`average()`、`summaryStatistics()` 可以全程用原始 `int` 计算，不产生装箱对象；`mapToInt` / `mapToObj` 则是引用流与原始流之间的转换 stage。

原始流之间**没有** `gather`（JDK 25 的 `IntStream` 接口里仍无该方法），但 `mapMultiToInt` / `mapMultiToLong` / `mapMultiToDouble` 可以从引用流一对多地产生原始流。并行的原始流同样走 `AbstractTask` 体系，并且 `Nodes.collectInt` 在 `SIZED && SUBSIZED` 时预分配 `int[]`，用 `SizedCollectorTask.OfInt` 并发写入，这是 `int[]` 归约比 `Integer[]` 快一截的主要原因。

## Choosing Sequential or Parallel

结合源码可以给出几个明确的判断依据，而不是「数据大就 parallel」：

| 场景 | 建议 | 源码依据 |
| :-- | :-- | :-- |
| 小数据、每元素开销极低 | 顺序 | 并行要 `trySplit`、建任务、`fork`，开销远超计算本身 |
| 元素盒子化或 `sorted` / `distinct` 重 | 谨慎并行 | 有状态操作要全量缓存；`sorted` 的并行归并是 `Node` 级合并 |
| 依赖 `limit(n)` 取前 n 个 | 顺序 | 并行下 `limit` 是 `StatefulOp` 分段屏障，上游全部要算完 |
| 阻塞 I/O、远程调用 | 用 `CompletableFuture` 或虚拟线程，而非 parallelStream | 公共 `ForkJoinPool` 的线程数默认等于核数，阻塞会拖垮整个 common pool |
| 需要严格顺序 | `forEachOrdered` 或顺序流 | 并行 `forEachOrdered` 要维护顺序依赖链，代价高 |
| 自己管理线程池 | 在自定义 `ForkJoinPool` 内提交 | `AbstractTask.getLeafTarget()` 会读当前 pool 的并行度 |

另外，`parallel()` / `sequential()` 只是改 `sourceStage.parallel` 这个开关，可以在管道任意时刻切换（最后一次调用决定整条流的模式）；`isParallel()` 总是查 `sourceStage`。

## Version Changes

| 版本 | 变化 | 说明 |
| :-- | :-- | :-- |
| JDK 8 | `Stream` / `IntStream` / `Collector` / `Spliterator` 引入 | 初始 API：`filter` / `map` / `flatMap` / `reduce` / `collect` / `sorted` / `distinct` |
| JDK 9 | `takeWhile` / `dropWhile` / `iterate(seed, hasNext, next)` / `ofNullable` / `StreamSupport` 增强 | 有限前缀截断需要短路 + 状态；`WhileOps` 落地 |
| JDK 16 | `toList()` 默认方法、`mapMulti` | `toList` 返回不可变列表；`mapMulti` 取代「flatMap + 空流」 |
| JDK 16 | `Stream.toList()` 与 `Collectors.toUnmodifiableList` 语义对齐 | 允许 `null` 元素，与 `List.of` 不同 |
| JDK 24 | `gather(Gatherer)`、`Gatherers`（JEP 485） | 有状态/多输出/并发映射，只有引用流支持 |
| JDK 25 | 无新增 Stream API | 基线 `jdk-25.0.5-ga` 与 JDK 24 一致 |

## Common Pitfalls

- **在流内部修改源集合**（`Non-interference`）：流只保证在终止操作开始后遍历；中途 `list.add` 可能撞上 `ConcurrentModificationException`（fail-fast 源）或产生未定义结果（`ConcurrentHashMap` 等弱一致源）。
- **复用流对象**：第一次调用中间/终止操作后 `linkedOrConsumed` 就置真，任何复用都会在 `linkOrConsume` 处抛异常；要复用就把流创建逻辑封装成方法。
- **依赖 `findAny` 返回第一个元素**：并行下 `findAny` 不保证顺序，需要顺序用 `findFirst`。
- **把 `Stream.toList()` 当成可变列表**：它由可信数组直接包装为不可变列表，写操作抛 `UnsupportedOperationException`。
- **副作用放在 `peek` 里**：`peek` 的 Sink 只有被消费时才执行；若下游短路或 JDK 优化跳过（如 `count()` 走 `SIZED` 快路径根本不会遍历元素），`peek` 的副作用不会发生。
- **`Collectors.toMap` 的重复键与 null 值**：合并函数不传时，重复键抛 `IllegalStateException`；不允许 null 值，而 `HashMap` 允许，迁移时需注意。
- **无限流不加 `limit`**：`iterate` / `generate` 的源 `Spliterator` 不 `SIZED` 也不 `SUBSIZED`，顺序下会一直跑；并行下 `trySplit` 可能持续派生无限任务。

## Links

- [Collection](/docs/CS/Java/JDK/Collection/Collection.md)
- [List](/docs/CS/Java/JDK/Collection/List.md)
- [Lambda](/docs/CS/Java/JDK/Basic/Lambda.md)
- [MethodHandle](/docs/CS/Java/JDK/Basic/MethodHandle.md)
- [ForkJoinPool](/docs/CS/Java/JDK/Concurrency/ForkJoinPool.md)
- [JVM](/docs/CS/Java/JDK/JVM/JVM.md)

## References

1. [Stream (Java SE 25 & JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html)
2. [java.util.stream package (Java SE 25 & JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/package-summary.html)
3. [JEP 485: Stream Gatherers](https://openjdk.org/jeps/485)
4. [JSR 335: Lambda Expressions for the Java Programming Language](https://jcp.org/en/jsr/detail?id=335)
5. [Gatherer (Java SE 25 & JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Gatherer.html)
6. [Spliterator (Java SE 25 & JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Spliterator.html)