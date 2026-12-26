## Introduction

Docker Compose 把一组 `docker run` 参数固化成 YAML，并用 **project → service → container** 三层模型在本机 Engine 上管理多容器应用：project 是资源和命名的隔离边界，service 是"跑什么、怎么配、依赖谁"的声明，container 是真正被创建出来的实例。它没有控制面、没有调度器，也没有常驻的 reconciler；`docker compose up` 只是一次性完成"加载模型 → 观测现状 → 比较差异 → 按依赖顺序收敛"。

> [!NOTE]
> 版本基线：**Compose v2.40.3**（`github.com/docker/compose/v2`）、**compose-go v2.9.1**（`github.com/compose-spec/compose-go/v2`），对接 Docker Engine 29 的 API。本文的加载、合并、归一化、依赖等待、配置哈希、收敛、构建与 watch 结论均以上述源码为准；CLI 参数名以当前 `docker compose --help` 为准，单机行为不套用 Swarm 语义。

## Mental Model: Project, Service, Container

![Compose：project → service → container](img/compose-model.svg)

<p style="text-align: center;">图 1. 从左到右：compose.yaml 经加载与合并成为 project，project 的 service 展开为带编号的容器，网络、卷与 secret 按 project 归属命名。</p>

三层的职责可以这样对照：

| 层级 | 它在命令里代表什么 | 落成什么 Engine 对象 |
| :-- | :-- | :-- |
| **project** | 一次命令的作用域；同机多套项目的隔离边界 | 带 `com.docker.compose.project` 标签的一组容器、网络、卷、secret/config |
| **service** | 一份运行配置 + 期望副本数 | 通常一个容器；`scale` / `deploy.replicas` 大于 1 时是多个同构容器 |
| **container** | service 的一个实例 | Docker 容器，名字默认 `<project>-<service>-<n>`，带编号、配置哈希、镜像 ID 等标签 |

Compose 的"编排"只发生在命令执行期间：它读 YAML、读当前容器列表、做比较、调 Engine API；命令结束后没有 Compose 进程留下。因此容器退出后的自愈不由 Compose 负责，而归 Engine 的 `restart` policy 管；Compose 不提供滚动更新、跨宿主调度或长期 drift 修复。

### Naming and Labels

对象命名先由 compose-go 的 `Normalize` 写入模型，再由 Compose 的创建逻辑落到 Engine：

- 顶层资源键名默认映射成 `<project>_<key>`：网络 `shop_default`、命名卷 `shop_pgdata`、secret/config 同理（代码里用下划线拼接，见 `setNameFromKey`）；设置 `external: true` 且没写 `name` 时，直接使用 key 本身。
- 容器名默认是 `<project>-<service>-<n>`，分隔符来自 `api.Separator`（默认 `-`）；service 写了 `container_name` 时覆盖默认名，但也因此无法安全扩到多副本。
- Compose 用标签把对象归属回 project 和 service，排障时它们比对象名更可靠：

| 标签 | 含义 |
| :-- | :-- |
| `com.docker.compose.project` | 所属 project 名 |
| `com.docker.compose.service` | 所属 service 名 |
| `com.docker.compose.container-number` | service 内副本编号 |
| `com.docker.compose.project.config_files` | 本次加载的 compose 文件列表 |
| `com.docker.compose.project.working_dir` | project 工作目录 |
| `com.docker.compose.oneoff` | `True` 表示 `docker compose run` 创建的一次性容器 |
| `com.docker.compose.config-hash` | service 配置哈希，决定是否需要 recreate |
| `com.docker.compose.image` | 创建容器时使用的本地镜像 ID，镜像变化时用于触发 recreate |

### Project Name Resolution

project 名不是"当前目录名"这么简单，它的优先级是：

1. 命令行 `-p` / `--project-name`；
2. 环境变量 `COMPOSE_PROJECT_NAME`（shell 环境或 `.env`）；
3. compose 文件顶层 `name:`（未插值前先扫描，再按插值开关展开）；
4. 工作目录 basename。

最终名字会经过 `NormalizeProjectName`：转小写，只保留 `[a-z0-9_-]`，去掉开头的 `_-`。也就是说 `My App` 会变成 `myapp`；显式 `-p Bad.Name` 则直接报 invalid project name，而不是悄悄纠正。project 名决定资源前缀与标签过滤，CI 里不要依赖 checkout 目录名，否则改个路径就会变成一套新栈。

## Loading Pipeline: From YAML to Project

![Compose 加载管线：从多个 YAML 到可执行的 Project](img/compose-load.svg)

<p style="text-align: center;">图 2. 从左到右：文件发现 → 单文件变换 → Normalize → 选择与裁剪；每一步的先后顺序都会改变最终配置。</p>

### Discovery, Env Files and Interpolation

未显式传 `-f` 或设置 `COMPOSE_FILE` 时，compose-go 从当前目录向上查找 `compose.yaml` / `compose.yml` / `docker-compose.yaml` / `docker-compose.yml`，找到后还会自动把同目录的 `compose.override.yaml`（或 `.yml`）追加到文件列表；显式 `-f` 时只按传入顺序加载，不会自动追加默认 override。

`.env` 默认从 project 工作目录加载（可用 `COMPOSE_DISABLE_ENV_FILE=true` 关闭；`--env-file` 可指定其他文件）。它只服务于 YAML 里的 `${VAR}` 插值，不会自动注入容器；要注入容器用 `env_file:` 或 `environment:`。优先级上，shell 环境变量先写入 `ProjectOptions.Environment`，`.env` 再以"只补缺失键"的方式合并，所以 **shell 环境 > `.env`**。插值支持 `${VAR:-default}`、`${VAR:?err}`、`${VAR-default}`、`${VAR:+alt}` 等写法，`$$` 转义成字面 `$`。

