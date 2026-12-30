## Version Baseline

> [!NOTE]
> **版本口径：JDK 25 LTS**（`jdk-25.0.5-ga`）。本页把原先混在别处的“运行时支撑层”单独收拢，所有类名与行为都按该 tag 的 HotSpot 源码核对。以下四点最容易沿用旧笔记而出错：
>
> 1. **`CHeapObj` 已经是带 `MemTag` 的模板**：`CHeapObj<MT>` 通过 `CHeapObjBase` 的 `operator new(size_t, MemTag)` 进入 `AllocateHeap`；旧式的无标签 `CHeapObj` 不再存在。要检查的 NMT 标签由类型本身在编译期固定，而不是每个分配点随手传一个枚举。
> 2. **`os::malloc` 必须带 `MemTag`**：签名是 `os::malloc(size, mem_tag, stack)`；`os::free` 会先经 `MemTracker::record_free` 剥离并检查 NMT 头部，再调用 libc `free`。因此**绝不能用裸 `std::free` 释放 `os::malloc` 返回的指针**，反之亦然。
> 3. **Linux 的 `commit_memory` 不是 `mprotect`**：`reserve` 用 `PROT_NONE` 的匿名 `mmap` 占住一段虚拟地址；`commit` 用带 `MAP_FIXED` 的 `mmap` 把同一段地址重映射为 `PROT_READ|PROT_WRITE`（可执行时再加 `PROT_EXEC`）。`mprotect` 主要出现在 `protect_memory` / `guard_memory` 里。
> 4. **TOS 缓存描述的是寄存器状态，不是 Java 类型**：`TosState` 有 10 个取值，`btos/ztos/ctos/stos/itos` 在 x86 上都走 `eax/rax`，`ftos/dtos` 走 `xmm0`，`atos` 虽也走 `rax` 但模板入口与整数分开。`vtos` 表示栈顶没有寄存器缓存、只在表达式栈内存里。
>
> 另：ADLC（Architecture Description Language Compiler）是构建期的独立程序，使用自己的 `AdlCHeapObj` / `AdlChunk` / `AdlArena` / `AdlAllocateHeap`，**与 HotSpot 运行期的 `CHeapObj` / `Arena` 是两套代码**。本页最后单列这一差异。

## Introduction

HotSpot 里有一批公共机制，既不属于某个 GC，也不属于 C1/C2，但几乎所有子系统都会碰到：解释器如何缓存操作数栈顶、C++ 对象应该用哪种分配基类、虚拟内存和线程怎样向操作系统申请、C 堆分配怎样被 NMT 记账。把这些机制从具体的类加载、GC 或编译器正文里抽出来，先弄清它们各自解决什么问题，再读 [interpreter](/docs/CS/Java/JDK/JVM/interpreter.md)、[Metaspace](/docs/CS/Java/JDK/JVM/Metaspace.md) 和 [Thread](/docs/CS/Java/JDK/JVM/Thread.md) 时就不会被 `os::`、`ResourceMark`、`TosState` 这些名字打断。

![HotSpot 运行时支撑层的四块地基](./img/runtime-support-landscape-sketch.svg)

<p style="text-align: center;">图 1. 运行时支撑层的四块地基：读法是先横向看 TOS 缓存、分配基类、OS 抽象、ADLC 堆各自回答的问题，再纵向看它们分别被解释器、C++ 子系统、GC/线程与 ADLC 生成器消费。</p>

## Mental Model

先把这一页压缩成四句话：

| 支点 | 回答的问题 | 主要入口 | 产物 / 消费者 | 边界 |
| :-- | :-- | :-- | :-- | :-- |
| TOS 缓存 | 当前操作数栈顶值在哪个寄存器？ | `TosState`、`Template::tos_in/tos_out`、`DispatchTable` | 模板解释器的每字节码入口 | 只影响 Java 解释帧；不影响 C++ 栈帧 |
| 分配基类 | 这块 C++ 内存的生命周期归谁管？ | `CHeapObj<MT>`、`StackObj`、`ResourceObj`、`ArenaObj`、`MetaspaceObj` | HotSpot 内部数据结构、C2 Arena、元数据 | 不分配 Java 对象（Java 对象走 TLAB/GC 堆） |
| OS 抽象 | 同一套语义如何落到不同操作系统？ | `os::` 公共 API + `pd_*` 平台钩子 | `ReservedSpace`、`Thread/OSThread`、时间与 CPU 查询 | 只封装 OS 原语，不决定 GC / 编译策略 |
| C 堆与 NMT | `os::malloc` 返回的指针前后多了什么？ | `AllocateHeap`、`os::malloc`、`MallocHeader`、`MemTracker` | NMT `summary/detail` 账本、`MallocLimit` | NMT 关闭时无额外头部；ADLC 不走这条链 |

这四块之间也有交叉：OS 抽象承接资源申请，分配基类决定申请到的内存由谁写、何时还，TOS 缓存决定解释器执行模板时值放在哪里，而 ADLC 堆只是“形状相似、实现独立”的另一套分配器。

## Top-of-Stack Cache

### TosState 与机器表示

模板解释器不是纯粹的“栈机”：字节码的操作数栈逻辑上在内存里，但当前栈顶值通常缓存在 CPU 寄存器里，下一条字节码直接对寄存器操作，只有需要时才 `push` 回表达式栈。`TosState` 就是这份缓存的“类型标签”，来自 `utilities/globalDefinitions.hpp`：

