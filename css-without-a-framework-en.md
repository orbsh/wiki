# What a Framework Does, CSS Already Does

> **Languages:** English · [中文](css-without-a-framework.md)
>
> Flex UI's styling layer: composition, zero build, no preprocessor, no CSS framework.

## Positioning

This styling layer has two implementations: Flex UI's style repository (codename `ydncf`, "You Don't Need a CSS Framework") and the stylesheet the fluxen renderer ships, `core.css`. Both answer the same question — how a server-driven UI gets a complete, static, host-configurable style layer with no build step and no CSS framework.

The position is not "Tailwind is bad". Tailwind is a good tool for a front-end team that writes pages by hand. What follows records why the renderer ships its own stylesheet, and why that stylesheet looks the way it does. `core.css` is not a smaller Tailwind: it answers a different question.

It shares its origin with Flex UI's rendering architecture: a closed component set and deterministic rendering, with styling that is likewise deterministic and composed rather than a pile of global classes per component. The philosophy matches the component layer — fix creative decisions into a finite, composable vocabulary instead of reinventing them per page.

## Composition is the principle

`core.css` has no `.card`. A card is `.box` with `.is-card` — the surface and its border — and its layout, spacing and emphasis are further classes on their own axes: `.flex`, `.grid`, `.tiles` for structure; `gap-*` and `pad-*` for space; `.is-shadow` for elevation; `.tone-*` and `.accent` for colour; `.is-*` for state. Each class is one property and one value; none of them carries a look the others have to defeat.

Composition is the contract, not a convenience. A host that wants squarer cards replaces `--round` and the composition still holds; a page that wants no shadow omits `.is-shadow` and nothing else moves; a utility never has to beat a component bundle, because there is no bundle — it adds a trait and the layer order does the rest.

Modern CSS is what makes a composed vocabulary safe. Native nesting scopes a trait to the container that gives it meaning: the six flex knobs (`ac`, `ai`, `as`, `jc`, `ji`, `js`) and the direction subclasses (`col`, `rev`, `wrap`) are written inside `:where(.flex)`, so they take effect only when the container is a flex container; `.grid` comes after `.flex`, so a container carrying both reads as a grid. A class that means nothing on its own is not a mistake — its meaning is the container it is nested in, not a rule the page has to remember.

That is also why the utility names are suffix-shaped rather than semantic: `gap-md` is only a gap, `pad-md` is only padding, `text-md` is only a font size. One prefix per dimension, so two classes read as one statement instead of a guess.

## Variables are the medium between traits

`ydncf` organises styling into orthogonal trait classes that pass values through variables and compose on the markup. Colour classes and visual classes are orthogonal:

```css
.border { border: var(--border); }

.accent {
  &.txt      { color: var(--accent); }
  &.border   { --border-color: var(--accent); }  /* overwrite the variable */
  &.shadow   { --shadow-color: var(--accent); }
  &.highlight { &:hover { background-color: var(--accent); } }
}
```

`.accent.border` is not two independent rules piling up: `.accent` overwrites `--border-color` through nesting, and `.border` consumes it via `border: var(--border)`. Variables are the medium between traits — colour classes write them, visual classes read them. The colour axis (accent/primary/secondary/warn/error) times the visual axis (txt/border/shadow/highlight) is a two-dimensional orthogonal space, composable in any combination.

Tokens are defined once at `:root`: `--fg`, `--bg`, `--round`, `--accent`, `--primary`, `--border-color`; the border is itself composed (`--border: var(--border-width) var(--border-style) var(--border-color)`). Colours are oklch (perceptually uniform) and use relative colour syntax to derive translucent variants from one base:

```css
box-shadow: 0 0 0 var(--focus-width) oklch(from var(--shadow-color) l c h / calc(alpha - .2));
```

## Zero build is a requirement

Tailwind's vocabulary is produced by a preprocessor: the build scans template strings and emits the classes it finds. A renderer whose layout arrives over the wire has no template to scan: a combination the build never saw is a class that does not exist, and the page renders as if the rule had never been written.

`core.css` is one static file. The browser loads it; no Node, no PostCSS, no pipeline sits between the protocol and the pixels. Nothing is generated per deployment, so nothing can be missing from it.

## Modern CSS is the precondition

Zero build is only possible because the browser absorbed the jobs a build step and a runtime script used to do. Every feature below is here for one reason: to derive a value at runtime from a single source, instead of enumerating it at build time.

Custom properties are the theming mechanism. A token is defined once and read everywhere; a preprocessor variable is substituted at build time, so a host could not override it afterwards. The thirteen knobs work because of this, not in spite of it.

`color-mix()` and `oklch(from …)` derive the rest from them: surfaces, the hover wash, shadows and focus rings are computed, not listed. A skin is a few values, not a palette.

`@property` gives the tokens that need one a type, so a bad value fails at the definition instead of propagating down the tree.

Geometry that a page would otherwise measure in JavaScript is now declarative: `subgrid` lends one track list to a header and its rows, `aspect-ratio` keeps a swatch square, `100dvh` keeps the shell at the real viewport height when a mobile toolbar appears, and `max()` and `minmax()` size the focus ring and the tile tracks.

Where engines still differ, the difference is declared rather than detected: `scrollbar-color` and `scrollbar-width` are the standard form, and an `@supports not selector(::-webkit-scrollbar)` block carries the WebKit form — one intent, two spellings, no feature-detection script.

The common thread: variables, nesting, colour functions, theme pairs — each was a preprocessor's job and is now the platform's, at the cascade level where a host can override it. Every feature the platform added is meant to be used directly; a preprocessor today is paying a build step for work the browser already does.