### Merge, Extends and Include

真正决定"多文件如何变成一棵配置树"的是 `processRawYaml`：

```go
// compose-go loader/loader.go
processRawYaml := func(raw interface{}, processors ...PostProcessor) error {
	converted, err := convertToStringKeysRecursive(raw, "")
	if err != nil {
		return err
	}
	cfg, ok := converted.(map[string]interface{})
	if !ok {
		return errors.New("top-level object must be a mapping")
	}

	if opts.Interpolate != nil && !opts.SkipInterpolation {
		cfg, err = interp.Interpolate(cfg, *opts.Interpolate)
		if err != nil {
			return err
		}
	}

	fixEmptyNotNull(cfg)

	if !opts.SkipExtends {
		err = ApplyExtends(ctx, cfg, opts, ct, processors...)
		if err != nil {
			return err
		}
	}

	for _, processor := range processors {
		if err := processor.Apply(dict); err != nil {
			return err
		}
	}

	if !opts.SkipInclude {
		included = append(included, file.Filename)
		err = ApplyInclude(ctx, workingDir, environment, cfg, opts, included)
		if err != nil {
			return err
		}
	}

	dict, err = override.Merge(dict, cfg)
	if err != nil {
		return err
	}

	dict, err = override.EnforceUnicity(dict)
	if err != nil {
		return err
	}

	if !opts.SkipValidation {
		if err := schema.Validate(dict); err != nil {
			return fmt.Errorf("validating %s: %w", file.Filename, err)
		}
		if _, ok := dict["version"]; ok {
			opts.warnObsoleteVersion(file.Filename)
			delete(dict, "version")
		}
	}

	dict, err = transform.Canonical(dict, opts.SkipInterpolation)
	if err != nil {
		return err
	}

	dict = OmitEmpty(dict)

	// Canonical transformation can reveal duplicates, typically as ports can be a range and conflict with an override
	dict, err = override.EnforceUnicity(dict)
	return err
```

这段顺序有几个直接后果：

- **插值在 merge 之前**：每个文件先独立展开 `${VAR}`，所以 override 文件里的变量只能来自环境或 `.env`，不能引用基础文件里定义的服务字段；跨文件引用字段靠 YAML anchor 或 merge 后的语义，而不是 `${...}`。
- **extends → include → merge**：`extends` 在同一文件或引用的 compose 文件里继承 service 片段，`include` 把外部文件作为子项目纳入当前模型，最后 `override.Merge` 按 Compose 合并规则把当前文件覆盖上去。
- **schema 校验在 Canonical 之前**：`version` 字段已废弃，加载时会给出告警并从模型里删除；`Canonical` 会把端口范围等语法展开成规范结构，可能产生新的重复项，所以 `EnforceUnicity` 在合并后和 Canonical 后各跑一次。
- **`OmitEmpty` 最后清理空值**：`docker compose config` 输出的就是这一步之后的规范形态；排障时先用 `docker compose config` 看最终模型，而不是猜多文件合并结果。

### Normalization and Selection

`loader.Normalize` 把语法糖翻译成显式字段，并补齐隐式依赖与默认值：

- `build.context` 默认 `.`，`build.dockerfile` 默认 `Dockerfile`（除非用了 `dockerfile_inline`）；
- `pull_policy: if_not_present` 归一成 `missing`；
- `links` 为被链接服务注入 `depends_on`，`condition: service_started`、`required: true`、`restart: true`；
- `network_mode` / `ipc` / `pid` / `uts` / `cgroup` 指向 `service:<name>` 时，注入该服务的隐式依赖（`restart: true`）；`volumes_from` 指向服务时也注入依赖，但 `restart: false`；
- 卷的容器内 `target` 做 `path.Clean`，避免 `/data/` 与 `/data` 被当成两个目标；
- 如果有 service 没有显式声明 `networks`，模型会补一个隐式的 `default` 网络；资源的 `name` 字段也在这一步写成 `<project>_<key>`。

CLI 拿到规范化模型后，还要做一次"按本次命令裁剪"：

```go
// compose cmd/compose/compose.go
project, err := options.LoadProject(ctx)
if err != nil {
	return nil, metrics, err
}

if project.Name == "" {
	return nil, metrics, errors.New("project name can't be empty. Use `--project-name` to set a valid name")
}

project, err = project.WithServicesEnabled(services...)
if err != nil {
	return nil, metrics, err
}

for name, s := range project.Services {
	s.CustomLabels = map[string]string{
		api.ProjectLabel:     project.Name,
		api.ServiceLabel:     name,
		api.VersionLabel:     api.ComposeVersion,
		api.WorkingDirLabel:  project.WorkingDir,
		api.ConfigFilesLabel: strings.Join(project.ComposeFiles, ","),
		api.OneoffLabel:      "False", // default, will be overridden by `run` command
	}
	if len(o.EnvFiles) != 0 {
		s.CustomLabels[api.EnvironmentFileLabel] = strings.Join(o.EnvFiles, ",")
	}
	project.Services[name] = s
}

project, err = project.WithSelectedServices(services)
if err != nil {
	return nil, tracing.Metrics{}, err
}

if !o.All {
	project = project.WithoutUnnecessaryResources()
}
return project, metrics, err
```

几个容易混淆的点：