```cpp
enum TosState {         // describes the tos cache contents
  btos = 0,             // byte, bool tos cached
  ztos = 1,             // byte, bool tos cached
  ctos = 2,             // char tos cached
  stos = 3,             // short tos cached
  itos = 4,             // int tos cached
  ltos = 5,             // long tos cached
  ftos = 6,             // float tos cached
  dtos = 7,             // double tos cached
  atos = 8,             // object cached
  vtos = 9,             // tos not cached
  number_of_states,
  ilgl                  // illegal state: should not occur
};
```

为什么 `byte/boolean/char/short/int` 要分成五个状态，却在 x86 上共用 `eax/rax`？因为模板表在生成阶段需要按字节码的语义检查 `tos_in` / `tos_out`；窄化类型在 C++ 层面有独立身份，方便 `Template::is_valid()` 与断言校验。真正落到机器表示时，这五类都按 32 位整数处理。`atos` 也放 `rax`，但必须和整数分开：GC 扫描解释器帧时，只有 `atos` 槽/寄存器才按 oop 读。

| 状态 | x86 寄存器 | 进入模板时的处理 |
| :-- | :-- | :-- |
| `btos` / `ztos` / `ctos` / `stos` / `itos` | `eax` / `rax` | 整型模板共用同一入口，按 32 位操作 |
| `ltos` | `rax` | 64 位整数 |
| `atos` | `rax` | oop 引用；入口与整数分开 |
| `ftos` / `dtos` | `xmm0` | 浮点 / 双精度 |
| `vtos` | 无 | 栈顶值只在表达式栈内存中 |

`EntryPoint` 的六参数构造函数把这一映射写死：`btos/ztos/ctos/stos/itos` 全部指向 `ientry`，`atos` 指向 `aentry`，`ltos`、`ftos`、`dtos`、`vtos` 各自独立。`TemplateInterpreter::DispatchTable` 因此不是一张 `bytecode -> 入口` 的一维表，而是 `[number_of_states][bytecode]` 的二维表；运行时根据上一条模板的 `tos_out` 选对应的行。

![TOS 缓存与模板派发](./img/runtime-support-tos-dispatch-sketch.svg)

<p style="text-align: center;">图 2. TOS 缓存与模板派发：读法是左侧看 10 个状态如何落到寄存器与栈内存，右侧看一个模板如何以 tos_in 进入、以 tos_out 选择下一条字节码的入口，底部看入口桩、生成期断言与 GC 根语义。</p>

### 模板契约：tos_in 与 tos_out

`Template` 的描述里保存了每个字节码模板的输入 / 输出状态：

```cpp
class Template {
  int       _flags;
  TosState  _tos_in;   // tos cache state before template execution
  TosState  _tos_out;  // tos cache state after  template execution
  generator _gen;
  // ...
};
```

模板生成函数开头调用 `transition(tos_in, tos_out)`，它并不是运行时动作，只是断言当前生成器声明的状态与模板注册表一致：

```cpp
void TemplateTable::transition(TosState tos_in, TosState tos_out) {
  assert(_desc->tos_in()  == tos_in , "inconsistent tos_in  information");
  assert(_desc->tos_out() == tos_out, "inconsistent tos_out information");
}
```

以最普通的三个模板为例：

```cpp
void TemplateTable::iload(int n) {
  transition(vtos, itos);
  __ movl(rax, iaddress(n));
}

void TemplateTable::iop2(Operation op) {
  transition(itos, itos);
  switch (op) {
  case add  : __ pop_i(rdx); __ addl(rax, rdx); break;
  // ...
  }
}

void TemplateTable::istore(int n) {
  transition(itos, vtos);
  __ movl(iaddress(n), rax);
}
```

把这三段连起来看：`iload` 从局部变量槽读出 `int` 放到 `rax`，输出状态是 `itos`；下一条 `iadd` 的模板按 `itos` 行来选，进入时 `rax` 里已经是第一个操作数，模板只需从表达式栈弹出第二个到 `rdx`，结果仍在 `rax`；再下一条 `istore` 从 `itos` 行取入口，把 `rax` 写回局部变量后进入 `vtos`。这正是为什么 `tos_in/tos_out` 不是注释，而是派发表的行索引契约。

### 派发、入口桩与 GC 根

模板末尾的派发由 `InterpreterMacroAssembler::dispatch_next(TosState state, int step)` 完成：它读取 `bcp + step` 处的下一字节码，推进 `bcp`，再跳到 `Interpreter::dispatch_table(state)[bytecode]`。`generate_and_dispatch` 在 `t->does_dispatch()` 为 false 时，直接用 `t->tos_out()`（或调用方指定的目标状态）调用 `dispatch_next`。`DispatchTable` 内部还有正常 / 安全点两套表（`_normal_table` 与 `_safept_table`），由 safepoint 机制切换 `_active_table`，而派发序言里的 poll 检查决定是否跳到安全点表，所以 TOS 分派和 safepoint 轮询共享同一段入口代码路径。

栈顶值在寄存器、下一条模板却可能要求 `vtos`（值在栈上），两者怎么衔接？`TemplateInterpreterGenerator::set_vtos_entry_points` 为 `vtos` 模板生成多段小序言：

