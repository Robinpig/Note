## Introduction

[JVM 枢纽页](/docs/CS/Java/JDK/JVM/JVM.md) 从架构视角给出了运行时数据区的分区表；本篇往下钻一层，回答 HotSpot 里每个区**由谁分配、里面放什么 C++ 对象、什么时候释放、出错时表现成什么**。

JVMS 定义的是逻辑模型：程序计数器、Java 虚拟机栈、堆、方法区、本地方法栈五个区，加上归入方法区的运行时常量池。HotSpot 的实现并不与之一一对应：

- 方法区在 JDK 8 起由 **Metaspace** 承担，位于 native memory（JDK 7 起字符串常量池与静态字段已移到堆）；
- **Java 虚拟机栈与本地方法栈在 HotSpot 中合并**为每个 Java 线程的一块 OS 栈，JNI 的 C 帧直接叠加在上面；
- **CodeCache、直接内存**不属于 JVMS 五区，但都是进程 native 内存的一部分，线上内存估算必须算进去；
- 运行时常量池在 HotSpot 里拆成元数据侧的 `ConstantPool`、`ConstantPoolCache` 与堆上的 `resolved_references`。

对象分配的快慢路径与 TLAB 细节见 [JVM 的 Object Allocation 章节](/docs/CS/Java/JDK/JVM/JVM.md?id=object-allocation) 与 [TLAB](/docs/CS/Java/JDK/JVM/TLAB.md)；栈帧的逐字段拆解见 [frame](/docs/CS/Java/JDK/JVM/frame.md)；类元数据分配器见 [Metaspace](/docs/CS/Java/JDK/JVM/Metaspace.md)。

## Version Baseline

> [!NOTE]
>
> 本篇以 **JDK 25 LTS**（源码基线 `jdk-25.0.5-ga`）的 HotSpot 为准，规范口径取 JVMS SE 25。跨 LTS 的结构变化以 [JVM 版本基线](/docs/CS/Java/JDK/JVM/JVM.md?id=version-baseline) 为准：JDK 7 把 interned String 与静态字段移到堆；JDK 8 移除永久代改为 Metaspace（JEP 122）；JDK 24 引入紧凑对象头实验、25 转产品但默认关闭，默认开启要到 JDK 27 的 JEP 534；JDK 25 虚拟线程可使用堆上 `StackChunk` 保存挂起栈。

## Address Space and Ownership

![JVM 运行时数据区：JVMS 抽象与 HotSpot 载体](./img/runtime-areas-hotspot-sketch.svg)

<p style="text-align: center;">图 1. JVMS 五区与 HotSpot 落地：读法是左侧为进程共享的 Heap、Metaspace、CodeCache 与直接内存，右侧为每线程私有的合并 OS 栈、TLAB 与 PC 状态；排查时先按共享性分流，再按 native/堆内归属选择命令</p>