- `WithServicesEnabled(services...)` 会激活**显式点名服务的 profile**；只传 `--profile debug` 时按 profile 集合启用；没有任何 profile 的 service 永远启用，`*` 匹配所有 profile。被禁用的 service 进入 `DisabledServices`，仍留在模型里供引用检查，但不会被创建。
- 这里给每个 service 写入 `CustomLabels`（project、service、version、working_dir、config_files、oneoff=False、可选 environment_file），后面创建容器时会合并到容器 labels，这是后续所有观测与归属判断的基础。
- `WithSelectedServices` 按 `depends_on` 展开依赖闭包；`--no-deps` 用 `IgnoreDependencies` 只保留目标服务。`WithoutUnnecessaryResources` 在没有 `--all` 时裁掉当前未引用到的网络、卷、secret、config 和 model，避免对无关资源做创建/删除。
- `docker compose config` 走同一套加载管线，只是最终渲染为规范 YAML；加 `--hash web` 会用同一 `ServiceHash` 算法打印配置哈希（该模式跳过环境解析，若 service 使用 `env_file` 展开，以运行期容器标签为准），适合快速观察配置是否变化。

## Dependencies and Startup Ordering

`depends_on` 的值是 `ServiceDependency`：`condition`、`restart`、`required` 三个字段（`required` 默认 true）。它表达的是启动顺序与等待条件，不是服务发现，也不代表依赖在运行期一直健康。

### Conditions and Failure Semantics

| condition | Compose 做什么 | 不做什么 |
| :-- | :-- | :-- |
| `service_started`（默认） | 通过依赖拓扑排序保证依赖先执行 start | 不等进程就绪、不等端口监听、不等健康检查 |
| `service_healthy` | 轮询依赖容器的健康状态，全部 healthy 后才继续 | 依赖没有定义 `healthcheck` 会直接报错 `has no healthcheck configured` |
| `service_completed_successfully` | 等待依赖容器退出且退出码为 0 | 不适用于长期运行的服务；非 0 退出按失败处理 |

等待逻辑在 `waitDependencies` 里，按 condition 并发轮询；`service_started` 因为已经由依赖排序保证，`shouldWaitForDependency` 直接返回 false，不进入轮询：

```go
// compose pkg/compose/convergence.go
func (s *composeService) waitDependencies(ctx context.Context, project *types.Project, dependant string, dependencies types.DependsOnConfig, containers Containers, timeout time.Duration) error {
	if timeout > 0 {
		withTimeout, cancelFunc := context.WithTimeout(ctx, timeout)
		defer cancelFunc()
		ctx = withTimeout
	}
	eg, _ := errgroup.WithContext(ctx)
	w := progress.ContextWriter(ctx)
	for dep, config := range dependencies {
		if shouldWait, err := shouldWaitForDependency(dep, config, project); err != nil {
			return err
		} else if !shouldWait {
			continue
		}

		waitingFor := containers.filter(isService(dep), isNotOneOff)
		w.Events(containerEvents(waitingFor, progress.Waiting))
		if len(waitingFor) == 0 {
			if config.Required {
				return fmt.Errorf("%s is missing dependency %s", dependant, dep)
			}
			logrus.Warnf("%s is missing dependency %s", dependant, dep)
			continue
		}
```

从这段入口可以看到实现边界：等待按服务并行放进 `errgroup`，依赖容器缺失时 `required: true` 直接报错、`required: false` 只告警并继续；真正的健康/退出条件在循环里以 500ms ticker 轮询，`service_healthy` 与 `service_completed_successfully` 在 `required: false` 下失败会降级成 warning，不会把整个 `up` 顶掉。`timeout` 为 0 表示不额外限制，依赖等待会一直持续到条件满足或命令上下文被取消。

`docker compose up --wait` 复用同一个 `waitDependencies`，但把所有 service 当作待等待对象：有 `healthcheck` 的按 healthy 等，没有 `healthcheck` 的按 running 等（`isServiceHealthy` 的 `fallbackRunning=true`）；如果某个服务被别的服务以 `service_completed_successfully` 依赖，则等它退出码为 0。`--wait-timeout N` 超时会返回 `application not healthy after ...`，并且 `--wait` 不能和 `--watch`、`--abort-on-container-exit` 等参数同用。

### Restart Propagation

`depends_on.<dep>.restart: true` 控制的不是启动顺序，而是"依赖变化时要不要连带重启/重建我"：

- `docker compose up` 重建某个 service 前，`stopDependentContainers` 会找出所有 `restart: true` 依赖它的下游容器先停掉；等下游轮到自己的 `ensureService` 时再被启动，所以视觉上是"依赖重建 → 下游跟着重启"。
- `docker compose restart db` 先过滤每个 service 的 `DependsOn`，只保留 `Restart: true` 的边，再按 `IncludeDependents` 选出下游，然后按依赖顺序重启。没有 `restart: true` 的下游不会被 `restart db` 带着动。
- 这是单向的：依赖挂了不会自动重启上游；长期的自愈仍交给应用重试、健康检查和 Engine restart policy。

## Convergence: How `up` Reconciles

![Compose up：观测 → 比较 → 收敛](img/compose-convergence.svg)

<p style="text-align: center;">图 3. 从左到右：期望 Project → 观测当前容器 → 比较哈希/镜像/网络卷 → 按依赖顺序收敛。</p>

`docker compose up` 分成 `create` 与 `start` 两步：`create` 准备镜像、网络、卷并按差异创建/重建/删除容器；`start` 按依赖顺序启动并执行等待条件。`docker compose create` 只执行前半段。

### Observed State and Orphans

`Create` 里的 `create` 是所有收敛动作的总入口：

