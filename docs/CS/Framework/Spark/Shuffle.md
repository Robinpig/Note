## Introduction

> [!NOTE]
> 本页源码基线：**Spark 4.3.0**（tag `v4.3.0`，commit `98bc0212`，2026-10-27）。以下片段均取自该 tag，不混用其它版本。

Shuffle 是 Spark 里**跨 Stage 重新分布数据**的过程：宽依赖算子（`groupByKey`、`join`、`repartition` 等）要求同 key 的数据落到同一分区，于是每个 map task 必须把自己产出的数据按目标分区切分、落盘，再由下游 task 跨网络拉取。它同时涉及磁盘 I/O、网络传输、序列化与排序，是 Spark 作业最主要的性能瓶颈来源。

与之配套的 Stage 划分逻辑见 [Scheduler](/docs/CS/Framework/Spark/Scheduler.md)，内存侧的缓冲与记账见 [Memory](/docs/CS/Framework/Spark/Memory.md)。

## 演进：三代 Shuffle

| 阶段 | 做法 | 问题 / 改进 |
| ---- | ---- | ---- |
| Hash Shuffle（1.1 之前） | 每个 map task 为每个 reduce task 各写一个文件，共 $M \times R$ 个 | 文件数爆炸、随机 I/O 与内存开销大；0.8.1 引入文件合并（consolidate）缓解 |
| Sort Shuffle（1.1 引入，1.2 起默认） | 每个 map task 只写**一个 data 文件 + 一个 index 文件**，共 $2M$ 个 | 文件数可控；代价是引入排序开销 |
| Tungsten / Unsafe Sort Shuffle（1.4 引入，1.6 并入 SortShuffleManager） | 用堆外内存 + 二进制行格式，按分区排序后 spill | 降低 GC 压力、减少内存占用；成为事实标准 |
| —— | Spark 2.0 起 hash shuffle 被移除 | 只剩一条路径 |

现在的 `SortShuffleManager` 会根据情况选择 writer：

- `BypassMergeSortShuffleWriter`：分区数较少且**不需要 map 端聚合**时，绕过排序直接按分区写再合并，省掉排序成本；
- `SortShuffleWriter`：通用路径，需要排序或 map 端聚合；
- `UnsafeShuffleWriter`：Tungsten 序列化路径，堆外内存管理。

### Source: The Three-Way Writer Choice

选择分两步：`registerShuffle` 在 driver 端定 handle 类型，`getWriter` 在 executor 端按 handle 实例化 writer。判定条件都是源码里的真实谓词，而非经验规则。

```scala
  override def registerShuffle[K, V, C](
      shuffleId: Int,
      dependency: ShuffleDependency[K, V, C]): ShuffleHandle = {
    if (SortShuffleWriter.shouldBypassMergeSort(conf, dependency)) {
      new BypassMergeSortShuffleHandle[K, V](
        shuffleId, dependency.asInstanceOf[ShuffleDependency[K, V, V]])
    } else if (SortShuffleManager.canUseSerializedShuffle(dependency)) {
      new SerializedShuffleHandle[K, V](
        shuffleId, dependency.asInstanceOf[ShuffleDependency[K, V, V]])
    } else {
      new BaseShuffleHandle(shuffleId, dependency)
    }
  }
```

两个谓词把口述里的"分区数较少"、"需要序列化支持"落到实处：

```scala
  def shouldBypassMergeSort(conf: SparkConf, dep: ShuffleDependency[_, _, _]): Boolean = {
    // We cannot bypass sorting if we need to do map-side aggregation.
    if (dep.mapSideCombine) {
      false
    } else {
      val bypassMergeThreshold: Int = conf.get(config.SHUFFLE_SORT_BYPASS_MERGE_THRESHOLD)
      dep.partitioner.numPartitions <= bypassMergeThreshold
    }
  }
```

```scala
  def canUseSerializedShuffle(dependency: ShuffleDependency[_, _, _]): Boolean = {
    val shufId = dependency.shuffleId
    val numPartitions = dependency.partitioner.numPartitions
    if (!dependency.serializer.supportsRelocationOfSerializedObjects) {
      false
    } else if (dependency.mapSideCombine) {
      false
    } else if (numPartitions > MAX_SHUFFLE_OUTPUT_PARTITIONS_FOR_SERIALIZED_MODE) {
      false
    } else {
      true
    }
  }
```

优先级是 Bypass（无 map-side combine 且分区数 ≤ `bypassMergeThreshold`）→ Serialized/Unsafe（序列化器支持对象重定位、无 map-side combine、分区数未超上限）→ 普通 Sort。注意两个能走 Unsafe 的前提都要求 `mapSideCombine == false`——这正是 `reduceByKey` 虽省网络却失去序列化 shuffle 优化的部位。

