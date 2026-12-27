## Introduction

Rust 每六周一个 release，绝大多数只是"又稳了几个 API"。**1.100.0（2026-11-12）与 1.101.0（2026-12-24）不是这种版本**：它们动的是类型表面的形状——`!` 终于能在任何位置命名、`Vec` 与 `Box` 多了一个分配器参数、作用域退出有了标准写法、跨线程共享多了第三种合法姿势。凡是"以前要靠约定、靠 crate、靠口耳相传"的事，这两版各收走一件。

本篇只收对**写代码姿势**有影响的东西，琐碎 API 收成一节。判断标准是：读完能不能回答"我现在该不该用、用了要付什么代价"。

> [!NOTE]
> 实测环境：`1.103.0-nightly (33686a574 2026-12-24)` 与本机 `stable 1.98.1`，宿主 `aarch64-apple-darwin`。1.100/1.101 的新接口在 1.98.1 上一律 `E0658`，所以新能力在 nightly 上实测；每条结论都标了证据来自哪一侧。

先把四件工具的位置摆出来——它们各自堵的是一个具体的洞：

<div style="text-align: center;">

![图 1. 四件新工具各堵一个洞](./img/stable-surface.svg)

</div>

<p style="text-align: center;">图 1. 四件新工具各堵一个洞：类型层给「没有值」命名、分配层把「谁要内存」变成类型参数、退出层省掉一次性 Drop 类型、共享层把「能不能跨线程」交给编译器证明；四者的共同点是把运行时约定搬到签名上。</p>

## The Never Type Lands (Finally)

`!` 是"没有值"的类型：发散计算（`panic!`、`std::process::exit`、死循环）的类型都是它，`return` / `break` 这类表达式也是。它一直存在，但过去**只能写在返回类型位置**（`fn f() -> !`）；1.100 起可以在任何位置命名它，最有用的形态是把它塞进泛型参数：

```rust
fn only_ok(res: Result<u32, !>) -> u32 {
    match res { Ok(v) => v }
}
```

这条签名说的是"这个 `Result` 永远不会是 `Err`"，调用方拿到的是编译期保证，而不是"我们知道它不会失败"的注释。配套的两块拼图：

- **`!` 可以强制转换成任何类型**（never-to-any coercion）。所以 `match { Some(x) => x, None => return }` 里 `return` 那支能当 `u32` 用——它不是被"猜"成 `u32`，是被提升过去的。
- **`Infallible` 变成了 `!` 的别名**。这解决了长期的分裂：老 API 用 `Infallible` 表达"不可能出错"，新写法用 `!`，现在两者是同一个类型。实测把 `Result<u8, !>` 直接赋给 `Result<u8, std::convert::Infallible>` 通过，`size_of::<Infallible>()` 是 `0`。

代价是一项**故意引入的破坏性变更**：never type fallback 从 `()` 改成 `!`，并且覆盖 2015 / 2018 / 2021 三个 edition（2024 本来就是 `!`）。fallback 是"类型始终推不出来时给个默认值"的机制，改它意味着极少数代码的推断结果会变，编译器也可能把更多代码判成不可达。

这个变化有多难撞到？实测试了三种写法——`let _ = generic();`、`let x = generic(); type_name_of_val(&x)`、`let v = Vec::new();`——在 1.98.1 与 1.103-nightly 上**都在类型推断阶段就报错**（`E0282`，其中一种在 nightly 上是 `E0284`），没有一个真的走到"fallback 决定类型"那一步：类型在 fallback 之前就被别的约束钉死了。这与 release note 自己说的 "largely unnoticeable" 一致，也说明 fallback 只在"真的没有任何线索"时才生效。真正会被它影响的，是忽略泛型返回值这类"写完就没再用"的代码。

实战里值得用的地方：

- `fn load() -> Result<Config, !>`：把"不会失败"写进签名，调用方不必 `match`。
- `Result<T, !>` 上的 `?` 不需要 `From` 实现，错误分支在类型上就不存在。
- 别把 `!` 当 `()`：`!` 没有值，`Vec<!>` 只能为空，`AsRef<T>` / `AsMut<T>` 虽然对 `!` 有实现（1.100 一并稳定），那只是为了泛型代码能过编译。

## Allocator: A Second Type Parameter on Vec and Box

