# AI Coding Methodology: Subtraction, Review, and Refactoring

> **Languages:** [English](ai-coding-methodology-en.md) (primary) · [中文](ai-coding-methodology.md)
> Created 2026-12-18

AI pushes the marginal cost of writing code toward zero, so the quality ceiling shifts from "can it be written" to "can it be cut": a first draft is bloated by default, and what remains after subtraction, review, and refactoring is the finished artifact. This document collects the human-side practice of AI coding — concept-level review and refactoring discipline — together with one quoted methodology (Karpathy's).

## The First Draft Is Bloated: Subtraction Must Happen

- **What collapses is writing code, not rewriting from scratch.** AI lowers the marginal cost of rewriting code; understanding the old code, verifying and regressing the rewrite, and migrating published contracts and persisted state do not drop to zero with it. What AI really changes is refactoring with historical baggage — its entry price falls close to building new, so "tear it down and rewrite" becomes a routine option for the first time.
- **The average shape of a first draft is bloated.** The model's default template writes the most common (average) form: defensive checks, redundant fields, one extra layer of abstraction, compatibility branches for imagined needs (mechanism in [Fractal](Fractal.md) "Removing Redundant Defense"). A first draft merely runs; it is not a finished artifact.
- **The criterion is whether concepts were removed, not how many lines were deleted.** Subtraction happens on concepts, abstraction layers, and branches; measuring quality by the ratio of lines changed or deleted is meaningless and unfalsifiable. Ask what concepts were removed this round, and which branches are derivable from other values.

## Architecture Evolution Workflow: Concept Purge → Boundary Alignment → Delete First, Write Later

Large-scale refactoring (shedding historical baggage, reworking cross-process state) proceeds in three stages: the human sets the boundary, the AI builds.

### Concept Purge (Subtraction First)

- Cut pseudo-concepts before producing a technical plan. Pseudo-concepts that exist only to accommodate historical constraints are deleted from the design documents before the AI touches code, alongside an explicit negative list (Out of Scope / forbidden to introduce).
- **Deleting at the source beats a negative list.** Rather than saying "do not use X" in the prompt, delete X from the documents and code so the model cannot see it — an old concept left in context will be kept alive by the model as compatibility branches and zombie logic. Negative constraints in the prompt govern behavior; deletion in the context governs the source.
- Domain nouns must be unique and non-overlapping, and retired vocabulary must be retired completely ([Fractal](Fractal.md) "One Concept, One Word").

### Boundary Alignment (Plan-First)

- The human defines the core primitives and the minimal abstraction boundary; the AI derives branch scenarios and checks state-synchronization consistency; the human corrects again, until all edge cases converge at the document level (ADR/Spec).
- **State-machine invariants first.** Before touching the UI or peripheral glue, have pure in-memory state-machine assertion tests written for the core data flow, locking the single source of truth against drift under extreme operations.
- If the spec turns out unreasonable during execution, backtrack and fix the spec rather than working around it in the implementation (see [AI Agent Usage Patterns](agent-usage-patterns-en.md)).

### Delete First, Write Later — Switch Contexts

Replacing a core concept splits into two independent stages with a clean session in between:

- **Stage one (pure destruction)**: delete only — clear out old concepts, retired enums, and surplus glue, and confirm the compile gap is clean and legible.
- **Stage two (pure rebuild)**: in a new context, fill in a minimal new implementation against the converged design document.
- Mechanism: old implementations and old names left in context make the model write against two models at once, producing compatibility residue; switching contexts is more reliable than asking it to "forget" within the same conversation.

## Concept-Level Spot-Check: Interrogate Concepts You Did Not Define

Handing a large diff to the AI for a generic self-audit usually degenerates into form: attention is diluted over long context, and the model rationalizes its own output. What works is human sampling — sampling concepts rather than reading every line — picking only those abstractions and nouns **you did not define yourself**, and asking three questions of each:

1. **Origin and mechanism**: how did this concept come about? Who owns its lifecycle?
2. **Necessity and cost**: which concrete constraint forced you to introduce it? How much complexity did it add to the state-synchronization chain?
3. **Forced-stripping projection**: if it had to be deleted and implemented directly with the existing primitives, what would the code structure look like?

The third question is the hardest — it forces a counterpart of "it can be done without this", which is harder to fob off than asking about necessity. A spot-check supplements diff review at the concept layer; it does not replace it (next section). Unreviewed Manager / Wrapper / Context middle layers are the typical catch; exceptions forced by a concrete constraint still pass ([Fractal](Fractal.md) "Evaluating Non-standard Choices").

## Code Review and Modification Habits

### Read the Diff, Not the Whole File

After the AI finishes, read the diff — do not read the whole file from the start. The diff is the shortest expression of what the AI actually did — each changed line has a clear intent, making it an order of magnitude more efficient than reading the full text. git log + diff is the lowest-cost quality gate.

### Distinguish Generation from Modification

Generating new code and modifying existing code are two task types. Modification tasks have a higher error rate, because they require simultaneously understanding the existing context and making a correct change; they call for stricter planning and verification.

## Karpathy's AI Coding Methodology

> Originally a standalone document (2026-06-29); now merged as this chapter.

**Core view**: AI agents have no long-term memory, and code quality depends on the degree of structure humans provide. The only way to counter AI code bloat is minimalist discipline and a strict working loop.

### Document-Driven

Karpathy stresses that AI needs extremely structured context. The project root must contain two Markdown files:

**SYSTEM.md (employee handbook)**: hard constraints for the AI. It covers tech stack choices (e.g. "use only native CSS, not Tailwind"), code style, directory structure, and red lines such as "do not refactor files that were not mentioned without being asked". It is essentially drawing the AI's working boundary — the AI works efficiently inside the boundary, and crossing it causes catastrophic bloat.

**TODO.md (dynamic roadmap)**: the AI's task board. Do not dump requirements all at once; instead break them down into 5-10 micro-steps. Each time a step is completed, the AI checks it off and updates the details of the next step. The real value of this document is not task management but **preventing the context window from being flooded by one-shot requirements** — the accuracy with which an LLM handles 5 clear small tasks is far higher than that for 1 vague large requirement.

**The nature of these documents**: these two files are not "documents"; they are the AI's runtime parameters. SYSTEM.md = constraint function, TODO.md = scheduling queue. Without them, the AI is an intern with no rules and regulations, starting from zero to understand the project in every conversation.

### The Think → Execute → Verify Loop

Karpathy's standard interaction flow has three steps, none of which can be omitted:

**Step one: think first**. Say to the AI: "I want to implement feature X. For now, do not write code; list your modification plan, the files involved, and the potential risks in Chinese." The purpose of this step is not to obtain a perfect plan but to **expose the AI's misunderstandings** — if the plan is wrong, the execution will necessarily be wrong.

**Step two: precise execution**. After reviewing the plan and correcting it, issue the instruction: "Modify according to the plan, change only the relevant lines, and keep the rest of the code and comments absolutely untouched." The key constraint is "change only the relevant lines" — the AI's default behavior is to "optimize along the way" the surrounding code, which is the main source of code bloat.

**Step three: automated verification**. The AI must be made to write automated tests (Unit Test), or to run them through a script. Only when the tests pass is this micro-step considered finished. This step turns the AI's "I say I'm done" into "the system verifies it's done".

**The nature of the loop**: humans are responsible for judgment (Plan), the AI for execution (Code), and the system for verification (Test). The three roles are separated, and any one of them existing alone will fail. Human judgment only = deviations cannot be corrected; AI execution only = bloat cannot be controlled; system verification only = no one knows what should be verified.

### Extreme Minimalism

In writing LLM.c (GPT training hand-written in pure C), Karpathy showed his aversion to modern engineering encapsulation. He recommends:

**Eliminate heavy framework dependencies**: if a feature can be solved with a few lines of native code, never introduce a complex third-party library or framework. The value of a framework lies in abstracting and simplifying complex scenarios, but if the scenario itself is not complex, the framework is pure noise — it increases the number of concepts the AI needs to understand and lowers generation accuracy.

**Keep code flat**: reject esoteric abstraction, matryoshka-style class inheritance, and complex architecture design. The more straightforward and plainly written the code, the higher the accuracy when the AI reads and modifies it. This is not "low-level" — it is a pragmatic adaptation to the AI's cognitive ability. The accuracy with which the AI handles 100 lines of flat code is far higher than that for 30 lines of deeply abstract code.

**Zero tolerance for dead code**: the AI easily generates obsolete code snippets. Once an uncalled function or variable is found, it must be deleted immediately and completely, keeping the context absolutely "clean". Dead code does not merely waste space — it is **noise**, and it will mislead the AI into referring to already-obsolete logic in subsequent modifications.

**The true meaning of minimalism**: it is not "writing less code" but "reducing the number of concepts the AI needs to understand". Every framework, every layer of abstraction, every unused function occupies the AI's limited attention budget. If the budget is spent on noise, it cannot be spent in the right place.

### The Engineer's Own Line of Defense

Karpathy warns: if engineers do not write code for a long time, their "discernment" declines — you will lose the ability to judge whether AI code is good or bad. He recommends:

**Regular off-keyboard blind coding**: set aside a short period each week, completely turn off AI plugins, and hand-write basic data structures, algorithms, or low-level network connections from scratch. The purpose is not output but **maintaining sensitivity to code syntax and low-level logic**. It is like how pilots must fly manually on a regular basis — when autopilot is fine you don't need the skill, but when problems arise you must have it.

**Become a strict code auditor**: do not blindly trust the code the AI gives you. Treat every Code Review as an interview with a junior programmer, pressing the AI: "Why is this function used here?" "What are the complexity and edge conditions of this line of code?" The purpose of these questions is not only to find bugs but to **maintain the depth of your understanding of the code** — if you cannot ask them, it means your discernment is already degenerating.

**The discernment paradox**: the easier the AI is to use, the more easily engineers become lazy; the lazier engineers become, the less able they are to judge the quality of the AI's output; as quality judgment declines, the AI's errors become harder to discover. This is a negative feedback loop. Regularly "going off-keyboard" is the only way to break this loop — not because the AI is not good enough, but because human judgment needs active maintenance.

## To Be Filled

The structure is in place; these chapters wait for enough material:

- Fix flow: root-cause localization for bugs and the steps of collaborating with AI.
- Test organization: which tests are written by hand, which are delegated to AI, and in what order verification runs.
- Context handoff: how implementation specs are passed across sessions and across agents.

## Cross-References

- **[AI Agent Usage Patterns](agent-usage-patterns-en.md)**: cross-task interaction and review habits; this document takes over the code-specific part.
- **[AI Programming Optimism Critique](ai-programming-optimism-critique-en.md)**: the capability boundary of AI coding and the criterion of acceptance signals.
- **[Agent Compound Interest](agent-compound-interest-en.md)**: document-driven is the starting point of compounding — SYSTEM.md and TODO.md are the concrete form of persistence.
- **[LLM Fundamentals](llm-fundamentals-en.md)**: capability boundaries and attention mechanisms of LLMs; Karpathy's methodology fences their statistical-average ability.
- **[Language Selection for LLM-Generated Code](llm-language-selection-en.md)**: generator-side criteria for language choice.
- **[Fractal](Fractal.md)**: charter-level sources for subtraction, one concept one word, removing redundant defense, and evaluating non-standard choices.
