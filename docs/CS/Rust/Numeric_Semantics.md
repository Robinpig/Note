## Introduction

整数的语义在多数语言里被写成"溢出了会怎样"这一句话，Rust 的回答是三段式：**编译期能算出来的溢出直接拒绝编译，算不出来的在 debug 下 panic、在 release 下按补码回绕，而除零与最小负数除法在任何 profile 下都 panic**。这套组合不是随意的取舍，每一段都对应一类真实事故。

浮点则相反：Rust 老老实实照 IEEE 754 办，于是 `f64` 不实现 `Eq`、没有全序、`0.1 + 0.2 != 0.3`、`NaN` 与任何值（包括自己）都不相等。这两个特性直接决定了浮点不能当 `HashMap` 的键、排序必须给显式的比较函数。

本篇把"运算在什么条件下报错、`as` 静默丢掉了什么、浮点为什么缺两个 trait"逐条落到实测上。相关的 trait 契约（`Eq`/`Hash`/`Ord` 的一致性）在 [Trait_Contracts](/docs/CS/Rust/Trait_Contracts.md)，类型转换的全景在 [Type_Conversion](/docs/CS/Rust/Type_Conversion.md)。

> [!NOTE]
> 本篇所有输出均实测于 `rustc 1.98.1`，宿主 `aarch64-apple-darwin`；"debug" 指默认 `cargo build`（`overflow-checks` 开），"release" 指 `-O`（`overflow-checks` 关）。

<div style="text-align: center;">

![图 1. 整数与浮点的边界行为](./img/numeric-edge-matrix.svg)

</div>

<p style="text-align: center;">图 1. 整数与浮点的边界行为：读法——上面一行是「默认行为随 profile 变、显式 API 不变」，中间两块是其余 panic 点与浮点反直觉事实，底部是四条落地纪律。</p>

## Two Regimes: Panic or Wrap

同一行 `x + 1`，在三个构建配置下的行为完全不同：

```rust
use std::hint::black_box;
fn main() {
    let x: u8 = black_box(255);      // 用 black_box 挡住编译期常量折叠
    let y = x + black_box(1);
    println!("{}", y);
}
```

| 构建 | 实测结果 |
| :--- | :--- |
| debug | `panicked at n1b.rs:4:13: attempt to add with overflow` |
| release（`-O`） | 输出 `0`（按补码回绕） |
| release + `-C overflow-checks=yes` | 同样 panic |

`overflow-checks` 是独立开关，与 `debug-assertions` 不是一回事（两者的组合规则见 [Cargo](/docs/CS/Rust/Cargo.md) 的 profile 一节）。可在 `[profile.release]` 里单独打开它，用少量分支换掉一整类静默错误——对账务、协议解析这类"错一次就完蛋"的代码，这笔交易通常划算。

`black_box` 那行不是装饰。同一段代码去掉它，实测直接编译失败：

```text
error: this arithmetic operation will overflow
 --> n1.rs:4:13
```

这是 `arithmetic_overflow` 这个 deny-by-default lint：**操作数在编译期已知**时，溢出不需要等到运行期。也就是说 `let x: u8 = 255; let y = x + 1;` 在 release 下也编不过，与 profile 无关。想验证运行期行为必须让值"来源不明"（`black_box`、`std::env::args`、读文件）。

## Operation by Operation

逐个运算的实测归纳：

| 运算 | debug | release | 说明 |
| :--- | :--- | :--- | :--- |
| `a + b` 溢出 | panic `attempt to add with overflow` | 回绕（`255u8 + 1` → `0`） | `overflow-checks=yes` 可恢复 panic |
| `a - b` / `a * b` 溢出 | panic | 回绕 | 同源 |
| `a / 0` | panic `attempt to divide by zero` | **同样 panic** | 硬件层面的除零陷阱，没有可回绕的结果 |
| `i32::MIN / -1` | panic `attempt to divide with overflow` | **同样 panic** | 数学结果 `2^31` 不可表示，LLVM 的 `sdiv` 在此是 UB，rustc 必须保留检查 |
| `a << n`（`n ≥ 位宽`） | panic `attempt to shift left with overflow` | 掩码：`1u8 << 8` → `1` | release 实际移 `8 & 7 = 0` 位 |
| `i32::MIN.abs()` | panic `attempt to negate with overflow` | 返回 `-2147483648` | `abs` 内部就是 `-self`，回绕后仍是自己 |
| `a.pow(n)` 溢出 | panic | 回绕 | `2u8.wrapping_pow(10)` → `0`，`checked_pow(10)` → `None` |