```go
// compose pkg/compose/create.go
func (s *composeService) create(ctx context.Context, project *types.Project, options api.CreateOptions) error {
	if len(options.Services) == 0 {
		options.Services = project.ServiceNames()
	}

	err := project.CheckContainerNameUnicity()
	if err != nil {
		return err
	}

	err = s.ensureImagesExists(ctx, project, options.Build, options.QuietPull)
	if err != nil {
		return err
	}

	err = s.ensureModels(ctx, project, options.QuietPull)
	if err != nil {
		return err
	}

	prepareNetworks(project)

	networks, err := s.ensureNetworks(ctx, project)
	if err != nil {
		return err
	}

	volumes, err := s.ensureProjectVolumes(ctx, project, options.AssumeYes)
	if err != nil {
		return err
	}

	var observedState Containers
	observedState, err = s.getContainers(ctx, project.Name, oneOffInclude, true)
	if err != nil {
		return err
	}
	orphans := observedState.filter(isOrphaned(project))
	if len(orphans) > 0 && !options.IgnoreOrphans {
		if options.RemoveOrphans {
			err := s.removeContainers(ctx, orphans, nil, nil, false)
			if err != nil {
				return err
			}
		} else {
			logrus.Warnf("Found orphan containers (%s) for this project. If "+
				"you removed or renamed this service in your compose "+
				"file, you can run this command with the "+
				"--remove-orphans flag to clean it up.", orphans.names())
		}
	}

	// Temporary implementation of use_api_socket until we get actual support inside docker engine
	project, err = s.useAPISocket(project)
	if err != nil {
		return err
	}

	return newConvergence(options.Services, observedState, networks, volumes, s).apply(ctx, project, options)
}
```

执行顺序值得逐条读：

1. 先校验 `container_name` 的唯一性（多个 service 写同一个自定义名会在动 Docker 之前失败）。
2. `ensureImagesExists` 处理镜像：按 `pull_policy` 决定拉取还是构建（见后文）。
3. `prepareNetworks` 先写入网络标签，`ensureNetworks` / `ensureProjectVolumes` 创建缺失资源；已存在的网络如果配置哈希不一致会被判定为 diverged。
4. `getContainers(..., oneOffInclude, true)` 拉取该项目下全部容器，`isOrphaned` 把两类对象视为孤儿：service 不在当前 project 的容器，以及 **已退出或 dead 的一次性容器（`oneoff=True`）**。默认只告警；`--remove-orphans` 才会删除，`--ignore-orphans` 连告警都跳过。
5. 新的 `convergence` 构造时用 `isNotOneOff` 过滤掉一次性容器，所以 `run` 创建的容器不会参与常规 service 的副本计数，也不会被当作多余副本缩容。
6. 最后 `convergence.apply` 按 `InDependencyOrder` 逐个 service 调用 `ensureService`。

### Config Hash and Recreate Decisions

`ensureService` 先取期望副本数与观测容器列表，再对每个容器调用 `mustRecreate`：

```go
// compose pkg/compose/convergence.go
func (c *convergence) mustRecreate(expected types.ServiceConfig, actual container.Summary, policy string) (bool, error) {
	if policy == api.RecreateNever {
		return false, nil
	}
	if policy == api.RecreateForce {
		return true, nil
	}
	configHash, err := ServiceHash(expected)
	if err != nil {
		return false, err
	}
	configChanged := actual.Labels[api.ConfigHashLabel] != configHash
	imageUpdated := actual.Labels[api.ImageDigestLabel] != expected.CustomLabels[api.ImageDigestLabel]
	if configChanged || imageUpdated {
		return true, nil
	}

	if c.networks != nil && actual.State == "running" {
		if checkExpectedNetworks(expected, actual, c.networks) {
			return true, nil
		}
	}

	if c.volumes != nil {
		if checkExpectedVolumes(expected, actual, c.volumes) {
			return true, nil
		}
	}

	return false, nil
}
```

`mustRecreate` 比较的是三组东西：

- 容器的 `com.docker.compose.config-hash` 标签与 `ServiceHash(expected)` 是否一致；
- 容器的 `com.docker.compose.image` 标签与期望的本地镜像 ID 是否一致；
- 容器的网络端点集合、挂载卷是否与期望一致（网络/卷配置变化也会触发重建）。

如果传给 `up` 的策略是 `never`（`--no-recreate`）就一律不重建，`force`（`--force-recreate`）就一律重建，默认策略是 `diverged`。这里的"配置哈希"只覆盖部分字段：

```go
// compose pkg/compose/hash.go
func ServiceHash(o types.ServiceConfig) (string, error) {
	// remove the Build config when generating the service hash
	o.Build = nil
	o.PullPolicy = ""
	o.Scale = nil
	if o.Deploy != nil {
		o.Deploy.Replicas = nil
	}
	o.DependsOn = nil
	o.Profiles = nil

	bytes, err := json.Marshal(o)
	if err != nil {
		return "", err
	}
	return digest.SHA256.FromBytes(bytes).Encoded(), nil
}
```

`ServiceHash` 在 JSON 序列化前显式清空了 `Build`、`PullPolicy`、`Scale`、`Deploy.Replicas`、`DependsOn`、`Profiles`。这解释了几种日常现象：

- 只改 `scale`、`deploy.replicas`、`depends_on`、`profiles` 不会触发既有容器 recreate；副本数变化走单独的 scale up/down 路径。
- 只改 `build` 配置不会仅凭哈希触发 recreate；只有重新构建导致本地镜像 ID 变化，`com.docker.compose.image` 标签不一致时才会重建。
- 改 `pull_policy` 本身不重建容器；需要拉取新镜像并更新镜像 ID 后才会触发 recreate。默认 `pull_policy: missing` 下，本地已有同名镜像时 `up` 不会自动拉新 tag。
- `container_name` 变化、命令、环境变量、挂载、端口、健康检查等进入哈希的字段变化会触发 recreate；`docker compose restart` 不重读这些变化，只重启现有容器。

排查"为什么又重建了"时，直接对照两个标签：

```bash
docker compose config --hash web
docker inspect -f '{{index .Config.Labels "com.docker.compose.config-hash"}}' shop-web-1
docker inspect -f '{{index .Config.Labels "com.docker.compose.image"}}' shop-web-1
```

### Scale and Recreate Order

