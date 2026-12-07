# Architecture Choices and Critiques

> **Languages:** [English](architecture-choices-en.md) (primary) · [中文](architecture-choices.md)

## Decision Axes

**Core philosophy**: Judgment is anchored on the terminal state; long-term payoff outranks implementation convenience; essential complexity is irreducible, so the only choice is where it gets carried; never patch a capability gap by bolting on another component.

*   **Terminal state first**: Judge against the final form, not a temporary one. A premise that the known roadmap will overturn is not a valid exclusion argument; when the conclusion flips, amend the roadmap first and then re-judge ([Fractal](Fractal.md), epistemology discipline).
*   **Long-term payoff first**: Pay the cost up front. "Get it running, rewrite later" is rejected—a rewrite means re-understanding the domain, re-handling edge cases and re-testing, which costs more than doing it right once ([Prototype Myth](prototype-myth-en.md)).
*   **Essential complexity is irreducible**: "Simple" only moves cost from compile time onto the runtime and onto people. Expressiveness amputated in the name of "simplicity" is repaid as production incidents and boilerplate ([Go, Zig and Anti-Intellectualism](go-zig-anti-intellectualism-en.md)).
*   **No patchwork, no transitional states**: Adding a component per capability gap is patch-style architecture, and transitional states get mistaken for terminal ones and live on.

## Transport: WS by Default, HTTP as the Edge

**Core philosophy**: A long-lived connection is the default channel; HTTP is the entry point for generic clients, not an internal protocol.

*   **Internal services use WS + Postcard**: connection reuse, full duplex, binary frames—throughput and latency approach raw TCP; text frames carry JSON directly, so debugging, logging and cross-language alignment cost nothing extra. See [KV server network layer](kv-storage-engine-en.md).
*   **gRPC occupies neither end**: header overhead is replaced by binary frames, static typing is covered by Postcard, and all that remains is the protobuf toolchain and gateway configuration—plus poor support for browsers and generic clients.
*   **The entry point is WS too**: humans, CLIs and scripts speak one protocol; the connection is pinned at the resident access layer, so load balancing and reconnection are solved once by the field. HTTP + SSE would expose an endpoint per component and fragment the entry protocol. See [the transport ruling](stateless-agent-architecture-en.md).
*   **HTTP remains as the compatibility edge**: curl, browsers and arbitrary-language SDKs need it; the core channel does not use it for push. Authentication does not ride on handshake headers either—connect first, log in after, credentials travel in one upstream frame ([Flux Architecture](flux-architecture.md)).
*   **No fallback paths**: keeping long-polling behind a long-lived connection is paying tax for constraints that are not yours ([Fractal](Fractal.md), ecosystem judgments).

## Container Gateway

**Core philosophy**: A cloud-native gateway must be dynamic, decoupled and protocol-agnostic. Nginx-based "hardcoding" is legacy and rejected.

### Envoy Gateway (standard)
*   **Role**: The reference implementation of the Kubernetes Gateway API.
*   **Why**: It decouples the control plane (Manager) and the data plane (Envoy Proxy). The cloud-provider standard.
*   **Architecture**: Two separate images: `envoyproxy/gateway` (controller) and `envoyproxy/envoy:distroless-v...` (data plane).

### APISIX / OpenResty (rejected)
*   **Critique**: Built on Nginx + a Lua VM. Because it depends on Nginx's multi-process model and Lua's state complexity, it is "anti-cloud-native".
*   **Conclusion**: A technical regression in the Rust/Go era. Considered only when extreme startup speed or low resource overhead is the *only* metric.

### Traefik / Kong
*   **Traefik**: Good developer experience (DX), auto-discovery, but weaker deep traffic-governance capability.
*   **Kong**: A heavyweight enterprise standard. Overkill when simple Gateway API support suffices.

### Pingora (watch list)
*   **Future potential**: Cloudflare's Rust proxy framework. Zero-copy, memory-safe, async.
*   **Relevance**: It shows the direction of high-performance networking (Rust > C/Nginx).