`allocator_api` 的核心部分在 1.100 稳定：`Vec<T, A = Global>` 与 `Box<T, A = Global>` 现在可以带自定义分配器，接口由 `std::alloc::Allocator` 描述。默认参数 `A = Global` 是旧代码一行不改的原因。

trait 只有两个必需方法，其中一个带 `unsafe`：

```rust
pub unsafe trait Allocator {
    fn allocate(&self, layout: Layout) -> Result<NonNull<[u8]>, AllocError>;
    unsafe fn deallocate(&self, ptr: NonNull<u8>, layout: Layout);
    // allocate_zeroed / grow / shrink / by_ref 都有默认实现
}
```

`allocate` 返回 `NonNull<[u8]>` 而不是 `NonNull<u8>`，是为了允许分配器返回**比请求更大的块**：多出来的容量可以给 `Vec` 用，`capacity()` 因此可能大于 `with_capacity` 请求值。

实测一个会计数的分配器（`Counting`，内部转发给 `Global` 并记次数/字节）：

| 动作 | 结果 |
| :--- | :--- |
| `Vec<u64, &Counting>::new_in(&a)` 后 `push` 1..1000 | `len=1000`、`cap=1024`、分配 `9` 次、累计 `16352` 字节 |
| 再 `Box::new_in(42, &a)` | 作用域结束时 `allocs=10`、`frees=10`（一一对应） |

9 次分配对应 4→8→…→1024 的倍增链，和 `Global` 的默认行为一致——这正说明"换分配器不改容器算法，只换钱从谁那里出"。

三条边界必须知道：

- **目前只有 `Vec` 和 `Box` 支持**。`String` / `HashMap` / 各集合还没跟上，release note 明说这是 Allocators 1.0 的起点而不是终点。
- **泛型会传染**。一旦公开签名写成 `fn f<T, A: Allocator>(v: Vec<T, A>)`，整条调用链都要带 `A`。只在真正需要（arena、定长堆、按容器限额、统计）时开，其余场景留在 `Global`。
- **它不是 `#[global_allocator]` 的替代品**。全局分配器仍然是"整程序的默认"，`Allocator` 是"按容器选一个"，两者层级不同，可以并存。

## DropGuard: Scope Exit Without a New Type

`Drop` 是按类型实现的——想在某段代码退出时清理，就得造一个类型。`core::mem::DropGuard` 把这件事变成一次函数调用：给一个变量和一个闭包，drop 时跑闭包并消费变量，期间 `Deref` / `DerefMut` 照常工作。

```rust
fn parse_all(nums: &mut Vec<u32>, strings: &[&str]) -> Result<(), std::num::ParseIntError> {
    let len = nums.len();
    let mut nums = DropGuard::new(nums, move |nums: &mut Vec<u32>| nums.truncate(len));
    for s in strings { nums.push(s.parse()?); }   // 中途出错 → 自动回滚
    DropGuard::dismiss(nums);                      // 全部成功 → 撤销回滚
    Ok(())
}
```

实测这条 `parse_all`：输入 `["4", "x", "6"]` 时 `err=true`、`nums` 仍是 `[1, 2, 3]`（第三个元素 `6` 根本没轮到，前一个 `x` 已经触发回滚）；输入 `["4", "5"]` 时 `nums` 变成 `[1, 2, 3, 4, 5]`。一个"全有或全无"的写入语义，没写任何 `Drop` 实现。

两个设计细节值得记住：

- **`dismiss` 是关联函数，不是方法**（`DropGuard::dismiss(g)`）。官方在脚注里说明了理由：做成方法会与 `DerefMut` 打开的方法解析撞名——你明明想"撤销守卫"，却可能调到内部类型上同名的方法。
- **闭包在 drop 里跑**，所以 panic 展开时它也会跑；反过来，如果闭包自己 panic 而线程已在展开中，进程会 abort。守卫里的闭包应当短、无 IO、不 panic。

这个形状与 `scopeguard` crate 长期提供的 `defer!` 是同一个东西，现在进标准库意味着不必再为一个 20 行的工具引入依赖。

## Conjuring Zero-Sized Types

零尺寸类型（ZST）在内存里没有字节，所以"它的值是哪个"这个问题在逻辑上只有一个答案。过去要造一个 ZST 值，人们写 `transmute(())` 或 `MaybeUninit::uninit().assume_init()`——两种写法都在 UB 边界上靠口耳相传。1.100 给了一个专门的入口：

