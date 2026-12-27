## Introduction

`docker run` 只是把一段 JSON 交给 dockerd，真正把 rootfs 起成进程的是另一条链：**dockerd → containerd → containerd-shim-runc-v2 → runc → 容器进程**。这条链里只有 runc 是"一次性"的——它把容器创建出来后自己就退出；dockerd 是管理面，每个容器一个的 shim 是数据面托底，`docker exec` 又会在同一个容器里再拉出一个由 shim 托管、由 runc 注入命名空间的 exec 进程。

理解四个常驻/非驻留角色的分工，就能解释几个日常现象：为什么重启 dockerd 不杀容器、为什么 `docker exec` 能进一个"已经启动很久"的容器、为什么容器退出事件不是 dockerd wait 出来的、为什么配了 `--restart` 的容器在手动 `docker stop` 后不会被重新拉起。

> [!NOTE]
> 版本基线：Docker Engine **29**（29.10.2）；源码片段取自 **moby 模块快照 `v2.0.0-beta.31`**（Engine 29 线）、**containerd v2.4.2** 与 **OCI runtime-spec v1.3.0**；moby 快照经 Go 模块代理获取，与 29.10.2 tag 可能有少量 patch 差异，行为结论以 release notes 为准。

## The Chain: Who Creates, Who Stays

![docker run 之后：谁在创建、谁在守进程](img/runtime-chain.svg)

<p style="text-align: center;">图 1. 四段从左到右：CLI 只发请求；dockerd 组装 OCI spec 并交给 containerd；shim 每容器常驻；runc 只完成 create/start 这一瞬间。</p>

**dockerd** 收到 `POST /containers/create` 后做三件事：落盘容器对象与元数据、组装 rootfs 与挂载、把参数翻译成 OCI spec。它在 Linux 上不直接 `clone()`，而是通过 containerd 的 Go 客户端创建 task。**containerd** 再把任务交给 `containerd-shim-runc-v2`，每个容器一个进程（Docker 不写 shim 分组 label，所以是一容器一 shim）。**shim** 持有 stdio FIFO 与 TTY、挂载快照 rootfs、接管退出码，并调用 **runc** 执行 OCI 的 `create` 和 `start`；runc 干完就退出。

![containerd、shim、runc 与 dockerd 的协作](img/runtime-shim.svg)

<p style="text-align: center;">图 2. 从 containerd 启动 shim 助手，到 shim 设 subreaper、runc 创建暂停 init、TaskExit 回到 dockerd，以及 exec 进程的旁路。</p>

### dockerd 侧：从 ContainerStart 到 task.Start

`containerStart` 的顺序本身就是运行时语义的一部分：先挂载 rootfs、初始化网络配置、生成 OCI spec，再把容器替换进 containerd、创建 task，**等 task 建好（容器 netns 已经存在）才分配容器网络**，最后才 `Start` 唤醒暂停的 init 进程：

```go
// moby daemon/start.go
startupTime := time.Now()
// TODO(mlaventure): we need to specify checkpoint options here
tsk, err := ctr.NewTask(context.WithoutCancel(ctx), // passing a cancelable ctx caused integration tests to be stuck in the cleanup phase
	checkpointDir, container.StreamConfig.Stdin() != nil || container.Config.Tty,
	container.InitializeStdio)
if err != nil {
	return setExitCodeFromError(container.State.SetExitCode, err)
}
defer func() {
	if retErr != nil {
		if err := tsk.ForceDelete(context.WithoutCancel(ctx)); err != nil {
			log.G(ctx).WithError(err).WithField("container", container.ID).
				Error("failed to delete task after fail start")
		}
	}
}()

if err := daemon.initializeCreatedTask(ctx, &daemonCfg.Config, tsk, container, spec); err != nil {
	return err
}

if err := tsk.Start(context.WithoutCancel(ctx)); err != nil { // passing a cancelable ctx caused integration tests to be stuck in the cleanup phase
	return setExitCodeFromError(container.State.SetExitCode, err)
}

container.HasBeenManuallyRestarted = false
container.State.SetRunning(ctr, tsk, startupTime)
```

`ReplaceContainer` 会先删掉同 ID 的旧 containerd 容器与 task（保证重复启动幂等），再用 `containerd.WithSpec(ociSpec)`、`containerd.WithRuntime(shim, runtimeOptions)` 建 containerd container；`withBundle` 把 `spec` 写进 bundle，并把 `DockerContainerBundlePath` label 挂到容器上，后续新建 task 与 exec 都靠这个 label 找回 bundle 目录（`daemon/internal/libcontainerd/remote/client.go`）。

接下来 `initializeCreatedTask` 做了两件容易忽略的事：用刚创建的 task PID 把 libnetwork sandbox 的 key 设成 `/proc/<pid>/ns/net`，再在当前网络命名空间里分配容器网络。也就是说，**容器的 netns 是 runc 在 create 阶段建好的**，dockerd 只是把 sandbox 绑到这个已存在的 netns 上：

```go
// moby daemon/start_linux.go
// initializeCreatedTask performs any initialization that needs to be done to
// prepare a freshly-created task to be started.
func (daemon *Daemon) initializeCreatedTask(
	ctx context.Context,
	cfg *config.Config,
	tsk types.Task,
	ctr *container.Container,
	spec *specs.Spec,
) error {
	if ctr.Config.NetworkDisabled {
		return nil
	}
	nspath, ok := oci.NamespacePath(spec, specs.NetworkNamespace)
	if ok && nspath == "" { // the runtime has been instructed to create a new network namespace for tsk.
		sb, err := daemon.netController.GetSandbox(ctr.ID)
		if err != nil {
			return errdefs.System(err)
		}
		if err := sb.SetKey(ctx, fmt.Sprintf("/proc/%d/ns/net", tsk.Pid())); err != nil {
			return errdefs.System(err)
		}
	}
	if err := daemon.runInNetNS(func() error {
		return daemon.allocateNetwork(ctx, cfg, ctr)
	}); err != nil {
		return fmt.Errorf("%s: %w", errSetupNetworking, err)
	}
	return nil
}
```