## Image Registry Strategy

**Core philosophy**: Network-level authentication > application-level RBAC. Simplicity > feature bloat.

### Zot + WireGuard (preferred)
*   **Why Zot**:
    *   **Features**: Native garbage collection, data-retention policies, object storage (S3) support.
    *   **Maintainability**: A single binary. It replaces a fragile OpenResty/Lua deletion script (`deletion.lua`) that was a maintenance nightmare.
*   **Security philosophy**:
    *   **Zero-auth design**: Humans rarely touch the registry directly. No auth/password means no HTTPS is needed.
    *   **Network boundary**: Since there is no application-level security, access is strictly limited to the internal network or through the WireGuard VPN.
*   **External cluster strategy**:
    *   **Independence**: Deploy a dedicated lightweight registry in each external cluster.
    *   **Offline capability**: The cluster keeps working even if the central link goes down.
    *   **Isolation**: Physical separation of customer images prevents leakage. No complex, distributed or P2P "super-registry" is needed.

### Harbor (rejected)
*   **Conclusion**: "Chocolate-flavoured shit" — glossy on the surface, hollow in architecture.
*   **Analysis**: See the full case study: [Harbor Critique](./harbor-critique-en.md)
*   **Summary**: CNCF graduation is a political victory, not a technical one. Pseudo-microservices, dependency hell and misplaced security make it a legacy burden.

## Database and Cache Positions

**Core philosophy**: Network RTT is the bottleneck, not query execution time.

### Unified engine (preferred)
*   **Conclusion**: One engine covering KV, graph and relational beats Redis + SQL + a pile of plugins. Query, control flow and variables live in one syntax space.
*   **okm (Object-Keyspace Mapping)**: The implementation-layer form — schema is declared as Rust derives; byte codecs and index constants are generated at compile time instead of runtime DDL; the base is an embedded KV engine (Fjall/redb) with zero-RTT in-process reads. What it saves is schema-evolution cost, not storage capability. See [KV Storage Engine](kv-storage-engine-en.md).
*   **Reliability goes to object storage**: local disks are pure block devices (XFS); sharing and redundancy go to S3, never self-built replicas on a filesystem.
*   **Never rewrite consensus**: single-writer metadata needs no consensus layer; data-level strong replication is delegated to an existing implementation. See [Consensus Protocol](consensus-protocol-en.md).
*   **Local KV first**: in-process reads run in ns~μs versus 0.1~2ms over the network; an "in-memory database" deployed remotely has its gain erased by RTT.

### SurrealDB (a product in the same direction)
*   **Conclusion**: "The convergence of the data stack". A unified engine (KV + graph + relational).
*   **Analysis**: See the full analysis: [Unified Data Layer](./unified-data-layer-en.md)
*   **Summary**: It goes beyond PG + plugin bloat. SurrealQL offers Rust/Nu-like ergonomics and Turing completeness. Because of network latency, the performance gap against Redis is negligible.

### Redis (rejected)
*   **Conclusion**: The "network RAM" trap. It imports high-latency overhead into what is a local-state problem.
*   **Analysis**: See the full critique: [Redis: the "Network RAM" Trap](./redis-critique-en.md) and [Nginx Critique](./nginx-critique-en.md)
*   **Summary**: A stopgap for PHP-FPM's statelessness. Network RTT dominates query time. A distributed cluster is just weakly consistent sharding.

### Other candidates
*   **SpaceTimeDB**: Logic runs inside the database (Wasm), eliminating RPC/serialization overhead entirely.
*   **Aerospike**: High performance, hybrid memory/SSD, but it requires specific hardware.
*   **Local KV**: Fjall, Redb, RocksDB. "If you skip the network, a 0.1ms query is just fine".

## SQL: PostgreSQL Only, MySQL Out

**Core philosophy**: SQL earns its place only for set-semantics ad-hoc queries; single-key and range access belongs to the keyspace.

