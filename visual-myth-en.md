# The Myth of Visualization

**Thesis**: A graph expresses more structure than linear text, yet it is sold as the simpler thing; what is wrong with low-code is the implementation and the promise, not the category.
**Scope**: A critique of the no-code/low-code state of the art — not a rejection of writing programs as graphs.

## Two Premises That Do Not Hold

Visual tools (Scratch, Dify, Flowise, and various low-code platforms) share two premises.

The first: **text is the obstacle; graphics are the cure**. Syntax is a negligible share of total complexity — junior developers don't struggle with syntax, they struggle with logic, architecture and edge cases; senior developers even less. Treating syntax as the main barrier is like treating the menu as the main obstacle to cooking.

The second: **a graph is simpler than text** — "no coding required," a goal some of them actually try to reach. This one is worse than the first: what a graph expresses is *more* complex than linear text. Text is a total order; a graph is a partial order with arbitrary node degree and spatial relations. Draw the complex thing as a graph and then promise it is easier to understand than the simple thing — you are betting the reader will not look at the structure.

## What Is Wrong with Low-Code Is the Implementation

The direction is not in question. Writing programs as graphs *is* low-code: you debug while you draw, and an edit is a new program. That is a serious use case.

What fails is the implementation, on two levels. On the surface: **poor implementation** — typically rules spread into a pot of JSON with a general-purpose canvas editor on top (the Dify family; see [Dify Critique](dify-critique.md)). Deeper: **text-based tooling has accumulated far more engineering than graph editing has** — diff/merge, LSP, grep, pipes, version control, SSH and headless operation were all built over decades, while graph programming is harder in itself (layout, implicit dependencies, how to diff a structure, how to compose), so far fewer engineers have been spent on it.

So graph editing being behind does not conflict with GUIs succeeding: GUIs succeeded broadly, and image editing (Photoshop and kin) is doing fine. What lags is not "graphics" but "programming with graphs" — the harder problem, with the smaller workforce.

## Inefficiency Is a Property of Tools, Not of Media

Following from that: efficiency lives in the tools, not in the medium. Some mind-mapping editors are very efficient to edit in; Emacs' Paredit is essentially **tree-based graph editing** and it is extremely efficient — even though it operates on a text interface. Efficiency comes from editing primitives (structural selection, structural operations, immediate feedback), not from pixels.

## Today's General Canvas vs Text Tooling

This table compares not "graphics" and "text" but **today's general-purpose canvas editors** against **text tooling with thirty years of accumulation**. Once graph editing grows the engineering listed above, several rows will change — which is exactly what a project like score is for.

