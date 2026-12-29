## Introduction

**Intrinsic（内建函数 / 内建方法）** 是 HotSpot 对少数 `java.*` 方法的特殊编译处理：调用点在字节码里与普通方法无异，但 JIT 认识它的 `(class, name, signature)`，可以直接替换成手写 IR、手写汇编 Stub 或一条 CPU 指令，而不是调用原来的 Java 方法体。

一个方法能成为 intrinsic，要同时满足三层条件：

1. **Java 库侧声明**：方法用 `@IntrinsicCandidate` 标注，表示“允许 HotSpot 替换我”，但不保证一定替换。
2. **VM 侧登记**：HotSpot 在 `vmIntrinsics.hpp` 里用 `VM_INTRINSICS_DO` 登记唯一的 `vmIntrinsics::ID`、所属类、方法名与签名。
3. **编译器支持**：C1 / C2 在编译该调用点时识别这个 ID，并有当前平台可用的实现（内联 IR、Stub 或 runtime 调用）；平台不支持或开关关闭时，退回普通 Java 调用。

> [!NOTE]
> 本篇以 **JDK 25 LTS**（`jdk-25.0.5-ga`）源码为基线。旧资料里的 `jdk.internal.vm.annotation.HotSpotIntrinsicCandidate` 在 JDK 25 已更名为 `jdk.internal.vm.annotation.IntrinsicCandidate`；注解本身只承担“声明 + 校验”作用，真正决定是否替换的是 VM 的 `vmIntrinsics` 表和编译器。

<div style="text-align: center;">

![HotSpot Intrinsics 三层：库注解、VM 登记与 C1/C2 分派](./img/intrinsics-pipeline-sketch.svg)

</div>

<p style="text-align: center;">图 1. HotSpot Intrinsics 的三层：左侧是 Java 库的 `@IntrinsicCandidate` 与类加载时的 `CheckIntrinsics` 校验；中间是 `vmIntrinsics.hpp` 的 ID 表与平台/开关门控；右侧是 C1/C2 编译时把调用点改写为内联 IR、StubRoutine 或回退 Java 方法。</p>

## Declaration and Registration

### The Annotation

JDK 25 中注解定义在 `src/java.base/share/classes/jdk/internal/vm/annotation/IntrinsicCandidate.java`：

```java
@Target({ElementType.METHOD, ElementType.CONSTRUCTOR})
@Retention(RetentionPolicy.RUNTIME)
public @interface IntrinsicCandidate {
}
```

它的 Javadoc 有三个关键约束：

- 标注只表示“可能被替换”，**不是保证**；实际是否替换取决于 JVM 版本、平台与 VM 开关；
- 库作者修改被标注方法时，必须同步修改 HotSpot 中对应的 intrinsic，否则语义会分叉；
- intrinsic 如果省掉了字节码原本会做的检查（null、数组越界、store check、类型转换等），必须在进入 intrinsic 前补齐；非静态方法的 `this` 不需要 null check，但从字段读出的值仍需各自检查。

### The `vmIntrinsics` Table

HotSpot 把所有运行期和 CI（Compiler Interface）认识的 intrinsic 收在 `src/hotspot/share/classfile/vmIntrinsics.hpp`，使用宏表统一声明：

```cpp
// classfile/vmIntrinsics.hpp（JDK 25 节选）
#define VM_INTRINSICS_DO(do_intrinsic, do_class, do_name, do_signature, do_alias) \
  do_intrinsic(_hashCode,                 java_lang_Object,       hashCode_name, void_int_signature,             F_RN)  \
  ...
  do_class(java_lang_Math,                "java/lang/Math")                                                             \
  ...
  do_intrinsic(_dsqrt,                    java_lang_Math,         sqrt_name,  double_double_signature,           F_S)   \
  do_intrinsic(_dsqrt_strict,             java_lang_StrictMath,   sqrt_name,  double_double_signature,           F_S)   \
  ...
  do_intrinsic(_arraycopy,                java_lang_System,       arraycopy_name, arraycopy_signature,           F_SN)  \
```

每个条目对应一个 `vmIntrinsics::ID`；`do_class` / `do_name` / `do_signature` 同时生成 `vmSymbols`，这样 VM 不用拼字符串就能把 class 里的 `Method` 映射到 ID。表分两类：

- **Library intrinsics**：方法体被手写汇编、手写 compiler IR 或两者混合替换；替换实现的语义可以与 Java 实现不同，但必须保持可观察行为一致。
- **Bytecode intrinsics**：不生成特殊机器码，只是让编译器对某些方法做特殊处理；典型例子是 `StringBuilder` / `StringBuffer` 的字符串拼接——编译器会延迟内联，等整段拼接形态可见后再一起优化。

### `CheckIntrinsics` at Class Load

