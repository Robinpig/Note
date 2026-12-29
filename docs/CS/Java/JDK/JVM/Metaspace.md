## Introduction

Metaspace 是 HotSpot 用来存放**类元数据**的 native 内存区域。一个 Java 类被加载后，JVM 为了执行它而需要的大部分运行时表示都住在这里：

- **Klass 结构**：`java.lang.Class` 在 VM 侧的运行时表示，后随 vtable、itable 与 OopMap；
- **方法元数据**：class 文件里 `method_info` 的运行时等价物（如 `ConstMethod`），包含字节码、异常表、局部变量表、参数信息；
- **运行时常量池**：解析后的符号与直接引用；
- **注解与调试元数据**；
- **方法数据**：JIT 编译决策依赖的方法计数器（MDO）与相关统计。

Metaspace 的分配与**类加载**强耦合：类由哪个 ClassLoader 定义，它的元数据就从该 ClassLoader 名下的 Metaspace 分配；只要 ClassLoader 还存活，这些空间就不能单独释放。ClassLoader 被卸载时，其全部 Metaspace 才一次性归还给全局分配器；而且“归还”不等于立刻还给操作系统，空间会先回到 JVM 内部的空闲 chunk 池，等待后续类加载复用，符合条件的空闲块才会被 uncommit。

在它之前，这份工作由**永久代（PermGen）**承担。PermGen 在物理上紧挨 Java 堆，使用堆的分代算法回收，主要放三类数据：类的内部表示、类静态变量、interned 字符串。JDK 7 到 JDK 8 之间进行了三次搬迁，每一步都对应一个明确的生命周期或引用关系问题：

1. **符号（Symbol）搬出永久代**：符号由 class 文件常量池驻留而来，生命周期跟随类，不跟随 Java 对象；放进堆里只会让每次 GC 多扫一块几乎只增不减的区域。
2. **interned 字符串搬到 Java 堆**：`String.intern()` 的结果本来就是对象，放进堆后才能被普通 GC 与弱引用机制正常处理。
3. **类静态字段搬到 Java 堆**：静态字段可能持有堆对象引用，搬进堆后引用关系不再跨代、跨区，语义也与普通对象字段一致。

三块搬完之后，PermGen 剩下的核心内容就是类元数据本身；**JDK 8 移除永久代**，由 Metaspace 接手。它的默认上限不再受堆大小约束，而是受进程可用的 native 内存约束，可用 `-XX:MaxMetaspaceSize` 显式封顶。

阅读本篇前，先把几个容易混在一起的边界分清：

- `A.class` 在 Java 堆里是一个 `java.lang.Class` **镜像对象（oop）**，而它的 VM 侧元数据 **Klass** 位于 Metaspace；二者的对应关系见 [Oop-Klass](/docs/CS/Java/JDK/JVM/Oop-Klass.md)；
- 类加载器如何创建、卸载以及如何触发元数据释放，见 [ClassLoader](/docs/CS/Java/JDK/JVM/ClassLoader.md)；
- 符号表本身不放在 Metaspace 的 class/non-class arena 里，而是 native 区域中的独立结构，见 [SymbolTable](/docs/CS/Java/JDK/JVM/SymbolTable.md)；
- Metaspace 是 [Runtime Data Area](/docs/CS/Java/JDK/JVM/Runtime_Data_Area.md) 中方法区的 HotSpot 实现，和 Java 堆、线程栈、CodeCache 是并列关系。

## Version Baseline

> [!NOTE]
> 本篇以 **JDK 25 LTS** 的 HotSpot 源码（tag `jdk-25.0.5-ga`）为唯一基线。读旧文章或旧笔记时，下面三处口径差异需要先校正：
>
> 1. **`-XX:MetaspaceReclaimPolicy` 已是 obsolete flag**。它位于 `runtime/arguments.cpp` 的 obsolete 表中（`obsolete_in = JDK 21`），JDK 21 起不再是可配开关；当前回收策略收敛为 GC 卸载后的自适应 purge，不存在 `balanced` / `aggressive` 之类可选模式。
> 2. **`UseCompressedClassPointers` 在 JDK 25 仍默认 `true`，但已 deprecated**（`deprecated_in = 25`、`obsolete_in = 26`）；`CompressedClassSpaceSize` 默认仍为 `1G`。紧凑对象头 `-XX:+UseCompactObjectHeaders` 在 JDK 25 是默认关闭的产品开关，开启后 narrowKlass 使用 22 位，对 Klass 地址窗口提出更紧的约束，详见 [Object_Header](/docs/CS/Java/JDK/JVM/Object_Header.md)。
> 3. **chunk 分级制度已经换过一代**。老资料里的 specialized / small / medium / humongous 四级 chunk 是 JDK 8–11 的设计，在 JDK 25 的 `memory/metaspace/` 中已经没有这些名字；现在是 **16MB → 1KB 的十五级二分 buddy chunk 树**，配合 `RootChunkArea` 管理。

另外，`memory/metaspace/chunklevel.hpp` 文件顶部还残留着“Chunk sizes range from 1K to 4MB (64bit)”“root chunks, of 4MB”这类旧注释；紧跟着的常量却明确是 `MAX_CHUNK_BYTE_SIZE = 16 * M`、`NUM_CHUNK_LEVELS = 15`。代码行为和报告都以常量为准，不要被这处过时注释带偏。

## Class Space and Non-Class Space

在 64 位默认配置下，Metaspace 逻辑上分成两半：

| 分区 | 放什么 | 地址形态 | 上限来源 |
| :-- | :-- | :-- | :-- |
| **Class Space** | 只放 `Klass*` 对象（定长 Klass 结构 + 变长 vtable/itable 等） | 一块**连续**的虚拟保留区，整段来自一次预留，默认 `1G` | `-XX:CompressedClassSpaceSize`，默认 `1G`，flag 范围 `1M..4G` |
| **Non-Class Space** | `ConstMethod`、常量池、注解、MDO 等其余元数据 | 多条不连续的节点组成，可按需追加 | 无独立上限，和 Class Space 一起受 `MaxMetaspaceSize` 约束 |