两张表放在一起能看出规律：**回绕只发生在"结果能表示成同宽位模式"的运算上**（加减乘、移位、取负、乘方）；除零与 `MIN / -1` 没有对应的位模式，所以无论什么 profile 都 panic。这条规律比背清单可靠——判断某个运算在 release 下会不会静默出错，只需问"它的结果能不能塞回同一位宽"。

`abs` 那条尤其阴：`i32::MIN.abs()` 在 release 下返回值是负数，而签名写的是"返回绝对值"。任何"先 `abs` 再比较"的代码（求距离、算差值）都可能在极值上翻车，正确写法是 `unsigned_abs()`（返回 `u32`）或 `checked_abs()`。

## The Four Method Families

标准库为每个可能溢出的运算提供了四个显式变体，覆盖四种不同的"想知道什么"：

| 家族 | 溢出时的行为 | 实测样例（`255u8` 与 `1u8`） |
| :--- | :--- | :--- |
| `wrapping_*` | 按补码回绕，永远返回值 | `255u8.wrapping_add(1)` → `0` |
| `checked_*` | 返回 `Option`，溢出为 `None` | `255u8.checked_add(1)` → `None` |
| `saturating_*` | 钳到类型边界 | `255u8.saturating_add(1)` → `255` |
| `overflowing_*` | 返回 `(值, 是否溢出)` | `255u8.overflowing_add(1)` → `(0, true)` |

补充实测（同一批）：`0u8.wrapping_sub(1)` → `255`，`0u8.checked_sub(1)` → `None`，`1u8.saturating_sub(0)` → `1`；`200u8.wrapping_mul(2)` → `144`，`checked_mul(2)` → `None`；`1i8.wrapping_neg()` → `-1`，`1i8.checked_neg()` → `Some(-1)`；`1u8.checked_div(0)` → `None`，`1u8.checked_rem(0)` → `None`。

选型不是风格问题，而是"业务上溢出意味着什么"：

- 外部输入解析、长度计算、金额换算 → `checked_*`，溢出就是错误，交给调用方处理。
- 计数器、统计量、缓冲区游标 → `saturating_*` 或直接换更宽的整型（`u64` 之上还有 `u128`）。
- 哈希、校验和、随机数、CRC → `wrapping_*`，回绕是定义的一部分。
- 需要同时拿到结果与溢出标志（比如模拟 CPU 标志位）→ `overflowing_*`。

## What the Checks Cost

前面讲的都是"溢出时发生什么"，还有一个常被问到的问题是"这些检查值多少钱"。这个问题的答案必须带着方法论一起读，否则很容易测到假数字（下面第三节就是反例）。环境同前：rustc 1.98.1，aarch64-apple-darwin，release（`opt-level = 3`）与 debug（`opt-level = 0`）各一组，每轮 5000 万次。

**第一组：溢出检查家族**（加数取自 `black_box`，避免被折叠）

| 写法 | release | debug |
| :--- | ---: | ---: |
| `wrapping_add` | 测不出（整段被优化掉，见下） | 5.46 ns |
| `checked_add(..).unwrap()` | 0.32 ns | 6.99 ns |
| `saturating_add` | 0.68 ns | 5.66 ns |

**第二组：除法与移位**

| 写法 | release | debug |
| :--- | ---: | ---: |
| `x / runtime_divisor`（除数运行时才知道） | 0.91 ns | 6.36 ns |
| `x % runtime_divisor` | 0.66 ns | 5.95 ns |
| `x >> runtime_shift` | 0.12 ns | 6.08 ns |
| `x / 3`（常量除数） | 0.15 ns | 5.67 ns |

**第三组：浮点**

