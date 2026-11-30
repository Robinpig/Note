# HDFS

> **NOTE:** 版本基线为 Apache Hadoop **3.5.0**，tag `rel/release-3.5.0`，peeled commit `dbcc7cd797100e6b32cd84f85b53a5193a5f9af0`，发布日期 **2026-04-02**。本文代码片段均来自该版本源码，重点分析 NameNode 元数据写路径、EditLog 持久化与 HDFS-17384 锁模型。

## Introduction

HDFS 是面向大规模数据的分布式文件系统。NameNode 管理 namespace、INode、块映射和 DataNode 状态，DataNode 负责实际数据块的存储与读写。客户端的一次元数据变更并不只是“修改一棵内存树”，而是同时经过权限检查、锁保护、EditLog 记录、持久化同步和 RPC 响应多个阶段。

理解 HDFS 写路径时，需要始终分开三个问题：

- **内存状态何时改变**：决定其他线程何时能看到这次变更。
- **EditLog 何时持久化**：决定 NameNode 崩溃后能否恢复这次变更。
- **RPC 何时返回**：决定客户端何时可以把成功响应当成已确认结果。

这三个时刻在 3.5.0 中并不重合。尤其默认开启的异步 EditLog 会把持久化交给后台线程，但通过延迟 RPC 响应维持“成功响应之前已 durable”的外部语义。

## Architecture

一个 HDFS 集群通常包含：

- **NameNode**：维护文件系统 namespace、INode 树、BlockManager、lease、quota、snapshot 和 EditLog。
- **DataNode**：存储数据块，处理客户端读写，并向 NameNode 上报心跳与块报告。
- **HDFS Client**：通过 NameNode 获取元数据和块位置，再与 DataNode 建立数据面读写 pipeline。
- **JournalNode / QuorumJournalManager**：在 HA 部署中保存 EditLog 的多数派副本，使 Active NameNode 的元数据变更在 failover 后仍可恢复。
- **Standby NameNode / Checkpointer**：回放 EditLog、生成 FsImage，并通过 checkpoint 缩短恢复时需要重放的日志。

NameNode 不承载普通文件数据流。它决定“文件存在哪里、有哪些块、副本是否健康”，DataNode 才真正读写块数据。

```dot
digraph HDFSMetadata {
  rankdir=LR;
  graph [fontname="Arial", bgcolor="white"];
  node [shape=box, style="rounded,filled", fontname="Arial", fillcolor="#F4F7FB"];
  edge [fontname="Arial", color="#52667A"];

  subgraph cluster_client {
    label="Client";
    color="#8FB3D9";
    rpc [label="ClientProtocol RPC\ncreate / mkdir / rename2 / delete"];
    retry [label="RetryCache\nclientId + callId"];
    rpc -> retry;
  }

  subgraph cluster_namenode {
    label="Active NameNode";
    color="#9FC5A8";
    lock [label="FSNamesystem lock\nGLOBAL / FS / BM"];
    mutate [label="FSDirectory + INode\nnamespace mutation"];
    edit [label="FSEditLog\ntxid + FSEditLogOp"];
    unlock [label="Release NameNode lock"];
    sync [label="logSync\nJournalSet / QJM quorum"];
    response [label="RPC response\nSUCCESS after durable"];
    lock -> mutate -> edit -> unlock -> sync -> response;
  }

  subgraph cluster_storage {
    label="Persistent Metadata";
    color="#D7B56D";
    local [label="Local EditLog\nFileChannel.force"];
    qjm [label="JournalNodes\nmajority commit"];
    image [label="FsImage + checkpoint"];
    sync -> local;
    sync -> qjm;
    qjm -> image [style=dashed];
  }

  retry -> lock;
}
```

## Metadata Model

NameNode 的元数据大致分为三组：

1. **Namespace**：目录树、INode、权限、ACL、XAttr、quota、storage policy 和 snapshot。
2. **Block 状态**：文件与块的关联、DataNode 副本位置、under-construction 状态、lease 和复制/修复任务。
3. **集群状态**：DataNode 心跳、容量、安全模式、HA 状态、delegation token 与缓存指令等。

这些状态共享 NameNode 进程，但保护它们的锁并不总是相同。3.5.0 的 HDFS-17384 首先把保护范围拆成 namespace 的 `FSLock` 和 block/DataNode 的 `BMLock`；需要同时访问两者的操作使用 `GLOBAL`。

## NameNode Write Path

### RPC Entry and RetryCache

`NameNodeRpcServer` 是客户端协议的服务端入口。以 `create` 为例，它先取得 `clientId + callId` 对应的 RetryCache 项；如果已有成功结果，直接返回缓存 payload。否则调用 `FSNamesystem.startFile`，并在 `finally` 中写入成功或失败状态：