`CheckIntrinsics` 是 `runtime/globals.hpp` 中的 diagnostic 选项，默认 `true`。类加载时，`ClassFileParser` 为每个方法初始化 `intrinsic_id` 并核对注解：

```cpp
// classfile/classFileParser.cpp（JDK 25 节选）
method->init_intrinsic_id(klass_id);

if (CheckIntrinsics) {
  // 情况一：VM 为方法登记了 intrinsic，但方法没有 @IntrinsicCandidate
  if (method->intrinsic_id() != vmIntrinsics::_none &&
      !method->intrinsic_candidate()) {
    tty->print("Compiler intrinsic is defined for method [%s], "
               "but the method is not annotated with @IntrinsicCandidate.%s",
               method->name_and_sig_as_C_string(),
               NOT_DEBUG(" Method will not be inlined.") DEBUG_ONLY(" Exiting."));
    ...
  }
  // 情况二：方法标了 @IntrinsicCandidate，但 VM 表里没有对应 intrinsic
  if (method->intrinsic_candidate() &&
      method->intrinsic_id() == vmIntrinsics::_none) {
    tty->print("Method [%s] is annotated with @IntrinsicCandidate, "
               "but no compiler intrinsic is defined for the method.%s", ...);
    ...
  }
}
```

三种构建的行为不同：

- **debug / fastdebug**：任一 mismatches 直接 `vm_exit(1)`，还会检查“VM 登记了 intrinsic 但类里没有这个方法”的 orphan；
- **product**：未标注的 library intrinsic 不会内联，按普通 Java 方法执行；打了注解但表里没有的情况也只会打印提示；
- **orphan 检查**：只在 `#ifdef ASSERT` 的 debug 构建中执行，因为它是全表遍历，成本较高。

## How Compilers Dispatch

### C1: Not a Bystander

“C1 不做 intrinsic、只有 C2 才做”是常见误解。C1 的 `c1_Compiler.cpp` 就显式维护一份支持表，`Compiler::is_intrinsic_supported(const methodHandle&)` 先排除 synchronized 方法，再按平台能力过滤：

```cpp
// c1/c1_Compiler.cpp（JDK 25 节选）
bool Compiler::is_intrinsic_supported(const methodHandle& method) {
  vmIntrinsics::ID id = method->intrinsic_id();
  assert(id != vmIntrinsics::_none, "must be a VM intrinsic");

  if (method->is_synchronized()) {
    // C1 does not support intrinsification of synchronized methods.
    return false;
  }
  return Compiler::is_intrinsic_supported(id);
}
```

进入 LIR 生成阶段后，`c1_LIRGenerator` 按 intrinsic ID 分流：

```cpp
// c1/c1_LIRGenerator.cpp（JDK 25 节选）
case vmIntrinsics::_dsqrt:          // fall through
...
case vmIntrinsics::_dpow :          do_MathIntrinsic(x); break;
case vmIntrinsics::_arraycopy:      do_ArrayCopy(x);     break;
case vmIntrinsics::_fmaD:           do_FmaIntrinsic(x); break;
case vmIntrinsics::_compareAndSetReference:
  do_CompareAndSwap(x, objectType);
  break;
case vmIntrinsics::_loadFence :
  __ membar_acquire();
  break;
case vmIntrinsics::_Reference_get0:
  do_Reference_get0(x);
  break;
case vmIntrinsics::_updateCRC32:
case vmIntrinsics::_updateBytesCRC32:
case vmIntrinsics::_updateByteBufferCRC32:
  do_update_CRC32(x);
  break;
```

C1 的 intrinsic 集合比 C2 窄（以 Math、System.arraycopy、CAS/ fence、CRC32、`Reference.get0` 等为主），但并非空白。C1 在 `c1_GraphBuilder` 中还有一条特殊路径：当**被编译的根方法本身**就是 Math intrinsic 时，不走普通字节码解析，而是直接生成对应的 intrinsic 节点，避免解析原方法体。

### C2: `LibraryCallKit` and `Matcher` Capability

C2 的调用点内联由 `LibraryCallKit` 处理。`Parse` 遇到被调方法后会查 `vmIntrinsics::ID`，命中则进入 `inline_*` 系列；例如 Math 小组由 `inline_math_native` 按 ID 分派：

