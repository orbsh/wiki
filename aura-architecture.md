# Aura：存算一体的现代分布式摊位引擎

> **语言：** [English](aura-architecture-en.md)（主文档）· [中文](aura-architecture.md)

**状态**：架构设计完成
**日期**：2026-12-26（与当前实现同步）
**核心哲学**：框架融合、计算下沉、事件优先、确定性边界

> Aura 是一个存算一体的分布式摊位引擎。在 Aura 里，没有 SQL，没有外部缓存锁，没有多库同步。摊位状态按类型声明的 collections 落在单个 okm 存储实例里，运行时负责驻留、驱逐与本地持久化；节点之间走联邦（well-known 认证），不复制用户数据。

## 0. 架构纲领：底层框架融合

当前工程实践的一条清晰主线：**网关、服务编排、Web 框架、存储、消息队列等底层框架正在走向融合**。Rivet 将摊位运行时与存储同机共生，Windmill 将任务编排与 FaaS 执行层合为一体，Dapr 试图用 Sidecar 统一服务间通信与状态管理——尽管其过于散碎，诉求是一致的。Aura 是这一趋势的工程实践：以单个 Rust 引擎进程承载场域、类型注册、事件平面与 okm 存储，跨语言执行通过嵌入式载体、induction 原生子进程与远端 effector 节点扩展。

### 去微服务化的动因

微服务架构解决了单体的扩展性和团队协作问题，但引入了一套新的系统性代价：

| 问题 | 根因 |
|------|------|
| **网络 RTT 累积** | 服务间每次调用 1–3ms 延迟，复杂业务链路（用户 → 订单 → 商品 → 库存）的 N+1 跨服务查询将延迟线性放大 |
| **分布式事务** | 跨服务的数据一致性需要 Saga / TCC 等补偿机制，实现复杂且难以调试 |
| **运维膨胀** | 服务发现、负载均衡、熔断降级、链路追踪——每一项都需要独立基础设施（K8s + Istio + Jaeger + ...） |
| **数据搬运** | 服务间通过 RPC 传输序列化数据（JSON/Protobuf），应用端反复反序列化、拼装，CPU 和内存开销远超业务逻辑本身 |
| **Sidecar 开销** | 服务网格（Dapr、Istio）以 Sidecar 形式为每个服务附加代理层，诉求合理但过于散碎，运维成本与延迟收益不成比例 |

这些问题不是微服务的实现缺陷，而是分布式架构的结构性代价——只要服务间通信经过网络，上述代价不可避免。去微服务化的本质是：**把同一节点上的编排、状态与事件放回同一个进程，同时保留契约级解耦**；跨节点只在部署面联邦，不做数据级全量复制。

### 扩展单元：地址 vs 程序（方法论框架）

去微服务化上升到"可扩展应用如何组织扩展点"的抽象层，归结为一元判定：**扩展单元是"地址"还是"程序"**。

- **地址（RPC / 进程外寻址）**：核心配置的是**接口端点**（URL / socket / 协议），运行时去调用远处。Webhook 只是其远程体，本地 socket / stdio 是近端体。跨进程、各自成语言、松耦合，但每次调用付网络/进程往返。若异步、来/回不一一对应（如事件订阅 pub/sub），则缺乏**确定性契约**——它只是 RPC 的异步组织形态，扛不起整体扩展点的职责，不是独立范式。
- **程序（逻辑就地执行）**：核心配置的是**逻辑**。按「表达力 × 装载」分一谱系：进程内嵌的通用脚本（Steel / Python）、受限 DSL / 配置即程序、以及进程外帧协议承载的原生程序（nushell 与编译型语言的 induction 原生子进程，或远端 effector 节点上的执行）。
- **隔离的统一位置**：Aura 不再假设进程内沙箱能成为安全边界（wasm 通道已退役，ADR-0044）；需要隔离的执行放在部署层——独立子进程或远端容器节点，进程内只保留受控的 Python/Steel 载体。

**Aura 的选择正是这个裁决**：反对按接口端点拼凑远程服务（上节去微服务化动因），采用「程序」形态——热业务逻辑用进程内嵌脚本零 IPC 直连，所需 Rust/C/C++/Zig/Go 代码经 induction 帧协议以原生子进程接入，跨机或需要重隔离的执行由远端 effector 节点承担；所有形态共享同一套 realm、事件平面、ctx 契约与 okm 存储。内嵌谱系的语言级深化见 [embedded-script-languages](embedded-script-languages.md)。

### 单体原有问题的当代解法

单体被淘汰不是因为"单体"本身有错，而是因为当时的工程手段无法在单体内部解决三个问题。这三个问题在今天已有成熟解法：

| 单体原有问题 | 当代解法 | Aura 中的对应 |
|-------------|---------|--------------|
| **语言锁定**：全系统被迫使用同一种语言，无法为不同场景选最优工具 | 多载体运行时 | Python / Steel 进程内嵌入（PyO3 / Steel VM）；nushell 与 Rust 等经 induction 原生子进程；远端摊位经 effector 节点 |
| **团队耦合**：修改一处可能影响全局，多团队并行开发冲突频繁 | 事件契约解耦（声明式接口，加载期自省） | `interface_schema()` 声明 receives / wildcard_receives / emits / dispatches / hooks / lifecycle / storage；未声明的 emit 被拒并记 dead ring（ADR-0065），无订阅者的 emit 落 dead ring 可观测 |
| **无法独立伸缩**：整体部署，热点模块无法单独扩容 | 按 instance key 串行、空闲驱逐的实例 | instance key 路由 + 类型 ns 的 collections 落 okm/Fjall + 驱逐器按 `idle_ttl` 回收驻留（Scale-to-Zero） |

这三个解法恰好对应微服务当初试图解决的三个痛点。区别在于：微服务用"拆进程"来解决，Aura 用"引擎内租约 + 进程外载体"来解决——业务热路径没有网络开销，重隔离与跨机执行不被硬塞进宿主进程。

### Aura：标准化的融合方案

去微服务化不是回到传统单体，而是走向一种新的标准化形态：**一个引擎内包含完整的分布式能力**。当前的去微服务化实践大多是 ad-hoc 的——每个团队根据自己的场景选择不同的组件拼凑（嵌入式 KV + 自建事件总线 + 自己写状态管理），缺乏统一的架构模式。

Aura 将这种融合标准化为一个可复用的引擎：

| 能力 | 传统拼凑方案 | Aura 标准化方案 |
|------|------------|----------------|
| 服务编排 | 自建摊位系统 + 手写状态机 | 场域模型（emit / on + 持久事件队列 + 直调 / 流）+ `interface_schema()` 自动路由 |
| 状态管理 | Redis / Memcached / 自建 HashMap | 单个 okm 引擎（memory / Fjall，WAL 断电保护 + Scale-to-Zero），按类型 ns 组织 collections |
| 跨节点协调 | 各服务自行实现 or 不实现 | 元数据、事件与状态同在一个数据面 okm 实例（每节点独立，控制平面单写，无共识——ADR-0025）；存储当前是本地 Fjall（SlateDB 仅配置形状，adapter 未落）；联邦节点间经 well-known 协议认证，数据留在所属节点 |
| 多语言支持 | 各服务独立运行时（微服务模式） | Python / Steel 进程内嵌入；nushell 与编译型语言经 induction 子进程；远端 effector 节点承载隔离 / 跨机执行 |
| 部署 | Docker + K8s + Helm + 服务网格 | 单二进制，`scp` 即部署；多机组网走联邦（well-known 协议认证），无需共享元数据设施 |

标准化的意义在于：开发者不再需要为每个项目重新设计"怎么把多个框架拼在一起"，而是直接使用一个经过验证的融合引擎，将精力集中在业务逻辑上。

### 融合的边界：不是分布式单体

融合不等于把多个服务共享一个数据库（分布式单体）。分布式单体同时承受微服务的部署复杂度和单体的耦合强度——改一个服务的 schema 全线牵连，但你享受不到单体的简单性。Aura 的做法是**物理单体，逻辑分布式**：

- **物理层面**：单二进制引擎、进程内事件平面与存储、业务热路径零网络 RTT——取单体的性能与简洁
- **逻辑层面**：每个摊位类型占据一个类型 ns（okm 键段，声明 collections，ADR-0026），实例是 ns 内的 document，通过场域事件（emit / on）松耦合通信，运行时按 instance key 激活和驱逐——取微服务的解耦与弹性；需要隔离或跨机的载体被明确地放到进程外，而不是假装进程内沙箱等于隔离

| 维度 | 微服务 | 分布式单体 | **Aura** | 单体 |
|------|--------|-----------|---------|------|
| 通信 | 网络 RPC | 共享数据库 JOIN | **引擎内 emit / on** | 进程内函数调用 |
| 耦合 | 松 | 紧（共享 schema） | **松（事件契约）** | 紧 |
| 部署 | 多二进制 | 多二进制 | **单二进制** | 单二进制 |
| 语言 | 每服务可选 | 每服务可选 | **每摊位可选** | 全局统一 |
| 状态隔离 | 天然隔离 | **无隔离（共享 DB）** | **类型 ns 的 collections（okm）** | 共享内存 |

Aura 融合了微服务的解耦能力和单体的性能优势，同时规避了两者的固有缺陷——以及分布式单体这一反模式的全部代价。


## 1. 计算下沉与核心架构拓扑

在现代通用开发环境中，盲目引入外部易失性内存缓存已被证明会带来严重的工程债务与认知负担。本架构基于第一性原理，确立了"计算紧贴存储"与"单引擎原子化"的核心原则，彻底排除了 Application-Side Joins（应用端拼装）的低效模式。

### 1.1 传统"多轮网络往返（N+1 Queries）"的失效分析

在处理复杂的领域模型时，外部缓存迫使开发者在应用端用代码扮演低效的"伪查询引擎"。

- **数据空耗**：为了组装一个包含多层嵌套关系的业务对象（例如：用户 → 订单 → 商品 → 库存），应用服务器必须通过网线高频发起多次网络往返（RTT）。
- **算力开销**：应用服务器耗费了大量的 CPU 周期，用于对传输过来的海量 RESP、JSON 或 Protobuf 格式数据流进行反复的序列化与反序列化，在应用内存中合并碎片。

### 1.2 本架构的设计机制

- **核心公式**：真实总延迟 = 网络 RTT + 数据库内部处理时间

由于现代局域网/VPC 内部的物理 RTT 往往高达 1.0ms 至 3.0ms，外部缓存零点几毫秒的纯内存优势在网络延迟面前毫无意义。