```rust
let token: GilToken = unsafe { std::mem::conjure_zst() };
```

实测造出来的值 `size_of_val` 是 `0`，取地址拿到的是栈上的任意位置（ZST 没有真实存储，地址只用于满足类型系统）。

它仍然是 `unsafe` 的，原因与尺寸无关而**与不变量有关**：很多安全 API 用"构造不出来"来担保前提。官方举的例子是 PyO3 的 `Python<'py>`——一个代表"持有 GIL"的 ZST 令牌；凭空造一个，就能在没拿锁的情况下调用要求 GIL 的安全 API。判据很简单：**如果这个 ZST 承载的是"不可伪造的证明"，`conjure_zst` 就是 UB；如果它只是个标记位、构造没有前提，那它是官方推荐的写法**。

## SyncView: Sharing Without Atomics

`&T` 要跨线程，`T` 必须 `Sync`。这条规则会撞上一类很常见的结构：一个对象里有 `Sync` 的部分（名字、配置）和不 `Sync` 的部分（`mpsc::Receiver`、`Cell`、裸指针）。为了共享前者，过去只能给后者套 `Mutex`，付出运行时成本——哪怕你从不并发访问。

`std::sync::SyncView<T>` 把这件事变成编译期证明：`SyncView` 本身可以随外层结构跨线程共享，但**碰里面的 `T` 必须拿到独占的 `&mut`**。

```rust
struct Inbox { name: &'static str, receiver: SyncView<mpsc::Receiver<u32>> }

impl Inbox {
    fn name(&self) -> &'static str { self.name }                 // 共享 &Inbox 就能读
    fn recv(&mut self) -> u32 { self.receiver.as_mut().recv().unwrap() }  // 要独占
}
```

实测：`&Inbox` 在 `thread::scope` 里被子线程读 `name` 完全合法（主线程与子线程都读到 `jobs`）；`scope` 结束、证明"没有别人还持有引用"之后，`Inbox` 被 move 进新线程，`recv()` 拿到 `42`。全程没有原子、没有锁。

反证同样是编译期的：把字段换回裸 `mpsc::Receiver<u32>`，`s.spawn(|| inbox.name())` 直接报 `E0277: std::sync::mpsc::Receiver<u32> cannot be shared between threads safely`——`Inbox` 因此不是 `Sync`，连读 `name` 都不行。

与两个"看起来像"的东西划清界限：

- **不是 `Mutex`**：`SyncView` 不提供并发访问，它只提供"共享只读 + 独占可写"。真要多线程同时写，还是要锁。
- **不是 `RefCell`**：`RefCell` 是单线程的运行期检查（借错就 panic），`SyncView` 是编译期证明（借错就编不过），所以能跨线程。

典型场景就是上面这种"配置 + 消费者"、"名字 + 句柄"、"只读元数据 + 非原子计数器"。

## Per-Function Optimization Hints

1.101 稳定了按函数指定优化目标：`#[optimize(size)]`、`#[optimize(speed)]`、`#[optimize(none)]`。实测三种写法在 `-C opt-level=0` 与 `-C opt-level=2` 下都能编译、运行结果一致（`20698`），区别只在生成代码。

四条使用须知：

- **只在优化构建里生效**：`opt-level=0` 时属性被接受但不起作用，所以"debug 里没变化"不是 bug。
- **它只是提示**：文档明确说结果不保证，甚至"标了 speed 的函数有时反而更小"。
- **与 `#[inline]` 不是一回事**：`inline` 管"要不要把函数体展进调用者"，`optimize` 管"函数体内朝哪个目标优化"。
- **不替代全局手段**：`codegen-units`、LTO、PGO 仍然是大头，见 [Performance](/docs/CS/Rust/Performance.md)。

什么时候值得写：冷路径上的大函数标 `size`（省 icache 与二进制体积）、热路径的小函数标 `speed`、要单步调试某个函数标 `none`。其余情况交给 profile。

## Small APIs Worth Adopting

这两版稳定的小东西里，日常真正会用到的一批，全部实测（nightly 1.103）：