```cpp
// opto/library_call.cpp（JDK 25 节选）
bool LibraryCallKit::inline_math_native(vmIntrinsics::ID id) {
  switch (id) {
  case vmIntrinsics::_dsin:
    return StubRoutines::dsin() != nullptr ?
      runtime_math(OptoRuntime::Math_D_D_Type(), StubRoutines::dsin(), "dsin") :
      runtime_math(OptoRuntime::Math_D_D_Type(), CAST_FROM_FN_PTR(address, SharedRuntime::dsin), "SIN");
  ...
  case vmIntrinsics::_dsqrt:
  case vmIntrinsics::_dsqrt_strict:
          return Matcher::match_rule_supported(Op_SqrtD) ? inline_double_math(id) : false;
  case vmIntrinsics::_dabs:
          return Matcher::has_match_rule(Op_AbsD) ? inline_double_math(id) : false;
  ...
  // These intrinsics are not yet correctly implemented
  case vmIntrinsics::_datan2:
    return false;
  default:
    fatal_unexpected_iid(id);
    return false;
  }
}
```

这里能看出 intrinsic 的三种不同落点：

1. **内联 IR 节点**：`dsqrt` 走 `inline_double_math`，生成 `SqrtDNode` 之类的 Ideal 节点；但前提是当前后端有匹配规则（`Matcher::match_rule_supported(Op_SqrtD)`）。没有规则就返回 `false`，调用点退回普通 Java 调用——这发生在编译期，与运行期是否正确无关。
2. **StubRoutine / runtime 调用**：`dsin` 优先查找 `StubRoutines::dsin()`；有手写汇编就用它，否则退回 `SharedRuntime::dsin` 的 C++ 实现。
3. **暂不支持**：`datan2` 明确返回 `false`，即使 `Math.atan2` 在 Java 层存在，C2 也不内联它。

`inline_arraycopy`、`inline_string_compareTo`、`inline_string_indexOf` 等则更复杂：C2 先构造专门的 StrIntrinsicNode / ArrayCopy 节点，再按类型（LL / UU / LU / UL）、长度、是否常量等分支选择展开为循环或 Stub 调用。

## Runtime Gates and Availability

### `is_intrinsic_available`

一个 intrinsic 即使写进了表，也必须在当前 JVM 上真正可用，才能被编译器采用：

```cpp
// classfile/vmIntrinsics.cpp（JDK 25 节选）
bool vmIntrinsics::is_intrinsic_available(vmIntrinsics::ID id) {
  return VM_Version::is_intrinsic_supported(id) && !is_disabled_by_flags(id);
}
```

它把可用性拆成两个独立维度：

- **平台能力**：`VM_Version::is_intrinsic_supported(id)` 由具体 CPU 版本决定，例如是否有 `Op_SqrtD` 的后端规则、是否支持 CAS/getAndAdd 指令、是否支持 AES/VAES、float16 等；
- **开关**：`is_disabled_by_flags(id)` 读取 `ControlIntrinsic` 与 `DisableIntrinsic` 的解析结果。`DisableIntrinsic` 优先级高于 `ControlIntrinsic`，后者用 `+` / `-` 前缀逐个启用或禁用；部分 intrinsic 还受专用产品开关约束，例如加密类受 `UseAESIntrinsics` / `UseAESCTRIntrinsics` / `UseGHASHIntrinsics`，Unsafe 内存操作受 `InlineUnsafeOps`、`UseUnalignedAccesses` 等控制。

```cpp
// classfile/vmIntrinsics.cpp（JDK 25 节选）
case vmIntrinsics::_getShortUnaligned:
...
  if (!InlineUnsafeOps || !UseUnalignedAccesses) return true;
  break;
case vmIntrinsics::_hashCode:
  if (!InlineObjectHash) return true;
  break;
case vmIntrinsics::_aescrypt_encryptBlock:
  if (!UseAESIntrinsics) return true;
  break;
```

注意这里的返回语义：`is_disabled_by_flags()` 返回 `true` 表示“被禁用”；所以 `is_intrinsic_available()` 取反。

### What Gets Intrinsified

常见类别（均以 `vmIntrinsics.hpp` 表为准，具体平台可能少一部分）：

| 类别 | 典型方法 | C2 落点 |
| :-- | :-- | :-- |
| `java.lang.Math` / `StrictMath` | `sqrt`、`sin`、`cos`、`abs`、`min`、`max`、`fma`、`addExact` | 内联 Ideal 节点，或调用 `StubRoutines` / `SharedRuntime` |
| `System` / 数组 | `System.arraycopy`、`Objects.checkIndex` | `inline_arraycopy` / 边界检查节点 |
| `String` 与字符数组 | `StringLatin1` / `StringUTF16` 的 `compareTo`、`indexOf`、`equals` | `StrIntrinsicNode` 或向量化 Stub |
| 并发原语 | `Unsafe` / `VarHandle` 的 CAS、`getAndAdd`、`getAndSet`、fence；`Thread.onSpinWait` | 原子指令 / 内存屏障节点 |
| 加密与校验 | CRC32、AES、GHASH、MD5、SHA 系列 | 硬件指令 Stub（AES-NI / PCLMULQDQ / SHA-NI 等） |
| 引用与对象 | `Reference.get0`、`Object.hashCode`、`Object.getClass` | 特殊节点（`get0` 需配合 G1 pre-barrier） |
| 线程与虚拟线程 | `Thread.currentThread`、`currentCarrierThread` 等 | 读线程本地 / carrier 线程字段 |

