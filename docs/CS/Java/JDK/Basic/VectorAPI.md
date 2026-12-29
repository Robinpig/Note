## Introduction

`jdk.incubator.vector` 是 JDK 的**显式 SIMD（Single Instruction Multiple Data）API**：用普通 Java 代码声明「把一组同类型 primitive 值当作向量、逐 lane 并行运算」，由 HotSpot C2 在运行时把 `VectorSupport` 上的内建调用替换成 CPU 的向量指令（x64 的 AVX 系列、AArch64 的 NEON 等）。模块自身的 javadoc 把目标写得很直接：`Defines an API for expressing computations that can be reliably compiled at runtime into SIMD instructions`，并标注 `{@incubating}`。

它从 JDK 16 的 JEP 338 开始孵化，此后每个 JDK 版本都以新一轮孵化的 JEP 继续存在：17 的 JEP 414、18 的 JEP 417、19 的 JEP 426、20 的 JEP 438、21 的 JEP 448、22 的 JEP 460、23 的 JEP 469、24 的 JEP 489，到 JDK 25 是 JEP 508（第十轮）。因此在 `jdk-25.0.5-ga` 上它**仍是孵化模块，不是 preview API**：

- 编译和运行都要显式解析模块：`javac --add-modules jdk.incubator.vector ...`、`java --add-modules jdk.incubator.vector ...`；模块化应用则在 `module-info.java` 里 `requires jdk.incubator.vector;`。
- 不需要 `--enable-preview`；javac 对孵化模块的告警是预期行为。
- 模块描述符只导出一个包：

```java
module jdk.incubator.vector {
    exports jdk.incubator.vector;
}
```

本页以 `jdk-25.0.5-ga` 源码为基线，按「lane/species 数据模型 → 掩码与内存访问 → C2 内建路径与回退 → 平台边界」展开。它与 C2 的 SuperWord 自动向量化是两条独立路径，后者见 [c2](/docs/CS/Java/JDK/JVM/c2.md) 的 Vectorization 一节；`@IntrinsicCandidate` 的通用机制见 [Intrinsics](/docs/CS/Java/JDK/Basic/Intrinsics.md)。

## Mental Model: Lanes, Species, and Shapes

把一条 256-bit 的向量想象成一排盒子（lane）：`IntVector` 在 256-bit shape 下是 8 个 `int` 盒子，`FloatVector` 是 8 个 `float` 盒子，`ByteVector` 是 32 个 `byte` 盒子。所有 lane 同类型、同宽度，一次运算同时作用于全部 lane。核心抽象只有下面几类：

| 类型 | 角色 | 关键 API |
| :-- | :-- | :-- |
| `VectorSpecies<E>` | 「元素类型 + shape」的不可变描述；同一 species 的向量 lane 数固定 | `of(etype, shape)`、`ofPreferred(etype)`、`ofLargestShape(etype)`、`elementType()`、`vectorShape()`、`length()`、`loopBound(...)`、`indexInRange(...)`、`maskAll(...)` |
| `Vector<E>` | 所有向量的抽象基类；六个 primitive 特化子类为 `ByteVector`、`ShortVector`、`IntVector`、`LongVector`、`FloatVector`、`DoubleVector` | `species()`、`length()`、`lanewise(...)`、`reinterpretShape(...)`、`convert(...)`、`convertShape(...)`、`blend(...)`、`rearrange(...)`、`compress(...)`、`expand(...)`、`reduceLanes(...)` |
| 特化子类 | 提供按元素类型返回具体向量的静态工厂与便捷方法 | `fromArray`、`fromMemorySegment`、`intoArray`、`intoMemorySegment`、`zero`、`broadcast`、`add`/`sub`/`mul`/`div`/`fma`、`reduceLanes` |
| `VectorMask<E>` | 每个 lane 一个 boolean 的谓词；用于带掩码运算、尾部处理和比较结果 | `fromValues`、`fromArray`、`fromLong`、`toLong`、`anyTrue`/`allTrue`/`trueCount`、`and`/`or`/`xor`/`andNot`/`not`、`indexInRange`、`laneIsSet` |
| `VectorShuffle<E>` | 跨 lane 重排的「源索引表」 | `fromValues`、`fromArray`、`iota`、`laneSource`、`wrapIndexes`/`checkIndexes`、`check`、`laneIsValid` |
| `VectorOperators` | lane-wise 运算的常量目录；`Operator` 带 `name()`、`operatorName()`、`arity()` | `Unary`、`Binary`、`Ternary`、`Associative`、`Test`、`Comparison`、`Conversion` 七类接口；`ADD`、`MUL`、`FMA`、`MIN`、`MAX`、`AND`、`LSHIFT`、`EQ`、`LT`、`B2I`、`SIN`、`SADD` 等常量 |
| `VectorSupport` | `java.base` 内的 JVM 桥（`jdk.internal.vm.vector`，非导出包）；`@IntrinsicCandidate` 方法的宿主 | `binaryOp`、`unaryOp`、`ternaryOp`、`load`、`loadMasked`、`store`、`storeMasked`、`compare`、`blend`、`rearrangeOp`、`convert`、`fromBitsCoerced`、`maskReductionCoerced` 等 |