两分法的直接动机是**压缩类指针**：对象头里的 narrowKlass 只有 32 位，必须保证所有 Klass 落在同一个可编码的连续地址窗口内。`Metaspace::using_class_space()` 的判断非常直接：

```cpp
static bool using_class_space() {
  return NOT_LP64(false) LP64_ONLY(UseCompressedClassPointers);
}
```

所以 32 位平台没有 class space；64 位下关闭 `UseCompressedClassPointers` 时也没有，此时 `ClassLoaderMetaspace` 只保留一个 non-class arena。源码里 `-XX:-UseCompressedClassPointers` 在 JDK 25 虽仍能运行，但会触发 deprecated 警告，JDK 26 起成为 obsolete。

`CompressedClassSpaceSize` 与 `MaxMetaspaceSize` 的关系经常被写成“`MaxMetaspaceSize = CompressedClassSpaceSize + non-class`”，这在 JDK 25 源码注释中被明确指出是**不准确**的：`MaxMetaspaceSize` 是 class + non-class 的**总 committed 硬上限**，而 `CompressedClassSpaceSize` 是 class space 的**虚拟 reserve 窗口**。两者可以互不相等：如果 `MaxMetaspaceSize` 比 `CompressedClassSpaceSize` 还小，JVM 只是无法把整个 class 窗口 commit 满，并不会因此启动失败。

不过启动时的 ergo 会做一致性调整（`Metaspace::ergo_initialize()`）：

- `MaxMetaspaceSize` 至少被抬到 `commit_alignment()`（64KB）；
- 当 `UseCompressedClassPointers` 为 true 时，`CompressedClassSpaceSize` 先取 `min(用户值, 0.8 × MaxMetaspaceSize, max_klass_range)`，再按 reserve 对齐（16MB）**向上取整**，且不小于一个 root chunk；
- 默认 `MaxMetaspaceSize` 为 `max_uintx`（无限），因此默认的 `1G` 不会被 80% 规则改动；
- 若用户显式设置的 `CompressedClassSpaceSize` 被调整，会打印 `CompressedClassSpaceSize adjusted from user input ...` 警告。

## Address Space: Reserve, Commit and RootChunkArea

![Metaspace 的两类地址空间](./img/metaspace-address-spaces-sketch.svg)

<p style="text-align: center;">图 1. Metaspace 的两类地址空间：读法是左半部分对比连续单块的 Class Space 与多条 64MB 的 Non-Class 节点，右半部分区分 reserve、commit、used 三层账本，底部列出 JDK 25 默认值与 ergo 约束</p>

### 两种 VirtualSpaceList

Metaspace 在底层通过 `VirtualSpaceList` 管理虚拟地址，class 与 non-class 各有一条：

- **non-class 的 vslist 是可增长的**：`VirtualSpaceList(..., CommitLimiter*)` 创建一个 `expandable` 列表；当前节点里的 root chunk 用尽后，`create_new_node()` 通过 `MemoryReserver::reserve(..., mtMetaspace)` 再预留一个节点，新节点挂在链表头部。
- **class 的 vslist 是固定窗口**：启动时 `Metaspace::reserve_address_space_for_compressed_classes()` 预留 `CompressedClassSpaceSize` 大小的连续虚存（`mtClass` 标签），`MetaspaceContext::initialize_class_space_context(rs)` 用这段 `ReservedSpace` 构造 `nonexpandable` 的 `VirtualSpaceList`，列表里**只有一个节点**，不会也不能追加。

节点大小的真正源码定义在 `memory/metaspace/metaspaceSettings.hpp`：

```cpp
static const size_t _virtual_space_node_default_word_size =
    chunklevel::MAX_CHUNK_WORD_SIZE * NOT_LP64(1) LP64_ONLY(4); // 16MB (32-bit) / 64MB (64-bit)
```

也就是 **64 位平台默认节点为 64MB、32 位为 16MB**，节点 reserve 对齐粒度是一个 root chunk（16MB）。源码注释特别强调：这个默认节点大小只影响 non-class metaspace 的 virtual size 增长粒度，**class space 忽略它，它就是一整块大 mapping**。因此不要把这个值写成“所有 Metaspace 节点的固定大小”，也不要把它误认成 `_virtual_space_node_size_words` 之类不存在的字段名。

### Reserve、commit、used 是三层不同的账

- **reserve**：向 OS 申请的虚拟地址区间。non-class 按节点 reserve；class 一次 reserve 整个 `CompressedClassSpaceSize`。reserve 成功不代表物理页已经占用。
- **commit**：真正让页可读写、占用物理内存。粒度是 **64KB commit granule**（`Settings::commit_granule_bytes() = 64 * K`）。`VirtualSpaceNode` 用 `CommitMask _commit_mask` 逐 granule 记录哪些页已提交；某段需要 put 元数据时，先调 `commit_range()` 检查缺多少个 granule。
- **used**：真正被元数据对象用掉的字节数，和 committed 之间还隔着 chunk 内部的空闲空间、retired chunk 尾部、FreeBlocks 里的待复用块。

`VirtualSpaceNode` 内部同时存在两套互不入对方的切分逻辑：

1. 按 **root chunk area** 切分（每个 16MB），由 `RootChunkAreaLUT` 管理；`RootChunkArea` 里放一个完整 root chunk 或它分裂后的若干碎片，负责 buddy 分裂与合并。
2. 按 **commit granule** 切分（每格 64KB），由 `CommitMask` 记录提交状态。

