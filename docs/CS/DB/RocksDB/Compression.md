> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

[Table_Format](/docs/CS/DB/RocksDB/Table_Format.md) 里压缩只有半页，因为「SST 里长什么样」和「SST 是怎么被压出来的」是两件事。这一篇讲后者：一次刷盘或压实写数据块时，究竟用哪种算法、按哪一层的配置选、以及**这个块到底值不值得压**。

三个决策点，复杂度递增：

| 决策 | 谁决定 | 粒度 |
| :--- | :--- | :--- |
| 用哪种算法 | `compression` / `compression_per_level` / `bottommost_compression` | 层 |
| 字典要不要练 | `compression_opts` 里的 `max_dict_bytes` 家族 | 文件 |
| 这个块值不值得压 | 压缩比阈值 + AutoSkip 估算 | **块** |

前两个是配置题，第三个是 11.x 才变成一等公民的自适应机制。

![图 1. 压缩的三层决策与 AutoSkip 状态：读法——先按层选算法，再按文件练字典，最后逐块判断收益；AutoSkip 用非对称 EWMA 维护一个「存储比」估计，超过阈值就停手，但仍强制采样以便随时恢复](./img/rocksdb-compression.svg)

## Algorithm Menu

内置类型与在盘上的兼容性是两件事，必须先分清：

| 类型 | 备注 |
| :--- | :--- |
| `kNoCompression` | 常用于已经压过的数据、或为了省解压 CPU |
| `kSnappyCompression` | 最快的一档，压缩率一般 |
| `kLZ4Compression` / `kLZ4HCCompression` | **共享同一在盘格式**，只在写时区分档位 |
| `kZSTD` | 压缩率最好，字典能力最强，CPU 也最贵 |
| `kZlibCompression` | 老配置里常见，`window_bits` 只对它有效 |
| `kBZip2Compression` / `kXpressCompression` | 兼容用途 |

LZ4 与 LZ4HC 共享格式带来一个反直觉的设计：它们被合并成**一条单调的 `level` 轴**。`level <= 0` 表示 LZ4 fast（`acceleration = -level`，0 被夹到最小 1），`level >= 1` 表示 LZ4HC（1..12）；配置里的类型只决定默认 `level` 和每个块记录的压缩类型字节。所以「LZ4 调 level 变成 HC」是预期行为，不是配错。

`kDefaultCompressionLevel = 32767` 这个看似奇怪的默认值，是为了「可移植地写进 OPTIONS 文件」——它是一个明确标记「用库自己的默认档」的哨兵，而不是某个具体档位。

## Where the Choice Is Made

默认 `compression` 是 LZ4。两个覆盖项各有精确语义：

| 选项 | 语义 |
| :--- | :--- |
| `compression_per_level` | `[0]` 固定决定 L0；更深层按 **base level 起的相对位置**映射，而不是绝对层号 |
| `bottommost_compression` | 默认 `kDisableCompressionOption`（不覆盖）；只有最底层用它 |
| `bottommost_compression_opts` | 与上一项配套的选项覆盖 |
| `blob_compression_type` / `blob_compression_opts` | 键值分离时 blob 文件独立配置，默认 `kNoCompression` |

`compression_per_level` 的相对映射是最容易理解错的地方：如果 L0 直接并入 L4，那么 `compression_per_level[1]` 作用在 L4 上——索引对应的是「压实的第几层」，不是「LSM 的第几层」。

## Worth It per Block

每个数据块压完会算一次比值，不达标就**直接存原始字节**：

```text
max_compressed_bytes_per_kb 默认 1024 × 7/8 = 896
→ 每 1 KB 输入最多允许 896 字节输出，即最小可接受压缩比 1024/896 ≈ 1.143
→ 压缩只省了不到 12.5% 就放弃，因为解压的 CPU 不值得
```

这个阈值同时被 AutoSkip 复用，这是理解它的关键。

### AutoSkip

`auto_skip`（11.9 起成为块表构造器的一等特性，默认 **false**）解决的是另一个问题：**整批数据都不可压时，逐块尝试压缩纯属浪费 CPU**。

机制是一个固定点（`1<<20`）上的**非对称 EWMA**：

| 参数 | 值 | 含义 |
| :--- | :--- | :--- |
| `kAutoSkipAlphaFastShift` | 3（α=1/8） | 估计值变「更可压」时更新更快，便于及时恢复 |
| `kAutoSkipAlphaSlowShift` | 4（α=1/16） | 变「更不可压」时更新更慢，先积累信心再停手 |
| `kAutoSkipInitialQHat` | 0 | 从「最可压」起步：新文件绝不在一开始就跳过 |
| `auto_skip_min_sample_every` | 0 → 实际 64 | 跳过期间每 64 个数据块仍试压一个 |

模糊点在这条不对称上：快速侧**故意不激进**。若 `α_fast` 太大，一个「勉强过线」的样本就会把估计拉回阈值以下，导致整文件回到「每块都试」，反而让那些单块收益小、总体也不划算的混合数据得不到跳过。

三条硬性约束：

1. **每个文件的第一个数据块永远试压**——保证不会在完全没观测的情况下跳过。
2. 估计状态带**类型标签**存在压实/刷盘线程的 `thread_local` 里，跨文件延续；类型一变（或槽未初始化）就重新学习，避免不同算法的比值互相污染。
3. 只作用于**数据块**，索引块与元数据块不受影响。

放弃的上界是可计算的：因为阈值与逐块判据同一个，AutoSkip 最多放弃 `(1024 − 896)/1024 = 12.5%` 的潜在收益——也就是你本来就声明「不值得追」的那一档。

