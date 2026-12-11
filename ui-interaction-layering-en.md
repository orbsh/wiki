# Interaction Layering: Read Shape and Write Shape

> **Language:** English (companion) · [中文](ui-interaction-layering.md) (main document)

**The claim: one control should look different when it is being read and when it is being edited.** Conventional design asks the two states to match — the same box is both the display and the edit field — on the grounds that it avoids jumps and looks uniform. The result is a display cluttered with input frames and type labels, and an editor cramped by the display's row height and width: both goals fail. The fault is not execution but the premise, because **display and edit are not symmetric.** Forcing them into one shape spends the large form on the small job, then spends the small space on the large job.

## 1. Where the asymmetry comes from

A control's information needs differ between the two states in a consistent direction: reading is narrower, editing is wider, always.

- A colour: reading needs a swatch and a value; editing needs hue, saturation, lightness and alpha, plus a place to paste a literal. Making them one shape means using a four-dimensional control to do a one-dimensional display.
- A number: reading needs the number; editing needs a slider (continuous, bounded) and a box (exact, typeable).
- Text: reading is a readable line; editing is a cursor, a selection, a line that grows.

The asymmetry has a direction: **the editing side only gets more dimensions, never fewer.** Any design that serves both states with one shape therefore lands either on a display that overflows with complexity or on an editor compressed by the display's space. The cost of one shape is not "less pretty" — it is that neither use is good.

## 2. How to layer

Layer by state, not by control:

- **Read shape**: only the value — a number, a literal, a swatch. No border, no label, no type column. Reading is scanning, and frames are what scanning pays for.
- **Write shape**: appears on entry (hover or click) in the read shape's own position, at the same height, so the page does not move. Extra dimensions expand vertically and float over the rows beneath rather than pushing them down — a list that reflows under the pointer is the most expensive thing you can ask of a person's patience.
- **Pin**: leaving the row does not retract the editor. A field that disappears halfway through typing is worse than no field.
- **Write on change**: no Save button. A form that needs confirmation is a form that can sit there showing a value the browser is not using.

When *not* to layer:

- Controls whose value is their state (a switch, a swatch): their read shape must stay visible, or nobody knows the current state without hovering.
- A set of values meant to be compared: they must be visible at once.
- Dangerous actions: never behind a hover.

Three criteria decide whether a control can be layered: **discoverability** (hidden, can someone still tell it can be changed), **stability** (does revealing move anything), **reachability** (can keyboard and outside integrations get to it — usually the command surface answers this; see §5).

## 3. Emergence at the control level

Emergent design generally means: pages and branches are not enumerated in advance; form is generated from data and state. Control-level layering is the same principle at the smallest scale — **the control is not chosen by whoever wrote the page, it is decided by what the value is.** A bounded number gets a slider, a colour gets a palette, a string gets a text box, a boolean gets a switch.

Two consequences:

- Adding a config key does not require designing a UI. The key enters the table and the page grows its row and its control, because the key's shape was already part of what the key is.
- One page's controls diverge on their own with the data: thirty config rows come out as fourteen sliders, nine palettes and five text boxes, with none of that arranged by hand.

The second consequence carries a trade-off: **the control's type must not be shown separately.** A type column is for implementers; users read the control itself. A text box already says "this is text" — adding `str` is redundant. A swatch and sliders already say "this is a colour" — adding `color` is an admission that the control failed to say it.

## 4. Why it matters more now

Two ratios are growing at once:

- **Per-item complexity**: a modern setting is no longer an on/off. It is "four colour channels plus a pasteable literal" or "a quantity with a unit, a range and a step". The editing side inflates while one-shape design still has to fit it into a single line's width.
- **Read-to-write ratio**: settings are read far more often than changed — configured once, then read on every open. That ratio multiplies the cost of the read shape, while the depth of the write shape is paid for only in the rare moments it is used. Which is why **the write shape can safely be made deep**: its cost is amortised by how seldom it appears.

Conventional design was not always wrong: with few settings and simple controls, one shape overflowed very little, and the predictability of uniformity was worth more. The principle does not flip because of taste — it flips because **complexity crossed the point where uniformity stops paying**, and modern applications have crossed it.

## 5. Interaction dimensions

One capability, three ways in, by audience — rather than one layer's shape trying to serve them all:

- **Pointer (beginner)**: hover to open, click to pin, drag the slider. Zero learning cost, the default path.
- **Keyboard (advanced)**: shortcuts for high-frequency actions such as switching panes; bindings never fire while an input has focus.
- **Command surface (integration)**: verbs are the API. Scripts, extensions and other agents call them directly, without the interface.

The existence of the last two is what makes layering legitimate: **hiding the edit shape costs no reachability, because advanced and external users were never operating at that layer.** The converse is the real condition for "a display must be full of controls": an interface whose only entry point is the pointer has no standing to hide anything.

In one line: **hiding the edit shape is legitimate only when the same action has a scriptable equivalent.** The panel and the command line must be two entrances to one command surface, not two implementations — two implementations diverge, and after they diverge the hiding becomes a defect.

## 6. Instances

- **fluxen's colour field**: at rest, a swatch and a literal; on entry, a panel with H/S/L/A sliders and a literal input. Reading takes a capsule's width, editing takes a float.
- **mudra's setting page** (`~/world/mudra`, panel `setting.rs`): twenty-eight config rows whose read shape is `name = value`; hover swaps in the control (slider plus number, text box, switch), clicking the name pins it; a colour row keeps its swatch and literal visible and floats a panel whose first line is a pasteable CSS literal. A changed value is a saved value; there is no Save.
- **Recorded failure**: the same page's first version spread every control out, added a type column and put a Save at the bottom. The read state looked like a form (frames ate the density) and the write state had no room (slider and number box crammed into a fixed row height): both goals lost at once. That is one shape for two states, demonstrated.

## 7. Costs and boundaries

- On **touch and pointerless devices** hover does not exist: a click path is mandatory, or that layer belongs to the command surface.
- **Hiding needs teaching**: a first-time user does not know the row is editable. Cursor shape, a faint affordance in the value, and a grey line of help; "they will try it" is not a plan.
- **Long values truncate in the read shape**: a truncated read is a defect, not restraint — a hover title or a click-to-expand is required to read it whole.
- **Not for tabular comparison**: data read column-wise (rankings, P&L, time series) belongs in a table, with editing on its own page. Flattening it into "one value per row, hover to edit" is the same failure in a different costume.

## Cross references

- [Flex UI](flex-ui-en.md): UI as data, components driven by events — the framework layer. This document is about one control's two states: the same idea at a different scale (form decided by data, not arranged by hand).
- [Flex UI CSS](flex-ui-css-en.md): variables as protocol; the visual half of a control's shape lives on the style side.