| API | 作用 | 实测输出 |
| :--- | :--- | :--- |
| `bool::toggle` | 原地翻转 | `false` → `true` |
| `Vec::from_fn(n, f)` | 直接构造，不用先 `with_capacity` 再 push | `[0, 1, 4, 9]` |
| `Vec::try_remove(i)` | 越界返回 `None` 而不是 panic | `Some(20)`，剩 `[10, 30]` |
| `str::trim_prefix` / `trim_suffix` | 只在有前缀时剥掉 | `"dbg_name"` → `"name"` |
| `[T]::split_once` / `rsplit_once` | 按谓词切成两段 | `Some(([1, 2], [4]))` |
| `String::into_chars` | 拿走字符迭代器，不额外分配 | `['h', 'é', 'l', 'l', 'o']` |
| `UnsafeCell::replace` | 换值并返回旧值（`unsafe`，不再手写 `ptr::replace`） | `old=1 now=2` |

不在实测列表里但值得知道的（据 release notes）：

- **`Box::take` / `Box::map`、`Rc::map` / `Arc::map`**：改类型不改分配，智能指针从此能"原地转型"。
- **`Once::default`**、**`Child::main_thread_handle`**（平台相关）。
- **`uN::funnel_shl` / `funnel_shr`**：两字拼接式的移位，位操作与 SIMD 代码常用。
- **`NonZero` 家族转换**：`TryFrom<&T> for &NonZero<T>`、`TryFrom<[T; N]> for [NonZero<T>; N]`，把一个容器整体校验成非零容器。
- **`const` 上下文新增的 `len` / `is_empty`**：`VecDeque`、`BTreeMap`、`BTreeSet`、`BinaryHeap`、`LinkedList` 都能在常量里问长度了。
- **`CStr::display`**、**`Debug*::entry_with`**：格式化侧的两个零成本入口，后者允许"不做检查的 builder 闭包"。

## The Cargo Side

版本升级里最"无痛"的部分往往在 Cargo 侧，这两版各给了一批：

| 版本 | 变化 | 实践要点 |
| :--- | :--- | :--- |
| 1.100 | **未使用依赖警告**（`cargo::unused_dependencies`，默认 `warn`） | 只在"构建该包所有 target"时才报；`cargo check --bin foo` 不会报 `[dependencies]`；`dev-dependencies` 不报 |
| 1.100 | **`min-publish-age`（依赖冷却）** | `[registry] global-min-publish-age = "3 days"`；`CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow` 可单次放行；索引里没有 `pubtime` 的版本永不拦；`cargo install` 忽略该设置 |
| 1.100 | **build-dir 布局统一** | 把构建配置哈希移到父目录，跨 worktree 共享 build-dir 时不再重复编译；依赖"旧目录布局"的脚本要跟着改 |
| 1.101 | **`build.profile` / `install.profile`** | 在 `.cargo/config.toml` 里改默认 profile；将来 `dev` 的调试信息可能变少，靠设置 `build.profile = "debug"` 保住调试体验 |
| 1.101 | **`trim-paths`** | `[profile.release] trim-paths = "object"` 去掉产物里的绝对路径（用户名、家目录），顺带改善可复现构建；用之前确认调试器/覆盖工具兼容 |
| 1.101 | **git 依赖默认走 git CLI** | 更尊重你的 SSH 配置与凭据；出问题可临时 `net.git-fetch-with-cli=false` 退回内置实现 |

`min-publish-age` 值得单独说：它把"新版本发布后先等几天"从流程纪律变成解析器行为，与 [Cargo](/docs/CS/Rust/Cargo.md) 那篇里的 lockfile 策略是同一层的东西，但**它不替代审查**——release note 自己说这只是供应链防护的一部分。

## What Is Still Gated

同一批代码放到本机 `stable 1.98.1` 上，四项全部编不过，错误码本身就是"版本门槛"的证据：

| 写法 | 1.98.1 上的错误 |
| :--- | :--- |
| `fn f(r: Result<u8, !>)` | `error[E0658]: the ! type is experimental` |
| `Vec::new_in(Global)` | `error[E0658]: use of unstable library feature allocator_api` |
| `std::mem::DropGuard::new(..)` | `error[E0658]: use of unstable library feature drop_guard` |
| `#[optimize(size)]` | `error[E0658]: the #[optimize] attribute is an experimental feature` |
| `std::sync::SyncView` | 1.101 之前没有这个名字（`use` 会报未解析的导入），本机 1.98.1 上无从验证 |