| Dimension | General canvas tooling | Text tooling |
|:---|:---|:---|
| **Memory burden** | Low (menu hints) | High (must recall commands/syntax) |
| **Operational efficiency** | Low (mouse clicks, menu navigation) | High (direct keyboard access) |
| **Flexibility** | Limited to preset options | Unlimited |
| **Composability** | Poor (node-wiring, implicit layout dependencies) | Strong (pipes, function composition, explicit dependencies) |
| **Omission risk** | High (UI layout affects attention distribution) | Low (linear reading, no implicit dependencies) |
| **Version control** | Difficult (stored as JSON/YAML, can't diff meaningfully) | Natural (Git tracks text) |
| **AI compatibility** | Poor (requires an intent translation layer) | Good (LLMs are inherently text-based) |
| **Auditability** | Not auditable (can't grep a sequence of mouse clicks) | Naturally auditable (every command is an audit record) |
| **Reproducibility** | State-dependent (menu hierarchy, cursor position) | Stateless (same command, same result) |
| **Debuggability** | Must replay visual state to locate the error step | Clear error messages and exit codes |
| **Transferability** | Tied to specific tools (knowing Dify doesn't help with Flowise) | Cross-tool universal (regex, pipes, shell are universal languages) |
| **Offline / Remote** | Requires a display server (X11/Wayland) | Works over SSH, containers, headless environments |

A canvas removes the memory burden through menus and dragging, at the cost of operations measured in clicks, flexibility bounded by preset nodes, wiring that depends implicitly on layout, and connections that are easy to leave out. Text's memory burden is one-time (once learned, never forgotten); the layout comprehension cost is ongoing (you re-orient every time).

## Text + LSP Is an Accumulation, Not a Nature

Text with a language server beats general canvas editors by a wide margin. LSP brings the canvas' conveniences (completion, go-to-definition, hover docs) into text while keeping text's speed, flexibility and composability. Note that this is the evidence for the previous section: LSP is decades of engineering, and graph editing has no counterpart — not because it cannot exist, but because nobody has spent the years.

With AI, the gap becomes a qualitative leap. LLMs are text in, text out — they read text, write text, understand text. There is zero format-conversion overhead between text operations and AI. GUI operations require an additional intent translation layer: user acts on UI → UI state changes → AI must interpret UI state → AI outputs text instructions → instructions are translated back to UI actions. Every step loses information.

**This is why CLI is making a comeback in the AI era** — not out of nostalgia, but because of structural advantage.

## The CLI Revival

In recent years, CLI tools have undergone a significant renaissance. This is no coincidence.

### The Wave of Modern CLI Tools

| Domain | Traditional Tool | Modern Replacement |
|:---|:---|:---|
| Content search | grep | ripgrep (rg) |
| File finding | find | fd |
| Text replacement | sed | sd |
| Disk usage | du | dust |
| File preview | cat | bat |
| Directory listing | ls | eza |
| Path jumping | cd | zoxide |
| Fuzzy search | readline | fzf |
| Git interaction | command line | lazygit |
| Command history | history | atuin |
| System monitoring | top/htop | btop/btm |

What these tools have in common: **sensible defaults, speed, composability, and LLM-friendliness**.

### Terminal Emulator Evolution

Terminals themselves are evolving. kitty, alacritty, and wezterm use GPU-accelerated rendering and support ligature fonts, image display, and split-pane layouts. The terminal is no longer a "crude text interface" — it's a "high-performance text operations environment." GPU acceleration has pushed terminal rendering performance past most GUI applications.

### TUI Apps: The Middle Ground

btop (system monitoring), lazygit (Git management), atuin (history search), zoxide (directory jumping) — TUI (Text User Interface) apps occupy a middle ground between CLI and GUI.

TUI is essentially **simulating a GUI inside the terminal**: panel layouts, focus switching, visual state. It inherits some CLI advantages (fully keyboard-driven, pipeable output, scriptable), but also some GUI drawbacks (bounded state, hard to compose, implicit panel layout dependencies).

| Dimension | Pure CLI | TUI | GUI |
|:---|:---|:---|:---|
| **Keyboard-driven** | ✅ Naturally | ✅ Fully keyboard | ❌ Mouse-dependent |
| **Composability** | ✅ Pipes, functions | ⚠️ Limited (can output, hard to embed) | ❌ Nearly incompressible |
| **Scriptability** | ✅ Naturally | ⚠️ Partial (headless mode) | ❌ Nearly impossible |
| **State visibility** | ❌ Requires command queries | ✅ Real-time panels | ✅ Real-time interface |
| **Learning curve** | High (must memorize) | Low (interface-guided) | Low (menu-guided) |

TUI is a pragmatic compromise — when pure CLI lacks sufficient state visibility (e.g., Git's multi-file status, real-time system resource changes), TUI compensates with panel layouts. The trade-off is giving up CLI's full composability.

**yazi** (file manager) is a typical case of the TUI middle ground: intuitive interface, smooth operations, but its cutesy visual style (rounded borders, multi-level panels, flashy icons, drop shadows) makes advanced users feel like they're using a toy for serious work. This is the same root problem as GUI: visual decoration substituted for operational flexibility.

TUI carries an even deeper cost than "cutesy": **state invisibility**. In a fully-rendered tool, internal state (current context, token usage, which tools were called) is wrapped inside the visual layer — parsing its output with `jq`? Impossible. Feeding intermediate state to another script? Impossible. TUI turns what should be a transparent pipeline into a black box. This shares the same root as the visual-cutesy problem: both substitute a visual layer for operational flexibility — the former sacrifices composability, the latter sacrifices pipeability.

### Root Cause: LLMs Are Text-Native

The fundamental reason for the CLI revival is not nostalgia — it's that **structural advantages are amplified in the AI era**.

1. **Zero format overhead**: LLMs output text; CLIs consume text. No translation layer needed.
2. **Pipe philosophy naturally fits Agents**: Unix pipes are about composing small tools; Agents are about orchestrating small tools. They are structurally isomorphic.
3. **Scriptability**: CLI commands can be recorded, replayed, and composed. Agents can directly generate and execute CLI commands.
4. **Version-controllable**: CLI operations can be written as script files and tracked in Git. GUI operations are black boxes.
5. **Speed**: CLI operations are direct keyboard input; GUI operations are mouse clicks plus menu navigation. For Agents, keyboard operations are text generation — zero overhead.

The greatest achievement of the CLI revival is Nushell — replacing text streams with structured data, SQL semantics over awk/sed/grep text processing, and Rust syntax over POSIX shell syntax. See [Nushell Introduction](nushell-introduction.md).

## Core and Interface Split: The Architecture of Client Software

The text vs. visualization debate lands on client software as the Core–interface split.

Modern client software generally has two layers: a pure business-logic Core, and an audience-facing interface layer. Interfaces take different shapes for different audiences — **GUI for mass adoption** (casual users want menu guidance), **CLI for composing with other tools** (the glue layer for advanced users), **HTTP for serving and remote access**. The test of a healthy architecture is **automatability**: with a CLI/HTTP interface, scheduled operations are just a crontab composition; GUI-first software must build everything in — timers, remote control, automation panels — and grows into a Frankenstein.

**The Clash model (HTTP-first)** is the mature paradigm today: the Core is a headless service exposing only an HTTP API; GUI and CLI are both wrappers around that interface. Clean decoupling — Core developers never touch UI frameworks; outsourced ecosystem — the community spontaneously grows wrappers, and the wrapper's feel is the wrapper developer's problem; automatability comes for free — curl is the entry point. Whether the GUI is any good is not the Core's responsibility: casual users don't care (a usable shell exists), and advanced users skip the shell and hit the API directly.

**The qBittorrent counterexample (remote screen-casting)**: its Web UI is not interface decoupling — Qt's built-in web interface ported the desktop interaction logic (tables, context menus, multi-select and drag) verbatim into the browser, merely replacing it with a remotely operable but worse-feeling surface. The essential difference is **whose interaction logic it implements**: a web interface that replicates the GUI's interaction logic is screen-casting; one that exposes the Core's capability surface (clash's rules/proxies/connections API) is true interfacing. Screen-casting only solves the rigid need of "not at my desk"; it can never build an automation ecosystem.

This split aligns with this document's core thesis: the interface shape determines whether operations are text (composable, scriptable, auditable) or visual (a finite state machine). A Core exposing an interface surface = leaving the door open for text; GUI-only = locking users into the visual paradigm.

## Infrastructure: GUI vs Configuration Files

Infrastructure is the most representative battleground in the GUI vs text debate.

### Two Models

**Both modes supported (good)**: Nomad, K8s, Terraform, Ansible — all provide CLI/config files and a web UI. Users choose: config files for daily operations (batch, auditable), GUI for occasional status checks (visual). The GUI supplements config files, not the other way around.

**GUI-only mode (bad)**: Portainer, BaoTa panel, and various Chinese hosting panels — low barrier, friendly for beginners, but at the cost of:

### Structural Advantages of Config Files

| Dimension | Config Files (YAML/HCL/TOML) | GUI Panel |
|:--|:--|:--|
| **Batch operations** | Modify 100 servers in one shot | Click through 100 servers one by one |
| **Atomicity** | One declaration per resource, clear responsibilities | Operations scattered across multiple pages |
| **Versioning** | Git tracks every change, rollbacks possible | No history — once changed, it's gone |
| **Auditability** | `git blame` shows who changed what and when | No way to trace who clicked what |
| **Reproducibility** | Same config file = same environment | Depends on operator memory |
| **Integrability** | CI/CD consumes config files directly | Requires manual operation or API translation |
| **Automatability** | Script generation, template rendering, dynamic generation | Requires scraping the UI or calling private APIs |
| **Testability** | `plan` previews changes, dry-run validation | You don't know if it's right until after you commit |
| **Drift detection** | Config file vs actual state — discrepancies are obvious | No detection possible, only manual reconciliation |
| **Collaboration** | PR review, multiple people review the same change | Everyone operates independently, no collaboration mechanism |
| **Knowledge preservation** | Config files are self-documenting | Operational knowledge lives in people's heads |

### Low Barrier Is a Feature, Not an Advantage

The "low barrier" of panels like BaoTa and Portainer is fundamentally **trading flexibility for ease of use** — you get the convenience of "click a few times and it works," but lose batch operations, version control, and automation integration. It's like saying Notepad has a lower barrier than VS Code (no installation needed) — but nobody would call Notepad a better development tool.

The deeper issue: **GUI panels lock you into an operational paradigm**. You can only do what the panel allows; you can't do what it hasn't implemented. Config files are Turing-complete — you can use loops, conditionals, variables, and templates to generate any configuration. GUI panels are finite state machines — you can only transition between preset states.

### Why GUI Panels Are Popular in the Chinese Ecosystem

Not because of technical superiority, but because:
1. **Ops talent gap** — many ops engineers can't write config files; the GUI is their only option
2. **Commercial incentives** — panels can charge fees, promote cloud services, and lock in users
3. **Instant gratification** — click a few times and see results, no need to understand underlying principles

But this is like replacing SQL with a graphical database management tool — it lowers the barrier in the short term, but limits the user's growth ceiling in the long term. Someone who can write SQL can do anything; someone who can only click buttons can only do what the panel allows.

## Conclusion

The value of visualization is not "lowering the barrier" but making structure visible, editable and auditable. Today's low-code gets both backwards: an expression for a structure that deserved its own design, stored as JSON, sold as "no programming needed."

So the criterion is not "graph or text" but whether **this layer has a representation and engineering of its own**. Where it does not, text wins across the board on accumulated strength — zero format overhead, composability, scriptability, version control, all amplified in the AI era. Where it does (rare today), a graph gets what text cannot: the whole shape visible at once, and edits made to the structure instead of to a string. For general tools the niche is thin: presentation (dashboards, data visualization) and one-click operations. For a dedicated policy layer the slot is empty — see the fifth category in [Embedded Script Languages](embedded-script-languages-en.md).

---

## Cross References

- **[Terminal Agent Critique](terminal-agent-critique.md)**: performance/size pseudo-problems and engineering-barrier critique — the TUI argument of this document applied to the terminal Agent domain.
- **[Dify Critique](dify-critique.md)**: Dify is a textbook case of the myth of visualization — replacing text-based programming with drag-and-drop orchestration, using visualization to mask paradigmatic contradictions.
- **[Harbor Critique](harbor-critique.md)**: Harbor's web UI is another product of the myth of visualization — wrapping simple API operations in a graphical interface.
- **[Nushell Introduction](nushell-introduction.md)**: Nushell demonstrates the structural advantages of text-based forms in the AI era.
- **[Serialization Protocol Comparison](serialization-protocol-comparison.md)**: transport-channel selection (gRPC vs. WS/WebTransport) — the protocol-layer companion to the Core/interface split.

## Revision

- 2026-11-30: position corrected — low-code as a way of programming is a serious use case; the failures are implementation and promise (JSON plus a general canvas, missing engineering, selling a more complex structure as a simpler one). Dropped the "text is inherently more efficient" inference: efficiency lives in tools, and mind-map editors and Paredit (tree-based graph editing) are counter-examples.
- 2026-09-17: added "Core and Interface Split" — the Core/interface layering of client software (GUI for adoption, CLI for composition, HTTP for serving), the Clash model vs. the qBittorrent screen-casting counterexample, with the test being whose interaction logic the interface implements; content migrated here after being mistakenly placed in Fractal.md.
