## Introduction

**FFM API（Foreign Function & Memory API，`java.lang.foreign`）** 是 JDK 22 正式交付（[JEP 454](https://openjdk.org/jeps/454)）的 native 互操作与堆外内存 API，用来替代两套旧机制：**JNI**（Java 调 native 函数）和 **`sun.misc.Unsafe` / `DirectByteBuffer`**（堆外内存读写）。它在 `java.base` 内，包含 5 个核心抽象：`MemorySegment`（一段内存）、`Arena`（生命周期）、`MemoryLayout`（结构描述）、`Linker`（调用约定与函数句柄）、`SymbolLookup`（符号查找）。

FFM 的设计目标不是「让 Java 直接变成 C」，而是把 native 交互里最容易出事的四件事变成 Java 类型系统与运行时能检查的东西：

- **空间安全**：所有访问都做边界检查，越界抛 `IndexOutOfBoundsException` / `IllegalArgumentException`，不会静默踩内存；
- **时间安全**：访问前校验所属 `Arena` 未关闭，use-after-free 抛 `IllegalStateException`；
- **类型安全**：函数签名由 `FunctionDescriptor` 描述，参数与返回值通过 `MethodHandle` 的 `invokeExact` 做强类型匹配；
- **显式生命周期**：`Arena.ofConfined()` / `ofShared()` 用 try-with-resources 回收，`ofAuto()` 交给 GC，`global()` 永不回收。

<div style="text-align: center;">

![FFM API：Arena 管生命周期，MemorySegment 管边界，Linker 管调用约定](./img/ffm-architecture-sketch.svg)

<p style="text-align: center;">图 1. FFM API：Arena 管生命周期，MemorySegment 管边界，Linker 管调用约定：左半是堆外内存模型，右半是 downcall / upcall 与 native access 校验</p>

</div>

本页只讲 API 契约与可观察行为；`Linker.downcallHandle` / `upcallStub` 背后的 `CallArranger`、`CallingSequence` 绑定配方、`DowncallLinker` / `UpcallLinker` 与 HotSpot 生成的桩代码，另见 [FFM 实现层](/docs/CS/Java/JDK/JVM/FFM.md)。

## Core Abstractions

| 抽象 | 职责 | 关键 API |
| :-- | :-- | :-- |
| `MemorySegment` | 一段连续内存（堆内或堆外），访问带边界与生命周期校验 | `get/set`、`getAtIndex/setAtIndex`、`reinterpret`、`asSlice`、`copy`、`toArray` |
| `Arena` | 分配并管理一组 segment 的生命周期 | `ofConfined()`、`ofShared()`、`ofAuto()`、`global()`、`allocate`、`allocateFrom`、`close()` |
| `MemoryLayout` | 描述内存结构：大小、对齐、字段偏移 | `ValueLayout.JAVA_INT`、`structLayout`、`sequenceLayout`、`paddingLayout`、`varHandle` |
| `Linker` | 平台调用约定；生成 downcall / upcall 方法句柄 | `Linker.nativeLinker()`、`downcallHandle`、`upcallStub`、`defaultLookup()`、`canonicalLayouts()` |
| `SymbolLookup` | 在 native 库里按名字找函数地址 | `defaultLookup()`、`libraryLookup(name, arena)`、`find`、`findOrThrow` |
| `FunctionDescriptor` | 描述 native 函数返回值与参数布局 | `FunctionDescriptor.of`、`ofVoid`、`ofAddress` |
| `SegmentAllocator` | 把 `Arena` 当分配器传给 API 或做切片分配 | `allocate`、`allocateFrom`、`slicingAllocator` |

`ValueLayout` 的常量（如 `JAVA_INT`、`JAVA_LONG`、`ADDRESS`）使用**本机字节序**与默认对齐；跨平台协议/文件格式需要显式字节序时用 `withOrder(ByteOrder.BIG_ENDIAN)`。`ADDRESS` 的宽度由 `Linker.nativeLinker().canonicalLayouts()` 决定：64 位平台是 8 字节，32 位平台是 4 字节。

## Memory Safety Model

### Four Arena Lifetimes

- **`Arena.ofConfined()`**：单线程 arena，只能在创建线程里分配与访问 segment，`close()` 归还内存；性能最好，适合方法内短生命周期调用。
- **`Arena.ofShared()`**：多线程可访问，适合跨线程共享的本机缓冲；调用方要自己协调并发访问，若 `close()` 时仍有线程在访问关联 segment，`close()` 抛 `IllegalStateException`，不会替你等待。
- **`Arena.ofAuto()`**：由 GC 在 segment 不可达后释放，不需要 close；适合长期对象持有的堆外内存，但回收时机不确定。
- **`Arena.global()`**：进程级永不释放的 arena，等于 `malloc` 不 `free`，只适合确实与进程同寿命的少量分配。

关闭后的访问不是未定义行为，而是抛 `IllegalStateException`；close 不是幂等的，重复 close 也抛 `IllegalStateException`。把 segment 传给 native 函数时，**必须保证函数使用期间 Arena 仍存活**。这是 FFM 最常见的生命周期错误：在 `try (Arena arena = Arena.ofConfined()) { ... }` 里拿到 segment，出块后再使用或交给异步线程。

### Layout and VarHandle

`MemoryLayout` 不仅能算大小与偏移，还能生成类型安全的 `VarHandle`：

```java
StructLayout point = MemoryLayout.structLayout(
        ValueLayout.JAVA_INT.withName("x"),
        ValueLayout.JAVA_INT.withName("y"));
VarHandle xHandle = point.varHandle(MemoryLayout.PathElement.groupElement("x"));
try (Arena arena = Arena.ofConfined()) {
    MemorySegment p = arena.allocate(point);
    xHandle.set(p, 0L, 42);
    int x = (int) xHandle.get(p, 0L);
}
```

`PathElement.sequenceElement()` 用于数组/序列布局，`groupElement("name")` 用于结构字段。布局的字段名不是装饰：`varHandle`、`byteOffset` 与 `toString` 都依赖它。

## Calling Native Functions

### Downcall: Java Calling C

`Linker.nativeLinker()` 返回当前平台的 linker，`defaultLookup()` 暴露标准 C 库（以及平台默认库）中的符号。下面的调用与 C 的 `strlen("hello")` 等价：

```java
Linker linker = Linker.nativeLinker();
SymbolLookup stdlib = linker.defaultLookup();

MethodHandle strlen = linker.downcallHandle(
        stdlib.findOrThrow("strlen"),
        FunctionDescriptor.of(ValueLayout.JAVA_LONG, ValueLayout.ADDRESS));

try (Arena arena = Arena.ofConfined()) {
    MemorySegment str = arena.allocateFrom("hello");   // 末尾自动补 '\0'
    long len = (long) strlen.invokeExact(str);
    System.out.println(len);                           // 5
}
```

要点：

- `downcallHandle` 返回的 `MethodHandle` 是强类型签名，`invokeExact` 的实参类型必须与 `FunctionDescriptor` 一致；不一致会抛 `WrongMethodTypeException`。
- `allocateFrom(String)` 使用 **UTF-8** 并追加 NUL 终止符；给 C 函数传字符串时正合适，但给需要长度前缀的协议要自己编码。
- native 函数返回指针时，用 `ValueLayout.ADDRESS` 接收为 `MemorySegment`；对并非由当前 Arena 管理的裸地址调用 `MemorySegment.ofAddress(addr)` 后，**没有边界保护**，`reinterpret(newSize)` 是受限方法，用之前先确认来源与长度。
- `downcallHandle` 既可传 `MemorySegment` 函数地址，也可传 `FunctionDescriptor` 再加 `Option...`；需要变参函数时必须显式声明，见下节。

### Upcall: C Calling Back into Java

C 回调（如 `qsort` 的比较器）通过 `upcallStub` 生成一个 native 可调用的函数指针：

```java
MethodHandle cmp = MethodHandles.lookup().findStatic(
        MyCallbacks.class, "compare", MethodType.methodType(int.class, MemorySegment.class, MemorySegment.class));
FunctionDescriptor cmpDesc = FunctionDescriptor.of(ValueLayout.JAVA_INT, ValueLayout.ADDRESS, ValueLayout.ADDRESS);

try (Arena arena = Arena.ofConfined()) {
    MemorySegment cmpFn = linker.upcallStub(cmp, cmpDesc, arena);
    // 把 cmpFn 作为 ADDRESS 传给 qsort 一类的 native 函数
}
```

upcall stub 的生命周期绑定到传入的 `Arena`，arena 关闭后 C 侧再调用就是未定义行为；不要把栈上 arena 里的 stub 存进全局结构。回调里抛出的 Java 异常不会直接穿过 C 边界，需要在上层捕获并转成返回值/错误码。

## Linker Options and Platform Details

### Variadic Functions

C 变参函数（`printf`、`ioctl` 等）需要告诉 linker 从哪个参数开始是变参：

```java
MethodHandle printf = linker.downcallHandle(
        linker.defaultLookup().findOrThrow("printf"),
        FunctionDescriptor.of(ValueLayout.JAVA_INT, ValueLayout.ADDRESS, ValueLayout.JAVA_INT, ValueLayout.JAVA_INT, ValueLayout.JAVA_INT),
        Linker.Option.firstVariadicArg(1));   // 第 0 个参数是格式串，第 1 个起为变参

try (Arena arena = Arena.ofConfined()) {
    int n = (int) printf.invokeExact(arena.allocateFrom("%d plus %d equals %d"), 2, 2, 4);
}
```

变参部分的参数类型与提升规则（如 `float` 提升为 `double`、小于 `int` 的整数提升为 `int`）由平台 ABI 决定，`Linker` 会按 `FunctionDescriptor` 的布局处理；写错提升规则会读到垃圾值。

### Capturing `errno` / `GetLastError`

C 函数常通过线程局部错误码报告失败，需要 `captureCallState`：

```java
Linker.Option ccs = Linker.Option.captureCallState("errno");
MethodHandle open = linker.downcallHandle(openAddr, FunctionDescriptor.of(ValueLayout.JAVA_INT, ValueLayout.ADDRESS, ValueLayout.JAVA_INT), ccs);

StructLayout stateLayout = Linker.Option.captureStateLayout();
VarHandle errnoHandle = stateLayout.varHandle(MemoryLayout.PathElement.groupElement("errno"));
try (Arena arena = Arena.ofConfined()) {
    MemorySegment state = arena.allocate(stateLayout);
    int fd = (int) open.invokeExact(state, arena.allocateFrom(path), 0);
    int errno = (int) errnoHandle.get(state, 0L);
}
```

`captureCallState` 给 downcall 句柄**前置**一个 `MemorySegment` 参数；`captureStateLayout()` 的平台字段名不同（Linux 是 `errno`，Windows 是 `GetLastError` 等），不要在代码里跨平台硬编码字段名。

### Critical Option

`Linker.Option.critical(boolean allowHeapAccess)` 告诉 JVM 目标函数很短、不会回调 Java、不会长时间阻塞，从而允许更激进的内联与线程状态优化；错误地标在长耗时/会回调 Java 的函数上会导致严重问题。`allowHeapAccess=true` 时允许把**堆内** `MemorySegment`（来自数组或 `byte[]`）传给 native 函数，否则默认只能传堆外 segment。

## Restricted Methods and Native Access

FFM API 能绕过 JVM 的安全边界直接调 native，因此从 JDK 22 起部分方法是 **restricted methods**（`@Restricted`）：`Linker.downcallHandle`、`Linker.upcallStub`、`MemorySegment.reinterpret` 等。没有开启 native access 时调用会抛 `IllegalCallerException`（JDK 24 起 [JEP 472](https://openjdk.org/jeps/472) 同时把 JNI 纳入告警与 `--enable-native-access` 体系）。

开启方式：

```shell
# 命令行给未命名模块放行（大多数应用）
java --enable-native-access=ALL-UNNAMED -jar app.jar

# 给具名模块放行
java --enable-native-access=com.example.nativeapp -p mods -m com.example.nativeapp
```

`ALL-UNNAMED` 覆盖 classpath 上的代码；具名模块需要逐个列出。JDK 25 上未放行时的行为是**启动/调用时告警**（未来版本将收紧为拒绝），因此构建脚本里应显式加上 `--enable-native-access`，不要依赖默认放行。`Linker` 本身的创建与 `MemorySegment` 普通读写不受限，只有 downcall/upcall 和 `reinterpret` 这些跨边界操作受限。

## FFM vs JNI

| 维度 | JNI | FFM API |
| :-- | :-- | :-- |
| native 声明 | 需要 `javac -h` 生成头文件、手写 C 胶水 | 用 `FunctionDescriptor` 在 Java 侧声明签名，不需要头文件 |
| 内存访问 | 裸指针 + `Get*ArrayElements` 等，越界是未定义行为 | `MemorySegment` 边界 + Arena 生命周期检查 |
| 类型映射 | C 类型 ↔ JNI 类型手工转换，`jstring`/`jobject` 引用管理繁琐 | `MemoryLayout` + `MethodHandle`，常见类型直接映射 |
| 回调 Java | `JNIEnv` 反射式调用，易忘局部引用释放 | `upcallStub` 生成函数指针，回调仍是 Java `MethodHandle` |
| 适用场景 | 已有 native 库胶水、需要 `JNIEnv` / `jvmti` / 线程 attach 等 JNI 专属能力 | 新代码、直接调 C 库、堆外内存与结构化数据访问 |

两者可以在同一进程共存；已有 JNI 库不必一次性迁完。需要 `JNIEnv`、`JavaVM`、JNI 线程附着、`GetFieldID` 之类能力时仍要用 [JNI](/docs/CS/Java/JDK/Basic/JNI.md)。FFM 的 upcall 也不等于 JNI 的 `JNIEnv` 回调，复杂对象访问仍优先留在 Java 侧。

## Version Baseline

| 版本 | 变化 |
| :-- | :-- |
| JDK 17–18 | 孵化阶段（JEP 412 / 419，`jdk.incubator.foreign`） |
| JDK 19–21 | 预览阶段（JEP 424 / 434 / 442）；`Arena` / `MemorySegment` / `Linker` 形状逐步稳定 |
| JDK 22 | **终版**（JEP 454），`java.lang.foreign` 进入 `java.base`；同版本引入 `jdk.incubator.foreign` 之外的稳定 API |
| JDK 24 | JEP 472：限制 JNI 使用，和 FFM 一起走 `--enable-native-access` 告警体系 |
| JDK 25 | `java.lang.foreign` 为 GA；核心 API 稳定，`@Restricted` 方法仍需要 native access 放行 |

本页示例按 **JDK 25** 编写；`firstVariadicArg`、`captureCallState`、`critical` 等 linker 选项在当前基线均可用。JDK 22 之前的预览 API 名称与包路径不同（`jdk.incubator.foreign`），升级时不能只改 import。

## Common Pitfalls

- **Arena 已关闭还使用 segment**：FFM 抛 `IllegalStateException`，但 native 侧若保存了地址继续访问是未定义行为；跨异步边界时把 segment 和 arena 的寿命一起管理，或改用 `ofShared` / `ofAuto`。
- **把堆内 segment 当 native 内存传**：默认只有堆外 segment 能传给 downcall；需要 heap access 时用 `Option.critical(true)` 或先 `arena.allocateFrom` 拷贝到堆外。
- **忽略字节序与对齐**：`JAVA_INT` 是本机字节序；与网络/文件/其他端交互时用 `withOrder(ByteOrder.BIG_ENDIAN)`，结构体布局用 `MemoryLayout.structLayout` 显式对齐，别用 `allocate(n).asSlice(offset)` 手工算偏移。
- **`MemorySegment.ofAddress` 后没有边界**：裸地址转 segment 后，`reinterpret(size)` 才能限定边界；尺寸从 native 侧可信 API 获取，别用超大值，否则边界检查失效。
- **`upcallStub` 的 Arena 过早关闭**：stub 是 native 可调用指针，Arena 必须活到 native 库不再回调为止。
- **变参 / `errno` 写错**：`printf` 忘记 `firstVariadicArg`、`errno` 忘记 `captureCallState`，通常会得到随机返回值或读错错误码；先在小工具里验证 ABI。
- **没有 `--enable-native-access`**：JDK 25 上会告警，未来版本会拒绝；发版脚本里统一加上，具名模块要逐一列出。
- **在热路径反复 `systemLinker`/`downcallHandle`**：`Linker.nativeLinker()` 可缓存，downcall 句柄也是不可变的，构造一次复用；每次调用都查找符号会放大开销。

## Links

- [JNI](/docs/CS/Java/JDK/Basic/JNI.md) — 传统 native 边界与迁移对照
- [unsafe](/docs/CS/Java/JDK/Basic/unsafe.md) — 堆外内存旧路径，JEP 471 起弃用内存访问方法
- [FFM 实现层](/docs/CS/Java/JDK/JVM/FFM.md) — Linker 内部：CallingSequence / Binding 配方与 HotSpot 桩生成
- [Direct Buffer](/docs/CS/Java/JDK/IO/Direct_Buffer.md) — NIO 堆外内存与 `MaxDirectMemorySize`
- [Security](/docs/CS/Java/JDK/Basic/Security.md) — native access 与 SecurityManager 退场后的边界
- [JDK](/docs/CS/Java/JDK/JDK.md) — 版本基线与模块总览

## References

1. [JEP 454: Foreign Function & Memory API](https://openjdk.org/jeps/454)
2. [JEP 472: Prepare to Restrict the Use of JNI](https://openjdk.org/jeps/472)
3. [Java SE 25 API: java.lang.foreign](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/foreign/package-summary.html)
4. [Java SE 25 API: Linker](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/foreign/Linker.html)
5. [OpenJDK jdk25u: java/lang/foreign](https://github.com/openjdk/jdk25u/tree/jdk-25.0.5-ga/src/java.base/share/classes/java/lang/foreign)