## Dictionaries

ZSTD 字典把「跨块的公共前缀」预先训练出来，对「同一列族、同一前缀下的重复键」收益最大：

| 选项 | 作用 |
| :--- | :--- |
| `max_dict_bytes` | 字典最大字节数，0 表示关闭 |
| `max_dict_buffer_bytes` | 训练前最多缓冲多少原始数据，0 表示不限（受 `max_dict_bytes` 约束） |
| `zstd_max_train_bytes` | 交给训练器的样本字节数；小于 `max_dict_bytes` 时压缩率会打折 |
| `use_zstd_dict_trainer` | 默认 true；关闭则走「直接从样本切片当字典」的快路径，省 CPU、压缩率略差 |

字典是**每文件**训练的：一个 SST 一套字典，读它时也要用同一套。这意味着字典对「单文件内的重复」有效，对「跨文件重复」无效——所以它对宽表（每行重复列名）效果显著，对窄键值几乎无用。

训练本身有阻塞成本：构造器要缓冲到 `max_dict_buffer_bytes` 才训练，缓冲区占用的是**写缓冲之外**的内存，大 `max_dict_bytes` 配上大缓冲会在压实时出现内存尖峰。

## Parallel Compression

`CompressionOptions::parallel_threads` 默认 **1**。设大于 1 后，块表构造器把「生成块 → 压缩块 → 写盘」做成三段流水线，用环形缓冲把块交给工作线程压缩，主线程继续 emit。

演进脉络值得记，因为默认值的实际效果取决于版本：

| 版本 | 变化 |
| :--- | :--- |
| 引入期 | `BlockBasedTableBuilder` 把「造块 / 压缩块 / 追加」做成三段流水线，`parallel_threads > 1` 打开，当时标注实验 |
| 10.3 | 修掉 `parallel_threads > 1` 与覆写 `BlockAdd()` 的 `TablePropertiesCollector` 之间的数据竞争 |
| 10.7 | CPU 效率与扩展性大改，成为「可用于生产」；最大性能需编译期开 `ROCKSDB_USE_STD_SEMAPHORES`（但当时不推荐，因标准库信号量实现有已知 bug） |
| 11.5 | **对快压缩器直接禁用并行**：Snappy、加速档 LZ4、ZSTD 的负 level——它们单线程已经够快，并行只增加调度开销 |
| 11.11 | 新增 `Compressor::MaybeOverrideCompressionOptions()`：自定义压缩器可在运行时覆盖 `parallel_threads`、`max_compressed_bytes_per_kb`、`auto_skip`、`auto_skip_min_sample_every`；`GetRecommendedParallelThreads()` 被它取代（默认实现仍兼容旧覆写） |
| 11.14 | 带 `user_defined_index_factory`（且构造器支持）的并行压缩放开，内置 trie 索引一并支持；此前自定义索引一律强制单线程 |

并行压缩有一个副作用要接受：**目标文件大小变成近似值**——块在飞行中时无法准确知道最终大小，输出可能略超 `target_file_size`。

## Observability

| 指标 | 含义 |
| :--- | :--- |
| `NUMBER_BLOCK_COMPRESSED` / `NUMBER_BLOCK_DECOMPRESSED` | 压缩/解压块数 |
| `BYTES_COMPRESSED_FROM` / `BYTES_COMPRESSED_TO` | 进入压缩的原始字节 / 产出字节 |
| 块解压计时（`PerfLevel` 开启后） | 读路径解压耗时分布 |
| 表属性 `compression_name` | 这个文件实际用的算法 |
| 表属性 `rocksdb.compression` 比值类 | 每文件实际压缩率 |

判断「压缩有没有生效」的顺序：先看 `compression_name` 是否等于你以为的算法（漏配 `compression_per_level` 最常见），再看 `BYTES_COMPRESSED_FROM/TO` 比值，最后才怀疑阈值把块打回原始存储。

## Pitfalls

- **`max_compressed_bytes_per_kb` 调大 = 更倾向压**：它是「每 KB 允许的最大输出字节」，值越大越宽松；调小反而更容易放弃压缩。
- **`compression_per_level` 长度不够不会报错**：超出长度的层回落到 `compression`，看起来「配了没生效」。
- **AutoSkip 与「压测对比」相冲**：基准测试里两侧数据可压性不同，AutoSkip 会把不可压那一侧「优化」得更快，得出「压缩不影响吞吐」的错误结论。做对比时先关掉它。
- **字典内存不在写缓冲账上**：`max_dict_buffer_bytes` 的尖峰不会被 `WriteBufferManager` 看到，容器里容易 OOM。
- **并行压缩与自定义索引的兼容性随版本变化**：11.14 才支持带 `user_defined_index_factory` 的并行压缩（此前强制单线程），升级前别把两者一起打开。

## Links

- [Table_Format](/docs/CS/DB/RocksDB/Table_Format.md)
- [Table_Properties](/docs/CS/DB/RocksDB/Table_Properties.md)
- [BlobDB](/docs/CS/DB/RocksDB/BlobDB.md)
- [Column_Family_Options](/docs/CS/DB/RocksDB/Column_Family_Options.md)
- [Statistics](/docs/CS/DB/RocksDB/Statistics.md)

## References

- 源码：`include/rocksdb/compression_type.h`、`include/rocksdb/advanced_options.h`、`table/block_based/block_based_table_builder.cc`、`options/cf_options.cc`（v11.14.0）
- Wiki: RocksDB Wiki → https://github.com/facebook/rocksdb/wiki
