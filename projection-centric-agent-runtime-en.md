# The Projection-Centric Agent Runtime

> **Languages:** [English](projection-centric-agent-runtime-en.md) (primary) · [中文](projection-centric-agent-runtime.md)

*Two ways to organize the same agent system: one puts the control flow in a resident loop, the other puts it in the data plane. For the components and the turn model see [Stateless Agent Architecture](stateless-agent-architecture-en.md); for the memory system's implementation see [Krystallizer](krystallizer-en.md); for the memory layering see [Memory Architecture](agent-memory-en.md).*

## The proposition: control flow reaches the executor as data

A conventional agent framework hangs the session, memory, compression and recovery inside a resident loop: the loop owns the message array and, from inside the loop, rewrites it, trims it and persists it. The moment work has to wait for an approval, a timer or another machine, "recovery" becomes the problem of serializing the loop's internal state — a state that was never designed to be enumerable.

The projection-centric shape swaps the positions. The session is an append-only channel log; the context is a projection assembled at read time; the executor does one read and one append:

```
f(projection, input) -> records'
```

There is no session object spanning turns, only a projection. "Multi-turn" is a stream of external events along a time axis; between two deliveries the executor holds no session state. The compression decision is not in the executor either: it is produced by the storage layer at the moment of the read, arrives with the records the executor sees, and takes the shape of a control field rather than a callback.

Two qualifications, so the sentence is not read past its meaning.

- A turn still contains a loop (LLM calls alternating with tool calls). "Stateless" says the session state is external, not that no loop exists.
- The execution body may stay resident along the hot path (a retention window reuses it for the same session and saves a read and a write per turn), but the resident body is only a cache: drop it and it is rebuilt from the log, with no change in meaning.

## Mechanism one: the compression verdict is made at the read

Compression quality depends on three things pulling against each other: where to cut, whether the physical cache boundary lines up, and whether a summary preserves what was cut away. The third costs one LLM call; the first two are pure computation once the inputs are complete — and the place where they are complete is the storage layer.

k10r evaluates its policy at the projection read, and every input is a value it already holds exactly (ADR-0008 §4, `mem-core/src/compress.rs`):

- **Budget**: the assembled text's byte count against the context window the caller declares (`context_bytes × budget_percent`; the shipped window is 128 KiB at 50%). The unit is bytes, not tokens — k10r holds no tokenizer for the caller's model.
- **Cache clock**: the caller's read cursor says where that member last read; the time since then is compared with the provider's prompt-cache TTL. A projection nobody has read for a while means a cold prefix, so compressing then costs nothing extra.
- **The cut**: the largest inter-message gap inside the selected span. It gives a more natural break than a fixed count, one that follows the conversation's actual segmentation.

The verdict rides the projection as data:

```
tails: [{ name, prompt, from_*, to_* }]   // each out-of-band operation states its own span and prompt
checkpoint: <pointer to the record at the cut>   // derived by k10r
```

The caller does two things: append the operation's prompt after the span and run one branch turn, then hand the summary back through the checkpoint door. k10r derives the cut; the caller neither computes nor chooses one, and has no door to *request* compression at all — the decision is the storage layer's policy, not an outside instruction. The summary pass may also report the cut it would itself have chosen (`suggested_ts` / `suggested_sub`); that opinion is recorded beside the summary and does not move the coverage point.

The criterion is where the inputs live, not who is responsible: coverage, the cursor clock and the cut are exact values the storage layer already has, while a plugin hung on "before the request" receives a one-dimensional message array — it cannot see how far coverage reaches, cannot see the cache clock, and can only guess. That is why compression has to be coordinated on the reading side.

The criterion is not specific to compression. Wherever the inputs a decision needs are split across two places and the executor holds only a copy, the verdict belongs to the side that holds the complete inputs, and it travels as data alongside the answer. The failure mode is easy to spot: a threshold constant, a heuristic parameter, or a "should I compress first?" question inside the executor. That is a criterion in the wrong place, not an implementation that needs polish.

## Mechanism two: two requests over one immutable prefix

Once compression is decided, the cheap path is not a separate call with no cache but a fork from the same immutable prefix:

```
main:  [H] + [U_n]         → the answer
side:  [H] + [compression prompt] → the summary
```

Both requests start together on their own connections and neither blocks the other. The prefix matches because k10r froze and handed out H — the executor did not assemble it, and the two requests did not each assemble their own. The inference endpoint therefore computes the shared prefix's KV once and the side branch pays only for its own increment.

Three boundaries, or the sentence reads as a protocol guarantee:

- **The saving comes from the endpoint, not the architecture.** Prefix reuse is the provider's prompt cache; without it the two requests pay separately. What the architecture guarantees is that the prefix is byte-identical and that the two requests are independent.
- **No shared stream.** These are two independent calls, not two arms of one stream. In the current implementation the provider guest keeps one stream per process, so the two pulls land on two provider instances; that is the carrier's shape, not the design's intent.
- **The side branch is drained.** If the answer ends and the side branch is still alive, it is drained before the turn closes — a pull stream makes no progress without a puller, and the pull loop is the turn's own call stack.

## Mechanism three: the extension point is a row in a table

In a projection-centric system a new capability is usually a row in a table, not a registered callback.

- A new out-of-band operation: one `{name, prompt}` entry in `TAIL_OPS` plus one landing arm on the caller (ADR-0017). The wire shape does not change; under version skew an unknown name is skipped with a log rather than failing the turn.
- A new tool: the tool list is fixed and capability is delivered as data (gravity ADR-0004); skills emerge from the graph, cast no type and register nothing.
- A new memory fact: an 8-slot tuple appended to the graph, with no schema migration.

