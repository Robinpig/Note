## Introduction

ZGC 的核心前提是：**堆里的引用不是裸地址，而是带元数据的着色指针（colored pointer / zpointer）**。GC 阶段、对象代数、标记状态、是否已 remap，都直接编码在指针不参与寻址的低位里；因此 load barrier 和 store barrier 只要检查/改写这几位，就能判断「这个引用是否可以直接解引用，还是需要先修复」。

理解 zpointer 是理解 ZGC 所有屏障、转发和自愈逻辑的起点：**屏障看到的不是「对象」，而是「指针的位模式」**。

## zpointer Layout

JDK 25 的 zpointer 由 **48 位地址信息 + 低 16 位元数据**组成。`zAddress.hpp` 开头的注释给出了完整布局：

```cpp
// Layout of metadata bits in colored pointer / zpointer.
//
// A zpointer is a combination of the address bits (heap base bit + offset)
// and two low-order metadata bytes, with the following layout:
//
// RRRRMMmmFFrr0000
// ****               : Used by load barrier
// **********         : Used by mark barrier
// ************       : Used by store barrier
//             ****   : Reserved bits
//
// The table below describes what each color does.
//
// +-------------+-------------------+--------------------------+
// | Bit pattern | Description       | Included colors          |
// +-------------+-------------------+--------------------------+
// |     rr      | Remembered bits   | Remembered[0, 1]         |
// +-------------+-------------------+--------------------------+
// |     FF      | Finalizable bits  | Finalizable[0, 1]        |
// +-------------+-------------------+--------------------------+
// |     mm      | Marked young bits | MarkedYoung[0, 1]        |
// +-------------+-------------------+--------------------------+
// |     MM      | Marked old bits   | MarkedOld[0, 1]          |
// +-------------+-------------------+--------------------------+
// |    RRRR     | Remapped bits     | Remapped[00, 01, 10, 11] |
// +-------------+-------------------+--------------------------+
```

对应到常量定义，各字段的位置是固定的：

```cpp
const size_t      ZPointerReservedShift   = 0;
const size_t      ZPointerReservedBits    = 4;

const size_t      ZPointerRememberedShift = ZPointerReservedShift + ZPointerReservedBits;
const size_t      ZPointerRememberedBits  = 2;

const size_t      ZPointerMarkedShift     = ZPointerRememberedShift + ZPointerRememberedBits;
const size_t      ZPointerMarkedBits      = 6;

const size_t      ZPointerRemappedShift   = ZPointerMarkedShift + ZPointerMarkedBits;
const size_t      ZPointerRemappedBits    = 4;
```

| 位段（从高到低） | 位数 | 含义 | 谁检查 |
| --- | --- | --- | --- |
| `RRRR`（bit 15..12） | 4 | remapped 状态，编码 young/old 当前轮次的 remap 位 | load barrier |
| `MM`（bit 11..10） | 2 | marked old 的当前位/备用位 | mark barrier |
| `mm`（bit 9..8） | 2 | marked young 的当前位/备用位 | mark barrier |
| `FF`（bit 7..6） | 2 | finalizable（软/弱/虚引用相关）标记位 | mark barrier |
| `rr`（bit 5..4） | 2 | remembered（old→young 记忆集）标记位 | store barrier |
| `0000`（bit 3..0） | 4 | 保留位，当前不使用 | — |

两个设计细节值得留意：

- **每种标记位都是成对的 `[0, 1]`**：GC 每轮翻转「当前使用哪一位」，就能在不遍历全堆清零的情况下开始新一轮标记。`ZPointerRemappedYoungMask` 和 `ZPointerRemappedOldMask` 各自在 `0101` / `1010` 与 `0011` / `1100` 之间交替，两者按位与得到 `RRRR` 中唯一置 1 的那一位（`Remapped00/01/10/11`）。
- **remapped 不是一个简单布尔位**，而是 4 位 one-hot 编码，同时表达 young 和 old 两个维度的 remap 状态；这样 load barrier 只需检查一个 bad mask 就能判断「是否已经 load-good」。