| 写法 | release | debug |
| :--- | ---: | ---: |
| `x.sqrt()` | 1.15 ns | 6.29 ns |
| `x * x` | 1.13 ns | 5.02 ns |
| `f64 as u32`（饱和语义） | 0.48 ns | 5.51 ns |
| `f64::to_int_unchecked::<u32>()` | 0.27 ns | 6.45 ns |

**读这张表要带三个警告，它们比数字本身重要**：

1. **`wrapping_add` 那一格"测不出"是提示，不是结论**。同一段代码第一次运行时报出 `0.000 ns/op`——5000 万次加法耗时不足 1 毫秒，唯一的解释是 LLVM 把整个循环改写成了闭式（等差数列求和）。凡是小到不合常理的数字，先怀疑"测的东西已被优化掉"，而不是庆祝"零开销"。
2. **debug 一列全部在 5–7 ns，说明它测不到运算本身**。`opt-level = 0` 下每轮循环的计数器装填、栈槽读写、边界检查加起来就是 5 ns 量级，无论里面是加法还是除法。debug 数字只能用来看"溢出检查让程序变慢多少"（约 10–20 倍），不能用来比较两个运算的硬件代价。
3. **常量除数被改写成了乘法-移位**。`x / 3` 只要 0.15 ns，与 `>> 1` 几乎同价；换成运行时除数就跳到 0.91 ns（约 6 倍）。所以"除法慢"这句话只在除数不可知时成立——编译器把已知除数的整数除法优化成"乘倒数 + 移位 + 修正"，这是 libdivide 那一类技巧的编译器内建版本。

扣掉方法论问题后，能站得住的结论有三条：

- **`checked_*` 在 release 下几乎不贵**（0.32 ns，约一个周期），它就是 `add` + 溢出标志位那条指令；`saturating_*` 贵一倍（0.68 ns），因为还需要两条条件移动来做钳制。所以"用 `checked_*` 会拖慢热路径"在绝大多数场景是错觉——真正贵的是把它 `unwrap()` 之后的 panic 路径与错误处理结构。
- **除法的代价取决于除数是否可知**，不可知时约 3 个周期，是加法的数倍；把循环里的除以常数提出来、或换成移位，是少数几种真正值得手改的算术优化。
- **浮点转整数的"饱和语义"几乎免费**：`as` 0.48 ns vs `to_int_unchecked` 0.27 ns，差值不到 0.2 ns。为了这点差价去写 `unsafe`，换来的是"输入 NaN 就是 UB"——不值得（语义见下一节）。

复现的要点只有一条：**被测运算的操作数必须来自 `black_box` 或运行时输入**，否则你测的是编译器优化器的改写能力。

```rust
let d = std::hint::black_box(3i64);      // 禁止常量除法被改写
let mut acc = 0i64;
for i in 0..50_000_000i64 { acc = acc.wrapping_add(i / d); }
println!("{:.3} ns/op", elapsed.as_nanos() as f64 / 50_000_000.0);
```

## Casting With as

`as` 是 Rust 里唯一会**静默丢信息**的转换，实测结果按规则归类：

| 表达式 | 实测结果 | 规则 |
| :--- | :--- | :--- |
| `300u16 as u8` | `44` | 截断到低位（`300 = 0x012C`） |
| `257i32 as i8` | `1` | 同上，按补码截断 |
| `u32::MAX as i32` | `-1` | 位模式不变，按目标类型重新解释符号 |
| `-1.0f64 as u32` | `0` | 负数饱和到目标类型最小值（无符号即 `0`） |
| `f64::NAN as i32` | `0` | `NaN` 饱和到 `0` |
| `1e20f64 as i32` | `2147483647` | 超上界饱和到 `MAX` |
| `1e20f64 as u8` | `255` | 同上 |
| `3.99f64 as i32` | `3` | **向零取整**，不是四舍五入 |
| `-3.99f64 as i32` | `-3` | 向零取整，不是 floor |
| `i32::MAX as f32` | `2147483600` | 精度丢失（`f32` 尾数 24 位） |
| `u32::MAX as f32` | `4294967300` | 同上 |
| `u64::MAX as f32` | `18446744000000000000` | 同上 |
| `16777217u32 as f32` | `16777216` | `2^24 + 1` 不可表示，舍入到最近可表示值 |

三条规则足以覆盖整张表：