最后 `tsk.Start` 唤醒 init；dockerd 把容器状态记为 Running、挂上健康检查、写回 checkpoint，并发 `start` 事件。注意 `NewTask` 传的 `withStdin` 条件是 `Stdin != nil || Tty`：有 `/dev/stdin` FIFO 需求或 TTY 时才让 containerd 建输入 FIFO。

### runtime 选择：`runc` 只是默认名字

`--runtime` 与 `daemon.json` 的 `runtimes` 最终被翻译成 containerd 的 runtime 名与类型化 options。Linux 上 stock runtime 有两个别名：`runc`（默认名）和 `io.containerd.runc.v2`，都指向同一个 runc shim，默认 options 里带二进制名、runc root、是否 systemd cgroup，以及 `DOCKER_RAMDISK` 环境下禁用 pivot_root：

```go
// moby daemon/runtime_unix.go
func stockRuntimes() map[string]string {
	return map[string]string{
		linuxV2RuntimeName:      defaultRuntimeName,
		config.StockRuntimeName: defaultRuntimeName,
	}
}

func defaultV2ShimConfig(conf *config.Config, runtimePath string) *shimConfig {
	shim := &shimConfig{
		Shim: plugins.RuntimeRuncV2,
		Opts: &runcoptions.Options{
			BinaryName:    runtimePath,
			Root:          filepath.Join(conf.ExecRoot, "runtime-"+defaultRuntimeName),
			SystemdCgroup: UsingSystemd(conf),
			NoPivotRoot:   os.Getenv("DOCKER_RAMDISK") != "",
		},
	}
```

默认构造完成后，`defaultV2ShimConfig` 还会执行一次 `runc features` 并缓存特性（失败只记 warning），供只读挂载判断 `rro`（recursive read-only bind mount）是否可用。自定义 runtime 有两种配置法：

- **按路径**：`"runtimes": {"kata": {"path": "/usr/bin/kata-runtime"}}`——moby 会为带 `args` 的 runtime 在 `<data-root>/runtimes/` 下生成一个 shell wrapper（原路径 + 固定参数 + `"$@"`），因为 `io.containerd.runc.v2` shim 没有传额外参数给 runtime 二进制的字段；同时加 `PreflightCheck` 在 `Get` 时用 `exec.LookPath` 验证路径。
- **按 runtimeType**：`"runtimes": {"kata": {"runtimeType": "io.containerd.kata.v2"}}`，options 经 `shimopts.Generate` 转成 `runcoptions.Options` / `runtimeoptions.Options` / `runhcsoptions.Options`。

`--runtime` 或 `"default-runtime"` 还能直接写 containerd 的 runtime 名（形如 `$prefix.name.version`），但 `daemon/runtime_unix.go` 的 `isPermissibleC8dRuntimeName` 明确禁止绝对路径或带 `/` 的名字：containerd 把这种名字当 shim 二进制路径，放开它等于让任何能调 Engine API 的人以 root 执行任意二进制。安装自定义 shim 必须按 containerd Runtime v2 的二进制命名规范放到 `PATH` 中。

## Why the Shim Exists

如果没有 shim，容器主进程的父进程就是 dockerd：dockerd 升级、崩溃或被重启，容器会被连带杀死；stdio、TTY、退出码也都是 daemon 的状态。shim 把这一层拆出来之后：

- dockerd 重启只丢管理连接，容器继续运行，重启后通过 containerd 的 task 列表重新接上；
- 容器的生命周期事件（exit、OOM）由 shim 经 containerd 上报，而不是由 dockerd 自己 wait；
- 这是 containerd 侧的设计，Docker、Kubernetes（CRI）共用同一套 shim，只是 namespace 不同（Docker 用 `moby`，插件用 `plugins.moby`）。

### 两段式进程：start 助手与常驻 shim

containerd 调用 shim 时不是一次 `exec` 就完事：shim 以 bootstrap 协议启动，`start` 动作会再拉起一个长驻的 shim 服务进程。`manager.Start` 重执行自身、只传 `-namespace/-id/-address`、把监听 socket 作为 `ExtraFiles` 继承给子进程、设置独立进程组，并把 `GOMAXPROCS` 固定为 4；随后把 `BootstrapResult{Version: 3, Protocol: "ttrpc", Address: sock}` 写回 stdout 给 containerd，containerd 侧再用 TTRPC 连上这个 socket。长驻进程里，服务注册与事件发布都走插件框架，真正重要的是三件事：设 subreaper、收 SIGCHLD、跑 TTRPC 任务服务：

```go
// containerd pkg/shim/shim.go
setRuntime()

signals, err := setupSignals(config)
if err != nil {
	return err
}

if !config.NoSubreaper {
	if err := subreaper(); err != nil {
		return err
	}
}
```

`subreaper()` 在 Linux 上调 `prctl(PR_SET_CHILD_SUBREAPER, 1)`；`setupSignals` 除了处理 SIGTERM/SIGINT/SIGPIPE，还会订阅 SIGCHLD，`reap()` 循环收到 SIGCHLD 就调用 `reaper.Reap()` 回收所有已退出子进程并把 exit 事件投递到内部 channel。**为什么必须 subreaper**：容器 init 与 exec 进程都挂在 shim 这棵进程树下，如果它们的父进程（runc 或中间进程）先退出，普通情况下会被 init 收养，shim 就收不到等待状态；subreaper 让孤儿进程重新挂到 shim 下，shim 才能稳定做 wait 与退出码回收。