> [!TIP]
> 4.3.0 的差异：`getWriter` 三个分支的构造参数都新增了 `shuffleExecutorComponents`，这是可插拔 shuffle 后端（本地 / 远程）的注入点；经典实现里 data/index 文件由 `IndexShuffleBlockResolver.writeIndexFileAndCommit` 直接落盘，4.3.0 则封装进 `createMapOutputWriter` / `commitAllPartitions`，为远程 shuffle 让路。同时 `MapStatus` 新增了 checksum 字段。

### The Three Paths Side by Side

三条路径不是三种 shuffle 算法，而是**同一个 sort-based shuffle 在不同约束下的三种实现取舍**：都产出「一个 data 文件 + 一个 index 文件」，区别只在 map 端如何把记录摆进分区。

| 路径 | Handle | 触发条件 | 内存里排什么 | 是否反序列化排序 | 适用 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Bypass Merge Sort | `BypassMergeSortShuffleHandle` | 无 map-side combine 且分区数 ≤ `bypassMergeThreshold`（默认 200） | 不排序，每分区一个临时文件 | — | 分区少的 DataFrame shuffle |
| Unsafe / Serialized | `SerializedShuffleHandle` | 序列化器支持对象重定位、无 combine、分区数 ≤ $2^{24}$ | 8 字节打包指针（分区号 + 页号 + 页内偏移） | 否 | Kryo / SQL 内部行，主流大数据量路径 |
| Sort（通用） | `BaseShuffleHandle` | 其余情况（需 map 端聚合，或序列化器不支持重定位） | Java 对象（破坏性分区迭代器） | 是 | `reduceByKey` / `groupByKey` 等需 combine 的算子 |

注意 Bypass 与 Unsafe 的触发条件**互斥地卡在 combine 上**：两者都要求 `mapSideCombine == false`。所以 `reduceByKey`、`aggregateByKey` 这类带 map 端聚合的算子，无论分区多少都只能走通用 Sort 路径——它们虽然省了网络传输，却同时失去了 Bypass 和 Unsafe 两条优化路径。

### Path 1: Bypass Merge Sort

这条路径的理念是「既然不需要排序，就别排序」：为**每个分区开一个独立的临时文件和一个 serializer**，每条记录算出分区号后直接写进对应文件，最后把所有分区文件按顺序拼接成一个 data 文件。整个过程不进内存排序、不 spill、不做聚合。

先按分区数一次性建好 writer 数组，这里同时打开的 `numPartitions` 个文件流正是它昂贵的地方：

```java
      final SerializerInstance serInstance = serializer.newInstance();
      final long openStartTime = System.nanoTime();
      partitionWriters = new DiskBlockObjectWriter[numPartitions];
      partitionWriterSegments = new FileSegment[numPartitions];
      for (int i = 0; i < numPartitions; i++) {
        final Tuple2<TempShuffleBlockId, File> tempShuffleBlockIdPlusFile =
            blockManager.diskBlockManager().createTempShuffleBlock();
        final File file = tempShuffleBlockIdPlusFile._2();
        final BlockId blockId = tempShuffleBlockIdPlusFile._1();
        DiskBlockObjectWriter writer =
          blockManager.getDiskWriter(blockId, file, serInstance, fileBufferSize, writeMetrics);
        if (partitionChecksums.length > 0) {
          writer.setChecksum(partitionChecksums[i]);
        }
        partitionWriters[i] = writer;
      }
```

写入循环里没有聚合、没有排序，只有 `partitioner.getPartition(key)` 和直接 `write`：

```java
      while (records.hasNext()) {
        final Product2<K, V> record = records.next();
        final K key = record._1();
        final int partitionId = partitioner.getPartition(key);
        partitionWriters[partitionId].write(key, record._2());
        if (rowBasedChecksums.length > 0) {
          rowBasedChecksums[partitionId].update(key, record._2());
        }
      }

      for (int i = 0; i < numPartitions; i++) {
        try (DiskBlockObjectWriter writer = partitionWriters[i]) {
          partitionWriterSegments[i] = writer.commitAndGet();
        }
      }
```

收尾时把各分区临时文件**原样拼接**进最终的 `ShuffleMapOutputWriter`。这里的拷贝有两档：开启 `spark.file.transferTo` 时走 NIO `transferTo`，让数据不经用户态缓冲区直接从文件通道送到输出通道；否则退回普通文件流。注意拼接只是字节搬运，不再解释记录内容，所以分区文件里的顺序就是最终 data 文件里的顺序：