1. **整数 → 整数**：位模式截断或扩展，`as` 不做值域检查。`u64 as u32` 静默丢高位，属于"故意的"才该用 `as`。
2. **浮点 → 整数**：先向零取整，再饱和到目标类型范围，`NaN` 得 `0`。这是 Rust 与 C 最大的区别之一——C 在此是 UB，Rust 定义了结果。
3. **整数 → 浮点**：舍入到目标精度最近的可表示值（`f32` 只有 24 位有效位，超过 `2^24` 的整数普遍不可精确表示）。

结论很硬：**只要"失败"是个需要处理的可能，就不要用 `as`**，走 `try_from`（[Type_Conversion](/docs/CS/Rust/Type_Conversion.md) 的转换阶梯）。`as` 的合法场景只有两种——位模式转换（`f32 as u32` 语义不清，应改 `to_bits`），以及你已经论证过值域安全并写了注释的截断。

## Integer Division and Remainder

整数除法向零取整，余数符号跟随**被除数**：

```text
-7/2 = -3, -7%2 = -1, 7%-2 = 1
```

这与 Python 的 floor 除法不同（Python 里 `-7 // 2 == -4`，`-7 % 2 == 1`）。后果是同一套"取模分片"逻辑在两种语言间**不能照抄**：Rust 里 `-7 % 3` 是 `-1`，落不进 `0..3` 这个区间，直接拿去索引数组会 panic。要非负余数用 `rem_euclid`（`(-7i32).rem_euclid(3) == 2`）。

另一条是"除法永不被优化掉"的代价。因为 `MIN / -1` 与除零必须 panic，编译器不能把除法换成乘法移位（除非能证明除数不是 `0` 或 `-1`）。热点路径上确知除数安全时，可以用 `NonZeroU32` 把"不为零"编码进类型，省掉那一次检查。

## Floating Point Has No Eq and No Total Order

`f64` 遵循 IEEE 754，于是有一条反直觉但必须记住的链：

```text
NaN == NaN: false
NaN != NaN: true
NaN < 1.0: false, NaN > 1.0: false
partial_cmp: None
total_cmp sign: Greater
-0.0 == 0.0: true, bits: 8000000000000000 vs 0
0.1+0.2 = 0.30000000000000004441
0.1+0.2 == 0.3: false
```

三个后果：

1. **`f64` 不实现 `Eq`，也不实现 `Hash`**，所以不能做 `HashMap` 的键。实测直接用会得到 `error[E0599]`，note 里明确列出 `f64: Eq` 与 `f64: Hash` 未满足。这不是标准库偷懒：`Eq` 要求自反（`a == a` 恒真），而 `NaN` 不满足。
2. **`f64` 没有全序**，`partial_cmp` 返回 `Option<Ordering>`。直接 `sort_by(|a, b| a.partial_cmp(b).unwrap())` 在遇到 `NaN` 时 panic（实测 `called `Option::unwrap()` on a `None` value`）。排序要用 `total_cmp`（`NaN` 有确定位置，实测 `NaN` 与 `1.0` 比得 `Greater`），或先用 `is_nan()` 过滤。
3. **`-0.0 == 0.0` 但位模式不同**（`0x8000...` vs `0x0`）。用位模式做键（`to_bits`）会把两者分开，用 `==` 又合在一起——这是浮点做缓存键时最隐蔽的坑。

`0.1 + 0.2` 那条不必多解释，但值得记住它的量级：误差在 `1e-17`，任何"用 `==` 比较浮点"的代码都错，正确做法是 `(a - b).abs() < eps`（并按业务选 `eps` 的相对或绝对形式），或者干脆用整数分（金额按 `i64` 存"分"）或定点数。

## Width, usize, and Portability

实测 `size_of::<usize>() == 8`、`size_of::<*const u8>() == 8`（`aarch64-apple-darwin`）。`usize` 的定义是"能索引任何内存的宽度"，实践中等于指针宽度，而不是 CPU 位宽——这两者在多数平台上一致，但语言层面只保证前者。

可移植性上最容易犯的三个错：