### rootfs 挂载、runc create 与容器 init

containerd 把镜像层准备好后，把一组 snapshot mount 放在 `CreateTaskRequest.Rootfs` 里传给 shim。shim 先建 `<bundle>/rootfs`（权限 0711），用 `mount.All` 把这组 mount 叠上去，失败就递归卸载回滚；然后写 `config.json`、`options.json`、`runtime` 文件，再调用 runc：

```go
// containerd cmd/containerd-shim-runc-v2/runc/container.go
var mounts []mount.Mount
for _, pm := range pmounts {
	mounts = append(mounts, mount.Mount{
		Type:    pm.Type,
		Source:  pm.Source,
		Target:  pm.Target,
		Options: pm.Options,
	})
}
defer func() {
	if retErr != nil {
		if err := mount.UnmountMounts(mounts, rootfs, 0); err != nil {
			log.G(ctx).WithError(err).Warn("failed to cleanup rootfs mount")
		}
	}
}()
if err := mount.All(mounts, rootfs); err != nil {
	return nil, fmt.Errorf("failed to mount rootfs component: %w", err)
}
```

`Init.Create` 负责把 IO 与 console 接好再调 runc。非 TTY 时它为 init 建 `processIO`（FIFO 与 pipe copy），TTY 时创建临时 console socket 并把 master 交给 `Platform.CopyConsole` 转发；随后执行 `runc create`，从 pidfile 读出容器 init 的 PID，把进程对象交给 shim 的 `running` 表。真正让容器跑起来还要等 `Start`（`runc start`）：

```go
// containerd cmd/containerd-shim-runc-v2/process/init.go
opts := &runc.CreateOpts{
	PidFile:      pidFile.Path(),
	NoPivot:      p.NoPivotRoot,
	NoNewKeyring: p.NoNewKeyring,
}
if p.io != nil {
	opts.IO = p.io.IO()
}
if socket != nil {
	opts.ConsoleSocket = socket
}

if err := p.runtime.Create(ctx, r.ID, r.Bundle, opts); err != nil {
	return p.runtimeError(err, "OCI runtime create failed")
}
if r.Stdin != "" {
	if err := p.openStdin(r.Stdin); err != nil {
		return err
	}
}
ctx, cancel := context.WithTimeout(ctx, 30*time.Second)
defer cancel()
```

这也是为什么 `docker run` 看到 `created` 状态时容器其实已经有一个暂停的 init 进程：`runc create` 创建了命名空间与 cgroup，但初始进程停在启动闸门前，等 dockerd 完成网络配置后由 `docker start` 或 `containerStart` 的 `tsk.Start` 放行。create 成功后 shim 会立刻给容器挂上 cgroup v1/v2 的 OOM 监听（cgroup v2 下会先尝试打开根 controller），因此进程刚启动就 OOM 也能被捕获，而不是等第一次 `docker stats` 才发现。

### 退出回收：init 必须是最后一个 TaskExit

shim 的 `processExits()` 从退出 channel 读 `runc.Exit`，按 PID 找出对应的 init 或 exec 进程；找到 init 就走更严格的 `handleInitExit`，找到 exec 就减 `runningExecs` 计数。`handleInitExit` 的不变量写在注释里，也值得直接记住：

- 如果容器使用共享 pid 命名空间（或符合条件的配置），init 退出时要先 `KillAll` 掉其余子进程；
- 等待正在运行的 exec 数量归零；
- **最后才发布 init 的 TaskExit**，保证消费者看到 init 退出时，不会还有 exec 的退出事件在后面到达。

发布退出事件前，init 的 exit status 会先写到 bundle 里（`runc.WriteExitStatus`），这样即使 shim 后来挂了，containerd 调 shim `delete` 时还能从 bundle 读回退出码；读不到才退回 pidfile 并伪造 137（128+SIGKILL）。退出事件本身走 shim 的 publisher 发到 containerd，再由 containerd 的 `/tasks/exit` 事件流送到 dockerd：

```go
// containerd cmd/containerd-shim-runc-v2/task/service.go
func (s *service) handleProcessExit(e runcC.Exit, c *runc.Container, p process.Process) {
	p.SetExited(e.Status)
	_, isInit := p.(*process.Init)
	if isInit {
		e.Timestamp = p.ExitedAt()
		if err := runc.WriteExitStatus(c.Bundle, e); err != nil {
			log.G(s.context).
				WithField("container_id", c.ID).
				WithError(err).
				Error("failed to store exit status in bundle")
		}

		if err := s.cg2oom.Stop(c.ID); err != nil {
			log.G(context.Background()).
				WithField("container_id", c.ID).
				WithError(err).
				Error("failed to stop oom event watcher")
		}
	}
	s.send(&eventstypes.TaskExit{
		ContainerID: c.ID,
		ID:          p.ID(),
		Pid:         uint32(e.Pid),
		ExitStatus:  uint32(e.Status),
		ExitedAt:    protobuf.ToTimestamp(p.ExitedAt()),
	})
	if !isInit {
		s.lifecycleMu.Lock()
		s.runningExecs[c]--
		if ch, ok := s.execCountSubscribers[c]; ok {
			ch <- s.runningExecs[c]
		}
		s.lifecycleMu.Unlock()
	}
}
```

`TaskExit` 里同时带 `ContainerID`、进程 `ID`（init 的 ID 等于容器 ID，exec 是 execID）、PID、退出码与退出时间。dockerd 侧 `libcontainerd/remote` 订阅 `namespace==moby,topic~=|^/tasks/|`，把 `TaskCreate/TaskStart/TaskExit/TaskOOM/TaskExecStarted/TaskPaused/TaskResumed` 转成 `EventType`，通过队列串行喂给 `Daemon.ProcessEvent`。

