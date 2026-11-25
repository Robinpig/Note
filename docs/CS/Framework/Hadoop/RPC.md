# RPC

> **NOTE:** 版本基线为 Apache Hadoop **3.5.0**，tag `rel/release-3.5.0`，peeled commit `dbcc7cd797100e6b32cd84f85b53a5193a5f9af0`，发布日期 **2026-04-02**。本文代码片段均来自该版本源码，重点分析 `hadoop-common` 的 Protobuf RPC 路径。

## Introduction

Hadoop RPC 不是“一个接口对应一个阻塞 socket”的简单模型。它把一次远程调用拆成多个独立边界：

- **协议边界**：Java 接口、Protobuf 请求/响应、协议名和版本。
- **连接边界**：同一 `ConnectionId` 复用一条 TCP 连接，多个调用共享读写线程。
- **执行边界**：服务端读取线程、调用队列、Handler 线程和业务实现彼此分离。
- **失败边界**：连接失败、调用失败、`ERROR`、`FATAL`、重试和 failover 有不同语义。
- **安全边界**：连接级 SASL 认证与调用级 UGI 授权上下文分开。
- **正确性边界**：RPC 传输本身不承诺 exactly-once；非幂等操作依赖协议层语义和服务端 RetryCache。

```dot
digraph HadoopRPC {
  rankdir=LR;
  graph [fontname="Arial", bgcolor="white"];
  node [shape=box, style="rounded,filled", fontname="Arial", fillcolor="#F4F7FB"];
  edge [fontname="Arial", color="#52667A"];

  subgraph cluster_client {
    label="Client";
    color="#8FB3D9";
    proxy [label="Protocol Proxy\nProtobufRpcEngine2.Invoker"];
    retry [label="RetryInvocationHandler\nRetryPolicy / FailoverProxyProvider"];
    client [label="Client.call\nCall + CompletableFuture"];
    connection [label="ConnectionId / Connection\nmultiplexed socket"];
    proxy -> retry -> client -> connection;
  }

  subgraph cluster_transport {
    label="Wire";
    color="#B8C7D9";
    request [label="length + RpcRequestHeader\n+ Protobuf payload"];
    response [label="RpcResponseHeader\ncallId + status + payload"];
    connection -> request -> response [dir=both];
  }

  subgraph cluster_server {
    label="Server";
    color="#9FC5A8";
    reader [label="Connection reader\ndecode + authenticate"];
    queue [label="CallQueueManager\nqueue + scheduler"];
    handler [label="Handler\nremoteUser.doAs(call)"];
    invoker [label="ProtoBufRpcInvoker\nprotocol/version/method dispatch"];
    service [label="BlockingService\nbusiness implementation"];
    reader -> queue -> handler -> invoker -> service;
  }

  response -> reader;
  service -> response [label="SUCCESS / ERROR / deferred", style=dashed];

  subgraph cluster_safety {
    label="Failure and Security";
    color="#D7B56D";
    retrycache [label="RetryCache\nclientId + callId"];
    sasl [label="SASL\nKerberos / Token / Simple"];
    ugi [label="UGI / Authorization\ncaller identity"];
    retry -> retrycache [style=dashed];
    connection -> sasl [style=dashed];
    handler -> ugi [style=dashed];
  }
}
```

## Proxy Construction and Method Dispatch

### Protocol Engine Selection

`RPC.getProtocolProxy` 是代理工厂入口。安全开启时，它先初始化 SASL 服务端工厂，再按协议选择 `RpcEngine`：

```java
static synchronized RpcEngine getProtocolEngine(Class<?> protocol,
    Configuration conf) {
  RpcEngine engine = PROTOCOL_ENGINES.get(protocol);
  if (engine == null) {
    Class<?> impl = conf.getClass(ENGINE_PROP+"."+protocol.getName(),
                                  WritableRpcEngine.class);
    engine = (RpcEngine)ReflectionUtils.newInstance(impl, conf);
    PROTOCOL_ENGINES.put(protocol, engine);
  }
  return engine;
}
```

```java
if (UserGroupInformation.isSecurityEnabled()) {
  SaslRpcServer.init(conf);
}
return getProtocolEngine(protocol, conf).getProxy(
    protocol, clientVersion, connId, conf, factory, alignmentContext);
```

这里有两个容易误读的点：

