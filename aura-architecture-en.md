# Aura: A Modern Distributed Booth Engine with Storage-Compute Integration

> **Languages:** [English](aura-architecture-en.md) (primary) · [中文](aura-architecture.md)

**Status**: architecture design complete
**Date**: 2026-12-26 (synced with the current implementation)
**Core philosophy**: framework fusion, compute sinking, event-first, deterministic boundaries

> Aura is a storage-compute-unified distributed booth engine. In Aura there is no SQL, no external cache lock, no multi-database sync. Booth state lives in the collections each type declares, inside one okm engine instance; the runtime owns residency, eviction and local persistence. Nodes form a federation (well-known authentication) and do not replicate user data.

## 0. Architectural Doctrine: Foundation Framework Fusion

A clear line in current engineering practice: **gateways, service orchestration, Web frameworks, storage and message queues are converging**. Rivet co-locates the booth runtime with storage, Windmill fuses task orchestration with the FaaS execution layer, Dapr tries to unify inter-service communication and state management through a Sidecar—fragmented as it is, the intent is the same. Aura is an engineering instance of that trend: one Rust engine process carries the realm, type registry, event plane and okm storage, while cross-language execution extends through embedded carriers, induction native subprocesses and remote effector nodes.

### The Motivation for Moving Away from Microservices

Microservices solved scalability and team collaboration for the monolith, but introduced a new set of systemic costs:

| Problem | Root cause |
|------|------|
| **Accumulated network RTT** | Every inter-service call adds 1–3ms; complex chains (user → order → product → inventory) turn N+1 cross-service lookups into linear latency growth |
| **Distributed transactions** | Cross-service consistency needs Saga / TCC and other compensations—complex to implement and hard to debug |
| **Operational bloat** | Service discovery, load balancing, circuit breakers, tracing—each needs its own infrastructure (K8s + Istio + Jaeger + ...) |
| **Data movement** | Services ship serialized data over RPC (JSON/Protobuf); applications deserialize and reassemble it, paying CPU and memory far beyond the business logic |
| **Sidecar overhead** | Service meshes (Dapr, Istio) attach a proxy layer to every service; the goal is reasonable but the fragmentation does not pay for itself in ops cost and latency |

These are not implementation defects of microservices but structural costs of distributed architecture—as long as inter-service communication crosses the network, they are unavoidable. The essence of moving away from microservices is **putting orchestration, state and events back into one process on the same node while keeping contract-level decoupling**; across nodes there is only deployment-level federation, never full data replication.

### Scaling Unit: Address vs Program (A Methodological Framework)

Raised to the abstraction of "how an extensible application organizes its extension points", the question reduces to one axis: **is the extension unit an "address" or a "program"?**

- **Address (RPC / out-of-process addressing)**: what is configured is an **endpoint** (URL / socket / protocol) called at a distance. A webhook is only its remote body; a local socket or stdio is its near body. Naturally decoupled across processes and languages, but every call pays a network or process round trip. For asynchronous, non-correlated traffic (pub/sub), it lacks a **deterministic contract**—it is only the async organizational shape of RPC, not an independent paradigm.
- **Program (logic executed in place)**: what is configured is **logic**. Its spectrum by expressiveness and loading: in-process embedded general-purpose scripts (Steel / Python), restricted DSLs / configuration-as-program, and native programs carried by an out-of-process frame protocol (nushell and compiled languages via induction native subprocesses, or execution on remote effector nodes).
- **Isolation has one home**: Aura no longer pretends an in-process sandbox is a security boundary (the wasm channel is retired, ADR-0044); execution that needs isolation goes to the deployment layer—a separate subprocess or a remote container node—and only controlled Python/Steel carriers stay in-process.

**Aura's choice is exactly this verdict**: reject gluing remote services together by endpoint (the microservice motivation above); adopt the "program" form—hot business logic runs as in-process embedded scripts with zero IPC, Rust/C/C++/Zig/Go code enters through the induction frame protocol as native subprocesses, cross-machine or heavily isolated execution runs on remote effector nodes; all forms share the same realm, event plane, ctx contract and okm storage. For language-level depth in the embedded spectrum, see [Embedded Script Language Selection](embedded-script-languages-en.md).

### Contemporary Solutions to the Monolith's Original Problems

The monolith was not rejected because "monolith" is wrong; it was rejected because the engineering tools of the time could not solve three problems inside it. All three have mature solutions today:

| Monolith problem | Contemporary solution | In Aura |
|-------------|---------|--------------|
| **Language lock-in**: the whole system is forced into one language and cannot pick the best tool per scenario | Multi-carrier runtime | Python / Steel embedded in-process (PyO3 / Steel VM); nushell and Rust etc. via induction native subprocesses; remote booths on effector nodes |
| **Team coupling**: a change in one place cascades; parallel teams conflict frequently | Event-contract decoupling (declarative interfaces, load-time introspection) | `interface_schema()` declares receives / wildcard_receives / emits / dispatches / hooks / lifecycle / storage; an undeclared emit is refused and recorded in the dead ring (ADR-0065); an emit with no subscriber lands in the dead ring for observability |
| **No independent scaling**: one deployment, hot modules cannot scale alone | Instances serialized by instance key and evicted when idle | instance key routing + type-ns collections in okm/Fjall + an evictor reclaiming residency by `idle_ttl` (Scale-to-Zero) |

These map one-to-one onto the three problems microservices were meant to solve. The difference: microservices split processes; Aura uses **in-engine leases plus out-of-process carriers**—the hot business path pays no network cost, while heavy isolation and cross-machine execution are not forced into the host process.

### Aura: A Standardized Fusion Scheme

Moving away from microservices is not a return to the traditional monolith; it heads toward a new standard shape: **a complete distributed-capability set inside one engine**. Most current practice is ad hoc—each team picks its own embedded KV, builds its own event bus, writes its own state manager—with no consistent architectural pattern.

Aura standardizes the fusion into a reusable engine:

| Capability | Traditional ad-hoc stack | Aura's standard scheme |
|------|------------|----------------|
| Service orchestration | Self-built booth system + hand-written state machines | Realm model (emit / on + durable event queues + direct call / streams) + automatic routing from `interface_schema()` |
| State management | Redis / Memcached / self-built HashMap | One okm engine (memory / Fjall, WAL crash protection + Scale-to-Zero), collections organized by type ns |
| Cross-node coordination | Each service invents its own or skips it | Metadata, events and state in one data-plane okm instance (per-node, control-plane single-writer, no consensus—ADR-0025); storage is local Fjall today (SlateDB is a config shape only, adapter not landed); federated nodes authenticate via the well-known protocol, data stays on its home node |
| Multilingual support | Each service runs its own runtime (microservice mode) | Python / Steel embedded in-process; nushell and compiled languages via induction subprocesses; remote effector nodes for isolation / cross-machine execution |
| Deployment | Docker + K8s + Helm + service mesh | Single binary, deploy by `scp`; multi-machine goes through federation (well-known protocol authentication), no shared metadata infrastructure |

The point of standardization: developers stop redesigning "how to glue frameworks together" per project and spend their effort on business logic.

### The Boundary of Fusion: Not a Distributed Monolith

Fusion is not multiple services sharing one database (the distributed monolith). A distributed monolith pays both microservice deployment complexity and monolithic coupling: changing one service's schema ripples everywhere while none of the monolith's simplicity remains. Aura is **a physical monolith, logically distributed**:

- **Physical layer**: a single engine binary, in-process event plane and storage, zero network RTT on the hot business path—the performance and simplicity of a monolith.
- **Logical layer**: each booth type owns a type ns (an okm keyspace segment with declared collections, ADR-0026) and an instance is a document inside it; collaboration goes through realm events (emit / on), instances activate and evict by instance key—the decoupling and elasticity of microservices. Carriers that need isolation or cross-machine execution are explicitly placed outside the process instead of pretending an in-process sandbox equals isolation.

| Dimension | Microservices | Distributed monolith | **Aura** | Monolith |
|------|--------|-----------|---------|------|
| Communication | Network RPC | Shared-DB JOIN | **In-engine emit / on** | In-process function call |
| Coupling | Loose | Tight (shared schema) | **Loose (event contracts)** | Tight |
| Deployment | Multiple binaries | Multiple binaries | **Single binary** | Single binary |
| Language | Per service | Per service | **Per booth** | Global |
| State isolation | Natural | **None (shared DB)** | **Type-ns collections (okm)** | Shared memory |

Aura fuses the decoupling of microservices with the performance of the monolith while avoiding both sets of inherent defects—and the entire price of the distributed-monolith anti-pattern.


## 1. Compute Sinking and Core Architecture Topology

In modern general-purpose environments, blindly adding an external volatile cache has proven to create heavy engineering debt and cognitive load. This architecture starts from first principles: "compute sits next to storage" and "single-engine atomicity", eliminating Application-Side Joins.

### 1.1 Failure Analysis of Traditional "Multiple Network Round Trips (N+1 Queries)"

When handling complex domain models, an external cache forces the application to play a slow "pseudo query engine" in application code.

- **Wasted data movement**: assembling a nested business object (user → order → product → inventory) requires repeated network round trips (RTT) from the application server.
- **Wasted compute**: the application burns CPU cycles deserializing and re-serializing streams of RESP, JSON or Protobuf data and reassembling fragments in memory.

### 1.2 Design Mechanism of This Architecture

- **Core formula**: real total latency = network RTT + in-database processing time

With LAN/VPC physical RTT at 1.0–3.0ms, the sub-millisecond advantage of an external cache evaporates in the face of network latency.

- **Compute near data**: booth instances activate on demand and read/write collections in the same process's okm/Fjall instance; event persistence and state reads use the same LSM engine, one request in, one answer out.