### Exec：不重新 create，只向已有 task 注入进程

`docker exec` 分两步：`exec create` 只在 dockerd 里保存一份 `ExecConfig`（校验容器必须 running、未 paused、未 restarting；可选 user 提前在容器里解析），此时没有任何进程；`exec start` 才把参数拼成一个 `specs.Process` 并交给运行中的 task。moby 侧代码很能说明它与主进程的差别：主进程是 `NewTask → Start`，exec 是直接 `tsk.Exec` 一步完成注册与启动：

```go
// moby daemon/exec.go
ec.Container.Lock()
tsk, err := ec.Container.GetRunningTask()
ec.Container.Unlock()
if err != nil {
	return err
}

// Synchronize with libcontainerd event loop
ec.Lock()
ec.Process, err = tsk.Exec(ctx, ec.ID, p, cStdin != nil, ec.InitializeStdio)
// the exec context should be ready, or error happened.
// close the chan to notify readiness
close(ec.Started)
if err != nil {
	defer ec.Unlock()
	return setExitCodeFromError(ec.SetExitCode, err)
}
ec.Unlock()
```

containerd 客户端的 `Task.Exec` 先为 exec ID 建一套独立 FIFO（`newFIFOSet`），调用 shim 的 Exec 注册进程，然后立刻 `p.Start`；如果 start 失败，客户端用 45 秒超时清理这个半成品 exec 进程，避免残留。shim 侧为每个 exec 建 `execProcess`，`start` 里先锁住 pid 槽位（防止退出信号比 PID 回填更早到达），再用 go-runc 调 `runc exec --detach`，从 pidfile 读回 PID：

```go
// containerd cmd/containerd-shim-runc-v2/process/exec.go
opts := &runc.ExecOpts{
	PidFile: pidFile.Path(),
	Detach:  true,
}
if pio != nil {
	opts.IO = pio.IO()
}
if socket != nil {
	opts.ConsoleSocket = socket
}
if err := e.parent.runtime.Exec(ctx, e.parent.id, e.spec, opts); err != nil {
	close(e.waitBlock)
	return e.parent.runtimeError(err, "OCI runtime exec failed")
}
```

因此 exec 进程是"加入容器已有命名空间的新进程"，不是新容器：它共享容器的 rootfs、cgroup、网络与 IPC，但有自己的 stdio FIFO/TTY 和生命周期；`docker exec` 的上下文取消时，moby 会向该 exec 进程发 SIGKILL 并清理流。退出时 `TaskExit` 的 `ProcessID` 是 execID，`ProcessEvent` 走 `ei.ProcessID != ei.ContainerID` 分支：写回 exit code、关闭流、从 `ExecCommands` 删除、异步 `Process.Delete`，并发 `exec_die` 事件；如果 execID 查不到（极端竞态），事件里的退出码退回 127。`docker exec -it` 的窗口大小变化则通过 `Process.Resize` 写回 console/TTY。

## OCI Spec: Where the Parameters Land

dockerd 侧把 `HostConfig` 翻译成 `specs.Spec` 的代码集中在 `daemon/oci_linux.go`，每个 `With*` 函数负责一个字段域：`WithCapabilities` 处理能力增删、`WithSeccomp` 处理 seccomp profile、`WithResources` 处理 CPU/内存/IO 限额、`WithNamespaces` 处理命名空间共享、`withMounts` 处理挂载、`WithUser` 处理 uid/gid。这些函数只产出 spec 字段，不接触内核——落到内核是 runc 的事。

`createSpec` 把这些函数按顺序拼成一份 OCI spec，并在这之后按"是否 rootless、是否 snapshotter"补上两个分支。顺序本身有含义：用户要在 CDI 设备注入前设置（设备会追加 supplementary groups），只读路径、masked paths 必须在最终 spec 上覆盖：

```go
// moby daemon/oci_linux.go
func (daemon *Daemon) createSpec(ctx context.Context, daemonCfg *configStore, c *container.Container, mounts []container.Mount) (retSpec *specs.Spec, _ error) {
	var (
		opts []coci.SpecOpts
		s    = oci.DefaultSpec()
	)
	opts = append(opts,
		withCommonOptions(daemon, &daemonCfg.Config, c),
		withCgroups(daemon, &daemonCfg.Config, c),
		WithResources(c),
		WithSysctls(c),
		// Set the user before CDI device injection, which may append supplementary groups.
		WithUser(c),
		WithUmask(c),
		WithDevices(daemon, c),
		withRlimits(daemon, &daemonCfg.Config, c),
		WithNamespaces(daemon, c),
		WithCapabilities(c),
		WithSeccomp(daemon, c),
		withMounts(daemon, daemonCfg, c, mounts),
		WithApparmor(daemon, c),
		WithSelinux(c),
		WithOOMScore(&c.HostConfig.OomScoreAdj),
		coci.WithAnnotations(c.HostConfig.Annotations),
	)

	if c.NoNewPrivileges {
		opts = append(opts, coci.WithNoNewPrivileges)
	}
	if c.Config.Tty {
		opts = append(opts, WithConsoleSize(c))
	}
	// Set the masked and readonly paths with regard to the host config options if they are set.
	if c.HostConfig.MaskedPaths != nil {
		opts = append(opts, coci.WithMaskedPaths(c.HostConfig.MaskedPaths))
	}
	if c.HostConfig.ReadonlyPaths != nil {
		opts = append(opts, coci.WithReadonlyPaths(c.HostConfig.ReadonlyPaths))
	}
	if daemonCfg.Rootless {
		opts = append(opts, withRootless(daemon, &daemonCfg.Config))
	} else if userns.RunningInUserNS() {
		opts = append(opts, withRootfulInRootless(daemon, &daemonCfg.Config))
	}

	var snapshotter, snapshotKey string
	if daemon.UsesSnapshotter() {
		snapshotter = daemon.imageService.StorageDriver()
		snapshotKey = c.ID
	}

	return &s, coci.ApplyOpts(ctx, daemon.containerdClient, &containers.Container{
		ID:          c.ID,
		Snapshotter: snapshotter,
		SnapshotKey: snapshotKey,
	}, &s, opts...)
}
```