| JVMS 区域 | HotSpot 载体 | 共享性 | 分配 / 释放 | 典型错误 | 深入阅读 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| Heap（堆） | `CollectedHeap`（默认 G1，Region 化） | 进程共享 | JVM 启动创建；GC 回收对象，堆可按 `-Xms/-Xmx` 伸缩 | `OutOfMemoryError: Java heap space` | [JVM](/docs/CS/Java/JDK/JVM/JVM.md)、[GC](/docs/CS/Java/JDK/JVM/GC/GC.md) |
| Method Area（方法区） | `Metaspace` 中的 `InstanceKlass`、`Method`、`ConstantPool` | 进程共享 | native memory 按 `ClassLoaderData` / `MetaspaceArena` 分配；类卸载时整块回收 | `Metaspace`、`Compressed class space` | [Metaspace](/docs/CS/Java/JDK/JVM/Metaspace.md) |
| Run-Time Constant Pool | 每类一份 `ConstantPool` + `ConstantPoolCache` | 随类共享 | 类加载时创建，随类卸载释放；缓存项运行时惰性解析 | `NoSuchMethodError`、`NoClassDefFoundError` 等 | [ClassFile](/docs/CS/Java/JDK/JVM/ClassFile.md) |
| PC Register | `JavaThread` 的 anchor、解释器 bcp、编译帧返回 PC | 线程私有 | 随线程创建；硬件 PC 由 OS 上下文切换保存 | 线程转储中栈顶位置 | [Thread](/docs/CS/Java/JDK/JVM/Thread.md)、[frame](/docs/CS/Java/JDK/JVM/frame.md) |
| JVM Stack | 每 `JavaThread` 一块 OS 栈上的解释器/编译帧 | 线程私有 | 线程创建时保留，`-Xss` 控制大小 | `StackOverflowError` | [Stack](/docs/CS/Java/JDK/JVM/Stack.md) |
| Native Method Stack | HotSpot **不单独分配**，与 JVM Stack 合并 | 线程私有 | 同一块 OS 栈上的 JNI/C 帧 | 原生栈溢出可能直接崩溃 | [JavaCall](/docs/CS/Java/JDK/JVM/JavaCall.md) |
| TLAB（HotSpot 概念） | `ThreadLocalAllocBuffer` | 线程私有 | 每次分配从 Eden region 切分，退役时填 filler | 分配抖动、TLAB refill | [TLAB](/docs/CS/Java/JDK/JVM/TLAB.md) |
| CodeCache（不属于 JVMS） | `CodeCache` / `CodeHeap` 中的 `nmethod`、Stub、Adapter | 进程共享 | native memory；类卸载/失效编译代码被回收 | `CodeCache is full` | [CodeCache](/docs/CS/Java/JDK/JVM/CodeCache.md) |
| Direct Memory（不属于 JVMS） | `DirectByteBuffer` 堆外内存、FFM `Arena`、本地库 | 进程共享 | `Unsafe`/native 分配，`Cleaner`/`Arena.close` 释放 | `OutOfMemoryError: Direct buffer memory` | [unsafe](/docs/CS/Java/JDK/Basic/unsafe.md)、[FFM](/docs/CS/Java/JDK/Basic/FFM.md) |

## Heap

JVMS 把堆描述为所有线程共享的运行时区域，所有类实例与数组都从堆中分配，堆由自动内存管理系统回收，内存不必连续，但要求超过可用量时抛出 `OutOfMemoryError`。HotSpot 把这些要求落在 `CollectedHeap` 及其子类（默认 `G1CollectedHeap`）上：

- **创建时机**：`Threads::create_vm` 走到 `init_globals()`（`runtime/init.cpp`）时调用 `universe_init()`；此时 CodeCache 与初始 stub 已就绪，`universe_init` 完成堆参数解析、收集器创建与初始化，再初始化全局 TLAB 上限与 Metaspace。
- **参数与创建分离**：`GCConfig::arguments()->initialize_heap_sizes()` 先按 `-Xms/-Xmx/-XX:MaxRAMPercentage`、容器配额等算出堆大小；`GCConfig::arguments()->create_heap()` 根据 `-XX:+UseG1GC` 等选择收集器并构造 `CollectedHeap`；最后 `initialize()` 保留地址空间、按收集器布局切分 Region 与分代。
- **逻辑分代与物理 Region**：JVMS 并不规定分代；HotSpot G1 把堆切成等大 Region，逻辑上划分 Eden、Survivor、Old、Humongous，详见 [G1](/docs/CS/Java/JDK/JVM/GC/G1.md)。早期 CMS/Parallel/Serial 的分代布局是连续空间，读旧资料时要区分。

```cpp
  GCConfig::arguments()->initialize_heap_sizes();

  jint status = Universe::initialize_heap();
  if (status != JNI_OK) {
    return status;
  }

  Universe::initialize_tlab();

  Metaspace::global_initialize();
```

`Universe::initialize_heap` 自身只做收集器无关的装配，把具体堆布局交给 `CollectedHeap::initialize()`：

```cpp
jint Universe::initialize_heap() {
  assert(_collectedHeap == nullptr, "Heap already created");
  _collectedHeap = GCConfig::arguments()->create_heap();

  log_info(gc)("Using %s", _collectedHeap->name());
  return _collectedHeap->initialize();
}
```

几个容易混淆的堆细节：