→ See [Redis Critique](redis-critique-en.md), [MySQL Critique](mysql-critique-en.md), [SurrealDB Analysis](unified-data-layer-en.md)

The current implementation is not one Steel VM kernel inside a Rust shell; it is an engine centered on the **realm / event plane**: a gateway (prism etc.) turns external requests into emit or call; the engine routes events by type and instance key, manages booth residency and calls inside the realm; the carrier is declared by the booth (Python / Steel embedded, nushell / induction native subprocesses, `Body::Remote` on effector nodes); booth state lands in collections under a type ns in the same okm engine.

```
[External protocol access (HTTP/WS, via gateways such as prism)]
            │
            ▼
[realm: event plane (MqData / MqCursor) + calls / streams + type registry + routes]
            │  emit / on / dispatch / iterate / submit
            ▼
[booth instances (serialized by instance key, evicted when idle, Scale-to-Zero)]
  ├─ in-process: Python / Steel
  ├─ subprocess: nushell / induction native guest (Rust / C / …)
  └─ remote: effector nodes
            │ ctx.store(op)
            ▼
[one okm engine: memory | fjall (single local directory), type-ns collections]
```

For the current mechanisms of scheduling, events and storage, see the aura repository's [`docs/design/realm.md`](https://github.com/orbsh/aura/blob/main/docs/design/realm.md), [`docs/design/event-flow.md`](https://github.com/orbsh/aura/blob/main/docs/design/event-flow.md) and [`docs/design/storage.md`](https://github.com/orbsh/aura/blob/main/docs/design/storage.md).


## 2. Architecture Upgrade: Multilingual Hybrid Runtime (Polyglot Embedded Harness)

The current implementation is a multi-carrier hybrid: Python / Steel embed in-process, nushell and compiled languages enter through the induction frame protocol, and remote booths execute on effector nodes joined to the venue. Every form shares one ctx contract, one `interface_schema` introspection pass, one event plane and one set of type collections.

### 2.1 Multilingual Hybrid: A User Selection Guide

Each booth picks one body (one script carrier or a remote carrier), but **there is no hard restriction on what a language is used for**—the "suggested scenarios" column is advice only; developers allocate freely. The framework does no intelligent dispatch.

| Choice | Type | Mechanism | Core value | Suggested scenarios |
|---------|------|---------|---------|---------|
| **Steel (Lisp/Scheme)** | In-process script | Steel bytecode VM | Zero-ambiguity S-expressions for deterministic policy and metaprogramming DSLs | High-risk policy guards, permission routing, complex logic |
| **Python (embedded via PyO3)** | In-process script | Embedded CPython interpreter (GIL-level capture) | Reuses the world's largest AI / Data ecosystem | Data computation, tokenizers, Numpy / HuggingFace, script business logic |
| **Nushell** | induction subprocess | Dual-fifo frame protocol (`nu <author.nu>`) | Pipeline / CLI form, no Python environment needed | Ops scripts, data pipelines, external command orchestration |
| **induction native guest** | Compiled-language subprocess | Frame protocol + induction-guest crate (Rust/C/C++/Zig/Go…) | Compiled performance without wasm conversion, never compiled into the host | Heavy computation, systems programming, process-isolated logic |
| **Remote effector booth** | Remote node | `Body::Remote` + node pool (effector execution) | Cross-machine or container-isolated execution | Untrusted code, tools with external dependencies, cross-node tasks |
| **Rust host (engine)** | Host | Tokio runtime + realm / event plane + okm | Scheduling, routing, storage and lifecycle | Gateway embedding, event dispatch, storage, eviction |
| **Persistence** | Storage layer | One okm engine: memory / Fjall (single directory, no consensus) | LSM-Tree, WAL crash protection, organized by type ns | Booth state, definitions, event plane; SlateDB is config shape only, not landed |

**Key clarifications**:

- **Script languages (Steel/Python) are the booth's business-logic carriers**, one per booth; in-process carriers share the host address space, out-of-process carriers exchange frames.
- **Wasm is retired (Phase 4.21, ADR-0044)**: the cross-language promise was not fulfilled, fine-grained import denial is not a security boundary, there was no real consumer, and wasmtime was heavy; the wasm channel is removed from the engine. Rust booths ride the **induction native subprocess** (`induction-guest`'s `Guest` builder + typed `Ctx`) or a **remote effector** (`Body::Remote`).
- **The engine ships no in-process Rust booth**: the framework's own mechanics (the evictor class) are plain realm logic, not booths; Rust code becomes a booth only through out-of-process channels—a native subprocess speaking the frame protocol, or a remote effector node—never compiled into the host binary (ADR-0044).
- **The carrier boundary is frames; storage does not enter the child**: induction / nushell exchange typed envelopes frame by frame with the host; the wire value format is declared by BoothDef's `encoding` as JSON or acc (`cbor` is the retired input alias, ADR-0064). Persistence only goes through `ctx.store(op)` back to the host's type-ns collections; carriers hold no storage handle.
- **No hard language restriction**: Steel can write business logic and Python can write policy if the developer prefers.

**Persistence note**: booth messages have strong **temporal locality**—hot spots concentrate on the most recent writes, which is why a future object-storage backend (SlateDB + S3) would be viable. **The current runtime is local Fjall** (single-node autonomy, no data replication); SlateDB exists only as a config shape and its adapter has not landed. If strongly consistent distributed replication is needed, do not build it—use an external system such as FoundationDB / TiKV. See [KV Storage Engine](kv-storage-engine-en.md) and [Unified Data Layer](unified-data-layer-en.md).

**The design rationale for carrier restriction**: the framework does not embed arbitrary language VMs; it narrows the extension surface to three carrier channels—in-process Python / Steel, induction protocol subprocesses (nushell and compiled languages), and remote effector nodes. A small, sharp carrier set limits the space of combinations: an AI needs a complete vocabulary to generate correctly; fewer channels mean a smaller contract surface and a smaller error space. A converged carrier surface = lower cognitive complexity = better generation quality.

**Engine vs application criterion**: Aura is an engine and a platform, not an application. Judge an application by "what problem did you solve" ("PostgreSQL is enough" is a reasonable application answer); judge an engine by "what can you let people solve" (its value is the number and complexity of applications built on it). Judging an engine by application standards—"you don't need to build an engine, a horse cart will do"—confuses levels. An engine's rivals are not PostgreSQL but other engines (Akka, Orleans, Tempo); an engine's customers are not end users but developers building applications with it.

**Why Steel**: Steel is not privileged; it is one of the carriers. But S-expressions carry unique engineering value: parentheses `()` physically lock every scope and operation boundary, while whitespace-sensitive languages (Koto, Python) turn "space = semantics" into unpredictability under team collaboration and Git merges. Steel's zero ambiguity makes AI-generated code more reliable—Lisp's homoiconicity suits transformers, and S-expressions are the syntax AI generates most reliably. Steel's data density is low (little code on GitHub), so an LLM writing it raw may hallucinate standard R7RS Scheme intuitions—constrain it with few-shot examples in `CLAUDE.md`.

→ See [Embedded Script Language Selection](embedded-script-languages-en.md)

**Language extension path**: adding a language does not touch the engine—implement the induction frame protocol and it becomes a native subprocess booth (`induction-guest` provides the Rust `Guest` builder and typed `Ctx`); languages/services that need out-of-process isolation or cross-machine execution run on remote effector nodes. The in-process wasm sandbox VM route is not kept.

**One carrier contract**: in-process carriers (Python/Steel) inject the ctx host bridge and collect an implicit schema from `@on` / `on`; out-of-process carriers (nushell / induction native) write `interface_schema` by hand or assemble it with the guest builder. Both paths converge in `carrier::introspect` into `{receives, wildcard_receives, emits, dispatches, hooks, lifecycle, storage}`, and the same ctx names (`ctx.emit`, `ctx.store`, `ctx.dispatch`, `ctx.dispatch_async`, `ctx.submit`, …) use the same wire shape in every language; only the call form differs (a Python ctx object, Steel dotted symbols, or frames from a subprocess).

**External calls**: the framework provides controlled calls through event-addressed `ctx.dispatch` / `ctx.dispatch_async` (ADR-0065 §4) and the venue surface `engine.call` (see [`docs/design/realm.md`](https://github.com/orbsh/aura/blob/main/docs/design/realm.md) §7); `ctx.invoke` is retired. The host governs call lifecycle (deadlines, failure values, stop bits, interrupts); external durable data is reached through the `ctx.resource` grant surface (git / object / archive / sql), where SQL is a query against remote PostgreSQL and bytes never pass through the aura engine; HTTP/WS access and push belong to the gateway (prism etc.)—the engine embeds no HTTP server.

**Streaming calls (iterate)**: the fourth primitive beside emit / on / call (ADR-0034): `ctx.iterate.start / next / dispose` returns a cursor and pulls typed envelopes one by one (ADR-0036 unified: `done` is always boolean, non-terminal carries `item`, terminal may carry `value`; a call is a 1-stream terminating on its first round). Termination, backpressure and consumer liveness are built into the pull structure, not conventions. Producer form branches by carrier: Python writes a `yield` generator (the host parks and drives it; exhaustion is done); Steel / nushell / induction native handlers write envelopes explicitly. `stream_id` belongs to the initiating instance; streams do not cross instances and are not persistent—eviction or realm destruction drops them (use durable events for at-least-once). Motivating scenario: a provider booth (Python `httpx.stream` consuming SSE → yielding per token) consumed by a sibling booth, implementing ADR-0031 "external access belongs to booth code".

**AI Agent/Harness tiers**:

Agent logic splits into two layers—orchestration and tooling—implemented in different languages or carriers:

- **Agent main loop**: receive → LLM call → tool call → return. Stable, performance-first. The in-tree agent components are gravity (turn executor) driving tools through remote effectors; tool calls land on host-provided controlled surfaces.
- **Tool access** has two modes:
  - **Skill-based**: all tools expose `perform()`—structured, composable, discoverable. Built-in operations (file I/O, networking, HTTP clients) and business logic are wrapped as Skills; an agent calls them through one interface. Emergent Skills cluster from high-weight subgraphs in graph-memory and are discovered and called at runtime.
  - **Non-Skill-based**: direct host functions + scripts (Python / Steel / native guest). Lightweight scenarios without Skill framework overhead. General stable operations go through host functions; business-specific logic goes through registered tools/booths.

An agent's booth instance serializes by session_id (tool calls serial within a session, sessions parallel). State lands in the collections the type declares, in okm/Fjall; idle time reclaims residency through `__sleep` (Scale-to-Zero), and the next message rebuilds via `__wake`. Streaming output emits events frequently; the gateway (prism) turns them into SSE/WebSocket pushes.

The main loop can shrink further into a pure function—session as data: the booth fetches the full session from the memory system by `session_id` → runs a turn → stores it back; persistence and recovery sink into the memory system, and the booth is stateless between calls, so `__sleep`/`__wake` reduce to load/store. The loop no longer holds session state or rewrites history; every function call is just a record to it, and tool-call formatting is trimmed in the memory system's serialization view while storage stays complete.

The full stateless-agent component architecture lives separately: loop (Gravity), entry (Prism), executor (Effector—embedded and remote forms), skill emergence loop and transport rulings; see [Stateless Agent Architecture](stateless-agent-architecture-en.md). Memory-side design: Krystallizer ADR-0006.

Tools and Skills are not static files but subgraphs with high tool indices in graph-memory—usage data clusters emergent Skill boundaries, and the agent runtime discovers relevant Skill edges via vector search and injects them by weight.

#### 2.1.1 Multi-Skill Orchestration: Pipeline as Code

**Problem**: the standard pattern of current Agent frameworks (Hermes, Agno, etc.) is LLM real-time orchestration—every Skill call is an independent inference, and context is passed along in the conversation. By the 3rd or 4th Skill call, the LLM may have already "forgotten" the key fields returned by the 1st Skill. With the same input, different runs may take different paths. The orchestration process is a black box, and errors are invisible.

**Constraint**: Aura forbids the LLM from generating code by string concatenation (§2.1 the design rationale for language restriction: restrict the AI's generation space, improve generation quality). But multi-Skill orchestration requires deterministic execution.

**Solution**: a three-layer separation—the LLM outputs structured intent, and a Rust Pipeline Runner executes deterministically.

```
User request → LLM (planning, outputs a YAML pipeline definition)
              → Pipeline Runner (Rust, deterministic execution: read YAML → call Skill → pass data)
```

What the LLM generates is YAML, not code:

```yaml
# The pipeline definition output by the LLM (structured intent)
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

The Pipeline Runner (Rust) executes directly, without going through bash:

```rust
// pipeline_runner.rs — deterministic executor
async fn run_pipeline(yaml: &str) -> Result<Value> {
    let pipeline: Pipeline = serde_yaml::from_str(yaml)?;
    let mut ctx: HashMap<String, Value> = HashMap::new();

    for step in &pipeline.steps {
        match step {
            Step::Skill { name, params, output } => {
                // A Skill receives JSON on stdin and outputs JSON on stdout
                // The Runner only does plumbing: stdout(A) → stdin(B), no deserialization
                let input = resolve_refs(params, &ctx);  // replace $ref references
                let result = execute_skill(name, &input).await?;
                ctx.insert(output.clone(), result);
            }
            Step::Transform { source, expr, output } => {
                // Only transform steps require the Runner to parse JSON
                let data = ctx.get(source).unwrap();
                let transformed = apply_transform(data, expr)?;
                ctx.insert(output.clone(), transformed);
            }
        }
    }
    Ok(ctx)
}
```

**Key design**: for Skill-to-Skill the Runner only does plumbing (stdout → stdin), no deserialization. The Skill script already handles JSON parsing internally. Only Transform steps require the Runner to read and write JSON.

**How the three-layer separation satisfies the constraints**:

| Constraint | How it is satisfied |
|:---|:---|
| Aura forbids the LLM from generating code | The LLM outputs YAML, not Rust/bash |
| Orchestration needs deterministic execution | The Runner is deterministic: input YAML, fixed execution path out |
| Observability is needed | YAML is auditable; the Runner log records each step's input/output/Exit Code |
| Intervention is needed | Change the YAML or change the Runner, not the LLM |
| Existing Skills must be reused | The Runner calls the Skill CLI through stdin/stdout JSON, compatible with existing Typer interfaces |

**Comparison with real-time orchestration**:

| Dimension | Real-time orchestration (status quo) | Pipeline Runner |
|:---|:---|:---|
| Number of LLM invocations | One inference per step | One at planning time |
| Context | Continuously growing, may drift | Complete at planning time, no LLM during execution |
| Determinism | Probabilistic; the same input may take different paths | Deterministic; the same YAML gives the same execution |
| Cost of errors | Every execution may err | Paid once at generation, correct forever after a fix |
| Observability | Black box | YAML + Runner logs all visible |

**Prerequisite**: each Skill's interface declaration needs explicit input/output schemas (structured parameter definitions) so that the Runner can validate the data flow in the pipeline. The current Skill's perform() interface already has parameter type declarations; the output schema needs to be added.

### 2.2 Carrier Model: In-Process Embedding and Out-of-Process Frame Protocol

A booth's body is executed by a carrier. There are three channels, all sharing the same ctx surface and `interface_schema` introspection: in-process embedding (Python / Steel), induction frame-protocol subprocesses (nushell `def main [req rep]` over dual fifos, and native guests), and remote effector nodes (`Body::Remote`). The carriers come from the effector runtime—one carrier set serves embedded aura booths and standalone effector nodes alike.

- **In-process**: Python (PyO3) and Steel share the host process address space. The carrier injects the ctx host bridge and automatically collects the implicit `interface_schema` from `@on` / `on`, then merges it field-wise with any explicit declaration. A call is an in-memory function call with no IPC; a script exception becomes an error value, never a host panic.
- **Out-of-process frame protocol**: induction subprocesses exchange typed envelopes frame by frame with the host (ADR-0035 / 0036). Nushell takes the `def main [req rep]` dual-fifo form; compiled languages such as Rust / C / C++ / Zig / Go enter through `induction-guest`'s `Guest` builder and typed `Ctx` (the handler registry doubles as the schema; zero aura dependency), or write the schema by hand. Each process carrier's BoothDef declares `encoding` (0 = json, 1 = acc; `cbor` is only the retired input alias, ADR-0064). Values cross as frames; storage never enters the child.
- **Remote effector**: `Body::Remote { node_alias, language, source, encoding, requires }` runs the booth on a node-pool member joined to the venue (ADR-0031 / 0053). Code is referenced by `code_base_url + sha256` (ADR-0027); only a realm configured with `code_base_url` can deliver remote types. Node connections correlate calls by request id, so a node pool shared across realms never loses replies; a job's temporary realm sees only the nodes its placement allows (ADR-0051).

Current language shapes are documented in [`docs/design/booth-api.md`](https://github.com/orbsh/aura/blob/main/docs/design/booth-api.md) (signatures and host functions). A Python booth looks like:

```python
@on("add_to_cart", key="user_id")   # instance key declared on the decorator
def add(args):
    ctx.store(json.dumps({"collection": "counters", "op": "put_document",
                          "key": {"id": 1}, "doc": {"visits": 1}}))
    return {"added": True}

@on("order:*")                      # whole-segment wildcard, singleton instance
def audit(args):
    return None

def interface_schema(args=None):    # optional; merged field-wise with the derived schema
    return {"lifecycle": {"idle_ttl": "5m"}}
```

At **registration** the host calls `carrier::introspect` once: in-process carriers assemble the implicit schema from decorators / `on` builtins; out-of-process carriers read the script's `interface_schema` or assemble it from the guest builder; the result merges into one `{receives, wildcard_receives, hooks, lifecycle, storage}` value persisted in BoothDef. The execution path never introspects again.

### 2.3 Completely Breaking the NoSQL Hangover: The "Monolithic Relational Last Stand" Under Multilingual Hybrid

Architects seeing multiple embedded languages and out-of-process carriers often ask: "do I need a complex state synchronization layer, or an external in-memory database so these languages can share data?"

**No. This is precisely the clearest, leanest part of the architecture:**

- **State has one source of truth**: whether it is Python / Steel embedded in-process or nushell / a native guest in a subprocess, booth state lives in the **collections the type declares** (ADR-0026 §3). The type ns is a real okm namespace (`100 + booth_id`); an instance is a document inside it, and the document's dynamic segment is read and written field by field. Languages bridge through `ctx.store(op)` instructions; the host parses them, executes against the type ns, and converts results into the language's native types. Cross-type access is structurally unexpressible. There is no second per-language in-memory database and no replica to synchronize.
- **In-process carriers share host memory; out-of-process carriers use frames**: Python / Steel run in the host process with no IPC; induction / nushell subprocesses exchange frames with values encoded at the boundary (JSON or acc). Neither form changes state ownership: state lives in the type ns in okm, not inside the carrier.

**State is stored by collection/document**: booth state is not one blob; it is organized by the collections the type declares:

```
type ns (allocated at registration) /
  history/{instance_key}   = [10000 records]
  profile/{instance_key}   = {...}
  settings/{instance_key}  = {...}
```

A handler reads and writes on demand through `ctx.store(op)` without loading collections it does not need:

```python
def handle(args):
    # read only counters in this type's collections, touching nothing else
    got = ctx.store(json.dumps({"collection": "counters", "op": "get_document",
                                "key": {"id": 1}}))
    ctx.store(json.dumps({"collection": "counters", "op": "put_document",
                          "key": {"id": 1}, "doc": {"visits": got["visits"] + 1}}))
```

The op set is `put_document`, `get_document`, `delete_document`, `put_fields`, `get_fields`, `delete_fields`, `scan` (by a declared index) and `reduce_get` (by a declared reduce group); a collection name must be declared in the type's `interface_schema.storage.collections`, otherwise execution returns an error.

- **A dynamic value model**: storage holds okm native values (`okm_value::Variant`, not serialized text, ADR-0018); the in-process payload is a decoded dynamic value tree, and across a process-carrier boundary it travels as JSON or acc according to the declared encoding. JSON appears only on the readable path; storage and the acc link carry zero JSON text. Unlike formats that need compile-time Rust types (Postcard), the value model is self-describing and suits cross-language dynamic data.
- **Atomic persistence**: `ctx.store` instructions land in the type's okm collection through the host; Fjall's WAL + memtable handle high-frequency small writes. Definitions, code blobs, event queues, cursors and metadata share the same okm instance (ADR-0025 Plan A). **User data (including login state) stays on its home node and is not globally synchronized**: a user logging into another node does not see its history there; nodes authenticate via the well-known protocol, and the engine does not replicate or run consensus.

**No multi-round RTT over the wire, no volatility risk of an external cache, no multi-database synchronization bug.**

Rust builds the exoskeleton, Python / Steel embed the business logic, induction subprocesses carry pipelines and compiled languages, remote effectors carry isolation and cross-machine execution, and persistence uses one okm instance (local Fjall / memory for tests).


## 3. Storage Architecture

There is one storage surface: one okm engine instance. The event plane, booth definitions and code blobs, booth state, the realm table, durable timers and resource grants all live there. Storage is no longer a set of pluggable trait tracks—`aura-realm` binds okm's `VirtualStorage` / `Collection` directly. The engines that exist are `memory` and `fjall`; `slate` has only a config shape (`EngineConfig::try_from` rejects it by name, adapter not landed).

- **One engine, one directory, one keyspace**: a fjall database opens one `aura_mq` keyspace shared by all persisted realms, isolated by realm id's `[u32 BE]` prefix (ADR-0050). The root `realms` table (ns 256) stores realm rows, a by-name index and the id watermark; `open` creates on miss, destroy deletes the row and the prefix range, and ids never rewind or reuse. Temporary realms (dispatch job scope) get a separate in-memory engine, no row, no prefix (ADR-0051).
- **Type ns and collections**: each booth type gets an id from `BoothName` (ns 30) and a real data ns `100 + id`; definitions live in `BoothDef` (ns 31, with the schema in a dynamic segment), code in content-addressed `CodeBlob` (ns 32, sha256 deduped). The only state API is `ctx.store` over the type's declared collections (ADR-0026 §3); there is no second per-instance state interface.
- **Native values and two layouts**: storage values are okm native values (nTLV / `okm_value::Variant`), not text; framework tables are compile-time derive static collections, booth collections are runtime `okm-dynamic` `DynamicCollection`s, and both write the same bytes (okm byte-equality). Low keyspace bands are fixed: event plane 20–29, meta plane 30–39, booth types from 100, root table 256; the full layout is in [`docs/design/event-flow.md §7`](https://github.com/orbsh/aura/blob/main/docs/design/event-flow.md).
- **No consensus, no replication**: the engine is single-node autonomous (federation ruling ADR-0013); metadata, events and state live in one data-plane okm instance (ADR-0025 Plan A) with a single-writer control plane; nodes federate through well-known authentication. External durable data goes through the resource grant surface (`Grant` ns 36 / `ResourceSecret` ns 38: git / object / archive / sql), not the engine store.
- **Why an embedded KV**: booth state is point lookups + indexed prefix scans + reduces; embedded Fjall removes the external SQL/Redis process boundary, double cache, connection pool and ops surface, and keeps state on disk after eviction (so Scale-to-Zero holds). SlateDB + S3 remains an unlanded direction in the config shape (temporal locality makes it viable), not the current runtime.

For complete mechanisms see **the aura repository [`docs/design/storage.md`](https://github.com/orbsh/aura/blob/main/docs/design/storage.md)**.


## 4. Serialization Protocol Analysis and Comparison

→ See [Serialization Protocol Analysis: IDL vs Code-First](serialization-protocol-comparison-en.md)

### Aura's Layered Value Strategy (updated 2026-12-26)

| Layer | Representation | Reason |
|------|------|------|
| **Booth state and indexes (okm / Fjall)** | okm native values (nTLV / `okm_value::Variant`) | Values are not serialized text; schema is fixed at compile or registration time; field-level access and indexes share one encoding |
| **Engine metadata (BoothDef / EventRoute / queue rows, etc.)** | okm table rows (fixed-width key segments + native values) | Same okm instance as booth state, no second storage surface; layout in event-flow §7 |
| **Process-carrier boundary (induction / nushell subprocess)** | One value per frame: JSON text or acc binary (BoothDef.encoding 0 / 1; `cbor` is the retired input alias) | acc is compact and carries byte cells, JSON is readable and debuggable; both ends share the frame protocol and decode self-described values |
| **Gateway ↔ client (prism etc.)** | The connection negotiates JSON or acc (WS subprotocol `accrete-json` / `accrete-acc`, default json); content envelope `$acc` carries base64 bytes | Browsers and debug clients use JSON, internal/high-rate links use acc; transcoding happens only at the gateway's content funnel (`ui::decode_content`) |
| **External resources (git / object / archive / sql)** | Whatever format the external store uses | Bytes never traverse the aura engine; `sql` supports remote PostgreSQL only and returns `{columns, rows, rows_affected}` |

**Core principle**: the value is a self-describing dynamic model with no external IDL. Storage uses okm native encoding; process boundaries use acc (compact binary) and JSON (readable, easy in any language). There is no CBOR dependency and no per-message serde struct burden. Analytical columnar paths are not built into the engine—columnar analysis belongs to an external store or a dedicated booth (see [Arrow Unified HTAP Engine](arrow-unified-htap-engine-en.md) for the design discussion).

---


## 5. Realm Model: Inter-Booth Interaction and the External World

The event realm is the communication space inside the engine: booths do not hold each other's addresses; they publish with `ctx.emit` and subscribe with `@on` / `ctx.on`; event-addressed calls (`ctx.dispatch` / `ctx.dispatch_async`, ADR-0065 §4) and streams (`ctx.iterate`) are explicit point-to-point paths outside the event queue. External HTTP/WS enters through a gateway (prism etc.), which turns requests into emit / call; the engine embeds no HTTP server.

- **A realm is an isolation boundary**: a realm owns its type registry, routes, queues and cursors, booth state, timers and resource grants. Its identity is a `RealmRow` (root ns 256) and its key prefix is `[u32 BE id]`; a `NamedRealm` handle is prefix-bound at construction, so cross-realm access is unexpressible (ADR-0050). `main` is an ordinary persisted realm (created with id 1 on an empty store); other realms open by name (open creates; destroy deletes the row and prefix range; ids are never reused) and realms never nest. Temporary realms are minted by `RealmSet::create_ephemeral` (uuidv7, in-memory store, no row, no prefix) so a dispatch job can carry declarations with it (ADR-0051).
- **Types and instances**: `BoothType` is the blueprint (name, body, receives, lifecycle, hooks); an instance is located by `InstanceId { booth_type, key }` where `key: InstanceKey` is `Singleton` or `Named(String)` (ADR-0042). One instance key serializes, different keys run in parallel; **the instance key answers "who serializes this message"; storage isolation is by type ns** (one type per ns, instances are documents, ADR-0026). Key-choice principles are in [partitioning](partitioning-en.md); **data follows its home node (federation ruling)**—instance keys are node-local, with no global placement or cross-node resharding.
- **The ctx boundary** (ADR-0043): ctx is an ambient namespace bound once at load—`ctx.self`, `ctx.origin`, `ctx.receives`, `ctx.emit`, `ctx.on` (activation phase only; `@on` / `on` are its sugar; `__` prefixes are the reserved `__sleep` / `__wake` / `__on_timer` hooks), `ctx.store`, `ctx.schema`, `ctx.resource`, `ctx.dispatch / ctx.dispatch_async`, `ctx.queue.depth / skip_to_head`, `ctx.timer.register / cancel`, `ctx.iterate.start / next / dispose`, `ctx.submit`, `ctx.stop.poll / clear`. Payloads ride the handler argument position; `ctx.return` does not exist (handlers return natively). Host → script names live under ctx; script → host is a handler / `interface_schema` plus the `@on` / `ctx.on` registration primitive.
- **interface_schema()**: optional; derived from `@on` / `on` builtins and merged field-wise with explicit declarations—`receives` (event → key / resolve scan / entry / auth / transient / priority), `wildcard_receives` (whole-segment `*` / `**`, ADR-0065 §3; singleton by default), `emits` (the names or patterns this type may publish; an undeclared emit is refused, ADR-0065 §1–§2), `dispatches` (the event points this type may call: mode all|first|read, required, reply), `hooks`, `lifecycle` (idle_ttl / max_exec / concurrency / cron), `storage` (collection schemas). An emit with no subscriber falls into the dead ring as an audit surface. The host introspects once at upload and persists the schema in BoothDef; boot reloads it from the row, and execution never introspects.
- **Durable event plane (ADR-0014 / 0038 / 0039)**: events are deduped by `(concrete event name, slice)` into `MqData` (ns 22). A slice is an `InstanceKey` resolved in three shapes: singleton, payload field (`key`), or access-method scan (`resolve` fanning out by an index). Multiple types subscribing to one event are multiple `EventRoute` rows with per-type cursors over one data row; `MqCursor` (ns 23) is owned by the **type** (not the instance), so one instance serializes and instances parallelize. The watermark is the minimum cursor among active subscribers (the denominator comes from the persisted route registry); writes compact rows below it. A cursor inactive beyond global `cursor_ttl` (default 30 days) leaves the denominator and its backlog is forfeited (the cursor row stays, avoiding replay). Delivery has two classes: durable (MQ row + cursor, replayable) and transient (no row, no watermark advance, handed straight to the target instance's queue, at-most-once). `ctx.queue.depth` reads the live `Count` reduce; `skip_to_head` is the relief valve. The dead ring is a bounded in-memory ring cleared on restart, recording `NoRoute` / `BrokenRoute` / `MissingKeyField` / `NoTarget` / `AppendFailed` / `DeliveryFailed`.
- **Unified call model**: `ctx.dispatch` / `ctx.dispatch_async` (event-addressed, ADR-0065 §4) / `engine.call` are the controlled call surfaces and do not use event queues. `CallSpec::Hot` (default) waits on a oneshot in the caller's task; a deadline returns a failure value. `CallSpec::Cold` registers a `Pending` call id and returns immediately; the result arrives later through `resolve_call`—the realm only correlates, storing no continuation snapshot. Deadlines and interrupts are failure values. `stop_set` / `ctx.stop.poll` / `ctx.stop.clear` is the cooperative stop bit (ADR-0047). `ctx.iterate.start / next / dispose` pulls typed streams (ADR-0034) under the same unified envelope (ADR-0036: `done` always boolean, non-terminal carries `item`, terminal may carry `value`).
- **Job dispatch**: `ctx.submit(job)` is a booth's only dispatch door (ADR-0056, renamed by ADR-0065 §5). After a preflight check the realm mints a temporary realm, registers the declarations travelling with the job (same-named types already registered in the caller's realm are seeded), runs the ops, destroys the temporary realm and returns `JobOutcome`. A job's temporary realm has no door and cannot submit again.
- **State and cross-partition queries**: all instances of one type share the type ns and can scan / reduce one another, so **same-type cross-instance aggregation is an ordinary query**; cross-type aggregation still uses a projection booth (subscribing to the event stream to maintain a view). There is no general cross-partition JOIN; scatter-gather is discouraged; ad-hoc analytical scans are not a built-in engine path (one okm/fjall instance, no columnar export channel). Bulk import/export from external systems is an ordinary booth, isomorphic to a projection booth.
- **Delivery semantics and federation**: events within a node ride that realm's durable queue; there is no consensus layer—federated nodes do not replicate events or state, and cross-node collaboration goes through explicit remote booth calls or external resources. Within one realm, ordering is per slice (a seq counter), never a cross-partition global order. See [Distributed Collaboration Topology](distributed-collaboration-topology-en.md).

For design details (realm model, `ctx` contract, event flow, keyspace, partitioning, storage), see **the aura repository's [`docs/design/realm.md`](https://github.com/orbsh/aura/blob/main/docs/design/realm.md), [`event-flow.md`](https://github.com/orbsh/aura/blob/main/docs/design/event-flow.md) and [`storage.md`](https://github.com/orbsh/aura/blob/main/docs/design/storage.md)**.


## 6. Developer Experience (DX): From Inspiration by Rivet Actors to Aura's Improvements

> Inspired by the developer experience of Rivet Actors' actor model, but Aura improved fundamentally on carrier decoupling, contract introspection, state ownership and multilingual support.

### 6.1 Rivet Actors' DX Baseline and Aura's Improvements

Rivet Actors offers a strong booth developer experience: a TypeScript SDK, automatic HTTP endpoints, built-in state management, WebSocket connection handling and a local dev server. Its core limits are:

| Dimension | Rivet Actors | Aura's improvement |
|------|-------------|------------|
| **Language** | TypeScript/JavaScript (V8 isolation) | Rust core + Python / Steel embedded + nushell / induction native subprocesses + remote effector booths |
| **System startup** | Hundreds of ms (Node.js process + V8 init) | Milliseconds (Tokio runtime + okm/Fjall open) |
| **Booth wake** | A few ms (V8 isolate activation) | Embedded VM created in place or subprocess residency resumed; rebuilt on demand after eviction |
| **State storage** | SQLite (co-located, but single-node bottleneck) | One okm instance: type-ns collections in Fjall (local durable) or memory (tests/temporary) |
| **Type safety** | TypeScript (runtime types, weak at compile time) | Host Rust compile-time types + load-time `interface_schema` introspection + okm schema declarations |
| **Multilingual** | Only JS/TS | Python / Steel / nushell / induction native guest / remote effector |
| **State persistence** | SQLite file | okm native values (nTLV / `okm_value::Variant`), not CBOR / JSON blobs |

### 6.2 Booth Definition and Lifecycle

A booth submits its definition through `Engine::register` (script or Remote body; see the aura repository [`docs/design/realm.md`](https://github.com/orbsh/aura/blob/main/docs/design/realm.md) §3, §4). A booth is **multi-entry**: each handler declares the events it listens to with the `@on(event, key=...)` decorator (steel's `on` builtin, or a schema declaration for induction / nushell); the event name is the handler's addressing name. `interface_schema` is derived by the carrier and merged with explicit declarations (receives, wildcard_receives, emits, dispatches, hooks, lifecycle, storage); an undeclared emit is refused (ADR-0065 §1–§2). Events belong to no booth: one queue per event name can have multiple subscriber types (one-to-many is structural); events with `key` are sliced by `(event, instance key)`, those without go to the singleton instance.

Lifecycle:

1. **Upload / register**: an independent lifecycle that may never execute—the host introspects `interface_schema()` once (or derives it from `@on` / `on`), persists definition and schema into `BoothDef` (ns 31, schema in the dynamic segment) and script bytes into content-addressed `CodeBlob` (ns 32), and derives `EventRoute` (ns 25) plus the in-memory router from receives. Re-registering the same name hot-replaces: routes are replaced, old instances reclaimed.
2. **Wake (`__wake`)**: when an event or call arrives, the host activates the instance (the definition is persisted; state is read/written on demand from this type ns's collections through `ctx.store`); unconsumed backlog for the instance in the durable queue resumes by cursor. `__wake` / `__sleep` / `__on_timer` are reserved names of `ctx.on` (ADR-0043 §3): scripts write `ctx.on("__wake", h)`, Rust uses the builder `.hook("__wake", h)`, and `hooks` in the schema declares them.
3. **Process**: look up the handler by event name; handlers may `emit`; state is written immediately to the type collections through `ctx.store(op)`; `interface_schema` is never called.
4. **Sleep (`__sleep`)**: when `lifecycle.idle_ttl` expires (or a job exceeds its `max_exec` budget), residency is reclaimed: `__sleep` runs, the executor and instance memory drop, state stays in collections (Scale-to-Zero).
5. **Version change**: a new registration introspects once more, updates BoothDef and routes; old routes and resident instances exit, and the next message cold-starts on the new code.

Timers have two forms: `lifecycle.cron` is a declarative list armed at registration (each entry `{"tag", "every"}`, e.g. `"5m"`, delivering a `__on_timer` job) via the realm's wheel; ad-hoc timers use `ctx.timer.register({"at_ms", "tag", "durable"})` (with `durable: true` writing a `TimerEntry` ns 27 that the driver rebuilds after restart; default lives in the in-process wheel). Both converge on the `__on_timer` payload `{"tags": [...]}`; no external CronJob is needed (ADR-0016).

**Key differences from Rivet**:
- Rivet serializes JS objects into SQLite; Aura state is documents in type collections (okm native values) in Fjall or memory.
- Rivet timers are triggered by an external scheduler; Aura uses declarative `lifecycle.cron` and imperative `ctx.timer`, driven by the realm's wheel.
- Rivet needs an explicit `setState()` to persist; Aura's `ctx.store` instructions enter the WAL immediately when the host executes them (`put_document`, etc.)—no separate save call.
- Rivet booth logic is JS only; Aura bodies choose Python / Steel / nushell / induction native subprocesses / remote effector, with definitions and carriers replaced at runtime.

### 6.3 Event Discovery: The interface_schema() Convention

Scripts declare received events with `@on` decorators (or steel `on`, or the induction guest builder); the host introspects once at upload (or derives from decorators) to build the event routing table, and persists the schema in BoothDef. Execution never introspects. See the aura repository's [`docs/design/realm.md`](https://github.com/orbsh/aura/blob/main/docs/design/realm.md) §4 and [`docs/design/booth-api.md`](https://github.com/orbsh/aura/blob/main/docs/design/booth-api.md).

**Hot replacement**: submit a new definition for the same type name through `Engine::register` → introspect `interface_schema()` once more → update BoothDef and routes, reclaim old instances. No host rebuild; there is no file-watching "edit takes effect immediately" daemon either.

**Compiled booths**: Rust / C etc. enter through `induction-guest`; the schema is assembled from the `Guest` builder's `.on` / `.hook` declarations, or answered by a hand-written `interface_schema`. There is no in-process Rust macro or `#[aura::schema]` derive. A Python booth looks like:

```python
@on("add_to_cart", key="user_id")
def add(args):
    return {"added": True}

def interface_schema(args=None):
    return {"lifecycle": {"idle_ttl": "5m"}, "storage": {"collections": {}}}
```

**The only constraint**: declarations must match the schema shape—a malformed declaration is rejected at registration, never degraded silently. The script is the documentation: seeing `interface_schema()` (or the decorators) tells you what events the booth receives, how it is addressed, and which collections it declares. `interface_schema` is optional; carriers derive it from decorators / `on` builtins when omitted.

### 6.4 Local Development Experience

The Aura engine is an embeddable library plus a thin `aura` CLI; local development needs no Docker, etcd or external database:

```bash
# Start with a KDL config (optional --config; without it: memory engine, realm main)
$ cargo run -p aura-cli -- --config /path/aura.kdl

# The CLI is currently a Phase 0 boot smoke test: open the engine, register the
# echo / caller steel booths, exercise the define → ctx.dispatch → return chain
```

Local development runs engine tests (`cargo test -p aura-engine -p aura-realm --features steel,python,fjall`), or an embedder starts the engine and registers script definitions. `--config` reads `aura.kdl` (`node { id realm }`, `data { engine path }`, `mq { cursor_ttl }`); there is no `aura dev` watch server.

**Compared with Rivet**: Rivet local development needs a Node.js runtime + V8 isolation layer. Aura is a single binary with no runtime dependency (the embedder enables carrier features at build time).

### 6.5 Testing Experience

Engine tests are pure in-process and network-free: the harness starts a memory or temp-directory Fjall engine, registers script booths, and asserts results and persisted state with emit / invoke.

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

**Compared with Rivet**: Rivet tests need a local dev server or a mocked SQLite. Aura tests are pure in-process—booths run in the test process (or as test-spawned induction subprocesses), temp-dir Fjall, no network, no external dependency; `aura_engine::EngineConfig::default()` is the memory engine, good for fast tests.

### 6.6 Deployment Experience

```bash
# Build one binary (features select carriers and storage engines)
$ cargo build --release -p aura-cli
# artifact: target/release/aura

# Deploy to the target machine—no Docker, no K8S
$ scp target/release/aura user@server:/opt/aura/
$ ssh user@server "/opt/aura/aura --config /etc/aura/aura.kdl"

# KDL carries node / data / mq; venue facts are injected programmatically by the embedder (gateway)
```

**Compared with K8S deployment**:

| Step | K8S deployment | Aura deployment |
|------|---------|----------|
| Build | Dockerfile → docker build → push registry | `cargo build --release -p aura-cli` |
| Config | Deployment YAML + Service YAML + Ingress YAML | `aura.kdl` (`node` / `data` / `mq`) |
| State storage | PVC + StorageClass + PV | Fjall single directory (`data { engine "fjall"; path "..." }`) |
| Multi-node metadata sync | StatefulSet + etcd + headless Service | No sync—metadata, events and state live in each node's own data-plane okm instance (control-plane single-writer); federated nodes authenticate via well-known |
| Scaling | HPA + Metrics Server + CPU/memory thresholds | Booth instances evict by `idle_ttl` and activate on demand (Scale-to-Zero) |
| Transport / push | External Ingress / Gateway | A gateway (prism etc.) is a separate component; HTTP/WS is not built into the engine |

### 6.7 What Aura Has That Rivet Does Not

**1. Declarative types and storage contracts**
Rivet's `setState()` is a runtime API. Aura booth state is carried by type-declared collections and okm schema: collections, indexes and reduces compile into a `StorePlan` at registration; `ctx.store` addressing is bound to the type ns and cross-type access is unexpressible (ADR-0026 §3). The Rust host side gets compile-time types; scripts are constrained by `interface_schema` and schema validation.

**2. Multi-language carriers + out-of-process isolation**
Rivet booth logic is JS only. Each Aura booth chooses its carrier—Python (AI/data), Steel (metaprogramming), nushell (pipelines/CLI), induction native subprocesses (compiled languages), remote effector (isolation/cross-machine)—with one `interface_schema()` discovery surface. Isolation is not done in an in-process sandbox: booths that need heavy isolation or cross-machine execution go explicitly out-of-process (the wasm channel is retired, ADR-0044).

**3. Deterministic sleep / wake**
Rivet sleep relies on V8 heap snapshots and wake deserializes the whole heap. Aura sleep is residency eviction (`__sleep`); state always lives in type collections (okm native values), and wake rebuilds on demand without any VM heap format or GC pauses.

**4. Distributed boundary**
Rivet state is single-machine SQLite; replicas need external sync. Aura metadata and booth state live in each node's own okm instance (control-plane single-writer, no consensus); storage is local Fjall today (SlateDB is a config shape only, not landed); federated nodes authenticate via well-known and data follows its home node—no global replication.

### 6.8 Summary of DX Design Principles

1. **Single binary, zero external dependencies**: developers need no Docker/K8S/etcd/external database; download the Aura binary and develop, test and deploy. Carriers and storage engines are compile-time features.
2. **State as declaration**: booth state is documents in type collections (ADR-0026 §3), persisted immediately to WAL through `ctx.store(op)`; compute and storage share one engine, with no second cache or external state store.
3. **Declarative lifecycle**: `__wake` / `__sleep` / `__on_timer` hooks, `lifecycle.idle_ttl` / `max_exec` / `concurrency` / `cron` and `ctx.timer` declare booth behavior without an external scheduler.
4. **Local equals production**: local development uses memory or a temp-dir Fjall, production uses a durable Fjall directory, with the same behavior—no "works locally, breaks in prod".
5. **Progressive complexity**: single-node → multi-machine goes through federation (nodes independent + well-known authentication; data stays home), with no code rewrite or new component; SlateDB + S3 is a future optional engine backend (config shape defined, adapter not landed).

### 6.9 CLI and Embedding Forms

The `aura` binary is currently a single-entry engine launcher: `aura [--config <aura.kdl>]`. `--config` boots the engine from KDL (`node { id realm code_base_url? }`, `data { engine path }`, `mq { cursor_ttl }`); without arguments it uses the defaults (memory engine, realm `main`). Boot then runs the Phase 0 echo smoke test (register steel booths, define → `ctx.dispatch` → return) to prove the engine works. There is no separate `auractl` management artifact and no `aura build` / `aura serve` subcommands.

Runtime management belongs to embedders and gateways: the engine embeds as a library (`Engine::start` + `register` / `call` / `emit_in` / `register_in`, etc.), while a gateway (prism etc.) owns connections, protocols and external management surfaces. The durable surface lives in the Fjall directory and okm tables; inspect it directly using the keyspace layout in [`storage.md`](https://github.com/orbsh/aura/blob/main/docs/design/storage.md).


## 7. Panoramic Deconstruction: Competitive Analysis of Big-Tech Infrastructure and Emerging Agent Platforms

Before putting this architecture into real commercial Web services, we need to step outside the geek perspective and reconcile it, by strict industrial-grade standards, at a high dimension against several of the most representative agent runtime platforms currently on the market.

### 7.1 Cross-Generation Technology Matrix Quick-Reference Table

| Dimension / Platform | Google AX + Substrate | Rivet Actors | Windmill | This Architecture (Rust+Python/Steel+okm/Fjall) |
|------------|----------------------|--------------|----------|------------------------|
| **Underlying Core Technology Stack** | Go / K8s control plane / container sandbox | Rust + V8 Isolates + FoundationDB | Rust (core) + Python/TS (execution) + Postgres | Pure Rust engine + Python/Steel embedded + induction subprocesses / remote effector + okm/Fjall |
| **Language Overhead and Size** | Heavy (container Pod level) | Moderate (V8 process isolation) | Moderate (the multiple runtimes it depends on are fairly bulky) | Extremely light (single binary, ~27MB memory per session) |
| **Language Ecosystem Friendliness** | Model-agnostic, all-language support | Leans toward JavaScript/TypeScript | Heavily leans toward Python | Removes JS pollution, excellent for Rust/Lisp natively |
| **Cold Start / Recovery Latency** | ~200 ms (Pod memory snapshot thaw) | Milliseconds (instant V8 VM activation) | Tens of milliseconds (FaaS worker process scheduling) | Startup is Tokio runtime + okm/Fjall open (milliseconds); booth wake creates an embedded VM or resumes subprocess residency, rebuilding from collections after eviction |
| **State Retention and Anti-Amnesia** | Event log replay (WAL / Replay) | Compute and SQLite storage co-located on the same machine | Distributed async work queue (leans toward stateless short-lived tasks) | One okm instance: type-ns collections in Fjall/memory; metadata in the same instance, single-node autonomy, no consensus |
| **Whitespace Sensitivity / Boundary Ambiguity** | Depends on the specific language running inside the container | Depends on JS/TS closure conventions | Suffers from a Python indentation and implicit type-conversion discontinuity | Zero ambiguity (S-expression parentheses give deterministic boundaries) |

> For a detailed DX-level comparison with Rivet, see [§6.1](#61-rivet-actors-dx-baseline-and-auras-improvements).

### 7.2 In-Depth Diagnostic Analysis of Core Competitors

#### ① The Google Camp (AX + Agent Substrate) — Industrial-Grade Heavy Armored Vehicle

- **Architectural Essence**: Google aims to take over large-scale enterprise agents by restructuring the Kubernetes (K8s) low-level scheduling. AX is responsible for achieving "in-place resurrection after disconnect" of long-running tasks through event log (Event Logging) replay, while Substrate is responsible for using Pod-level incremental memory snapshots to automatically freeze agents in suspended/waiting states (Scale to Zero), thereby achieving a 97% improvement in hardware utilization.
- **Technical Pain Points**: Because it takes the Pod container as the smallest isolation unit, the architecture is extremely large and heavily dependent on the K8s ecosystem. For small and medium-sized agile Web services, its deployment and operations cost and its cold-start response latency (~200ms-level latency is still too high in real-time Web scenarios) are extremely uneconomical.

#### ② The Rivet Camp (Rivet Actors) — Game-Grade High-Concurrency Lightweight Fighter

- **Architectural Essence**: Evolved from high-concurrency multiplayer online game infrastructure. It abandons containers and adopts a low-level runtime developed in pure Rust with embedded V8 Isolates VM islands. Each agent or long-lived session is, in memory, a highly agile booth with an in-memory SQLite bound to its side, achieving millisecond-level cold start and sleep recovery.
- **Technical Pain Points**: It bundles the JS ecosystem. Although it claims its low level squeezes performance out of Rust, its official SDKs and exposed application-layer APIs currently lean almost entirely toward JavaScript/TypeScript (Bun / Node.js). If you dislike JS runtime overhead, the looseness of dynamic typing, and V8's implicit memory consumption, Rivet becomes a huge obstacle to your technical fastidiousness.

#### ③ Windmill — A Python Arsenal with FaaS Genes

- **Architectural Essence**: A Code-first, high-concurrency distributed asynchronous task orchestration and lightweight FaaS platform. Its biggest highlight is zero intrusiveness—it directly uses Python's type hints (Type Hints) to automatically generate standard JSON Schema in the background, so that ordinary Python scripts can serve directly as Tool callbacks and be perfectly recognized by large models.
- **Technical Pain Points**: In essence it is not a resident agent platform. Its low level is designed for "short-lived jobs" and scheduled scripts. A Python task releases resources as soon as it finishes, lacking the event state machine that holds the line as in AX, and lacking the memory-level co-located state (Co-located State) of Rivet. When faced with dense "high-frequency long-running multi-agent interactions (Long-running Swarm loops)", the friction of stateless process spin-up appears far too heavy.

#### ④ Dapr — The Allure and Cost of the Sidecar Abstraction Layer

- **Architectural Essence**: A CNCF incubated project that, through the Sidecar pattern, attaches "building blocks" (State Management, Pub/Sub, Service Invocation, etc.) to each service, shielding underlying implementation differences behind RESTful/gRPC interfaces. Switching Redis → Kafka → NATS requires no change to business code.
- **Technical Pain Points**: Every call takes one hop through the Sidecar, compounding latency. The abstraction layer is too heavy—each building block is a layer of REST API wrapping, whereas de facto standard protocols already exist in each domain (Kafka's protocol, Postgres's protocol, S3's protocol); abstracting one more layer on top of a standard is a regression. Dapr's core value is cross-cloud migration and vendor lock-in avoidance, but in systems where the technology stack is controllable, using native protocols directly is always superior to an abstraction layer. Aura's approach is in-process integration: no Sidecar, no extra hops.


## 8. Single-Machine Start and Distributed Evolution

### 8.1 Core Insight: Starting Style ≠ Ultimate Data Destiny

Starting with a lightweight in-memory state management component in the main program never delays or prevents the system from later connecting to and using any vertical-domain specialized external database.

Just as in ordinary development we hand-write a `Mutex<HashMap>` in the main process or spin up a Tokio state channel as an execution-period cache and business state machine; this does not prevent us, when persistence is needed, from using a single-trip transaction connection (Single-Trip) to write the data into PostgreSQL along the way, or archive it into LanceDB on S3.

If, following this highest pragmatic philosophy of "starting style does not equal ultimate data destiny", we re-examine the reasonableness of "any project starting directly with Fjall", the core technical watershed is no longer "can another data engine be used", but how heavy the **"architectural mental load and lock-in cost"** you inject into your binary from day one is.

### 8.2 Comparison Table of Three Starting Modes

| Dimension | Mutex<HashMap> | External Consensus Start | **Tokio Booth + Fjall** ✨ |
|------|---------------|--------------|---------------------------|
| **Coding Friction** | Extremely low | Extremely high (state machine abstraction) | **Low** (simple KV interface) |
| **Power-Loss Protection** | ❌ None | ✅ WAL + RaftLog | **✅ WAL** |
| **Scale-to-Zero** | ❌ None (100k booths blow up memory) | ✅ LSM-Tree | **✅ LSM-Tree** |
| **Persistence** | ❌ None (state lost after restart) | ✅ (metadata Raft + data Fjall/S3) | **✅ Fjall on disk** |
| **Future Scalability** | ✅ Unlimited | ⚠️ Whole-domain consensus binding (under federated semantics this is a directional regression) | **✅ Unlimited** |
| **Mental Load** | Extremely low | Medium (consensus dependency) | **Low** |
| **Recommended Scenario** | Prototype validation | When data-level strongly consistent replication is definitely needed (use TiKV etc. directly) | **General starting pattern** ✨ |

**Mode One: Mutex<HashMap> start (zero-dependency experience)**—when the project has just typed its first line of code, state is a native Rust type, and no serialization macros need to be written. Fatal flaws: no power-loss protection, no Scale-to-Zero, no persistence.

**Mode Two: External consensus start (metadata coordination shackles)**—introducing consensus (Openraft or etcd) for cross-node coordination, even if the use is narrowed to metadata (booth registration/routing/configuration) without replicating booth data, still binds the coordination logic to Raft's consensus dependency. This architecture has explicitly decided **not to introduce consensus**: metadata, events and state live in each node's own okm instance (the control plane is single-writer), and multiple machines take the federated form—there is no path to consensus inside the federation, and multi-control-plane deployment is a directional regression rather than a scaling point. Consensus is borne only when "data-level strongly consistent replication" genuinely appears, by a ready-made external solution (TiKV etc.).

**Mode Three: Tokio booth + single-machine Fjall start (the highest compromise in engineering)✨**—replacing HashMap with Fjall adds almost no coding friction, yet brings: ✅ local bare-metal-level physical protection against power-loss crashes (WAL), ✅ automatic memory zeroing when idle (Scale-to-Zero), ✅ read/write speeds up to the limit of the physical hardware, ✅ microsecond-level positioning via Bloom filters. If the project grows and needs a multi-machine form, since it is already a booth + okm/Fjall architecture, it can evolve directly into the federated mode (nodes independent + well-known protocol authentication, data stays in local Fjall; object-storage archival or SlateDB+S3 is a future optional backend), with no need to introduce consensus. **The starting style does not lock in the ultimate destiny.**

### 8.3 Starting-Style Code Examples

#### Mutex<HashMap> Start (Zero Friction)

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

#### Tokio Booth + Fjall Start (Best Compromise)✨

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

#### Metadata Evolution: Independent Per Node, Federated Authentication

```rust
// Multi-machine form: metadata, events and state live in each node's own okm instance (control plane single-writer), data in local Fjall
// No consensus across nodes—federated nodes authenticate identity via the well-known protocol, and user data follows its owning node

struct DistributedBoothState {
    meta: Arc<MetaStore>,          // Definitions / routing / queue metadata (this node's okm instance)
    state: Arc<BoothState>,        // Type-ns collections (this node's Fjall)
}

impl DistributedBoothState {
    async fn upsert(&self, key: &str, value: Vec<u8>) -> anyhow::Result<()> {
        // Written directly to local Fjall—no consensus write path; external archival goes through resource grants
        self.state.upsert(key, value).await?;
        Ok(())
    }

    async fn locate(&self, booth: &str) -> anyhow::Result<NodeId> {
        // Metadata read on this node (control plane single-writer + node cache)
        self.meta.locate(booth).await
    }
}
```

### 8.4 The Victory of Technical Realism

A state management framework is only a tool; it is not a cage that imprisons a business's destiny. On a project's first day, directly introducing heavy logic such as distributed network consensus often drags down early business evolution speed, killed by over-engineering.

But if you adopt **"the lightest Tokio booth message pipeline + single-machine embedded Fjall"** as the general starting core for new projects—this provides both startup speed, memory safety and hibernation efficiency, and leaves wide open the door to a later unified evolution toward all external databases (Postgres, S3, LanceDB). Running on a single machine is perfectly fine; it is the most robust, most clear-headed, low-overhead first step for this architecture toward industrialization.

---


## 9. Industrial Applicability Diagnosis and General Scenarios

This pure-Rust compute-storage integrated architecture, forged from one okm/Fjall instance (local storage; metadata in the same instance, single-writer, no consensus) + multi-language carriers (Python/Steel embedded, induction subprocesses, remote effector), has extremely strong universality in industrial deployment. It is compatible not only with gateway, FaaS, task platform and game scenarios, but can even trigger architectural disruption in these scenarios.

### 9.1 Engineering Applicability Diagnosis of Four Core Scenarios

#### API Gateway Scenario: Suitable (achieving "dynamic policies, zero network overhead")

Traditional API gateways (such as Kong or APISIX), when handling advanced routing (e.g. dynamic rate limiting, AB test traffic splitting, user authentication), usually must frequently read external caches, or stuff Nginx full of obscure Lua scripts.

**Under this architecture**: Every API routing policy or every tenant is a distributed booth in the cluster. After the gateway receives a request, it needs no network hops at all; it reads the latest rule for that route directly in-process through okm/Fjall, and a booth declared as Steel / Python or an induction native subprocess executes it immediately.

**Key point**: Because metadata is independent per node (control plane single-writer + node cache), after you modify this node's gateway rules they take effect immediately, with no risk of external cache single-threaded deadlock or cluster split-brain.

#### FaaS Platform Scenario: Complementary (curing the fatal flaw of "stateful Serverless")

The most fatal pain point of traditional FaaS (such as AWS Lambda or Vercel Functions) is "statelessness (Stateless)". Every time a function is spun up it must freshly connect to the database, handshake, and look up configuration (cold start lasting hundreds of milliseconds), which has given rise in the industry to a strong desire for something like Cloudflare Durable Objects (stateful persistent objects).

**Under this architecture**: You do not need to bundle a heavy, bloated V8 and JS ecosystem the way Rivet does. The user decides for themselves whether this millisecond runs FaaS with Steel, Python or an induction native subprocess.

**Key point**: It provides Scale-to-Zero (memory zeroed when idle) and low system startup overhead, after which booth wakeup is microsecond-level (embedded VM created instantaneously). When a function is inactive, its state hibernates in Fjall as compact SSTables, occupying not one byte of RAM; when a request hits, okm reads the type-ns collections back from Fjall and the host rebuilds the embedded VM or starts a subprocess / remote instance on demand.

#### Task Orchestration Platform (such as Windmill/Prefect): Surpassing (removing scheduling queue bloat)

Task platforms like Windmill must, at their low level, depend heavily on a high-throughput PostgreSQL or external queue to maintain task scheduling queues, concurrency locks, and retry state. When confronted with million-level micro-task concurrency, the external database connection pool is instantly exhausted.

**Under this architecture**: Each long-running streaming task (Workflows) is itself an independent booth. Every Step of a task and every step's retry state are atomically written into the local physical Fjall engine.

**Key point**: It completely eliminates the external scheduling queue. Task state lives in the compute engine's intimate process memory, requiring no cross-process IPC and no external locks. It is lighter and faster than Windmill, and naturally possesses cross-datacenter anti-amnesia and anti-sudden-death (Fault-tolerance) capability.

#### Game Server Scenario: Its Original Trade (the Rust return of game-grade high-concurrency booths)

Why did Rivet Actors use this design? Because they originally came from hosting multiplayer online game rooms (Game Rooms) and real-time player state (Player Stateful).

**Under this architecture**: You implement, in pure Rust, a native game runtime that is purer and cleaner than Rivet's.

**Key point**: One game room is one booth; all of the player's movement, health, and equipment changes (State Mutate) are written on demand through ctx.store into the type collections, persisted on every write to Fjall WAL (same-room state is not replicated across nodes; a room belongs to a fixed node—demands for strongly consistent replication are handed to external TiKV-class solutions). When the game ends, Fjall asynchronously performs one large physical flush to disk. Because JS/V8 garbage collection (GC) overhead is completely kicked out, the main program can run at the smoothness of over a thousand frames, and a single machine hosting tens of thousands of player room systems will never stutter.

### 9.2 Three Brand-New Hardcore Application Scenarios

Besides the four classic domains above, this full-stack architecture of one okm/Fjall instance + metadata tables in the same instance + multi-language carriers can also demonstrate applicability in the following three environments involving general, cutting-edge development:

#### Distributed Industrial IoT and Edge Computing (Edge AI & IoT Gateways)

In wind farms, connected vehicles, drone orchestration, or automated factory server rooms, hardware devices are often in harsh physical environments of "weak network, low power consumption, local disk where every inch of space is precious". You cannot stuff a huge K8s cluster or a PostgreSQL database into an edge server room.

**How to play it**: Throw this single-file binary directly onto an edge gateway (such as a Raspberry Pi or an industrial single-board computer). Because Fjall's LSM structure is extremely resistant to power-loss wear, edge nodes each stay independent and autonomous (metadata single-writer locally, well-known protocol authentication between federated parties). When high-frequency sensor data is collected, a Python booth runs Numpy anomaly detection directly in local memory; when a crisis is detected, it immediately hands over to a Steel booth running a deterministic shutdown policy script. Microsecond-level response, with no need to connect to the cloud at all.

#### Modern Web 3.0 / Consortium Chains and Trusted Decentralized Ledgers (Consensus Ledgers)

Traditional blockchain low levels (such as Ethereum nodes) are architecturally unwieldy when executing smart contracts. For ledger scenarios requiring whole-network consensus, the consensus layer directly adopts a mature solution (handing majority consensus to a dedicated blockchain/ledger engine), and the contract and business logic run as Aura booths (Steel / Python / induction native subprocesses) locally with state in type collections; Aura itself provides no consensus layer.

#### Enterprise Private "Headless" AI Programmer Agent Matrix (Headless Coding Matrix)

When a company needs to deploy 1000 ubiquitous "AI programmers" that automatically review Git code, run automated tests and fix bugs in the background 24/7, each AI programmer is a resident or hibernating distributed booth. When the AI needs to crawl API documentation from the external network, it calls the Python (PyO3) async network library; when it needs to run PyTorch weights or semantic analysis against local files, it calls PyO3 Python; when it needs to execute dangerous local compilation, it runs on a remote effector container node (a booth declaring requires Container), never inside the host process. All of its thinking logic, progress, and pitfall-avoidance memos need no dependence on an external queue at all, and persist directly in the type collections in local okm/Fjall.

### 9.3 The Architect's Core Advantage

The reason this architecture can demonstrate applicability simultaneously across so many divergent general and extreme scenarios is not that it has many features; on the contrary, precisely because it removes every intermediary that should not exist (The Best Part is No Part).

At the physical level it eliminates serialization and deserialization at both ends of the network cable, fitting multi-core CPUs, NVMe physical disks, and the memory space of multi-language VMs directly into the same rack position. In a general development environment, this is a concise design orientation.

---


## 10. Applicability to Conventional Web Services

Aura's core scenario is high-concurrency stateful streams (games, IM, flash sales, AI agents). For conventional Web services (CRUD, e-commerce, enterprise management systems), it is necessary to judge which sub-scenarios suit Aura and which should fall back to a traditional relational database.

### 10.1 Data Mapping

Conventional Web business data maps by characteristic onto Aura's dual-track memory:

| Business Data Type | Traditional Approach | Aura Mapping |
|---|---|---|
| High-frequency state transactions (shopping cart, inventory, Session) | Redis | Type-ns collections (okm/Fjall): booth state persisted locally, 0 network RTT; no replication across nodes |
| Stream events (order history, audit logs) | Log table or Kafka | Event-plane durable tables (MqData/MqCursor in okm/Fjall; retention bounded by cursor watermark and cursor_ttl); archival goes to an external store |
| Massive historical read-only analytics (reports, full-text search) | Read-write splitting, Elasticsearch | External stores reached through resource grants (object / archive / sql); no built-in columnar storage in the aura engine |

### 10.2 Suitable Sub-Scenarios

- **High-concurrency state changes** (flash sales, order grabbing): MPSC queuing inside the booth process; a single machine carries concurrency that traditional architectures can only bear with multiple machines plus external caches
- **Diskless elastic deployment**: booth residency evicts by idle_ttl (Scale-to-Zero), state stays in type collections in local Fjall; external archival is delegated to grant-authorized stores

### 10.3 Unsuitable Sub-Scenarios

- **Ad-hoc SQL queries over arbitrary dimensions**: hot data is Fjall KV blobs, cold data is S3 columnar slices; multi-table JOIN + GROUP BY cannot be executed. Note: [Arrow Unified HTAP Engine](arrow-unified-htap-engine-en.md) has partially solved this problem
- **Back-office management / ERP / CRM**: 80% of the work is tabular report join queries
- **Team threshold**: embedded script carriers and the `ctx.store` instruction contract are unfriendly to junior developers (consensus is no longer inside the architecture, so it is no longer a threshold)

### 10.4 Hybrid Architecture

When a conventional Web service contains both "high-concurrency core modules" and "conventional CRUD", adopt a hybrid:
- Strip CRUD out to an external database (e.g. if relational queries are needed)
- Use Aura for the high-concurrency state engine

Do not let technical sentiment become a stumbling block for business iteration.

---

## References

- [1] Research on the Data Consistency Avalanche Caused by Blind NoSQL Fanaticism and Multi-Database Federation (2025/2026 technical survey)
- [2] Throughput Benchmark of Modern High-Speed Multi-Core CPUs and RDBMS Shared Memory Buffers (2026/03)
- [3] InfoQ 2026/05: Google Open-Sources AX and Agent Substrate to Build a K8s Control Plane Dedicated to Agents

---


## Cross-References

This document is the ultimate landing solution for the architecture design, forming a complete decision loop with the following detailed analyses:

- **[Arrow Unified HTAP Engine](arrow-unified-htap-engine-en.md)**: Full-chain compute-storage integration of Fjall + Arrow + Polars, including the collision of the underlying byte layouts of 7 data formats.
- **[Aura + Fluxora DevOps](aura-fluxora-devops-en.md)**: The engineering practice of Script-as-Code, including GitOps workflows, CI/CD configuration, script testing and debugging.
- **[Redis: the "Network RAM" Trap](redis-critique-en.md)**: A detailed argument for not using Redis; §9.6 is the summary version.
- **[MySQL Critique](mysql-critique-en.md)**: MySQL's SQL anti-patterns and the sharding illusion; this architecture chooses embedded KV.
- **[Unified Data Layer](unified-data-layer-en.md)**: An alternative to modern multi-model databases; this architecture may choose SurrealDB as a relational supplement.
- **[Embedded Script Language Selection](embedded-script-languages-en.md)**: A technical comparison of Rune/Steel/Koto; this architecture firmly chooses Steel Lisp.
- **[Editor Selection Analysis](editor-selection-2026-en.md)**: An in-depth analysis of Helix vs Neovim; this architecture can use Fennel/Steel metaprogramming in Neovim.
- **[Nginx Critique](nginx-critique-en.md)**: Nginx's legacy design; this architecture may choose Envoy/Pingora as a modern gateway.
- **[Flux Architecture](flux-architecture-en.md)**: Aura §5's field model is the in-process implementation of reactive architecture—booth writes to Fjall → emit event → subscriber receives in-process, zero network hops, no dependence on an external stream processing engine.
- **[WASM Unified Runtime](wasm-unified-runtime-en.md)** (historical scheme): the wasm channel is retired (ADR-0044); Rust / compiled-language booths ride induction native subprocesses and remote effector nodes.