```cpp
address TemplateInterpreterGenerator::set_vtos_entry_points(Template* t, ...) {
  assert(t->is_valid() && t->tos_in() == vtos, "illegal template");
  Label L;
  fep = __ pc();     // ftos entry point
      __ push_f(xmm0);
      __ jmpb(L);
  dep = __ pc();     // dtos entry point
      __ push_d(xmm0);
      __ jmpb(L);
  lep = __ pc();     // ltos entry point
      __ push_l();
      __ jmpb(L);
  aep = bep = cep = sep = iep = __ pc();  // [abcsi]tos entry point
      __ push_i_or_ptr();
  vep = __ pc();     // vtos entry point
  __ bind(L);
```

也就是说，一个 `vtos` 模板在派发表里有多个入口：从 `itos/atos/ltos/ftos/dtos` 跳进来时，先按对应寄存器把栈顶 push 回表达式栈，再汇合到真正的模板体；只有从 `vtos` 跳进来才免掉这一步。反向的“模板调用 C++ 前保存栈顶寄存器”由 `save_result` / `restore_result` 一类辅助代码负责。

两个容易忽略的结论：

- **`atos` 缓存是 GC 根**。解释器停在 safepoint 或调用 C++ 时，如果 oop 还在 `rax` 里，GC 依靠解释器帧对应的 oop map 找到它；所以“把 oop 放寄存器”不是绕过 GC 的逃生门。
- **`TosState` 不是“返回类型”**。`btos/ztos/ctos/stos` 在机器层都按 32 位整数缓存，真正做窄化的位置是方法返回时的 `narrow(result)`（按 `ConstMethod::result_type` 截出 boolean/byte/char/short 的宽度）以及 `tos` 模板的入口契约。

## Allocation Base Classes

HotSpot 的所有 C++ 对象都必须在源码里回答一个问题：**由谁负责释放**。栈对象析构自动还，C 堆对象必须显式 `delete`，ResourceArea 对象靠 `ResourceMark` 批量回滚，Arena 对象随 Arena 析构整块归还，元数据对象依附于类加载器生命周期。基类的 `operator new/delete` 就是这个答案的编译期表达。

![HotSpot 分配基类地图](./img/runtime-support-allocation-family-sketch.svg)

<p style="text-align: center;">图 3. 分配基类地图：读法是先按生命周期从四类基类中选一种，再看 Arena/ResourceArea 内部的 chunk 链表与 bump pointer，最后用底部流程理解一次 Arena 分配从取首块到整链归还的过程。</p>

### CHeapObj 与 CHeapObjBase

JDK 25 把 C 堆分配拆成两层。`CHeapObjBase` 提供带 `MemTag` 的 `operator new` 重载，`CHeapObj<MT>` 是只负责把标签绑定到 `operator new` 的模板外壳：

```cpp
class CHeapObjBase {
 public:
  ALWAYSINLINE void* operator new(size_t size, MemTag mem_tag) {
    return AllocateHeap(size, mem_tag);
  }
  // size + NativeCallStack、nothrow 等重载...
  void operator delete(void* p)     { FreeHeap(p); }
  void operator delete [] (void* p) { FreeHeap(p); }
};

template<MemTag MT>
class CHeapObj {
 public:
  ALWAYSINLINE void* operator new(size_t size) {
    return CHeapObjBase::operator new(size, MT);
  }
  void operator delete(void* p) { CHeapObjBase::operator delete(p); }
};
```

由此，`new Foo(...)`（`Foo : CHeapObj<mtInternal>`）在编译期就决定了这块内存属于哪个 NMT 分类；`delete p` 走 `FreeHeap -> os::free`。错误地用 `free` 或把 `MemTag` 当作构造参数传都不会通过类型系统。

### StackObj 与 AllStatic

`StackObj` 通过 `operator new/delete = delete` 禁止堆分配，它只用于“必须作为局部变量或嵌入对象存在，依靠作用域析构”的类型。`AllStatic` 则是命名空间类记号：

```cpp
struct AllStatic {
  AllStatic() = delete;
  ~AllStatic() = delete;
};
```

所有成员都是静态成员的类型（`os`、`Universe`、`Metaspace` 等）继承 `AllStatic`，表示“永远不要创建实例”。这比在注释里写“do not instantiate”更硬：任何 `new` 或栈上定义都会在编译期失败。

### ResourceObj、ResourceArea 与 ResourceMark

`ResourceObj` 的 `operator new` 进入当前线程的 `ResourceArea`，不进入 C 堆；`ResourceArea` 继承自 `Arena`：

```cpp
class ResourceObj {
 public:
  void* operator new(size_t size) {
    return resource_allocate_bytes(size);
  }
  void operator delete(void* p) = delete;
};
```

线程的 `resource_area()` 是一块按“这里开始”的标记点来回滚的分配区。`ResourceMark` 构造时保存 `{_chunk, _hwm, _max, _size_in_bytes}`（`ResourceArea::SavedState`），析构时调用 `rollback_to(state)`：如果后来开了新 chunk，用 `Chunk::next_chop` 把后续 chunk 全部还回池；把 `_chunk/_hwm/_max` 恢复到标记点；调试构建还会用 `badResourceValue` 填充被回收区间。多个 `ResourceMark` 按作用域嵌套，内层先析构、回滚到自己的标记点；`ResourceArea` 在 ASSERT 下维护 `_nesting`，若线程没有活动 `ResourceMark` 就分配 resource 内存，会触发 `memory leak: allocating without ResourceMark` 的 fatal。