1. `WritableRpcEngine` 只是未配置协议引擎时的兜底，不代表 HDFS/YARN 的所有 RPC 都走 Writable。
2. 引擎按协议类缓存；HDFS 等 Protobuf 协议会配置 `ProtobufRpcEngine` 或 `ProtobufRpcEngine2`。

### Protobuf Proxy

`ProtobufRpcEngine2` 创建 Java 动态代理，并把方法调用交给内部 `Invoker`。请求头保存方法名、协议名和客户端协议版本：

```java
private RequestHeaderProto constructRpcRequestHeader(Method method) {
  RequestHeaderProto.Builder builder = RequestHeaderProto
      .newBuilder();
  builder.setMethodName(method.getName());

  // For protobuf, {@code protocol} used when creating client side proxy is
  // the interface extending BlockingInterface, which has the annotations
  // such as ProtocolName etc.
  //
  // Using Method.getDeclaringClass(), as in WritableEngine to get at
  // the protocol interface will return BlockingInterface, from where
  // the annotation ProtocolName and Version cannot be
  // obtained.
  //
  // Hence we simply use the protocol class used to create the proxy.
  // For PB this may limit the use of mixins on client side.
  builder.setDeclaringClassProtocolName(protocolName);
  builder.setClientProtocolVersion(clientProtocolVersion);
  return builder.build();
}
```

随后请求体被包装为 `RpcProtobufRequest`，进入统一的 `Client.call`：

```java
val = (RpcWritable.Buffer) client.call(RPC.RpcKind.RPC_PROTOCOL_BUFFER,
    constructRpcRequest(method, theRequest), remoteId,
    fallbackToSimpleAuth, alignmentContext);
```

代理创建本身不建立业务调用；真正的 socket 连接在首次获取 `Connection` 时懒初始化。

## Client Connection and Wire Protocol

### One Logical Call

`Client.call` 为每次调用创建 `Client.Call`，获取或复用连接，发送请求，然后根据当前线程模式等待结果或返回异步句柄：

```java
Writable call(RPC.RpcKind rpcKind, Writable rpcRequest,
    ConnectionId remoteId, int serviceClass,
    AtomicBoolean fallbackToSimpleAuth, AlignmentContext alignmentContext)
    throws IOException {
  final Call call = createCall(rpcKind, rpcRequest);
  call.setAlignmentContext(alignmentContext);
  final Connection connection = getConnection(remoteId, call, serviceClass,
      fallbackToSimpleAuth);

  try {
    checkAsyncCall();
    try {
      connection.sendRpcRequest(call);                 // send the rpc request
    } catch (RejectedExecutionException e) {
      throw new IOException("connection has been closed", e);
    } catch (InterruptedException ie) {
      Thread.currentThread().interrupt();
      IOException ioe = new InterruptedIOException(
          "Interrupted waiting to send RPC request to server");
      ioe.initCause(ie);
      throw ioe;
    }
  } catch (Exception e) {
    if (isAsynchronousMode() && isAsyncCallCheckEabled()) {
      releaseAsyncCall();
    }
    throw e;
  }

  if (isAsynchronousMode()) {
    CompletableFuture<Writable> result = call.rpcResponseFuture.handle(
        (rpcResponse, e) -> {
          if (isAsyncCallCheckEabled()) {
            releaseAsyncCall();
          }
          if (e != null) {
            IOException ioe = (IOException) e;
            throw new CompletionException(warpIOException(ioe, connection));
          }
          return rpcResponse;
        });
    ASYNC_RPC_RESPONSE.set(result);
    return null;
  } else {
    return getRpcResponse(call, connection);
  }
}
```

同步调用最终等待的是 `CompletableFuture.get()`；异步调用则把同一个 future 通过 `ThreadLocal` 暴露给 `getAsyncRpcResponse()`。因此异步 RPC 不是简单地把阻塞调用丢进另一个线程。

### Connection Multiplexing

`ConnectionId` 至少包含地址、协议、UGI、RPC timeout、idle time、连接重试策略和 SASL 重试设置。相同 `ConnectionId` 的调用复用同一个 `Client.Connection`。

每条 `Connection` 有自己的接收线程和请求发送线程：

- 调用线程负责序列化请求并放入发送队列。
- `RpcRequestSender` 串行写入 socket，避免半条消息被其他线程交错写入。
- 接收线程读取响应，按 `callId` 找到对应的 `Client.Call`。