commit 之前必须通过 `CommitLimiter`：`possible_expansion_words()` 返回 `min(MaxMetaspaceSize 余额, GC 阈值余额)`。如果请求的量加上后越过任一限制，`commit_range()` 返回 false，分配器把这次失败向上传递，触发 GC 或最终 OOM；真正 `os::commit_memory` 返回失败则属于 native 层资源耗尽，直接 `vm_exit_out_of_memory("Failed to commit metaspace.")`，不是 Java 层 OOM。

节点里全部空闲、且大小至少一个 commit granule 的 chunk 可以被 uncommit：`ChunkManager::purge()` 遍历空闲链表，对 level 足够大的块调用 `uncommit_locked()` → `VirtualSpaceNode::uncommit_range()`，把物理页归还 OS 并清掉 `CommitMask` 对应位。这也是“类卸载以后 RSS 不一定立刻下降、但跑完 purge 后会降”的原因。

## Four-Layer Allocation Architecture

![Metaspace 四层分配结构](./img/metaspace-allocator-layers-sketch.svg)

<p style="text-align: center;">图 2. Metaspace 四层分配结构：读法是自上而下看 ClassLoader 层、ChunkManager 层、VirtualSpaceNode 层与 VirtualSpaceList 层，每一层各自负责隔离、chunk 管理、提交状态和 OS 映射</p>

整条分配链路可以概括为四层：

```
ClassLoaderData / ClassLoaderMetaspace
  └── MetaspaceArena (class / non-class 各一个)
        ├── _chunks: retired ... → current Metachunk (bump pointer)
        └── _fbl: FreeBlocks (BinList32 + BlockTree)
              └── ChunkManager (FreeChunkListVector，按 level 0..14)
                    └── VirtualSpaceList → VirtualSpaceNode
                          ├── RootChunkAreaLUT (16MB area，buddy split/merge)
                          └── CommitMask (64KB granule) + CommitLimiter
```

### ChunkManager and the Fifteen-Level Buddy Allocator

`ChunkManager`（`memory/metaspace/chunkManager.hpp`）为每个 MetaspaceContext 持有一个 `FreeChunkListVector _chunks`，按 chunk level 组织空闲块。JDK 25 的 `chunklevel.hpp` 把 root chunk 定为 **16MB**，一路对半切到 **1KB**，共 15 级：

```cpp
static const size_t MAX_CHUNK_BYTE_SIZE = 16 * M;
static const int    NUM_CHUNK_LEVELS    = 15;
static const size_t MIN_CHUNK_BYTE_SIZE =
    (MAX_CHUNK_BYTE_SIZE >> ((size_t)NUM_CHUNK_LEVELS - 1));
```

| Level | 0 | 1 | 2 | 3 | 4 | … | 10 | 11 | 12 | 13 | 14 |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 大小 | 16MB | 8MB | 4MB | 2MB | 1MB | … | 16KB | 8KB | 4KB | 2KB | 1KB |
| 说明 | root | 对半 | 对半 | 对半 | 对半 | … | 对半 | 对半 | 对半 | 对半 | 对半 |

> 按公式 `size = MAX_CHUNK_BYTE_SIZE >> level` 换算：level 10 = 16KB、11 = 8KB、12 = 4KB、13 = 2KB、14 = 1KB。

`ChunkManager::get_chunk_locked(preferred_level, max_level, min_committed_words)` 的搜索顺序体现了“先复用、再分裂、最后扩节点”的策略：

1. 先找**已提交够用**且不比 preferred 大超过两级的较小块（避免大 ClassLoader 把专为 lambda 准备的小碎片吃光）；
2. 再找**更大的已提交块**，准备分裂；
3. 再回头找**更小的已提交块**，只要求 committed 覆盖 `min_committed_words`；
4. 仍没有，则放宽到**未提交的较小块**；
5. 最后找**未提交的更大块**；全部落空才向 `VirtualSpaceList::allocate_root_chunk()` 要一个新的 16MB root chunk。

拿到块后，如果块比 `preferred_level` 大，`RootChunkArea::split()` 会按 buddy 方式一路对半切出目标 level，切出的兄弟块挂回对应层的 free list；如果块的 committed 长度不足请求的 `min_committed_words`，就在 `Metaspace_lock` 下 `ensure_committed_locked()`，失败时 `return_chunk_locked()` 把它原样退回（必要时与邻居合并），保持分配器没有半截副作用。

分配只关注“能拿到多大的块”，请求尺寸的最大值被限制在 `MAX_CHUNK_WORD_SIZE` 以内；超过这个尺寸的元数据必须拆成多次分配，不存在单独的 humongous 通道。

### MetaspaceArena and Allocation Path

`MetaspaceArena`（`memory/metaspace/metaspaceArena.hpp`）是“属于某个 CLD 的可增长元数据内存池”。源码注释给出了它的内部形态：

```
//  +---------------+
//  |     Arena     |
//  +---------------+
//            |
//            | _chunks                                               commit top
//            |                                                       v
//        +----------+      +----------+      +----------+      +----------+
//        | retired  | ---> | retired  | ---> | retired  | ---> | current  |
//        | chunk    |      | chunk    |      | chunk    |      | chunk    |
//        +----------+      +----------+      +----------+      +----------+
//                                                                  ^
//                                                                  used top
```

`MetaspaceArena::allocate()` 的路径固定如下：