这和 `HandleMark` 的关系是：`HandleArea` 同样继承 `Arena`（标签 `tag_ha`，首块用 `Chunk::tiny_size`），`HandleMark` 管理的是线程句柄区的高水位，回滚/释放逻辑专门服务于 `Handle` 与 JNI 引用，不是普通 `ResourceMark` 的别名。JavaCalls 进入 Java 前构造 `HandleMark`、退出前析构，就是为了清掉本次调用临时创建的句柄。

### ArenaObj 与 Arena

需要“一批对象一起释放”的场景（C2 编译、临时数据结构、句柄区）用 `Arena`。`ArenaObj` 只允许 placement new：

```cpp
class ArenaObj {
 public:
  void* operator new(size_t size, Arena *arena) throw();
  void* operator new[](size_t size, Arena *arena) throw() = delete;
  // 普通 new / delete 均被删除
};

void* ArenaObj::operator new(size_t size, Arena *arena) throw() {
  return arena->Amalloc(size);
}
```

`Arena` 的核心是一串 `Chunk`（`_first` 头、`_chunk` 当前块）和三个指针：`_hwm` 已分配高水位、`_max` 当前块末尾；分配就是先对齐、再做指针加法：

```cpp
void* internal_amalloc(size_t x, AllocFailType alloc_failmode) {
  assert(is_aligned(x, BytesPerWord), "misaligned size");
  if (pointer_delta(_max, _hwm, 1) >= x) {
    char *old = _hwm;
    _hwm += x;
    return old;
  } else {
    return grow(x, alloc_failmode);
  }
}
```

几个读源码时容易忽略的点：

- `Amalloc(x)` 先用 `ARENA_ALIGN` 对齐到 8 字节（64 位字）；`AmallocWords(x)` 假定已按 `BytesPerWord` 对齐。两者在 64 位上等价，在 32 位上 `Amalloc` 还需要把 `_hwm` 提到 64 位边界。
- `Chunk` 不是每个对象一个 malloc，而是按块申请。标准块大小有 `tiny_size`、`init_size`、`medium_size`、`size` 四档（分别是 256、1K、10K、32K 减去 `slack`），`ChunkPool` 为这四档维护池，`Arena::grow` 不够时先从池里取，池空再 `os::malloc(..., mtChunk)` 新建。`ChunkPoolCleaner` 是一个 5000ms 周期的清理任务。
- `Afree(ptr, size)` 只有在 `ptr + size == _hwm`（释放的是最后一块）时才回退 `_hwm`，否则直接丢弃；所以 Arena 不是通用 free-list，它优化的是“批量释放”，不是单个对象反复分配释放。
- 析构时 `destruct_contents()` 沿 `_first` 整链 `Chunk::chop`，把标准块还池、非标准块 `os::free`。`Arena` 本身继承 `CHeapObjBase`，但它的 chunk 列表与 `_size_in_bytes` 计入 NMT 的 arena / chunk 分类，`MemTracker::record_new_arena/free` 负责统计。
- `Arena` 有两个分类维度：`MemTag _mem_tag` 给 NMT（如 `mtThread`、`mtCompiler`），`Arena::Tag _tag` 给 CompilationMemoryStatistic（如 C2 的 `tag_node`、`tag_type`、`tag_reglive`，以及 `tag_ra`、`tag_ha`）。不要把两者当成同一个枚举。

### MetaspaceObj 与 AnyObj

`MetaspaceObj` 是元数据对象的基类，**不能**按普通 C++ 接口随便 delete：

```cpp
class MetaspaceObj {
 public:
  void* operator new(size_t size, ClassLoaderData* loader_data,
                     size_t word_size, Type type, JavaThread* thread) throw();
  void* operator new(size_t size, ClassLoaderData* loader_data,
                     size_t word_size, Type type) throw();
  void operator delete(void* p) = delete;
};
```

分配走 `Metaspace::allocate(loader_data, word_size, type)`（在 `memory/allocation.cpp` 中转发），释放由 `MetadataFactory` / `ClassLoaderData` 在类卸载或元数据回收时按 `Type` 统一处理。因此 `MetaspaceObj` 的生命周期与类加载器、CDS 共享区绑定，而不是调用方的栈作用域；细节见 [Metaspace](/docs/CS/Java/JDK/JVM/Metaspace.md)。

`AnyObj` 是历史遗留的“可分配在栈 / resource / C heap / Arena 的任意对象”基类，通过 `new (AnyObj::C_HEAP)`、`new (arena)` 或普通 `new` 选择去向，并在 DEBUG 构建中多出 `_allocation_t[2]` 两个字做分配类型校验。它仍在 JDK 25 源码中，但新代码应优先使用前面那些职责单一的基类；`AnyObj::operator delete` 也只允许销毁 `C_HEAP` 的实例。

## OS Abstraction

### os:: + pd_*：共享实现与平台钩子

`os` 继承 `AllStatic`，对外提供平台无关的静态 API；共享逻辑集中在 `runtime/os.cpp`，真正的系统调用落在各平台的 `pd_*` 钩子上（Linux 在 `os/linux/os_linux.cpp`，POSIX 公共部分在 `os/posix/os_posix.cpp`，CPU 相关在 `os_cpu/`）。这种切分不是为了“多一层”，而是把三类事固定放在同一处：

1. **参数校验与失败策略**：`os::commit_memory` 返回 `bool`，`os::commit_memory_or_exit` 失败即 `vm_exit_out_of_memory`；调用者按“能否回退”选接口。
2. **NMT / 日志记账**：`reserve_memory` 成功后调 `MemTracker::record_virtual_memory_reserve`，`commit_memory` 调 `record_virtual_memory_commit`；`uncommit_memory` / `release_memory` 在 NMT 开启时用 `NmtVirtualMemoryLocker` 包住平台调用和记账，保证两者原子一致。
3. **平台细节归一**：页大小、分配粒度、CPU 数、容器限制、线程栈保护页等不同平台差异，都在这里翻译成统一数值。

