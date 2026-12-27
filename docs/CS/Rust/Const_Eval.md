## Introduction

Rust 有两个执行环境：一个在运行期，另一个在编译期。后者不是"常量折叠"这类优化技巧，而是一个真正的解释器——**const evaluator（const-eval）**。它在编译期执行 MIR：能调函数、能循环、能 `panic!`，唯一不能做的是观察外部世界。

这套机制带来的收益很具体：把一整类错误从运行期搬到编译期（数组长度、查表、断言、配置校验），把一批计算从启动路径搬到构建阶段。代价同样具体：能做什么由解释器逐条定义，不能做什么的边界往往表现为一串看起来莫名其妙的编译错误。

本篇按四层推进：先讲清 `const` 与 `static` 到底差在哪（答案不是"编译期 vs 运行期"），再看 const-eval 能执行什么，然后走一遍 `const fn` 的实测边界，最后落到编译期断言与 `static mut` 的退场。运行期的数值行为（溢出、回绕、除零）不在本篇，见 [Numeric_Semantics](/docs/CS/Rust/Numeric_Semantics.md)。

> [!NOTE]
> 本篇带"实测"字样的输出均来自 `rustc 1.98.1 (48a229cea 2026-09-01)`，宿主 `aarch64-apple-darwin`；涉及版本号的结论若无实测则标注"据 release notes"。

<div style="text-align: center;">

![图 1. const fn 的两种执行方式](./img/const-eval-two-modes.svg)

</div>

<p style="text-align: center;">图 1. const fn 的两种执行方式：读法——上半条线讲「同一份 MIR 被两处执行」，左下是四类必然编译失败，右下是 const / static / let 的分工，底部是「值不值得搬到编译期」的判据。</p>

## Constants, Statics, and the Address Question

常见说法是"`const` 在编译期、`static` 在运行期"，这句话既不准确也没有解释力。准确的说法是：

- **`const` 声明的是一个值**，不是一块存储。每个使用点等价于把那个表达式粘贴过来、再复制一份值。它没有身份，也就谈不上"地址"。
- **`static` 声明的是一个对象**，全程序一份，有固定地址，生命周期是整个进程。

区别不在"什么时候算"，而在**有没有身份**。这条区别一旦被违反，症状极其隐蔽，下面这个例子是最强的教学样本：

```rust
use std::sync::atomic::{AtomicU32, Ordering::Relaxed};

const C: AtomicU32 = AtomicU32::new(0);      // 值：每次使用复制一份
static S: AtomicU32 = AtomicU32::new(0);     // 对象：全程序共享一份

fn bump_const() { C.fetch_add(1, Relaxed); }

fn main() {
    bump_const(); bump_const();
    S.fetch_add(1, Relaxed); S.fetch_add(1, Relaxed);
    println!("const counter = {}  static counter = {}", C.load(Relaxed), S.load(Relaxed));
}
```

实测（`-O`）：

```text
warning: mutation of an interior mutable `const` item with call to `fetch_add`
  --> c5.rs:4:19
   |
 4 | fn bump_const() { C.fetch_add(1, Relaxed); }
   |                   -^^^^^^^^^^^^^^^^^^^^^^
const counter = 0  static counter = 2
```

`C` 被加了两次却仍是 0：每次使用 `C` 都是复制出一个**全新的** `AtomicU32`，自增作用在临时值上，随即丢弃。编译器发了 warning 但代码照样编过——这就是"const 是值"这条语义最贵的表现。

顺手排掉一个反向的误解。取 `const` 的地址时，实测两次 `&C` 给出同一地址（`-O` 与 `-C opt-level=0` 都是 `0x1026e3af4`）：

```text
const same_addr=true 0x1026e3af4 0x1026e3af4
static same_addr=true
```

这**不能**推出"`const` 有固定地址"。原因是常量提升（const promotion）：一个满足条件的不变表达式被提升进只读段，两次提升指向同一处。换个使用点、换个 crate，各提升一份也完全合法。所以 `&C` 的地址是实现细节，`&S` 的地址才是语言保证。

| 维度 | `const` | `static` | `static mut` |
| :--- | :--- | :--- | :--- |
| 本质 | 值，可内联，无独立存储 | 对象，固定地址，全程序一份 | 同 `static`，但可变 |
| 使用语义 | 每个使用点复制一份 | 借用同一个对象 | 同左，且访问需 `unsafe` |
| 初始化 | 常量表达式 | 常量表达式 | 常量表达式 |
| 析构 | 无对象，无析构 | **不析构**（进程结束直接丢） | 同左 |
| 内部可变类型 | 每个使用点都是新对象（实测计数器恒为 0） | 正常工作 | 需 `unsafe` 或换原子类型 |
| 线程要求 | 无 | 类型必须 `Sync` | 无检查，责任在人 |
| edition 2024 | — | — | 取 `&mut` 是硬错误 |