```java
private class RpcRequestSender implements Runnable {
  @Override
  public void run() {
    while (!shouldCloseConnection.get()) {
      ResponseBuffer buf = null;
      try {
        Pair<Call, ResponseBuffer> pair =
            rpcRequestQueue.poll(maxIdleTime, TimeUnit.MILLISECONDS);
        if (pair == null || shouldCloseConnection.get()) {
          continue;
        }
        buf = pair.getRight();
        synchronized (ipcStreams.out) {
          if (LOG.isDebugEnabled()) {
            Call call = pair.getLeft();
            LOG.debug("{} sending #{} {}", getName(), call.id, call.rpcRequest);
          }
          // RpcRequestHeader + RpcRequest
          ipcStreams.sendRequest(buf.toByteArray());
          ipcStreams.flush();
        }
      } catch (InterruptedException ie) {
        return;
      } catch (IOException e) {
        // exception at this point would leave the connection in an
        // unrecoverable state (eg half a call left on the wire).
        // So, close the connection, killing any outstanding calls
        markClosed(e);
      } finally {
        IOUtils.closeStream(buf);
      }
    }
  }
}
```

序列化仍在调用线程执行，这样序列化异常可以直接返回给调用方，同时不同调用可以并行序列化。

### Wire Format

请求格式由 `Client.Connection.sendRpcRequest` 明确固定：

```java
// Format of a call on the wire:
// 0) Length of rest below (1 + 2)
// 1) RpcRequestHeader  - is serialized Delimited hence contains length
// 2) RpcRequest
RpcRequestHeaderProto header = ProtoUtil.makeRpcRequestHeader(
    call.rpcKind, OperationProto.RPC_FINAL_PACKET, call.id, call.retry,
    clientId, call.alignmentContext);

final ResponseBuffer buf = new ResponseBuffer();
header.writeDelimitedTo(buf);
RpcWritable.wrap(call.rpcRequest).writeTo(buf);

while (!shouldCloseConnection.get()) {
  if (rpcRequestQueue.offer(Pair.of(call, buf), 1, TimeUnit.SECONDS)) {
    break;
  }
}
```

关键标识是：

- `clientId`：当前 `Client` 的 UUID。
- `callId`：调用标识；在带重试代理的逻辑调用中保持稳定。
- `retry`：该逻辑调用的重试次数。
- `rpcKind`：选择服务端 invoker，例如 `RPC_PROTOCOL_BUFFER`。

### Response Matching and Error Scope

响应可能乱序返回，接收线程按 `callId` 完成对应 future：

```java
int callId = header.getCallId();
if (LOG.isDebugEnabled())
  LOG.debug(getName() + " got value #" + callId);

RpcStatusProto status = header.getStatus();
if (status == RpcStatusProto.SUCCESS) {
  Writable value = packet.newInstance(valueClass, conf);
  final Call call = calls.remove(callId);
  if (call.alignmentContext != null) {
    call.alignmentContext.receiveResponseState(header);
  }
  call.setRpcResponse(value);
}
// verify that packet length was correct
if (packet.remaining() > 0) {
  throw new RpcClientException("RPC response length mismatch");
}
if (status != RpcStatusProto.SUCCESS) { // Rpc Request failed
  final String exceptionClassName = header.hasExceptionClassName() ?
        header.getExceptionClassName() : 
          "ServerDidNotSetExceptionClassName";
  final String errorMsg = header.hasErrorMsg() ? 
        header.getErrorMsg() : "ServerDidNotSetErrorMsg" ;
  final RpcErrorCodeProto erCode = 
            (header.hasErrorDetail() ? header.getErrorDetail() : null);
  if (erCode == null) {
     LOG.warn("Detailed error code not set by server on rpc error");
  }
  RemoteException re = new RemoteException(exceptionClassName, errorMsg, erCode);
  if (status == RpcStatusProto.ERROR) {
    final Call call = calls.remove(callId);
    call.setException(re);
  } else if (status == RpcStatusProto.FATAL) {
    // Close the connection
    markClosed(re);
  }
}
```

- `SUCCESS`：完成一个调用。
- `ERROR`：把 `RemoteException` 返回给对应调用，连接仍可继续。
- `FATAL`：关闭连接，所有未完成调用一起失败。
- socket 读写在半消息状态下失败，也只能关闭连接，不能在损坏的流上继续解析。