```java
    if (partitionWriters != null) {
      final long writeStartTime = System.nanoTime();
      try {
        for (int i = 0; i < numPartitions; i++) {
          final File file = partitionWriterSegments[i].file();
          ShufflePartitionWriter writer = mapOutputWriter.getPartitionWriter(i);
          if (file.exists()) {
            if (transferToEnabled) {
              Optional<WritableByteChannelWrapper> maybeOutputChannel = writer.openChannelWrapper();
              if (maybeOutputChannel.isPresent()) {
                writePartitionedDataWithChannel(file, maybeOutputChannel.get());
              } else {
                writePartitionedDataWithStream(file, writer);
              }
            } else {
              writePartitionedDataWithStream(file, writer);
            }
            if (!file.delete()) {
              logger.error("Unable to delete file for partition {}",
                MDC.of(LogKeys.PARTITION_ID, i));
            }
          }
        }
      } finally {
        writeMetrics.incWriteTime(System.nanoTime() - writeStartTime);
      }
      partitionWriters = null;
    }
```

权衡很清楚：省掉了通用路径「写出 spill 文件 → 反序列化 → 排序合并 → 再序列化」的两次 ser/deser，代价是同时持有 `numPartitions` 个 serializer 与文件句柄。分区一旦上千，文件与缓冲区开销就会压过收益——这正是 `bypassMergeThreshold` 默认只给 200 的原因。源码注释也直说这是一条 hash-style 的兜底路径，社区甚至提过要整个移除它（SPARK-6026）。

### Path 2: Unsafe Shuffle (Tungsten)

这是 Spark 内存计算优化在 shuffle 上的集中体现。核心思想：**序列化一次，之后全程只排「指针」不碰对象**。记录被序列化成字节写进 `TaskMemoryManager` 分配的内存页，排序数组里只放 8 字节的打包指针；spill 和 merge 全程操作序列化字节，不做反序列化。

入口 `insertRecordIntoSorter` 先把 key/value 序列化进复用的缓冲区，再把缓冲区的字节交给 sorter——注意传给 sorter 的不是对象，而是字节数组加长度：

```java
  @VisibleForTesting
  void insertRecordIntoSorter(Product2<K, V> record) throws IOException {
    assert(sorter != null);
    final K key = record._1();
    final int partitionId = partitioner.getPartition(key);
    serBuffer.reset();
    serOutputStream.writeKey(key, OBJECT_CLASS_TAG);
    serOutputStream.writeValue(record._2(), OBJECT_CLASS_TAG);
    serOutputStream.flush();

    final int serializedRecordSize = serBuffer.size();
    assert (serializedRecordSize > 0);

    sorter.insertRecord(
      serBuffer.getBuf(), Platform.BYTE_ARRAY_OFFSET, serializedRecordSize, partitionId);
    if (rowBasedChecksums.length > 0) {
      rowBasedChecksums[partitionId].update(key, record._2());
    }
  }
```

**打包指针**是这条路的关键数据结构。一个 64 位 long 同时塞进分区号、内存页号、页内偏移：

```java
/**
 * Wrapper around an 8-byte word that holds a 24-bit partition number and 40-bit record pointer.
 * <p>
 * Within the long, the data is laid out as follows:
 * <pre>
 *   [24 bit partition number][13 bit memory page number][27 bit offset in page]
 * </pre>
 * This implies that the maximum addressable page size is 2^27 bits = 128 megabytes, assuming that
 * our offsets in pages are not 8-byte-word-aligned. Since we have 2^13 pages (based off the
 * 13-bit page numbers assigned by {@link org.apache.spark.memory.TaskMemoryManager}), this
 * implies that we can address 2^13 * 128 megabytes = 1 terabyte of RAM per task.
 */
final class PackedRecordPointer {

  static final int MAXIMUM_PAGE_SIZE_BYTES = 1 << 27;  // 128 megabytes

  /**
   * The maximum partition identifier that can be encoded. Note that partition ids start from 0.
   */
  static final int MAXIMUM_PARTITION_ID = (1 << 24) - 1;  // 16777215
```

打包与解包都是位运算，没有任何对象分配：

```java
  public static long packPointer(long recordPointer, int partitionId) {
    assert (partitionId <= MAXIMUM_PARTITION_ID);
    // Note that without word alignment we can address 2^27 bytes = 128 megabytes per page.
    // Also note that this relies on some internals of how TaskMemoryManager encodes its addresses.
    final long pageNumber = (recordPointer & MASK_LONG_UPPER_13_BITS) >>> 24;
    final long compressedAddress = pageNumber | (recordPointer & MASK_LONG_LOWER_27_BITS);
    return (((long) partitionId) << 40) | compressedAddress;
  }
```

这解释了前面那个看似随意的上限 $2^{24}$：24 位分区号最多编码 16777215，于是 `MAX_SHUFFLE_OUTPUT_PARTITIONS_FOR_SERIALIZED_MODE = MAXIMUM_PARTITION_ID + 1`；13 位页号配 27 位页内偏移（单页 ≤ 128 MB），合起来一个 task 可寻址 1 TB。超过这些界限就退回通用 Sort 路径。