常见查询与生命周期入口：

| 主题 | 入口 | JDK 25 关键点 |
| :-- | :-- | :-- |
| OS 固定信息 | `OSInfo::vm_page_size()` / `vm_allocation_granularity()` | 启动时只设置一次；`PageSizes` 用位图保存支持的页大小集合 |
| 虚拟内存 | `os::reserve_memory` / `commit_memory` / `uncommit_memory` / `release_memory` | 公共层做 NMT 记账，Linux 用 `mmap` 四态重映射 |
| 保护页 | `os::protect_memory` / `guard_memory` / `unguard_memory` | Linux 走 `mprotect`；栈 yellow/red/reserved 区靠它设 `PROT_NONE` |
| 线程 | `os::create_thread` / `create_main_thread` / `create_attached_thread` | `pthread_create` 前组装 `pthread_attr_t`、stack size、guardsize |
| CPU / 容器 | `os::active_processor_count` / `initial_active_processor_count` | `-XX:ActiveProcessorCount` > `OSContainer` > Linux 原生探测 |
| 时间 | `os::elapsedTime` / `elapsed_counter` / `javaTimeNanos` | Linux 用 `CLOCK_MONOTONIC`；`elapsed_counter` 减启动基线 |
| 启动顺序 | `os::init` → `os::init_2` → `os::init_before_ergo` | 先取页大小/系统信息，解析参数后初始化，再固化 ergo 所需的初始 CPU 数与页配置 |

![os 抽象层与 Linux 虚拟内存四态](./img/runtime-support-os-vm-lifecycle-sketch.svg)

<p style="text-align: center;">图 4. os 抽象与 Linux 虚拟内存四态：读法是上半看 HotSpot 调用者如何经共享的 os:: 落到各平台 pd_*，下半按 reserve → commit → uncommit → release 看四个状态对应的 mmap / munmap 操作与 NMT 记账。</p>

### 虚拟内存：reserve、commit、uncommit、release 的真实语义

以 Linux 为例，公共封装先做校验与记账：

```cpp
char* os::reserve_memory(size_t bytes, MemTag mem_tag, bool executable) {
  char* result = pd_reserve_memory(bytes, executable);
  if (result != nullptr) {
    MemTracker::record_virtual_memory_reserve(result, bytes, CALLER_PC, mem_tag);
    log_debug(os, map)("Reserved " RANGEFMT, RANGEFMTARGS(result, bytes));
  } else {
    log_info(os, map)("Reserve failed (%zu bytes)", bytes);
  }
  return result;
}
```

`pd_reserve_memory` 在 Linux 进入 `anon_mmap`，核心是先占地址、不允许误触：

```cpp
const int flags = MAP_PRIVATE | MAP_NORESERVE | MAP_ANONYMOUS |
                  ((requested_addr != nullptr) ? MAP_FIXED_NOREPLACE : 0);
char* addr = (char*)::mmap(requested_addr, bytes, PROT_NONE, flags, -1, 0);
```

- `PROT_NONE`：保留区不可读、不可写、不可执行，任何提前访问都会在“未提交”状态立即 fault，而不是悄悄拿到 swap。
- `MAP_NORESERVE`：保留阶段不承诺换取物理页或 swap，因此大堆可以先把虚拟地址圈住。
- `MAP_FIXED_NOREPLACE`：仅在指定地址保留时使用；如果该地址已有映射就失败，避免 `MAP_FIXED` 覆盖无关映射。

`commit` 在 Linux 不是 `mprotect`，而是把同一段地址用 `MAP_FIXED` 重新映射成可读写区：

```cpp
int os::Linux::commit_memory_impl(char* addr, size_t size, bool exec) {
  int prot = exec ? PROT_READ|PROT_WRITE|PROT_EXEC : PROT_READ|PROT_WRITE;
  uintptr_t res = (uintptr_t) ::mmap(addr, size, prot,
                                     MAP_PRIVATE|MAP_FIXED|MAP_ANONYMOUS, -1, 0);
  // ...失败时按 recoverable_mmap_error 决定返回 errno 还是 exit OOM
}
```

`MAP_FIXED` 的语义是用新映射替换 `[addr, addr+size)` 的旧映射；因为之前这里就是 `PROT_NONE` 的匿名保留区，替换后原先的“保留”状态变为“已提交可读写”。可恢复的 mmap 错误返回非零让上层决定，不可恢复错误直接 `vm_exit_out_of_memory`。这解释了为什么 `commit_memory` 调用前后地址不变、但页表里已从保护状态换成了 RW（以及是否可执行）映射。

剩下的三个操作与它对称：