That is the sharpest way to state the position. A framework that still needs a preprocessor is not evidence that CSS is insufficient — CSS grew the feature. It is evidence that the framework has not moved off its workaround; and where the workaround was never needed, it is the chooser's failure too. The failure is never CSS's.

## Thirteen knobs, not a palette

Tailwind's freedom is the product: hundreds of scales, a colour for every step. For a whitelabel host that freedom is a liability — taking over the skin means overriding a vocabulary rather than a variable, and the result drifts from the original instead of replacing it.

`core.css` exposes thirteen options in `@layer options`: `--primary`, `--secondary`, `--accent`, `--warn`, `--error`, `--disabled`, `--font-family`, `--font-size`, `--round`, `--input-round`, `--border-width`, `--border-style`, `--focus-width`. Everything else is derived from them: surfaces, the hover wash, borders and shadows are computed with `oklch()` and `color-mix()`. A host overrides a handful of values and the rest follows; it never chooses a colour per component.

The knobs are also a runtime API, not a build-time theme. A custom property can be written by script, so a host's settings page changes `--primary` while the page is running and every derived surface follows on the next frame — no rebuild, and the choice can be per device. A theme compiled into CSS can only change by rebuilding it.

## Dark mode is a token property, not a second class

In Tailwind, dark mode is a variant: every declaration gets its `dark:` twin, and the protocol has to carry colour decisions it has no business knowing.

Here `color-scheme: light dark` and `light-dark()` make each token a pair at the definition; `@media (prefers-color-scheme: dark)` switches only the base `--fg`/`--bg`, and every other token derives from those two. Components name roles (`.box`, `.text.muted`, `.is-shadow`) and the browser flips them. No class per theme, and no colour is ever stated at the page level.

## Layer order ends the specificity war

Six layers, declared before the imports because order is decided by first appearance: `options` < `tokens` < `reset` < `components` < `utilities` < `custom`. A higher layer beats a lower one regardless of selector weight, so a utility needs no `!important` and no pile-up of classes to win.

Components are wrapped in `:where()`, so their specificity starts at zero. A host's `custom.css` overrides a component with a plain selector; it does not have to out-specify it.

## Components, not pixels

Tailwind has no components. A tree with guide lines, a stepper, a switch, a numeric interval selector — each is dozens of nested elements and tool classes, written again by every team that needs one.

The primitives here are the protocol's nouns. `.tree` draws its guides from `--depth`, `.stepper`, `.switch` and `.interval` are controls with structure, and `.tiles.cols` uses CSS subgrid: one track list declared once, so a header and every row line up without JavaScript measuring anything.

## Spacing belongs to the container, not the row

A container pads itself equally on all four sides: `.box` is `0.5rem`, a card is `--card-pad`. A row pads vertically only — `.tree-row` is `padding-block: 3px`, table cells are `padding: 0.4em 0` — because the horizontal side is the container's and the parent's business. A row that carries its own horizontal padding repeats the container's decision once per row: change the container's edge and every row has to follow, and each nesting level adds another number that has to agree. Indentation belongs to structure — `.tree` uses an empty spacer of width `--depth × --tree-indent` — not to a row's own margin.

Margins are not for placing things. The space between siblings is the parent's `gap`, the space around content is the container's own `padding`, and `margin` is left to the prose flow (between paragraphs) — it does not appear in components. Layout goes straight through flex and grid as well: an extra container whose only job is spacing or alignment buys one more set of edges to maintain, where one declaration would do. "Container" here means a container in the semantic sense — a region, a list, a card, a column — not any CSS box. Controls and prose are out of scope: a control centres its content with its own padding, and the space between paragraphs is the flow's own rhythm. Those are typographic escapes and need no four-sided numbers, as long as they are not doing a container's job. Exceptions carry their reason — `.fg-host` zeroes its padding because the canvas measures its geometry against that box.

## Types where a bad value would otherwise leak

An unregistered custom property accepts anything: `--depth: hgih` inherits as a string, `calc()` returns nonsense, `--leave-ms: 350` never transitions, and nothing complains.

`@property` registers the typed singletons here — two `<integer>`, one `<time>`, one `<color>`, four `<length>`. A bad value is rejected at computed-value time and falls back to the initial value at the definition, instead of propagating down the tree meaning something else.

## Relation to Flex UI

Both layers are "closed vocabulary plus determinism": Brick is a closed set of components, this layer a closed set of traits and knobs. Neither lets you extend without limit; finite composition covers most pages.

Styling is taken away from the producer: consistent with Flex UI's rule that AI and business code own content and structure while the framework owns the look, the same class combination always renders the same way and never drifts.

No preprocessor: native nesting and custom properties replace Sass/Less/PostCSS and remove a build step. That is what lets the style layer live in its own repository (`~/world/ydncf`) and be referenced by Flex UI and the renderer.

## When Tailwind is the right answer

| Situation | Tailwind | This approach |
|---|---|---|
| static pages, a design handed over as pixels, a team that owns the markup | the right tool | out of place |
| server-driven UI, zero build, whitelabel hosts | heavy, and it needs a preprocessor | what it was built for |

In one sentence: Tailwind is a brush for drawing a page; `core.css` is a typesetting engine for rendering a protocol.

## Cross references

- **[flex-ui-en.md](flex-ui-en.md)**: the Flex UI framework; this document is its styling layer.
- **[projects/fluxora-architecture-en.md](projects/fluxora-architecture-en.md)**: where the CSS approach was born ("CSS Strategy": variables/nesting/@layer, trait composition, no preprocessor).
- Implementations: `~/world/ydncf` (standalone, evolves on its own); the renderer's stylesheet lives in `~/world/fluxen`.