`ShuffleInMemorySorter` 只维护一个 `LongArray`，插入就是往数组塞打包指针；排序时比较器也只比分区号，完全不读取记录本体：

```java
  private static final class SortComparator implements Comparator<PackedRecordPointer> {
    @Override
    public int compare(PackedRecordPointer left, PackedRecordPointer right) {
      return Integer.compare(left.getPartitionId(), right.getPartitionId());
    }
  }
```

```java
  public void insertRecord(long recordPointer, int partitionId) {
    if (!hasSpaceForAnotherRecord()) {
      throw new IllegalStateException("There is no space for new record");
    }
    array.set(pos, PackedRecordPointer.packPointer(recordPointer, partitionId));
    pos++;
  }
```

排序有两种实现，由 `useRadixSort` 决定：基数排序直接按打包指针里的分区号字节位排（快，但要预留一半数组当临时缓冲），否则用 Tim sort 加一个比较器（只需一半额外空间）。这对应 `getUsableCapacity` 里 `size / (useRadixSort ? 2 : 1.5)` 的容量折损——数组不是全用来存指针，得留一部分给排序：

```java
  public ShuffleSorterIterator getSortedIterator() {
    if (pos == 0) {
      return new ShuffleSorterIterator(0, array, 0);
    }

    int offset = 0;
    if (useRadixSort) {
      offset = RadixSort.sort(
        array, pos,
        PackedRecordPointer.PARTITION_ID_START_BYTE_INDEX,
        PackedRecordPointer.PARTITION_ID_END_BYTE_INDEX, false, false);
    } else {
      MemoryBlock unused = new MemoryBlock(
        array.getBaseObject(),
        array.getBaseOffset() + pos * 8L,
        (array.size() - pos) * 8L);
      LongArray buffer = new LongArray(unused);
      Sorter<PackedRecordPointer, LongArray> sorter =
        new Sorter<>(new ShuffleSortDataFormat(buffer));

      sorter.sort(array, 0, pos, SORT_COMPARATOR);
    }
    return new ShuffleSorterIterator(pos, array, offset);
  }
```

`ShuffleExternalSorter.insertRecord` 负责把记录字节真正放进内存页：先写 4/8 字节的 UAO 长度头（`UnsafeAlignedOffset`），再拷贝记录字节，`pageCursor` 前移；最后把 `TaskMemoryManager` 编码出的地址连同分区号交给内存排序器。函数开头两处 `spill()` 是内存与记录数双阈值触发，这里正是 [Memory](/docs/CS/Framework/Spark/Memory.md) 里执行内存池回收与 spill 的具体落点：

```java
    assert(currentPage != null);
    final Object base = currentPage.getBaseObject();
    final long recordAddress = taskMemoryManager.encodePageNumberAndOffset(currentPage, pageCursor);
    UnsafeAlignedOffset.putSize(base, pageCursor, length);
    pageCursor += uaoSize;
    Platform.copyMemory(recordBase, recordOffset, base, pageCursor, length);
    pageCursor += length;
    inMemSorter.insertRecord(recordAddress, partitionId);
```

写出 spill 文件时，遍历的是**已排序的指针**：按分区号顺序取出每条记录的地址，解码回内存页与页内偏移，把字节从页里拷到写缓冲。分区切换时 `commitAndGet()` 记下该分区长度，所以每个 spill 文件内部本身也是按分区分段的：

```java
      int currentPartition = -1;
      final FileSegment committedSegment;
      try (DiskBlockObjectWriter writer =
          blockManager.getDiskWriter(blockId, file, ser, fileBufferSizeBytes, writeMetricsToUse)) {

        final int uaoSize = UnsafeAlignedOffset.getUaoSize();
        while (sortedRecords.hasNext()) {
          sortedRecords.loadNext();
          final int partition = sortedRecords.packedRecordPointer.getPartitionId();
          assert (partition >= currentPartition);
          if (partition != currentPartition) {
            // Switch to the new partition
            if (currentPartition != -1) {
              final FileSegment fileSegment = writer.commitAndGet();
              spillInfo.partitionLengths[currentPartition] = fileSegment.length();
            }
            currentPartition = partition;
            if (partitionChecksums.length > 0) {
              writer.setChecksum(partitionChecksums[currentPartition]);
            }
          }

          final long recordPointer = sortedRecords.packedRecordPointer.getRecordPointer();
          final Object recordPage = taskMemoryManager.getPage(recordPointer);
          final long recordOffsetInPage = taskMemoryManager.getOffsetInPage(recordPointer);
          int dataRemaining = UnsafeAlignedOffset.getSize(recordPage, recordOffsetInPage);
          long recordReadPosition = recordOffsetInPage + uaoSize; // skip over record length
          while (dataRemaining > 0) {
            final int toTransfer = Math.min(diskWriteBufferSize, dataRemaining);
            Platform.copyMemory(
              recordPage, recordReadPosition, writeBuffer, Platform.BYTE_ARRAY_OFFSET, toTransfer);
            writer.write(writeBuffer, 0, toTransfer);
            recordReadPosition += toTransfer;
            dataRemaining -= toTransfer;
          }
          writer.recordWritten();
        }
```