- **压缩指针**：64 位 HotSpot 在堆小于约 32 GB 时默认开启 `UseCompressedOops`，对象内的引用用 32 位偏移编码，对象大小与对象头布局因此变化，见 [Object_Header](/docs/CS/Java/JDK/JVM/Object_Header.md)。
- **reserved 与 committed**：`-Xmx` 是最大可提交堆上限，不是启动就占满物理内存；是否 PreTouch（`-XX:+AlwaysPreTouch`）、G1 是否逐步提交 Region 影响 RSS，容器内存估算应按实际 committed 加堆外。
- **堆是 GC 的主要触发源**：分配失败、Humongous 分配、并发标记周期都会与堆状态联动，见 [JVM 的 Object Allocation](/docs/CS/Java/JDK/JVM/JVM.md?id=object-allocation) 与 [TLAB](/docs/CS/Java/JDK/JVM/TLAB.md)。
- **观察入口**：`jcmd <pid> GC.heap_info` 查看当前收集器、Region/分代使用；`jcmd <pid> GC.heap_dump` 导出堆转储；`-Xlog:gc*` 观察每次回收前后占用。

## Method Area and Metaspace

JVMS 要求方法区由所有线程共享，保存每个类的运行时常量池、字段与方法数据、方法与构造器的字节码，以及类/接口初始化与实例初始化的特殊方法代码；内存不足时抛出 `OutOfMemoryError`。HotSpot 的落地经历了两个阶段：

- **JDK 7 之前**：类元数据、interned String 与静态变量都在永久代（PermGen）中，由 HotSpot 分代收集器一起管理；永久代大小用 `-XX:MaxPermSize` 指定，容量不足是常见的 `PermGen space` OOM。
- **JDK 7**：interned String 与类静态变量移入 Java 堆（`java.lang.String` 对象和 `InstanceMirrorKlass` 的静态字段镜像），符号 `Symbol` 移到 native memory。
- **JDK 8 起（JEP 122）**：永久代移除，类元数据改由 **Metaspace** 在 native memory 中分配；`-XX:MaxPermSize` 在 JDK 8 会被告警忽略，后续版本变成未识别选项。

在 JDK 25 的 HotSpot 中，方法区的核心对象与分配层次是：

- **`InstanceKlass`**：类在 VM 侧的核心元数据，保存常量池指针、字段布局、方法表、vtable/itable、嵌套类与注解等，属于 Klass 层次，相关布局见 [Oop-Klass](/docs/CS/Java/JDK/JVM/Oop-Klass.md) 与 [Method](/docs/CS/Java/JDK/JVM/Method.md)。
- **`Method` 与 `ConstMethod`**：方法的入口、访问标志、异常表等在 `Method` 中，字节码、`max_locals`、`max_stack`、局部变量表与 `StackMapTable` 等在 `ConstMethod` 中；两者都在 Metaspace。
- **`ConstantPool` 与 `ConstantPoolCache`**：每类一份，前者是只读符号常量主体，后者保存运行期解析缓存，见下一节。
- **ClassSpace 与 non-class space**：启用压缩类指针时，`InstanceKlass` 等 Klass 指针放在低地址的 `ClassSpace`（`CompressedClassSpaceSize` 默认 1 GB，64 位上限 4 GB），方法、常量池、注解等其他元数据放在非类空间；`MaxMetaspaceSize` 默认 `max_uintx`（不设硬上限），由容器/物理内存约束。
- **按类加载器管理**：每个类加载器对应 `ClassLoaderData`，其元数据从该加载器的 `MetaspaceArena` / 共享的 `MetaspaceContext` 分配；类加载器死亡、类卸载时整块释放，因此元空间泄漏通常对应类加载器泄漏（动态代理、反射生成类、脚本引擎缓存）。Chunk 树、Arena 与 FreeBlocks 细节见 [Metaspace](/docs/CS/Java/JDK/JVM/Metaspace.md)。

常见错误与排查：

- `OutOfMemoryError: Metaspace`：`-XX:MaxMetaspaceSize` 设得太小，或类加载器泄漏导致类元数据只增不减；用 `jcmd <pid> VM.metaspace` 查看 total/used/committed 与各 `ClassLoaderData`，必要时 `-Xlog:class+unload=info`。
- `OutOfMemoryError: Compressed class space`：压缩类指针空间耗尽（默认上限 1 GB），常见于大量类或元数据膨胀；可评估 `-XX:CompressedClassSpaceSize`、`-XX:-UseCompressedClassPointers`（JDK 25 已弃用，务必评估代价）或先查类加载泄漏。
- 大量反射/动态代理生成的类会同时推高 Metaspace 与 `ClassLoaderData`，也会让 CodeCache 增长，排查时要分区分账，不能只看堆。