1. **把 `usize` 当通用整数**：`usize as u32` 在 64 位平台上静默截断，在 32 位平台上是恒等。要跨平台就显式用 `u32` / `u64`，`usize` 只用于索引与长度。
2. **序列化 `usize`**：同一份数据在 32 位与 64 位平台上的布局不同，跨平台协议必须用定宽类型（`to_le_bytes` 家族）。
3. **假定 `i32` 溢出的位模式**：回绕是 Rust 的保证（release 下），但不是你不写 `wrapping_*` 的理由——同一段代码在 debug 下会 panic，CI 与线上行为不一致是更贵的 bug。

## Engineering Rules

把上面的结论收成可执行的纪律：

| 场景 | 用什么 | 为什么 |
| :--- | :--- | :--- |
| 解析外部输入、长度换算 | `checked_*` + `?` | 溢出是错误，必须可见 |
| 计数器、指标累加 | `saturating_*` 或 `u64` / `u128` | 宁可钳位也不要悄悄回绕 |
| 哈希、CRC、伪随机 | `wrapping_*` | 回绕是算法定义的一部分 |
| 模拟硬件标志位 | `overflowing_*` | 需要"值 + 溢出位"两件事 |
| 确知除数非零的热点 | `NonZeroU32` + `get()` | 把检查挪到构造处，省掉每次除法的分支 |
| 金额、精确小数 | 整数最小单位（分/厘）或定点库 | 浮点在业务上不可用 |
| 浮点比较 | `total_cmp` / `abs() < eps` | `==` 对浮点无效 |
| 需要"溢出即 panic"的生产构建 | `[profile.release] overflow-checks = true` | 少量分支换掉静默错误 |

## Common Pitfalls

1. **以为 release 下所有溢出都静默回绕**：除零与 `MIN / -1` 在 release 下照样 panic，因为对它们而言回绕没有定义。
2. **写 `let x: u8 = 255; x + 1` 想验证回绕**：编译期就能算出溢出，`arithmetic_overflow` 直接拒编；要用 `black_box` 或运行期输入才观察得到。
3. **拿 `MIN.abs()` 当安全操作**：debug 下 panic，release 下返回负数；极值场景用 `unsigned_abs()` 或 `checked_abs()`。
4. **`as` 做 `u64 → u32` 的"检查"**：`as` 不检查，静默截断；要检查就用 `u32::try_from`。
5. **`as` 做浮点转整数当四舍五入**：它向零取整，`3.99 as i32 == 3`、`-3.99 as i32 == -3`；要四舍五入用 `round()`。
6. **把 `NaN` 塞进排序**：`partial_cmp().unwrap()` 必 panic；用 `total_cmp` 或先过滤 `NaN`。
7. **用 `f64` 做 `HashMap` 键**：`Eq`/`Hash` 都没实现，编不过；需要时用 `to_bits()` 包成新类型，并明确 `-0.0` 与 `NaN` 的归并策略。
8. **移位量来自外部输入**：`1u8 << n` 在 debug 下 panic、release 下掩码，两种行为都不对；先 `n %= 8` 或用 `checked_shl`。
9. **整数除法照搬 Python 语义**：负数下 `%` 得负值，索引数组会 panic；要非负余数用 `rem_euclid`。
10. **跨平台序列化用 `usize`**：32/64 位布局不同；协议里只用定宽类型。

## Links

- [集合类型](/docs/CS/Rust/Collections.md)
- [性能](/docs/CS/Rust/Performance.md)
- [错误处理](/docs/CS/Rust/Error_Handling.md)
- [原子操作](/docs/CS/Rust/Atomics.md)

## References

1. [The Rust Reference — Arithmetic operators](https://doc.rust-lang.org/reference/expressions/operator-expr.html#arithmetic-and-logical-binary-operators)
2. [The Rust Reference — Numeric types](https://doc.rust-lang.org/reference/types/numeric.html)
3. [The Rust Reference — Type cast expressions](https://doc.rust-lang.org/reference/expressions/operator-expr.html#type-cast-expressions)
4. [`f64::total_cmp`](https://doc.rust-lang.org/std/primitive.f64.html#method.total_cmp)
5. [`std::num::NonZero`](https://doc.rust-lang.org/std/num/struct.NonZero.html)
6. [The Rust Reference — Behavior considered undefined](https://doc.rust-lang.org/reference/behavior-considered-undefined.html)