最后 `mergeSpills` 按 spill 文件数量分三档，这是整条路径的性能收口：

```java
  private long[] mergeSpills(SpillInfo[] spills) throws IOException {
    long[] partitionLengths;
    if (spills.length == 0) {
      final ShuffleMapOutputWriter mapWriter = shuffleExecutorComponents
          .createMapOutputWriter(shuffleId, mapId, partitioner.numPartitions());
      return mapWriter.commitAllPartitions(
        ShuffleChecksumHelper.EMPTY_CHECKSUM_VALUE).getPartitionLengths();
    } else if (spills.length == 1) {
      Optional<SingleSpillShuffleMapOutputWriter> maybeSingleFileWriter =
          shuffleExecutorComponents.createSingleFileMapOutputWriter(shuffleId, mapId);
      if (maybeSingleFileWriter.isPresent()) {
        // Here, we don't need to perform any metrics updates because the bytes written to this
        // output file would have already been counted as shuffle bytes written.
        partitionLengths = spills[0].partitionLengths;
        logger.debug("Merge shuffle spills for mapId {} with length {}", mapId,
            partitionLengths.length);
        maybeSingleFileWriter.get()
          .transferMapSpillFile(spills[0].file, partitionLengths, sorter.getChecksums());
      } else {
        partitionLengths = mergeSpillsUsingStandardWriter(spills);
      }
    } else {
      partitionLengths = mergeSpillsUsingStandardWriter(spills);
    }
    return partitionLengths;
  }
```

- **0 个 spill**：直接提交一个空的 map output，连文件都不写。
- **1 个 spill**：若后端提供 `SingleSpillShuffleMapOutputWriter`，直接把整个 spill 文件移交（`transferMapSpillFile`），零拷贝——这是 4.3.0 可插拔 shuffle 后端的新增能力。
- **多个 spill**：走 `mergeSpillsUsingStandardWriter`，按分区把各 spill 的对应区段拼起来。这里再分快慢两档：

```java
    final boolean fastMergeEnabled =
        (boolean) sparkConf.get(package$.MODULE$.SHUFFLE_UNSAFE_FAST_MERGE_ENABLE());
    final boolean fastMergeIsSupported = !compressionEnabled ||
        CompressionCodec$.MODULE$.supportsConcatenationOfSerializedStreams(compressionCodec);
    final boolean encryptionEnabled = blockManager.serializerManager().encryptionEnabled();
```

```java
      if (fastMergeEnabled && fastMergeIsSupported) {
        // Compression is disabled or we are using an IO compression codec that supports
        // decompression of concatenated compressed streams, so we can perform a fast spill merge
        // that doesn't need to interpret the spilled bytes.
        if (transferToEnabled && !encryptionEnabled) {
          logger.debug("Using transferTo-based fast merge");
          mergeSpillsWithTransferTo(spills, mapWriter);
        } else {
          logger.debug("Using fileStream-based fast merge");
          mergeSpillsWithFileStream(spills, mapWriter, null);
        }
      } else {
        logger.debug("Using slow merge");
        mergeSpillsWithFileStream(spills, mapWriter, compressionCodec);
      }
```

快合并成立的前提是「压缩关闭，或压缩编解码器支持拼接压缩流」：此时每个 spill 的分区段可以直接字节拼接，用 `transferTo` 或带缓冲的文件流搬运，全程不解压、不解释记录；否则只能走慢合并，逐条解压再压缩。加密会禁用 `transferTo` 快路径，退回带缓冲的文件流。这段就是 SortShuffleManager 类注释里「spill merge 不反序列化记录」「可拼接时直接 `transferTo`」两个优化承诺的落地处。

### Path 3: Sort ShuffleWriter

当 `mapSideCombine == true`（如 `reduceByKey`）或序列化器不支持对象重定位时，落到通用路径。它不做位级优化，直接委托 `ExternalSorter` 在 Java 对象上排序与聚合——下文 [Map 端发生了什么](?id=map-端发生了什么) 会展开这条路径的完整写入流程。

## Map 端发生了什么