## Run-Time Constant Pool

运行时常量池是 JVMS 中**每个类型一份**的运行期结构，对应 class 文件的 `constant_pool` 表；它保存编译期数值字面量、字符串字面量以及运行期才解析的类、字段、方法、接口方法与 `invokedynamic` 符号引用。HotSpot 并没有在运行期保留一份可直接查表的“类文件常量池”，而是把它拆成三部分：

1. **`ConstantPool`（Metaspace）**：保存 `u1 _tags[]` 与常量操作数数组、`_pool_holder`、已解析的 `Klass*` 数组 `_resolved_klasses` 与 `BootstrapMethods` 信息；名字与描述符不存 `String`，而是 intern 成 native 的 `Symbol*`。CDS 归档时这部分主体可按只读共享。
2. **`ConstantPoolCache`（Metaspace）**：保存运行期会变化的信息。类文件常量池主体只读，所以字段/方法/`invokedynamic` 的解析结果、变化中的方法入口与对象引用被挪到独立的缓存数组里。解释器执行 `getfield`/`invokevirtual`/`ldc` 等指令时，字节码中的常量池索引会被改写成 cache 索引，直接命中缓存项。
3. **`resolved_references`（堆上的对象句柄数组）**：`ldc` 加载的 `String` 字面量、方法句柄常量、动态常量等最终是 Java 堆对象，不能在 Metaspace 中存裸 `oop`，因此由 `ConstantPoolCache` 里的 `OopHandle` 数组持有，GC 负责标记与保活。

```cpp
  ConstantPool*   _constant_pool;          // the corresponding constant pool

  // The following fields need to be modified at runtime, so they cannot be
  // stored in the ConstantPool, which is read-only.
  // Array of resolved objects from the constant pool and map from resolved
  // object index to original constant pool index
  OopHandle            _resolved_references;
  Array<u2>*           _reference_map;

  // RedefineClasses support
  uint64_t             _gc_epoch;

  Array<ResolvedIndyEntry>*   _resolved_indy_entries;
  Array<ResolvedFieldEntry>*  _resolved_field_entries;
  Array<ResolvedMethodEntry>* _resolved_method_entries;
```

![运行时常量池：ConstantPool、Cache 与 Symbol/String 表](./img/runtime-constant-pool-resolution-sketch.svg)

<p style="text-align: center;">图 2. 运行时常量池的拆分：读法是左侧 class 文件常量池进入 Metaspace 的 ConstantPool，经链接解析后写入 ConstantPoolCache 的字段/方法/indy 缓存；需要 Java 对象时由 resolved_references 持有堆对象，Utf8 名字进入 native SymbolTable，字符串字面量进入 StringTable 与堆</p>

### Resolution and Cache

- **符号引用到直接引用**：类加载的解析阶段把 `CONSTANT_Class`、`Fieldref`、`Methodref` 等符号引用解析为 `Klass*`、字段偏移或 `Method*`；解析是惰性的，首次执行相关字节码时触发，失败会抛 `NoClassDefFoundError`、`NoSuchMethodError`、`NoSuchFieldError` 或 `IncompatibleClassChangeError`。
- **缓存索引**：字节码重写（rewrite）后，原本的 `constant_pool_index` 指向 `ConstantPoolCache` 中的条目；解释器帧里同时保存 `Method*` 和 `ConstantPoolCache*`（`frame_x86.hpp` 中的 `cache_offset`），所以每次字段访问不需要重新查 `InstanceKlass` 的方法表或字段布局。
- **`resolved_references` 与 GC**：数组里的元素是 GC 根的一部分还是仅由缓存持有的强引用？`resolved_references` 是堆内的普通对象数组，由 `ConstantPoolCache` 通过 `OopHandle` 指向；GC 会沿着类元数据中的 `OopHandle` 遍历到这些对象。类卸载时随 `ConstantPoolCache` 一起释放句柄。

### SymbolTable and StringTable

“名字”和“字符串对象”在 HotSpot 中不是一回事：