注意末尾的 `Snapshotter` / `SnapshotKey`：只有走 containerd image store 时才填，它们告诉 containerd"这个容器的 rootfs 从哪个 snapshotter 的哪个 key 取"。旧 graphdriver 路径下 dockerd 自己先把 overlay2 挂载好，再把挂载点写进 spec；containerd image store 路径下由 containerd 准备 snapshot mount，再在 shim 里 `mount.All` 到 bundle。两条路径的差别在排障时最先体现为 `docker inspect` 里 `GraphDriver` 字段的有无与 `docker info` 的 Storage Driver（`overlay2` vs `overlayfs`）。

挂载选项里还有一处与 runtime 能力协商：只读 bind mount 默认尝试 `rro`，前提是内核 >= 5.12 且当前 runtime 的 `runc features` 里声明支持 `rro`；不满足就退回普通 `ro`，只有用户显式要求强制递归只读时才报错。换用不支持 `features` 子命令的 runtime（如老版本 youki）会退化为普通只读挂载。

### OCI Hooks：Docker 不开放任意 hook 配置

与 containerd/CRI 不同，Docker daemon 的 `daemon.json` 没有"用户自定义 OCI hooks"字段；spec 里的 `hooks` 只由几个内建路径写入：

- **NVIDIA 设备请求**：`--gpus` 触发 `injectNVIDIARuntimeHook`，把 `NVIDIA_VISIBLE_DEVICES`、`NVIDIA_DRIVER_CAPABILITIES` 写进 env，并把 `nvidia-container-runtime-hook prestart` 追加到 `spec.Hooks.Prestart`。源码注释也承认 `Prestart` 已废弃，`CreateRuntime` 是位置最接近的替代，但实际仍沿用 prestart。
- **BuildKit 桥接网络**：builder-next 在需要把构建容器接入 bridge 时注册一个 prestart hook，在容器命名空间里把网络接口挂到 bridge（`daemon/internal/builder-next/executor_linux.go`）。
- **NRI 插件**：moby 的 NRI 适配层只接受部分调整（env、mount 等），`checkForUnsupportedAdjustments` 发现插件返回 `Hooks`（任何阶段）会直接报错拒绝，而不是静默忽略；因此不能靠 NRI 给 Docker 容器注入 hook。

```go
// moby daemon/devices_nvidia_linux.go
path, err := exec.LookPath(nvidiaContainerRuntimeHookExecutableName)
if err != nil {
	return err
}

if s.Hooks == nil {
	s.Hooks = &specs.Hooks{}
}

// This implementation uses prestart hooks, which are deprecated.
// CreateRuntime is the closest equivalent, and executed in the same
// locations as prestart-hooks, but depending on what these hooks do,
// possibly one of the other hooks could be used instead (such as
// CreateContainer or StartContainer).
s.Hooks.Prestart = append(s.Hooks.Prestart, specs.Hook{ //nolint:staticcheck // FIXME(thaJeztah); replace prestart hook with a non-deprecated one.
	Path: path,
	Args: []string{
		nvidiaContainerRuntimeHookExecutableName,
		"prestart",
	},
	Env: os.Environ(),
})

return nil
```

如果确实需要自定义 OCI hook，路径不在 Docker Engine API：改用直接对接 containerd/CRI 的工具、Podman，或通过自定义 runtime wrapper（`--runtime`）在 OCI spec 之外做事。hook 本身由 OCI runtime 在 create/start 阶段执行，hook 非零退出通常会让 create 或 start 失败，错误最终会冒泡到 `docker run`/`docker start`。

## Isolation: Four Lines of Defense

| 防线 | 内核原语 | Docker 默认 | 说明 |
| :-- | :-- | :-- | :-- |
| 视图 | Namespace | 新建 pid/net/ipc/mnt/uts | 共享宿主的用 `--net=host`、`--pid=host` 显式打开 |
| 权限 | capabilities | 保留约 14 项，其余丢弃 | `--cap-add/--cap-drop` 调整，`--privileged` 全开 |
| 调用面 | seccomp | 默认 profile 拦截四十余个危险调用 | `--security-opt seccomp=unconfined` 可关 |
| 强制访问控制 | AppArmor / SELinux | 发行版默认 profile | 与 seccomp 互补 |

再叠加 User Namespace（rootless）就是第五道：容器内 uid 0 映射成宿主的普通 uid。落到内核后就是 [Namespace](/docs/CS/OS/Linux/namespace.md) 与 [Cgroup](/docs/CS/OS/Linux/cgroup.md) 的普通对象；各防线的默认值与绕过方式见 [Docker 安全](/docs/CS/Container/Docker/security.md)。

## Engine 29 Runtime Changes