```
ShuffleMapTask 执行
  → 每条记录经 partitioner 计算目标分区
  → 写入内存缓冲区（AppendOnlyMap / ExternalAppendOnlyMap，走 Tungsten 内存页）
  → 需要 map 端聚合时（reduceByKey / aggregateByKey）先本地 combine
  → 缓冲区达到阈值 → 按 (partitionId, key) 排序 → spill 到磁盘
  → task 结束时把所有 spill 文件 + 内存残留 merge 成一个 data 文件 + index 文件
```

要点：

- **有 map 端聚合（combine）的算子会大幅减少落盘与网络数据量**，这就是 `reduceByKey` 优于 `groupByKey` 的根本原因；
- spill 次数过多说明 shuffle 内存不足或分区数不合理；
- map 端输出**保留在本地磁盘**，由 BlockManager 管理，因此 executor 挂掉会丢失 shuffle 数据——这是外部 shuffle service 存在的理由。

### Source: SortShuffleWriter Delegates to ExternalSorter

`SortShuffleWriter.write` 本身不含 spill / merge 代码，全部委托 `ExternalSorter`；写出阶段用的是 4.3.0 的可插拔 `ShuffleMapOutputWriter`。

```scala
  override def write(records: Iterator[Product2[K, V]]): Unit = {
    sorter = if (dep.mapSideCombine) {
      new ExternalSorter[K, V, C](
        context, dep.aggregator, Some(dep.partitioner), dep.keyOrdering,
        dep.serializer, dep.rowBasedChecksums)
    } else {
      new ExternalSorter[K, V, V](
        context, aggregator = None, Some(dep.partitioner), ordering = None,
        dep.serializer, dep.rowBasedChecksums)
    }
    sorter.insertAll(records)
    val mapOutputWriter = shuffleExecutorComponents.createMapOutputWriter(
      dep.shuffleId, mapId, dep.partitioner.numPartitions)
    sorter.writePartitionedMapOutput(dep.shuffleId, mapId, mapOutputWriter, writeMetrics)
    partitionLengths = mapOutputWriter.commitAllPartitions(sorter.getChecksums).getPartitionLengths
    mapStatus =
      MapStatus(blockManager.shuffleServerId, partitionLengths, mapId, getAggregatedChecksumValue)
  }
```

`insertAll` 里可以看到 map 端聚合的实际位置：有 aggregator 时用 `map.changeValue((partitionId, kv._1), update)` 在内存里就地合并，没有时直接 `buffer.insert`；每条记录插入后都调 `maybeSpillCollection`，内存估算超限就 spill。

```scala
      while (records.hasNext) {
        addElementsRead()
        kv = records.next()
        val partitionId = actualPartitioner.getPartition(kv._1)
        map.changeValue((partitionId, kv._1), update)
        maybeSpillCollection(usingMap = true)
        if (rowBasedChecksums.nonEmpty) {
          rowBasedChecksums(partitionId).update(kv._1, kv._2)
        }
      }
```

写文件时分两条路：`spills.isEmpty` 时直接按分区顺序遍历内存集合写出；有 spill 文件时走 `partitionedIterator` 做多路归并。

```scala
    if (spills.isEmpty) {
      val collection = if (aggregator.isDefined) map else buffer
      val it = collection.destructiveSortedWritablePartitionedIterator(comparator)
      while (it.hasNext) {
        val partitionId = it.nextPartition()
        // ... write this partition via mapOutputWriter.getPartitionWriter(partitionId)
      }
    } else {
      for ((id, elements) <- this.partitionedIterator) {
        // ... merge-sort spilled + in-memory, write via getPartitionWriter(id)
      }
    }
```

这里的"有 map 端聚合就先本地 combine"就是 `reduceByKey` 优于 `groupByKey` 的全部机制——数据在 map 端就被压小，落盘与网络传输量同步下降。这段源码里也解释了为什么"spill 次数是最好的健康指标"：每次 spill 都是一次 `spillMemoryIteratorToDisk` 落盘 + 后续归并。

## Reduce 端发生了什么

```
ShuffleMapStage 结束 → 下游 Stage 启动
  → 每个 reduce task 向各节点的 BlockManager / ExternalShuffleService 拉取属于自己的分区
  → 边拉边聚合（或先落盘再归并排序）
  → 交给下游算子计算
```

- 拉取失败（`FetchFailedException`）会触发 **Stage 重算**：DAGScheduler 把对应 map stage 重新调度，这也是 Spark 容错的典型路径；
- 拉取端的 `spark.reducer.maxSizeInFlight` 控制并发拉取量，`spark.shuffle.io.*` 控制超时与重试；
- 启用 **External Shuffle Service** 后，shuffle 数据的生命周期与 executor 解耦，配合动态资源伸缩（executor 被回收仍能提供数据）。Spark 4.0 起默认让 shuffle service 在不再需要时删除 shuffle block（`spark.shuffle.service.removeShuffle`）。