- **计算下沉（Compute Near Data）**：摊位实例在引擎内按需激活，直接读写同一进程内 okm / Fjall 的类型 collections，事件落盘与状态读写走同一个 LSM 引擎，单次请求单次返回。

→ 详见 [Redis 批判](redis-critique.md)、[MySQL 批判](mysql-critique.md)、[SurrealDB 分析](unified-data-layer.md)

当前实现不是单一 Steel 虚拟机内核加 Rust 外壳，而是以 **realm / 事件平面** 为中心的引擎：网关（prism 等）把外部请求翻成 emit 或 call；引擎在 realm 内按类型与 instance key 路由事件、管理摊位驻留与调用；载体由摊位声明（Python / Steel 进程内嵌入、nushell / induction 原生子进程、`Body::Remote` 远端 effector）；摊位状态按类型 ns 落在同一个 okm 引擎的 collections。

```
[外部协议接入 (HTTP/WS，经 prism 等网关)]
            │
            ▼
[realm：事件平面（MqData / MqCursor）+ 调用 / 流 + 类型注册 + 路由]
            │  emit / on / dispatch / iterate / submit
            ▼
[摊位实例（按 instance key 串行，空闲驱逐，Scale-to-Zero）]
  ├─ 进程内：Python / Steel
  ├─ 子进程：nushell / induction 原生 guest（Rust / C / …）
  └─ 远端：effector 节点
            │ ctx.store(op)
            ▼
[单个 okm 引擎：memory | fjall（本地单目录），类型 ns 的 collections]
```