- **containerd image store 成为默认**：新装 Engine 29 用 containerd 的 snapshotter 存镜像层，而不是旧的 graphdriver（overlay2）路径；`docker info` 的 Storage Driver 会显示 `overlayfs` 而不是 `overlay2`。老数据目录升级不会自动迁移，排障时要先确认当前是哪套，详见 [Docker 存储](/docs/CS/Container/Docker/storage.md)。
- **镜像与快照分离**：镜像元数据与层内容都在 containerd 的 content store 里，多平台镜像、attestation 的支持更自然；容器 rootfs 的 snapshot mount 由 shim 在 bundle 里挂载。
- **runc features 协商**：daemon 启动时对 stock 与按路径配置的 runc runtime 执行 `runc features` 并缓存，用 `rro` 支持情况决定只读 bind mount 用 `rro` 还是回退 `ro`；自定义 runtime 如果没有 `features` 子命令会退化。
- **containerd v2 客户端与 shim v2 协议**：Engine 29 线使用 containerd v2 API 与 bootstrap v3 的 shim 协议（`Version=3, Protocol=ttrpc`）；升级运行时组件时要保证 shim 与 containerd 的协议匹配。
- **rootless 仍是独立路径**：`dockerd-rootless.sh` 出来的 daemon 在用户命名空间里，能力集比 rootful 小，某些选项（如部分 cgroup 控制器）不可用；[rootless](/docs/CS/Container/Docker/rootless.md) 与 `userns-remap` 的边界不同。

## Lifecycle: Exit, Restart and Live-Restore

### 退出处理与重启策略都在 dockerd 侧

containerd 只有"task 退出并上报"的事实，**重启策略、退避、事件、健康检查、auto-remove 全部由 dockerd 实现**。`ProcessEvent` 收到 init 的 `EventExit` 后调用 `handleContainerExit`：先 `tsk.Delete` 拿退出码并清掉 containerd task，把容器状态置为 stopped/restarting、`Cleanup` 网络与挂载、发 `die` 事件；如果 `RestartManager.ShouldRestart` 判定要重启，就 `SetRestarting`、递增 `RestartCount`，在退避时间到达后再次 `containerStart`：

```go
// moby daemon/monitor.go
tsk, ok := c.State.Task()
if ok {
	ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	es, err := tsk.Delete(ctx)
	cancel()
	if err != nil {
		log.G(ctx).WithFields(log.Fields{
			"error":     err,
			"container": c.ID,
		}).Warn("failed to delete container from containerd")
	} else {
		ctrExitStatus = container.ExitStatus{
			ExitCode: int(es.ExitCode()),
			ExitedAt: es.ExitTime(),
		}
	}
}

ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
c.StreamConfig.Wait(ctx)
cancel()

c.Reset()

if e != nil {
	ctrExitStatus.ExitCode = int(e.ExitCode)
	ctrExitStatus.ExitedAt = e.ExitedAt
	ctrExitStatus.Error = e.Error
}

daemonShutdown := daemon.IsShuttingDown()
execDuration := time.Since(c.State.StartedAt)
restart, wait, err := c.RestartManager().ShouldRestart(uint32(ctrExitStatus.ExitCode), daemonShutdown || c.HasBeenManuallyStopped, execDuration)
```

退避参数在 `restartmanager` 里写死：首次 100ms，每次失败乘 2，上限 1 分钟；容器连续运行满 10 秒则退避清零；`always` 总是重启，`unless-stopped` 在未被手动停止时重启，`on-failure` 仅在退出码非 0 且未超过 `MaximumRetryCount` 时重启；daemon 正在关闭或容器被手动停止时不重启：

```go
// moby daemon/internal/restartmanager/restartmanager.go
// if the container ran for more than 10s, regardless of status and policy reset
// the timeout back to the default.
if executionDuration.Seconds() >= 10 {
	rm.timeout = 0
}
switch {
case rm.timeout == 0:
	rm.timeout = defaultTimeout
case rm.timeout < maxRestartTimeout:
	rm.timeout *= backoffMultiplier
}
if rm.timeout > maxRestartTimeout {
	rm.timeout = maxRestartTimeout
}

var restart bool
switch {
case rm.policy.IsAlways():
	restart = true
case rm.policy.IsUnlessStopped() && !hasBeenManuallyStopped:
	restart = true
case rm.policy.IsOnFailure():
	// the default value of 0 for MaximumRetryCount means that we will not enforce a maximum count
	if maxRetryCount := rm.policy.MaximumRetryCount; maxRetryCount == 0 || rm.restartCount < maxRetryCount {
		restart = exitCode != 0
	}
}
```

因此排障时不要只看容器退出码：`docker inspect .State` 里的 `OOMKilled`、`ExitCode`、`Error`、`FinishedAt`，以及 `docker events --filter event=die --filter event=oom --filter event=restart` 才是完整拼图。OOM 事件由 shim 的 cgroup 监听上报为 `TaskOOM`，dockerd 只负责把 `OOMKilled` 置 true、更新健康检查状态并发 `oom` 事件。

### live-restore：daemon 重启时什么活着

`live-restore: true` 依赖的前提是 **containerd、shim 与容器进程都不死，只有 dockerd 退出再回来**。在 `Daemon.Shutdown` 里，只要还有运行中的容器（`daemon.Containers` 默认只列 running），关闭 API socket 与扩展后会提前 return，跳过停止容器、卸载存储与销毁网络：

```go
// moby daemon/daemon.go
// Keep mounts and networking running on daemon shutdown if
// we are to keep containers running and restore them.

cfg := &daemon.config().Config
if cfg.LiveRestoreEnabled && daemon.containers != nil {
	// check if there are any running containers, if none we should do some cleanup
	if ls, err := daemon.Containers(ctx, &backend.ContainerListOptions{}); len(ls) != 0 || err != nil {
		// metrics plugins still need some cleanup
		metrics.CleanupPlugin(daemon.PluginStore)
		return err
	}
}
```

daemon 重启时 `restore` 遍历磁盘上的容器，并发调用 `RestoreTask`：`LoadContainer` 找回 containerd 容器，`AttachTask` 把 stdio 重新接到已有 FIFO，并执行 `tsk.Status()` 对齐真实状态。随后按 `alive` 与 `LiveRestoreEnabled` 分流：