```java
    CacheEntryWithPayload cacheEntry = getCacheEntryWithPayload(null);
    if (cacheEntry != null && cacheEntry.isSuccess()) {
      return (HdfsFileStatus) cacheEntry.getPayload();
    }

    HdfsFileStatus status = null;
    try {
      PermissionStatus perm = new PermissionStatus(getRemoteUser()
          .getShortUserName(), null, masked);
      status = namesystem.startFile(src, perm, clientName, clientMachine,
          flag.get(), createParent, replication, blockSize, supportedVersions,
          ecPolicyName, storagePolicy, cacheEntry != null);
    } finally {
      RetryCache.setState(cacheEntry, status != null, status);
    }
```

`rename2` 和 `delete` 也使用同样模式。`mkdirs` 在当前 `NameNodeRpcServer` 实现中没有这层 RetryCache 包装，因此不能把“所有写 RPC 自动去重”当成框架保证。

RetryCache 的键来自 RPC 身份，而不是路径。同一个逻辑调用重试时，`clientId + callId` 保持稳定；不同调用即使操作同一路径，也是不同缓存项。

### Create and Mkdir

`FSNamesystem.startFileInt` 展示了一次 create 的锁与持久化边界。它先获取 `FS` 写锁，完成路径解析、权限检查、安全模式检查和 INode 创建，再在 `finally` 中释放 `FS` 锁，最后调用 `logSync`：

```java
      skipSync = false; // following might generate edits
      toRemoveBlocks = new BlocksMapUpdateInfo();
      dir.writeLock();
      try {
        stat = FSDirWriteFileOp.startFile(this, iip, permissions, holder,
            clientMachine, flag, createParent, replication, blockSize, feInfo,
            toRemoveBlocks, shouldReplicate, ecPolicyName, storagePolicy,
            logRetryCache);
      } catch (IOException e) {
        skipSync = e instanceof StandbyException;
        throw e;
      } finally {
        dir.writeUnlock();
      }
    } finally {
      writeUnlock(RwLockMode.FS, "create",
          getLockReportInfoSupplier(src, null, stat));
      // There might be transactions logged while trying to recover the lease.
      // They need to be sync'ed even when an exception was thrown.
      if (!skipSync) {
        getEditLog().logSync();
        if (toRemoveBlocks != null) {
          blockManager.addBLocksToMarkedDeleteQueue(
              toRemoveBlocks.getToDeleteList());
        }
      }
    }
```

真正的 INode 插入发生在 `FSDirWriteFileOp.startFile` 中。新文件先进入 namespace、获得 lease，随后写入 `OP_ADD` 对应的 EditLog：

```java
    fsn.checkFsObjectLimit();
    INodeFile newNode = null;
    INodesInPath parent =
        FSDirMkdirOp.createAncestorDirectories(fsd, iip, permissions);
    if (parent != null) {
      iip = addFile(fsd, parent, iip.getLastLocalName(), permissions,
          replication, blockSize, holder, clientMachine, shouldReplicate,
          ecPolicyName, storagePolicy);
      newNode = iip != null ? iip.getLastINode().asFile() : null;
    }
    if (newNode == null) {
      throw new IOException("Unable to add " + src +  " to namespace");
    }
    fsn.leaseManager.addLease(
        newNode.getFileUnderConstructionFeature().getClientName(),
        newNode.getId());
    if (feInfo != null) {
      FSDirEncryptionZoneOp.setFileEncryptionInfo(fsd, iip, feInfo,
          XAttrSetFlag.CREATE);
    }
    setNewINodeStoragePolicy(fsd.getBlockManager(), iip, isLazyPersist);
    fsd.getEditLog().logOpenFile(src, newNode, overwrite, logRetryEntry);
```

`mkdirs` 的顺序相同：`FSNamesystem.mkdirs` 获取 `FS` 写锁，`FSDirMkdirOp.createSingleDirectory` 先插入目录 INode，再写 `OP_MKDIR`，返回后释放锁并同步日志：

```java
  private static INodesInPath createSingleDirectory(FSDirectory fsd,
      INodesInPath existing, byte[] localName, PermissionStatus perm)
      throws IOException {
    assert fsd.hasWriteLock();
    existing = unprotectedMkdir(fsd, fsd.allocateNewInodeId(), existing,
        localName, perm, null, now());
    if (existing == null) {
      return null;
    }

    final INode newNode = existing.getLastINode();
    // Directory creation also count towards FilesCreated
    // to match count of FilesDeleted metric.
    NameNode.getNameNodeMetrics().incrFilesCreated();

    String cur = existing.getPath();
    fsd.getEditLog().logMkDir(cur, newNode);
    if (NameNode.stateChangeLog.isDebugEnabled()) {
      NameNode.stateChangeLog.debug("mkdirs: created directory " + cur);
    }
    return existing;
  }
```

