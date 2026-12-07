# 架构选择与批判

> **语言：** [English](architecture-choices-en.md)（主文档）· [中文](architecture-choices.md)

## 判断轴

**核心哲学**：判断以终态为基准，长期收益优先于实现省事；本质复杂度不可削减，只选择它在哪里被承担；不为能力缺口拼装组件。

*   **按终态实施**：以最终形态为基准，不以临时形态为前提。会被已知路线图推翻的前提不构成排除性论据；结论随之反转时，先改路线图，再做判断（[Fractal](Fractal.md) §认识论纪律）。
*   **长期收益优先**：代价要预付。"先跑起来、以后再重写"被否定——重写要重新理解业务、重新处理边界、重新测试，成本高于一开始就做对（[原型/快速开发迷思](prototype-myth.md)）。
*   **本质复杂度不可削减**："简单"只是把代价从编译期转移到运行期与人的身上。以"大道至简"为名的表达力阉割，账最后在线上事故与样板代码里结清（[Go、Zig 与反智主义](go-zig-anti-intellectualism.md)）。
*   **拒绝拼凑与过渡态**：为每个能力缺口加一个组件是补丁式架构；过渡方案会被当成终态长期存活。

## 通信：WS 默认，HTTP 退为边缘

**核心哲学**：长连接是默认通道，HTTP 是通用客户端的入口，不是内部协议。

*   **内部服务用 WS + Postcard**：长连接复用、全双工、二进制帧，吞吐与延迟接近裸 TCP；文本帧直接跑 JSON，调试、日志与跨语言对齐不需要额外成本。详见 [KV server 网络访问层](kv-storage-engine.md)。
*   **gRPC 两头不占**：头开销被二进制帧替代、强类型被 Postcard 覆盖，却多出 protobuf 工具链与网关配置；对浏览器与通用客户端也不友好。
*   **入口也收在 WS**：人、CLI、脚本走同一条协议，连接钉在常驻接入层，负载均衡与断线重连由场域统一解决一次。HTTP + SSE 会让每个组件各自暴露端点，入口协议碎片化。详见 [传输裁决](stateless-agent-architecture.md)。
*   **HTTP 保留为兼容边缘**：curl、浏览器、任意语言 SDK 需要它；核心通道不用它做推送。认证也不靠握手头——先连上，再登录，凭证随一帧上行（[Flux 架构](flux-architecture.md)）。
*   **不做降级路径**：为长连接备 long-polling，是为别人并不属于你的约束付税（[Fractal](Fractal.md) §生态与选型判断）。

## 容器网关

**核心哲学**：云原生网关必须是动态的、解耦的、协议无关的。基于 Nginx 的"硬编码"是遗留的，被拒绝。

### Envoy Gateway（标准）
*   **角色**：Kubernetes Gateway API 的参考实现。
*   **为何**：解耦控制平面（Manager）和数据平面（Envoy Proxy）。云提供商的标准。
*   **架构**：两个独立镜像：`envoyproxy/gateway`（控制器）和 `envoyproxy/envoy:distroless-v...`（数据平面）。

### APISIX / OpenResty（拒绝）
*   **批判**：基于 Nginx + Lua VM。由于依赖 Nginx 的多进程模型和 Lua 状态复杂性，"反云原生"。
*   **结论**：Rust/Go 时代的技术倒退。只有在极端启动速度或低资源开销是*唯一*指标时才考虑。

### Traefik / Kong
*   **Traefik**：良好的开发者体验（DX），自动发现，但深度流量治理能力较弱。
*   **Kong**：重型企业标准。如果简单的 Gateway API 支持就够用，则是大材小用。

### Pingora（观察名单）
*   **未来潜力**：Cloudflare 的 Rust 代理框架。零拷贝、内存安全、异步。
*   **相关性**：展示了高性能网络的方向（Rust > C/Nginx）。

## 镜像仓库策略

**核心哲学**：网络级认证 > 应用级 RBAC。简洁 > 功能膨胀。

### Zot + WireGuard（首选）
*   **为何 Zot**：
    *   **特性**：原生垃圾回收、数据保留策略、对象存储（S3）支持。
    *   **可维护性**：单二进制文件。替代了一个脆弱的 OpenResty/Lua 删除脚本（`deletion.lua`），那是维护噩梦。
*   **安全哲学**：
    *   **零认证设计**：人类很少直接触碰仓库。无认证/密码意味着不需要 HTTPS。
    *   **网络边界**：由于没有应用级安全，访问严格限制在内部或通过 WireGuard VPN。
*   **外部集群策略**：
    *   **独立性**：在每个外部集群部署专用的轻量级仓库。
    *   **离线能力**：即使中央链路断开，集群也能工作。
    *   **隔离**：客户镜像的物理分离防止泄露。不需要复杂的、分布式的或 P2P 的"超级仓库"。

### Harbor（拒绝）
*   **结论**："巧克力味的屎"——表面光鲜，架构空洞。
*   **分析**：详见完整案例研究：[harbor-critique.md](./harbor-critique.md)
*   **总结**：CNCF 毕业是政治胜利，不是技术胜利。伪微服务、依赖地狱和安全错位使其成为遗留负担。

## 数据与缓存

**核心哲学**：网络 RTT 是瓶颈，不是查询执行时间。