- task 已 Stopped：删 task、取退出码、标 stopped、`Cleanup`；
- task 仍 Running/Paused 但本次启动没有开 live-restore：说明配置已关闭或上次不是正常路径，直接 `shutdownContainer`；
- task 仍 Running/Paused 且开了 live-restore：保留容器与沙箱，恢复健康检查，重建端口映射与 links，必要时把 `RestartManager` 状态对齐。

```go
// moby daemon/daemon.go
logger(c).Debug("restoring container")

var es *containerd.ExitStatus

if err := c.RestoreTask(context.Background(), daemon.containerd); err != nil && !cerrdefs.IsNotFound(err) {
	logger(c).WithError(err).Error("failed to restore container with containerd")
	return
}

alive := false
status := containerd.Unknown
if tsk, ok := c.State.Task(); ok {
	s, err := tsk.Status(context.Background())
	if err != nil {
		logger(c).WithError(err).Error("failed to get task status")
	} else {
		status = s.Status
		alive = status != containerd.Stopped
		if !alive {
			logger(c).Debug("cleaning up dead container process")
			es, err = tsk.Delete(context.Background())
			if err != nil && !cerrdefs.IsNotFound(err) {
				logger(c).WithError(err).Error("failed to delete task from containerd")
				return
			}
		} else if !cfg.LiveRestoreEnabled {
			logger(c).Debug("shutting down container considered alive by containerd")
			if err := daemon.shutdownContainer(c); err != nil && !cerrdefs.IsNotFound(err) {
				baseLogger.WithError(err).Error("error shutting down container")
				return
			}
			status = containerd.Stopped
			alive = false
			c.ResetRestartManager(false)
		}
	}
}
```

live-restore 能保留的不只是进程：容器网络 sandbox 需要 libnetwork 在 daemon 启动时不要把它当"无主沙箱"回收，所以 restore 会把运行中容器的 sandbox ID 收集为 `activeSandboxes` 传给 `networkOptions`（`OptionActiveSandboxes`）；端口映射会尝试恢复，如果宿主端口在 downtime 被别人占用，容器仍保持运行，但该端口不恢复，`docker inspect` 的 `NetworkSettings.Ports` 会同步成当前真实状态（`daemon.go` 637 附近注释）。`docker logs` 与健康检查在 dockerd 停机期间没有消费者：日志采集与健康探测都停了，恢复后才重新接上。

已知边界：

- **Swarm 模式不兼容**：`Config.IsSwarmCompatible()` 在 `LiveRestoreEnabled` 时直接返回 `--live-restore daemon configuration is incompatible with swarm mode`；反过来开了 live-restore 的节点也不能 `swarm init/join`。
- **仅保护 dockerd 重启**：升级时如果 `containerd` 或 shim 也被重启，容器不会凭空续命；滚动升级要按节点 drain，并在一台演练 `systemctl restart docker` 后核对容器 PID 与 shim 未变。
- **rootless 不要依赖 live-restore**：官方支持矩阵不包含 rootless 组合，且重新拉起 `dockerd-rootless.sh` 会重建 RootlessKit 与 detached netns，容器网络无法保持。
- **配置变更可能让恢复失败**：daemon 启动时若发现旧容器与当前 daemon 配置不再兼容（例如 bridge 配置、存储驱动被改），可能拒绝启动或丢弃部分运行态；改 `daemon.json` 前先确认变更可 live-restore，失败就回滚配置或先停容器。

## Production Practices

**daemon.json 基线**（Linux 服务器）：

```json
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "50m", "max-file": "5" },
  "live-restore": true,
  "exec-opts": ["native.cgroupdriver=systemd"],
  "data-root": "/var/lib/docker",
  "default-ulimits": { "nofile": { "Name": "nofile", "Hard": 65536, "Soft": 65536 } },
  "no-new-privileges": true,
  "default-address-pools": [
    { "base": "172.30.0.0/20", "size": 24 }
  ]
}
```

- **`live-restore: true`**：只重启 dockerd 时让容器继续跑（依赖 containerd 与 shim 仍存活）。启用前确认 `docker info --format '{{.LiveRestoreEnabled}}'` 为 true，并确认不在 Swarm、不是 rootless；升级 containerd/runc 时不要假设容器会无感。
- **`data-root` 单独放盘**：镜像层与日志膨胀不应拖垮 `/var`；文件系统选 xfs（`ftype=1`）或 ext4，别放 NFS。
- **`log-driver` 必须带轮转**：默认 `json-file` 无上限，生产一定会把磁盘写满，见 [Docker 日志](/docs/CS/Container/Docker/logging.md)。
- **`no-new-privileges` 全局开**：单容器可用 `--security-opt` 覆盖，适合共享宿主机。
- **cgroup 驱动显式写到 systemd**：与宿主机 systemd 对齐，避免 cgroupfs 与 systemd 双驱动；rootless 下这行也是开启 cgroup 限额的前提。

**systemd 与升级节奏**：

```ini
# /etc/systemd/system/docker.service.d/override.conf
[Service]
LimitNOFILE=infinity
LimitNPROC=infinity
TasksMax=infinity
TimeoutStartSec=0
```

- 升级前确认 `docker info` 里 `Storage Driver`（`overlay2` 还是 `overlayfs`）与 `Cgroup Driver`（`systemd` 还是 `cgroupfs`）；Engine 29 新装默认 containerd store，老机器升级不会自动迁移，混用会导致"升级后看不到旧镜像"。
- 滚动升级节点前先 `docker node update --availability drain`（Swarm）或把 K8s 节点 cordon，等容器迁走再重启 dockerd。
- `systemctl daemon-reload && systemctl restart docker` 会按 `live-restore` 决定容器是否存活；先在一台上演练，确认 shim 进程与容器 PID 未被回收：升级前后对比 `docker inspect -f '{{.State.Pid}}' <ctr>`，并看 `ps -eo pid,ppid,cmd | grep '[c]ontainerd-shim'` 是否仍在。