### Rename and Delete

客户端常用的 `rename2` 路径使用 `GLOBAL` 写锁，因为 rename 可能同时改变 namespace 和块回收集合。`FSDirRenameOp.renameTo` 在锁内完成树结构修改，然后写 `OP_RENAME`：

```java
    final long mtime = Time.now();
    fsd.writeLock();
    final RenameResult result;
    try {
      result = unprotectedRenameTo(fsd, srcIIP, dstIIP, mtime,
          collectedBlocks, options);
      if (result.filesDeleted) {
        FSDirDeleteOp.incrDeletedFileCount(1);
      }
    } finally {
      fsd.writeUnlock();
    }
    fsd.getEditLog().logRename(
        srcIIP.getPath(), dstIIP.getPath(), mtime, logRetryCache, options);
    return result;
```

`delete` 同样使用 `GLOBAL` 写锁。它先从 namespace 摘除目标，再写 `OP_DELETE`，随后清理 lease、INode 映射和块状态：

```java
    long mtime = now();
    // Unlink the target directory from directory tree
    long filesRemoved = delete(
        fsd, iip, collectedBlocks, removedINodes, removedUCFiles, mtime);
    if (filesRemoved < 0) {
      return null;
    }
    fsd.getEditLog().logDelete(iip.getPath(), mtime, logRetryCache);
    incrDeletedFileCount(filesRemoved);

    fsn.removeLeasesAndINodes(removedUCFiles, removedINodes, true);
```

`FSNamesystem.delete` 在释放 `GLOBAL` 锁后调用 `logSync`，再把待删除块加入 BlockManager 队列。也就是说，**块的实际删除是后续异步过程**，不等同于 RPC 删除 namespace 的瞬间。

### Mutation Before Sync

这些方法的共同顺序是：

1. 获取 NameNode 锁。
2. 修改内存 namespace / INode / block 状态。
3. 创建 EditLog op，分配 txid 并写入日志缓冲。
4. 释放 NameNode 锁。
5. 调用 `logSync`：同步模式等待本次 edit 达到 durable；异步模式由后台 sync 接管持久化并延迟响应。
6. 返回或延迟发送 RPC 响应。

因此，持锁期间保护的是内存状态的一致性，而不是等待磁盘 quorum。日志同步在锁外进行，让其他线程可以继续修改内存并写入后续 edit；`FSEditLog` 再通过双缓冲和批量 sync 吸收并发。

## Fine-Grained Locking

### HDFS-17384 Stage 1

3.5.0 源码中的 `NamenodeFGL.md` 把细粒度锁分成三个阶段：

- **Stage 1 / HDFS-17384**：全局锁拆成 `FSLock` 与 `BMLock`。
- **Stage 2 / HDFS-17385**：把全局 `FSLock` 拆成 full-path lock。
- **Stage 3 / HDFS-17386**：把全局 `BMLock` 拆成 full-path lock 与 DN lock。

截至 3.5.0，生产源码只落地 Stage 1。没有 `INodeLockPool`、`DNLockPool`、`LOCK_PARENT` 或 `LOCK_ANCESTOR` 的实现。设计文档中的完整路径锁是路线图，不是当前运行时能力。

### Default Still Global

锁模型由 `dfs.namenode.lock.model.provider.class` 选择，默认仍是 `GlobalFSNamesystemLock`：

```java
  public static final String  DFS_NAMENODE_LOCK_MODEL_PROVIDER_KEY =
      "dfs.namenode.lock.model.provider.class";
  public static final Class<? extends FSNLockManager>  DFS_NAMENODE_LOCK_MODEL_PROVIDER_DEFAULT =
      GlobalFSNamesystemLock.class;
```

`GlobalFSNamesystemLock` 忽略传入的 `RwLockMode`，所有模式都映射到同一把锁：

```java
public class GlobalFSNamesystemLock implements FSNLockManager {

  private final FSNamesystemLock lock;

  public GlobalFSNamesystemLock(Configuration conf, MutableRatesWithAggregation aggregation) {
    this.lock = new FSNamesystemLock(conf, "FSN", aggregation);
  }

  @Override
  public void readLock(RwLockMode lockMode) {
    this.lock.readLock();
  }

  public void readLockInterruptibly(RwLockMode lockMode) throws InterruptedException  {
    this.lock.readLockInterruptibly();
  }

  @Override
  public void readUnlock(RwLockMode lockMode, String opName) {
    this.lock.readUnlock(opName);
  }

  public void readUnlock(RwLockMode lockMode, String opName,
      Supplier<String> lockReportInfoSupplier) {
    this.lock.readUnlock(opName, lockReportInfoSupplier);
  }

  @Override
  public void writeLock(RwLockMode lockMode) {
    this.lock.writeLock();
  }

  @Override
  public void writeUnlock(RwLockMode lockMode, String opName) {
    this.lock.writeUnlock(opName);
  }
```