调度、事件与存储的当前机制分别见 aura 仓库的 [`docs/design/realm.md`](https://github.com/orbsh/aura/blob/main/docs/design/realm.md)、[`docs/design/event-flow.md`](https://github.com/orbsh/aura/blob/main/docs/design/event-flow.md) 与 [`docs/design/storage.md`](https://github.com/orbsh/aura/blob/main/docs/design/storage.md)。


## 2. 架构升级：多语言混合动力运行时（Polyglot Embedded Harness）

当前实现是多载体混合运行时：进程内嵌入 Python / Steel，进程外经 induction 帧协议接入 nushell 与编译型语言，远端摊位由部署连入的 effector 节点执行；所有形态共享同一套 ctx 契约、`interface_schema` 自省、事件平面与类型 collections。

### 2.1 多语言混合动力：用户选择指南

每个摊位只选一种 body（一种脚本载体或远端载体），但**语言用途无硬限制**——下表中的"适用场景"仅为建议，开发者可根据实际需求自由分配。框架不做智能分发。

| 技术选型 | 类型 | 底层机制 | 核心价值 | 适用场景 |
|---------|------|---------|---------|---------|
| **Steel (Lisp/Scheme)** | 进程内嵌脚本 | Steel 字节码 VM | S-表达式零二义性，适合确定性策略与元编程 DSL | 高危策略防线、权限路由、复杂逻辑 |
| **Python (PyO3 内嵌)** | 进程内嵌脚本 | CPython 解释器内嵌（GIL 内存级捕获） | 复用全球最庞大的 AI / Data 生态 | 数据计算、Tokenizer、Numpy / HuggingFace、脚本业务 |
| **Nushell** | induction 子进程 | 双 fifo 帧协议（`nu <author.nu>`） | 管道 / CLI 形态、无 Python 环境依赖 | 运维脚本、数据管道、外部命令编排 |
| **induction 原生 guest** | 编译型语言子进程 | 帧协议 + induction-guest crate（Rust/C/C++/Zig/Go…） | 编译型性能，不经 wasm 转换，不编进宿主 | 重计算、系统编程、需要进程隔离的逻辑 |
| **Remote effector 摊位** | 远端节点 | `Body::Remote` + 节点池（effector 执行） | 跨机或需要容器隔离的执行 | 不可信代码、带外部依赖的工具、跨节点任务 |
| **Rust 主机（引擎）** | 宿主 | Tokio 异步运行时 + realm / 事件平面 + okm | 调度、路由、存储与生命周期 | 网关嵌入、事件派发、存储、驱逐 |
| **持久化** | 存储层 | 单个 okm 引擎：memory / Fjall（单目录，无共识） | LSM-Tree、WAL 断电保护、按类型 ns 组织 | 摊位状态、定义与事件平面；SlateDB 仅配置形状未落 |

**关键澄清**：

- **脚本语言（Steel/Python）是摊位的业务逻辑载体**，每个摊位选一种；进程内载体共享宿主地址空间，进程外载体经帧协议往返。
- **Wasm 已退役（Phase 4.21，ADR-0044）**：跨语言承诺未兑现、细粒度 import 拒绝不构成安全边界、无真实消费者、wasmtime 体积沉重；wasm 通道已从引擎移除，Rust 摊位的通道是 **induction 原生子进程**（`induction-guest` 的 `Guest` builder + typed `Ctx`）或 **远端 effector**（`Body::Remote`）。
- **引擎不提供进程内 Rust 摊位**：框架自身机制（evictor 类）是 realm 内的普通逻辑，包装成摊位没有意义；Rust 代码成为摊位只走进程外通道——编译为原生子进程讲帧协议，或由远端 effector 节点执行，不编进宿主二进制（ADR-0044）。
- **载体边界是帧，状态不进子进程**：induction / nushell 与宿主逐帧交换类型化信封；值的线格式由 BoothDef 的 `encoding` 声明为 JSON 或 acc（`cbor` 是退役输入别名，ADR-0064）。摊位的持久化只经 `ctx.store(op)` 回到宿主的类型 ns collections，载体不拿存储句柄。
- **语言用途没有硬性规定**：Steel 可以写业务逻辑，Python 可以写策略，只要开发者认为合适即可。

**持久化选型补充**：摊位消息有强**时间局部性**——热点集中在最近写入的状态，是「未来若接对象存储后端（SlateDB + S3）也可接受」的可行性依据；**当前运行形态是本地 Fjall**（单节点自治、数据不复制），SlateDB 只有配置形状且 adapter 未落。若需强一致分布式复制，不自建——直接用 FoundationDB / TiKV 等外部方案。详见 [KV 存储引擎](kv-storage-engine.md) 与 [统一数据层](unified-data-layer.md)。

**语言限制的设计理由**：框架不内建任意语言 VM，而是把接入面收敛在三条载体通道——进程内嵌 Python / Steel、induction 帧协议子进程（nushell 与编译型语言）、远端 effector 节点。载体集合收敛且边界清晰，限制了生成与组合的空间：AI 需要完整词汇表才能正确生成，通道少则契约面小、错误空间小。收敛载体面 = 降低认知复杂度 = 提高生成质量。

**引擎 vs 应用的评价标准**：Aura 是引擎和平台，不是应用。评价应用问"你解决了什么问题"（"用 PostgreSQL 就行了"是合理的应用层回答），评价引擎问"你能让人解决什么问题"（引擎的价值在于它赋能的上层应用的数量和复杂度）。用应用标准评引擎——"你不需要造发动机，马车够用了"——是层次混淆。引擎的对手不是 PostgreSQL，是其他引擎（Akka、Orleans、Tempo）。引擎的客户不是终端用户，是用引擎构建应用的开发者。

**Steel 的选择理由**：Steel 不是"特殊地位"，是多载体之一。但 S-表达式有独特的工程价值：小括号 `()` 在物理上将所有作用域和运算边界锁定，空格敏感语言（Koto、Python）的"空格 = 语义"设计在团队协作和 Git 合并中制造不可预测性。Steel 的零二义性让 AI 生成的代码更可靠——Lisp 的同构性（Homoiconicity）让 Transformer 天然擅长生成，S-表达式是 AI 最容易正确生成的语法。但 Steel 数据密度低（GitHub 上代码少），AI 裸写时会调用标准 R7RS Scheme 的直觉产生幻觉——需要在 `CLAUDE.md` 中用 Few-Shot 约束。

→ 详见 [嵌入式脚本语言选型](embedded-script-languages.md)

**语言扩展路径**：增加一门语言不改引擎——实现 induction 帧协议即可作为原生子进程摊位（`induction-guest` 提供 Rust 侧的 `Guest` builder 与 typed `Ctx`）；需要进程外隔离或跨机执行的语言/服务交给远端 effector 节点；不再保留进程内 wasm 沙箱 VM 路线。

**载体契约统一**：进程内 carrier（Python/Steel）注入 ctx host bridge 并从 `@on` / `on` 收集隐式 schema；进程外 carrier（nushell / induction 原生）手写 `interface_schema` 或由 guest builder 装配；两条路在同一 `carrier::introspect` 汇总为 `{receives, wildcard_receives, emits, dispatches, hooks, lifecycle, storage}`，同一组 ctx 名字（`ctx.emit`、`ctx.store`、`ctx.dispatch`、`ctx.dispatch_async`、`ctx.submit` …）在所有语言里都是同一线格式，差异只在调用形态（Python ctx 对象、Steel dotted 符号、子进程帧上抛）。

**外部调用**：框架通过事件寻址的 `ctx.dispatch` / `ctx.dispatch_async`（ADR-0065 §4）与场域面 `engine.call` 提供受控调用（详见 [`docs/design/realm.md`](https://github.com/orbsh/aura/blob/main/docs/design/realm.md) §7）；`ctx.invoke` 已退役。Host 管控调用生命周期（超时、错误值、停止位、中断）；外部耐久数据经 `ctx.resource` 的授权面访问（git / object / archive / sql），SQL 是对远程 PostgreSQL 的查询，字节不经过 aura 引擎；HTTP/WS 的接入与推送由网关（prism 等）负责，引擎不内建 HTTP 服务器。

**流式调用（iterate）**：与 emit / on / call 并列的第四个原语（ADR-0034）：`ctx.iterate.start / next / dispose` 返回游标，逐条拉取类型化信封（ADR-0036 统一：`done` 恒布尔、非终止带 `item`、终止可带 `value`——一次调用即首轮即终止的 1-流）——终止、背压、消费方活性由拉取结构内建，不是约定。生产方形态按载体分流：Python 写 `yield` 生成器（由宿主停放驱动，耗尽即 done）；Steel / nushell / induction 原生 handler 显式写信封。`stream_id` 属于发起实例，流不跨实例、不持久；实例驱逐或 realm 销毁时流随之失效（要 at-least-once 用持久事件）。动机场景：provider 摊位（Python `httpx.stream` 消费 SSE → yield per token）供兄弟摊位消费，落实 ADR-0031「对外访问归摊位代码」。

**AI Agent/Harness 场景的分层**：

Agent 的逻辑分为两层——编排层和工具层，分别用不同语言或载体实现：

- **Agent 主循环**：接收 → LLM 调用 → 工具调用 → 返回。稳定，性能优先；当前 Agent 组件由 gravity（turn 执行器）驱动，经远端 effector 执行工具，工具调用落到宿主提供的受控面。
- **工具接入**有两种模式：
  - **基于 SKILLs**：所有工具统一走 `perform()` 接口——结构化、可组合、可发现。内置操作（文件 I/O、网络请求、HTTP 客户端）和业务逻辑都封装为 Skill，Agent 通过统一接口调用。涌现式 Skill 通过 graph-memory 高权重子图自动聚类，Agent 运行时发现并调用。
  - **不基于 SKILLs**：直接 host 函数 + 脚本（Python / Steel / 原生 guest）。轻量场景，不需要 Skill 框架的开销。通用稳定操作走 host 函数，业务特定逻辑走注册的工具/摊位。

Agent 主循环的摊位实例按 session_id 串行（同会话工具调用串行，不同会话并行）。状态按类型声明的 collections 落到 okm/Fjall，空闲时 `__sleep` 收回驻留内存（Scale-to-Zero），下次消息到达 `__wake` 从 collections 重建。流式输出通过高频 emit 事件实现，网关（prism）转为 SSE/WebSocket 推送。

主循环本身可以进一步收缩为纯函数——会话即数据：摊位按 `session_id` 从记忆系统取完整会话 → 跑 turn → 存会话，会话持久化与恢复全部沉到记忆系统，摊位在两次调用之间无状态，`__sleep`/`__wake` 退化为存取两个动作。循环不再持有会话状态、不改写历史，所有函数调用对它都是普通记录；工具调用格式的裁剪发生在记忆系统的序列化视图层，存储层始终完整。

无状态 Agent 的完整组件架构独立成篇：循环组件（Gravity）、入口（Prism）、执行器（Effector，Aura 内嵌/远程执行器两形态）、skill 涌现闭环与传输裁决，见 [无状态 Agent 架构](stateless-agent-architecture.md)；记忆侧设计见 Krystallizer ADR-0006（无状态 Agent 集成）。

工具和 Skill 不是静态文件，而是 graph-memory 中高工具指数的子图——使用数据自动聚类涌现 Skill 边界，Agent 运行时通过向量搜索发现相关 Skill 边，按权重排序注入上下文。

#### 2.1.1 多 Skill 编排：Pipeline as Code

**问题**：当前 Agent 框架（Hermes、Agno 等）的标准模式是 LLM 实时编排——每调一个 Skill 都是一次独立推理，上下文在对话中传递。调到第 3、4 个 Skill 时，LLM 可能已经"忘了"第 1 个 Skill 返回的关键字段。同样的输入，不同次运行可能走不同路径。编排过程是黑箱，出错不可见。

**约束**：Aura 禁止 LLM 拼字符串生成代码（§2.1 语言限制的设计理由：限制 AI 的生成空间，提高生成质量）。但多 Skill 编排需要确定性执行。

**解法**：三层分离——LLM 输出结构化意图，Rust Pipeline Runner 确定性执行。

```
用户请求 → LLM（规划，输出 YAML pipeline 定义）
              → Pipeline Runner（Rust，确定性执行：读 YAML → 调 Skill → 传递数据）
```

LLM 生成的是 YAML，不是代码：

```yaml
# LLM 输出的 pipeline 定义（结构化意图）
pipeline:
  - skill: order-fetch
    params: { status: 1 }
    output: orders
  - transform:
      type: filter
      source: orders
      expression: "amount > 100"
      output: large_orders
  - skill: pricing-calculate
    input: large_orders
    output: pricing
  - skill: payment-create
    input: pricing
```

Pipeline Runner（Rust）直接执行，不经过 bash：

```rust
// pipeline_runner.rs — 确定性执行器
async fn run_pipeline(yaml: &str) -> Result<Value> {
    let pipeline: Pipeline = serde_yaml::from_str(yaml)?;
    let mut ctx: HashMap<String, Value> = HashMap::new();

    for step in &pipeline.steps {
        match step {
            Step::Skill { name, params, output } => {
                // Skill 接收 JSON stdin，输出 JSON stdout
                // Runner 只做管道：stdout(A) → stdin(B)，不解序列化
                let input = resolve_refs(params, &ctx);  // 替换 $ref 引用
                let result = execute_skill(name, &input).await?;
                ctx.insert(output.clone(), result);
            }
            Step::Transform { source, expr, output } => {
                // 只有转换步骤需要 Runner 解析 JSON
                let data = ctx.get(source).unwrap();
                let transformed = apply_transform(data, expr)?;
                ctx.insert(output.clone(), transformed);
            }
        }
    }
    Ok(ctx)
}
```

**关键设计**：Skill-to-Skill 时 Runner 只做管道（stdout → stdin），不解序列化。Skill 脚本内部已经处理 JSON 解析。只有 Transform 步骤需要 Runner 读写 JSON。

**三层分离的约束满足**：

| 约束 | 怎么满足 |
|:---|:---|
| Aura 禁止 LLM 生成代码 | LLM 输出 YAML，不是 Rust/bash |
| 编排需要确定性执行 | Runner 是确定性的，输入 YAML 输出固定执行路径 |
| 需要可观测 | YAML 可审计，Runner 日志记录每步输入/输出/Exit Code |
| 需要可干预 | 改 YAML 或改 Runner，不改 LLM |
| 需要复用现有 Skill | Runner 通过 stdin/stdout JSON 调用 Skill CLI，兼容现有 Typer 接口 |

**与实时编排的对比**：

| 维度 | 实时编排（现状） | Pipeline Runner |
|:---|:---|:---|
| LLM 参与次数 | 每步一次推理 | 规划时一次 |
| 上下文 | 持续增长，可能漂移 | 规划时完整，执行时无 LLM |
| 确定性 | 概率性，同样输入可能不同路径 | 确定性，同样 YAML 同样执行 |
| 出错成本 | 每次执行都可能出错 | 生成时付一次，修正后永远对 |
| 可观测性 | 黑箱 | YAML + Runner 日志全部可见 |

**前置条件**：每个 Skill 的接口声明需要有显式的输入/输出 schema（结构化参数定义），Runner 才能校验 pipeline 中的数据流转。当前 Skill 的 perform() 接口已有参数类型声明，output schema 需要补充。

### 2.2 载体模型：进程内嵌入与进程外帧协议

摊位的 body 由载体（carrier）执行，当前有三条通道，共用同一组 ctx 线与 interface_schema 自省：进程内嵌（Python / Steel）、induction 帧协议子进程（nushell `def main [req rep]` 双 fifo 与原生 guest）、远端 effector 节点（`Body::Remote`）。载体实现来自 effector runtime——同一套 carrier 既服务 aura 内嵌摊位，也服务独立运行的 effector 节点。

- **进程内嵌**：Python（PyO3）与 Steel 共享宿主进程地址空间。carrier 注入 ctx host bridge，并自动收集 `@on` / `on` 内建生成的隐式 `interface_schema`，再与脚本显式声明按字段合并。一次调用是内存中的函数调用，无 IPC；脚本抛异常成为错误值，不 panic 宿主。
- **进程外帧协议**：induction 子进程与宿主逐帧交换类型化信封（ADR-0035 / 0036）。nushell 是 `def main [req rep]` 双 fifo 形态；Rust / C / C++ / Zig / Go 等编译型语言经 `induction-guest` 的 `Guest` builder 与 typed `Ctx` 接入（handler 注册表同时构成 schema，零 aura 依赖），也可手写 schema。每个进程载体的 BoothDef 声明 `encoding`（0 = json，1 = acc；`cbor` 只作退役输入别名，ADR-0064）。值边界是帧，存储不进子进程。
- **远端 effector**：`Body::Remote { node_alias, language, source, encoding, requires }` 把摊位执行放到部署连入 venue 的节点池成员上（ADR-0031 / 0053）；代码按 `code_base_url + sha256` 引用（ADR-0027），只有声明了 `code_base_url` 的 realm 才能投递远端类型。节点连接与调用按请求 id 配对，跨 realm 共享节点池不丢回包；job 临时 realm 只看到其 placement 允许的节点（ADR-0051）。

当前语言形态参照 [`docs/design/booth-api.md`](https://github.com/orbsh/aura/blob/main/docs/design/booth-api.md)（含各语言签名与 host 函数）。一个 Python 摊位的形状：

```python
@on("add_to_cart", key="user_id")   # instance key 在装饰器上声明
def add(args):
    ctx.store(json.dumps({"collection": "counters", "op": "put_document",
                          "key": {"id": 1}, "doc": {"visits": 1}}))
    return {"added": True}

@on("order:*")                      # 整段通配符，单例实例
def audit(args):
    return None

def interface_schema(args=None):    # 可选：显式声明与装饰器推导按字段合并
    return {"lifecycle": {"idle_ttl": "5m"}}
```

宿主在**注册时**调用一次 `carrier::introspect`：进程内 carrier 从装饰器 / `on` 内建组装隐式 schema，进程外 carrier 读脚本的 `interface_schema` 或从 guest builder 装配，最终合并成一个 `{receives, wildcard_receives, hooks, lifecycle, storage}` 值并持久化进 BoothDef；执行路径不再自省。

### 2.3 彻底打破 NoSQL 宿醉：多语言混合下的"单体关系型死守"

很多跟风的架构师一看到这个方案支持多种嵌入语言和进程外载体，第一反应就是："那我是不是得搞一个复杂的状态同步层，或者引入一个外部内存数据库来让这几种语言进行数据共享？"

**不。这恰恰是本架构最清醒、最精益的地方：**

- **状态只有一个事实源**：不管是进程内嵌的 Python / Steel，还是子进程里的 nushell / 原生 guest，摊位状态都住在**本类型声明的 collections**（ADR-0026 §3）——类型 ns 是真实 okm 命名空间（`100 + booth_id`），实例是 ns 内的 document，document 的动态段按字段读写。各语言经 `ctx.store(op)` 指令桥接，Host 解析后在类型 ns 上执行，再转为各语言的原生类型返回；跨类型访问在结构上不可表达。没有第二个按语言划分的内存数据库，也没有要同步的副本。
- **进程内载体共享宿主内存空间；进程外载体用帧**：进程内 Python / Steel 与宿主同进程，调用无 IPC；induction / nushell 子进程与宿主以帧往返，值在边界处编码（JSON 或 acc）。两种形态都不改变状态归属：状态不在载体里，而在 okm 的类型 ns 中。

**状态按 collection/document 分存**：摊位状态不是一个整体 blob，而是按类型声明的 collections 组织：

```
type ns (注册时分配) /
  history/{instance_key}   = [10000 条记录]
  profile/{instance_key}   = {...}
  settings/{instance_key}  = {...}
```

handler 按需用 `ctx.store(op)` 读写，不加载不需要的 collection：

```python
def handle(args):
    # 只读本类型 collections 里的 counters，不碰其它 collection
    got = ctx.store(json.dumps({"collection": "counters", "op": "get_document",
                                "key": {"id": 1}}))
    ctx.store(json.dumps({"collection": "counters", "op": "put_document",
                          "key": {"id": 1}, "doc": {"visits": got["visits"] + 1}}))
```

操作集是 `put_document`、`get_document`、`delete_document`、`put_fields`、`get_fields`、`delete_fields`、`scan`（按声明的索引）、`reduce_get`（按声明的 reduce 组读）；集合名必须在类型自己的 `interface_schema.storage.collections` 里声明，否则执行报错。

- **值模型的动态性**：storage 里是 okm 原生值（`okm_value::Variant`，不是序列化文本，ADR-0018）；进程内载荷是解码后的动态值树，跨进程载体边界按声明的 encoding 走 JSON 或 acc；JSON 只在 readable 路径出现，存储与 acc 链路零 JSON 文本。不同于 Postcard 那类需要编译期 Rust 类型的格式，值模型自描述，适合跨语言动态数据。
- **落盘的原子性**：`ctx.store` 指令经 host 落到本类型的 okm collection，Fjall 的 WAL + memtable 承高频小写入；定义、代码 blob、事件队列、游标与元数据同一个 okm 实例（ADR-0025 Plan A）。**用户数据（含登录态）绑定所属节点，不做全局同步**：用户登录其它节点，那个节点没有它的历史数据，跨节点只按 well-known 协议认证身份；引擎不做共识与复制。

**网线里没有多轮的 RTT 消耗，没有外部缓存的易失性风险，没有多库同步的分布式 Bug。**

用 Rust 搭了外骨骼，用 Python / Steel 嵌入业务逻辑，用 induction 子进程接入管道与编译型语言，用远端 effector 承载隔离与跨机执行，持久化用单个 okm 实例（本地 Fjall / 测试 memory）。


## 3. 存储架构

存储面只有一个 okm 引擎实例：事件平面、摊位定义与代码 blob、摊位状态、realm 表、持久定时器与资源授权全在这一个实例里。引擎插件化不再分多条存储 trait 路径——`aura-realm` 直接绑定 okm 的 `VirtualStorage` / `Collection`；当前落地的引擎选项是 `memory` 与 `fjall`，`slate` 只有配置形状（`EngineConfig::try_from` 按名拒绝，adapter 未落）。

- **单引擎、单目录、单 keyspace**：一个 fjall 数据库只开一个 `aura_mq` keyspace，所有持久 realm 共用它，靠 realm id 的 `[u32 BE]` 前缀隔离（ADR-0050）；根表 `realms`（ns 256）存 realm 行、按名索引与 id 水位，`open` 即创建，销毁删行与前缀段，id 永不回退复用。临时 realm（dispatch job 作用域）用独立的内存引擎，不写行不占前缀（ADR-0051）。
- **类型 ns 与 collections**：每个摊位类型从 `BoothName`（ns 30）分配 id 并拿到真实数据 ns `100 + id`；定义写 `BoothDef`（ns 31，含 schema 的动态段），代码写内容寻址的 `CodeBlob`（ns 32，sha256 去重）；状态的唯一 API 是 `ctx.store`（本类型声明的 collections，ADR-0026 §3），没有第二套实例状态接口。
- **原生值与两层布局**：storage 的值是 okm 原生值（nTLV / `okm_value::Variant`），不是文本；框架表是编译期 derive 的静态 collection，脚本 collections 是运行时 `okm-dynamic` 的 `DynamicCollection`，二者写同样的字节（okm byte-equality 契约）。键空间低位段固定：事件面 20–29、meta 面 30–39、摊位类型从 100 起、根表 256；完整布局见 [`docs/design/event-flow.md §7`](https://github.com/orbsh/aura/blob/main/docs/design/event-flow.md)。
- **无共识、无复制**：引擎单节点自治（联邦裁决 ADR-0013）；元数据与事件/状态表同住一个数据面 okm 实例（ADR-0025 Plan A），控制平面单写，跨节点按联邦形态 well-known 协议认证；外部耐久数据走资源授权（`Grant` ns36 / `ResourceSecret` ns38：git / object / archive / sql），不在引擎存储里。
- **为什么是嵌入式 KV**：摊位状态是点查 + 索引前缀扫描 + reduce 的 KV 模式；嵌入式 Fjall 免掉外部 SQL/Redis 的进程边界、双重缓存、连接池与运维面，且驱逐后状态仍在磁盘（Scale-to-Zero 成立）。SlateDB + S3 仍是配置形状上的未落地方向（时间局部性令其可行），不是当前运行形态。

完整机制见 **aura 仓库 [`docs/design/storage.md`](https://github.com/orbsh/aura/blob/main/docs/design/storage.md)**。


## 4. 序列化协议分析对比

→ 详见 [序列化协议分析对比：IDL vs Code-First](serialization-protocol-comparison.md)

### Aura 的分层值策略（2026-12-26 更新）

| 层级 | 表示 | 理由 |
|------|------|------|
| **摊位的状态与索引（okm / Fjall）** | okm 原生值（nTLV / `okm_value::Variant`） | 值不是序列化文本；schema 编译期/注册期确定；字段级读写与索引共享同一编码 |
| **引擎元数据（BoothDef / EventRoute / 队列行等）** | okm 表行（定宽键段 + 原生值） | 与摊位状态同一个 okm 实例，无第二个存储面；键空间布局见 event-flow §7 |
| **进程载体边界（induction / nushell 子进程）** | 一帧一个值：JSON 文本或 acc 二进制（BoothDef.encoding 0 / 1；`cbor` 是退役输入别名） | acc 紧凑且带字节格，JSON 可读可调试；收发两端同帧协议，接收方自描述解码 |
| **网关 ↔ 客户端（prism 等）** | 连接协商 JSON 或 acc（WebSocket subprotocol `accrete-json` / `accrete-acc`，缺省 json），内容信封 `$acc` 携带 base64 字节 | 浏览器/调试客户端走 JSON，内部/高频链路走 acc；转码只发生在网关的内容漏斗（`ui::decode_content`） |
| **外部资源（git / object / archive / sql）** | 由外部 store 自己的格式决定 | 字节不经 aura 引擎；`sql` 只支持远程 PostgreSQL 并返回 `{columns, rows, rows_affected}` |

**核心原则**：值是自描述动态模型，不引外部 IDL；存储层用 okm 原生编码，进程边界用 acc（二进制紧凑）与 JSON（可读/跨语言易实现）两条路径；没有 CBOR 依赖，也没有为每条消息写 serde 结构体的负担。分析型列式路径不在引擎内建——需要列式分析时由外部 store / 专门摊位承担（见 [Arrow 大一统 HTAP 引擎](arrow-unified-htap-engine.md) 的设计讨论）。

---


## 5. 场域模型：摊位间交互与外部世界

场域（Event Realm）是引擎内部的通信空间：摊位不互相持有地址，通过 `ctx.emit` 发布事件、`@on` / `ctx.on` 订阅事件；事件寻址调用（`ctx.dispatch` / `ctx.dispatch_async`，ADR-0065 §4）与流（`ctx.iterate`）是显式的点对点路径，不占事件队列。外部 HTTP/WS 由网关（prism 等）接入并翻成 emit / call；引擎不内建 HTTP 服务器。

- **Realm 是隔离边界**：一个 realm 拥有自己的类型注册表、路由、队列与游标、摊位状态、定时器与资源授权。身份是一条 `RealmRow`（根 ns 256），键前缀是 `[u32 BE id]`，`NamedRealm` 句柄构造期绑定前缀，跨 realm 访问不可表达（ADR-0050）。`main` 是普通持久 realm（空库首启创建 id 1）；其余 realm 按名打开（打开即创建，销毁删行与前缀段，id 不复用）；域之间不嵌套。临时 realm 由 `RealmSet::create_ephemeral` 铸造 uuidv7（内存存储、无行无前缀），供 dispatch job 随任务携带声明（ADR-0051）。
- **类型与实例**：`BoothType` 是蓝图（名字、body、receives、lifecycle、hooks）；实例由 `InstanceId { booth_type, key }` 定位，`key: InstanceKey` 是 `Singleton` 或 `Named(String)`（ADR-0042）。同一 instance key 串行处理，异 key 并行；**实例键只回答"谁串行处理"，存储隔离的单位是类型 ns**（一个类型一个 ns，实例是 document，ADR-0026）。键的选择原则见 [partitioning](partitioning.md)；**数据跟随所属节点（联邦裁决）**——instance key 作用域是节点内部，无全局放置、无跨节点重分片。
- **ctx 边界**（ADR-0043）：ctx 是装载期绑定一次的 ambient 名称空间——`ctx.self`、`ctx.origin`、`ctx.receives`、`ctx.emit`、`ctx.on`（仅激活期合法，`@on` / `on` 是它的糖，`__` 前缀是 `__sleep` / `__wake` / `__on_timer` 保留钩子）、`ctx.store`、`ctx.schema`、`ctx.resource`、`ctx.dispatch / ctx.dispatch_async`、`ctx.queue.depth / skip_to_head`、`ctx.timer.register / cancel`、`ctx.iterate.start / next / dispose`、`ctx.submit`、`ctx.stop.poll / clear`。载荷走 handler 参数位，`ctx.return` 不存在（入口原生 return）；宿主 → 脚本全在 ctx，脚本 → 宿主是 handler / `interface_schema` 与 `@on` / `ctx.on` 注册原语。
- **interface_schema()**：可选，由 `@on` / `on` 内建推导并可与显式声明按字段合并——`receives`（事件 → key / resolve 扫描 / entry / auth / transient / priority）、`wildcard_receives`（分段整段 `*` / `**`，ADR-0065 §3；默认单例）、`emits`（本类型可发布的名字或模式，未声明即拒，ADR-0065 §1–§2）、`dispatches`（本类型可调用的事件点：mode all|first|read、required、reply）、`hooks`、`lifecycle`（idle_ttl / max_exec / concurrency / cron）、`storage`（collections schema）。无订阅者的 emit 落 dead ring，是审计面。上传时 Host 自省一次并持久化进 BoothDef；boot 重载直接从行恢复 schema，执行路径永不自省。
- **持久事件平面（ADR-0014 / 0038 / 0039）**：事件按 `(具体事件名, 切片)` 去重写 `MqData`（ns 22）；切片是 `InstanceKey`，由路由解析得到三形状：单例、payload 字段（key）、访问方法扫描（resolve 按索引扇出，一对多）。多个类型订阅同一事件是 `EventRoute` 多行、各自游标读同一行，事件只落一份；`MqCursor`（ns 23）的主语是**类型**而非实例，同一实例串行、异实例并行。水位线是活跃订阅者游标的最小值（分母来自持久路由注册表），写入路径压缩水位线之下的行；游标超过全局 `cursor_ttl`（默认 30 天）未活跃则退出分母、积压作废（行不删，避免重放）。投递分两档：durable（走 MQ，有行有游标可重放）与 transient（不写行、不推水位，直接入目标实例队列，at-most-once）；`ctx.queue.depth` 读 live `Count` reduce，`skip_to_head` 是泄压阀。dead ring 有界内存，重启即空，记 `NoRoute` / `BrokenRoute` / `MissingKeyField` / `NoTarget` / `AppendFailed` / `DeliveryFailed`。
- **统一调用模型**：`ctx.dispatch` / `ctx.dispatch_async`（事件寻址，ADR-0065 §4）/ `engine.call` 是受控调用面，不进事件队列；热路径（默认 `CallSpec::Hot`）在调用方任务等 oneshot，超时是失败值；冷路径（`Cold`）登记 `Pending` 调用 id 立即返回，结果以后经 `resolve_call` 回来——realm 只做关联，不存续体快照；超时与中断都是失败值。`stop_set` / `ctx.stop.poll` / `ctx.stop.clear` 是协作式停止位（ADR-0047）。`ctx.iterate.start / next / dispose` 拉取类型化流（ADR-0034），与调用共用统一信封（ADR-0036：`done` 恒布尔、非终止带 `item`、终止可带 `value`）。
- **job 派发**：`ctx.submit(job)` 是摊位唯一的派发门（ADR-0056，ADR-0065 §5 改名）：realm 预检后铸造临时 realm，把随 job 带来的声明注册进去（调用者 realm 已注册的同名类型会被种子化），执行 ops 后销毁临时 realm，返回 `JobOutcome`；job 的临时 realm 没有门，不能再 submit。
- **状态与跨分区查询**：同一类型的所有实例共享类型 ns，可互相 scan / reduce，所以**同类型跨实例聚合是普通查询**；跨类型聚合仍用投影摊位（订阅事件流维护聚合视图）。没有跨分区通用 JOIN；散开再汇总的 scatter-gather 不推荐；偶发 ad-hoc 分析不在引擎内建路径（单 okm/fjall 实例，无列式导出通道）。外部批量导入导出由普通摊位承担，与投影摊位同构。
- **投递语义与联邦**：同一节点内事件由本 realm 的持久队列承载；无共识层——跨节点按联邦形态，节点间不复制事件或状态，域间协作显式走远端摊位调用或外部资源；同节点单 realm 内按切片有序（seq 计数），不做跨分区全局排序。详见 [分布式协作拓扑](distributed-collaboration-topology.md)。

完整设计细节（场域模型、`ctx` 契约、事件流转、键空间、分区与存储）见 **aura 仓库 [`docs/design/realm.md`](https://github.com/orbsh/aura/blob/main/docs/design/realm.md)**、[`event-flow.md`](https://github.com/orbsh/aura/blob/main/docs/design/event-flow.md)** 与 [`storage.md`](https://github.com/orbsh/aura/blob/main/docs/design/storage.md)**。


## 6. 开发体验（DX）：从 Rivet Actors 的启发到 Aura 的改进

> 灵感来源于 Rivet Actors 的 Actor 模型开发体验，但 Aura 在载体解耦、契约自省、持久状态归属和多语言支持上做了根本性改进。

### 6.1 Rivet Actors 的 DX 基线与 Aura 的改进点

Rivet Actors 提供了优秀的摊位开发体验：TypeScript SDK、自动 HTTP 端点生成、内置状态管理、WebSocket 连接管理、本地开发服务器。但它的核心限制在于：

| 维度 | Rivet Actors | Aura 的改进 |
|------|-------------|------------|
| **语言** | TypeScript/JavaScript（V8 隔离） | Rust 核心 + Python / Steel 进程内嵌 + nushell / induction 原生子进程 + 远端 effector 摊位 |
| **系统启动** | 数百毫秒（Node.js 进程 + V8 初始化） | 毫秒级（Tokio 运行时 + okm/Fjall 打开） |
| **摊位唤醒** | 几毫秒（V8 虚拟机激活） | 嵌入式 VM 就地创建或子进程载体驻留恢复，驱逐后按需重建 |
| **状态存储** | SQLite（同机共生，但单机瓶颈） | 单个 okm 实例：类型 ns 的 collections 落 Fjall（本地 durable）或 memory（测试/临时） |
| **类型安全** | TypeScript（运行时类型，编译期弱） | 宿主 Rust 编译期类型 + `interface_schema` 加载期自省 + okm schema 声明 |
| **多语言** | 仅 JS/TS | Python / Steel / nushell / induction 原生 guest / 远端 effector |
| **状态持久化** | SQLite 文件 | okm 原生值（nTLV / `okm_value::Variant`），非 CBOR / JSON blob |

### 6.2 摊位定义与生命周期

摊位通过 `Engine::register`（脚本 / Remote body）提交定义（详见 aura 仓库 [`docs/design/realm.md`](https://github.com/orbsh/aura/blob/main/docs/design/realm.md) §3、§4）。摊位是**多入口**的：每个 handler 用 `@on(event, key=...)` 装饰器（steel 为 `on` 内建，induction / nushell 为 schema 声明）声明监听的事件，事件名即 handler 的寻址名；`interface_schema` 由装饰器 / carrier 推导并与显式声明合并（receives、wildcard_receives、emits、dispatches、hooks、lifecycle、storage），未声明的 emit 被拒（ADR-0065 §1–§2）。事件不属于任何摊位：同名事件的一个队列可以有多个订阅者类型（一对多是结构性的）；`key` 声明的事件按 `(event, instance key)` 切片投递，无 key 的投递到单例实例。

生命周期：

1. **上传 / 注册（register）**：独立生命周期，可以永远不执行——Host 自省 `interface_schema()`（或从 `@on` / `on` 推导）一次，定义与 schema 写入 `BoothDef`（ns 31，动态段存 schema），脚本字节写内容寻址的 `CodeBlob`（ns 32），receives 派生 `EventRoute`（ns 25）与内存路由表；同名再注册热替换、重装路由并回收旧实例。
2. **唤醒（`__wake`）**：有事件或调用到达时，Host 激活实例（定义已持久化，状态按需经 `ctx.store` 从本类型 ns 的 collections 读写）；持久队列里该实例未消费的积压按游标继续送达。`__wake` / `__sleep` / `__on_timer` 是 `ctx.on` 的保留名钩子（ADR-0043 §3）：脚本写 `ctx.on("__wake", h)`，Rust 侧经 builder `.hook("__wake", h)`，schema 的 `hooks` 数组声明。
3. **处理**：按事件名寻址 handler 执行；handler 内可 `emit`，状态经 `ctx.store(op)` 立即写本类型 collections；永不调用 `interface_schema`。
4. **休眠（`__sleep`）**：`lifecycle.idle_ttl` 到期（或作业超 `max_exec` 预算）驱逐驻留：运行 `__sleep`，收回执行器与实例内存，状态仍在 collections（Scale-to-Zero）。
5. **版本变更**：新注册重新自省一次、更新 BoothDef 与路由；此前旧路由与驻留实例退出，下一条消息按新代码冷启动。

定时任务有两种声明方式：`lifecycle.cron` 是注册时的声明式列表（每项 `{"tag", "every"}`，如 `"5m"`，触发投递 `__on_timer` 作业），在激活 / 注册路径由轮盘按声明挂载；临时定时用命令式 `ctx.timer.register({"at_ms", "tag", "durable"})`（`durable: true` 写 `TimerEntry` ns27，重启后由 driver 重建，默认留在进程内轮子）；两者都汇入 `__on_timer` 的 `{"tags": [...]}` 载荷，不需要外部 CronJob（ADR-0016）。

**与 Rivet 的关键差异**：
- Rivet 的摊位状态是 JS 对象序列化到 SQLite；Aura 的状态是类型 collections 里的 document（okm 原生值），落在 Fjall 或 memory。
- Rivet 的定时是外部调度器触发；Aura 的定时是摊位 `lifecycle.cron` 声明与 `ctx.timer` 命令式定时，由 realm 轮盘驱动。
- Rivet 需要手动 `setState()` 才持久化；Aura 的 `ctx.store` 指令在宿主执行时立即进 WAL（`put_document` 等），不需要单独的保存动作。
- Rivet 的摊位逻辑只能用 JS；Aura 的摊位 body 可选 Python / Steel / nushell / induction 原生子进程 / 远端 effector，且是运行时替换定义与载体。

### 6.3 事件发现：interface_schema() 约定

脚本以 `@on` 装饰器（或 steel `on`、induction guest builder）声明接收的事件；Host 上传时自省一次（或从装饰器推导）构建事件路由表，schema 持久化进 BoothDef，执行路径永不自省。详见 aura 仓库 [`docs/design/realm.md`](https://github.com/orbsh/aura/blob/main/docs/design/realm.md) §4 与 [`docs/design/booth-api.md`](https://github.com/orbsh/aura/blob/main/docs/design/booth-api.md)。

**热替换**：通过 `Engine::register` 以同名类型重新提交定义 → 重新自省一次 `interface_schema()` → 更新 BoothDef 与路由、回收旧实例。无需重编译宿主二进制，也没有文件 watcher 式的"编辑即生效"守护进程。

**编译型摊位的情况**：Rust / C 等经 `induction-guest` 接入时，schema 由 `Guest` builder 的 `.on` / `.hook` 声明自动装配，也可手写 `interface_schema` 应答；不再有进程内 Rust 宏或 `#[aura::schema]` 派生。Python 摊位的形状：

```python
@on("add_to_cart", key="user_id")
def add(args):
    return {"added": True}

def interface_schema(args=None):
    return {"lifecycle": {"idle_ttl": "5m"}, "storage": {"collections": {}}}
```

**唯一约束**：声明必须符合 schema 结构——畸形声明在注册时被拒绝，不静默降级；脚本即文档——看到 `interface_schema()`（或装饰器）就知道这个摊位接收什么事件、如何寻址与声明哪些 collections。`interface_schema` 缺省时由 carrier 从装饰器 / `on` 内建推导，不是每个摊位都必须手写。

### 6.4 本地开发体验

Aura 的引擎是嵌入库 + 一个薄的 `aura` CLI；本地开发不依赖 Docker、etcd 或外部数据库：

```bash
# 用 KDL 配置启动（可选的 --config；不带时默认 memory 引擎、realm main）
$ cargo run -p aura-cli -- --config /path/aura.kdl

# CLI 当前是 Phase 0 的启动烟测：打开引擎、注册 echo / caller steel 摊位、
# 演练 define → ctx.dispatch → return 的链路（详细设计见 PLAN）
```

本地开发直接跑引擎测试（`cargo test -p aura-engine -p aura-realm --features steel,python,fjall`），或由嵌入方启动引擎并注册脚本定义；`--config` 读 `aura.kdl`（`node { id realm }`、`data { engine path }`、`mq { cursor_ttl }`），无 `aura dev` 监视服务器。

**对比 Rivet**：Rivet 本地开发需要 Node.js 运行时 + V8 隔离层。Aura 是单二进制，下载即用，无运行时依赖（嵌入方按需启用 carrier feature）。

### 6.5 测试体验

引擎测试是纯进程内、无网络的：用测试 harness 启动 memory 或临时目录的 Fjall 引擎，注册脚本摊位，直接 emit / invoke 断言结果与持久状态。

```rust
#[tokio::test]
async fn test_order_flow() -> anyhow::Result<()> {
    let engine = aura_engine::Engine::start(&aura_config::EngineConfig::default()).await?;
    engine.register(aura_booth::BoothType::script("order", "python", SOURCE)).await?;
    engine.emit_in("main", Some("test"), "order_created", serde_json::json!({"item": "widget"})).await?;
    let value = engine
        .invoke(
            aura_booth::InstanceId { booth_type: "order".into(), key: aura_booth::InstanceKey::Named("o1".into()) },
            "handle",
            serde_json::json!({"item": "gadget"}),
        )
        .await?;
    assert!(value.is_object());
    Ok(())
}
```

**与 Rivet 的差异**：Rivet 测试需要启动本地开发服务器或 mock SQLite。Aura 的测试是纯进程内——摊位在测试进程中直接运行（或由测试启动的 induction 子进程），临时目录 Fjall 无网络、无外部依赖；`aura_engine::EngineConfig::default()` 即 memory 引擎，适合快测。

### 6.6 部署体验

```bash
# 构建单个二进制（feature 决定内置哪些载体与存储引擎）
$ cargo build --release -p aura-cli
# 产物: target/release/aura

# 部署到目标机——不需要 Docker、不需要 K8S
$ scp target/release/aura user@server:/opt/aura/
$ ssh user@server "/opt/aura/aura --config /etc/aura/aura.kdl"

# KDL 里给出 node / data / mq；venue 事实由嵌入方（网关）程序化注入
```

**与 K8S 部署的对比**：

| 步骤 | K8S 部署 | Aura 部署 |
|------|---------|----------|
| 构建 | Dockerfile → docker build → push registry | `cargo build --release -p aura-cli` |
| 配置 | Deployment YAML + Service YAML + Ingress YAML | `aura.kdl`（`node` / `data` / `mq`） |
| 状态存储 | PVC + StorageClass + PV | Fjall 单目录（`data { engine "fjall"; path "..." }`） |
| 多机元数据同步 | StatefulSet + etcd + headless Service | 无需同步——元数据与事件/状态表在每节点独立的数据面 okm 实例（控制平面单写），联邦间 well-known 协议认证 |
| 扩缩容 | HPA + Metrics Server + CPU/内存阈值 | 摊位实例按 `idle_ttl` 自动驱逐 / 按需激活（Scale-to-Zero） |
| 传输/推送 | 外部 Ingress / Gateway | 网关（prism 等）作为独立组件接入，HTTP/WS 不内建在引擎里 |

### 6.7 Rivet 没有但 Aura 有的

**1. 声明式类型与存储契约**
Rivet 的 `setState()` 是运行时 API。Aura 的摊位状态由类型声明的 collections 与 okm schema 承载：集合、索引、reduce 在注册期编译为 `StorePlan`，`ctx.store` 的寻址绑定本类型 ns，跨类型访问不可表达（ADR-0026 §3）；宿主 Rust 侧享有编译期强类型，脚本侧由 `interface_schema` 与 schema 校验约束。

**2. 多语言载体 + 进程外隔离**
Rivet 的摊位逻辑只能用 JS。Aura 的每个摊位可自由选择载体——Python（AI/数据）、Steel（元编程）、nushell（管道/CLI）、induction 原生子进程（编译型语言）、远端 effector（隔离/跨机）——通过 `interface_schema()` 统一发现事件契约。隔离不在进程内沙箱里做：需要重隔离或跨机执行的摊位被明确放到进程外节点（wasm 通道已退役，ADR-0044）。

**3. 确定性的休眠 / 唤醒**
Rivet 的摊位休眠依赖 V8 堆快照，唤醒时需要反序列化整个堆。Aura 的摊位休眠是驱逐驻留（`__sleep`），状态始终在类型 collections（okm 原生值）里；唤醒时按需从 collections 重建，不依赖 VM 堆格式，不受 GC 暂停影响。

**4. 分布式边界**
Rivet 的状态是单机 SQLite，多副本需要外部同步。Aura 的元数据与摊位状态在每节点独立的 okm 实例里（控制平面单写，无共识），当前存储是本地 Fjall（SlateDB 仅配置形状未落）；联邦节点间 well-known 协议认证，数据跟随所属节点，不做全局复制。

### 6.8 DX 设计原则总结

1. **单二进制，零外部依赖**：开发者不需要安装 Docker/K8S/etcd/外部数据库，下载 Aura 二进制即可开发、测试、部署；载体与存储 feature 在构建期选入。
2. **状态即声明**：摊位状态是类型 collections 里的 document（ADR-0026 §3），由 `ctx.store(op)` 指令立即写 WAL 落盘；存算同引擎，没有第二份缓存或外部状态库。
3. **声明式生命周期**：`__wake` / `__sleep` / `__on_timer` 钩子、`lifecycle.idle_ttl` / `max_exec` / `concurrency` / `cron` 与 `ctx.timer` 声明摊位行为，不需要外部调度器。
4. **本地即生产**：本地开发用 memory 或临时目录 Fjall，生产用持久化目录 Fjall，行为一致——没有"本地能跑线上炸了"的问题。
5. **渐进式复杂度**：单机 → 多机组网走联邦形态（各节点独立 + well-known 协议认证；数据留在所属节点），不需要重写代码或引入新组件；SlateDB + S3 是未来可选的引擎后端（配置形状已定，adapter 未落）。

### 6.9 CLI 与嵌入形态

`aura` 二进制当前是单入口的引擎启动器：`aura [--config <aura.kdl>]`。`--config` 用 KDL 配置打开引擎（`node { id realm code_base_url? }`、`data { engine path }`、`mq { cursor_ttl }`），不带参数时用默认值（memory 引擎、realm `main`）；启动后执行 Phase 0 的 echo 烟测（注册 steel 摊位、define → `ctx.dispatch` → return 链），确认引擎可用。没有独立的 `auractl` 管理 CLI 制品，也没有虚构的 `aura build` / `aura serve` 子命令。

运行时的管理面属于嵌入方与网关：引擎以库形态嵌入（`Engine::start` + `register` / `call` / `emit_in` / `register_in` 等 API），网关（prism 等）负责连接、协议与对外管理接口；引擎的持久面在 Fjall 目录与 okm 表里，可按 [`storage.md`](https://github.com/orbsh/aura/blob/main/docs/design/storage.md) 的键空间布局直接检查。


## 7. 全景解构：大厂基建与新锐智能体平台竞品分析

在将本架构投入真实的商业 Web 服务之前，我们需要跳出极客视角，以严苛的工业级标准对当前市场上几款最具代表性的智能体运行平台进行高维度对账。

### 7.1 跨代技术矩阵横向速查表

| 维度 / 平台 | Google AX + Substrate | Rivet Actors | Windmill | 本架构 (Rust+Python/Steel+okm/Fjall) |
|------------|----------------------|--------------|----------|------------------------|
| **底层核心技术栈** | Go / K8s 控制面 / 容器沙箱 | Rust + V8 Isolates + FoundationDB | Rust (内核) + Python/TS (执行) + Postgres | 纯 Rust 引擎 + Python/Steel 内嵌 + induction 子进程 / 远端 effector + okm/Fjall |
| **语言开销与大小** | 厚重（容器 Pod 级）| 中等（V8 进程隔离）| 中等（依赖的多运行时环境较庞大）| 极轻（单二进制文件，单会话 ~27MB 内存）|
| **语言生态友好度** | 模型无关，全语系支持 | 偏向 JavaScript/TypeScript | 极度偏向 Python | 移除 JS 污染，对 Rust/Lisp 原生极佳 |
| **冷启动 / 恢复延迟** | ~200 毫秒 (Pod 内存快照解冻) | 几毫秒级 (V8 虚拟机瞬时激活) | 数十毫秒 (FaaS 工作进程调度) | 启动为 Tokio 运行时 + okm/Fjall 打开（毫秒级）；摊位唤醒按需创建嵌入式 VM 或恢复子进程驻留，驱逐后从 collections 重建 |
| **状态持有与防失忆** | 事件日志回放 (WAL / Replay) | 计算与 SQLite 存储同机共生 | 分布式异步工作队列（偏向无状态短时任务）| 单个 okm 实例：类型 ns 的 collections 落 Fjall/memory；元数据同实例，单节点自治无共识 |
| **空格敏感/边界歧义** | 视容器内运行的特定语言而定 | 视 JS/TS 闭包习惯而定 | 存在 Python 缩进与类型隐式转化断层 | 零二义性（S-表达式小括号确定性边界）|

> Rivet 的 DX 层面详细对比见 [§6.1](#61-rivet-actors-的-dx-基线与-aura-的改进点)。

### 7.2 核心竞品深度诊断剖析

#### ① Google 阵营 (AX + Agent Substrate) —— 工业级重型装甲车

- **架构本质**：Google 旨在通过重构 Kubernetes (K8s) 底层调度来接管大规模企业级智能体。AX 负责通过事件日志（Event Logging）回放实现长期任务的"断线原地复活"，Substrate 负责利用 Pod 级别的增量内存快照实现处于挂起/等待状态的智能体自动冷冻（Scale to Zero），从而实现 97% 的硬件利用率提升。
- **技术痛点**：由于其以 Pod 容器为最小隔离单位，架构极度庞大且严重依赖 K8s 生态。对于中小型灵活的 Web 服务而言，其部署运维成本、冷启动响应延迟（~200ms 级别延迟在实时 Web 场景中依然过高）极不划算。

#### ② Rivet 阵营 (Rivet Actors) —— 游戏级高并发轻量战斗机

- **架构本质**：由高并发多人联机游戏基建演进而来。它抛弃了容器，采用纯 Rust 开发的底层运行时，内嵌 V8 Isolates 虚拟机孤岛。每一个智能体或长时会话在内存中就是一个高敏捷的摊位，身边绑着一个内存级 SQLite，冷启动和休眠恢复达到了毫秒级。
- **技术痛点**：它捆绑了 JS 生态。尽管其宣称底层由 Rust 压榨性能，但目前其官方 SDK 和暴露的应用层 API 几乎全向 JavaScript/TypeScript（Bun / Node.js）倾斜。如果你反感 JS 的运行时开销、动态类型的松散以及 V8 的隐式内存损耗，Rivet 就会成为你技术洁癖上的巨大障碍。

#### ③ Windmill —— FaaS 基因的 Python 军火库

- **架构本质**：一个 Code-first 的高并发分布式异步任务编排与轻量 FaaS 平台。其最大的亮点是零侵入性——直接利用 Python 的类型提示（Type Hints）在后台自动生成标准的 JSON Schema，从而让普通的 Python 脚本可以直接作为 Tool 回调被大模型完美识别。
- **技术痛点**：它在本质上不是一个智能体常驻平台。它的底层是为"短时任务（Short-lived Jobs）"和定时脚本设计的。一个 Python 任务跑完即释放，缺乏像 AX 那样的事件状态机死守，也缺乏像 Rivet 这样的内存级同机共生（Co-located State）。在面对密集的"多智能体高频长时交互（Long-running Swarm loops）"时，无状态拉起的进程摩擦力显得过于厚重。

#### ④ Dapr —— Sidecar 抽象层的诱惑与代价

- **架构本质**：CNCF 孵化项目，通过 Sidecar 模式为每个服务附加"构建块"（State Management、Pub/Sub、Service Invocation 等），以 RESTful/gRPC 接口屏蔽底层实现差异。切换 Redis → Kafka → NATS 不需要改业务代码。
- **技术痛点**：每个调用经过 Sidecar 的一跳，延迟叠加。抽象层过重——每个构建块是一层 REST API 包装，而各领域已有事实标准协议（Kafka 的协议、Postgres 的协议、S3 的协议），在标准之上再抽象一层是退化。Dapr 的核心价值是跨云迁移和厂商锁定规避，但在技术栈可控的系统中，直接使用原生协议始终优于抽象层。Aura 的做法是进程内集成，没有 Sidecar，没有额外跳数。


## 8. 单机起手与分布式演进

### 8.1 核心洞察：起手式 ≠ 终极数据宿命

在主程序里用一个轻量的内存状态管理组件起手，从来都不耽误、也不妨碍系统未来去连接和使用任何垂直领域的专业外部数据库。

正如在常规开发中，我们在主进程里手写一个 `Mutex<HashMap>` 或者拉起一个 Tokio 状态通道作为执行期的缓存和业务状态机，这不妨碍我们在需要持久化的时候，用一条单次事务连接（Single-Trip）把数据顺手写入 PostgreSQL、或者归档进 S3 的 LanceDB 里。

如果顺着这层"起手式不等于终极数据宿命"的最高务实哲学，来重新审视"任何项目直接以 Fjall 起手"的合理性，核心的技术分水岭就不再是"能不能用别的数据引擎"，而是你从第一天开始，往你的二进制文件里注入的**"架构心智负荷与锁定代价"**有多重。

### 8.2 三种起手模式对比表

| 维度 | Mutex<HashMap> | 外部共识起手 | **Tokio 摊位 + Fjall** ✨ |
|------|---------------|--------------|---------------------------|
| **编码摩擦** | 极低 | 极高（状态机抽象） | **低**（简单 KV 接口） |
| **断电保护** | ❌ 无 | ✅ WAL + RaftLog | **✅ WAL** |
| **Scale-to-Zero** | ❌ 无（10 万摊位撑爆内存） | ✅ LSM-Tree | **✅ LSM-Tree** |
| **持久化** | ❌ 无（重启后状态丢失） | ✅（元数据 Raft + 数据 Fjall/S3） | **✅ Fjall 磁盘** |
| **未来扩展性** | ✅ 无限 | ⚠️ 全域绑共识（联邦语义下是方向性倒退） | **✅ 无限** |
| **心智负荷** | 极低 | 中（共识依赖） | **低** |
| **推荐场景** | 原型验证 | 确定需要数据级强一致复制（直接用 TiKV 等） | **通用起手式** ✨ |

**模式一：Mutex<HashMap> 起手（零依赖体验）**——项目刚敲下第一行代码时，状态就是 Rust 原生类型，不需要写任何序列化宏。致命缺陷：无断电保护、无 Scale-to-Zero、无持久化。

**模式二：外部共识起手（元数据协调枷锁）**——引入共识（Openraft 或 etcd）做跨节点协调，即使用途收窄到元数据（摊位注册/路由/配置）、不复制摊位数据，仍为协调逻辑绑进 Raft 的共识依赖。本架构已明确**不引入共识**：元数据与事件/状态表在每节点独立的 okm 实例里（控制平面单写），多机走联邦形态——联邦内部没有通向共识的路径，多控制面部署是方向性倒退而非扩展点。共识只在「数据级强一致复制」真实出现时由外部现成方案（TiKV 等）承担。

**模式三：Tokio 摊位 + 单机 Fjall 起手（工程学的最高折中）✨**——用 Fjall 替代 HashMap 几乎没有增加编码摩擦，却带来了：✅ 本地 bare-metal 级别的断电崩溃物理保护（WAL）、✅ 闲时内存自动归零（Scale-to-Zero）、✅ 读写速度快到物理硬件的极限、✅ 布隆过滤器微秒级定位。如果项目做大了需要多机形态，由于已经是摊位 + okm/Fjall 架构，直接演进到联邦模式（各节点独立 + well-known 协议认证，数据仍留在本地 Fjall；对象存储归档或 SlateDB+S3 是未来的可选后端方案），无需引入共识。**起手式不锁定终极宿命。**

### 8.3 起手式代码示例

#### Mutex<HashMap> 起手（零摩擦）

```rust
use std::collections::HashMap;
use std::sync::Mutex;
use tokio::sync::mpsc;

struct BoothState {
    data: Mutex<HashMap<String, Vec<u8>>>,
}

impl BoothState {
    fn new() -> Self {
        Self {
            data: Mutex::new(HashMap::new()),
        }
    }

    fn upsert(&self, key: &str, value: Vec<u8>) {
        self.data.lock().unwrap().insert(key.to_string(), value);
    }

    fn get(&self, key: &str) -> Option<Vec<u8>> {
        self.data.lock().unwrap().get(key).cloned()
    }
}
```

#### Tokio 摊位 + Fjall 起手（最佳折中）✨

```rust
use fjall::{Config, Keyspace, PartitionCreateOptions};
use std::sync::Arc;

struct BoothState {
    keyspace: Keyspace,
    partition: Arc<fjall::PartitionHandle>,
}

impl BoothState {
    fn new(path: &str) -> anyhow::Result<Self> {
        let keyspace = Config::new(path).open()?;
        let partition = keyspace.open_partition(
            "booth_state",
            PartitionCreateOptions::default(),
        )?;

        Ok(Self {
            keyspace,
            partition: Arc::new(partition),
        })
    }

    fn upsert(&self, key: &str, value: Vec<u8>) -> anyhow::Result<()> {
        self.partition.insert(key.as_bytes(), value)?;
        self.keyspace.persist(fjall::PersistMode::SyncAll)?;
        Ok(())
    }

    fn get(&self, key: &str) -> anyhow::Result<Option<Vec<u8>>> {
        Ok(self.partition.get(key.as_bytes())?.map(|v| v.to_vec()))
    }
}
```

#### 元数据演进：每节点独立，联邦认证

```rust
// 多机形态：元数据与状态表在每节点独立的 okm 实例（控制平面单写），数据落本地 Fjall
// 跨节点不做共识——联邦节点间经 well-known 协议认证身份，用户数据跟随所属节点

struct DistributedBoothState {
    meta: Arc<MetaStore>,          // 定义 / 路由 / 队列元数据（本节点 okm 实例）
    state: Arc<BoothState>,        // 类型 ns 的 collections（本节点 Fjall）
}

impl DistributedBoothState {
    async fn upsert(&self, key: &str, value: Vec<u8>) -> anyhow::Result<()> {
        // 数据直写本地 Fjall——无共识写路径；外部对象存储归档走资源授权
        self.state.upsert(key, value).await?;
        Ok(())
    }

    async fn locate(&self, booth: &str) -> anyhow::Result<NodeId> {
        // 元数据本节点读（控制平面单写 + 节点缓存）
        self.meta.locate(booth).await
    }
}
```

### 8.4 技术现实主义的胜利

状态管理框架只是工具，它不是禁锢业务宿命的牢笼。在项目的第一天，直接引入分布式网络共识这样厚重的逻辑，往往会因为过度设计（Over-engineering）而把早期的业务演进速度活生生拖垮。

但如果采用**"最轻量的 Tokio 摊位消息管道 + 单机内嵌 Fjall"**作为新项目的通用起手核心——这既提供了启动速度、内存安全和冬眠效率，又把面向所有外部数据库（Postgres, S3, LanceDB）进行后期大一统演进的大门敞开着。单机运行完全没有问题，它是这套架构走向工业化最稳健、最清醒、低开销的第一步。

---


## 9. 工业适用性诊断与通用场景

这套由单个 okm/Fjall 实例（本地存储，元数据同实例单写无共识）+ 多语言载体（Python/Steel 进程内嵌、induction 子进程、远端 effector）铸造的纯 Rust 存算一体架构，在工业落地中具有极强的普适性。它不仅兼容网关、FaaS、任务平台和游戏场景，甚至能在这几个场景里引发架构颠覆。

### 9.1 四大核心场景的工程适用性诊断

#### API 网关场景：适合（实现"动态策略、零网络开销"）

传统的 API 网关（如 Kong 或 APISIX）在处理高级路由（如：动态限流、AB 测试分流、用户鉴权）时，通常必须频繁地去读取外部缓存，或者在 Nginx 内部塞满晦涩的 Lua 脚本。

**在本架构下**：每个 API 路由策略或每个租户都是集群里的一个分布式摊位。网关收到请求后，不需要经过任何网络跳转，直接在进程内存里、通过 Fjall 快速捞出该路由的最新规则，并由声明为 Steel / Python 或 induction 原生子进程的摊位即时执行。

**关键点**：由于元数据每节点独立（控制平面单写 + 节点缓存），你修改本节点网关规则后立即生效，且没有外部缓存单线程死锁或集群脑裂的风险。

#### FaaS 平台场景：互补（打通"有状态 Serverless"的死穴）

传统 FaaS（如 AWS Lambda 或 Vercel Functions）最致命的痛点是"无状态（Stateless）"。函数每次拉起都要重新去数据库连线、握手、查配置（冷启动长达数百毫秒），这在行业里催生了对类似 Cloudflare Durable Objects（有状态持久化对象）的强烈渴望。

**在本架构下**：你不需要像 Rivet 那样去捆绑重型臃肿的 V8 和 JS 生态。用户自己决定这一毫秒是用 Steel、Python 还是 induction 原生子进程来跑 FaaS。

**关键点**：它提供了Scale-to-Zero（闲时内存归零）与系统低开销启动后，摊位唤醒为微秒级（嵌入式 VM 瞬时创建）。函数不活动时，状态在 Fjall 磁盘中以紧凑的 SSTables 形式冬眠，不侵占 1 字节的 RAM；请求命中时，okm 从 Fjall 读回类型 ns 的 collections，宿主按需重建嵌入式 VM 或拉起子进程 / 远端实例执行。

#### 任务编排平台（如 Windmill/Prefect）：超越（移除调度队列膨胀）

像 Windmill 这样的任务平台，其底层为了维护任务调度队列、并发锁和重试状态，必须高度依赖一个吞吐量极大的 PostgreSQL 或外部队列。当遇到百万级微型任务并发时，外部数据库连接池会瞬间枯竭。

**在本架构下**：每一个长时流式任务（Workflows）本身就是一个独立的摊位。任务的每一个 Step、每一步重试状态，都被原子化地写进本地物理 Fjall 引擎中。

**关键点**：它彻底消除了外部调度队列。任务状态就在计算引擎的贴身进程内存里，不需要跨进程 IPC，不需要外部锁。它比 Windmill 更轻、更快，且天然具备跨机房的断线防失忆防猝死（Fault-tolerance）能力。

#### 游戏服务器场景：它的老本行（游戏级高并发摊位的 Rust 回归）

Rivet Actors 为什么要用这一套设计？因为他们原本就是做多人联机游戏房间（Game Rooms）和玩家实时状态（Player Stateful）托管出身的。

**在本架构下**：你用纯 Rust 实现了比 Rivet 更纯粹、更干净的原生游戏运行时。

**关键点**：一个游戏房间就是一个摊位，玩家的所有走位、血量、装备变动（State Mutate）按需经 ctx.store 写本类型 collections，随写随落 Fjall WAL（同房间状态不跨节点复制，房间归属固定节点——强一致复制的诉求交给外部 TiKV 类方案）。游戏结束时，Fjall 异步执行一次大块物理刷盘。由于彻底踢出了 JS/V8 的垃圾回收（GC）开销，主程序可以跑到上千帧的平滑度，单机挂载数万玩家房间系统也绝不卡顿。

### 9.2 三个全新硬核应用场景

除了上述四个经典领域，这套单个 okm/Fjall 实例 + 同实例元数据表 + 多语言载体的全栈架构，还能在以下三个涉及通用、前沿开发的环境中展现出适用性：

#### 分布式工业物联网与边缘计算（Edge AI & IoT Gateways）

在风力发电厂、车联网、无人机编排或自动化工厂机房中，硬件设备往往处于"弱网、低功耗、本地磁盘寸土寸金"的恶劣物理环境里。你不可能在边缘机房里塞进庞大的 K8s 集群或者 PostgreSQL 数据库。

**怎么玩**：把这个单文件二进制程序直接扔在边缘网关（如树莓派或工业单板机）上。由于 Fjall 的 LSM 结构极度抗断电损耗，边缘节点各自独立自治（元数据本地单写，联邦间 well-known 协议认证）。采集到高频传感器数据时，Python 摊位在本地内存中运行 Numpy 异常检测；发现危机时立刻交给 Steel 摊位运行确定性的关断策略脚本。微秒级响应，完全不需要连向云端。

#### 现代 Web 3.0 / 联盟链与可信去中心化账本（Consensus Ledgers）

传统的区块链底层（如以太坊节点）在执行智能合约时，架构笨重。需要全网共识的账本场景，共识层直接采用成熟方案（把多数派共识交给专门的区块链/账本引擎），合约与业务逻辑作为 Aura 摊位（Steel / Python / induction 原生子进程）在本地执行，状态落本地类型 collections；Aura 自身不做共识层。

#### 企业私有化"无头"AI 程序员 Agent 矩阵（Headless Coding Matrix）

当公司需要部署 1000 个无处不在、24/7 在后台自动审查 Git 代码、跑自动测试并修改 Bug 的"AI 程序员"时，每个 AI 程序员就是一个常驻或冬眠的分布式摊位。AI 需要去外网爬取 API 文档时，调用 Python（PyO3）异步网络库；当它要结合本地文件跑 PyTorch 权重或者语义分析时，调用 PyO3 Python；当它要执行危险的本地编译时，放到远端 effector 的容器节点（摊位声明 requires Container），不进入宿主进程。所有的思考逻辑、进度、避坑备忘录，完全不需要依赖外部队列，直接写本类型 collections 持久化在本地 okm/Fjall 中。

### 9.3 架构师的核心优势

这套架构之所以能在这么多南辕北辙的通用、极限场景里同时展现出适用性，不是因为它的功能多，恰恰相反，是因为它把不该存在的中介全部移除了（The Best Part is No Part）。

它在物理层面上消灭了网线两端的序列化和反序列化，把多核 CPU、NVMe 物理磁盘和多语言虚拟机的内存空间直接贴合在同一个机位上。在通用开发环境里，这是一种简洁的设计取向。

---


## 10. 常规 Web 服务适用性

Aura 的核心场景是高并发有状态流（游戏、IM、秒杀、AI 智能体）。对于常规 Web 服务（CRUD、电商、企业管理系统），需要判断哪些子场景适合 Aura、哪些应该回退到传统关系型数据库。

### 10.1 数据映射

常规 Web 的业务数据按特性映射到 Aura 的双轨记忆：

| 业务数据类型 | 传统做法 | Aura 映射 |
|---|---|---|
| 高频状态事务（购物车、库存、Session） | Redis | 类型 ns 的 collections（okm/Fjall）：摊位状态本地持久化，0 网络 RTT；多机不复制 |
| 流水事件（订单历史、审计日志） | 日志表或 Kafka | 事件平面持久表（MqData/MqCursor 落 okm/Fjall，保留由游标水位与 cursor_ttl 约束）；长期归档走外部 store |
| 海量历史只读分析（报表、全文检索） | 读写分离、Elasticsearch | 外部 store 经资源授权访问（object / archive / sql），不在 aura 引擎内建列式存储 |

### 10.2 适合的子场景

- **高并发状态变动**（秒杀、抢单）：摊位进程内 MPSC 排队，单机承载传统架构需要多机加外部缓存才能扛住的并发量
- **无盘化弹性部署**：摊位驻留按 idle_ttl 驱逐（Scale-to-Zero），状态留在本地 Fjall 的类型 collections；外部归档交由资源授权的 store

### 10.3 不适合的子场景

- **Ad-hoc 任意维度 SQL 查询**：热数据是 Fjall 的 KV blob，冷数据是 S3 列式切片，无法执行多表 JOIN + GROUP BY。注：[Arrow 大一统 HTAP 引擎](arrow-unified-htap-engine.md) 已部分解决此问题
- **后台管理 / ERP / CRM**：80% 工作是表格报表关联查询
- **团队门槛**：嵌入式脚本载体与 `ctx.store` 指令契约对初级开发者不友好（共识已不在架构内，不再是门槛）

### 10.4 混合架构

常规 Web 服务同时包含"高并发核心模块"和"常规 CRUD"时，采用混合：
- CRUD 剥离给外部数据库（如需要关系型查询）
- 高并发状态引擎用 Aura

不要让技术情怀变成业务迭代的绊脚石。

---

## 参考资料

- [1] 针对 NoSQL 盲目狂热与多库联合带来的数据一致性雪崩研究 (2025/2026 技术综述)
- [2] 现代高速多核 CPU 与 RDBMS 共享内存缓冲的吞吐量基准测试 (2026/03)
- [3] InfoQ 2026/05: Google 开源 AX 与 Agent Substrate 构建 K8s 智能体专属控制平面

---


## 交叉引用

本文档是架构设计的终极落地方案，与以下详细分析形成完整的决策闭环：

- **[Arrow 大一统 HTAP 引擎](arrow-unified-htap-engine.md)**：Fjall + Arrow + Polars 全链路存算一体，含 7 种数据格式底层字节排布对撞。
- **[Aura + Fluxora DevOps](aura-fluxora-devops.md)**：脚本即代码（Script-as-Code）的工程实践，含 GitOps 工作流、CI/CD 配置、脚本测试与调试。
- **[Redis 批判](redis-critique.md)**：详细论证不用 Redis 的原因，§9.6 是摘要版。
- **[MySQL 批判](mysql-critique.md)**：MySQL 的 SQL 反模式与分片幻觉，本架构选择嵌入式 KV。
- **[SurrealDB](unified-data-layer.md)**：现代多模型数据库的替代方案，本架构可选择 SurrealDB 作为关系型补充。
- **[嵌入式脚本语言选型](embedded-script-languages.md)**：Rune/Steel/Koto 的技术对比，本架构坚定选择 Steel Lisp。
- **[编辑器选型](editor-selection-2026.md)**：Helix vs Neovim 的深度分析，本架构可在 Neovim 中使用 Fennel/Steel 元编程。
- **[Nginx 批判](nginx-critique.md)**：Nginx 的遗留设计，本架构可选择 Envoy/Pingora 作为现代网关。
- **[反应式架构](flux-architecture.md)**：Aura §5 场域模型是反应式架构的进程内实现——摊位写入 Fjall → emit 事件 → 订阅者进程内收到，零网络跳数，不依赖外部流处理引擎。
- **[Wasm 统一运行时](wasm-unified-runtime.md)**（历史方案）：wasm 通道已退役（ADR-0044）；Rust / 编译型语言的摊位通道是 induction 原生子进程与远端 effector 节点。