### 统一引擎（首选）
*   **结论**：一个引擎覆盖 KV、图与关系，胜过 Redis + SQL + 插件逐项补齐。查询、控制流与变量在同一语法空间里完成。
*   **okm（Object-Keyspace Mapping）**：实现层形态——schema 用 Rust derive 声明，编译期生成字节编解码与索引常量，替代运行期建表；底座是嵌入式 KV（Fjall/redb），进程内读取零 RTT。它省的是 schema 演进成本，不是存储能力。详见 [KV 存储引擎](kv-storage-engine.md)。
*   **可靠性交对象存储**：本地盘只当块设备（XFS），共享与冗余交 S3，不在文件系统上自建副本。
*   **共识不重写**：元数据单写不需要共识层；数据级强一致复制交现成方案。详见 [共识协议](consensus-protocol.md)。
*   **本地 KV 优先**：进程内读写 ns~μs，网络缓存 0.1~2ms；"内存级数据库"部署在远端时，收益被 RTT 抵消。

### SurrealDB（同方向的产品形态）
*   **结论**："数据栈的收敛"。统一引擎（KV + 图 + 关系型）。
*   **分析**：详见完整分析：[unified-data-layer.md](./unified-data-layer.md)
*   **总结**：超越 PG+插件膨胀。SurrealQL 提供类 Rust/Nu 的人体工程学和图灵完备性。由于网络延迟，与 Redis 的性能差距可以忽略不计。

### Redis（拒绝）
*   **结论**："网络 RAM 陷阱"。为本地状态问题引入高延迟开销。
*   **分析**：详见完整批判：[redis-critique.md](./redis-critique.md) 和 [nginx-critique.md](./nginx-critique.md)
*   **总结**：PHP-FPM 无状态的权宜之计。网络 RTT 主导查询时间。分布式集群只是弱一致性的分片。

### 其他候选
*   **SpaceTimeDB**：逻辑在数据库内运行（Wasm），完全消除 RPC/序列化开销。
*   **Aerospike**：高性能，混合内存/SSD，但需要特定硬件。
*   **本地 KV**：Fjall、Redb、RocksDB。"如果跳过网络，0.1ms 查询就很好"。

## SQL：PG 唯一，MySQL 出局

**核心哲学**：只有集合语义的即席查询才值得上 SQL；单键与范围访问交给键空间。

*   **SQL 是额外抽象**：纯 KV 之上加 Parser + Optimizer 才成为数据库；模型简单时，key 范式就是模型（[KV 存储引擎](kv-storage-engine.md)）。
*   **新项目跳过 MySQL**：PG 在 ACID、扩展性、JSONB、全文检索、GIS、物化视图每个维度持平或碾压，MySQL 没有一个维度真正胜出。MySQL 的 RR 默认隔离级别是工程缺陷的掩护，JSON 类型是 TEXT 换了个名字（[MySQL 批判](mysql-critique.md)）。
*   **MySQL 唯一正当用途是遗留迁移**：从 MySQL 迁到 PG 成本最低。
*   **反应用层分库分表**：分区由引擎管理（[Fractal](Fractal.md) §系统形态）；ORM 把关系代数降维成对象图，性能债务留到运行期（[查询语言设计](query-language-design.md)）。

## 语言：Rust 默认，Python 中立

*   **Rust 是默认**：任何活过一次性的东西。理由不是性能崇拜，是"严谨不可省，类型系统是严谨的最低成本载体"——数据流分析在所有语言里都要做，区别只是编译器验还是人脑记（[编程语言选型](language-selection.md)）。
*   **Python 中立**：领地在数据、AI、胶水与短期脚本；Rust 写核心、PyO3 暴露接口是它的正确用法。越界写 Web 后端、系统工具、长期大项目即被否定。
*   **Java 排斥**：启动与资源开销、语言冗长、JAR 部署模型与现代二进制分发不匹配；生态是衰退中的大数据时代遗产。
*   **PHP、Go 厌恶**：反智设计的两个典型——PHP 让类型裸奔，Go 用"简单"换掉表达力，复杂度都从编译期转移到运行期（[Go、Zig 与反智主义](go-zig-anti-intellectualism.md)）。
*   **Nushell、Lisp**：象限内的工具，不是排序项（[编程语言选型](language-selection.md)）。

## 通用"反模式"
*   **"PHP + Redis + MySQL + Nginx"**：遗留技术栈。"补丁式架构"，为了解决同步阻塞模型引起的性能问题而增加复杂性。
*   **膨胀软件**：仅为了运行就需要 Redis/MySQL 的项目（如 Harbor），如果存在更简单、自包含的替代方案，则被拒绝。

---

## 交叉引用

本文档是架构决策的总览，与以下详细分析形成完整的决策闭环：

- **[Redis 批判](redis-critique.md)**：详细论证 Redis 为何是"网络 RAM 陷阱"。
- **[Nginx 批判](nginx-critique.md)**：详细论证 Nginx 为何是"2004 年的遗留物"。
- **[Harbor 批判](harbor-critique.md)**：详细论证 Harbor 为何是"企业膨胀的典型案例"。
- **[阿里云批判](aliyun-critique.md)**：详细论证阿里云的战略误判。
- **[SurrealDB](unified-data-layer.md)**：详细分析 SurrealDB 作为统一数据层的架构哲学。
- **[MySQL 批判](mysql-critique.md)**：详细论证 MySQL 的 SQL 反模式和分片幻觉。
- **[KV 存储引擎](kv-storage-engine.md)**：键空间设计、通道取舍、okm 实现。
- **[无状态 Agent 架构](stateless-agent-architecture.md)**：入口 WS、内部无连接的传输裁决。
- **[编程语言选型](language-selection.md)**：四象限领地与被淘汰语言。
- **[嵌入式脚本语言选型](embedded-script-languages.md)**：Rune/Steel/Koto 的技术对比。
- **[编辑器选型](editor-selection-2026.md)**：Helix vs Neovim 的深度分析。

**统一的第一性原理**：不搞技术崇拜，不吃开源画的大饼，只看真实的硬件物理限制与团队生产力。