## Server Dispatch and Execution

### Reader, Queue, Handler

服务端连接读取线程负责解码和认证，业务调用进入 `CallQueueManager`，由 Handler 线程消费。Handler 在执行前设置当前调用、trace、caller context 和授权上下文，并以认证用户身份运行业务：

```java
call = callQueue.take(); // pop the queue; maybe blocked here
numInProcessHandler.incrementAndGet();
startTimeNanos = Time.monotonicNowNanos();
// ...
CurCall.set(call);
if (call.span != null) {
  traceScope = tracer.activateSpan(call.span);
  call.span.addTimelineAnnotation("called");
}
CallerContext.setCurrent(call.callerContext);
AuthorizationContext.setCurrentAuthorizationHeader(call.authHeader);
UserGroupInformation remoteUser = call.getRemoteUser();
connDropped = !call.isOpen();
if (remoteUser != null) {
  remoteUser.doAs(call);
} else {
  call.run();
}
```

`remoteUser.doAs(call)` 建立的是调用级身份上下文。后续权限检查看到的不是 Handler 线程原本的进程用户，而是这条连接认证得到的用户。

### Protobuf Service Invocation

`ProtobufRpcEngine2.Server.ProtoBufRpcInvoker` 先按协议名和客户端版本查找实现，再按方法名找到 `MethodDescriptor`，最后调用真正的 Protobuf `BlockingService`：

```java
Message result;
Call currentCall = Server.getCurCall().get();
try {
  server.rpcDetailedMetrics.init(protocolImpl.protocolClass);
  CURRENT_CALL_INFO.set(new CallInfo(server, methodName));
  currentCall.setDetailedMetricsName(methodName);
  result = service.callBlockingMethod(methodDescriptor, null, param);
  if (CURRENT_CALLBACK.get() != null) {
    currentCall.deferResponse();
    CURRENT_CALLBACK.set(null);
    return null;
  }
} catch (ServiceException e) {
  Exception exception = (Exception) e.getCause();
  currentCall.setDetailedMetricsName(
      exception.getClass().getSimpleName());
  throw (Exception) e.getCause();
} catch (Exception e) {
  currentCall.setDetailedMetricsName(e.getClass().getSimpleName());
  throw e;
} finally {
  CURRENT_CALL_INFO.set(null);
}
return RpcWritable.wrap(result);
```

版本不匹配时不会静默降级：协议完全未知抛出 `RpcNoSuchProtocolException`，协议存在但版本不匹配抛出 `RPC.VersionMismatch`。

## Retry, Failover, and RetryCache

### Connection Retry Is Not Call Retry

Hadoop 的“重试”至少有两层，不能混为一谈：

1. **建连重试**：`Client.Connection.setupIOstreams` 处理 socket connect、SASL 握手失败、relogin 和随机退避。
2. **调用重试**：`RetryInvocationHandler` 捕获调用异常，按 `RetryPolicy` 决定重试、failover 或直接失败。

`RPC.waitForProxy` 的循环只是等待代理可用，也不是业务方法的 exactly-once 保证。

### RetryInvocationHandler

`RetryInvocationHandler` 为一个逻辑调用分配 `callId`，循环执行：

```java
@Override
public Object invoke(Object proxy, Method method, Object[] args)
    throws Throwable {
  final boolean isRpc = isRpcInvocation(proxyDescriptor.getProxy());
  final int callId = isRpc? Client.nextCallId(): RpcConstants.INVALID_CALL_ID;

  final Call call = newCall(method, args, isRpc, callId);
  while (true) {
    final CallReturn c = call.invokeOnce();
    final CallReturn.State state = c.getState();
    if (state == CallReturn.State.ASYNC_INVOKED) {
      return null; // return null for async calls
    } else if (c.getState() != CallReturn.State.RETRY) {
      return c.getReturnValue();
    }
  }
}
```

每次真正发起 RPC 前，逻辑 `callId` 和当前重试次数被写入线程本地：

```java
Object invokeMethod() throws Throwable {
  if (isRpc && SET_CALL_ID_FOR_TEST.get()) {
    Client.setCallIdAndRetryCount(callId, counters.retries,
        retryInvocationHandler.asyncCallHandler);
  }
  return retryInvocationHandler.invokeMethod(method, args);
}
```