所以，仅把代码中的 `RwLockMode.FS` 理解成“已经使用细粒度 namespace 锁”是不准确的。默认 provider 下，它仍然竞争同一把全局锁。

### FS and BM Split

配置 `FineGrainedFSNamesystemLock` 后，`FS` 与 `BM` 成为两把独立的 `ReentrantReadWriteLock`。`GLOBAL` 按固定顺序先拿 FS、再拿 BM，释放时顺序相反：

```java
  @Override
  public void writeLock(RwLockMode lockMode) {
    if (lockMode.equals(RwLockMode.GLOBAL)) {
      this.fsLock.writeLock();
      this.bmLock.writeLock();
    } else if (lockMode.equals(RwLockMode.FS)) {
      this.fsLock.writeLock();
    } else if (lockMode.equals(RwLockMode.BM)) {
      this.bmLock.writeLock();
    }
  }

  @Override
  public void writeUnlock(RwLockMode lockMode, String opName) {
    if (lockMode.equals(RwLockMode.GLOBAL)) {
      this.bmLock.writeUnlock(opName);
      this.fsLock.writeUnlock(opName);
    } else if (lockMode.equals(RwLockMode.FS)) {
      this.fsLock.writeUnlock(opName);
    } else if (lockMode.equals(RwLockMode.BM)) {
      this.bmLock.writeUnlock(opName);
    }
  }
```

这个顺序也是死锁预防的一部分：所有组合都遵循 `FS -> BM`，不会出现 BM 已持有后再等待 FS 的路径。

### FSDirectory Lock Placeholders

`FSDirectory.readLock/writeLock/readUnlock/writeUnlock` 在 3.5.0 中不再获取或释放真实锁，只断言当前线程已经持有 `FSNamesystem` 的 FS 锁：

```java
  /**
   * The directory lock dirLock provided redundant locking.
   * It has been used whenever namesystem.fsLock was used.
   * dirLock is now removed and utility methods to acquire and release dirLock
   * remain as placeholders only
   */
  void readLock() {
    assert namesystem.hasReadLock(RwLockMode.FS) :
        "Should hold read lock of namesystem FSLock";
  }

  void readUnlock() {
    assert namesystem.hasReadLock(RwLockMode.FS) :
        "Should hold read lock of namesystem FSLock";
  }

  void writeLock() {
    assert namesystem.hasWriteLock(RwLockMode.FS) :
        "Should hold write lock of namesystem FSLock";
  }

  void writeUnlock() {
    assert namesystem.hasWriteLock(RwLockMode.FS) :
        "Should hold write lock of namesystem FSLock";
  }
```

因此 `dir.writeUnlock()` 不会释放 `FSLock`；真正的释放仍由 `FSNamesystem.writeUnlock(...)` 完成。这个占位方法主要用于保留调用形状和调试断言。

### Operation Lock Matrix

| 操作 | 3.5.0 锁模式 | 说明 |
| --- | --- | --- |
| `create` | `FS` | namespace 创建；overwrite 分支会嵌套 `BM` |
| `mkdirs` | `FS` | 创建目录及缺失祖先目录 |
| `createSnapshot` | `FS` | snapshot 元数据变更 |
| `rename2` | `GLOBAL` | 同时处理 namespace 与块回收 |
| `delete` | `GLOBAL` | namespace、lease、INode 与块状态一起变更 |
| `addBlock` / `completeFile` | `GLOBAL` | 文件与块状态强耦合 |
| `saveNamespace` / Active 服务启停 | `GLOBAL` | 需要阻塞整个 NameNode 状态机 |
| 纯 block/DataNode 操作 | `BM` 或 `GLOBAL` | 取决于具体操作是否触碰 namespace |

Stage 1 的收益不是“不同目录可以并发写”，而是“namespace 操作与 block/DataNode 操作可以按锁域隔离”。`FS` 本身仍是一把覆盖整个 namespace 的粗粒度锁。

## Edit Log and Durability

### Transaction IDs and Buffering

`FSEditLog` 为每个 edit 分配单调递增的 txid。`logEdit` 在 monitor 内开始事务、写入 edit stream，并根据缓冲策略决定是否触发自动 sync：