| 操作 | Linux 实现 | 地址是否保留 | NMT 记账 |
| :-- | :-- | :-- | :-- |
| `reserve_memory` | `mmap(NULL, bytes, PROT_NONE, MAP_PRIVATE|MAP_NORESERVE|MAP_ANONYMOUS)` | 保留 | `record_virtual_memory_reserve` |
| `commit_memory` | `mmap(addr, size, PROT_READ|PROT_WRITE[|PROT_EXEC], MAP_PRIVATE|MAP_FIXED|MAP_ANONYMOUS)` | 保留（内容变为已提交） | `record_virtual_memory_commit` |
| `uncommit_memory` | `mmap(addr, size, PROT_NONE, MAP_PRIVATE|MAP_FIXED|MAP_NORESERVE|MAP_ANONYMOUS)` | 保留（回到未提交） | `record_virtual_memory_uncommit`，和平台调用同处 `NmtVirtualMemoryLocker` |
| `release_memory` | `munmap(addr, size)` | 归还虚拟地址空间 | `record_virtual_memory_release`，同样持锁原子记账 |
| `protect_memory` / `guard_memory` | `mprotect(addr, size, PROT_*)` | 不变 | 不改 NMT 提交状态；它只是页权限 |

`commit_memory(addr, size, alignment_hint, executable)` 还会在 commit 成功后调用 `realign_memory`，让某些平台按对齐提示调整；`attempt_reserve_memory_at` 在 `SimulateFullAddressSpace` 开启时直接返回空，用于测试失败路径。`ReservedSpace`、GC 的堆保留区、卡表 / 元空间映射最终都通过这几条 API 申请虚拟地址；具体 GC 分区与提交时机见 [Heap Initialization](/docs/CS/Java/JDK/JVM/GC/HeapInitialization.md)。

### 线程、时间、CPU 与信号

**线程创建**（`os::create_thread`）在 Linux 上的主干：

1. `new (std::nothrow) OSThread()` 分配 OS 线程壳，状态置为 `ALLOCATED`，挂到 `Thread::osthread()`。
2. `pthread_attr_init` + `PTHREAD_CREATE_DETACHED`；stack size 先由 `os::Posix::get_initial_stack_size(thr_type, req_stack_size)` 决定，再按平台需要加上 guard / TLS 调整。
3. `pthread_attr_setguardsize` 设置 glibc 保护页（HotSpot 自己也有一层 JVM guard）；开启 `AdjustStackSizeForTLS` 时加上静态 TLS 区大小；`THPStackMitigation` 下若栈大小恰好是 THP 页大小整数倍，还会额外加一页，避免 khugepaged 合并相邻线程栈。
4. `pthread_attr_setstacksize` 校验通过后 `pthread_create`；遇到 `EAGAIN` 做最多 4 次尝试（1ms 起指数退避），失败则打日志并返回 false。成功路径线程状态从 `ALLOCATED` 进入 `INITIALIZED`（完整握手见 [Thread](/docs/CS/Java/JDK/JVM/Thread.md)）。

**时间**：Linux 的 `os::javaTimeNanos()` 读取 `CLOCK_MONOTONIC`；`os::elapsedTime()` 只是 `elapsed_counter()/elapsed_frequency()`，其中 `elapsed_counter` 减去了 `os::init` 阶段（`os::Posix::init`）记录的 `initial_time_count`，频率固定为纳秒。因此 `elapsedTime` 适合测事件间隔、safepoint 耗时、JFR 时间戳，不适合当墙钟日期。

**CPU 与容器**：`os::active_processor_count()` 先看 `-XX:ActiveProcessorCount` 是否手动覆盖，再看 `OSContainer::is_containerized()` 是否成立并走容器感知的 `active_processor_count()`，最后才走 Linux 原生探测。`os::init_before_ergo()` 把当时的值记入 `_initial_active_processor_count`，之后 JVM ergonomics（例如 GC 线程数默认值）使用这个初始值，而不是每次动态重算。

**信号与异常包装**：`os::os_exception_wrapper` 用于把 Java 调用包进平台异常保护（SEH / 信号处理），在崩溃转储、JavaCalls 等边界上拦截错误；`os::initialize_jdk_signal_support` 启动信号线程，分发 `SIGQUIT`、`SIGBREAK` 等请求。它们和虚拟内存、线程同属 `os` 抽象，只是普通业务代码较少直接调用。

**失败策略与观测**：`os::reserve_memory` 失败返回 `nullptr`；`os::commit_memory` 返回 `false`；`commit_memory_or_exit` 直接终止并报 `OOM_MMAP_ERROR`。定位内存映射可开 `-Xlog:os+map=debug`，线程创建问题可开 `-Xlog:os+thread=info`（失败路径本身会以 warning 打印 `pthread_create` 错误与容器信息）。

## Heap Allocation and NMT

### 从 CHeapObj 到 os::malloc

C 堆分配链是：`CHeapObj<MT>::operator new` → `CHeapObjBase::operator new` → `AllocateHeap` → `os::malloc` → libc `malloc`。`AllocateHeap` 负责把空指针翻译成 VM 级 OOM：

```cpp
char* AllocateHeap(size_t size, MemTag mem_tag,
                   const NativeCallStack& stack, AllocFailType alloc_failmode) {
  char* p = (char*) os::malloc(size, mem_tag, stack);
  if (p == nullptr && alloc_failmode == AllocFailStrategy::EXIT_OOM) {
    vm_exit_out_of_memory(size, OOM_MALLOC_ERROR, "AllocateHeap");
  }
  return p;
}
```

`os::malloc` 本身远比“调用一次 `malloc`”复杂：