1. **先查 FreeBlocks**：`_fbl != nullptr && !_fbl->is_empty()` 时调用 `remove_block(aligned_word_size)`；找到的块可能偏大，尾部切出来作为 `wastage` 返回。
2. **从 current chunk 分配**：对齐 `top`（对齐产生的 gap 也记为 wastage），检查 current 的剩余空间；不够时尝试 `attempt_enlarge_current_chunk()`。该函数要求开启 `Settings::_enlarge_chunks_in_place`、current 不是 root、合并后不超过 root、只允许扩大一级（翻倍）、自己是 buddy pair 的 leader、尾部 buddy 空闲，并且 `next_chunk_level() > c->level()`（下一步默认要的块反而比当前块小）时直接放弃扩容。
3. **提交检查**：在真正 bump 之前调 `ensure_committed_additional()`，通过 `CommitLimiter` 提交跨越的 granule；失败则设置 `commit_failure`，current chunk 会被 retire，随后向 ChunkManager 申请新 chunk。
4. **申请新 chunk**：`allocate_new_chunk(word_size)` 计算 `max_level = level_fitting_word_size(requested)`，`preferred_level = min(max_level, next_chunk_level())`，再向 ChunkManager 取块；如果旧 current 还有剩余 committed 空间，`salvage_chunk()` 把它切进 wastage，并统计一次 retire。
5. **分配并统计**：chunk 取到后从 `top` 做一次指针碰撞，返回 `MetaBlock`；失败则递增 `num_allocs_failed_limit` 计数器。

`ArenaGrowthPolicy` 决定新 chunk 的默认大小，避免小 ClassLoader 一上来就占一大块：

| 空间类型 | Standard（普通 ClassLoader） | Boot（启动类加载器） | Anonymous / hidden（匿名类或 mirror holder） |
| :-- | :-- | :-- | :-- |
| non-class | 4K、4K、4K、8K、16K 之后沿用 16K | 4M、1M 之后沿用 1M | 固定 1K |
| class | 2K、2K、4K、8K、16K 之后沿用 16K | 256K | 固定 1K |

这种“先小块、用熟了再放大”的策略与 [TLAB](/docs/CS/Java/JDK/JVM/TLAB.md) 的线程分配思路相似：都是把大块切给归属者，让日常分配退化成指针碰撞。区别在于 TLAB 归属线程、服务于 Java 对象且由堆 GC 管理，而 MetaspaceArena 归属 ClassLoader、服务于类元数据、生命周期跟随 CLD。

### FreeBlocks and Early Deallocation

类加载失败、类定义校验回滚或少量字节码重写（如 `ObjectMethods`、某些 VM 内部改写）会导致已经分配出去的元数据块**提前释放**。这些块嵌在仍被 arena 使用的 chunk 里，不能直接还给 ChunkManager；只能留给这个 arena 自己复用，由 `FreeBlocks` 管理。

源码注释指出，实际释放的块中约 **90% 小于 16 words**，剩余的大块主要来自 retired chunk 的尾部空间，因此 `FreeBlocks` 用了两套结构：

```cpp
class FreeBlocks : public CHeapObj<mtMetaspace> {
  BinList32  _small_blocks;   // small to very small blocks
  BlockTree  _tree;           // only for blocks too large for _small_blocks
  STATIC_ASSERT(BinList32::MaxWordSize >= BlockTree::MinWordSize);
```

对外两个动作：`add_block()` 归还、`remove_block(requested_word_size)` 取一块不小于请求尺寸的空间（可能偏大）。CLMS 的 `deallocate(ptr, word_size)` 会把块送回其所属 arena；类加载 `allocate()` 中产生的对齐 `wastage` 则明确调用 `non_class_space_arena()->deallocate(wastage)`，而不是随意塞进 class space——这保持了 class space 只放可编码 Klass 的洁净性。

![Metaspace 15 级 buddy chunk 与分配路径](./img/metaspace-chunk-buddy-sketch.svg)

<p style="text-align: center;">图 3. 15 级 buddy chunk 与分配路径：读法是左上看 root chunk 如何对半分裂并标记空闲兄弟、左下看 15 级尺寸阶梯，右上看 Arena 的五步分配/退役路径，底部看 ChunkManager 的五步选块阶梯与增长策略</p>

## One ClassLoaderMetaspace per ClassLoader

ClassLoader 在 VM 侧的表示是 `ClassLoaderData`（CLD），其中与 Metaspace 直接相关的字段只有两个（`classfile/classLoaderData.hpp`）：

```cpp
ClassLoaderMetaspace * volatile _metaspace;  // Meta-space where meta-data defined by the
Mutex* _metaspace_lock;  // Locks the metaspace for allocations and setup.
```

CLD 通过 `metaspace_non_null()` 拿到自己的 `ClassLoaderMetaspace`（CLMS）。CLMS 是一个 `CHeapObj<mtClass>`，内部持有 arena：

- 64 位默认（`UseCompressedClassPointers = true`）有两个 arena：`_non_class_space_arena` 处理除 Klass 外的元数据，`_class_space_arena` 处理 `Klass*` 分配，后者额外要求按 `CompressedKlassPointers::klass_alignment_in_words()` 对齐；
- 32 位或关闭压缩类指针时没有 class context，`_class_space_arena == nullptr`，所有分配都落到 `_non_class_space_arena`。

CLMS 自己不持有锁，而是借用 CLD 的 `_metaspace_lock`：`allocate`、`deallocate`、`expand_and_allocate` 都在 `MutexLocker fcl(lock(), Mutex::_no_safepoint_check_flag)` 下执行。这样同一 ClassLoader 的多线程类加载不会并发改写同一个 arena 的 top 与 FreeBlocks；不同 ClassLoader 之间则各自锁各自的 CLD，互不阻塞。

分配路径在 `ClassLoaderMetaspace::allocate()` 里还有一个小细节：

```cpp
const bool is_class = have_class_space_arena() && mdType == Metaspace::ClassType;
if (is_class) {
  result = class_space_arena()->allocate(word_size, wastage);
} else {
  result = non_class_space_arena()->allocate(word_size, wastage);
}
if (wastage.is_nonempty()) {
  non_class_space_arena()->deallocate(wastage);
}
```