`static` 的初始值必须是常量表达式，这是它与"运行期初始化"的分界线。实测把 `String::from` 放进 `static`：

```text
error[E0015]: cannot call non-const associated function `<String as From<&str>>::from` in statics
 --> a2b.rs:1:20
  |
1 | static S: String = String::from("x");
  |                    ^^^^^^^^^^^^^^^^^
  |
  = note: calls in statics are limited to constant functions, tuple structs and tuple variants
  = note: consider wrapping this expression in `std::sync::LazyLock::new(|| ...)`
```

编译器连替代方案都给了：需要运行期初始化就换 `LazyLock` / `OnceLock`，见 [Interior_Mutability](/docs/CS/Rust/Interior_Mutability.md)。注意 `Vec::new()` 与 `String::new()` 本身是 `const fn`，所以 `static V: Vec<u8> = Vec::new();` 实测可以编过——"静态初始化必须 const"和"`Vec` 不能做静态"是两件不同的事。

## What the Const Evaluator Can Execute

const-eval 是跑在 MIR 上的解释器，不是文本替换器。这条定位解释了它的全部能力与限制：**它能执行任何"只依赖参数与常量"的 MIR**，但它不能观察地址身份、不能做 IO、不能持有需要析构的堆对象（分配器支持尚未稳定）。

实测能做（`rustc 1.98.1`）：

```rust
const fn fib(n: u32) -> u64 {
    let (mut a, mut b, mut i) = (0u64, 1u64, 0u32);
    while i < n { let t = a + b; a = b; b = t; i += 1; }
    a
}
const F: u64 = fib(90);   // 实测输出 2880067194370816120
```

一条 `const fn` 里同时出现了局部可变绑定、元组解构、`while` 循环、元组赋值——这些在早年都不允许，现在都是常规写法。

| 能力 | 状态 | 实测/说明 |
| :--- | :--- | :--- |
| 整数/浮点四则运算 | 可用 | `const fn scale(x: f64) -> f64 { x * 2.5 }` → `5` |
| `if` / `while` / `loop` / `match` | 可用 | 上面的 `fib(90)` |
| 调用其他 `const fn` | 可用 | 递归与互调都行 |
| 泛型参数及其 trait bound | 可用 | `const fn dup<T: Copy>(x: T) -> (T, T)` → `(7, 7)` |
| `panic!` / `assert!` | 可用，但变成编译错误 | 见下节 E0080 |
| 数组索引、切片、`&str` 字节视图 | 可用 | 编译期查表的常见形态 |
| 堆分配 + 析构 | **不可用** | E0493，见下节 |
| 非 `const` 方法（`f64::sqrt` 等） | 不可用 | E0015 |
| 在 const 上下文调用 trait 方法 | **不稳定** | 泛型 bound 可用，`T::default()` 这类调用要 `const_trait_impl` |

容易忽略的一层是"`const fn` 不等于编译期执行"。`const fn` 只是**允许**在 const 上下文被调用；调用点实参不是常量时，它在运行期执行，和普通函数没差别。反过来，写成 `const X: T = f();` 或 `const { f() }` 才是"一定在编译期算"。这条区别在性能讨论里经常被混淆。

## The Edges of const fn

把实测到的拒绝逐条摆出来，比记规则更管用：

| 写法 | 实测诊断 | 根因 |
| :--- | :--- | :--- |
| ``const fn len() { let v: Vec<u8> = Vec::new(); v.len() }`` | ``error[E0493]: destructor of `Vec<u8>` cannot be evaluated at compile-time``（附 issue #133214） | const 里不能运行析构函数 |
| ``struct Twice<const N: usize>([u8; N * 2]);`` | ``error: generic parameters may not be used in const operations``，help 指出 const 参数此处只能作为独立实参使用 | 泛型常量表达式需 `generic_const_exprs`，未稳定 |
| ``const fn f(x: f64) -> f64 { x.sqrt() }`` | ``error[E0015]: cannot call non-const method `f64::<impl f64>::sqrt` in constant functions`` | 该方法是运行期实现 |
| ``const X: u32 = 10 / 0;`` | ``error[E0080]: attempt to divide `10_u32` by zero``，另有 `note: erroneous constant encountered` 指向使用点 | 求值期就是错误 |
| ``const fn pick(n) { if n > 2 { panic!("unexpected n") } ... }`` | ``error[E0080]: evaluation panicked: unexpected n``，并附 note 指出失败发生在 `pick` 内部 | `panic!` 在 const 里是编译错误 |
| `const fn spin() { loop { i = i.wrapping_add(1); } }` | `error: constant evaluation is taking a long time`，note 说明这是防止编译器卡死的 lint | 求值步数有预算 |