因此服务端 RetryCache 看到的不是每次重试都随机变化的新请求，而是同一个 `clientId + callId`。`retryCount` 则用于观测和策略判断。

### Retry Policy Decisions

`FailoverOnNetworkExceptionRetry` 体现了 HA 客户端最常见的失败语义：

```java
// ...
if (isSaslFailure(e)) {
  return new RetryAction(RetryAction.RetryDecision.FAIL, 0,
      "SASL failure");
}

if (e instanceof ConnectException ||
    e instanceof EOFException ||
    e instanceof NoRouteToHostException ||
    e instanceof UnknownHostException ||
    e instanceof StandbyException ||
    e instanceof ConnectTimeoutException ||
    shouldFailoverOnException(e)) {
  return new RetryAction(RetryAction.RetryDecision.FAILOVER_AND_RETRY,
      getFailoverOrRetrySleepTime(failovers));
} else if (e instanceof RetriableException
    || getWrappedRetriableException(e) != null) {
  return new RetryAction(RetryAction.RetryDecision.RETRY,
      getFailoverOrRetrySleepTime(retries));
} else if (e instanceof InvalidToken) {
  return new RetryAction(RetryAction.RetryDecision.FAIL, 0,
      "Invalid or Cancelled Token");
} else if (e instanceof AccessControlException ||
    hasWrappedAccessControlException(e)) {
  return new RetryAction(RetryAction.RetryDecision.FAIL, 0,
      "Access denied");
} else if (e instanceof SocketException
    || (e instanceof IOException && !(e instanceof RemoteException))) {
  if (isIdempotentOrAtMostOnce) {
    return new RetryAction(RetryAction.RetryDecision.FAILOVER_AND_RETRY,
        getFailoverOrRetrySleepTime(retries));
  } else {
    return new RetryAction(RetryAction.RetryDecision.FAIL, 0,
        "the invoked method is not idempotent, and unable to determine "
        + "whether it was invoked");
  }
} else {
  return fallbackPolicy.shouldRetry(e, retries, failovers,
      isIdempotentOrAtMostOnce);
}
}
```

这里最重要的边界是：**连接已经建立后出现 socket/IO 失败，客户端无法判断服务端是否已经执行过操作**。只有方法标记为 `@Idempotent` 或 `@AtMostOnce`，该策略才允许 failover-and-retry；否则直接失败，避免盲目重复非幂等操作。

`StandbyException`、`ConnectException`、`EOFException` 等会被解释为切换代理的信号；`RetriableException` 通常只重试当前代理。`FAILOVER_AND_RETRY` 会通过 `FailoverProxyProvider` 获取新的代理，再以相同逻辑调用身份重发。

### RetryCache

RetryCache 位于服务端应用层，不由 RPC 框架对所有方法自动开启。它缓存已成功处理的非幂等请求，键是 `clientId + callId`：

```java
/**
 * Maintains a cache of non-idempotent requests that have been successfully
 * processed by the RPC server implementation, to handle the retries. A request
 * is uniquely identified by the unique client ID + call ID of the RPC request.
 * On receiving retried request, an entry will be found in the
 * {@link RetryCache} and the previous response is sent back to the request.
 */
```

缓存项有三个状态：

- `INPROGRESS`：第一次请求正在执行。
- `SUCCESS`：已成功，可以返回缓存结果或 payload。
- `FAILED`：执行失败，等待者会把它重新置为 `INPROGRESS` 并继续执行。

并发重试到达时，后到者等待第一次执行完成：

```java
synchronized (mapEntry) {
  while (mapEntry.state == CacheEntry.INPROGRESS) {
    try {
      mapEntry.wait();
    } catch (InterruptedException ie) {
      Thread.currentThread().interrupt();
    }
  }
  if (mapEntry.state != CacheEntry.SUCCESS) {
    mapEntry.state = CacheEntry.INPROGRESS;
  }
}
return mapEntry;
```

业务实现需要在执行前后调用 `RetryCache.waitForCompletion` 和 `RetryCache.setState`；如果要重放之前的响应，可以使用 `CacheEntryWithPayload`。HDFS 的 NameNode RPC 与 FSNamesystem 是典型使用者。

所以准确结论是：