| 结构 | 所在区域 | 存什么 | 默认规模（JDK 25，64 位） |
| :-- | :-- | :-- | :-- |
| `SymbolTable` | native memory | 类名、方法名、描述符等 `Symbol`，由 `Utf8` 常量 intern 得到 | `-XX:SymbolTableSize` 默认 32768（实验开关） |
| `StringTable` | native 桶数组 + Java 堆 `String` 对象 | 字符串字面量与 `String.intern()` 的 canonical 实例 | `-XX:StringTableSize` 默认 65536 |

- 大量字符串 `intern()` 或大量动态生成类名会让对应表膨胀；`-XX:+PrintStringTableStatistics` 可在退出时打印桶数、条目数与装载因子。
- `StringTable` 中的 `String` 是堆对象，受 GC 管理；`SymbolTable` 的 `Symbol` 是 C++ 元数据，随类卸载和符号引用释放而回收，不能用堆转储分析。

## Program Counter Register

JVMS 规定每个 Java 线程有自己的程序计数器，任一时刻线程只执行一个方法；非 `native` 方法执行时，PC 指向当前字节码指令地址；`native` 方法执行时 PC 值未定义。HotSpot 的实现要按执行模式区分：

- **没有“每线程一块硬件 PC”**：线程被 OS 调度时硬件 PC 由内核保存在线程上下文中；HotSpot 额外维护的是可被栈遍历器读取的逻辑 PC。
- **解释执行**：模板解释器用寄存器保存当前字节码指针 `bcp`，栈帧中也有 `bcp_offset` 槽位；Java 线程进入 VM 或 safepoint 时，锚点（anchor）保存 `last_Java_sp`、`last_Java_pc` 等字段，供 VM 线程栈扫描。
- **编译执行**：C1/C2 生成的 `nmethod` 按机器指令执行，`frame::pc()` 从返回地址槽读取调用点之后的下一条指令地址，再通过 `CodeBlob`/`nmethod` 定位所属方法、OOP map 与 handler。
- **native 方法**：按 JVMS 语义 PC 未定义；HotSpot 在 `JavaThread` 状态切换与 `JavaCallWrapper` 中保存进入 native 前的 Java 锚点，返回时恢复，因此 `jstack` 仍能把 native 调用与 Java 调用栈拼起来。
- **虚拟线程**：挂起时帧异步冻结到堆上 `StackChunk`，其中的帧指针与内部地址使用相对偏移（`frame::_offset_sp`），恢复时再重定位，见 [StackChunk](/docs/CS/Java/JDK/JVM/StackChunk.md)。

排查时不要把 JVMS 的 PC 理解成 `jstack` 第一行字符串；线程转储展示的是 `java.lang.Thread.State` 与栈帧，VM 内部状态机与 safepoint 状态见 [Thread](/docs/CS/Java/JDK/JVM/Thread.md) 与 [Safepoint](/docs/CS/Java/JDK/JVM/Safepoint.md)。

## Java Virtual Machine Stack and Native Method Stack

JVMS 把两者分开：每个 Java 线程有私有的 Java 虚拟机栈，保存调用帧；本地方法栈用于 `native` 方法，规范允许把两者合并，也允许不提供本地方法栈。HotSpot 采取的是**合并实现**：每个 `JavaThread` 只有一块 OS 线程栈，Java 方法帧与 JNI/C 帧都在这块栈上向下增长。

```cpp
void JavaThread::run() {
  // initialize thread-local alloc buffer related fields
  initialize_tlab();

  _stack_overflow_state.create_stack_guard_pages();

  cache_global_variables();
```

- **`-Xss`**：设置线程栈保留大小；它同时约束 Java 递归深度与 JNI 调用深度，不是只作用于 Java 栈。线程很多时还要注意“线程数 × 栈大小”的地址空间与驻留开销。
- **保护页**：`StackOverflow` 在线程栈低地址端维护红/黄/保留页与 shadow zone（由 `StackRedPages`、`StackYellowPages`、`StackReservedPages`、`StackShadowPages` 等展开为页大小）；Java 代码执行栈检查/bang 到保护区时触发 `StackOverflowError`。栈溢出后保护页会被临时解除、异常处理完再重新 guard，避免同一线程在异常处理中再次溢出。
- **native 溢出的边界**：JNI/C 代码自身栈溢出属于原生崩溃路径，可能直接触发 JVM fatal error 或段错误，不能保证转成 Java 异常；写递归 JNI/FFM 回调时必须自己控制深度，不能指望 `-Xss` 无限兜底。
- **线程栈与虚拟线程**：虚拟线程不各自占用一块 OS 栈；它在载体线程栈上运行，阻塞挂起时把 Java 帧冻结到堆上 `StackChunk`，原生帧仍然 pin 住载体线程。