两条值得单独讲。

**第一条是 const 泛型的算术缺口。** const 泛型自 1.51 起可用了（据 release notes），但"用 `N` 做算术"仍未稳定：`[u8; N]` 可以，`[u8; N * 2]` 不行。绕法只有一个方向——把表达式塞进 `const { }` 变成具体值（`Arr<{ 2 * 3 }>` 实测可编），但那不是泛型表达式，`N` 一变它就失效。真正需要 `N * 2` 的地方要么等 `generic_const_exprs`，要么把宽度做成关联常量（`trait Spec { const WIDTH: usize; }`）。这也解释了为什么大量定长缓冲库还在用 `typenum` 那套类型级数字。

**第二条是求值预算。** const-eval 有步数上限，触发时报的是 `constant evaluation is taking a long time`——它是 lint 而非硬限制，可以 `#[allow(long_running_const_eval)]` 放行，但放行之后编译时间就变成你的问题。编译期算一张大表是划算的，算一次上亿次迭代的循环就不是，判断标准与 [compile](/docs/CS/Rust/compile.md) 里讲的前端成本同源。

## Compile-Time Assertions

最有用的一招是 `const _: () = assert!(...);`。它在编译期求值一个断言，失败就是编译错误：

```rust
const _: () = assert!(std::mem::size_of::<u64>() == 4, "u64 应当是 4 字节");
```

实测诊断：

```text
error[E0080]: evaluation panicked: u64 应当是 4 字节
 --> a1.rs:1:15
  |
1 | const _: () = assert!(std::mem::size_of::<u64>() == 4, "u64 应当是 4 字节");
  |               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ evaluation of `_` failed here
```

三个高频用途：

1. **布局与尺寸断言**：`size_of`、`align_of`、`offset_of!` 一起用，把 [Memory_Layout](/docs/CS/Rust/Memory_Layout.md) 里那些"应当为 24 字节"的结论钉成 CI 会拦的事实。FFI 边界尤其需要——类型悄悄变胖是 ABI 事故的常见起点。
2. **泛型参数校验**：在 `impl<const N: usize>` 的相关 `const fn` 里写 `assert!(N > 0)`，让非法实例化在编译期炸掉，而不是运行期除以零。
3. **平台假设**：`assert!(size_of::<usize>() == 8)` 这类断言能挡住"在 32 位目标上按 64 位算偏移"的错误。

一个容易被忽略的作用域细节：自由 `const _` 只在本 crate 编译时求值。要让断言对下游每个实例化都成立，得把它放进会被泛型实例化的 `const fn`、关联常量或 `const` 泛型参数的位置——monomorphization 发生在下游，断言才会跟着重跑。

## Static, static mut, and Their Retirement

`static` 的三条规矩前面提过两条（常量初始化、`Sync`），第三条是**永不析构**：`static` 里的 `Drop` 不会执行。这不是缺陷而是设计——进程退出时操作系统回收内存，Rust 不保证在 `main` 之后跑用户代码。也因此 `static` 里放文件句柄、锁这类需要释放的资源是有意为之的泄漏，正确做法是 `OnceLock` 加显式生命周期管理。

`static mut` 正在被整体退场，edition 2024 把它从"警告"推到了"硬错误"。同一段代码在两代 edition 下的实测对照：

```rust
static mut COUNTER: u32 = 0;
fn main() { unsafe { let r = &mut COUNTER; *r += 1; println!("{}", *r); } }
```

edition 2024：

```text
error: creating a mutable reference to mutable static
 --> c6b.rs:2:30
  |
2 | fn main() { unsafe { let r = &mut COUNTER; *r += 1; println!("{}", *r); } }
  |                              ^^^^^^^^^^^^ mutable reference to mutable static
  |
  = note: mutable references to mutable statics are dangerous; it's undefined behavior if any other pointer to the static is used ...
  = note: for more information, see <https://doc.rust-lang.org/edition-guide/rust-2024/static-mut-references.html>
  = note: `#[deny(static_mut_refs)]` (part of `#[deny(rust_2024_compatibility)]`) on by default