`ensureService` 的容量变化和重建顺序在源码中是固定的：

- 期望副本数由 `getScale` 取得：`scale` 与 `deploy.replicas` 在 compose-go 的校验里互相同步；如果 `container_name` 非空还想要多副本，会直接报错而不是悄悄覆盖容器名。
- 现有容器先按"过期优先 → 容器编号从大到小"排序，数量超过期望的直接 `stopAndRemoveContainer` 缩容；由于优先淘汰过期容器，缩容时能尽量保住已经收敛的副本。
- 需要重建的容器先停掉 `restart: true` 的下游，再 `recreateContainer`；同一 service 内的重建与缩容用 `errgroup` 并行，不同 service 之间由依赖顺序串行。
- 数量不足时按 `nextContainerNumber` 补建，传入 `UseNetworkAliases: true` 和合并后的 labels；创建与启动是分开的，`create` 完成后再由 `start` 阶段按依赖顺序启动。
- 任何阶段失败都会立即返回；Compose 不会自动回滚到上一版容器，也不会在失败后继续尝试修复。需要回滚就回到上一版配置/镜像 digest 再执行 `up -d`。

## Networks, Volumes, Secrets and Configs

### Networks and Service Discovery

- service 没显式写 `networks` 时，Normalize 会补 `default` 网络；project 默认网络名是 `<project>_default`。`external: true` 的网络只连接、不创建，也不随 `down` 删除。
- 容器加入网络时，`getAliases` 会写入三类别名：容器名、service 名（`UseNetworkAliases` 为 true 时）以及 `networks.<name>.aliases` 中声明的名字。因此内嵌 DNS 里 `web` 解析到所有 `web` 副本，容器名可用于单实例定位；服务名不是静态 IP，副本变化后解析结果会变化。
- `network_mode: service:db` 共享 `db` 的网络 namespace，Normalize 会注入对 `db` 的依赖（`restart: true`），此时该 service 不能再声明 `ports` 或加入其他网络。
- `ports` 才会向宿主发布端口；`expose` 只是镜像元数据/内部声明。多副本时若每个副本都绑定同一个宿主端口会冲突，生产上要么不给 Compose service 直接发布固定宿主端口，要么前面挂反向代理并按需扩副本。

### Volumes and Bind Mounts

- 顶层声明并挂载的命名卷默认名 `<project>_<key>`，实际数据在 Docker 管理的卷目录；`down` 不带 `-v` 时保留，带 `-v` 时删除所有非 external 的项目卷，并清掉容器上的匿名卷。
- bind mount 的相对路径相对 project 工作目录解析，不是相对当前 shell；`docker compose -f /opt/shop/compose.yaml` 从别处执行时，工作目录默认取第一个 compose 文件所在目录（`--project-directory` 可显式覆盖）。
- `volumes_from` 引用其他 service 时 Normalize 会补依赖但 `restart: false`；引用 `container:` 形式时不会生成 service 依赖。
- 卷与网络配置也有独立的哈希（`VolumeHash` / `NetworkHash`）；已存在的卷不会因为配置变化被自动删除，而网络配置哈希不一致会被判定为 diverged，Compose 会移除并重建该项目网络（挂在网络上的项目容器会受影响），项目卷的生命周期由 `down -v` / 手工 `docker volume rm` 控制。

### Secrets and Configs on a Single Host

单机 Compose 没有 Swarm 的 Raft secret store，`secrets` / `configs` 走两条不同路径：

- **file 来源**：`buildContainerSecretMounts` 把宿主文件以只读 bind mount 挂进容器。secret 默认目标 `/run/secrets/<source>`，`target` 不是绝对路径时也补 `/run/secrets/` 前缀；config 通过 `buildMount` 挂载，默认目标规则由 `setDefaultTarget` 决定。`uid`/`gid`/`mode` 在 bind mount 路径上**会被忽略并打印 warning**，不会改变宿主文件属主或权限。
- **environment / content 来源**：`injectSecrets` / `injectConfigs` 在容器 start 前调用 `CopyToContainer`，把内容按 tar 写入容器可写层；`environment` 来源从 project 环境变量读取值后写入。因此它要求容器根文件系统可写——service 设了 `read_only: true` 会直接报错，提示 `file` 是唯一可用来源。
- `external: true` 的 secret、`driver` / `template_driver` 在单机 Compose 都不支持，会直接报错；secret 文件不存在只 warning，真正启动时 bind mount 仍可能失败。
- 无论哪种来源，secret 都不是加密存储：`docker inspect` / 容器内文件系统 / 镜像层都可能暴露内容；不要把密钥写进 `environment:`、提交 `.env` 或 `compose.yaml`，也不要把 `docker.sock` 挂给业务容器。

## Build and Image Pull Path

### Pull Policies

`ensureImagesExists` 先列本地镜像，再由 `mustPull` 根据 `pull_policy` 决定是否拉取：

| `pull_policy` | 行为 |
| :-- | :-- |
| 缺省 / `missing` / `if_not_present` | 本地没有该镜像才拉 |
| `always` | 每次执行都拉取（`up --pull always` 也为此效果） |
| `never` | 不拉取，本地没有就失败（除非可构建） |
| `build` | 不走拉取，强制走构建路径；`docker compose up --build` 会把选中 service 的 policy 设为 `build` |
| `daily` / `weekly` / `every_<duration>` | 映射为 `refresh`：按本地镜像的 `LastTagTime` 与间隔判断是否过期，过期才拉 |

拉取失败时，如果该镜像对应一个可构建的 service（自身有 `build`，或另一个 service 用同一个 image 名并提供 `build`），Compose 会吞掉 pull 错误并转入构建；否则返回失败。

### Build: Bake and Internal Builder

Compose v2.40 默认把构建交给 Buildx Bake。`buildWithBake` 决定是否走 bake：