```java
  void logEdit(final FSEditLogOp op) {
    boolean needsSync = false;
    synchronized (this) {
      assert isOpenForWrite() :
        "bad state: " + state;

      // wait if an automatic sync is scheduled
      waitIfAutoSyncScheduled();

      beginTransaction(op);
      // check if it is time to schedule an automatic sync
      needsSync = doEditTransaction(op);
      if (needsSync) {
        isAutoSyncScheduled = true;
      }
    }

    // Sync the log if an automatic sync is required.
    if (needsSync) {
      logSync();
    }
  }

  synchronized boolean doEditTransaction(final FSEditLogOp op) {
    LOG.debug("doEditTx() op={} txid={}", op, txid);
    assert op.hasTransactionId() :
      "Transaction id is not set for " + op + " EditLog.txId=" + txid;

    long start = monotonicNow();
    try {
      editLogStream.write(op);
    } catch (IOException ex) {
      // All journals failed, it is handled in logSync.
    } finally {
      op.reset();
    }
    endTransaction(start);
    return shouldForceSync();
  }
```

`txid` 表示已经写入日志缓冲的事务，`synctxid` 表示已经完成持久化的事务。二者之间的差值就是尚未 durable 的 edit 数量。

### Sync and Batching

`logSync` 使用线程本地 txid，只保证当前线程的 edit 被同步；其他线程的 edit 可能被同一次 flush 一起提交。同步分为三步：交换双缓冲、在 monitor 外 flush、重新获取 monitor 推进 `synctxid`：

```java
          // now, this thread will do the sync.  track if other edits were
          // included in the sync - ie. batched.  if this is the only edit
          // synced then the batched count is 0
          lastJournalledTxId = editLogStream.getLastJournalledTxId();
          LOG.debug("logSync(tx) synctxid={} lastJournalledTxId={} mytxid={}",
              synctxid, lastJournalledTxId, mytxid);
          assert lastJournalledTxId <= txid : "lastJournalledTxId exceeds txid";
          // The stream has already been flushed, or there are no active streams
          // We still try to flush up to mytxid
          if(lastJournalledTxId <= synctxid) {
            lastJournalledTxId = mytxid;
          }
          editsBatchedInSync = lastJournalledTxId - synctxid - 1;
          isSyncRunning = true;
          sync = true;

          // swap buffers
          try {
            if (journalSet.isEmpty()) {
              throw new IOException("No journals available to flush");
            }
            editLogStream.setReadyToFlush();
          } catch (IOException e) {
            final String msg =
                "Could not sync enough journals to persistent storage " +
                "due to " + e.getMessage() + ". " +
                "Unsynced transactions: " + (txid - synctxid);
            LOG.error(msg, new Exception());
            synchronized(journalSetLock) {
              IOUtils.cleanupWithLogger(LOG, journalSet);
            }
            terminate(1, msg);
          }
```

`flush` 在 monitor 外执行。持久化失败时，`FSEditLog` 通常终止 NameNode 进程，而不是把失败当成普通业务异常返回给客户端。这是元数据一致性边界：不能继续在可能无法恢复的状态上接受写请求。

### Journals and QJM

`JournalSet` 把一次 write/flush 扇出到所有 active journal。required journal 失败会 abort 全部 journal 并终止 NameNode；非 required journal 失败会被禁用；如果剩余 journal 低于最低冗余数量，则抛出 `IOException`：

```java
  private void mapJournalsAndReportErrors(
      JournalClosure closure, String status) throws IOException{

    List<JournalAndStream> badJAS = Lists.newLinkedList();
    for (JournalAndStream jas : journals) {
      try {
        closure.apply(jas);
      } catch (Throwable t) {
        if (jas.isRequired()) {
          final String msg = "Error: " + status + " failed for required journal ("
            + jas + ")";
          LOG.error(msg, t);
          // If we fail on *any* of the required journals, then we must not
          // continue on any of the other journals. Abort them to ensure that
          // retry behavior doesn't allow them to keep going in any way.
          abortAllJournals();
          // the current policy is to shutdown the NN on errors to shared edits
          // dir. There are many code paths to shared edits failures - syncs,
          // roll of edits etc. All of them go through this common function
          // where the isRequired() check is made. Applying exit policy here
          // to catch all code paths.
          terminate(1, msg);
        } else {
          LOG.error("Error: " + status + " failed for (journal " + jas + ")", t);
          badJAS.add(jas);
        }
      }
    }
    disableAndReportErrorOnJournals(badJAS);
    if (!NameNodeResourcePolicy.areResourcesAvailable(journals,
        minimumRedundantJournals)) {
      String message = status + " failed for too many journals";
      LOG.error("Error: " + message);
      throw new IOException(message);
    }
  }
```

QJM 的写路径向所有 JournalNode 发送 edit，并等待多数派成功：