help: use `&raw mut` instead to create a raw pointer
```

edition 2021 下同一份代码只有 `warning: creating a mutable reference to mutable static`，程序照跑并输出 `1`。这是"edition 改了行为、编译器版本没变"的教科书案例，判据与迁移路径见 [Edition_MSRV](/docs/CS/Rust/Edition_MSRV.md)，`&raw` 的别名语义见 [Unsafe](/docs/CS/Rust/Unsafe.md)。

替代路线按场景分三条：需要计数或标志位用 `AtomicU32`（[Atomics](/docs/CS/Rust/Atomics.md)）；需要惰性初始化的全局对象用 `OnceLock` / `LazyLock`（[Interior_Mutability](/docs/CS/Rust/Interior_Mutability.md)）；确实要与 C 共享裸内存则用 `&raw mut`，把 `unsafe` 的范围压到最小。

## Compile Time or Runtime

"这段计算放哪儿"是一张四选一的表，判据只有一条：**输入什么时候才知道**。

| 位置 | 适用 | 代价 | 形态 |
| :--- | :--- | :--- | :--- |
| `const` / `const fn` | 结果只依赖编译期已知输入，且要当类型参数或数组长度用 | 编译时间 | `const TABLE: [u32; 256] = build();` |
| `const { }` 块（1.79 稳定，据 release notes） | 在普通函数里强制某段表达式编译期求值 | 同上 | `let v: [u8; const { 2 + 3 }] = [0; 5];` |
| `LazyLock` / `OnceLock` | 首次访问才需要，可能读环境、读文件 | 一次原子检查 + 首次初始化 | `static CFG: LazyLock<Config> = LazyLock::new(load);` |
| `build.rs` | 需要外部信息（版本号、协议文件、目标平台探测）并生成代码 | 构建脚本本身要编译、要跑 | 生成 `OUT_DIR` 下的 `.rs` 再 `include!` |

实测确认 `const { }` 的两种用法都成立：

```rust
let v: [u8; const { 2 + 3 }] = [0; 5];   // 编译通过，长度 5
println!("{}", const { 6 * 7 });          // 输出 42
```

注意它的语义：`const { }` 里的东西必须能在编译期求值，但它**不会**把外层的泛型参数提升成常量表达式——`Arr<{ N * 2 }>` 里如果 `N` 是泛型参数，仍然报前面那条"generic parameters may not be used in const operations"。它解决的是"我想确保这段现在就算完"，不是"我想让编译器替我化简泛型算术"。

## Common Pitfalls

1. **把 `const` 当 `static` 用来存状态**：内部可变类型（`Atomic*`、`Mutex`）放进 `const` 后每个使用点都是新对象，实测计数器恒为 0；要共享状态必须 `static`。
2. **以为 `&CONST` 的地址稳定**：实测同点两次取址相同，但那是常量提升的结果；跨使用点、跨 crate 都可能各提升一份。要地址就用 `static`。
3. **在 `static` 里写运行期初始化**：`String::from`、读环境变量都会撞 E0015，改用 `LazyLock`。
4. **指望 `const fn` 一定编译期执行**：它只是"可以在 const 上下文调用"，普通调用点照旧运行期执行；要强制就写 `const { }` 或 `const X: T = ...`。
5. **在 const 里构造带析构的值**：`Vec`、`String`、`Box` 只要会走到析构就报 E0493；能用数组与切片就别用堆容器。
6. **用 `N * 2` 做数组长度**：泛型常量表达式未稳定，`[u8; N * 2]` 编不过；换关联常量或 `const { }` 具体值。
7. **编译期大表把编译时间拖爆**：const-eval 的时间算进编译，几十万元素的查表会让增量构建明显变慢；这类表更适合 `LazyLock` 或 `include_bytes!`。
8. **`const _: () = assert!(...)` 当成下游也生效**：自由 const 只在本 crate 求值；要传播到每个实例化，放进泛型 `const fn` 或关联常量里。
9. **`static mut` 只加 `unsafe` 不收手**：edition 2024 起 `&mut static mut` 是硬错误；换原子类型、`OnceLock` 或 `&raw mut`。
10. **拿 const 求值当"免费优化"**：const-eval 与运行期优化是两条管线，编译期算出的常量照样要过 LLVM；真正的收益是"错误前移"和"启动路径变短"，不是运行时更快。

## Links

- [编译流程](/docs/CS/Rust/compile.md)
- [内存布局](/docs/CS/Rust/Memory_Layout.md)
- [泛型](/docs/CS/Rust/Generics.md)
- [宏](/docs/CS/Rust/Macros.md)

## References

1. [The Rust Reference — Constant items](https://doc.rust-lang.org/reference/items/constant-items.html)
2. [The Rust Reference — Static items](https://doc.rust-lang.org/reference/items/static-items.html)
3. [The Rust Reference — Constant evaluation](https://doc.rust-lang.org/reference/const_eval.html)
4. [`std::sync::LazyLock`](https://doc.rust-lang.org/std/sync/struct.LazyLock.html)
5. [The Rust Edition Guide — Static mut references](https://doc.rust-lang.org/edition-guide/rust-2024/static-mut-references.html)
6. [rustc dev guide — Constant evaluation](https://rustc-dev-guide.rust-lang.org/const-eval.html)