- RPC 传输在“请求可能已到达、响应未到达”的失败窗口下，可能形成 at-least-once。
- `@Idempotent` / `@AtMostOnce` 影响客户端是否允许重试。
- RetryCache 在服务端抑制同一逻辑请求的重复执行，并重放成功结果。
- exactly-once 是“操作语义 + 客户端策略 + 服务端去重 + 持久化边界”共同构成的，不是 `Client.call` 单独提供的保证。
- RetryCache 有容量与过期时间；过期或淘汰后，极端迟到的重试仍可能重新执行，业务不能把它当成无限期的全局去重表。

## Asynchronous and Deferred Responses

### Client Asynchronous Mode

`Client.setAsynchronousMode` 使用 `ThreadLocal`，只影响当前线程。异步调用返回后，`ProtobufRpcEngine2.Invoker` 通过 `AsyncGet` 获取结果：

```java
if (Client.isAsynchronousMode()) {
  final AsyncGet<RpcWritable.Buffer, IOException> arr
      = Client.getAsyncRpcResponse();
  final AsyncGet<Message, Exception> asyncGet =
      new AsyncGet<Message, Exception>() {
        @Override
        public Message get(long timeout, TimeUnit unit) throws Exception {
          return getReturnMessage(method, arr.get(timeout, unit));
        }

        @Override
        public boolean isDone() {
          return arr.isDone();
        }
      };
  ASYNC_RETURN_MESSAGE.set(asyncGet);
  return null;
} else {
  return getReturnMessage(method, val);
}
```

调用方需要驱动 `AsyncCallHandler` 推进重试状态机；它不是“提交后协议层自动完成所有事情”的 Future API。

### Server Deferred Response

延迟响应是另一件事。Protobuf 服务方法可以通过回调先返回，把昂贵的前置条件检查留给后续线程；`ProtoBufRpcInvoker` 发现回调后调用 `currentCall.deferResponse()`，Handler 随即释放。

回调完成时再发送响应：

```java
public void setResponse(Message message) {
  long deltaNanos = Time.monotonicNowNanos() - call.getStartHandleTimestampNanos();
  updateProcessingDetails(call, deltaNanos);
  call.setDeferredResponse(RpcWritable.wrap(message));
  server.updateDeferredMetrics(call, methodName);
}
```

因此：

- 客户端异步模式改变调用方等待结果的方式。
- 服务端 deferred response 改变 Handler 线程占用时间。
- 两者可以组合，但解决的是不同问题。

## Call Queue, Scheduling, and Backpressure

### Queue and Scheduler Are Separate

默认实现是 `LinkedBlockingQueue + DefaultRpcScheduler`。`DefaultRpcScheduler` 不设置优先级，也不主动 backoff：

```java
public class DefaultRpcScheduler implements RpcScheduler {
  @Override
  public int getPriorityLevel(Schedulable obj) {
    return 0;
  }

  @Override
  public boolean shouldBackOff(Schedulable obj) {
    return false;
  }
  // ...
}
```

配置 `FairCallQueue` 且没有单独指定 scheduler 时，兼容逻辑会补上 `DecayRpcScheduler`。`CallQueueManager` 把“调用放在哪个队列”和“调用属于什么优先级”分开，并支持运行时通过 `swapQueue` 替换队列与 scheduler。

### Overflow Response Semantics

启用 client backoff 后，队列满不会无限阻塞。`CallQueueManager.throwBackoff` 选择三种结果：

```java
private void throwBackoff() throws IllegalStateException {
  throw serverFailOverEnabled ?
      CallQueueOverflowException.FAILOVER :
      CallQueueOverflowException.DISCONNECT;
}
```

三种溢出异常分别是：

- `KEEPALIVE`：`ERROR + RetriableException`，告诉客户端稍后重试。
- `DISCONNECT`：`FATAL + RetriableException`，关闭当前连接并要求重试。
- `FAILOVER`：`FATAL + StandbyException`，关闭连接并触发客户端 failover。

`Server.internalQueueCall` 会解开 `CallQueueOverflowException` 的 cause，使客户端看到真正的 `RetriableException` 或 `StandbyException`。这解释了为什么“服务端太忙”有时表现为普通可重试错误，有时却导致连接切换。

## Authentication and Authorization

### When SASL Is Used

客户端在安全模式开启，或 UGI 携带 token 时，会选择 SASL 认证协议：