> [!WARNING]
> 不要拿一份“常见 intrinsic 清单”当契约。JDK 25 已经新增了后量子相关 intrinsic（如 Kyber NTT 的 `kyberNtt` / `kyberInverseNtt`）以及 float16 转换；不同 CPU、不同构建选项与不同 JDK 版本都可能让某一项不可用。写性能代码时应以实测为准，不要依赖某个方法一定被 intrinsic。

## Diagnosing and Tuning

| 手段 | 作用 |
| :-- | :-- |
| `-XX:+UnlockDiagnosticVMOptions -XX:+PrintIntrinsics` | 让 C2 在编译时打印被识别并内联的 intrinsic（`PrintIntrinsics` 是 `c2_globals.hpp` 中的 diagnostic bool，默认 false；实际输出还受 `Verbose` 等影响） |
| `-XX:DisableIntrinsic=<name>` | 按 intrinsic 名禁用一项，用于 A/B 对比 intrinsic 的收益 |
| `-XX:ControlIntrinsic=<name>` | 用 `+name` / `-name` 形式控制单个 intrinsic（`DisableIntrinsic` 优先级更高） |
| `-XX:-CheckIntrinsics` | 关闭类加载时的注解与表一致性检查（仅 diagnostic 可用，排障时才考虑） |
| `-XX:+UseSuperWord` | 控制 C2 的自动向量化；它和 `VectorAPI` 显式向量不同，但会影响字符串 / 数组循环展开后的机器码收益 |
| `-XX:CompileCommand=print,<class>::<method>` | 打印某个方法的 C2 装配或理想图，确认调用点是否被替换 |

几个容易踩的空：

- **注解 != 一定替换**：`@IntrinsicCandidate` 只是候选声明；`CheckIntrinsics` 校验的是声明与表一致，不是“运行时一定用 intrinsic”。
- **关闭 intrinsic 不会改变语义**：`DisableIntrinsic` 或平台不支持时，编译器退回普通 Java 调用，结果仍应正确，只是性能不同；如果出现语义差异，那是 intrinsic 实现或检查遗漏的 bug，而不是可接受的降级。
- **不要相信不存在的开关**：JDK 25 没有 `UseStringIntrinsics` / `UseMathIntrinsics`；禁用某个具体 intrinsic 用 `DisableIntrinsic`，加密类则有 `UseAESIntrinsics` 等专用 diagnostic 开关。
- **C1 与 C2 的支持集不同**：一个方法在 C2 里被 intrinsic，不代表在 C1 或解释器里也会；`-XX:TieredStopAtLevel=1` 或只跑 C1 时，性能路径会变化。

## Intrinsics vs JNI / Vector API

- **与 JNI 的区别**：JNI 对 JIT 是黑盒调用，需要跨 native 边界、遵守调用约定；intrinsic 是编译器“知道语义”的替换，可以直接内联到 IR 并围绕它做 GVN、循环展开与寄存器分配。
- **与 `Vector API` 的关系**：`Vector API` 是 Java 层的显式 SIMD 抽象（目标是 C2 的向量内建与 `VectorSupport` 链路，见 [Vector API](/docs/CS/Java/JDK/Basic/VectorAPI.md)）；HotSpot 的 String / 数组 intrinsic 则可能在 C2 内部自行使用 SuperWord 或手写 SSE/AVX Stub，两者不是同一层机制，但最终都可能落到同一组向量指令。

## Links

- [JIT](/docs/CS/Java/JDK/JVM/JIT.md)
- [C1](/docs/CS/Java/JDK/JVM/c1.md)
- [C2](/docs/CS/Java/JDK/JVM/c2.md)
- [Vector API](/docs/CS/Java/JDK/Basic/VectorAPI.md)
- [unsafe](/docs/CS/Java/JDK/Basic/unsafe.md)
- [JNI](/docs/CS/Java/JDK/Basic/JNI.md)

## References

1. [OpenJDK jdk25u: `vmIntrinsics.hpp`](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/classfile/vmIntrinsics.hpp)
2. [OpenJDK jdk25u: `vmIntrinsics.cpp`](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/classfile/vmIntrinsics.cpp)
3. [OpenJDK jdk25u: `library_call.cpp`](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/opto/library_call.cpp)
4. [OpenJDK jdk25u: `c1_LIRGenerator.cpp`](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/c1/c1_LIRGenerator.cpp)
5. [OpenJDK jdk25u: `IntrinsicCandidate.java`](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/jdk/internal/vm/annotation/IntrinsicCandidate.java)