`Vector`、`VectorMask`、`VectorShuffle` 都是 **value-based class**：创建后不可变，`withLane` 也是返回新向量而不是改原值；`==` 之类的 identity-sensitive 操作结果不可预测，比较内容应使用 `equals`。文档同时明确「no boxing」：`Vector<Integer>` 只是类型参数写法，内部 lane 就是 `int`，不经过 `Integer` 装箱。`Vector` 的构造器是包私有的，注释写明 *This type is sealed within its package. Users cannot roll their own vector types*，所以六个特化类才是 API 表面。

### VectorShape and Preferred Shape

`VectorShape` 是一个只有四个常量的枚举：`S_64_BIT`、`S_128_BIT`、`S_256_BIT`、`S_512_BIT`，每个常量带 `vectorBitSize()`。`VectorSpecies.of(etype, shape)` 把元素类型与 shape 绑成 species，`length()` 即 `shape.vectorBitSize() / elementSize`。真正需要理解的是 `VectorShape.preferredShape()` 的取值方式：

```java
private static VectorShape computePreferredShape() {
    int prefBitSize = Integer.MAX_VALUE;
    for (LaneType type : LaneType.values()) {
        Class<?> etype = type.elementType;
        prefBitSize = Math.min(prefBitSize, getMaxVectorBitSize(etype));
    }
    // If these assertions fail, we must reconsider our API portability assumptions.
    assert(prefBitSize >= Double.SIZE && prefBitSize < Integer.MAX_VALUE / Long.SIZE);
    assert(prefBitSize == getMaxVectorBitSize(byte.class));
    VectorShape shape = VectorShape.forBitSize(prefBitSize);
    PREFERRED_SHAPE = shape;
    return shape;
}
```

它遍历所有 lane 类型，取「所有类型都支持的最大位宽」的最小值。`getMaxVectorBitSize(etype)` 的计算是 `max(getMaxLaneCount(etype) * elementBits, 64)`，其中 `VectorSupport.getMaxLaneCount` 是 native 方法；源码注释明确提示：C2 未启用时它可能返回 `-1`，或 `MaxVectorSize < 16` 时返回值小于 64-bit，因此下限兜底到 `S_64_BIT`。这带来两个实用结论：

- `FloatVector.SPECIES_PREFERRED` 是**全 lane 类型通用的最大 shape**，不一定是 `float` 单类型能用的最大 shape；后者用 `FloatVector.SPECIES_512`、`VectorSpecies.ofLargestShape(float.class)` 或 `VectorSpecies.of(float.class, shape)`。
- 应用代码若想「一份代码吃满当前 CPU」，用 `SPECIES_PREFERRED` + `loopBound` + 尾部掩码；想固定位宽（例如必须在 256-bit 上验证），显式用 `SPECIES_256`。

## Quick Start: AXPY with a Tail

下面这个例子把主循环与尾部拆开：主循环每次处理 `sp.length()` 个 `float`，尾部用 `sp.indexInRange(i, n)` 生成有效 lane 掩码，交给带 mask 的 `fromArray` / `intoArray`。

```java
import jdk.incubator.vector.FloatVector;
import jdk.incubator.vector.VectorMask;
import jdk.incubator.vector.VectorSpecies;

public class Axpy {
    static void axpy(float a, float[] x, float[] y) {
        VectorSpecies<Float> sp = FloatVector.SPECIES_PREFERRED;
        int n = x.length;
        int bound = sp.loopBound(n);
        FloatVector va = FloatVector.broadcast(sp, a);

        int i = 0;
        for (; i < bound; i += sp.length()) {
            FloatVector vx = FloatVector.fromArray(sp, x, i);
            FloatVector vy = FloatVector.fromArray(sp, y, i);
            vx.fma(va, vy).intoArray(y, i);
        }
        if (i < n) {
            VectorMask<Float> m = sp.indexInRange(i, n);
            FloatVector vx = FloatVector.fromArray(sp, x, i, m);
            FloatVector vy = FloatVector.fromArray(sp, y, i, m);
            vx.fma(va, vy).intoArray(y, i, m);
        }
    }
}
```

编译与运行都要带上模块：

```bash
javac --add-modules jdk.incubator.vector Axpy.java
java --add-modules jdk.incubator.vector Axpy
```

读法：

- `sp.loopBound(n)` 返回「不大于 `n` 的最大 `sp.length()` 倍数」；所以 `i < bound` 的主循环中，`i + sp.length() <= n` 恒成立，`fromArray` 可以做整向量、无掩码的快路径加载。
- `FloatVector.broadcast(sp, a)` 把一个标量广播到所有 lane；`vx.fma(va, vy)` 计算 `vx * va + vy`（中间结果用扩展精度），等价于 `lanewise(VectorOperators.FMA, ...)`。
- 尾部 `VectorMask<Float> m = sp.indexInRange(i, n)`：对 lane 下标 `k`，仅当 `i + k < n` 时对应 bit 为 true。带 mask 的 `fromArray` 只从数组读取 active lane，inactive lane 填零；带 mask 的 `intoArray` 只写回 active lane，所以不会越过数组边界。
- 若 `n < sp.length()`，主循环一次都不进，只剩尾部掩码路径；如果 `n == 0`，两个分支都不做。