**运行时与镜像存储巡检**：

```bash
# 当前 daemon 看到的 runtime 与默认 runtime
docker info --format '{{json .Runtimes}}'
# containerd image store vs graphdriver
docker info --format '{{.Driver}}'
# 直接看 containerd 的 moby namespace（需要本机 ctr；只读排查用）
ctr -n moby containers ls
ctr -n moby tasks ls
# 容器在 shim 树里的真实父子关系
docker inspect -f '{{.State.Pid}} {{.State.StartedAt}}' <ctr>
ps -eo pid,ppid,stat,cmd | grep -E '[c]ontainerd-shim|[r]unc'
```

- `ctr -n moby tasks ls` 能看到 task 状态（RUNNING/STOPPED）与 PID，但不替代 `docker ps`：Docker 的容器元数据、网络、日志、重启策略仍归 dockerd。
- `runc` 在 create/start 阶段的错误会写进 containerd 与 shim 日志：先看 `journalctl -u docker` 与 `journalctl -u containerd`，再看容器 bundle 里 runc 生成的 `log.json`；`docker run` 终端里通常只显示被包装后的错误摘要。
- **自定义 runtime**：按路径或 `runtimeType` 配好后，用 `docker run --rm --runtime=<name> <image> ...` 验证；容器启动失败时先看 `docker info` 的 Runtimes 与 `docker inspect` 的 `HostConfig.Runtime`，再查对应 shim 是否在 `PATH`（`containerd-shim-<suffix>` 命名规则）。
- **容量与观测**：`docker system df -v` 看分层占用；`/var/lib/docker` 所在分区设 80% 告警；`docker info` 的 `Containers` / `Images` / `Server Version` 作为巡检项；守护进程日志走 `journalctl -u docker`，配合 [Docker 日志](/docs/CS/Container/Docker/logging.md) 的 driver 配置。

## Pitfalls

- **把 dockerd 当运行时**：`ps` 里看不到 dockerd 与容器进程的父子关系，容器进程挂在 shim 下；`docker top` 或 `/proc/<pid>/status` 的 `PPid` 能确认。
- **手动杀 shim**：shim 持有容器 stdio FIFO、退出码与事件上报，`kill` 掉 shim 会让 containerd 失去 task 托管者；修问题应走 `docker stop/rm` 或 containerd 的正常 delete 流程，不要直接清 shim 进程。
- **一容器一 shim 的内存账**：Docker 不写 shim 分组 annotation，每个容器一个 Go shim；高密度节点要预留 shim 内存与 PID 预算（CRI 场景可按 sandbox 分组，与 Docker 不同）。
- **runc 报错看哪里**：create 阶段错误由 shim 返回 containerd，再冒泡到 `docker run`；完整 OCI 错误在 `journalctl -u containerd`、`journalctl -u docker` 与 bundle 的 `log.json` 里，终端输出往往只有摘要。
- **`docker exec` 报错**：容器 paused 时 exec 被拒绝（先 `docker unpause`）；restarting 和 stopped 容器同样拒绝；`docker exec` 不是新容器，找不到的二进制/用户就是容器 rootfs 里的问题，不是 shim 问题。
- **不是所有 run 都走 runc**：配了 `--runtime` 或 `default-runtime` 时可能是 Kata、runsc、youki 等；runtime 名不能带 `/` 或绝对路径，自定义 shim 必须按 containerd 命名规范安装到 `PATH`。
- **live-restore 不是备份**：它只保住运行中的容器进程；daemon 停机期间健康检查停止、日志无人消费，端口冲突恢复时会被跳过，配置不兼容时 daemon 可能起不来；先在一台演练再上生产。
- **rootless 看 `docker info`**：`Security Options` 里有 `rootless` 字样；此时端口绑定、cgroup 限额、overlay 的行为都和 rootful 不同，见 [rootless](/docs/CS/Container/Docker/rootless.md)。
- **containerd image store 下 `docker inspect` 没有 GraphDriver**：这是预期而非故障；rootfs 来源看 snapshot key 与 containerd snapshotter 状态，见 [Docker 存储](/docs/CS/Container/Docker/storage.md)。

## Reading Order

- 先读 [容器化枢纽页](/docs/CS/Container/Container.md) 的 Mental Model 与 Runtime Landscape，再回到本页看这条链。
- shim 往下是 [containerd](/docs/CS/Container/k8s/containerd.md)；隔离四件套的细节在 [Docker 安全](/docs/CS/Container/Docker/security.md)；cgroup 限额在 [Docker 性能](/docs/CS/Container/Docker/performance.md)。
- 容器 rootfs 与镜像层存储：读 [Docker 存储](/docs/CS/Container/Docker/storage.md)；rootless 下的 OCI spec 改写与端口链路：读 [rootless](/docs/CS/Container/Docker/rootless.md)。
- 想要比 runc 更强的边界：读 [沙箱运行时](/docs/CS/Container/Sandboxes.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [containerd](/docs/CS/Container/k8s/containerd.md)
- [Docker 安全](/docs/CS/Container/Docker/security.md)
- [Docker 存储](/docs/CS/Container/Docker/storage.md)
- [rootless](/docs/CS/Container/Docker/rootless.md)
- [沙箱运行时](/docs/CS/Container/Sandboxes.md)

## References

1. [OCI Runtime Specification](https://github.com/opencontainers/runtime-spec)
2. [containerd Runtime v2](https://github.com/containerd/containerd/blob/main/docs/runtime-v2.md)
3. [containerd](https://containerd.io/)
4. [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/)
5. [Docker Engine v29: Foundational Updates for the Future](https://www.docker.com/blog/docker-engine-v29-foundational-updates-for-the-future/)
6. [moby/moby (v29 line)](https://github.com/moby/moby)