也就是说，虽然 class 分配走 class arena，但分配后的对齐 `wastage` 统一回收到 non-class arena。CLMS 析构时在锁内 delete 两个 arena，arena 析构函数再逐块把 chunk 还给 ChunkManager；这一步发生在 CLD 卸载并完成类卸载之后。GC 真正卸载了类以后会调用 `Metaspace::purge(true)`，由 `MetaspaceCritical_lock` 保护，分别 purge non-class 与 class 的 ChunkManager；若本轮没有类卸载，传入 false 则只处理 `MetaspaceCriticalAllocation::process()` 队列，不会强行 uncommit。

## GC Threshold and Adaptive Policy

Metaspace 引发的 GC 有两条触发线，先分清它们：

1. **GC 阈值触发（常规路径）**：VM 维护 `MetaspaceGC::_capacity_until_GC`，意为“下一次为 Metaspace 触发 GC 的 committed 水位”。分配在 commit 前经过 `CommitLimiter`，若剩余额度不够就返回失败；`Metaspace::allocate()` 在 VM 初始化完成后进入 `satisfy_failed_metadata_allocation()`，发起一次带类卸载的 GC，借此回收已卸载 ClassLoader 的元数据，而不是一味扩张。
2. **硬上限触发（OOM 路径）**：如果 `committed` 撞上 `MaxMetaspaceSize`，或者 class space 撞上 `CompressedClassSpaceSize`，GC 后仍无法分配，就进入 `report_metadata_oome()`。此时即使 Java 堆很空也会反复尝试回收，这是 Metaspace OOM 故障的典型特征。

### 阈值从哪里来

`MetaspaceGC::_capacity_until_GC` 在 JDK 25 中是 `volatile size_t`，通过 `Atomic::load_acquire` 读取、`Atomic::cmpxchg` 递增。启动阶段的赋值如下：

```cpp
void MetaspaceGC::initialize() {
  // Set the high-water mark to MaxMetapaceSize during VM initializaton since
  // we can't do a GC during initialization.
  _capacity_until_GC = MaxMetaspaceSize;
}

void MetaspaceGC::post_initialize() {
  // Reset the high-water mark once the VM initialization is done.
  _capacity_until_GC = MAX2(MetaspaceUtils::committed_bytes(), MetaspaceSize);
}
```

这说明 **`MetaspaceSize` 是“第一次 GC 阈值”，不是初始 Metaspace 大小，也不是初始 commit 量**。`MetaspaceSize` 的 flag 描述正是：“Initial threshold (in bytes) at which a garbage collection is done to reduce Metaspace usage”。VM 启动完成前不能做 GC，所以阈值保持 `MaxMetaspaceSize`；启动完成后落回 `max(已 commit 字节数, MetaspaceSize)`。实际 commit 多少只由“类加载真的需要多少”驱动，不受 `MetaspaceSize` 控制。

相关参数与 JDK 25 真实默认值如下（均在 `runtime/globals.hpp` 或其引用的 `globals_shared.hpp`）：

| 参数 | 64 位默认值 | 真实语义 |
| :-- | :-- | :-- |
| `MetaspaceSize` | 21 MB | **初始 GC 阈值**，也是阈值下调的下限；不是初始大小 |
| `MaxMetaspaceSize` | `max_uintx`（无限） | class + non-class 的 committed 总量硬上限 |
| `CompressedClassSpaceSize` | 1 GB（range 1M..4G） | class space 的 reserve 窗口；默认不受 80% 规则影响 |
| `MinMetaspaceExpansion` | 约 332.8 KB（`ScaleForWordSize(256*K)`） | 阈值单次上调/下调的显著阈值，也是 `delta_capacity_until_GC` 的最小步长 |
| `MaxMetaspaceExpansion` | 约 5.2 MB（`ScaleForWordSize(4*M)`） | `delta_capacity_until_GC` 在增量不超过它时直接放大到该值 |
| `MinMetaspaceFreeRatio` | 40 | GC 后保证至少 40% 空闲时对应的目标下限 |
| `MaxMetaspaceFreeRatio` | 70 | GC 后空闲率高于此值才开始考虑下调阈值 |
| `PrintMetaspaceStatisticsAtExit` | false（diagnostic） | JVM 退出时打印 Metaspace 统计 |

注意 `ScaleForWordSize` 在 LP64 下是 `align_down((x) * 13 / 10, HeapWordSize)`，所以 64 位实际默认值不是 256K / 4M，而是约 332.8K / 5.2M；只有 32 位才直接等于 256K / 4M。

### GC 后如何计算新阈值

`MetaspaceGC::compute_new_size()` 在 GC 结束时被各 GC 调用。它的输入不是“真正 live 的类元数据字节数”，而是 `MetaspaceUtils::committed_bytes()`——源码注释明确说明这是**保守上界**：ChunkManager 的空闲链表也计入 committed，而空闲链表一旦碎片化，那块内存未必能继续满足分配；历史上用更小的“used”来算曾导致阈值缩到 committed 以下并引发严重问题。基于这一点，算法分两段：

**上调**：

```text
used_after_gc = committed_bytes()
min_desired = max(used_after_gc / (1 - MinMetaspaceFreeRatio / 100), MetaspaceSize)
若 capacity_until_GC < min_desired:
    expand_bytes = align_up(min_desired - capacity_until_GC, 64K)
    若 expand_bytes >= MinMetaspaceExpansion:
        inc_capacity_until_GC(expand_bytes)
```

也就是说，当 GC 后 class + non-class 的 committed 空间相对当前阈值而言过满（空闲率不到 40%）时，按“留足 40% 空闲”的目标抬高阈值。`inc_capacity_until_GC()` 用 CAS 更新，如果新值超过 `MaxMetaspaceSize` 则返回失败。`delta_capacity_until_GC()` 对步长做夹取：增量不超过 `MinMetaspaceExpansion` 时取下限；落在最小与最大之间时直接放大到 `MaxMetaspaceExpansion`，避免下一次分配立刻又撞水位；超过最大步长时取 `delta + MinMetaspaceExpansion`。