## Species and Loop Control

`VectorSpecies<E>` 是循环控制的中心对象，常用方法可以按用途记：

| 方法 | 语义 |
| :-- | :-- |
| `length()` | 该 species 的 lane 数（例如 256-bit 的 `IntVector` 为 8，`ByteVector` 为 32） |
| `loopBound(int length)` / `loopBound(long length)` | 返回 `length - floorMod(length, VLENGTH)`，即最大整向量边界；只要 `VLENGTH` 是 2 的幂，也等价于 `length & ~(VLENGTH - 1)` |
| `indexInRange(int offset, int limit)` / `indexInRange(long offset, long limit)` | 返回 `maskAll(true).indexInRange(offset, limit)` 的等价掩码：lane 下标 `k` 满足 `0 <= k + offset < limit` 时为 true |
| `maskAll(boolean)` | 全 true 或全 false 的掩码；`maskAll(true)` 常用于让无掩码操作统一走 mask 重载 |
| `of(Class<E>, VectorShape)` | 按元素类型与 shape 构造 species |
| `ofPreferred(Class<E>)` | 等价于 `of(etype, VectorShape.preferredShape())` |
| `ofLargestShape(Class<E>)` | 等价于 `of(etype, VectorShape.largestShapeFor(etype))`，偏向单类型最大位宽 |

`partLimit(...)` 也在这个接口上，服务于多 part 的 shape 转换（把一个向量按 part 拆/拼到不同 shape）；它与 `convertShape`、`reinterpretShape`、`castShape` 的 `part` 参数配套。日常循环最常用的是 `length()`、`loopBound()`、`indexInRange()` 和 `maskAll()`。

## Operators and Lane-wise Semantics

`Vector<E>` 的运算入口按操作符分为三类：

```java
public abstract Vector<E> lanewise(VectorOperators.Unary op);
public abstract Vector<E> lanewise(VectorOperators.Binary op, Vector<E> v);
public abstract Vector<E> lanewise(VectorOperators.Ternary op, Vector<E> v1, Vector<E> v2);
```

每个重载还接受 `VectorMask<E> m`，以及标量广播形式（例如 `lanewise(ADD, 5)`）。`VectorOperators` 里的静态常量按接口分类，覆盖以下语义族：

- **算术与位运算**：`ADD`、`SUB`、`MUL`、`DIV`、`MIN`、`MAX`、`FMA`、`ABS`、`NEG`、`SQRT`、`BIT_COUNT`、`TRAILING_ZEROS_COUNT`、`LEADING_ZEROS_COUNT`、`REVERSE`、`REVERSE_BYTES`、`ROL`（rotateLeft）/`ROR`（rotateRight，通过 `LROTATE`/`RROTATE` 操作 id 下发）等。
- **位逻辑与移位**：`AND`、`OR`、`XOR`、`AND_NOT`、`LSHIFT`、`RSHIFT`、`URSHIFT`。移位计数按 Java 语言语义对 lane 位宽取模；以 `ByteVector` 为例，进入 `VectorSupport.binaryOp` 之前会先把移位量做 `that.lanewise(AND, SHIFT_MASK)`，这样 JIT 侧可以忽略部分 ISA 细节。`AND_NOT` 在 JDK 25 的 `ByteVector` 中先被拆成 `NOT` + `AND`（源码注释写着 `FIXME: Support this in the JIT.`），再走统一二元内建路径。
- **比较与测试**：`EQ`、`NE`、`LT`、`LE`、`GT`、`GE` 以及无符号版本 `ULT`、`ULE`、`UGT`、`UGE`（`VO_NOFP`，不支持浮点）。`Vector.compare(op, v)` 与 `test(op)` 返回 `VectorMask<E>`，所以「比较 → 掩码 → 条件运算 / 尾部筛选」可以完全在向量寄存器里完成，不必回落到标量分支。
- **转换与重解释**：`Conversion<E,F>` 表示数值语义的 lane 类型转换（如 `B2I`、`I2F`、`F2D`、`D2I` 等），由 `convert` / `convertShape` 使用；`reinterpretShape` 则按位重解释同一组 bit（bitcast 语义），常用于把字节向量当作 `IntVector` 拆位、或把 `FloatVector` 当 `IntVector` 取出 IEEE-754 位模式。
- **饱和与无符号比较/算术**：`SADD`、`SSUB`、`SUADD`、`SUSUB`、`UMIN`、`UMAX` 等（`VectorSupport` 中这些操作 id 排在 119 之后）；适合像素、音频、哈希等要求饱和截断的负载。
- **Math library 操作**：`SIN`、`COS`、`TAN`、`ASIN`、`ACOS`、`ATAN`、`ATAN2`、`SINH`、`COSH`、`TANH`、`LOG`、`LOG10`、`LOG1P`、`EXP`、`EXP1M`、`CBRT`、`POW`、`HYPOT` 等，操作 id 位于 `VECTOR_OP_MATHLIB_FIRST` 到 `VECTOR_OP_MATHLIB_LAST` 之间。`Vector` 的 javadoc 明确说明当前实现对这些浮点超越函数**尚无最优向量指令支持**。

