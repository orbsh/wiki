# The Novice Assumption: Build Shallow, Lose the Users You Earned

> **Languages:** [English](novice-assumption-en.md) (companion) · [中文](novice-assumption.md) (primary)
> Created 2026-12-14
> **Core thesis:** Modern products carry an unwritten default — make the interface simple enough for anyone, so it covers the largest population of low-skill users; the opposite is just as common, where a complex feature set collapses into hundreds of menu items. Both leave out the same thing: the depth of the operation space. A user does not stay a novice, and software built only for novices loses them as they mature. When the choice is forced, serve the advanced user, because the novice's gain is one-off while depth accumulates; but the first answer is layering, and either-or is only the fallback when layering fails.

## I. The Shape of the Assumption

Contemporary product design carries an unwritten default: make the interface simple enough for anyone, so it covers the largest population of low-skill users. It has an equally common opposite — once the feature set grows complex, the design gives up and spreads the capability across hundreds of menu items. The two look opposite; both leave out the same thing: the depth of the operation space.

Depth is not feature count. It is the same task done faster, more precisely, and more composably, with that ability accumulating through use. The test is direct: the efficiency difference between the hundredth use and the first. Idiot-proofing flattens depth down to the first step; menu-stacking scatters it into unrelated entries. Both stand still at the hundredth use.

## II. Why It Became the Default

The default is not laziness; it is a product of metrics and review structure.

- Metrics sample only the first steps: acquisition cost, day-one retention, first conversion all live inside the learning period. Proficiency shows up at the Nth use, and nobody scores it.
- Reviews address the broadest audience: "would my mother understand this" is the strongest veto, while "will he find it slow in three months" has no representative.
- Averaging reinforces itself: when every competitor does it, users are trained to expect exactly this; A/B tests find the optimum inside the current paradigm, never outside it.
- AI accelerates it: generative tools output the centre of the distribution, interface proposals included. Using them for design turns averaging from human conservatism into a system default.

## III. The Cost

- One-off gain, accumulating loss: the novice saves the hours before learning; the practiced user loses operating time every day, multiplied by usage.
- Mature users leave: not because they resent ease, but because nothing holds their shortcuts, macros, scripts, and compositions. Moving to a tool that can carry depth becomes a matter of time.
- The ceiling is set by the first cohort: the more you serve everyone, the more you stay at the "everyone can use it" layer.
- Deleting the expert layer is irreversible: depth is not a feature added later; it is decided by data structures (commands, state, composability). A "pro mode" bolted on later is usually a second interface, and two implementations diverge — the pro one rots first.

## IV. What the Counterexamples Share

Vim, Rust, and NixOS are often cited as "hard but successful". What they share is not difficulty; it is the premise that users learn.

- Learning cost treated as investment: the threshold sits at the entrance, and after it every step is faster; the tool does not remind you of incompetence at every action.
- Control handed back: command surfaces, scripts, declarative configuration — users grow their own workflows.
- Composability: few orthogonal verbs, and the number of combinations far exceeds the number of features.
- Switching cost comes from capability, not lock-in: such tools live for decades because leaving means dropping what has grown into your hands.

Calibration: harder is not better. The threshold should come from the number of concepts (modes, verbs, text objects), not from operating noise. Hard to understand, not hard to endure.

## V. The Criterion: Who Is Being Served

Ask first whether the same user will become proficient with this product.

- One-off, low-frequency, irreversible: ride-hailing, tax filing, OS installation, payment. Learners never become proficient; optimise first success and error prevention.
- Public infrastructure and accessibility: coverage first; the threshold is itself the feature.
- High-frequency, long-term, creative, professional: design for depth. Users will spend thousands of hours here.

The either-or arises when layering fails: the novice's gain is one-off, the practiced user's gain accumulates, and long-term survival rests on the latter. Vim is the cleanest sample — a steep entry curve, and people who have used it for a decade and stayed.

But the first answer is not either-or; it is layering: one piece of software gives novices the read form and practiced users the write form and the command surface. When layering holds, there is no trade-off to make; the precondition for hiding depth is that the same action has a scriptable equivalent.

## VI. Two Ends of Boredom: Beginner's Mind and Depth

Boredom is not a user defect; it is the necessary result of insufficient depth in the experience. The same intensity repeated yields a diminishing response — the same mechanism the later section on AI and content finds at the limit of content.

