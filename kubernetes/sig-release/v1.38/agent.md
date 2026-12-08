# Kubernetes v1.38 Agent 视角解读：Pod 成为可复用的执行环境，沙箱隔离与权限护栏再进一步

Kubernetes v1.38 预计在 2026 年 12 月 16 日发布。该版本有不少和 Agent 相关的变化：可以在运行中的 Pod 里动态增删容器（Dynamic Containers，Alpha），沙箱隔离、工作负载身份和权限控制都有一些相关的更新。

这个话题我最近也在 KCD 杭州的主会场做了分享：《从 agent-sandbox 1.0 到 Dynamic Containers：Agent 正在成为 K8s 一等公民》，录像已发布在 [Bilibili](https://www.bilibili.com/video/BV1UekozeEU8/)，可以配合本文一起看。

## 一、Agent 正在成为 Kubernetes 社区的一等公民

在今年 11 月盐湖城举办的 KubeCon 北美新设了 AI 推理 + Agentic 赛道，主会 174 场里占了 45 场（约 26%）。大家关心的内容从“怎么跑微服务”，到“能不能跑 AI 任务、管 AI 设备”，再到现在的“怎么跑 Agent”。

### 1. CNCF 的 Agent 项目概况

过去三个月，几个关键项目几乎同时跨过了里程碑：

- **Agent Sandbox**（Kubernetes 社区 SIG Apps 子项目）：v1.0.0 于 2026 年 8 月 28 日发布，之后基本每周一个补丁，目前为 v1.0.12。它管沙箱的生命周期：SandboxTemplate 定义蓝图，SandboxWarmPool 预建，SandboxClaim 认领，总体来说是 Sandbox per Pod 的设计，目前的 API 版本是 v1beta1。我们从小版本的发布频率能够看出 Agent 发展的速度，很多细节都还在快速迭代。
- **Agent Substrate**：v1.0.0 于 11 月 5 日发布，11 月 10 日进入 CNCF Sandbox。它主要聚焦在解决 Agent 的部署密度与状态管理：会话是 Actor 而不是 Pod，Kubernetes 只管预热好的 Worker Pod；Agent Substrate 项目在 KubeCon 的热度可以说是最高的之一，很多项目都在寻求和该项目的集成和合作。
- **OpenShell**：NVIDIA 3 月发布，KubeCon 北美当周捐给 CNCF，Red Hat、Docker、Canonical 共同维护。它负责策略与治理：策略在 Agent 进程之外确定性执行，文件、进程、网络、凭证默认拒绝。
- **OpenKruise Agents**：v0.6.0 已发布 Recreate 与 CheckpointRestore 升级策略，KubeCon 的演讲主要介绍了“休眠的沙箱怎么升级”，项目目前主要由阿里云维护，其关注点更多的是放在了 Day2 如何运维 Agent 上，因为阿里云和其客户已经在大量的维护线上 Agent，因此积累了大量的生产实践需求和经验。
- **gVisor、KubeVirt**：gVisor 同期捐赠 CNCF；KubeVirt 近期毕业，并预告作为 Agent Sandbox 的隔离后端。两者提供隔离边界：用户态内核或独立的 guest 内核。

这些项目正在不断的丰富和完善 Agent Infra 的各个方面。我这里简单把它们分成四层：策略（谁可以调用什么）、生命周期（沙箱怎么创建、预热、认领、回收）、密度与状态（九成时间空闲的会话，状态放哪、多快恢复）、隔离（不可信代码跑在什么边界里）。而最终用户的 Agent 完整方案通常是一个组合，比如一个典型组合是 Agent Sandbox（生命周期）+ gVisor（隔离）+ AI Gateway 或 OpenShell（策略）。CNCF TAG Workloads Foundation 的 [Distributed Agentic Systems（DAS）倡议](https://github.com/cncf/toc/issues/1746)也在把这些模式写成厂商中立的参考，v0.1 的目标是 2027 年 3 月之前，也计划每半年或一年更新一个版本。

### 2. Agent 不是微服务

这里推荐观看 KubeCon 北美同场活动上的分享《Agents Are Not Microservices》，视频已经可以在 CNCF 官方账号观看。分享指出，Kubernetes 给微服务的几个默认假设被 Agent 一个个打破。

![Agents Are Not Microservices 分享中的假设和应对模式](agent-microservices.png)

微服务是无状态、可随时替换的副本，请求短、重试便宜、健康与负载看探针和 CPU 就够了；Agent 则是带记忆和身份的长会话，大部分时间在等模型和工具，中断会丢任务、重试可能重复执行“昂贵”的操作，而且“没报错”也不代表结果正确。

### 3. 平台侧的六个难题

落到平台团队头上，在 Kubernetes 上运行 Agent 通常会遇到下面几类挑战：

1. **冷启动**：一次会话、一次工具调用就要一个执行环境，调度、拉镜像、初始化加起来是秒级。预热池能把延迟提前吸收，但池越大，空闲成本越高。
2. **密度与空闲**：Maintainer Summit 议题给出的需求是，Agent 会话 90%–95% 以上的时间处于空闲，单机希望承载 500–1000 个以上的微沙箱，而传统上每节点约 110 个 Pod。每个会话一个 Pod，规模上去后 etcd、API Server 和子网 IP 都会吃紧。
3. **状态与升级**：沙箱通常需要做快照和恢复，这部分状态如何更高效的存储和使用至关重要。以 OpenKruise 演讲中的升级需求为例，沙箱的 rootfs 是两层，镜像层在创建容器时就固定，可写层里是装的包、工作区和记忆。在 Kubernetes 里改 image 就得重建容器，可写层随之丢失；而休眠中的 Agent 仍然需要更新 harness 和打补丁。
4. **不可信代码的隔离**：沙箱里跑的往往是模型生成的代码，要按不可信代码对待。但 Coding Agent 又经常要在沙箱里构建镜像、跑测试容器，过去往往只能给 `privileged: true`。
5. **身份、凭证与审计**：WasmCloud 维护者在演讲中提到，今年最受关注的四起 Agent 逃逸事件，没有一起是突破隔离墙，问题都出在被授予的能力上：凭证、网络、工具。所以另外几场分享都提到了类似的解法：凭证不进沙箱、由出口网关注入，网络默认拒绝，按会话审计。
6. **控制面压力**：沙箱高频创建和销毁，每个对象的写入和 watch 事件都会落到 API Server、etcd 和控制器上。

这些难题最后都落在 Pod 的设计上。Dawn Chen（SIG Node Tech Lead）与 Antonio Ojea（SIG Network Tech Lead）在 Maintainer Summit 发起的 [#126 号议题](https://github.com/cncf/maintainer-summit/discussions/126)就是在讨论，Pod 和 Node 的边界要不要变，如何改变。不少框架已经在用嵌套运行时、预热 Worker 和专用控制面绕开 Kubernetes 的热路径；如果 Kubernetes 最后只剩一个“过度配置的 VM 管理器”，生态就会分裂。议题给的方向是两级控制：Kubernetes 像内核，管放置、资源信封和安全边界；框架像用户态，在信封里处理高频操作。这个讨论还没有结论，但 v1.38 已经能看到上游在往这个方向补原语。

## 二、v1.38：Kubernetes 如何更好地运行 Agent

为了更好地在 Kubernetes 上运行 Agent，社区在 Pod、节点和 API Server 这几层补充了一批底层能力，让 Agent Sandbox、Substrate 这样的上层框架有正式接口可用。新建一套 API 的成本太高，所以社区的做法是尽量沿用已有的设计，在现有 API 上扩展。

回头看，“Pod 创建后就不能再改”的老印象，已经被逐渐打破：

1. Ephemeral Containers（KEP-277，v1.25 GA）让我们能往运行中的 Pod 里加调试容器；
2. 原地调整（KEP-1287，v1.35 GA）允许调整 CPU 和内存而无需重建 Pod；是否重启容器取决于相应资源的 `resizePolicy`；
3. 容器重启规则（KEP-5307，v1.34 引入）和“容器退出时重启全部容器”（KEP-5532，v1.35 引入）让容器乃至整个 Pod 可以按策略原地重启，打破了“Pod 不能重启、只能删了重建”的固有认知；
4. Pod 级资源（KEP-2837）在 v1.38 进入 GA，给了 Pod 一个总预算；
5. Dynamic Containers（KEP-5972）再往前一步，在 v1.38 以 Alpha 合入，允许在预热好的 Pod 里动态增删主容器。

对应到上一节的难题，v1.38 的变化可以概括为四个方向：

1. **启动/恢复更快**：动态容器和动态临时卷（Alpha）让 Pod 可以当作预热好、可复用的执行环境；Pod 级资源和 Pod 级原地调整（GA）提供资源边界。
2. **隔离手段更完善**：网络隔离 Pod、Pod 级 PID 限制、从 OCI 仓库分发 seccomp profile、非特权容器可写 cgroup（均为 Alpha），以及 v1.36 已 GA 的 user namespaces。
3. **更可控**：服务端证书签名者补全工作负载身份；Agent 自己操作集群时，kuberc 凭证插件 allowlist（GA）、条件授权（Alpha）和基于清单文件的准入配置（Beta）把权限和护栏收得更紧。
4. **更抗压**：WatchList（GA）、服务端分片 List/Watch（Beta）等控制面优化，应对沙箱的高频增删。

![Agent 平台问题与 Kubernetes v1.38 变化对照表](agent-v138-overview.png)

多数新增 Alpha 能力适合先在测试集群验证，不建议直接上生产；网络隔离、OCI seccomp、可写 cgroup 和 cgroup namespace 等能力还需要匹配的 CRI/运行时支持。

下面按四组介绍：可复用的执行环境、隔离、身份与信任，以及其他。

### （一）可复用的执行环境

#### a) 动态容器 Dynamic Container（KEP-5972，Alpha）

KEP-5972 把调度、初始化和执行解耦：Pod 先调度好、初始化好，需要执行任务时再往里放容器，用完再拿掉。

- **API**：新增 `pods/dynamic` 子资源，一次请求就能向运行中的 Pod 添加或移除主容器，也可以同时调整资源。另有一个只读的 `pods/allocated` 子资源，返回 kubelet 实际分配后的 Pod spec。已添加但还没被 kubelet 分配的容器，状态显示为 `Waiting`，reason 为 `Unallocated`。
- **门控**：`DynamicContainers`，需要在 kube-apiserver 和 kubelet 上开启。
- **场景**：KEP 给出的场景包括 Agent 的 warm pool（在预分配、预初始化好的 Pod 里启动短生命周期的工具执行环境）、Ray 和 Slurm 这类框架把一个 Pod 当作资源预算再细分调度，以及原地升级 sidecar。长期目标是从请求到代码开始执行在 100ms 以内。
- **限制**：只能增删主容器（不含 init 容器）；Pod 必须处于 Running 且已完成初始化；不能改变 Pod 的 QoS 类别；不允许特权容器和 hostPort；不支持 Windows 和开启 swap 的 Pod；同名容器要等前一个完全移除后才能复用。
- **权限**：默认的 `admin`、`edit`、`view` 角色都不包含 `pods/dynamic` 的 update 权限，需要显式授权。

一个 warm pool 可以大致这样工作：

1. 预先创建一批 Pod，只放一个常驻的 supervisor 容器，并用 Pod 级资源设定总预算。
2. 新会话到来时，通过 `pods/dynamic` 加入执行容器，同时挂上本次会话需要的卷。
3. 会话结束后移除执行容器和卷，Pod 回到池子里。

同一个 Pod 里的容器默认共享网络和 IPC 命名空间；`pods/dynamic` 本身不会为每个容器建立租户隔离边界。

安全与准入提醒：自定义 webhook 或准入策略若只匹配 `pods`，不会自动匹配 `pods/dynamic`。v1.38 的 fail-closed 准入检查会在某个控制器或策略本来会处理普通 Pod 创建/更新、却没有覆盖动态子资源时拒绝该动态请求，而不是让它绕过校验；仍应显式更新匹配规则，并验证 namespace、object selector 等条件下的行为。

生态里已经有人在用变通方式做类似的事：OpenKruise Agents 计划用临时 installer 容器加入 Pod 来替换 harness。

#### b) 动态 node-local 临时卷（KEP-6395，Alpha）

- **能力**：通过同一个 `/dynamic` 子资源，动态添加或移除 `emptyDir`、`configMap`、`secret`、`projected` 和 OCI `image` 卷，不需要重建 Pod。
- **门控**：`DynamicNodeLocalEphemeralVolumes`。
- **限制**：新加的卷需要由通过动态容器新加入的容器挂载。v1.38 首个 Alpha 不支持修改已有容器的 `volumeMounts`；这项可变 mount 能力计划在后续版本支持。

几种卷的典型用法：`emptyDir` 做会话的工作目录，`secret` 或 `projected` 放本次会话的凭据和配置，`image` 卷把打包成 OCI 镜像的工具或技能以只读方式挂进来。

#### c) 资源边界：Pod 级资源与原地调整（KEP-2837、KEP-5419，GA）

动态容器的前提是 Pod 有一个总的资源预算，后加入的容器共享这个预算。v1.38 中 Pod 级资源和 Pod 级原地调整都进入 GA：

- 用 Pod spec 中的 `spec.resources` 设置整个沙箱的 CPU、内存和 hugepages 上限。
- 某个工具需要更多资源时，可以通过 `pods/resize`（或在 `pods/dynamic` 请求里一起）原地调整 Pod 级的 CPU 和内存，不必重建 Pod。原地调整不能改变 QoS 类别，且只支持 cgroup v2。

### （二）隔离

隔离的基础仍然是 RuntimeClass（gVisor、Kata 等）和 user namespaces。user namespaces 在 v1.36 已经 GA，在 Pod spec 中设置 `hostUsers: false` 即可使用。v1.38 在此之上又补了几点。

#### a) 网络隔离 Pod（KEP-6313，Alpha）

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: code-runner
spec:
  podNetwork: Isolated   # 默认为 Default
  containers:
  - name: runner
    image: python:3.13-slim
    command: ["sleep", "infinity"]
```

- `spec.podNetwork: Isolated` 的 Pod 运行在只有 loopback 接口的网络命名空间里，不接入 Pod 网络，没有 Pod IP，也永远不会被选进 Service。
- 这类 Pod 不能使用 hostPort，也不能使用依赖网络的探针（HTTP、TCP、gRPC），需使用 exec 探针。
- 调度器只会把它放到容器运行时上报了新 CRI 能力 `RuntimeFeatures.pod_network_isolated` 的节点上。门控为 `NetworkIsolatedPods`。

`Isolated` 是从根上不给 Pod 接入集群网络，更适合纯计算的代码解释器类沙箱。需要专用网络的场景（比如只走 RDMA），可以再通过 DRA 等方式提供非默认网络。

这样也避免了必须通过 NetworkPolicy 来限制 Pod 被访问或者访问外部的问题，因为 NetworkPolicy 实现依赖 CNI，也存在潜在的问题和漏洞。

#### b) Pod 级 PID 限制（KEP-6063，Alpha）

模型生成的代码写出死循环 fork，或者为了完成任务大量 fork 进程把资源跑满，都并不罕见。以前 PID 限制只能在节点上通过 kubelet 的 `podPidsLimit` 统一设置，v1.38 允许每个 Pod 单独设置：

```yaml
spec:
  resources:
    limits:
      cpu: "2"
      memory: 4Gi
      pids: "512"   # Pod 级 PID 上限
```

- 实际生效的是 Pod 设置值和节点 `podPidsLimit` 中较小的那个；只能设置 `limits.pids`，设置 `requests.pids` 会被 API Server 拒绝。
- 门控为 `PerPodPIDLimit`，需要 cgroup v2。KEP 的动机中直接点名了 Agent Sandbox 这类 AI Agent 运行时。

#### c) 可写 cgroup 与 cgroup namespace（KEP-5474、KEP-5714，Alpha）

Coding Agent 经常需要在沙箱里构建镜像、跑测试容器，以前往往只能给 `privileged: true`。

- **非特权容器可写 cgroup（KEP-5474，`CgroupOptions`）**：在 cgroup v2 节点上，设置 `securityContext.cgroupOptions.mountMode: ReadWrite` 后，非特权容器可以管理自己的 cgroup 子树。内核的 `nsdelegate` 挂载选项保证它只能管自己的子树。调度器只会把这类 Pod 放到 `status.declaredFeatures` 中包含 `CgroupOptions` 的节点上。
- **可选择是否隔离 cgroup namespace（KEP-5714，`CgroupNamespacesSupport`）**：容器级新增 `hostCgroupNamespace` 字段。为 `false` 时为容器创建以自身 cgroup 为根的新 cgroup namespace，为 `true` 时共享主机的 cgroup namespace，不设置则由运行时决定。这让特权 Pod（比如 BuildKit）也能隔离 cgroup namespace，嵌套容器的资源统计和限制更准确。注意：使用 user namespaces（`hostUsers: false`）的 Pod 不能设为 `true`；与 `securityContext.cgroupOptions.mountMode: ReadWrite` 同用时，除非容器是特权容器，否则也不能设为 `true`。

Substrate 现在就把每个 Actor 放在 Worker Pod 的子 cgroup 里，KEP-5474 让这个方案更原生。

嵌套容器这边，条件也在凑齐：user namespaces 在 v1.36 GA，Rootless kubelet 在 v1.37 进入 Beta。以后为了在沙箱里跑容器而不得不开 `privileged` 的情况，会越来越少。

### （三）身份与信任

Agent 要调用工具服务（比如集群内的 MCP Server）、模型网关、向量库，需要可验证的身份和可信的 TLS。Pod 证书（KEP-4317）和 ClusterTrustBundle（KEP-3257）在 v1.37 已经 GA，Pod 可以通过 projected 卷拿到 X.509 证书，用来做 mTLS。v1.38 在此基础上进一步完善（KEP-6283，Alpha）：

- **`kubernetes.io/service-serving` 签名者（`KubeServingCertificatesSigner`）**：自动为 Pod 签发服务端证书。证书的 DNS SAN 可以是 Pod 自己的 FQDN，也可以是它引用的 Service 的 FQDN。集群内的工具服务因此可以直接拿到被集群广泛信任的服务端证书。
- **`KubeAPIServerWorkloadsTrust`**：可以选择用集群级的 ClusterTrustBundle 作为 Pod 内 kube-apiserver 服务端证书的信任来源，而不是依赖分发到每个命名空间的 ConfigMap。

另外，v1.38 在后量子密码方向也有进展，新增三个 Beta 门控：Pod 证书可以请求使用 ML-DSA 算法签名（`PodCertificateMLDSA`）；CertificateSigningRequest 支持 ML-DSA 密钥签名的 PKCS#10 请求（`CertificateSigningRequestMLDSA`）；ServiceAccount token 也可以用 ML-DSA 密钥签发（`ServiceAccountTokenMLDSA`）。这些是独立的能力和门控，不会自动把集群现有证书或 token 的签名算法切换为 ML-DSA。

身份的另一面是“不该有的凭证不要给”。沙箱默认不应该拿到访问集群 API 的凭据：agent-sandbox 控制器创建沙箱 Pod 时，如果没有显式设置 `automountServiceAccountToken`，会将其设为 `false`；自己搭平台时也建议这样做。这和 OpenShell、Substrate“凭证不进沙箱、由出口网关注入”的思路是一致的。

### （四）其他

运维 Agent、SRE Agent、Coding Agent 经常直接调用 kubectl 或 Kubernetes API。模型的行为没法保证每次都符合预期，所以权限和护栏不能靠 prompt 约束，要由集群来强制执行。v1.38 中相关的变化：

#### a) kuberc GA：限制可执行的凭证插件（KEP-3104）

kubeconfig 里的 `exec` 凭证插件本质上是执行一个外部程序。如果 Agent 会处理用户提供的或来源不可信的 kubeconfig，这就是一个代码执行入口。kuberc 可以限制 kubectl 允许执行哪些凭证插件：

```yaml
apiVersion: kubectl.config.k8s.io/v1
kind: Preference
credentialPluginPolicy: Allowlist   # 可选 AllowAll、DenyAll、Allowlist
credentialPluginAllowlist:
- command: /usr/local/bin/kubelogin  # 可以是文件名，也可以是完整路径
```

- 不设置 `credentialPluginPolicy` 时等同于 `AllowAll`。
- 迁移到 `v1` 时，allowlist 条目要用 `command`，`v1` 不再支持 `name`。
- kuberc 默认位于 `~/.kube/kuberc`，可以用 `--kuberc` 参数或 `KUBERC` 环境变量指定路径，`KUBERC=off` 可以临时禁用。

不过需要注意的是，它是客户端配置，不是安全边界。

#### b) exec 和 attach 需要 `create` 权限（KEP-4006，GA）

v1.38 中 KEP-4006 进入 GA，`AuthorizePodWebsocketUpgradeCreatePermission` 锁定为开启：通过 WebSocket 发起的 `pods/exec`、`pods/attach` 等请求，需要对应子资源的 `create` 权限，不能再临时关闭这项检查。

#### c) 条件授权（KEP-5681，Alpha）

以前授权只能基于元数据做决定（API 组、资源、命名空间、名字）。条件授权让授权决定可以依赖对象内容，比如允许某个 Agent 的 ServiceAccount 更新 Deployment，但只限带指定标签的对象：

- 授权阶段，授权器可以返回 `Conditional`，并附上一组条件；到了验证准入阶段，再基于新旧对象计算这些条件，得出最终的允许或拒绝。
- SubjectAccessReview 相关 API 都扩展了条件，用户可以通过 `kubectl auth can-i` 看到自己受哪些限制；新增的 `AuthorizationConditionsReview` API 供树外授权器计算条件。
- 门控为 `ConditionalAuthorization`，需要通过 AuthorizationConfiguration 配置支持条件的 webhook 授权器，并启用 `AuthorizationConditionsEnforcer` 准入控制器。它只适用于会进入准入阶段的请求（例如 create、update、patch、delete 和 connect），不是对所有读取请求追加字段级限制。

#### d) 基于清单文件的准入配置（KEP-5793，v1.37 起 Beta）

- kube-apiserver 启动时从清单目录（准入配置中的 `staticManifestsDir`）加载准入 webhook 和策略（ValidatingAdmissionPolicy 等），并在运行时监视文件变化。门控为 `ManifestBasedAdmissionControlConfig`，v1.37 进入 Beta 后默认开启。
- 这些策略在 API Server 开始处理请求之前就已生效，不能通过 Kubernetes API 修改或绕过。即使某个 Agent 拿到了较大的权限，也删不掉“禁止特权容器”“禁止 hostPath”这类底线策略。
- v1.38 为 MutatingAdmissionWebhook 增加了 `staticOrder` 字段，决定清单中的变更 webhook 和通过 API 注册的 webhook 谁先执行：`StaticFirst`（默认）、`StaticLast` 或 `ByName`。这个字段只存在于本地准入配置文件里，降级到 v1.37 或更早版本前需要删掉，否则 kube-apiserver 无法启动。

## 三、API Server 与 etcd 的性能优化

Agent 沙箱的创建和删除频率远高于传统在线服务，压力最终会落到 API Server、etcd 和控制器上。强化学习场景一次要起上千个沙箱，每个都是 Pod 的话，etcd、API Server 和子网 IP 都会吃紧；这也是 Substrate 选择把高频的 Actor 状态放进 PostgreSQL、不进 etcd 的原因。

- **WatchList（[KEP-3157](https://kep.k8s.io/3157)）GA**：informer 通过流式 watch 获取初始数据，不再依赖分页 LIST，降低 kube-apiserver 的内存峰值。
- **服务端分片 List/Watch（[KEP-5866](https://kep.k8s.io/5866)，Beta）**：控制器副本只订阅自己负责的分片，由 API Server 在源头过滤；沙箱控制器这类高事件量的控制器可以水平扩展。
- **managedFields opt-out（[KEP-5958](https://kep.k8s.io/5958)，Alpha）**：客户端可以选择不接收 `metadata.managedFields`，减少传输和反序列化开销；kube-controller-manager 和 kube-scheduler 的 informer 已经接入。
- **其他 Alpha**：慢 watch 流暂停与恢复（[KEP-6268](https://kep.k8s.io/6268)）、etcd 对象压缩（[KEP-6264](https://kep.k8s.io/6264)）、kube-apiserver 加权负载均衡（[KEP-6315](https://kep.k8s.io/6315)）、控制器 Leader Election 恢复（[KEP-6361](https://kep.k8s.io/6361)）。

节点侧也有一项值得高密度沙箱节点关注：CRI List 流式接口（[KEP-5825](https://kep.k8s.io/5825)，Beta，`CRIListStreaming`）。单节点有上万个容器时，CRI 的 List 响应可能超过 16 MB 的 gRPC 消息上限，新的流式 RPC 逐条返回结果。它解除的是单条响应的消息大小限制；kubelet 目前仍会收集全部结果，所以不等于降低 kubelet 的整体内存占用。

## 结语

借这篇文章，也同步一下 DaoCloud 开源团队最近（v1.38 开发周期）在 AI 基础设施方向的几个进展：

- MatrixHub 进入 CNCF Sandbox：MatrixHub 是一个开源、可私有化部署的 AI 模型仓库，可以作为 Hugging Face 的企业内网替代，为 vLLM、SGLang 等推理引擎加速模型分发。
- vLLM：周仁爽和冷荣富成为 reviewer，其中仁爽在 LoRA 方向做了很多工作。此前我们已有两位 committer 蒋兴彦和王昱奇，在 pooling 和多模态方向贡献很多；兴彦刚刚在 KCD 杭州分享了 vLLM + GLM 的实践。
- vLLM Semantic Router：吴慧锋成为 Core Maintainer。
- Kubernetes：徐俊杰成为 SIG Scheduling Reviewer。
- llm-d：社区新增了多位来自 DaoCloud 的 member。

从模型分发、推理引擎到调度，我们会继续在上游投入，也欢迎大家一起参与这些项目。

在 Kubernetes 上承载 Agent，已经成为社区最重要的话题之一。v1.38 将于 12 月 16 日正式发布，除了本文介绍的内容，还有更多有趣的功能，欢迎关注 Kubernetes 社区博客、CNCF 公众号和「道客船长」公众号。如果你有 Agent 相关的需求，也希望反馈到社区，一起创造 Agent 时代的云原生标准。

## 参考

1. 可执行环境：[KEP-5972 Dynamic Containers](https://kep.k8s.io/5972)、[KEP-6395 动态临时卷](https://kep.k8s.io/6395)、[KEP-2837 Pod 级资源](https://kep.k8s.io/2837)、[KEP-5419 Pod 级原地调整](https://kep.k8s.io/5419)
2. 隔离：[KEP-6313 网络隔离 Pod](https://kep.k8s.io/6313)、[KEP-6063 Pod 级 PID 限制](https://kep.k8s.io/6063)、[KEP-6061 OCI seccomp profile](https://kep.k8s.io/6061)、[KEP-5474 可写 cgroup](https://kep.k8s.io/5474)、[KEP-5714 cgroup namespace](https://kep.k8s.io/5714)
3. 身份与信任：[KEP-6283 service-serving 签名者](https://kep.k8s.io/6283)
4. 权限与护栏：[KEP-3104 kuberc](https://kep.k8s.io/3104)、[KEP-4006 WebSocket exec 权限](https://kep.k8s.io/4006)、[KEP-5681 条件授权](https://kep.k8s.io/5681)、[KEP-5793 基于清单文件的准入配置](https://kep.k8s.io/5793)
5. 控制面与节点：[KEP-3157 WatchList](https://kep.k8s.io/3157)、[KEP-5866 服务端分片 List/Watch](https://kep.k8s.io/5866)、[KEP-5958 managedFields opt-out](https://kep.k8s.io/5958)、[KEP-5825 CRI List 流式接口](https://kep.k8s.io/5825)
6. Agent Sandbox <https://github.com/kubernetes-sigs/agent-sandbox>
7. Agent Substrate <https://github.com/agent-substrate/substrate>
8. OpenShell <https://github.com/ai-openshell/openshell>
9. OpenKruise Agents <https://github.com/openkruise/agents>
10. Kubernetes v1.38 发布日程 <https://github.com/kubernetes/sig-release/blob/master/releases/release-1.38/README.md>
11. CNCF TOC DAS（Distributed Agentic Systems）倡议 <https://github.com/cncf/toc/issues/1746>
12. KCD 杭州演讲录像《从 agent-sandbox 1.0 到 Dynamic Containers：Agent 正在成为 K8s 一等公民》 <https://www.bilibili.com/video/BV1UekozeEU8/>