特化子类把这些操作包装成更符合直觉的方法名，例如 `IntVector.add(Vector<Integer>)` 就是 `lanewise(ADD, v)`，`FloatVector.fma(b, c)` 就是 `lanewise(FMA, b, c)`；它们都用 `@ForceInline` 标注，便于内联后进入 C2 的内建识别。

## Masks, Tail Lanes, and Cross-Lane

`VectorMask<E>` 是每个 lane 一个 bit 的不可变布尔向量。最常用的构造与查询：

- 构造：`VectorMask.fromValues(species, boolean...)`、`fromArray(species, boolean[], offset)`、`fromLong(species, bits)`（bit i 对应 lane i）；`VectorSpecies.maskAll(true/false)`、`species.indexInRange(offset, limit)`。
- 查询：`anyTrue()`、`allTrue()`、`trueCount()`、`firstTrue()`、`lastTrue()`、`laneIsSet(int i)`；转为位图用 `toLong()`（lane 数不超过 64）或 `toArray()`。
- 组合：`and`、`or`、`xor`、`andNot`、`not`；`indexInRange` 可对已有掩码再按范围截断。

带掩码 lane-wise 运算的语义统一可写成：

```java
a.blend(a.lanewise(op, b), m)
```

即 mask 为 true 的 lane 取运算结果，false 的 lane 保留 `a` 原值。JDK 25 的 `Vector` 类文档说明当前实现就是跨平台地用「无掩码运算 + `blend`」组合来支持 masked lane-wise 操作，而不是每个平台都有真正的谓词指令。注意「带掩码加载」的语义不同：`fromArray(..., m)` / `fromMemorySegment(..., m)` 对 inactive lane **填零**，不是保留旧值；带掩码存储只写 active lane。

跨 lane 操作分三类：

1. **压缩与展开**：`Vector.compress(VectorMask<E>)` 把 mask 为 true 的 lane 按顺序压到输出向量的前部（其余 lane 填零），`Vector.expand(VectorMask<E>)` 按 mask 把输入的连续 lane 展开到指定位置；两者都标 `@since 19`，对应 `VectorSupport` 的 `VECTOR_OP_COMPRESS` / `VECTOR_OP_EXPAND` / `VECTOR_OP_MASK_COMPRESS`。常用于过滤和稀疏数据打包。
2. **重排（shuffle）**：`VectorShuffle<E>` 保存「输出 lane i 从哪个源 lane 取值」的索引表。可通过 `VectorShuffle.fromValues(species, int...)`、`fromArray` 或 `iota` 构造；`Vector.rearrange(shuffle)` 执行重排，越界索引需先用 `wrapIndexes()`（按 lane 数取模）或 `checkIndexes()`（校验并抛异常）处理；`laneSource(i)` 查询某个输出 lane 的源下标。
3. **归约（reduction）**：`reduceLanes(VectorOperators.Associative op)` / `reduceLanes(op, m)` 把所有 lane 横向合成一个标量（`ADD`、`MUL`、`MIN`、`MAX`、`AND`、`OR`、`XOR` 等结合性操作）；`Vector` 基类还提供返回 `long` 的 `reduceLanesToLong`。归约通常放在循环外，只对最终累加向量做一次，避免每轮产生跨 lane 延迟。

其它常见跨 lane 操作还包括 `selectFrom`（把本向量的 lane 值当作索引，到参数向量里查表取 lane；有单表、双表与带 mask 重载，效果等价于 `v.rearrange(this.toShuffle())`）、`broadcast`（标量广播到所有 lane）、`convert`/`reinterpretShape`（类型或位模式变化）。这些操作在硬件上往往比纯 lane-wise 运算更贵（需要 permute/shuffle 或拆成多条指令），写热循环时应尽量让内层循环保持纯 lane-wise，把 shuffle 和 reduction 留到循环外或按块处理。

## Memory, Arrays, and Bounds

数组与 `MemorySegment` 都有整套访问重载：

| 访问方式 | 无掩码（要求整向量在界内） | 带掩码（处理尾部或条件访问） |
| :-- | :-- | :-- |
| 数组读 | `fromArray(species, array, offset)` | `fromArray(species, array, offset, mask)` |
| 数组写 | `intoArray(array, offset)` | `intoArray(array, offset, mask)` |
| 内存段读 | `fromMemorySegment(species, ms, offset, byteOrder)` | `fromMemorySegment(species, ms, offset, byteOrder, mask)` |
| 内存段写 | `intoMemorySegment(ms, offset, byteOrder)` | `intoMemorySegment(ms, offset, byteOrder, mask)` |
| 按索引映射读/写（gather/scatter） | `fromArray(species, array, offset, indexMap, mapOffset)` / `intoArray(array, offset, indexMap, mapOffset)` | 带 mask 的 `indexMap` 重载 |