```java
  <V> Map<AsyncLogger, V> waitForWriteQuorum(QuorumCall<AsyncLogger, V> q,
      int timeoutMs, String operationName) throws IOException {
    int majority = getMajoritySize();
    try {
      q.waitFor(
          loggers.size(), // either all respond
          majority, // or we get a majority successes
          majority, // or we get a majority failures,
          timeoutMs, operationName);
    } catch (InterruptedException e) {
      Thread.currentThread().interrupt();
      throw new IOException("Interrupted waiting " + timeoutMs + "ms for a " +
          "quorum of nodes to respond.");
    } catch (TimeoutException e) {
      throw new IOException("Timed out waiting " + timeoutMs + "ms for a " +
          "quorum of nodes to respond.");
    }

    if (q.countSuccesses() < majority) {
      q.rethrowException("Got too many exceptions to achieve quorum size " +
          getMajorityString());
    }

    return q.getResults();
  }

  /**
   * @return the number of nodes which are required to obtain a quorum.
   */
  int getMajoritySize() {
    return loggers.size() / 2 + 1;
  }
```

本地 EditLog 则在 flush 时通过 `FileChannel.force(false)` 强制持久化数据；QJM 通过 JournalNode 多数派确认。两者共同决定 Active NameNode 的 edit 是否已经满足 HA 持久化要求。

### Async Edit Logging

3.5.0 默认开启异步 EditLog：

```java
  public static final String  DFS_NAMENODE_EDITS_ASYNC_LOGGING =
      "dfs.namenode.edits.asynclogging";
  public static final boolean DFS_NAMENODE_EDITS_ASYNC_LOGGING_DEFAULT = true;
  public static final String
      DFS_NAMENODE_EDITS_ASYNC_LOGGING_PENDING_QUEUE_SIZE =
      "dfs.namenode.edits.asynclogging.pending.queue.size";
  public static final int
      DFS_NAMENODE_EDITS_ASYNC_LOGGING_PENDING_QUEUE_SIZE_DEFAULT = 4096;
```

`FSEditLogAsync` 把 edit 放入后台队列。RPC 线程调用 `logSync` 时，`RpcEdit.logSyncWait` 是空操作，但构造函数已经调用 `call.postponeResponse()`；后台 sync 完成后才发送响应：

```java
  // the calling rpc thread will return immediately from logSync but the
  // rpc response will not be sent until the edit is durable.
  private static class RpcEdit extends Edit {
    private final Server.Call call;

    RpcEdit(FSEditLog log, FSEditLogOp op, Server.Call call) {
      super(log, op);
      this.call = call;
      call.postponeResponse();
    }

    @Override
    public void logSyncWait() {
      // logSync is a no-op to immediately free up rpc handlers.  the
      // response is sent when the sync thread calls syncNotify.
    }

    @Override
    public void logSyncNotify(RuntimeException syncEx) {
      try {
        if (syncEx == null) {
          call.sendResponse();
        } else {
          call.abortResponse(syncEx);
        }
      } catch (Exception e) {} // don't care if not sent.
    }
```

所以“异步 EditLog”不等于“提前返回成功”。它延迟的是 RPC 线程的等待和响应发送，不是持久化确认本身。同步模式下，RPC 线程直接等待 sync；异步模式下，后台线程等待 durable 后释放响应。

## RetryCache and Crash Recovery

### Cache Semantics

RetryCache 用 `clientId + callId` 标识逻辑调用。重复请求到达时：

- 如果缓存项不存在，创建 `INPROGRESS` 项并执行。
- 如果原请求仍在执行，等待它完成。
- 如果原请求成功，返回缓存结果。
- 如果原请求失败，把缓存项重新置为 `INPROGRESS`，由当前请求继续执行。

核心等待逻辑如下：

```java
    // Wait for in progress request to complete
    synchronized (mapEntry) {
      while (mapEntry.state == CacheEntry.INPROGRESS) {
        try {
          mapEntry.wait();
        } catch (InterruptedException ie) {
          // Restore the interrupted status
          Thread.currentThread().interrupt();
        }
      }
      // Previous request has failed, the expectation is that it will be
      // retried again.
      if (mapEntry.state != CacheEntry.SUCCESS) {
        mapEntry.state = CacheEntry.INPROGRESS;
      }
    }
    return mapEntry;
```

NameNode 默认启用 RetryCache，默认过期时间为 10 分钟。它是有限容量、有限生命周期的去重缓存，不是永久事务日志。

### Rebuilding from EditLog

对于需要去重的非幂等操作，EditLog op 会携带 RPC id。`FSEditLogLoader` 在重放时重建 RetryCache。例如 create 重放后会恢复 `HdfsFileStatus` payload：

```java
        // add the op into retry cache if necessary
        if (toAddRetryCache) {
          HdfsFileStatus stat =
              FSDirStatAndListingOp.createFileStatusForEditLog(fsDir, iip);
          fsNamesys.addCacheEntryWithPayload(addCloseOp.rpcClientId,
              addCloseOp.rpcCallId, stat);
        }
```

