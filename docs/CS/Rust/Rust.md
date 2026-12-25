## Introduction

Rust 的全部设计可以压成一句话：**把内存安全从运行时挪到编译期，并且不为这个保证付出运行时代价**。这句话藏着三个难点，Rust 的答案正好是三套机制——所有权与生命周期回答"这块内存什么时候还有效"，trait 与泛型回答"抽象在编译后被折叠成什么机器码"，`unsafe` 回答"编译器证明不了的那部分由谁担保"。三者不是并列的特性清单，而是同一个目标的三面：缺任何一面，另外两面都不成立。

代价同样清楚：既然保证发生在编译期，程序员要向编译器交代的东西就变多了。本子树绝大多数笔记其实在替同一件事记账——**编译器到底要知道什么，才敢放行这段代码**。把这条线索拎起来，整棵子树就不是散落的知识点，而是一条从类型系统延伸到工具链的链条。

> [!IMPORTANT]
> 事实基线：**stable 1.99.1（2026-10-15）**；带"实测"字样的数字来自 `rustc 1.98.1` + `tokio 1.53.2`、宿主 `aarch64-apple-darwin`。edition 基线为 **2024**（1.85.0 起对新 crate 默认）。各分册开头自报口径，本页只做汇总；比 1.99.1 更新的版本见 [Version Changes](#version-changes)。

开始之前先校准几处直觉，每条都能在分册里找到出处：

- **生命周期标注不是编译器给你的提示**，而是你向类型系统提交的约束——`'a` 的意思是"至少活这么久"，不是"正好活这么久"
- **`unsafe` 不关闭借用检查**：它只解锁五类操作，剩下的检查照旧，变的只是"编译器替你兜底"这件事被撤掉了
- **`Pin` 不是"把值钉在堆上"**：`Unpin` 让绝大多数类型对 `Pin` 完全免疫，只有自引用状态机才真正需要它
- **`mem::drop` 是普通函数，不是关键字**：所以它照样受移动语义约束，`drop(x)` 之后 `x` 不可再用
- **迭代器链在消费前什么都不做**：`map`-`filter` 只是构造类型，`collect` 与 `for` 才是触发器
- **`Rc<T>` 不是"共享可变"**：要改内容必须配 `Cell` / `RefCell`，而 `RefCell` 把借用检查搬到运行期——撞车是 panic，不是编译错误
- **`?` 没有魔法**：展开就是一次 `match` 加一次 `From::from`
- **edition 不是编译器版本**，`rust-version` 也不是 edition；判断一段代码能不能编，三根轴要同时回答
- **Rust 没有隐式转换**：唯一的例外是 deref coercion，而它是为智能指针设计的，不是给普通类型的福利
- **`const` 是值，不是变量**：每个使用点复制一份，把 `AtomicU32` 放进 `const` 会让计数器永远是 0（实测），要共享状态必须 `static`
- **release 不是"关掉检查"而是"换成回绕"**：除零与 `i32::MIN / -1` 在任何 profile 下都 panic，因为回绕对它们没有定义

## Mental Model

把 Rust 拆成"语法 / 并发 / 内存 / 工程"几堆并列话题看着清爽，一遇到报错就不够用：**"明明只写了个循环"背后的那条 E0502，根因可能在闭包捕获方式、可能在 trait 的泛型参数位置，也可能只是 `&self` 用了不该用的时机**。三条主线不是三堆知识点，而是同一份编译期担保的三个面，缺一面另外两面都不成立。

<div style="text-align: center;">

![编译器的三道关](./img/rust-three-gates.svg)

</div>

<p style="text-align: center;">图 1. 编译器的三道关：三列平行，每列自上而下是"编译器要问的问题 → 机制 → 你欠下的东西 → 拒绝时的样子"；第三列的"拒绝"发生在运行期与 CI，不在编译期。</p>

读图时把三件事分开：**左列管生死**——归谁、能用到哪、什么时候析构，全部落进类型；**中列管成本**——抽象在机器码里剩不剩，是编译期就结算的账；**右列管责任**——编译器证不出来的部分由人担保，付款方式从"编译错误"变成"文档里的前置条件加能跑进 CI 的测试"。这也解释了为什么右列的失败最难查：前两列错了编译器会拦，第三列错了只有 miri、fuzzer 和线上流量会告状。

| 主线 | 编译器必须先被说服的问题 | 机制 | 你需要交出的东西 | 展开分册 |
| :--- | :--- | :--- | :--- | :--- |
| 内存所有权 | 这块内存什么时候失效、此刻有几个人在读写 | 唯一所有者、移动语义、借用区间、生命周期约束、dropck | 借用的存活区间、可移动的时机、析构顺序 | [Ownership](/docs/CS/Rust/Ownership.md)、[Lifetime](/docs/CS/Rust/Lifetime.md)、[Drop](/docs/CS/Rust/Drop.md)、[Smart_Pointers](/docs/CS/Rust/Smart_Pointers.md)、[Memory_Layout](/docs/CS/Rust/Memory_Layout.md) |
| 零成本抽象 | 这层抽象在机器码里还剩什么 | 单态化、虚表、迭代器类型、宏展开 | 每种具体类型一份代码，编译时长与体积一起买单 | [Trait_System](/docs/CS/Rust/Trait_System.md)、[Generics](/docs/CS/Rust/Generics.md)、[Iterator](/docs/CS/Rust/Iterator.md)、[Macros](/docs/CS/Rust/Macros.md)、[compile](/docs/CS/Rust/compile.md) |
| 安全边界 | 编译器证不出来的那部分由谁担保 | `unsafe` 的五项契约、C ABI 翻译、`no_std` 自备运行时 | 写进文档的前置条件，加能跑进 CI 的测试 | [Unsafe](/docs/CS/Rust/Unsafe.md)、[FFI](/docs/CS/Rust/FFI.md)、[No_Std](/docs/CS/Rust/No_Std.md) |

三条主线之外还有一条**贯穿线**：三根版本轴（编译器版本、edition、MSRV）决定"你现在写的这句话，当前工具链到底认不认"，它不属于任何一面，却给每一面划了时效边界，见 [Edition_MSRV](/docs/CS/Rust/Edition_MSRV.md)。

## Quick Start

一个 crate 的全部事实就是"一个 `Cargo.toml` + 一个 `src/`"，日常只有五条命令：

```shell
cargo new hello && cd hello   # 生成 Cargo.toml 与 src/main.rs（不在 git 仓库里时顺手 init）
cargo run                     # debug 构建并运行
cargo test                    # 单元测试、tests/ 下的集成测试、文档测试一起跑
cargo clippy --all-targets    # 静态检查，覆盖 rustc 默认不开的那批 lint
cargo fmt                     # 只重排格式，不改语义
```

工具链由 rustup 管：`rustup show` 看当前工具链与目录 override，`rustup component add clippy rustfmt` 补组件，而把版本钉进仓库要用 `rust-toolchain.toml`——写在 README 里的"请用 1.8x"没人会执行，见 [Tooling](/docs/CS/Rust/Tooling.md)；`Cargo.toml` 每一行的语义见 [Cargo](/docs/CS/Rust/Cargo.md)。

> [!TIP]
> 只有 `--release` 的数字才算性能数字：debug 构建带着溢出检查、`debug_assert!` 与不内联，用它测出来的差距往往和优化后的世界无关。

## Ownership Is a Type System Question

主线从内存开始。Rust 既没有分代回收也没有引用计数兜底，靠的是把"谁拥有这块内存"和"它能被用到什么时候"写进类型。 [Ownership](/docs/CS/Rust/Ownership.md) 讲这套规则的本体：值有唯一所有者，赋值默认移动，借用必须满足"一写或多读"。把它读懂之后，初学者最常撞到的报错会收敛成同一张脸——E0382 是"用了一个已经被移走的值"，E0499 / E0502 是"借的姿势不对"，两者都是这条规则在不同位置的表现。

紧接着要回答"这个借用活多久"。 [Lifetime](/docs/CS/Rust/Lifetime.md) 处理的正是这一层，而且必须纠一个流行误解：生命周期标注**不是**编译器给你的提示信息，恰恰相反，它是程序员向类型系统提交的声明——"这个引用的有效期至少覆盖到这里"，编译器拿它做约束求解。标注是输入，省略是编译器省你写字的善意，两者不是一回事。同页还讲清 `'static` 的两个含义、RPIT 在 edition 2024 的捕获反转，以及 E0597 / E0716 这些报错怎么读。

闭包是这条主线的第一个交叉点：`|x| x + a` 编译出来是"匿名结构体 + 捕获字段 + 一个方法"，所以 `move` 改的是**捕获方式**而不是"搬东西"，同一个闭包能不能被调两次由它实现 `Fn` 还是 `FnOnce` 决定，而捕获方式直接决定它能活多久，见 [Closures](/docs/CS/Rust/Closures.md)。

有"消失"就得有"结束时做什么"。 [Drop](/docs/CS/Rust/Drop.md) 覆盖析构顺序、`std::mem::drop` 是函数而不是关键字（所以移动语义照样适用）这个常年被误解的点，以及 dropck 为什么要求析构 `Vec<T>` 时还得关心 `T` 此刻是否仍然可见。

所有权模型不够用的场景是常态，于是有四种代价各异的转义手段，由 [Smart_Pointers](/docs/CS/Rust/Smart_Pointers.md) 逐个交代：`Box` 是上堆与递归类型的最小面，`Rc` 与 `Arc` 把所有权变成计数（后者是原子的），`RefCell` 把"一写或多读"的检查从编译期搬到运行期，`Weak` 则让所有权图允许有环——只有它允许成为有向有环图，前三者的组合必须构成树。`&T` 与"可变共享"之间的矛盾另有一篇 [Interior_Mutability](/docs/CS/Rust/Interior_Mutability.md)：以 `UnsafeCell` 为根，把 `Cell` / `RefCell` / `Mutex` / 原子四种形态放进同一张图，回答"这种场景该用哪一种"。

这些抽象最终要落地为字节， [Memory_Layout](/docs/CS/Rust/Memory_Layout.md) 给出确切答案：`Vec<T>` 是三个机器字，切片与 trait 对象是胖指针（数据和元数据并存），`Option<Box<T>>` 与裸指针等宽。它同时说明"零成本"从来不等于"零空间"。

## Abstraction That Disappears After Compilation

第二条主线是零成本抽象。这个词被滥用得很厉害，它的准确定义是：**没用到的不付代价，用到的手写也差不太多**。这句话是可以验证的，验证方法在 [Performance](/docs/CS/Rust/Performance.md) 里。

[Trait_System](/docs/CS/Rust/Trait_System.md) 是地基——`impl Trait` 与 `dyn Trait` 的分野不是风格问题是实现策略问题（单态化 vs 虚表），对象安全规定的是哪些 trait 能被擦成运行时多态，vtable 的形状与 trait upcasting 决定这份擦除要付几个机器字。 [Generics](/docs/CS/Rust/Generics.md) 接着讲单态化本身以及它的账单：每个具体类型一份专用代码，编译时长和二进制体积都要买单；`PhantomData` 与变体（variance）则是"泛型参数该怎么被编译器推理"的另一面。

这份账单也是 [compile](/docs/CS/Rust/compile.md) 里介绍的 HIR / MIR / LLVM IR 三段式流程为什么必要的原因——借用检查跑在 MIR 上而不是 AST 上，因为控制流图才回答得了"这条路径上还会用到吗"。同一页还解释了 `cargo check` 与 `cargo build` 的时间差来自哪一段。

日常写得最多、误解得也最多的是 [Iterator](/docs/CS/Rust/Iterator.md) ：`map`-`filter`-`fold` 这条链在消费之前**什么都不做**，惰性不是优化技巧而是类型设计的结果，`size_hint` 决定了 `collect` 能预分配多少。对 `Option` 和 `Result` 的另一半由 [Pattern_Matching](/docs/CS/Rust/Pattern_Matching.md) 补上：匹配不是 switch 的加强版，它是"穷尽性成为编译错误"这块语言保证的实现方式；match ergonomics 决定 `Some(x)` 里的 `x` 到底是值还是引用，也就把模式这块直接楔回了所有权那条主线。错误值怎么一路传上来，则是 [Error_Handling](/docs/CS/Rust/Error_Handling.md) 的领域——`?` 展开后就是一次 `match` 加一次 `From`，没有什么神秘成分；"什么时候才该 `panic!`"在同一页有单独一张判据表。

再往编译期推一层是 [Macros](/docs/CS/Rust/Macros.md) ：它生成的是语法项而非字符替换，因此和 C 那套纯文本预处理没有可比性（对照见 [C 预处理器](/docs/CS/C/Preprocessor.md)）。过程宏是同一件事的另一种做法——一段在编译期执行的 Rust 程序，读 token、产 token，收益是能生成任何语法项，代价是永远看不到类型且必须以动态库形式被编译器加载，见 [Proc_Macro](/docs/CS/Rust/Proc_Macro.md)。

类型之间的移动全部显式，但"显式"的选项有十几个，选错不只是风格问题。 [Type_Conversion](/docs/CS/Rust/Type_Conversion.md) 按"编译器替你保证了多少"从高到低排了一张阶梯：`From` / `Into` 与 `AsRef` 怎么分工、`as` 什么时候静默截断、`transmute` 为什么是最后手段。

[Collections](/docs/CS/Rust/Collections.md) 从容器侧看同一件事——三种遍历入口对应三种所有权姿势，而"迭代器失效"在这里是不可能发生的，因为借用检查器已经把边遍历边修改挡在编译期。等这些抽象真要兑现成机器码， [Performance](/docs/CS/Rust/Performance.md) 接手：迭代器链与手写循环在 `--release` 下趋同的原因、`#[inline]` 为什么只是提示、profile 里的 LTO 与 `codegen-units` 各自换来了什么。

## Semantics That Do Not Announce Themselves

语言语义层有三块地基，共同点是**语法上没有任何提示**：写错既不违反借用检查，也不触发类型错误，症状要到运行期才以"算错数、查不到、排错序"的形式出现。它们不挂在某一条主线上，而是每条主线都要踩的地面。

[Const_Eval](/docs/CS/Rust/Const_Eval.md) 处理编译期那一侧的语义。起点是最容易被说错的一句：`const` 是**值**，`static` 是**对象**——代价是一个 `const AtomicU32` 计数器怎么加都还是 0（实测），因为每个使用点复制出的都是新对象。同页给出 const-eval 的实测边界（能循环、能 `panic!`、不能析构堆对象）、`const { }` 块与编译期断言 `const _: () = assert!(...)` 的用法，以及 `static mut` 在 edition 2024 变成硬错误之后的三条替代路线。

[Numeric_Semantics](/docs/CS/Rust/Numeric_Semantics.md) 处理运行期那一侧。溢出分三段执行：操作数在编译期已知时直接拒编（`arithmetic_overflow` 是 deny-by-default lint，与 profile 无关）、debug 下 panic、release 下按补码回绕；而除零与 `i32::MIN / -1` 在任何 profile 都 panic，因为它们的"回绕结果"根本不存在。同一页还有四组显式方法（`wrapping_` / `checked_` / `saturating_` / `overflowing_`）的实测对照、`as` 的静默截断与浮点饱和规则，以及 `f64` 为什么不能做 `HashMap` 键。

[Trait_Contracts](/docs/CS/Rust/Trait_Contracts.md) 处理"编译器只查形状、不查语义"的那批 trait。`Eq` 与 `Hash` 不同源时，实测 `eq = true` 却 `get = None`；`Ord` 违序时排序**不 panic**、只是输出错序，二分查找还会给出一个看起来合理的 `Err`；`Borrow` 没投影到同一字段时 `get(&q)` 落空。同一页把 `Copy`/`Clone`/`Drop` 的不变式（`E0184`）、`Default` 的语义责任，以及 `size_hint`、`Send` 这类"违反会升级成 UB"的契约放在一起收尾。

读法建议：这三篇不是进阶话题。先读 [Numeric_Semantics](/docs/CS/Rust/Numeric_Semantics.md) 建立"哪里会静默出错"的直觉，再读 [Trait_Contracts](/docs/CS/Rust/Trait_Contracts.md) 修正类型设计，[Const_Eval](/docs/CS/Rust/Const_Eval.md) 留到需要把计算前移、写库或做编译期断言的时候。

## Two Worlds of Concurrency

并发是本库拆得最清楚的一处，因为它天然分两个世界，而混谈这两个世界是绝大多数异步文章出错的根源。

<div style="text-align: center;">

![并发的两个世界](./img/rust-two-worlds.svg)

</div>

<p style="text-align: center;">图 2. 并发的两个世界：左右两列各自成套（执行单元 → 检查机制 → 同步工具或推进者 → 失效方式），中间只有两道桥；最下面那行是两界最容易混用的东西。</p>

[Concurrency](/docs/CS/Rust/Concurrency.md) 是线程世界：操作系统线程、`Send` / `Sync` 作为"无数据竞争"的类型化表达、`Mutex` 与原子操作。关键点在于 `Send` / `Sync` 是 auto trait，编译器替你推导，而你自己手写 `unsafe impl` 就等于把整套担保接过肩膀。原子操作是唯一把内存模型直接交到使用者手上的地方——五档 `Ordering` 买到什么、不买到什么，由你自己论证，见 [Atomics](/docs/CS/Rust/Atomics.md)。

[Async](/docs/CS/Rust/Async.md) 是另一个世界：`Future` 是状态机而不是绿色线程，谁来推进它由运行时决定，由此衍生出 `Pin` 的自引用问题和跨 `.await` 的 `Send` 传染问题。前者要求 `poll` 的接收者必须是 `Pin<&mut Self>`、并连带出 `Unpin` 的两处流行误读，完整推导在 [Pin](/docs/CS/Rust/Pin.md)；分界线运行时那一侧（调度、reactor、定时器，以及 `.await` 向你收的税）在 [Async_Runtime](/docs/CS/Rust/Async_Runtime.md)。

两个世界之间有桥（`spawn_blocking`、`block_on`），但语义不通用——比如 `std::sync::Mutex` 的 guard 跨 `.await` 是典型事故，它不是"性能不好"，而是把线程世界的阻塞原语带进了协作式调度。差别不在语法而在**谁负责推进**。

## Where Safety Ends

第三条主线是边界。 [Unsafe](/docs/CS/Rust/Unsafe.md) 讲清 `unsafe` 到底开放了什么：解引用裸指针、调用 unsafe 函数、访问可变静态、实现 unsafe trait、访问 union 字段，仅此五项。它不是"关闭检查"而是"此处由人担保"——普通引用在经过 `unsafe` 块时照样受借用检查管辖。UB 清单与 C/C++ 的逐条对照、两种别名模型（Stacked / Tree Borrows）、指针 provenance、`static mut` 的退场，以及 edition 2024 对 unsafe 生态的一次性收紧，都在这一页。

再往外一步是跨语言。 [FFI](/docs/CS/Rust/FFI.md) 把 Rust 侧的类型契约翻译成对端能执行的形式：ABI 谱系（`"C"` / `"system"` / `"C-unwind"`）、哪些类型能穿过边界、三种所有权契约（借用 / 移交 / 回调归还）、panic 越过边界为什么只能 abort。它和 `unsafe` 是同一条边界的内外两面，两篇的交点单独记在 [Unsafe_FFI](/docs/CS/Rust/Unsafe_FFI.md)：provenance 既是别名模型的输入、也是"地址能不能带出国界"的判据；`Box::into_raw` / `from_raw` 既是指针运算、也是跨边界所有权移交的标准形状；而 bindgen、cxx 这类工具只能让边界变窄，翻译不了契约。

再往外一步是连 `std` 都不存在的场景， [No_Std](/docs/CS/Rust/No_Std.md) 处理：`core` / `alloc` / `std` 三层能力边界、`#[panic_handler]` 与 `#[global_allocator]` 为什么必须由你自己提供、裸机上的 MMIO 为什么非用 volatile 读写不可。嵌入式是它最主流的落地场景，但那里的知识密度不在语言里而在一套分层的 crate 栈里——PAC 描述寄存器、HAL 用 trait 描述外设行为、BSP 固化板级事实、驱动只依赖中间那层，于是"驱动 × 芯片"的组合数从乘积变成和，见 [Embedded](/docs/CS/Rust/Embedded.md)。

## Building Real Projects

工程侧的展开顺序几乎是固定的。先弄清 [Cargo](/docs/CS/Rust/Cargo.md) ：manifest 表达的其实是三层东西——约束、`Cargo.lock` 里那张具体依赖图、以及被打散成多个编译单元的构建图；版本需求里的 caret 语义、feature 只能是加法的铁律、resolver 三代的行为差异都是日常会撞到的。它之上是 [Module_System](/docs/CS/Rust/Module_System.md) 那套容易混淆的三层概念（crate 是编译单元、package 是 Cargo 概念、module 是命名空间树），其中"私有"的真实含义是**对当前模块及其后代可见**，这一条解释了很多反直觉现象。

交付流程由两篇分担： [Testing](/docs/CS/Rust/Testing.md) 处理单元测试、 `tests/` 下的集成测试与文档测试三种不同编译单元的区别，`#[bench]` 被硬错误化之后基准该怎么搭； [Tooling](/docs/CS/Rust/Tooling.md) 处理 rustup 通道模型、rust-analyzer、rustfmt、clippy、rustdoc 与 Miri 各自守的是哪一段。

最后往上接到真实世界—— [Ecosystem](/docs/CS/Rust/Ecosystem.md) 按职能分层给出 crate 选型，核心方法论是看 MSRV、看依赖树宽度、看维护活跃度，并且牢记 0.x 版本的 minor 就是破坏性变更。 [Serde](/docs/CS/Rust/Serde.md) 在这张图里占一个特殊位置：它接近"标准库之一"，原因是三分法——trait 归语言层、实现生成归编译期、格式归生态，于是换格式通常只改一行 `Cargo.toml`。交付目标也不止本机二进制：编译进浏览器或 WASI 运行时要换一套宿主能力模型与体积纪律，见 [WASM](/docs/CS/Rust/WASM.md)。

## Version Changes

Rust 的"版本"是三根正交的轴，混谈是升级前最常犯的错：编译器版本每六周一个 release（patch 也可能带行为修正）、edition 是单个 crate 可选进的语言层重定义、`rust-version`（MSRV）是 crate 自己声明的兼容下限。同一段代码能不能编，三根轴必须同时回答；完整规则与迁移流水线见 [Edition_MSRV](/docs/CS/Rust/Edition_MSRV.md)。

下面只列**会推翻本子树旧结论**的变更：

| 版本 | 关键变化 | 影响哪几篇 |
| :--- | :--- | :--- |
| 1.82.0 | free RPIT 支持精确捕获（`use<..>`） | [Lifetime](/docs/CS/Rust/Lifetime.md) 的捕获规则 |
| 1.85.0 | edition 2024 转正；async closures 与 `AsyncFn` / `AsyncFnMut` / `AsyncFnOnce` 稳定 | [Edition_MSRV](/docs/CS/Rust/Edition_MSRV.md)、[Async](/docs/CS/Rust/Async.md) |
| 1.87.0 | trait 上的 RPIT 支持精确捕获 | [Trait_System](/docs/CS/Rust/Trait_System.md) 的 GAT / async-in-trait 一节 |
| 1.95.0 | 原子读-改-写的新命名 `try_update` / `update` 稳定 | [Atomics](/docs/CS/Rust/Atomics.md) |
| 1.97.0 | 默认切到 v0 符号修饰方案：backtrace 文本变化，旧版 debugger / profiler 可能反解失败 | [Performance](/docs/CS/Rust/Performance.md) 的符号名一节，以及任何按符号名过滤的剖析脚本 |
| 1.99.0 | `Atomic*::fetch_update` 弃用，提示改用 `try_update` | [Atomics](/docs/CS/Rust/Atomics.md) |
| 1.100.0 | `!`（never type）转正，并改动 2015 / 2018 / 2021 三个 edition 的 never type fallback；核心 `Allocator` trait 稳定，`Vec` / `Box` 可用自定义分配器；Cargo 增加未使用依赖报告与可选的 `min-publish-age` | 尚未回收核对 |
| 1.101.0 | `#[optimize]` 属性稳定（按函数调 size / speed / none）；`Fn` 系列对任意 ABI 的 safe fn 实现；`extern "C"` 与 `extern "C-unwind"` 的互操作被写进保证 | 尚未回收核对 |

### Known Drift

本页的基线是 1.99.1，而分册是靠实测写出来的，两者本来就有半个版本的落差；再加上 1.100 之后的新能力，读的时候要认准下面这张表：

| 主题 | 已知漂移 |
| :--- | :--- |
| 所有"实测"结论（[Async](/docs/CS/Rust/Async.md)、[Atomics](/docs/CS/Rust/Atomics.md)、[Unsafe](/docs/CS/Rust/Unsafe.md)、[FFI](/docs/CS/Rust/FFI.md)、[Proc_Macro](/docs/CS/Rust/Proc_Macro.md)、[Cargo](/docs/CS/Rust/Cargo.md) 等） | 实测跑在 `rustc 1.98.1`（`aarch64-apple-darwin`）；标"自 1.99.0 起"的条目是照 release notes 写的，本机编不过是常态（E0658），两处互证已在原文给出 |
| 1.100 / 1.101 新能力（never type、自定义 `Allocator`、`DropGuard`、`#[optimize]`、`Fn` 的任意 ABI 实现） | 本子树尚未展开，任何分册的默认值都不能反推到这两个版本 |
| 依赖 crate 的版本（tokio、serde、clap 之类） | 各分册自报日期与版本号（例如 tokio 1.54.1、serde 1.0.229），以分册开头那行为准，本页不复述 |

## Where Rust Sits Among Languages

放在横向坐标里，Rust 的定位由它放弃的东西定义：

| 对照语言 | 它怎么解决内存与并发 | Rust 换掉了什么、又付出了什么 |
| :--- | :--- | :--- |
| [C 与 C++](/docs/CS/C++/C++.md) | 手动管理 + 约定，事后靠 sanitizer 与代码评审兜底 | 把内存安全从"约定 + 事后工具"变成编译期类型义务，代价是编译器对每个借用的生存期都要问一句 |
| [Java](/docs/CS/Java/Java.md) 这类 GC 语言 | 运行时回收，并发靠锁与 `java.util.concurrent` | 换掉运行时的停顿与管理帧，收不到"先跑起来再说"的便利 |
| [Go](/docs/CS/Go/Go.md) | 自带调度器的运行时 + 三色标记 GC | 没有运行时，却要把并发的两个世界分开管——`go` 关键字那层免费午餐没了 |
| [Python](/docs/CS/Python/Python.md) 这类动态语言 | 解释执行，类型在运行期 | 把几乎所有决策前移到编译期，换来的是编译期就把整类错误挡掉 |

二进制产物如何拼接由 [ELF](/docs/CS/Compiler/ELF.md) 那篇负责，而内存分配与线程无论怎样抽象，最终仍然是 [Linux 内核](/docs/CS/OS/Linux/Linux.md) 提供的那几个系统调用——"没有 GC"的意思是这件事你躲不掉。横向速查另见 [编程语言横向对比](/docs/CS/Languages.md)。

## Common Pitfalls

上面三节讲的是"设计上为什么这样"，这一节是"实际会撞在哪"。每条都是"现象 → 第一反应 → 真实原因"：

1. **看到 E0502 就去加 `clone()`**：多读一写冲突的根因通常是借用区间被拉长了（中间夹了 `&mut` 调用、或者返回了引用），clone 只是把错误挪到性能问题上。
2. **以为 `Rc<RefCell<T>>` 是"可变共享"的通用解**：`RefCell` 的借用冲突是运行期 panic，而且它不跨线程；跨线程要 `Arc<Mutex<T>>`，两者不能混用。
3. **`unsafe` 块里以为检查都关了**：借用检查、类型检查、生命周期照旧工作，唯一变化是"编译器不再替你兜底"；顺手把整段逻辑塞进 `unsafe {}` 只会让契约更难审。
4. **`Pin` 用不上所以跳过**：手写 future、自引用结构、`impl Stream` 的 `poll_next` 都会撞上它；`Unpin` 覆盖了大多数类型，但"大多数"里不含 `async` 块。
5. **`#[inline]` 到处加**：它只是给 LLVM 的提示，同 crate 内本来就看得见函数体，加不加通常没差别；真正需要显式写的是跨 crate 的小函数，那个场景的替代品是 LTO。
6. **`?` 报"trait bound not satisfied"就去手写 match**：缺的是 `From` 实现，补一个 `impl From<Inner> for Outer` 比展开十处 match 划算。
7. **基准测试写成 `#[bench]`**：那个属性早已不在 stable 里，`cargo bench` 只跑 `#[test]`；正式基准用 criterion，见 [Testing](/docs/CS/Rust/Testing.md)。
8. **拿 `cargo build` 的时间当"编译器慢"**：先看是 `codegen-units`、LTO 还是单态化膨胀；`cargo check` 与 `cargo build` 的差距就是"后端"那一段的成本。
9. **升级工具链后 flamegraph 全是乱码名**：1.97.0 起默认 v0 符号修饰，老版 profiler 反解不了，升级工具而不是改代码。
10. **`static mut` 取引用编译不过**：它正在被整体退场，edition 2024 起连 `&static mut` 都是硬错误，改用 `AtomicXxx` 或 `OnceLock`。
11. **写了 `rust-version` 就以为用了新 API 会被拦住**：它只声明 MSRV，不禁止源码调用更高版本才有的 API，真正的验证要放到 CI（多工具链跑一遍 `cargo check`）；resolver v3 只是让*依赖选择*优先挑 MSRV 兼容的版本，选不到时仍会退回不兼容版本。
12. **edition 升上去以为代码就会变**：edition 只改语言层的默认与语法可用性，不改变已有语义；行为变化藏在每个 release 的 Compatibility Notes 里。

## How to Read This Subtree

本页讲的是"编译器要什么、这三条主线各自怎么回答"。具体机制按因果顺序散在下面这些篇里，按主线读是最省力的路径：先 [Ownership](/docs/CS/Rust/Ownership.md) 立规则，再 [Lifetime](/docs/CS/Rust/Lifetime.md) 补时间维度，然后 [Drop](/docs/CS/Rust/Drop.md) 收尾、[Smart_Pointers](/docs/CS/Rust/Smart_Pointers.md) 与 [Interior_Mutability](/docs/CS/Rust/Interior_Mutability.md) 处理规则不够用的场景，最后用 [Memory_Layout](/docs/CS/Rust/Memory_Layout.md) 把抽象落回字节。

第二条主线从 [Trait_System](/docs/CS/Rust/Trait_System.md) 起，经 [Generics](/docs/CS/Rust/Generics.md) 到 [compile](/docs/CS/Rust/compile.md) 看这笔账记在哪；[Iterator](/docs/CS/Rust/Iterator.md)、[Closures](/docs/CS/Rust/Closures.md)、[Pattern_Matching](/docs/CS/Rust/Pattern_Matching.md)、[Type_Conversion](/docs/CS/Rust/Type_Conversion.md) 是四个日均使用量最高的入口，[Macros](/docs/CS/Rust/Macros.md) 与 [Proc_Macro](/docs/CS/Rust/Proc_Macro.md) 通向元编程，[Collections](/docs/CS/Rust/Collections.md) 与 [Performance](/docs/CS/Rust/Performance.md) 负责把"零成本"变成可测的数字。[Const_Eval](/docs/CS/Rust/Const_Eval.md)、[Numeric_Semantics](/docs/CS/Rust/Numeric_Semantics.md)、[Trait_Contracts](/docs/CS/Rust/Trait_Contracts.md) 是这三条主线的共同地面——分别管编译期能算到哪、运行期数值会怎么错、trait 的语义契约由谁守。

第三条主线最薄也最容易读错：[Unsafe](/docs/CS/Rust/Unsafe.md) 讲语言内的契约，[FFI](/docs/CS/Rust/FFI.md) 讲跨语言翻译，两篇的交点在 [Unsafe_FFI](/docs/CS/Rust/Unsafe_FFI.md)；再往外是 [No_Std](/docs/CS/Rust/No_Std.md) 与它最主流的落地场景 [Embedded](/docs/CS/Rust/Embedded.md)。工程侧自成一条线：[Cargo](/docs/CS/Rust/Cargo.md) → [Module_System](/docs/CS/Rust/Module_System.md) → [Testing](/docs/CS/Rust/Testing.md) → [Tooling](/docs/CS/Rust/Tooling.md) → [Serde](/docs/CS/Rust/Serde.md) → [Ecosystem](/docs/CS/Rust/Ecosystem.md) → [WASM](/docs/CS/Rust/WASM.md)。版本与时效的一切问题，回到 [Edition_MSRV](/docs/CS/Rust/Edition_MSRV.md) 与上文 [Version Changes](#version-changes)。

带着具体目的进来时，不必按因果顺序读，直接走这张表：

| 目的 | 起点 |
| :--- | :--- |
| 第一次写 Rust，报错看不懂 | [Ownership](/docs/CS/Rust/Ownership.md) → [Lifetime](/docs/CS/Rust/Lifetime.md) → Common Pitfalls |
| E0382 / E0502 / E0597 反复出现 | [Ownership](/docs/CS/Rust/Ownership.md?id=error-codes-you-will-actually-hit) → [Lifetime](/docs/CS/Rust/Lifetime.md?id=error-code-field-guide) |
| 想把 `Rc<RefCell<_>>` 换成线程安全的写法 | [Interior_Mutability](/docs/CS/Rust/Interior_Mutability.md) → [Concurrency](/docs/CS/Rust/Concurrency.md) |
| 异步任务报 `Future is not Send` | [Async](/docs/CS/Rust/Async.md) → [Async_Runtime](/docs/CS/Rust/Async_Runtime.md?id=send-contagion-and-the-single-threaded-escape-hatch) |
| 手写 future / 自引用结构 | [Pin](/docs/CS/Rust/Pin.md) → [Async](/docs/CS/Rust/Async.md?id=pin-exists-because-the-state-machine-is-self-referential) |
| 需要原子操作，不确定该用哪档 Ordering | [Atomics](/docs/CS/Rust/Atomics.md) → [Concurrency](/docs/CS/Rust/Concurrency.md?id=atomic-ordering) |
| 编译慢、二进制大 | [compile](/docs/CS/Rust/compile.md) → [Cargo](/docs/CS/Rust/Cargo.md?id=profiles-and-code-generation) → [Performance](/docs/CS/Rust/Performance.md) |
| 溢出 panic、release 结果不对、`as` 截断 | [Numeric_Semantics](/docs/CS/Rust/Numeric_Semantics.md) → [Cargo](/docs/CS/Rust/Cargo.md?id=profiles-and-code-generation) |
| `HashMap` 查不到、排序结果怪 | [Trait_Contracts](/docs/CS/Rust/Trait_Contracts.md) → [Collections](/docs/CS/Rust/Collections.md) |
| `const fn` 编不过、想把计算挪到编译期 | [Const_Eval](/docs/CS/Rust/Const_Eval.md) → [compile](/docs/CS/Rust/compile.md) |
| 准备给 C / Python / Java 调用 | [FFI](/docs/CS/Rust/FFI.md) → [Unsafe_FFI](/docs/CS/Rust/Unsafe_FFI.md) → [Memory_Layout](/docs/CS/Rust/Memory_Layout.md) |
| 要上单片机、没有操作系统 | [No_Std](/docs/CS/Rust/No_Std.md) → [Embedded](/docs/CS/Rust/Embedded.md) |
| 选依赖、评供应链风险 | [Ecosystem](/docs/CS/Rust/Ecosystem.md?id=choosing-a-dependency-a-checklist) → [Cargo](/docs/CS/Rust/Cargo.md?id=lockfile-policy) |
| 升级工具链前评估影响 | [Version Changes](#version-changes) → [Edition_MSRV](/docs/CS/Rust/Edition_MSRV.md) → [Tooling](/docs/CS/Rust/Tooling.md) |

## Links

- [编译原理（Programming）](/docs/CS/SE/Programming.md)
- [C](/docs/CS/C/C.md)
- [C 的未定义行为](/docs/CS/C/UB.md)
- [软件工程](/docs/CS/SE/Engineering.md)

## References

1. [The Rust Programming Language（the Book）](https://doc.rust-lang.org/book/)
2. [The Rust Reference](https://doc.rust-lang.org/reference/)
3. [The Rustonomicon（Dark Arts of Advanced and Unsafe Rust）](https://doc.rust-lang.org/nomicon/)
4. [The Cargo Book](https://doc.rust-lang.org/cargo/)
5. [The rustc Dev Guide](https://rustc-dev-guide.rust-lang.org/)
6. [The Rust Edition Guide](https://doc.rust-lang.org/edition-guide/editions/index.html)
7. [Rust Release Notes — Version History and Compatibility Notes](https://doc.rust-lang.org/stable/releases.html)
8. [Announcing Rust 1.100.0](https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/)
9. [Rust Blog](https://blog.rust-lang.org/)
10. [crates.io](https://crates.io/)