无掩码读取如果 `offset + species.length() > array.length` 会抛越界异常，不存在「自动截断」；所以尾部必须像 Quick Start 那样用 `species.loopBound(n)` 分区，或直接用带 mask 的重载。带掩码读取内部会先判断 `offset` 是否仍在「能整向量放入数组」的范围内，再把 in-range 与 out-of-range 两种路径分派给不同的模板实现。

内存段重载多了 `ByteOrder` 参数：`fromMemorySegment` 在加载后按传入顺序做字节序调整，`intoMemorySegment` 在写入前调整。实现上可以看 `ByteVector` 的模板方法如何把数组访问接到 `VectorSupport.load` / `store`：

```java
final
ByteVector fromArray0Template(byte[] a, int offset) {
    ByteSpecies vsp = vspecies();
    return VectorSupport.load(
        vsp.vectorType(), vsp.elementType(), vsp.laneCount(),
        a, arrayAddress(a, offset), false,
        a, offset, vsp,
        (arr, off, s) -> s.ldOp(arr, (int) off,
                                (arr_, off_, i) -> arr_[off_ + i]));
}
```

`VectorSupport.load` 的最后一个参数是「默认实现」lambda：当 C2 无法内建时，它就执行 `s.ldOp` 做逐 lane 读取。类似地，带掩码的 `fromArray0Template` 调 `VectorSupport.loadMasked`，并把 `offsetInRange` 一起传下去；索引映射形式会走 `VectorSupport.loadWithMap` / `storeWithMap`，对应 HotSpot 的 `inline_vector_gather_scatter` 路径。

还有一个内部诊断属性藏在 `VectorIntrinsics` 里：

```java
static final int VECTOR_ACCESS_OOB_CHECK =
        Integer.getInteger("jdk.incubator.vector.VECTOR_ACCESS_OOB_CHECK", 2);
```

`checkFromIndexSize` 按它的取值分三档：`0` 完全不做范围检查，`1` 走 `Objects.checkFromIndexSize`，`2` 走 `Objects.checkIndex(ix, length - (vlen - 1))`，默认是 `2`。它属于内部调优/诊断开关，不是公开契约，但能解释为什么无掩码访问在源码里看起来多了一次范围检查、而 C2 内建后又能被优化掉。

## JVM Implementation Path

<div style="text-align: center;">

![Vector API 执行链：Java 源码 → VectorSupport → C2 向量节点 → SIMD，或回退 defaultImpl](./img/vector-api-pipeline-sketch.svg)

</div>

<p style="text-align: center;">图 1. Vector API 执行链：读法——顶部是应用经 species 发起的显式向量调用，中间统一汇入 java.base 的 VectorSupport 内建桥；左支是 C2 在常量实参、架构能力和掩码策略都满足时生成 VectorNode 并落到 x64/AVX 或 AArch64/NEON，右支是任一条件不满足时执行 defaultImpl 标量回退；底部是模块解析时自动打开的 EnableVectorSupport 与向量装箱消除。</p>

### Java to JVM Bridge

API 层的 `Vector` 继承自 `jdk.internal.vm.vector.VectorSupport.Vector<E>`，所有 lane-wise 运算最终变成对 `VectorSupport` 静态方法的调用。`VectorSupport` 位于 `java.base` 内部包 `jdk.internal.vm.vector`，不在导出包中，因此应用不能直接调用；它的大部分方法都带 `@IntrinsicCandidate`，并且最后一个参数是函数式接口形式的 `defaultImpl`。以二元运算为例，方法体只有一句：

```java
@IntrinsicCandidate
public static
<VM extends VectorPayload,
 M extends VectorMask<E>,
 E>
VM binaryOp(int oprId,
            Class<? extends VM> vmClass, Class<? extends M> mClass, Class<E> eClass,
            int length,
            VM v1, VM v2, M m,
            BinaryOperation<VM, M> defaultImpl) {
    assert isNonCapturingLambda(defaultImpl) : defaultImpl;
    return defaultImpl.apply(v1, v2, m);
}
```

这段代码同时解释了两个事实：第一，`defaultImpl` 要求是非捕获 lambda（`isNonCapturingLambda` 断言），这样 JVM 可以把各操作符对应的实现缓存为单例；第二，C2 不内建时走的就是 `defaultImpl.apply(...)`，它本身是一份正确的标量实现，而不是异常或 null。`VectorSupport` 里同族方法覆盖了 n 元运算（`unaryOp`/`binaryOp`/`ternaryOp`）、内存（`load`/`loadMasked`/`store`/`storeMasked`/`loadWithMap`/`storeWithMap`）、掩码归约（`maskReductionCoerced`）、比较（`compare`）、混合（`blend`）、重排（`rearrangeOp`）、转换（`convert`）、广播/常量构造（`fromBitsCoerced`、`indexVector`）等。