## 分区数：最常被调错的旋钮

- `spark.sql.shuffle.partitions` 默认 **200**（SQL / DataFrame 侧），RDD 侧由 `spark.default.parallelism` 或算子参数决定；
- 太少 → 单分区数据量大、容易 OOM 与倾斜；太多 → 小文件与小任务过多，调度与 I/O 开销暴增；
- 有了 **AQE（Adaptive Query Execution，Spark 3.2 起默认开启）** 后，Spark 会按 map 输出的真实统计**合并相邻小分区**（`spark.sql.adaptive.coalescePartitions.enabled`），因此可以把初始分区数设得偏大一些，交给运行时收缩（见 [SQL](/docs/CS/Framework/Spark/SQL.md)）。

## Two Shuffle Managers (4.3.0)

经典 Spark 里全局只有一个 ShuffleManager（由 `spark.shuffle.manager` 指定，默认 `sort`）。**4.3.0 打破了这个前提**：`ShuffleManager` 被拆成两个 trait，同一个 JVM 里两个实现共存，每个 shuffle 按依赖类型路由。这是理解 [Streaming](/docs/CS/Framework/Spark/Streaming.md) Real-Time Mode 毫秒级延迟的底层机制。

### Source: Routing by Dependency Type

`SparkEnv.shuffleManagerFor` 是唯一切换点，注释明确它是一个**纯函数**——driver 在 `registerShuffle`、executor 在 `getWriter` / `getReader` 各自独立得出一致结果，无需共享路由状态。

```scala
  private[spark] def shuffleManagerFor(dependency: ShuffleDependency[_, _, _]): ShuffleManager =
    dependency match {
      case _: PipelinedShuffleDependency[_, _, _] =>
        _pipelinedShuffleManager
      case _ => _blockingShuffleManager
    }
```

旧的 `SparkEnv.shuffleManager` getter 已标 `@deprecated(..., "4.3.0")`，仅为二进制兼容保留。两个 manager 的分工写在新 trait 的注释里：

```scala
/**
 * A [[ShuffleManager]] whose output is read incrementally: a consumer stage may begin reading while
 * the producer is still running. Such a manager serves its output out-of-band and does not produce
 * block-manager-addressed blocks, so it has no [[ShuffleBlockResolver]].
 */
private[spark] trait PipelinedShuffleManager extends ShuffleManager
```

内置实现是 `StreamingShuffleManager`（基于 Netty 线协议），由新配置 `spark.shuffle.manager.incremental` 选择，默认短别名 `streaming`；普通 shuffle 仍走 `spark.shuffle.manager`。注入点也体现在 SQL 层：`ShuffleExchangeExec` 根据 `pipelined` 布尔位决定构造哪一种依赖。

```scala
    val dependency =
      if (pipelined) {
        new PipelinedShuffleDependency[Int, InternalRow, InternalRow](
          rddWithPartitionIds,
          new PartitionIdPassthrough(part.numPartitions),
          serializer,
          shuffleWriterProcessor = createShuffleWriteProcessor(writeMetrics),
          rowBasedChecksums = UnsafeRowChecksum.createUnsafeRowChecksums(checksumSize))
      } else {
        new ShuffleDependency[Int, InternalRow, InternalRow](
          rddWithPartitionIds,
          new PartitionIdPassthrough(part.numPartitions),
          serializer,
          shuffleWriterProcessor = createShuffleWriteProcessor(writeMetrics),
          rowBasedChecksums = UnsafeRowChecksum.createUnsafeRowChecksums(checksumSize),
          _checksumMismatchFullRetryEnabled = SQLConf.get.shuffleChecksumMismatchFullRetryEnabled,
          checksumMismatchQueryLevelRollbackEnabled =
            SQLConf.get.shuffleChecksumMismatchQueryLevelRollbackEnabled)
      }
```

注意 `pipelined` 分支刻意**不传**两个 checksum 重试参数——pipelined shuffle 是瞬时的、从不重算，这两个回滚机制在语义上不可达。

```dot
digraph dual_shuffle {
  rankdir=LR;
  node [shape=box, style=filled, fontcolor="#222222"];
  dep [label="ShuffleDependency\nsubtype?", fillcolor="#f7e9e4"];
  route [label="SparkEnv.shuffleManagerFor\n(pure function)", fillcolor="#e4eef7"];
  block [label="BlockingShuffleManager\nSortShuffleManager\ndata+index 文件 / MapOutputTracker", fillcolor="#c8e6c9"];
  pipe [label="PipelinedShuffleManager\nStreamingShuffleManager\nout-of-band / Netty / 独立 tracker", fillcolor="#f3e4f7", style="filled,dashed"];
  dep -> route;
  route -> block [label="普通 ShuffleDependency"];
  route -> pipe [label="PipelinedShuffleDependency"];
}
```