Contrast callback-style extension: each new capability is a registration, carrying a load order, a lifecycle, and an implicit contract about who sees the request first. Table-style extension has none of that, because it does not enter the control flow — it changes the data the control flow reads.

## Can a plugin framework be bent into this shape?

Yes, the surface result can be bolted on: a storage-proxy plugin that takes over session read/write, a rewritten main-loop plugin that consumes the immutable prefix the service hands down, and middleware that locks the system prompt and tool array so no third-party plugin can push anything into the prefix. The end state — external coordination, stateless dispatch, two-way compression over one prefix — can be made to run.

The cost sits in three structural places.

- **The inputs the decision needs are not in the plugin's hands.** A plugin sees a one-dimensional message array before the request; coverage, the cursor clock and the cut live in the storage layer. To reach the same effect the plugin has to turn around and ask the storage for a projection-level verdict — at which point it is not a plugin, it is the control plane.
- **The lifecycle cannot be bolted on.** A modified loop is still interception logic inside a resident kernel; stateless scheduling is a separate thing outside that kernel. Bolting them together simulates a disposable executor inside a permanent process.
- **Control points the other way.** The hook model is "the code loop emits an event and the plugin decides whether to rewrite this request"; the projection model is "the service decided at the read and the executor complies". The first keeps policy on the code path; the second keeps it on the data.

So the conclusion is not that a plugin framework cannot do it, but that the bolt-on has to reimplement the control plane in full — and that control plane is k10r. The migration costs close to a rewrite while buying little: where an existing product's value is its desktop experience and plugin ecosystem, emptying out its state to keep the shell is dismantling a motorhome to haul bricks.

"Bolt-on is possible" does not mean the direction has a future. Its problem is not that the plugin mechanism is not good enough; it is that the conventional path has run out: the agent's main loop is essentially fixed — function calling, skill, harness — and changes land on details of the same loop, on a scale of years, far slower than model releases. What keeps changing is the function side: skills accumulate, and once they liquefy even their boundaries move; control flow has not gained a new structure in a decade. Programming languages work the same way — write any function you like, the control-flow primitives barely move. So "everything is a plugin" is not a new direction: it moves the front-end plugin and DI-container practice of fifteen years ago onto the composition layer, and where execution happens, where state lives, where the cache boundary sits are none of them changed.

This shape's extension points do not touch the control flow either: a row in a table, a skill emerging from the graph, a fact appended to the graph. The real difference is not whether extension is possible, but whether extension reads data or travels a callback.

This section's description of DSH / Cordis internals comes from public documentation and one external source-code read (a resident Node.js process, a plugin microkernel, an append-only session log, pre-request interception points). The code was not read line by line; the structural conclusion depends only on the abstract shape "resident loop plus callback-style extension" and on one positional fact: the log is inside the process, and so is the projection.

## Costs and limits

- Every turn pays one projection read and one increment append. Statelessness is not free; it trades "maintaining state in memory" for "assembling it at every read".
- Prefix reuse is an endpoint property. What the two requests save is the computation of H, and only if the provider actually caches prefixes and both calls land in the same cache domain.
- Summary quality decides whether compression pays. A failed summary can be re-run — the log is never truncated, a checkpoint only advances coverage, and a bad summary destroys no source text.
- Policy in the data plane means every number has to be configurable and observable. Tuning on unlabelled traces is fitting noise (the discipline is written into `compress.rs`'s own comments): feedback labels first, tuning after.
- k10r calls no model, executes nothing, calls nobody back. It hands out projections and verdicts; starting inference, running tools and collecting summaries all happen on the executor's side. That boundary is what makes "zero LLM dependency" true, and it is also why it cannot casually grow into a control surface.

## Comparison

| Dimension | Loop-centric (plugin framework) | Projection-centric (this shape) |
|:--|:--|:--|
| Session truth | A session log folded in-process by a resident agent object | An append-only log in a separate service; the projection is assembled by the storage layer at the read |
| Compression decision | A pre-request hook judging the message array | The storage layer's verdict at the read, handed down with the projection |
| Extension point | A callback registered with the kernel, with order and lifecycle | A row in a table (tail operation / tool / fact) |
| Recovery | Replay the log and rebuild the resident agent | Re-read the projection; no executor object exists between deliveries |
| Parallelism | Clone context by hand inside the loop and handle races | Two independent requests over one prefix; reads concurrent, writes serialized per turn |
| Control | The code loop emits events, the plugin decides whether to rewrite | The service has decided; the executor complies |

## If you are migrating from a loop-centric design

1. Fix the projection's shape first: the head, the increment and the control field, with their fields and semantics settled. An unsettled shape makes every later step drift.
2. Make the executor read a projection and append records, nothing more. Empty the session state out of the process before discussing anything else.
3. Move compression and the side branch to the reading side: the policy is evaluated in the storage layer, and the executor only runs the branch turn and writes the summary back.
4. Only then discuss multiple instances and scheduling. Statelessness is the result of the first three steps, not their precondition.

Doing it the other way round — starting with the framework's loop — only postpones the control plane to the next rewrite.

## Cross-references

- **[Stateless Agent Architecture](stateless-agent-architecture-en.md)**: the four components, the turn model, the transport ruling.
- **[Krystallizer](krystallizer-en.md)**: the projection, the checkpoint and the compression policy as implemented.
- **[Memory Architecture](agent-memory-en.md)**: memory layering and injection.