特化子类一侧，以 `ByteVector` 的二元 `lanewise` 为例，它把 `VectorOperators.Binary` 转成整数 opcode，再到 `ImplCache` 里找到该操作符的标量 lambda 一并传给 `VectorSupport.binaryOp`：

```java
int opc = opCode(op);
return VectorSupport.binaryOp(
    opc, getClass(), null, byte.class, length(),
    this, that, null,
    BIN_IMPL.find(op, opc, ByteVector::binaryOperations));
```

其中 `binaryOperations(int opc)` 返回的 `ReductionOperation`/`BinaryOperation` 实现就是逐 lane 的标量循环（例如 `ADD` 的默认 lambda 对 `byte` 做 `(byte)(a + b)`）。JDK 25 还把部分特殊操作提前改写，例如 `ByteVector` 中 `AND_NOT` 先变成 `NOT` 再按 `AND` 下发，`DIV` 会在进入内建前检查除零掩码。

### C2 Intrinsification

HotSpot 侧的内建入口集中在 `src/hotspot/share/opto/vectorIntrinsics.cpp`。C2 的 `LibraryCallKit` 识别到这些 `@IntrinsicCandidate` 调用后，按参数个数/操作类型进入 `inline_vector_nary_operation`、`inline_vector_mem_operation`、`inline_vector_mem_masked_operation`、`inline_vector_gather_scatter`、`inline_vector_mask_operation`、`inline_vector_frombits_coerced`、`inline_vector_convert` 等特化函数；它们不是通用 `library_call.cpp` 里的普通 intrinsic 分支，而是独立的向量内建文件。

`inline_vector_nary_operation(int n)` 的第一步是检查实参是否能作为编译期常量确定：

```cpp
bool LibraryCallKit::inline_vector_nary_operation(int n) {
  const TypeInt*     opr          = gvn().type(argument(0))->isa_int();
  const TypeInstPtr* vector_klass = gvn().type(argument(1))->isa_instptr();
  const TypeInstPtr* mask_klass   = gvn().type(argument(2))->isa_instptr();
  const TypeInstPtr* elem_klass   = gvn().type(argument(3))->isa_instptr();
  const TypeInt*     vlen         = gvn().type(argument(4))->isa_int();

  if (opr == nullptr || vector_klass == nullptr || elem_klass == nullptr || vlen == nullptr ||
      !opr->is_con() || vector_klass->const_oop() == nullptr || elem_klass->const_oop() == nullptr || !vlen->is_con()) {
    log_if_needed("  ** missing constant: opr=%s vclass=%s etype=%s vlen=%s",
                    NodeClassNames[argument(0)->Opcode()],
                    NodeClassNames[argument(1)->Opcode()],
                    NodeClassNames[argument(3)->Opcode()],
                    NodeClassNames[argument(4)->Opcode()]);
    return false; // not enough info for intrinsification
  }
```

也就是说，opcode、向量类、元素类、lane 数必须是常量，掩码类（如果非 null）还需已初始化且掩码值不允许为 null；否则返回 `false`，让这个调用保持为普通 Java 调用。拿到常量后，C2 用 `unbox_vector` 把 `Vector` 对象参数拆成 Ideal 图中的向量节点，检查 `opr` 对应的 ideal opcode 是否被当前架构支持：

```cpp
  if ((sopc != 0) && !arch_supports_vector(sopc, num_elem, elem_bt, mask_use_type)) {
    log_if_needed("  ** not supported: arity=%d opc=%d vlen=%d etype=%s ismask=%d is_masked_op=%d",
                    n, sopc, num_elem, type2name(elem_bt),
                    is_vector_mask(vbox_klass) ? 1 : 0, is_masked_op ? 1 : 0);
    return false; // not supported
  }
```

`arch_supports_vector` 会同时检查 `sopc`、lane 数、元素类型与掩码使用方式。对带掩码的运算，源码先看当前平台是否有 predicate 能力；没有 predicate 时，再检查 `Op_VectorBlend` 是否可用，用 `blend` 组合实现带掩码语义：

```cpp
  bool use_predicate = is_masked_op && sopc != 0 && arch_supports_vector(sopc, num_elem, elem_bt, VecMaskUsePred);
  if (is_masked_op && !use_predicate && !arch_supports_vector(Op_VectorBlend, num_elem, elem_bt, VecMaskUseLoad)) {
    log_if_needed("  ** not supported: arity=%d opc=%d vlen=%d etype=%s ismask=0 is_masked_op=1",
                    n, sopc, num_elem, type2name(elem_bt));
    return false;
  }
```

通过检查后，`VectorSupport::vop2ideal(oprId)` 把整数操作 id 映射成 Ideal 节点对应的 opcode，`VectorNode::make` 建立向量节点，最后由 `box_vector` 把结果重新装进 `VectorBox` 节点。图建立之后，C2 的寄存器分配和指令选择（Matcher）再把 `VectorNode` 匹配成具体的 AVX/NEON 指令；循环本身仍由 C2 的 loop opts 支配，所以 C2 只会给热方法（tier 4 编译）做替换，解释器和 C1 不会走到这条路径。