```cpp
void* os::malloc(size_t size, MemTag mem_tag, const NativeCallStack& stack) {
  // NMTPreInit 处理启动早期分配；此时参数可能尚未解析
  void* rc = nullptr;
  if (NMTPreInit::handle_malloc(&rc, size)) return rc;

  size = MAX2((size_t)1, size);                 // malloc(0) 统一成非空块
  if (MemTracker::check_exceeds_limit(size, mem_tag)) return nullptr;

  const size_t outer_size = size + MemTracker::overhead_per_malloc();
  if (outer_size < size) return nullptr;        // 溢出检查

  void* const outer_ptr = permit_forbidden_function::malloc(outer_size);
  if (outer_ptr == nullptr) return nullptr;

  void* const inner_ptr = MemTracker::record_malloc((address)outer_ptr, size, mem_tag, stack);

  if (CDSConfig::is_dumping_static_archive()) {
    ::memset(inner_ptr, 0, size);               // 静态归档要求确定性零填充
  } else if (ZapCHeap) {
    ::memset(inner_ptr, uninitBlockPad, size);  // 调试模式填未初始化模式
  }
  return inner_ptr;
}
```

这段代码里有四个容易漏掉的工程决定：

1. **`malloc(0)` 也要返回唯一的非空指针**：不同 libc 对 `malloc(0)` 的返回值选择不同，HotSpot 统一改成 1 字节，避免上层把“合法空块”和“OOM”混为一谈。
2. **`permit_forbidden_function::malloc` 不是装饰**：HotSpot 通过编译告警禁止业务代码直接调用 `malloc/free/realloc/exit` 等裸函数；需要用的地方必须显式写 `permit_forbidden_function::...`，让代码审查一眼看到例外。
3. **NMT 头部开销先加进外层大小**：`overhead_per_malloc()` 在 NMT 开启时返回 `sizeof(MallocHeader) + sizeof(uint16_t)`（LP64 上 `MallocHeader` 为 16 字节，再加 2 字节 footer canary），关闭时返回 0。因此同一个 `size` 在 NMT 开/关时向 libc 申请的真实字节数不同。
4. **返回的是 `inner_ptr` 而不是 libc 的 `outer_ptr`**：NMT 头部插在两者之间；`free` 时再由头部反推 `outer_ptr`。

`os::free` 对称地先剥离头部：

```cpp
void os::free(void* memblock) {
  if (NMTPreInit::handle_free(memblock)) return;
  if (memblock == nullptr) return;

  void* const old_outer_ptr = MemTracker::record_free(memblock);
  permit_forbidden_function::free(old_outer_ptr);
}
```

`MemTracker::record_free` 在 NMT 关闭时原样返回 `memblock`；开启时 `MallocTracker::record_free_block` 解析头部、校验 canary、调用 `deaccount` 记回 NMT 统计、把块标记为 dead，再返回 `outer_ptr`。

### MallocHeader 与 NMT 追踪块

![C 堆分配链与 NMT 头](./img/runtime-support-cheap-nmt-sketch.svg)

<p style="text-align: center;">图 5. C 堆分配链与 NMT 头：读法是上半从 CHeapObj 到 libc malloc 看每一步的校验、开销与返回值，下半看一块被追踪内存从左到右的 MallocHeader、用户数据和 footer canary，以及右侧 ADLC 独立分配器的对照。</p>

NMT 开启时，一块 `os::malloc` 分配的真实布局是：

```text
   outer_ptr                         memblock (返回给调用方)
      │                                   │
      ▼                                   ▼
  ┌──────────────┬────────────────────┬──────┐
  │ MallocHeader │   用户数据 size 字节  │footer│
  │   16B (LP64) │                    │ 2B   │
  └──────────────┴────────────────────┴──────┘
```

`MallocHeader` 的字段（`nmt/mallocHeader.hpp`）是：

| 字段 | 作用 |
| :-- | :-- |
| `_size` | 用户请求的字节数（不是 outer_size） |
| `_mst_marker` | 指向 MallocSiteTable 中调用栈记录的标记；`summary` 级别为 0 |
| `_mem_tag` | 分配点传入的 `MemTag` |
| `_canary` | 头部 canary（`0xE99E` live / `0xD99D` dead；32 位还有 `_alt_canary`） |
| 末尾 2B footer | 通过 `footer_address() = this + sizeof(MallocHeader) + _size` 定位；live / dead 有独立标记值 |

`MallocTracker::record_malloc` 先记录 NMT 统计（`NMT_detail` 时把 `NativeCallStack` 记到 `MallocSiteTable` 并拿到 `mst_marker`），再用 placement new 在原地址构造 `MallocHeader`，返回 `base + sizeof(MallocHeader)` 作为用户指针，并断言 64 位按 16 字节对齐。`record_free_block` 反向由用户指针减 `sizeof(MallocHeader)` 得到头部，`resolve_checked` 验证 canary、size 和指针位置；若越界覆盖了 footer canary 也能被检测到。

`realloc` 在 NMT 开启时最微妙：`os::realloc` 先从旧头部取出 `FreeInfo`，调用 `header->mark_block_as_dead()`，然后对 **header 指针** 调 `permit_forbidden_function::realloc(header, new_outer_size)`；如果 libc 返回空，旧块仍然有效，需要 `header->revive()` 才能返回空；源码在 `realloc` 之前保存 `FreeInfo` 并把旧块标成 dead；`realloc` 成功后才 `deaccount(free_info)` 并按新尺寸 `record_malloc`，失败则 `revive()` 并返回空。`realloc` 的扩容还受 `-XX:MallocLimit` 检查（只对增长部分 `size - old_size` 计入限制），这是 MallocLimit 能拦住“某类原生内存持续膨胀”的原因。