*   **SQL is extra abstraction**: a real database is "KV plus a parser and an optimizer"; when the model is simple, the key pattern *is* the model ([KV Storage Engine](kv-storage-engine-en.md)).
*   **New projects skip MySQL**: PG ties or crushes on every dimension—ACID, extensibility, JSONB, full-text search, GIS, materialized views—and MySQL wins on none. MySQL's default RR isolation level covers for an engineering defect, and its JSON type is TEXT under a new name ([MySQL Critique](mysql-critique-en.md)).
*   **The only legitimate use of MySQL is legacy migration**: moving MySQL → PG is the cheapest migration path.
*   **No application-level sharding**: partitioning is the engine's job ([Fractal](Fractal.md), system form). ORMs degrade the relational algebra into an object graph and leave the performance debt to runtime ([Query Language Design](query-language-design-en.md)).

## Languages: Rust by Default, Python Neutral

*   **Rust is the default** for anything that outlives a one-off script. The reason is not performance worship but "rigor is not optional, and a type system is its cheapest carrier"—data-flow analysis happens in every language; the only difference is whether the compiler or a human head performs it ([Language Selection](language-selection-en.md)).
*   **Python is neutral**: its territory is data, AI, glue and short-lived scripts; Rust core + PyO3 surface is its correct use. Using it for web backends, system tools or long-lived large projects is a boundary violation and is rejected.
*   **Java is rejected**: startup and memory overhead, verbosity, and a JAR deployment model that does not fit modern binary distribution; its ecosystem is the legacy of a receding big-data era.
*   **PHP and Go are disliked**: two archetypes of anti-intellectual design—PHP let types run naked, Go traded expressiveness for "simplicity"; both shift complexity from compile time to runtime ([Go, Zig and Anti-Intellectualism](go-zig-anti-intellectualism-en.md)).
*   **Nushell and Lisp** are tools inside their quadrants, not items in a ranking ([Language Selection](language-selection-en.md)).

## Common "Anti-Patterns"
*   **"PHP + Redis + MySQL + Nginx"**: A legacy stack. "Patch-style architecture": complexity added to work around the performance problems caused by a synchronous blocking model.
*   **Bloatware**: Projects that need Redis/MySQL merely to run (such as Harbor) are rejected when a simpler, self-contained alternative exists.

---

## Cross-references

This document is the overview of the architecture decisions; together with the detailed analyses below it closes the decision loop:

- **[Redis Critique](redis-critique-en.md)**: The detailed argument for why Redis is a "network RAM trap".
- **[Nginx Critique](nginx-critique-en.md)**: The detailed argument for why Nginx is a "relic of 2004".
- **[Harbor Critique](harbor-critique-en.md)**: The detailed argument for why Harbor is "a textbook case of enterprise bloat".
- **[Aliyun Critique](aliyun-critique-en.md)**: The detailed argument for Aliyun's strategic misjudgment.
- **[Unified Data Layer](unified-data-layer-en.md)**: A detailed analysis of SurrealDB's architecture philosophy as a unified data layer.
- **[MySQL Critique](mysql-critique-en.md)**: The detailed argument for MySQL's SQL anti-patterns and sharding illusion.
- **[KV Storage Engine](kv-storage-engine-en.md)**: Keyspace design, channel trade-offs, the okm implementation.
- **[Stateless Agent Architecture](stateless-agent-architecture-en.md)**: The transport ruling—WS at the entry, no connections inside.
- **[Language Selection](language-selection-en.md)**: Four quadrants, territories, eliminated languages.
- **[Embedded Script Language Selection](embedded-script-languages-en.md)**: A technical comparison of Rune/Steel/Koto.
- **[Editor Selection Analysis](editor-selection-2026-en.md)**: A deep analysis of Helix vs Neovim.

**Unified first principles**: No technology worship, no swallowing the pie that open source promises; only real physical hardware limits and team productivity matter.