```go
// compose pkg/compose/build_bake.go
func buildWithBake(dockerCli command.Cli) (bool, error) {
	b, ok := os.LookupEnv("COMPOSE_BAKE")
	if !ok {
		b = "true"
	}
	bake, err := strconv.ParseBool(b)
	if err != nil {
		return false, err
	}
	if !bake {
		if ok {
			logrus.Warnf("COMPOSE_BAKE=false is deprecated, support for internal compose builder will be removed in next release")
		}
		return false, nil
	}

	enabled, err := dockerCli.BuildKitEnabled()
	if err != nil {
		return false, err
	}
	if !enabled {
		logrus.Warnf("Docker Compose is configured to build using Bake, but buildkit isn't enabled")
		return false, nil
	}

	_, err = manager.GetPlugin("buildx", dockerCli, &cobra.Command{})
	if err != nil {
		if errdefs.IsNotFound(err) {
			logrus.Warnf("Docker Compose is configured to build using Bake, but buildx isn't installed")
			return false, nil
		}
		return false, err
	}
	return true, err
}
```

默认 `COMPOSE_BAKE=true`；显式设为 `false` 虽然仍可退回 Compose 内置 builder，但会打印 deprecation 告警，且内部 builder 会在后续版本移除。要走 bake，还需要 Docker 开启 BuildKit，并且安装 buildx 插件（`doBuildBake` 进一步要求 buildx 版本不低于 0.17）。实际执行时 Compose 生成一份 bake 配置，通过 `buildx bake --file - --progress rawjson --metadata-file ...` 调用，再读取 metadata 中的镜像 ID 回填 `com.docker.compose.image` 标签；服务级 `build.secrets` 在 BuildKit 路径通过 session secret provider 注入，classic builder 不支持 build secrets，`uid`/`gid`/`mode` 对 BuildKit secret 也会告警忽略。

因此构建链路的职责边界是：

- Compose 负责把 service 的 `build` 转成 Buildx Bake target、处理多服务并行/依赖和 build args/secret 上下文；
- Buildx / BuildKit 负责 Dockerfile 到 LLB 的转换、缓存、多平台、attestation 与导出（详见 [Dockerfile](/docs/CS/Container/Docker/Dockerfile.md)、[BuildKit](/docs/CS/Container/Docker/buildkit.md)、[Buildx](/docs/CS/Container/Docker/buildx.md)）；
- `docker compose up` 默认不会在你改了 Dockerfile 后自动重构建，要么 `--build`，要么先 `docker compose build` 再 `up`。

## Watch and the Developer Loop

`develop.watch` 只服务于开发闭环，`docker compose watch`（或 `up --watch`）监听文件事件并按规则执行动作。`watchRule.Matches` 的匹配顺序是：先确认事件路径位于 `path` 之下，再检查 `include` 规则，再检查 `ignore` 规则，最后计算 `target` 下的相对容器路径。

| action | 触发行为 |
| :-- | :-- |
| `sync` | 把改动文件复制/同步进运行中的容器（不重启） |
| `rebuild` | 重新构建镜像并重建容器 |
| `restart` | 只重启容器，不重新构建 |
| `sync+restart` | 先同步文件，再重启容器 |
| `sync+exec` | 先同步文件，再在容器内执行规则里的 `exec` 命令 |

一个 batch 内的执行顺序在 `handleWatchBatch` 中是固定的：先 `rebuild`，再逐个 service `sync`，再 `restart`，最后把匹配到的 `exec` 去重后并发执行。`restart` 调用的是 Compose 的 `restart` 路径，所以会带上 `depends_on.restart: true` 的下游；`sync` 规则若与已有 bind mount 路径重叠，Compose 会告警并跳过监控，因为该路径本来就被宿主目录实时映射进容器。初始同步也会忽略 bind mount 路径和 `.git` 等忽略项。

Watch 只是开发时减少手工 `build + up` 的便利层：生产发布仍应走显式构建、镜像 digest 固定和 `up -d --wait`，不要把宿主机源码目录或 `watch` 进程留在生产机。

## Lifecycle Commands and Hooks

### `up`, `start`, `stop`, `restart`, `down`

- `up` = `create` + `start`（+ 可选 `--wait`）。`create` 只创建/重建容器和资源，不启动进程；`start` 按依赖顺序启动并执行 `post_start`、依赖等待。
- `stop` 对容器发 SIGTERM，超过 `-t/--timeout` 后 SIGKILL；Compose 的 `stop` 会先执行 service 的 `pre_stop` hook。
- `restart` 调 Engine 的 `ContainerRestart`，不重新读取镜像或配置；重启前执行 `pre_stop`，重启后执行 `post_start`。带 `depends_on.restart: true` 的下游会一起按依赖顺序重启。
- `down` 按逆依赖顺序删除容器（先下游后上游），默认只删除当前 compose 文件声明的 service 容器；加 `--remove-orphans` 才把孤儿容器和已退出的一次性容器一起纳入，`--rmi` 按策略删镜像，`-v` 删除非 external 的项目卷和匿名卷。外部网络、外部卷始终不删；bind mount 的宿主文件从不删除。
- `pause` / `unpause` 走 Engine 的 cgroup freezer 冻结进程，不是发 SIGSTOP，也不释放内存或端口，不能当"停服务"用。

### `run` and `exec`

`docker compose run` 会创建一个带 `com.docker.compose.oneoff=True` 的新容器，默认不发布 service 的 `ports`（避免和已在运行的副本抢宿主端口），并先启动依赖，适合迁移脚本或一次性命令；`--service-ports` 才发布 service 声明的端口，`--publish` 可临时加端口，`--no-deps` 跳过依赖启动，`--rm` 退出即删容器。`exec` 则是在已经运行的服务容器里通过 Engine exec 新起进程，不创建新容器、不启动依赖；容器没有可执行 shell 时 `exec` 进不去，排障要回到宿主 `nsenter` 或换用带调试工具的镜像。