这张表也解释了本子树的读法：多数实测页跑在 1.98.1 上，它们对**当时已稳定的接口**的结论不受这两版影响；但凡涉及"这个能力能不能用"，唯一可信的判据是本地 `rustc --version`，而不是某篇博客或本页的日期。

## Adopting in Order

按"改动半径"排序，越靠前越适合先落地：

| 顺序 | 项目 | 代价 | 什么时候值得 |
| :--- | :--- | :--- | :--- |
| 1 | Cargo 侧（`min-publish-age`、`trim-paths`、未使用依赖） | 改配置，不改代码 | 无脑先做；`trim-paths` 先确认调试工具链 |
| 2 | 小 API（`trim_prefix`、`try_remove`、`split_once`、`from_fn`…） | 局部替换 | 顺手就换，可读性直接变好 |
| 3 | `DropGuard` | 改错误处理形状 | 已有"手工回滚"代码时收益最大 |
| 4 | `SyncView` | 改共享模型 | 结构里同时有 `Sync` 与非 `Sync` 字段且不并发写 |
| 5 | `!`（命名 never type） | 公开签名对下游可见 | 想表达"永不失败"，且下游 MSRV 已到 1.100 |
| 6 | `Allocator` | 泛型污染整条链 | arena、定长堆、按容器限额、统计 |
| — | `#[optimize]` | 只影响生成代码 | 有 profiling 证据时再标，不预置 |

最后一行不是顺序问题而是态度问题：**优化属性应当由度量驱动**。先看 `cargo bloat` 与 flamegraph，再决定给哪个函数贴哪个标签。

## Common Pitfalls

1. **把 `!` 当 `()` 用**：`!` 没有值，`Vec<!>` 只能为空；`AsRef<T> for !` 存在只是为了让泛型代码过编译，不代表能拿到引用。
2. **以为 fallback 只在 2024 生效**：1.100 起 2015/2018/2021 也是 `!`，极少数"忽略泛型返回值"的代码会改变推断，编译器也可能多报 `unreachable_code`。
3. **在公开 API 上写 `Vec<T, A>`**：分配器参数会传染整条调用链；内部用泛型、对外收窄成具体类型（或 `impl Allocator`）。
4. **以为 `Allocator` 能替代 `#[global_allocator]`**：一个按容器选、一个是全局默认，层级不同；而且目前只有 `Vec` / `Box` 支持。
5. **在 `DropGuard` 里做重活**：闭包在 drop 期间执行，若此时线程已在展开中再 panic 就是 abort；守卫里只做内存内的回滚。
6. **把 `dismiss` 当方法调**：它是关联函数（`DropGuard::dismiss(g)`），做成方法会与 `DerefMut` 的方法解析撞名。
7. **用 `conjure_zst` 造"证明型" ZST**：编译器不检查不变量，看似能编、实则 UB；先问"这个类型靠不可构造担保什么"。
8. **以为 `SyncView` 能让多线程同时写**：它给的是共享只读 + 独占可写，并发写仍然要锁。
9. **在 debug 构建里验证 `#[optimize]`**：`opt-level=0` 时无效果，测不出差别是正常的。
10. **把 `#[optimize(speed)]` 当加速开关**：文档明确不保证，甚至可能更大；要靠它不如先看 PGO 与 LTO。

## Links

- [Edition_MSRV](/docs/CS/Rust/Edition_MSRV.md)
- [Memory_Layout](/docs/CS/Rust/Memory_Layout.md)
- [Drop](/docs/CS/Rust/Drop.md)
- [Interior_Mutability](/docs/CS/Rust/Interior_Mutability.md)
- [Concurrency](/docs/CS/Rust/Concurrency.md)

## References

1. [Announcing Rust 1.100.0](https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/)
2. [Announcing Rust 1.101.0](https://blog.rust-lang.org/2026/12/24/Rust-1.101.0/)
3. [Rust Release Notes](https://doc.rust-lang.org/stable/releases.html)
4. [std::alloc::Allocator](https://doc.rust-lang.org/std/alloc/trait.Allocator.html)
5. [core::mem::DropGuard](https://doc.rust-lang.org/std/mem/struct.DropGuard.html)
6. [std::sync::SyncView](https://doc.rust-lang.org/std/sync/struct.SyncView.html)
7. [The Cargo Book — Profiles](https://doc.rust-lang.org/cargo/reference/profiles.html)