### Module Hook and Boxing Elimination

`EnableVectorSupport` 在 `c2_globals.hpp` 里的产品默认值是 `false`（`EXPERIMENTAL` 标志），但启动期模块定义代码会在 `jdk.incubator.vector` 被定义到 boot loader 时自动把它打开：

```cpp
#if COMPILER2_OR_JVMCI
  // Special handling of jdk.incubator.vector
  if (strcmp(module_name, "jdk.incubator.vector") == 0) {
    if (FLAG_IS_DEFAULT(EnableVectorSupport)) {
      FLAG_SET_DEFAULT(EnableVectorSupport, true);
    }
    if (EnableVectorSupport && FLAG_IS_DEFAULT(EnableVectorReboxing)) {
      FLAG_SET_DEFAULT(EnableVectorReboxing, true);
    }
    if (EnableVectorSupport && EnableVectorReboxing && FLAG_IS_DEFAULT(EnableVectorAggressiveReboxing)) {
      FLAG_SET_DEFAULT(EnableVectorAggressiveReboxing, true);
    }
    log_info(compilation)("EnableVectorSupport=%s",            (EnableVectorSupport            ? "true" : "false"));
    log_info(compilation)("EnableVectorReboxing=%s",           (EnableVectorReboxing           ? "true" : "false"));
    log_info(compilation)("EnableVectorAggressiveReboxing=%s", (EnableVectorAggressiveReboxing ? "true" : "false"));
  }
#endif // COMPILER2_OR_JVMCI
```

这一步发生在 `hotspot/share/classfile/modules.cpp` 的模块定义路径上，解释了为什么 `--add-modules jdk.incubator.vector` 不只是「能加载类」，还负责把向量内建和 reboxing 开关切到开启状态。随后 `compile.cpp` 在 `EnableVectorSupport && has_vbox_nodes()` 成立时调用 `PhaseVector::optimize_vector_boxes()`，把 Ideal 图里的 `VectorBox`/`VectorUnbox` 成对消除；否则循环每一轮都会为临时 `Vector` 对象做真实装箱分配，向量 API 的性能优势会被对象分配完全吃掉。这也是为什么查看 `-XX:+PrintOptoAssembly` 或 IGVN 日志时，常常能看到向量计算被拆成一串 `VectorLoad`/`VectorAdd`/`VectorStore` 而没有对象分配。

### Fallback and Correctness

`VectorSupport` 方法的 `@IntrinsicCandidate` 只意味着「C2 可以尝试内建」，不是「一定替换」。以下任一情况都会回到 `defaultImpl`：

- 解释执行方法（还没热到 C2 编译），或使用 C1（`-XX:TieredStopAtLevel=1`、`-Xint` 等）；
- 调用点上的 `vClass`、`eClass`、`length`、掩码不是常量，或向量类尚未初始化；
- 当前 CPU/架构对 `sopc`、lane 数、元素类型或掩码组合不支持（`arch_supports_vector` 返回 false）；
- 方法不在 C2 的编译范围内（例如被去优化或处于低 tier）。

此时字节码调用原样执行 `VectorSupport` 方法体，最终调用 `defaultImpl.apply(...)` 的标量 lambda；结果与向量路径严格一致，只是没有 SIMD 加速。`Vector` javadoc 也明确写了：没有 SIMD 硬件支持的平台同样能正确运行，只是不会有特别的性能收益。因此排查「为什么我的 Vector 代码没变快」时，第一件事是确认方法是否真的被 C2 编译、内建是否成功（可用 `-XX:+PrintIntrinsics`、`-XX:+TraceOpto` 或 hsdis 反汇编查看是否出现 `vaddps`/`vpaddd` 一类指令），而不是先怀疑 API 语义。

## Platform Support and Limitations

`Vector` 的类级 javadoc 在 *Hardware platform dependencies and limitations* 一段给出 JDK 25 的准确边界：

| 平台 | 当前支持情况 |
| :-- | :-- |
| Intel x64 | 优化覆盖至少 AVX2 到 AVX-512；但 **AVX-512 的 mask 寄存器与带 mask 的硬件指令当前不支持**，masked 操作仍走 `blend` 组合 |
| ARM AArch64 | 支持 NEON；API 的 shape 设计已考虑 ARM SVE（128 到 2048 bit），但当前没有 SVE 实现，也没有通用 masking 能力 |
| 其它平台 | 正确运行，但没有 SIMD 特化收益 |
| 浮点超越函数 | `SIN`/`LOG` 等 mathlib 操作没有最优向量指令实现，性能取决于标量回退或库调用 |

其它约束：