![zpointer 位布局与 good/bad 掩码](./img/zgc-pointer-layout-sketch.svg)

<p style="text-align: center;">图 1. zpointer 位布局与 good/bad 掩码：低 16 位从高到低依次是 remapped（4 位）、marked old（2 位）、marked young（2 位）、finalizable（2 位）、remembered（2 位）和保留位；load/store/mark barrier 各自只关心其中一段</p>

## Good / Bad Masks

指针能否被 load barrier 直接放行，不取决于某一个位，而取决于**一组 bad mask 是否全为 0**。`zAddress.inline.hpp` 中的判定非常直白：

```cpp
inline bool ZPointer::is_load_bad(zpointer ptr) {
  return untype(ptr) & ZPointerLoadBadMask;
}

inline bool ZPointer::is_load_good(zpointer ptr) {
  return !is_load_bad(ptr) && !is_null(ptr);
}

inline bool ZPointer::is_mark_bad(zpointer ptr) {
  return untype(ptr) & ZPointerMarkBadMask;
}

inline bool ZPointer::is_store_bad(zpointer ptr) {
  return untype(ptr) & ZPointerStoreBadMask;
}
```

三类掩码是包含关系：

```cpp
const uintptr_t   ZPointerLoadMetadataMask  = ZPointerRemappedMask;
const uintptr_t   ZPointerMarkMetadataMask  = ZPointerLoadMetadataMask | ZPointerMarkedMask;
const uintptr_t   ZPointerStoreMetadataMask = ZPointerMarkMetadataMask | ZPointerRememberedMask;
const uintptr_t   ZPointerAllMetadataMask   = ZPointerStoreMetadataMask;
```

- **load-good** 只看 `RRRR`：指针已经 remap 到当前轮次，可以直接解引用
- **mark-good** 在 load-good 基础上再看 `mm/MM/FF`：对象已被本轮标记
- **store-good** 再加上 `rr`：该字段已经登记进 remembered set，写屏障无需重复处理

`ZPointerLoadGoodMask`、`ZPointerMarkGoodMask`、`ZPointerStoreGoodMask` 这些「good 掩码」在每次 `flip_mark_start()` / `flip_relocate_start()` 时翻转并调用 `ZBarrierSet::assembler()->patch_barriers()`，更新 nmethod 中已经生成的屏障代码。

## Fast Path and Bit Overlap

x86 上 load barrier 的快路径只做**一条投机移位**：把指针右移当前「load-good shift」对应的位数，移位结果同时完成两件事——检查是否 load-good、剥掉元数据。`zBarrier.hpp` 的注释解释了其约束：

```cpp
// A pointer is safe to expose if it does not have any load-bad bits set in its
// metadata bits. In the C++ code and non-nmethod generated code, that is checked
// by testing the pointer value against a load-bad mask, checking that no bad bit
// is set, followed by a shift, removing the metadata bits if they were good.
// However, for nmethod code, the test + shift sequence is optimized in such
// a way that the shift both tests if the pointer is exposable or not, and removes
// the metadata bits, with the same instruction.
```

为了配合这条移位，`zAddress.hpp` 把部分地址位安排到元数据高位「重叠的零位」上：

```cpp
// The low order zero address bits sometimes overlap with the high order zero metadata
// bits, depending on the remapped bit being set.
//
//             vvv- overlapping address and metadata zeros
//    aaa...aaa0001MMmmFFrr0000 = Remapped00 zpointer
//
//             vv-- overlapping address and metadata zeros
//   aaa...aaa00010MMmmFFrr0000 = Remapped01 zpointer
//
//             v--- overlapping address and metadata zero
//  aaa...aaa000100MMmmFFrr0000 = Remapped10 zpointer
//
//             ---- no overlapping address and metadata zeros
// aaa...aaa0001000MMmmFFrr0000 = Remapped11 zpointer
```

这条优化有两个硬约束（同样来自 `zBarrier.hpp` 注释）：整个 GC 阶段只能出现 **4 种 good pattern**，且每种 pattern **只能有一个位为 1**。这就是分代 ZGC 要把「读时标记」搬到 store barrier 的原因——否则 load 位图会需要更多组合，快路径的投机移位不再成立。