`run` 退出后若没加 `--rm`，容器处于 exited 状态且 `oneoff=True`，下次 `up` 的孤儿检测会把它识别为孤儿并给出告警，`down --remove-orphans` 可以清理。Hook 的实现不是新容器：`runHook` 对已有容器调用 `ContainerExecCreate` / `ContainerExecAttach`，非 0 退出码会让命令失败；基线只支持 `post_start` 和 `pre_stop` 两个字段，不存在 `pre_start` / `post_stop`。

## Production Practices

### Project and Release Management

- **显式固定 project 名**：在 compose 文件写顶层 `name:`，部署脚本再传 `-p` 或 `COMPOSE_PROJECT_NAME`。不要把 project 名留给目录名，否则换发布目录或 CI 工作区就会创建第二套容器/网络/卷。
- **显式固定工作目录**：`docker compose -f /opt/shop/compose.yaml --project-directory /opt/shop`，保证 bind mount 相对路径、`.env` 和 config hash 中的 working_dir 稳定。
- **配置先渲染再上机**：CI 执行 `docker compose config -q`（以及 `-f` 多文件的同参数校验）确认合并/插值合法；需要审计时保存 `docker compose config` 输出，但注意里面可能包含插值后的敏感值，别上传制品库。
- **镜像用 digest 固定**：生产 service 写 `image: registry.example.com/app@sha256:...`（或 CI 生成变量后锁定 digest），避免 `latest` 与可漂移 tag；发布前 `docker compose pull`，再用 `docker compose up -d --wait --remove-orphans`。
- **Compose 不做滚动更新**：`up -d` 重建同一 service 的容器时没有滚动发布、没有就绪门禁、也没有自动回滚；要零停机需要外部负载均衡 + 蓝绿/多 project 切换，或改用 Swarm/Kubernetes。Compose 适合单机、边缘节点、测试环境和开发闭环。

### Resource, Logging and Restart Settings

- **资源限制**：单机 Compose 会把 `deploy.resources.limits.memory` / `cpus` / `pids` 映射到容器 HostConfig，也会映射 `deploy.resources.reservations.memory` 和 devices（GPU/设备）；`mem_limit`、`cpus` 等旧字段同样有效，但不能和 `deploy.resources` 写互相冲突的值（compose-go 的一致性校验会拒绝 `scale` 与 `deploy.replicas`、`cpus` 与 `deploy.resources.limits.cpus` 等冲突）。`deploy.placement`、`update_config`、`rollback_config` 只属于 Swarm，单机不会生效。
- **重启策略**：`restart: unless-stopped` 与 `deploy.restart_policy` 都能用；后者只映射 `condition` 与 `max_attempts`，`delay` / `window` 不是单机 Engine restart policy 的字段，不要依赖它们做退避。两者同时写时后者在转换逻辑里覆盖前者，最好只选一个并保持 compose-go 校验通过。
- **日志轮转必须显式配置**：默认 `json-file` 不设上限时容器日志会持续吃宿主磁盘。生产在 service 上写清楚：

```yaml
services:
  web:
    logging:
      driver: json-file
      options:
        max-size: "50m"
        max-file: "5"
```

  在日志驱动较慢或 stdout 突增时，给 `json-file` / `local` 配置 `mode: non-blocking` 与 `max-buffer-size`，避免应用写 stdout 被日志驱动反压阻塞；如果日志要走集中采集，优先用 `local` 或直接配 `journald` / `fluentd` / `syslog` 驱动，并给采集端设置背压与磁盘上限。`docker compose logs` 只反映当前 Engine 日志驱动能读到的内容，日志被轮转或换成不支持读取的驱动后，历史日志要去集中采集端看。
- **健康检查与重启联动**：`healthcheck` 的 `start_period` 给慢启动留窗口，`interval` / `timeout` / `retries` 决定 unhealthy 判定；Engine 的 restart policy 不会因为 healthy/unhealthy 切换而重启容器（Docker 没有"unhealthy 自动重启"），需要外部探针或编排系统处理。

### Upgrade, Rollback and Data Safety

1. 新镜像先 `docker compose pull`（或 CI 先推 digest），再 `docker compose up -d --wait --remove-orphans`；`--wait` 会等全部 service running/healthy，失败时脚本应停止发布并保留日志。
2. 回滚就是把 compose 文件/环境里的镜像 digest 或配置改回上一版，再执行 `up -d --wait`；Compose 会按 config hash / image ID 触发 recreate，不会自动回滚，也不会保留旧容器。
3. 有数据库的栈把迁移拆成一次性 service 或脚本：用 `depends_on: db: condition: service_healthy` 等数据库就绪，迁移 service 不对外发布端口，主服务再以 `service_completed_successfully` 依赖迁移完成；不要在应用启动脚本里隐式并发跑迁移。
4. 升级前备份命名卷/外部数据库。`down -v` 会删除非 external 的项目卷，生产脚本禁止无脑带 `-v`；外部卷用 `external: true` 明确标注"生命周期不归 Compose 管"。
5. `docker compose down` 之后再 `up` 会重建网络和容器，但不会删除 external 资源；如果只更新某个 service，用 `docker compose up -d --no-deps web` 可避免动依赖，但更推荐让配置哈希自然驱动收敛。

### Debugging a Recreate