**下调**：

```text
max_desired = max(used_after_gc / (1 - MaxMetaspaceFreeRatio / 100), MetaspaceSize)
若 capacity_until_GC > max_desired 且 MaxMetaspaceFreeRatio < 100:
    shrink_bytes = (capacity_until_GC - max_desired) × current_shrink_factor / 100
    shrink_bytes = align_down(shrink_bytes, 64K)
    若 shrink_bytes >= MinMetaspaceExpansion 且 capacity_until_GC - shrink_bytes >= MetaspaceSize:
        dec_capacity_until_GC(shrink_bytes)
```

这里有两个容易被旧资料写错的关键点：

1. **阈值不是只升不降**。JDK 25 明确存在 `MetaspaceGC::dec_capacity_until_GC()`，并用 `MinMetaspaceFreeRatio` 与 `MaxMetaspaceFreeRatio` 一上一下夹出目标区间；GC 后如果阈值远高于 70% 空闲对应的上限，就会下调。
2. **下调带阻尼**。`_shrink_factor` 初始为 0，每次 `compute_new_size()` 先把 `current_shrink_factor = _shrink_factor`，再把 `_shrink_factor` 置 0；若进入缩容计算，`current_shrink_factor` 依次按 `0 → 10 → 40 → 100` 递进：第一次计算缩 0%（不缩），第二次 10%，第三次 40%，第四次 100%。只要中途不满足缩容条件，因子就重置回 0。这是为了避免应用在“阶段性波动”之间来回缩了又扩，代价是阈值下调比上调迟钝。

### 分配失败后的完整链路

![Metaspace GC 阈值与 OOM 链路](./img/metaspace-gc-threshold-oom-sketch.svg)

<p style="text-align: center;">图 4. Metaspace GC 阈值与 OOM 链路：左上看阈值从 MaxMetaspaceSize 落到 post_initialize 再到 GC 触发的生命周期，右上看 compute_new_size 的升降公式与阻尼，中部看失败分配的上层调用链，底部逐条展开 VM_CollectForMetadataAllocation 的七步重试与 OOM 判型</p>

`Metaspace::allocate(loader_data, word_size, type, TRAPS)` 的失败处理值得逐层核对（对应 `memory/metaspace.cpp`、`gc/shared/collectedHeap.cpp`、`gc/shared/gcVMOperations.cpp`）：

1. 先调无异常的 `allocate` 重载；无异常版走 CLMS → arena → ChunkManager，commit 撞限制时返回 null。若此时 VM 还没初始化完成（`is_init_completed()` 为 false），不触发 GC，直接进入 `report_metadata_oome()`。
2. 初始化完成后调用 `Universe::heap()->satisfy_failed_metadata_allocation(loader_data, word_size, mdtype)`。它用一个 `do ... while (true)` 循环：每轮先重试 `allocate`，失败就构造 `VM_CollectForMetadataAllocation`（GC cause 为 `GCCause::_metadata_GC_threshold`）交给 VMThread 执行。
3. `VM_CollectForMetadataAllocation::doit()` 内部还有多层重试：
   - 入口先再试一次 `allocate`（别的线程可能刚触发 GC 并归还了空间）；
   - 若使用 G1 且 `ClassUnloadingWithConcurrentMark` 为 true，先调用 `G1CollectedHeap::start_concurrent_gc_for_metadata_allocation(_gc_cause)` 启动并发周期，然后立刻 `expand_and_allocate()`——并发回收尚未完成，所以这里允许先抬高阈值拿到空间；
   - 否则/仍然失败：`heap->collect_as_vm_thread(GCCause::_metadata_GC_threshold)` 做一次带类卸载的收集（Full GC 路径），之后先原地 `allocate` 不扩阈值；
   - 再失败则 `expand_and_allocate()`：用 `delta_capacity_until_GC(word_size * BytesPerWord)` 算增量，循环执行 `inc_capacity_until_GC` + `allocate`，直到 CAS 成功、分配成功或 `can_retry` 为 false；成功后以 `GC threshold increased: old->new` 记录日志；
   - 再失败则做第二次收集 `collect_as_vm_thread(GCCause::_metadata_GC_clear_soft_refs)`，专门清理软引用，再 `allocate` 一次；
   - 如果这一整轮都返回 null，`doit()` 退出，`satisfy_failed_metadata_allocation` 的循环会再来一遍，直到成功；循环次数达到 `QueuedAllocationWarningCount` 的倍数时会打印 `satisfy_failed_metadata_allocation() retries N times, size=...` 警告。
4. 只有外层循环最终返回 null（通常是硬上限、class 窗口耗尽或地址空间确实不够）才进入 `report_metadata_oome()`：记录 OOM 日志、打印 basic 报告、调用 `report_java_out_of_memory(space_string)`（`-XX:+HeapDumpOnOutOfMemoryError`、`-XX:OnOutOfMemoryError` 挂钩在这里生效）、通知 JVMTI `resource_exhausted`，然后抛出预分配的 OOM 对象。

## Metaspace OOM

按触发点不同，Metaspace 相关的内存耗尽可能表现为 **VM 直接退出**，也可能表现为 Java 层 `OutOfMemoryError`。三类的日志文案与后果如下：