![HotSpot 线程栈：合并的 Java/native 栈与帧布局](./img/runtime-stack-frame-layout-sketch.svg)

<p style="text-align: center;">图 3. HotSpot 线程栈与帧布局：读法是左侧从高地址的调用者帧向下看局部变量、解释器帧头、monitor 与操作数栈、JNI 共享帧，再到低地址端保护区；右侧对比解释器帧的固定槽位与编译帧的寄存器/溢出槽，排查栈溢出时先看是 Java 递归还是原生调用深度</p>

### Frame Layout

`frame` 是物理栈帧抽象，可能来自解释器、编译代码、stub 或 native 调用；`vframe` 是源码级抽象，因为内联会让一个物理帧对应多个 Java 方法。JVMS 的局部变量表、操作数栈与动态链接在 HotSpot 解释器帧里都有固定槽位，x86-64 的布局注释如下：

```cpp
// Layout of asm interpreter frame:
//    [expression stack      ] * <- sp
//    [monitors              ]   \
//     ...                        | monitor block size
//    [monitors              ]   /
//    [monitor block size    ]
//    [byte code pointer     ]                   = bcp()                bcp_offset
//    [pointer to locals     ]                   = locals()             locals_offset
//    [constant pool cache   ]                   = cache()              cache_offset
//    [methodData            ]                   = mdp()                mdx_offset
//    [klass of method       ]                   = mirror()             mirror_offset
//    [Method*               ]                   = method()             method_offset
//    [last sp               ]                   = last_sp()            last_sp_offset
//    [old stack pointer     ]                     (sender_sp)          sender_sp_offset
//    [old frame pointer     ]   <- fp           = link()
```

- **局部变量表（locals）**：长度由 `Code` 属性的 `max_locals` 决定；`instance` 方法 slot 0 是 `this`，参数从 slot 1 起按声明顺序占连续槽；`long`/`double` 占两个连续槽，可以用较小下标访问；局部变量块内允许复用生命周期不重叠的槽位。解释器按局部变量槽读写，C1/C2 编译后局部变量主要放寄存器，溢出时才写入栈槽。
- **操作数栈（expression stack）**：栈式执行的工作区，深度由 `max_stack` 决定；解释器用 `sp` 指向栈顶，并借助 TOS 缓存避免每次压栈都写内存（见 [RuntimeSupport](/docs/CS/Java/JDK/JVM/RuntimeSupport.md)）。编译代码没有固定的字节码操作数栈，参数、中间结果与溢出值由调用约定和寄存器分配器安排在寄存器和栈槽中。
- **monitor 块**：方法内 `synchronized` 块会在解释器帧分配 monitor 记录，编译代码则使用 `BasicLock`/`ObjectMonitor` 相关结构，具体锁状态见 [Object_Header](/docs/CS/Java/JDK/JVM/Object_Header.md) 与 [synchronized](/docs/CS/Java/JDK/Concurrency/synchronized.md)。
- **动态链接**：帧里保存 `Method*` 与 `ConstantPoolCache*`，通过它们把字节码中的符号索引解析成方法指针或字段偏移；`methodData` 存 profile 数据供 C1/C2 做类型推测与去优化。
- **帧间关系**：调用者帧通过 `sender_sp` 与返回地址找到被调用者；`fp` 是当前帧基址，`sp` 指向当前栈顶。编译帧只保留自己的返回地址、保存的 `rbp`、溢出槽、出参区与 OOP map，不再有 `bcp`/`locals` 这类固定解释器槽位。

## Direct Memory and Other Native Areas

直接内存不在 JVMS 的运行时数据区中，但在 HotSpot 进程里占有真实内存，线上问题经常与堆混淆：