- **先看期望模型**：`docker compose config` 看合并后的最终配置；`docker compose config --hash <service>` 用同一 `ServiceHash` 算法给出参考哈希（跳过环境解析，使用 `env_file` 时以运行期标签为准）。
- **再看实际标签**：`docker inspect` 对照 `com.docker.compose.config-hash`、`com.docker.compose.image`、`com.docker.compose.project.config_files`，能直接判断是配置变了、镜像 ID 变了，还是启动参数来自另一份 compose 文件。
- **看依赖为什么没起来**：`docker compose ps -a` 看退出码与健康状态；`docker compose logs <dep>` 看依赖进程；`service_healthy` 报 `has no healthcheck configured` 说明依赖没定义 healthcheck，`optional dependency ... is unhealthy` 说明 `required: false` 被触发了降级。
- **看孤儿与端口**：`docker compose up` 的孤儿告警说明有旧 service 容器或退出的一次性容器残留；`--remove-orphans` 清理前先确认不是误删另一个 project 的容器（标签过滤按 project 名）。端口冲突先查 `docker compose ps` 与宿主监听，再决定是否用 `--scale` 前移除固定宿主端口。
- **不要用 `docker compose restart` 验证配置变更**：它不会重建容器，也不会应用新镜像或新环境变量；验证配置或镜像变更用 `up -d`（必要时 `--force-recreate`），验证纯进程重启才用 `restart`。

## Pitfalls

- **把 `depends_on` 当就绪探针**：默认 `service_started` 只保证启动顺序；需要就绪用 `service_healthy` + 真 healthcheck，或让应用做重试/退避。
- **以为 `deploy` 全部不生效**：单机的 `deploy.replicas`、`deploy.resources.limits`、`deploy.restart_policy`（condition/max_attempts）是生效的；真正不生效的是 placement、update_config、rollback_config 等 Swarm 概念。
- **以为改 `scale` 会重建容器**：`ServiceHash` 剔除了 scale/replicas，数量变化只做 scale up/down；改 `depends_on`、`profiles`、`pull_policy` 同理，不会触发既有容器 recreate。
- **镜像 tag 更新但没拉**：默认 `pull_policy: missing` 下本地已有同名 tag 不会自动更新；发布脚本要先 `pull` 或用 `pull_policy: always` / digest。
- **把 `docker compose restart` 当发布命令**：它不读新镜像、不重建、不更新配置；只重启现有容器，且会带 `restart: true` 的下游。
- **`container_name` + 多副本**：`getScale` 会直接报错；自定义容器名还会破坏跨 project 隔离和 DNS 别名推断。
- **`down -v` 当清理命令**：会删项目命名卷和匿名卷；bind mount 宿主目录不归 Compose 管，`down -v` 也不会帮你备份。
- **`read_only: true` 配 environment secret/config**：environment/content 来源在启动时要 `CopyToContainer` 写入可写层，只读根文件系统会失败；改用 file 来源只读挂载。
- **`secrets` 当加密存储**：单机 Compose 只是文件挂载或启动拷贝，内容在宿主文件/容器层可见；`uid`/`gid`/`mode` 对 bind mount 会被忽略。
- **`uid`/`gid`/`mode` 对 build secrets**：BuildKit 路径同样告警忽略；需要权限控制的密钥应在构建镜像的 Dockerfile `RUN --mount` 或运行期用户/文件权限上解决。

## Reading Order

- 先看 [Dockerfile](/docs/CS/Container/Docker/Dockerfile.md) 与 [BuildKit](/docs/CS/Container/Docker/buildkit.md)，理解 Compose 的 `build` 最终交给谁；再多架构/远程构建读 [Buildx](/docs/CS/Container/Docker/buildx.md)。
- 容器生命周期、PID 1、信号与健康检查读 [Docker 生命周期](/docs/CS/Container/Docker/lifecycle.md)；网络与内嵌 DNS 细节读 [Docker 网络](/docs/CS/Container/Docker/net.md)；卷与 overlay2 读 [Docker 存储](/docs/CS/Container/Docker/storage.md)。
- 生产安全边界读 [Docker 安全](/docs/CS/Container/Docker/security.md) 与 [Docker rootless](/docs/CS/Container/Docker/rootless.md)；单机资源映射读 [Docker 性能](/docs/CS/Container/Docker/performance.md)。
- 多个 Compose service 跨宿主调度时看 [Docker Swarm](/docs/CS/Container/Docker/swarm.md)；与集群编排的边界看 [Kubernetes](/docs/CS/Container/k8s/K8s.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [Dockerfile](/docs/CS/Container/Docker/Dockerfile.md)
- [Buildx](/docs/CS/Container/Docker/buildx.md)
- [Docker 运行时](/docs/CS/Container/Docker/runtime.md)
- [Docker Swarm](/docs/CS/Container/Docker/swarm.md)
- [Kubernetes](/docs/CS/Container/k8s/K8s.md)

## References

1. [Compose file reference — Docker Docs](https://docs.docker.com/reference/compose-file/)
2. [docker compose CLI reference — Docker Docs](https://docs.docker.com/reference/cli/docker/compose/)
3. [Compose Specification — GitHub](https://github.com/compose-spec/compose-spec)
4. [docker/compose — GitHub](https://github.com/docker/compose)
5. [compose-go — GitHub](https://github.com/compose-spec/compose-go)
6. [Startup order and depends_on — Docker Docs](https://docs.docker.com/compose/how-tos/startup-order/)
7. [Environment variables and .env — Docker Docs](https://docs.docker.com/compose/how-tos/environment-variables/)
8. [Compose file merging — Docker Docs](https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/)
9. [Compose profiles — Docker Docs](https://docs.docker.com/compose/how-tos/profiles/)
10. [Use secrets in Compose — Docker Docs](https://docs.docker.com/compose/how-tos/use-secrets/)
11. [Compose watch — Docker Docs](https://docs.docker.com/compose/how-tos/file-watch/)
12. [Docker Compose production guidance — Docker Docs](https://docs.docker.com/compose/how-tos/production/)