Zen Mind, Beginner's Mind puts the solution on the demand side. Shunryu Suzuki: in the beginner's mind there are many possibilities, in the expert's there are few; so recover the beginner's mind, feel it as a beginner, take every time as the first. The solution is real, but it runs on practice and will; it does not scale, and the user cannot be asked to do the product's work.

A design is designed, so there is a second solution on the supply side: add depth to the same thing. The user grows an inch, the tool gives an inch — novelty no longer depends on the user recalling a beginner's mind but on the product keeping up with their growth.

This connects to the criterion above: serving the advanced user is not abandoning the novice; it is making sure the product can grow with its users. A product that does not grow watches its users grow out of it.

Adding depth is not adding features. Depth enlarges the composition space of the same verb — orthogonal dimensions, composable results, a longer learning curve; stacking entries only spreads the same layer wider. The test: does the new depth let an existing user grow a new way to play, rather than give a new user one more path to learn?

## VII. The Same Assumption Elsewhere

### Interface

Mainstream practice: one shape for both states, stacked menus, editing power hidden in dialogs. Display and editing are not symmetric — the read form needs only the value, the write form needs the dimensions, and the command surface restores reachability. The control-scale version is in [Interaction Layering](ui-interaction-layering-en.md).

### Games

The designer's version: "players cannot learn curve lofting or boolean modelling, so give them blueprint placement and block stacking." Tears of the Kingdom's Ultrahand is the counterexample — complex spatial assembly can be handed to a mass audience as long as every step's consequence is immediately visible.

The hard part is not the threshold but the legibility of the verb: grab-and-stick produces physical feedback, draw-path-and-set-section produces only a geometric preview in between. Players are not incapable of learning CAD; they cannot see what each step means in the game.

Games are also where this choice monetises most easily: creativity is visible to players, and the feedback loop is measured in hours rather than procurement cycles. Building-mechanic design is in [Game Design Logic](game-design-logic.md).

### AI and Content

A model fits "what can be written down plus the preferences of a few annotators": narrow variance, and no direction. Temperature widens variance, not direction — random oddities are noise, not outliers.

Imagination is not the divide. At the level of recombination, AI is faster and broader than any individual, and "anything you can think of, it can think of" mostly holds; the difference is which one it picks, and its output lands near the centre of the distribution.

Breakthroughs are, at the moment they appear, always held by a minority. Once they become the majority they are no longer breakthroughs: the premium disappears, while the risk has already been paid by the first few.

AI does not know what "new" is. New is a departure from the present, which requires knowing what this audience is already tired of; the model has a corpus, not the present boredom.

Consumer content has a limit. Novelty-seeking is the same diminishing response from section VI, and once it reaches content there is only one move left — raise the dose. Short drama industrialises emotional response and sustains it by escalating; the threshold rises and returns diminish — averaged content is not unsellable, it must keep escalating.

The human position is not "more imaginative" but able to choose, commit, and bear the consequence. Why choice has no gradient is in [AI Programming Optimism: A Critique](ai-programming-optimism-critique-en.md).

## VIII. What Not to Do

- Do not chase zero learning: learning cost can be moved earlier and layered, never eliminated. Products that claim to eliminate it have pushed the cost into the proficiency phase.
- Do not chase feature parity: parity means competing on the opponent's home ground; depth is not feature count.
- Do not stack menus: spreading capability into entries is not depth, it is the absence of structure.
- Do not build a "pro mode" for novices: two interfaces, two implementations, and the pro one rots first after the divergence.

## Cross References

- [Interaction Layering](ui-interaction-layering-en.md): how read and write coexist inside a control — the control-scale implementation of this document's product-level criterion.
- [Game Design Logic](game-design-logic.md): how building verbs connect to load-bearing and material cost — this document only gives the threshold and legibility criterion.
- [AI Programming Optimism: A Critique](ai-programming-optimism-critique-en.md): why "selection" has no gradient and why value sits in the tail — the machine-side argument.

## Revisions

- 2026-12-14: created. Material from a conversation about UI interaction, game building mechanics, and AI statistical averaging; the "novice assumption" subsection previously in Interaction Layering §8 is now reduced to a pointer.
- 2026-12-14: added the two ends of boredom — beginner's mind solves it on the demand side, depth on the supply side.