## Address Bits and Heap Size

地址位从 bit 16 往上排，理论上 48 位足够寻址 256 TB；但实际位宽由平台决定。x86_64 的实现把偏移位宽限制在 **42–44 位**：

```cpp
size_t ZPlatformAddressOffsetBits() {
#ifdef ADDRESS_SANITIZER
  return 44;
#else
  const size_t min_address_offset_bits = 42; // 4TB
  const size_t max_address_offset_bits = 44; // 16TB
  const size_t address_offset = ZGlobalsPointers::min_address_offset_request();
  const size_t address_offset_bits = log2i_exact(address_offset);
  return clamp(address_offset_bits, min_address_offset_bits, max_address_offset_bits);
#endif
}
```

AArch64 则通过探测最高有效虚拟地址位来推算偏移位宽，再留出元数据所需的 3 位。因此：

| 平台 | 地址偏移位 | 最大堆 |
| --- | --- | --- |
| x86_64 | 42–44 | 4 TB–16 TB（随启动参数与地址空间探测） |
| AArch64 | 取决于探测结果，通常不超过 44 | 最高 16 TB 量级 |

元数据只占低 16 位，分代并没有把最大堆从 16 TB 抬高；「分代后能突破 16 TB」是常见误读。真正变化的是**取消 multi-mapping 后不再占用额外的虚拟地址视图**，以及同一指针能表达 young/old 两套状态。

## Why No CompressedOops

ZGC 与 CompressedOops 不能同时启用：

- CompressedOops 把 64 位引用压成 32 位偏移，依赖堆基址对齐和低 3 位恒为 0；而 ZGC 需要低 16 位承载元数据，二者对指针位的用法冲突
- CompressedOops 的上限是 32 GB，而 ZGC 面向的是百 GB 到 TB 级堆
- ZGC 的 `zpointer` 本身就是 64 位值，对象字段里没有「32 位压缩引用」这种形态

因此开启 ZGC 的进程，引用字段占用的内存比开启 CompressedOops 的 G1/Parallel 更大，这是选择 ZGC 时必须接受的固定成本。

## Historical Note: Non-Generational ZGC

JDK 21 之前（非分代阶段）的 ZGC 把元数据放在**高阶位**，并通过 **multi-mapping** 把同一段物理内存映射到 Marked0 / Marked1 / Remapped 三个虚拟地址视图，用「落在哪个视图」隐式表示颜色。JDK 25 已移除该模式，相关源码分支和 `ZGenerational` 参数都不存在。阅读旧文章时注意两点区别：

1. 「`ps` 看到的堆是 3 倍」说的是**虚拟地址空间**被映射了三次，不是物理 RSS 真的三倍
2. 分代 ZGC 改为低阶位元数据 + 显式掩码判定，快路径从「依赖视图的零成本解引用」变成「单条投机移位」，但换来了更丰富的位编码和统一的可移植性

## Links

- [ZGC 枢纽页与知识地图](/docs/CS/Java/JDK/JVM/GC/ZGC.md)
- [ZGC Load Barrier](/docs/CS/Java/JDK/JVM/GC/ZGC/LoadBarrier.md)
- [ZGC Generational](/docs/CS/Java/JDK/JVM/GC/ZGC/Generational.md)
- [Shenandoah Brooks Pointer](/docs/CS/Java/JDK/JVM/GC/Shenandoah/BrooksPointer.md)

## References

1. [ZGC source: zAddress.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/z/zAddress.hpp)
2. [ZGC source: zAddress.inline.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/z/zAddress.inline.hpp)
3. [ZGC source: zBarrier.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/z/zBarrier.hpp)
4. [ZGC source: zAddress_x86.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/cpu/x86/gc/z/zAddress_x86.cpp)
5. [JEP 439: Generational ZGC](https://openjdk.org/jeps/439)
6. [Deep Dive into ZGC](https://dl.acm.org/doi/pdf/10.1145/3538532)