| 成因 | 触发点 | 日志文案 | 后果 |
| :-- | :-- | :-- | :-- |
| **reserve 失败**：虚拟地址空间已无法再映射节点 | `VirtualSpaceList::create_new_node()` → `MemoryReserver::reserve()`（`memory/metaspace/virtualSpaceNode.cpp`） | `Failed to reserve memory for metaspace` | `vm_exit_out_of_memory`，进程退出 |
| **commit 失败**：`os::commit_memory` 拒绝提交物理页 | `VirtualSpaceNode::expand_and_commit_region_to_address()`（`virtualSpaceNode.cpp`） | `Failed to commit metaspace.` | `vm_exit_out_of_memory`，进程退出 |
| **达到限额或 class 窗口耗尽**：`CommitLimiter` / `MetaspaceGC::can_expand()` 拒绝，GC 后仍无法分配 | `Metaspace::report_metadata_oome()`（`memory/metaspace.cpp`） | info 日志 `Metaspace (class\|data) allocation failed for size N`（log tag `gc,metaspace,freelist,oom`），随后 `OutOfMemoryError` | 抛 `OutOfMemoryError`，但若 OOM 发生在 VM 初始化完成前，则 `vm_exit_during_initialization` |

第三类的 `OutOfMemoryError` 消息有两种，判定逻辑在 `report_metadata_oome()`：

```cpp
bool out_of_compressed_class_space = false;
if (is_class_space_allocation(mdtype)) {
  ClassLoaderMetaspace* metaspace = loader_data->metaspace_non_null();
  out_of_compressed_class_space =
    MetaspaceUtils::committed_bytes(Metaspace::ClassType) +
    align_up(word_size * BytesPerWord, 4 * M) >
    CompressedClassSpaceSize;
}
const char* space_string = out_of_compressed_class_space ?
  "Compressed class space" : "Metaspace";
```

也就是说，只有当这次分配请求本身是 class 分配、并且 class space 已 committed 量加上按 4MB 向上对齐后的请求量超过 `CompressedClassSpaceSize` 时，才抛出 `java.lang.OutOfMemoryError: Compressed class space`；否则统一抛 `java.lang.OutOfMemoryError: Metaspace`。`MaxMetaspaceSize` 被 class 分配打满时仍可能落到 `Compressed class space` 分支，因为该判型只看 class 窗口，不看 `MaxMetaspaceSize`。

OOM 日志中还包含一次 `MetaspaceUtils::print_basic_report()`（info 级别）；debug 级别会额外调用肇事 CLD 的 `print_value_on`，用于定位是哪一个 ClassLoader。实践中 Metaspace OOM 几乎总是**动态生成类 + ClassLoader 泄漏**的组合：CGLIB / Javassist / ASM、Groovy 动态编译、JSON 序列化框架的运行时字节码生成，以及反复创建却不释放的 URLClassLoader / OSGi 模块。堆还空闲却出现 Metaspace OOM 时，优先看是谁在不停定义类、以及这些类加载器为什么没被卸载，而不是先调大 `MaxMetaspaceSize`。

## Observability

### jcmd 入口

Metaspace 这一族命令仍以 `VM.` 开头，命令名定义在各 dcmd 类的 `static const char* name()` 里，不在 `.cpp` 文件里：

```bash
jcmd <pid> VM.metaspace
jcmd <pid> VM.metaspace basic=true
jcmd <pid> VM.metaspace show-loaders=true
jcmd <pid> VM.metaspace show-loaders=true show-classes=true
jcmd <pid> VM.metaspace show-loaders=true by-spacetype=true by-chunktype=true
jcmd <pid> VM.metaspace vslist=true chunkfreelist=true scale=MB
jcmd <pid> VM.classloaders
jcmd <pid> VM.classloaders show-classes=true
jcmd <pid> VM.classloader_stats
```

`VM.metaspace` 有 8 个选项（`metaspaceDCmd.cpp`）：

| 选项 | 默认 | 作用 |
| :-- | :-- | :-- |
| `basic` | false | 只看概览；不需要 safepoint，也不遍历 CLD 图，附加参数会被忽略并提示 |
| `show-loaders` | false | 按 ClassLoader 展开用量；会遍历 `ClassLoaderDataGraph` |
| `show-classes` | false | 配合 `show-loaders`，列出每个加载器加载的类；shared 类带标记 |
| `by-spacetype` | false | 按 Standard / Boot / ClassMirrorHolder 三类 space type 分组统计 |
| `by-chunktype` | false | 按 chunk 类型/尺寸细分统计 |
| `vslist` | false | 展开每个 VirtualSpaceList 的节点细节 |
| `chunkfreelist` | false | 展开 ChunkManager 各级 free list 的块明细 |
| `scale` | `dynamic` | 指定 `1` / `KB` / `MB` / `GB` 或动态单位 |

除 `basic=true` 外，默认完整模式通过 `VM_PrintMetadata` 在 safepoint 执行，报告由 `metaspaceReporter.cpp` 生成，主结构是：

- `Usage per loader:` / `Usage per space type:`（按选项出现）；
- `Total Usage - N loaders, M classes (...):`；
- `Virtual space:`，按 `Non-class space` / `Class space` / `Both` 分别给出 **reserved、committed、nodes**（如 `... reserved, ... committed, N nodes.`）；
- `Virtual space list(s):`（开启 `vslist` 时）；
- `Chunk freelists:` 与 `Chunk freelist details:`（开启 `chunkfreelist` 时）；
- `Waste (unused committed space):`，把 waste in chunks in use、free in chunks in use、in free chunks、deallocated blocks 等分开列；
- `Settings:`，输出 `MaxMetaspaceSize`（无限时打印 `unlimited`）、`CompressedClassSpaceSize`（或 `No class space`）、**`Initial GC threshold`**（即 `MetaspaceSize`）、**`Current GC threshold`**（即当前的 `_capacity_until_GC`）、`CDS: off/on/dump`，接着是 `Settings::print_on()` 给出的 `commit_granule_bytes`、`commit_granule_words`、`virtual_space_node_default_size`、`enlarge_chunks_in_place`，最后在 LP64 上打印 `CompressedKlassPointers::print_mode`（narrowKlass 位数、shift、base 与 encoding range）。