rename 和 delete 重放时也会恢复对应的成功缓存项：

```java
    case OP_DELETE: {
      DeleteOp deleteOp = (DeleteOp)op;
      final String src = renameReservedPathsOnUpgrade(
          deleteOp.path, logVersion);
      final INodesInPath iip = fsDir.getINodesInPath(src, DirOp.WRITE_LINK);
      FSDirDeleteOp.deleteForEditLog(fsDir, iip, deleteOp.timestamp);

      if (toAddRetryCache) {
        fsNamesys.addCacheEntry(deleteOp.rpcClientId, deleteOp.rpcCallId);
      }
      break;
    }
```

因此 crash recovery 同时恢复两样东西：namespace 状态，以及“哪些逻辑调用已经成功”的去重信息。

### Failure Windows

可以把一次写 RPC 的失败窗口分成三类：

1. **edit durable 前崩溃**：恢复后没有这次变更，也没有成功缓存项；客户端重试会重新执行。
2. **edit durable 后、响应丢失**：恢复后 namespace 已包含变更，RetryCache 已重建；客户端重试返回旧结果，不重复执行。
3. **缓存过期或淘汰后的迟到重试**：缓存无法识别旧调用，业务可能再次执行；这也是 RetryCache 不能提供无限期 exactly-once 的原因。

异步 EditLog 还有一个容易忽略的细节：RPC 线程在 `logSync` 返回后就把 RetryCache 标为 `SUCCESS`，而真正的持久化由后台线程完成。若同一逻辑调用的重试在此期间命中成功缓存，它会走快速返回路径，不创建新的 `RpcEdit`。因此，RetryCache 的“执行成功”与“当前 edit 已 durable”是两个不同状态，分析极端超时与重试重叠时必须一起考虑。这里描述的是源码可见的响应时序窗口；它能否被特定客户端重试策略触发，还需要结合实际调用时序验证，不能仅凭代码路径就判定为已确认的生产缺陷。

## Snapshots and Checkpoints

### Snapshot Safety

snapshot 不是简单复制整棵目录树，而是通过 copy-on-write 和 `INodeReference.WithName` 保留被修改或删除的旧 INode。delete 在摘除当前 namespace 节点前，先记录 snapshot modification：

```java
    // record modification
    final int latestSnapshot = iip.getLatestSnapshotId();
    targetNode.recordModification(latestSnapshot);

    // Remove the node from the namespace
    long removed = fsd.removeLastINode(iip);
    if (removed == -1) {
      return false;
    }

    // set the parent's modification time
    final INodeDirectory parent = targetNode.getParent();
    parent.updateModificationTime(mtime, latestSnapshot);

    // collect block and update quota
    if (!targetNode.isInLatestSnapshot(latestSnapshot)) {
      targetNode.destroyAndCollectBlocks(reclaimContext);
    } else {
      targetNode.cleanSubtree(reclaimContext, CURRENT_STATE_ID, latestSnapshot);
    }
```

这意味着删除当前路径不一定立即销毁底层 INode 和块；只要快照仍引用它们，数据就必须保留。snapshot 相关操作仍使用 `FS` 写锁，没有单独的细粒度 snapshot 锁。

### Checkpoint

Checkpoint 把 FsImage 与 EditLog 合并成新的元数据镜像，缩短恢复时间。3.5.0 的 `Checkpointer` 明确说明 checkpoint 是周期性的，由时间或 edit 数量触发：

```java
/**
 * The Checkpointer is responsible for supporting periodic checkpoints
 * of the HDFS metadata.
 *
 * The Checkpointer is a daemon that periodically wakes up
 * up (determined by the schedule specified in the configuration),
 * triggers a periodic checkpoint and then goes back to sleep.
 *
 * The start of a checkpoint is triggered by one of the two factors:
 * (1) time or (2) the size of the edits file.
 */
class Checkpointer extends Daemon {
```

旧资料中“checkpoint 只在 NameNode 启动时发生”已经过时。EditLog 也不再只保存在本机：`FSEditLog.initJournals` 会根据 URI scheme 创建 `FileJournalManager` 或 QJM/plugin journal manager。

## Replication and Data Plane

NameNode 的元数据写路径决定文件、块和副本状态，但数据可靠性还依赖 DataNode 数据面：

- 文件被切成 block，每个 block 有多个副本。
- DataNode 通过心跳和块报告更新 NameNode 眼中的副本布局。
- 客户端写入时建立 DataNode pipeline，逐级确认 ack。
- NameNode 根据副本不足、节点故障或负载情况触发复制、纠删码重建或下线处理。

本篇不展开 pipeline/packet/ack 的完整恢复算法；那是 HDFS 数据面专题的范围。这里需要记住的边界是：**NameNode RPC 成功只确认元数据状态，不确认所有数据块已经写完或副本已经达到目标数量。**