- **NIO Direct Buffer**：`ByteBuffer.allocateDirect` 在堆外分配并返回 `DirectByteBuffer`，Cleaner 在对象不可达后释放堆外块；NIO 的 `Bits` 类用 `RESERVED_MEMORY` / `TOTAL_CAPACITY` 记录用量，`-XX:MaxDirectMemorySize` 限制的是总容量配额而非所有 native 内存。
- **默认值语义**：`MaxDirectMemorySize` 的产品默认值是 `0`，表示“未显式设置”；此时 `VM.maxDirectMemory()` 回退到 `Runtime.getRuntime().maxMemory()`。只有显式指定正数时才按指定值限制 NIO 直接缓冲。
- **FFM 与本地库**：FFM 的 `Native Memory Segment` 走 FFM 自己的 `Arena` 生命周期，本地库、Netty 部分内部池化分配也可能绕过 `Bits` 记账；它们受 OS、容器限制与进程地址空间约束，不保证被 `MaxDirectMemorySize` 拦住。
- **CodeCache**：JIT 生成的 `nmethod`、解释器桩与 Adapter 存放在 native memory 的 CodeCache 中，不属于堆/方法区但会占用 RSS 与容器内存，管理细节见 [CodeCache](/docs/CS/Java/JDK/JVM/CodeCache.md)。
- **排查**：`-XX:NativeMemoryTracking=summary` 配合 `jcmd <pid> VM.native_memory summary` 可把 Metaspace、CodeCache、线程栈、Internal/Other 等分开；`OutOfMemoryError: Direct buffer memory` 优先查直接缓冲与 Cleaner 回收，容器退出码 137 则优先查 cgroup 限制与 RSS。

## Observability and Failure Mapping

| 区域 | 常用命令 / 开关 | 典型症状 | 先看什么 |
| :-- | :-- | :-- | :-- |
| Heap | `jcmd <pid> GC.heap_info`、`-Xlog:gc*`、`jcmd <pid> GC.heap_dump` | `Java heap space`、GC 频繁、停顿长 | 堆使用曲线、对象直方图、GC 日志 |
| Metaspace | `jcmd <pid> VM.metaspace`、`-Xlog:class+unload=info` | `Metaspace`、`Compressed class space` | 类加载器数量、已用/已提交、卸载速率 |
| Run-Time Constant Pool | 类加载日志、`-XX:+PrintStringTableStatistics` | 字符串去重/驻留异常、解析异常 | `StringTable`/`SymbolTable` 规模、动态类生成 |
| Thread Stack | `jstack <pid>`、`jcmd <pid> Thread.print -l` | `StackOverflowError`、线程卡死、native 崩溃 | 调用栈深度、JNI 帧、线程数与 `-Xss` |
| Direct Memory / CodeCache | `jcmd <pid> VM.native_memory summary`、`jcmd <pid> Compiler.codecache` | `Direct buffer memory`、`CodeCache is full` | NMT 分类、CodeCache 使用率与编译日志 |

> [!WARNING]
>
> 容器内存上限是进程级限制：估算时不能只看 `-Xmx`，还要把 Metaspace、CodeCache、线程栈（线程数 × `-Xss`）、直接内存、JVM 自身 native 开销一起算进去；否则堆日志一切正常，进程仍会被 cgroup OOMKiller 以退出码 137 杀掉。

## Links

- [JVM](/docs/CS/Java/JDK/JVM/JVM.md)
- [Metaspace](/docs/CS/Java/JDK/JVM/Metaspace.md)
- [Stack](/docs/CS/Java/JDK/JVM/Stack.md)
- [frame](/docs/CS/Java/JDK/JVM/frame.md)
- [TLAB](/docs/CS/Java/JDK/JVM/TLAB.md)
- [Object Header](/docs/CS/Java/JDK/JVM/Object_Header.md)

## References

1. [The Java Virtual Machine Specification, Java SE 25 Edition: Chapter 2.5](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.5)
2. [JEP 122: Remove the Permanent Generation](https://openjdk.org/jeps/122)
3. [JEP 387: Elastic Metaspace](https://openjdk.org/jeps/387)
4. [OpenJDK 25: universe.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/memory/universe.cpp)
5. [OpenJDK 25: frame_x86.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/cpu/x86/frame_x86.hpp)
6. [OpenJDK 25: cpCache.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/oops/cpCache.hpp)
7. [OpenJDK 25: javaThread.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/runtime/javaThread.cpp)
8. [OpenJDK 25: VM.java](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/java.base/share/classes/jdk/internal/misc/VM.java)