- **不可变、value-based**：向量创建后不改；单 lane 修改（`withLane`）产生新向量。不要依赖 `==`、`identityHashCode` 或同步锁语义；比较用 `equals`。
- **只操作 primitive lane**：`Vector<E>` 的泛型 `E` 是装箱类型参数，但实现内部按 primitive lane 存储，不做装箱；不要把 `Vector<Integer>` 当集合存进集合或当对象缓存。
- **孵化模块边界**：包名 `jdk.incubator.vector`、模块名 `jdk.incubator.vector` 在每轮孵化中可能调整 API；升级 JDK 时应以目标版本的 javadoc 与 `jdk.incubator.vector` 源码重新核对，而不是假设 JDK 16 的写法永远不变。

## Relationship to SuperWord and FFM

两条 SIMD 路径的定位不同：

| 维度 | C2 SuperWord 自动向量化 | Vector API（`jdk.incubator.vector`） |
| :-- | :-- | :-- |
| 触发方式 | C2 在 loop opts 的 `auto_vectorize` 中分析计数循环，发现同一基本块内可并行的同构标量操作后做 SLP 向量化 | 程序员显式写 `VectorSpecies` / `Vector` / `VectorMask` 运算 |
| 控制粒度 | 编译器自行决定能否向量化、向量宽度与循环展开；失败就保持标量 | 由代码指定 species、掩码、shuffle、归约位置；尾部处理显式可见 |
| 支持的操作 | 受 SuperWord 模式识别限制，主要覆盖常见数组循环 | 覆盖 `VectorOperators` 目录中的 lane-wise、比较、转换、重排、归约等 |
| 适用场景 | 纯 Java 数组循环想零改动榨取一点 SIMD | 需要稳定利用特定宽度、需要掩码/重排/归约、或希望代码自描述向量语义 |

HotSpot 内两条路径共用后端向量节点（`VectorNode`、`LoadVector`/`StoreVector` 等），但前端入口不同：SuperWord 走 `loopopts.cpp` → `superword.cpp` 的 `VTransform`，Vector API 走 `vectorIntrinsics.cpp` 的内建调用替换。详细机制见 [c2](/docs/CS/Java/JDK/JVM/c2.md)。

与 FFM 的关系在于内存来源：`Vector` 的 `fromMemorySegment`/`intoMemorySegment` 接受 `java.lang.foreign.MemorySegment`，因此向量循环既可以在 Java 数组上跑，也可以直接在 FFM 分配的本机内存段（堆外）上跑，省掉堆内数组与 native 内存之间的拷贝；`ByteOrder` 参数负责端序转换。`Arena` 的生命周期管理、`MemorySegment` 的访问模式与 FFM 边界见 [FFM](/docs/CS/Java/JDK/Basic/FFM.md)。

## Version Timeline

| JDK | 变化 | 说明 |
| :-- | :-- | :-- |
| 16 | JEP 338：Vector API（Incubator） | 首次孵化，模块 `jdk.incubator.vector` |
| 17 | JEP 414：Vector API（第二孵化） | 继续孵化 |
| 18 | JEP 417：Vector API（第三孵化） | 继续孵化 |
| 19 | JEP 426：Vector API（第四孵化） | 源码中一批 API 标 `@since 19`：`Vector.compress` / `expand`、`VectorSpecies.loopBound(long)`、`Vector.intoMemorySegment` 的带 mask 重载等 |
| 20 | JEP 438：Vector API（第五孵化） | 继续孵化 |
| 21 | JEP 448：Vector API（第六孵化） | 继续孵化 |
| 22 | JEP 460：Vector API（第七孵化） | 继续孵化 |
| 23 | JEP 469：Vector API（第八孵化） | 继续孵化 |
| 24 | JEP 489：Vector API（第九孵化） | 继续孵化 |
| 25 | JEP 508：Vector API（第十孵化） | 本页基线；模块仍只导出 `jdk.incubator.vector`，仍用 `--add-modules` 显式解析 |

## Links

- [Basic](/docs/CS/Java/JDK/Basic/Basic.md)
- [FFM](/docs/CS/Java/JDK/Basic/FFM.md)
- [Intrinsics](/docs/CS/Java/JDK/Basic/Intrinsics.md)
- [module](/docs/CS/Java/JDK/Basic/module.md)
- [c2](/docs/CS/Java/JDK/JVM/c2.md)
- [New](/docs/CS/Java/JDK/New.md)

## References

1. [JEP 338: Vector API (Incubator)](https://openjdk.org/jeps/338)
2. [JEP 489: Vector API (Ninth Incubator)](https://openjdk.org/jeps/489)
3. [JEP 508: Vector API (Tenth Incubator)](https://openjdk.org/jeps/508)
4. [jdk.incubator.vector module (Java SE 25 & JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.incubator.vector/module-summary.html)
5. [Vector (Java SE 25 & JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.incubator.vector/jdk/incubator/vector/Vector.html)
6. [OpenJDK jdk25u: VectorSupport.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/jdk/internal/vm/vector/VectorSupport.java)
7. [OpenJDK jdk25u: vectorIntrinsics.cpp (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/opto/vectorIntrinsics.cpp)