## Why This Shape

- **内存变更与持久化同步分离**：先在锁内完成状态转换并记录 edit，再在锁外 sync，避免磁盘延迟直接扩大全局锁临界区；双缓冲和批量 sync 同时保留并发吞吐。
- **FSLock 与 BMLock 分离**：namespace 与 block/DataNode 状态有不同并发特征，先拆锁域可以为后续路径级锁打基础，同时避免一次改完所有保护模型。
- **GLOBAL 保留给强耦合操作**：rename、delete、addBlock、completeFile 等会同时修改多个状态域，强行拆开反而容易破坏原子性；低频管理操作也需要阻塞整个状态机。
- **EditLog 同时承载恢复与去重信息**：把 txid 与 RPC id 写入同一日志，使 crash recovery 能同时重建 namespace 和 RetryCache，而不是依赖另一个可能不一致的存储。
- **异步日志与延迟响应组合**：后台 sync 释放 RPC Handler，`postponeResponse` 又把成功响应推迟到 durable 之后，兼顾吞吐与外部持久化语义。

## Falsification Notes

- **“HDFS-17384 已实现目录/INode/全路径锁”错误。** 3.5.0 只完成 Stage 1，即 `FSLock` 与 `BMLock` 拆分；full-path lock 和 DN lock 属于 HDFS-17385/17386。
- **“默认部署已经使用细粒度锁”错误。** 默认 provider 仍是 `GlobalFSNamesystemLock`，所有 `RwLockMode` 都映射到同一把锁。
- **“FSDirectory 的 `dirLock` 提供额外互斥”过时。** 3.5.0 已删除真实 `dirLock`，保留的方法只做断言。
- **“NameNode 持全局锁等待 EditLog 落盘”不准确。** 典型写路径先修改内存并记录 edit，释放 NameNode 锁后再 sync。
- **“异步 Edit Log 会提前返回成功”错误。** `RpcEdit` 会 postpone response，后台 durable 后才发送成功响应。
- **“RPC 成功就是 exactly-once”错误。** 正确性依赖操作语义、RetryCache、EditLog 重放、缓存生命周期和 crash 边界。
- **“EditLog 只能写本机、checkpoint 只在启动时发生”过时。** 3.5.0 支持 QJM/shared journal，并由 Checkpointer/StandbyCheckpointer 周期性触发 checkpoint。
- **“HDFS 不支持 quota、hard link 或 snapshot”过时。** 当前源码包含 quota、snapshot、ACL、XAttr、Erasure Coding 与 Router Federation 等能力。

## Links

- [Hadoop](/docs/CS/Framework/Hadoop/Hadoop.md)
- [Common RPC](/docs/CS/Framework/Hadoop/RPC.md)
- [YARN](/docs/CS/Framework/Hadoop/Yarn.md)
- [MapReduce](/docs/CS/Framework/Hadoop/MapReduce.md)
- [GFS](/docs/CS/Distributed/GFS.md)

## References

All source links are pinned to commit `dbcc7cd797100e6b32cd84f85b53a5193a5f9af0`.

- [NameNodeRpcServer.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/NameNodeRpcServer.java)
- [FSNamesystem.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/FSNamesystem.java)
- [FSDirectory.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/FSDirectory.java)
- [FSDirWriteFileOp.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/FSDirWriteFileOp.java)
- [FSDirMkdirOp.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/FSDirMkdirOp.java)
- [FSDirRenameOp.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/FSDirRenameOp.java)
- [FSDirDeleteOp.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/FSDirDeleteOp.java)
- [FineGrainedFSNamesystemLock.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/fgl/FineGrainedFSNamesystemLock.java)
- [GlobalFSNamesystemLock.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/fgl/GlobalFSNamesystemLock.java)
- [FSNamesystemLock.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/FSNamesystemLock.java)
- [FSEditLog.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/FSEditLog.java)
- [FSEditLogAsync.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/FSEditLogAsync.java)
- [FSEditLogLoader.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/FSEditLogLoader.java)
- [JournalSet.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/JournalSet.java)
- [EditLogOutputStream.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/EditLogOutputStream.java)
- [EditLogFileOutputStream.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/EditLogFileOutputStream.java)
- [AsyncLoggerSet.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/qjournal/client/AsyncLoggerSet.java)
- [QuorumOutputStream.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/qjournal/client/QuorumOutputStream.java)
- [RetryCache.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/ipc/RetryCache.java)
- [Checkpointer.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/Checkpointer.java)
- [Namenode Fine-grained Locking](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/site/markdown/NamenodeFGL.md)
- [HDFS-17384](https://issues.apache.org/jira/browse/HDFS-17384)
- [HDFS Design](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html)