```java
// try SASL if security is enabled or if the ugi contains tokens.
// this causes a SIMPLE client with tokens to attempt SASL
boolean trySasl = UserGroupInformation.isSecurityEnabled() ||
                  (ticket != null && !ticket.getTokens().isEmpty());
this.authProtocol = trySasl ? AuthProtocol.SASL : AuthProtocol.NONE;
```

随后 `setupIOstreams` 建立 TCP、写连接头，再在 `ticket.doAs` 内执行 SASL：

```java
if (authProtocol == AuthProtocol.SASL) {
  try {
    authMethod = ticket
        .doAs(new PrivilegedExceptionAction<AuthMethod>() {
          @Override
          public AuthMethod run()
              throws IOException, InterruptedException {
            return setupSaslConnection(ipcStreams);
          }
        });
  } catch (IOException ex) {
    // ...
  }
  if (authMethod != AuthMethod.SIMPLE) {
    ipcStreams.setSaslClient(saslRpcClient);
    remoteId.saslQop =
        (String)saslRpcClient.getNegotiatedProperty(Sasl.QOP);
    LOG.debug("Negotiated QOP is :" + remoteId.saslQop);
  }
  setFallBackToSimpleAuth(fallbackToSimpleAuth);
}
```

### SASL Negotiation

客户端先发送 `NEGOTIATE`，服务端返回支持的认证方式，客户端选择自己具备凭据的一种：

```java
public AuthMethod saslConnect(IpcStreams ipcStreams) throws IOException {
  authMethod = AuthMethod.SIMPLE;
  sendSaslMessage(ipcStreams.out, negotiateRequest);
  boolean done = false;
  do {
    ByteBuffer bb = ipcStreams.readResponse();
    // ...
    RpcSaslProto saslMessage =
        saslPacket.getValue(RpcSaslProto.getDefaultInstance());
    // ...
    switch (saslMessage.getState()) {
      case NEGOTIATE: {
        SaslAuth saslAuthType = selectSaslClient(saslMessage.getAuthsList());
        authMethod = AuthMethod.valueOf(saslAuthType.getMethod());
        // ...
        response = createSaslReply(SaslState.INITIATE, responseToken);
        response.addAuths(saslAuthType);
        break;
      }
      case CHALLENGE: {
        // ...
        byte[] responseToken = saslEvaluateToken(saslMessage, false);
        response = createSaslReply(SaslState.RESPONSE, responseToken);
        break;
      }
      case SUCCESS: {
        // ...
        done = true;
        break;
      }
      // ...
    }
    if (response != null) {
      sendSaslMessage(ipcStreams.out, response.build());
    }
  } while (!done);
  return authMethod;
}
```

认证方式包括：

- `KERBEROS`：通过 GSSAPI 验证 Kerberos 身份和服务 principal。
- `TOKEN`：从 UGI tokens 中按协议和 token service 选择 token，再通过 SASL 验证。
- `SIMPLE`：非安全场景或显式回退；没有密码学身份证明。
- `PLAIN`：由 SASL 配置决定是否启用。

`selectSaslClient` 不是简单挑第一个服务端选项，而是依次检查认证方式是否已知、是否启用、客户端是否拥有对应凭据。SASL 完成后，如果协商的 QoP 是 `auth-int` 或 `auth-conf`，客户端和服务端会用 SASL 包装输入输出流。

### From Authenticated Connection to Caller UGI

服务端 SASL 完成后，根据认证结果构造 `UserGroupInformation`：

```java
private UserGroupInformation getAuthorizedUgi(String authorizedId)
    throws InvalidToken, AccessControlException {
  if (authMethod == AuthMethod.TOKEN) {
    TokenIdentifier tokenId = SaslRpcServer.getIdentifier(authorizedId,
        secretManager);
    UserGroupInformation ugi = tokenId.getUser();
    if (ugi == null) {
      throw new AccessControlException(
          "Can't retrieve username from tokenIdentifier.");
    }
    ugi.addTokenIdentifier(tokenId);
    return ugi;
  } else {
    return UserGroupInformation.createRemoteUser(authorizedId, authMethod);
  }
}
```

这条 UGI 随连接保存。每次 Handler 执行调用时，再通过 `remoteUser.doAs(call)` 进入调用上下文。

因此要区分：