旧资料里常见的 `capacity reserved`、`capacity at next GC`、`capacity at limit`、`capacity committed`、`capacity used committed` 等字段名在 JDK 25 源码中已经搜不到；读报告时按上面这组实际标题对齐。`basic=true` 模式同样输出 `Usage:`、`Virtual space:`、`Chunk freelists:`、`Settings:` 与 `Internal statistics:`，但 Usage 只依赖计数器给出 used，不会遍历 CLD 图，也不会做 safepoint。

`VM.classloaders` 输出的是**类加载器层级树**（可附带已加载类与 hidden class 列表），不是逐 loader 的 chunk 直方图；想看每个 loader 的详细元数据分布，应使用 `VM.metaspace show-loaders=true`（必要时再加 `by-chunktype=true show-classes=true`）。`VM.classloader_stats` 则是按加载器汇总类数量、父加载器与字节量的一张平表。

### NMT 标签

`jcmd <pid> VM.native_memory summary` 下与 Metaspace 相关的 NMT 标签定义在 `nmt/memTag.hpp`，不要在“只盯一行”时漏算：

| NMT 标签 | 代码常量 | 覆盖内容 |
| :-- | :-- | :-- |
| `Metaspace` | `mtMetaspace` | non-class 元数据的 reserve/commit；`ChunkManager`、`FreeBlocks`、`ChunkHeaderPool`、`CommitLimiter`、`BlockTree`、`MetaspaceContext` 等管理对象 |
| `Class` | `mtClass` | class space 的 reserve/commit（启动时以 `mtClass` 预留）；`VirtualSpaceList`、`VirtualSpaceNode`、`MetaspaceArena`、`ClassLoaderMetaspace` 等 C++ 管理对象 |
| `Symbol` | `mtSymbol` | 符号表等，见 [SymbolTable](/docs/CS/Java/JDK/JVM/SymbolTable.md) |
| `Shared class space` | `mtClassShared` | CDS 映射的共享类区，独立于普通 Metaspace 记账 |

`Arena Chunk`（`mtChunk`）是 JVM 内部 C heap Arena 的分配标签（`memory/arena.cpp`），不是 Metaspace chunk 的 NMT 类别；把它当作 Metaspace 明细会导致误判。看 NMT 时若发现“Metaspace 看起来不大、native 却涨了很多”，需要把 `Metaspace` 与 `Class` 两行合起来看，并区分 reserve 与 committed。

### 日志与退出统计

- 阈值变化：`log_info(metaspace)` / `log_trace(gc, metaspace)` 下可看到 `GC threshold increased: old->new`（`expand_and_allocate`，来自 `classLoaderMetaspace.cpp`）以及 `MetaspaceGC::compute_new_size` 的 trace 计算过程。
- chunk/commit 事件：`-Xlog:metaspace=debug`、`-Xlog:metaspace=info`、`-Xlog:gc+metaspace=debug`、`-Xlog:gc,metaspace,freelist,oom=info` 分别观察 chunk 分配、purge 释放、阈值变化与 OOM 报告。
- 退出统计：`-XX:+PrintMetaspaceStatisticsAtExit`（diagnostic，默认 false）在 JVM 退出时打印 Metaspace 统计，适合脚本化跑短生命周期任务时收集峰值。
- 类卸载观察：配合 `-Xlog:class+unload=info` 与 `-Xlog:gc*` 看 GC 是否真的在卸载类加载器；若 Metaspace committed 高但类卸载为零，应先查 ClassLoader 根引用，而不是只看 Metaspace 参数。

## Key Takeaways

- Metaspace 管类元数据；Class Space 管 `Klass*` 且是一整块连续单映射，Non-Class Space 管其余元数据且按 64MB 节点增长；32 位或关闭压缩类指针时没有 class space。
- 地址空间分三层账：reserve 占虚存，commit 以 64KB granule 占物理页，used 才是元数据真正用量；`MaxMetaspaceSize` 限制的是 class + non-class 的 committed 总量，不是 reserve。
- 分配自上而下经过 CLMS → Arena → ChunkManager → VirtualSpaceNode；Arena 优先 FreeBlocks，其次 current chunk 指针碰撞，装不下先尝试原地翻倍，再向 ChunkManager 申请并可能触发 GC。
- chunk 是 16MB → 1KB 的 15 级 buddy 树，旧的 specialized / small / medium / humongous 词汇已过时；`chunklevel.hpp` 顶部残留的 4MB 注释不能作为基线。
- GC 阈值 `_capacity_until_GC` 在启动后等于 `max(committed, MetaspaceSize)`，之后由 `compute_new_size()` 按 40% / 70% 空闲率上调或带阻尼下调；`MetaspaceSize` 是首次 GC 阈值，不是初始大小。
- 分配失败先走 `satisfy_failed_metadata_allocation()` 的 GC 重试与 `expand_and_allocate()`，仍失败才抛 `OutOfMemoryError: Metaspace` 或 `Compressed class space`；reserve 与 `os::commit_memory` 失败则是 native 层直接退出。

## Links

- [Runtime_Data_Area](/docs/CS/Java/JDK/JVM/Runtime_Data_Area.md)
- [ClassLoader](/docs/CS/Java/JDK/JVM/ClassLoader.md)
- [Oop-Klass](/docs/CS/Java/JDK/JVM/Oop-Klass.md)
- [SymbolTable](/docs/CS/Java/JDK/JVM/SymbolTable.md)
- [GC](/docs/CS/Java/JDK/JVM/GC/GC.md)
- [Serviceability](/docs/CS/Java/JDK/JVM/Serviceability.md)

## References

- [JEP 122: Remove the Permanent Generation](https://openjdk.org/jeps/122)
- [JEP 387: Elastic Metaspace](https://openjdk.org/jeps/387)
- [JDK-8251158: Implementation of JEP 387: Elastic Metaspace](https://bugs.openjdk.org/browse/JDK-8251158)
- [The java Command](https://docs.oracle.com/en/java/javase/27/docs/specs/man/java.html)