### Why This Shape

- 把"是否增量可读"做成依赖的**类型**而非全局配置，才能让同一个作业、同一个 JVM 里两种 shuffle 并存，且 driver 与 executor 不靠任何共享状态就达成一致。
- 增量式 manager 直接放弃 `ShuffleBlockResolver`（out-of-band 服务输出），是因为经典 shuffle 的 data/index 文件模型天然假设"先全部写完、再被读取"，与边产边读冲突。
- 代价是 pipelined 一侧的功能面更窄：push-based merge 被禁用、checksum 重试不暴露、必须 gang-scheduling 且关闭推测执行与动态分配（见 [Scheduler](/docs/CS/Framework/Spark/Scheduler.md)）。这是用功能完整性换延迟。

## Push-based Shuffle

Spark 3.2 引入（SPARK-30602）：map task 写完数据后**主动把分区数据推送**到外部 shuffle service 做合并（shuffle merge），reduce 端只需拉合并后的大块数据。收益是减少小文件与随机 I/O、提高大 shuffle 的稳定性；代价是需要部署外部 shuffle service，且更适配 YARN 这类形态。

## 常见问题与定位

| 症状 | 常见原因 | 方向 |
| ---- | ---- | ---- |
| 某个 task 特别慢 / OOM | **数据倾斜**：热点 key 集中到一个分区 | AQE 倾斜 join 处理、加盐打散、改 join 策略 |
| spill 次数巨大 | shuffle 内存不足或分区过多 | 调 `spark.memory.fraction`、分区数、开启 map 端聚合 |
| `FetchFailedException` 频发 | executor 被回收 / 网络超时 / 磁盘故障 | 开 external shuffle service、调超时、查节点健康 |
| 磁盘写满 | shuffle 数据未清理 | 检查 shuffle service 清理配置与 executor 生命周期 |
| 上游数据量远大于输出 | 缺 map 端聚合 | 用 `reduceByKey` / `aggregateByKey` 替代 `groupByKey` |

看 UI 的关键指标：Shuffle Read / Write 量、spill（memory/disk）、task 时长分布（是否长尾）。

## Links

- [RDD](/docs/CS/Framework/Spark/RDD.md)
- [Scheduler](/docs/CS/Framework/Spark/Scheduler.md)
- [Memory](/docs/CS/Framework/Spark/Memory.md)
- [SQL](/docs/CS/Framework/Spark/SQL.md)
- [Spark](/docs/CS/Framework/Spark/Spark.md)

## References

1. [Spark Docs - Shuffle Behavior / Configuration](https://spark.apache.org/docs/latest/configuration.html#shuffle-behavior)
2. [Spark Release 3.2.0（push-based shuffle SPARK-30602）](https://spark.apache.org/releases/spark-release-3-2-0.html)
3. [Spark Docs - Migration Guide: Spark Core 4.0（shuffle service 相关默认值变化）](https://spark.apache.org/docs/4.0.0/core-migration-guide.html)
4. [Spark Release 4.3.0（SPARK-58185 PipelinedShuffleDependency、SPARK-57141 StreamingShuffleManager）](https://spark.apache.org/releases/spark-release-4-3-0.html)
5. [SortShuffleManager.scala @ v4.3.0](https://github.com/apache/spark/blob/v4.3.0/core/src/main/scala/org/apache/spark/shuffle/sort/SortShuffleManager.scala)
6. [ShuffleManager.scala @ v4.3.0](https://github.com/apache/spark/blob/v4.3.0/core/src/main/scala/org/apache/spark/shuffle/ShuffleManager.scala)
7. [BypassMergeSortShuffleWriter.java @ v4.3.0](https://github.com/apache/spark/blob/v4.3.0/core/src/main/java/org/apache/spark/shuffle/sort/BypassMergeSortShuffleWriter.java)
8. [UnsafeShuffleWriter.java @ v4.3.0](https://github.com/apache/spark/blob/v4.3.0/core/src/main/java/org/apache/spark/shuffle/sort/UnsafeShuffleWriter.java)
9. [ShuffleExternalSorter.java @ v4.3.0](https://github.com/apache/spark/blob/v4.3.0/core/src/main/java/org/apache/spark/shuffle/sort/ShuffleExternalSorter.java)
10. [ShuffleInMemorySorter.java @ v4.3.0](https://github.com/apache/spark/blob/v4.3.0/core/src/main/java/org/apache/spark/shuffle/sort/ShuffleInMemorySorter.java)
11. [PackedRecordPointer.java @ v4.3.0](https://github.com/apache/spark/blob/v4.3.0/core/src/main/java/org/apache/spark/shuffle/sort/PackedRecordPointer.java)