- **Authentication**：SASL 证明“这条连接是谁”。
- **Authorization**：业务方法在 UGI 下判断“这个用户能否执行该操作”。
- **Delegation token lifecycle**：具体 token 的申请、renew、cancel 是协议层能力，不是 SASL 握手本身自动完成的动作。

## Why This Shape

- **协议引擎与传输分离**：`RpcEngine` 负责协议编解码，`Client.Connection` 负责复用、多路复用和 socket 生命周期；这样 Writable 与 Protobuf 可以共享连接层失败语义。
- **逻辑调用与物理连接分离**：`callId` 标识一次逻辑调用，`ConnectionId` 标识一条可复用连接；所以响应可以乱序完成，连接重建也不会改变逻辑调用身份。
- **重试决策与去重执行分离**：客户端只根据异常和幂等性决定能否重发，服务端应用通过 RetryCache 判断是否已经执行过；避免把 exactly-once 错误地放进传输层。
- **认证与授权分离**：连接级 SASL 只建立一次，调用级 UGI 让权限判断发生在正确身份下；减少每条业务 RPC 重复握手的成本。
- **队列与 scheduler 分离**：队列负责容量和阻塞，scheduler 负责优先级与 backoff；运行时可换队列，同时把“太忙”映射成客户端可理解的 retry/failover 信号。

## Falsification Notes

- **“Hadoop RPC 默认都是 WritableRpcEngine”不准确。** `WritableRpcEngine` 是协议未配置时的兜底；HDFS 等 Protobuf 协议使用 Protobuf 引擎。
- **“ProtobufRpcEngine 就是当前唯一实现”已过时。** 3.5.0 的服务端主路径是 `ProtobufRpcEngine2.Server.ProtoBufRpcInvoker`；`ProtobufRpcEngine` 仍作为 legacy 兼容入口保留。
- **“异步 RPC 就是每个调用新建线程”不准确。** 3.5.0 使用线程本地异步模式、`CompletableFuture` 和 `AsyncCallHandler` 状态机。
- **“RPC 重试天然保证 exactly-once”错误。** 重试可能重复执行；非幂等正确性依赖 `@Idempotent` / `@AtMostOnce`、RetryCache 和业务持久化边界。
- **“服务端异常都会断开连接”错误。** `ERROR` 只失败对应调用，`FATAL` 才关闭连接并失败所有在途调用。
- **“deferred response 就是客户端异步”错误。** 前者释放服务端 Handler，后者改变客户端获取结果的方式。
- **“FairCallQueue 一定意味着固定优先级 FIFO”不准确。** 队列、scheduler、优先级层级和 capacity weights 是可配置的组合，Legacy FCQ 配置还会隐式选择 `DecayRpcScheduler`。

## Links

- [Hadoop](/docs/CS/Framework/Hadoop/Hadoop.md)
- [HDFS](/docs/CS/Framework/Hadoop/HDFS.md)
- [YARN](/docs/CS/Framework/Hadoop/Yarn.md)
- [MapReduce](/docs/CS/Framework/Hadoop/MapReduce.md)

## References

All source links are pinned to commit `dbcc7cd797100e6b32cd84f85b53a5193a5f9af0`.

- [Hadoop 3.5.0 Common release notes](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html)
- [HDFS Client Design](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html)

- [RPC.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/ipc/RPC.java)
- [ProtobufRpcEngine2.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/ipc/ProtobufRpcEngine2.java)
- [ProtobufRpcEngine.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/ipc/ProtobufRpcEngine.java)
- [Client.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/ipc/Client.java)
- [Server.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/ipc/Server.java)
- [RetryInvocationHandler.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/io/retry/RetryInvocationHandler.java)
- [RetryPolicies.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/io/retry/RetryPolicies.java)
- [RetryCache.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/ipc/RetryCache.java)
- [CallQueueManager.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/ipc/CallQueueManager.java)
- [DefaultRpcScheduler.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/ipc/DefaultRpcScheduler.java)
- [SaslRpcClient.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/security/SaslRpcClient.java)
- [SaslRpcServer.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/security/SaslRpcServer.java)
- [NameNodeRpcServer.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/NameNodeRpcServer.java)
- [FSNamesystem.java](https://github.com/apache/hadoop/blob/dbcc7cd797100e6b32cd84f85b53a5193a5f9af0/hadoop-hdfs-project/hadoop-hdfs/src/main/java/org/apache/hadoop/hdfs/server/namenode/FSNamesystem.java)