`-XX:MallocLimit` 的检查发生在 `os::malloc` / `os::realloc` 进入 libc 之前，支持全局上限或按 `MemTag` 分类（如 `compiler:200m`、`code:100m`），并可设置触发 OOM 或 fatal。它和 NMT 的区别是：NMT 是账本与诊断，`MallocLimit` 是主动熔断。

### ADLC 的独立分配器

ADLC 是 `adlc` 目录下的独立程序，不链接进 `libjvm.so`，也不使用 `os::malloc`、`CHeapObj` 或 `Arena`。它有一套同形但更简单的实现：

```cpp
void* AdlAllocateHeap(size_t size) {
  unsigned char* ptr = (unsigned char*) malloc(size);
  if (ptr == nullptr && size != 0) {
    fprintf(stderr, "Error: Out of memory in ADLC\n");
    fflush(stderr);
    exit(1);
  }
  return ptr;
}
```

- 基类叫 `AdlCHeapObj` 与 `AdlAllStatic`；`AdlCHeapObj::operator new` 调 `AdlAllocateHeap`，`AdlAllStatic` 只是命名空间标记（类声明存在但没有实例；其 `operator new` 只有声明没有定义，误用会链接失败）。
- `AdlChunk` / `AdlArena` 同样是“块链表 + bump pointer”：首块 1024 字节，后续默认 32768 字节；`Amalloc` 对齐后指针加法，`grow` 挂新块，析构 `~AdlArena()` 调 `_first->chop()` 整链释放。`AdlArena` 还提供 `Acalloc`、`Arealloc`、`reset` 等便利方法。
- 它没有 `MemTag`、没有 NMT 头部、没有 `MallocHeader`，失败直接打印到 stderr 并 `exit(1)`；因为进程生命周期只是生成 C1/C2 的汇编器文件，不需要 JVM 运行期的内存账本。
- 排查原则：`jcmd VM.native_memory` 看到的是 JVM 进程内 `os::malloc` / NMT 记账的原生内存；ADLC 的分配发生在构建期另一个进程里，不应拿 NMT 账本去解释。

## Cross-Layer Notes

把本页与相邻分册串起来，有几条固定读法：

- **读解释器**：`TosState` 决定模板入口行；需要落栈时由 `set_vtos_entry_points` 的序言处理；`interpreter.md` 里的每条字节码模板都会标注 `tos_in` / `tos_out`，不要把它们当作注释跳过。
- **读 Handles / JavaCall**：`HandleMark` 管理 `HandleArea`（Arena 家族），`JavaCallWrapper` 会切换 active handle block 与锚点；这些“临时句柄为什么不能泄漏”直接依赖 `ResourceMark/HandleMark` 的回滚模型。
- **读 Metaspace**：`MetaspaceObj::operator new` 不是 `os::malloc`；`operator delete` 被删除，元数据由 `ClassLoaderData` / `MetadataFactory` 回收，`Metaspace` 页的提交也走 `os::commit_memory`。
- **读 GC / ReservedSpace**：虚拟内存的 `reserve` 与 `commit` 是两个独立状态；G1 等收集器提交/解提交堆区时调用的是 `os::commit_memory` / `uncommit_memory`，不是 `mprotect`。若看到 `mprotect`，多半是 `guard_memory` 或 `protect_memory`，不要和提交混淆。
- **读 NMT 数据**：`-XX:NativeMemoryTracking=summary|detail` 打开账本，用 `jcmd <pid> VM.native_memory summary`（或 `detail`）查看；`MallocLimit` 是分配前的硬上限，NMT 是分配后的统计，两者排查方向不同。

## Links

- [JVM](/docs/CS/Java/JDK/JVM/JVM.md)
- [interpreter](/docs/CS/Java/JDK/JVM/interpreter.md)
- [Thread](/docs/CS/Java/JDK/JVM/Thread.md)
- [JavaCall](/docs/CS/Java/JDK/JVM/JavaCall.md)
- [Handles](/docs/CS/Java/JDK/JVM/Handles.md)
- [Metaspace](/docs/CS/Java/JDK/JVM/Metaspace.md)

## References

- [OpenJDK `jdk-25.0.5-ga`: `utilities/globalDefinitions.hpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/utilities/globalDefinitions.hpp)
- [OpenJDK `jdk-25.0.5-ga`: `interpreter/templateTable.hpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/interpreter/templateTable.hpp)
- [OpenJDK `jdk-25.0.5-ga`: `cpu/x86/templateTable_x86.cpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/cpu/x86/templateTable_x86.cpp)
- [OpenJDK `jdk-25.0.5-ga`: `memory/allocation.hpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/memory/allocation.hpp)
- [OpenJDK `jdk-25.0.5-ga`: `memory/arena.hpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/memory/arena.hpp)
- [OpenJDK `jdk-25.0.5-ga`: `runtime/os.hpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/runtime/os.hpp)
- [OpenJDK `jdk-25.0.5-ga`: `runtime/os.cpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/runtime/os.cpp)
- [OpenJDK `jdk-25.0.5-ga`: `os/linux/os_linux.cpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/os/linux/os_linux.cpp)
- [OpenJDK `jdk-25.0.5-ga`: `nmt/mallocHeader.hpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/nmt/mallocHeader.hpp)
- [OpenJDK `jdk-25.0.5-ga`: `nmt/memTag.hpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/nmt/memTag.hpp)
- [OpenJDK `jdk-25.0.5-ga`: `adlc/adlArena.cpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/adlc/adlArena.cpp)
