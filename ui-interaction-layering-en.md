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

Layer by state, not by control. Two reasons, one about width and one about scope:

- **Asymmetry**: the read shape needs less width than the write shape (§1). So the read state shows the value and only the write state shows the dimensions.
- **Locality**: one edit touches one component. So an expansion opens on the component being touched, not on every component at once.

Showing every expansion costs two things, and usually only one of them is named: visually it is chaos (a dozen sliders on screen at the same time), and logically it is wrong — the user wants to change **one value** and the interface answers "you can change everything". A mismatch between what is offered and what is meant is harder to fix than crowding, because it is a false claim about capability while crowding is merely hard to read.

- **Read shape**: only the value — a number, a literal, a swatch. No border, no label, no type column. Reading is scanning, and frames are what scanning pays for.
- **Write shape**: appears on entry (hover or click) and never moves what the read shape already occupies (§3). A part that needs room expands beside the value — the slider grows to the right of the number; a part that replaces expands in place — double-clicking the number swaps in a box at the same left edge and font, gaining only an underline. Extra dimensions expand vertically and float over the rows beneath rather than pushing them down: a list that reflows under the pointer is the most expensive thing you can ask of a person's patience.
- **Pin**: leaving the row does not retract the editor. A field that disappears halfway through typing is worse than no field.
- **State and readout agree**: as the pointer moves across the candidates the state that is about to be chosen changes, so the readout has to change with it — otherwise the screen states two facts at once and the reader has to pick which one to believe. (This is not the "both states look the same" that the opening argues against: that was read shape and write shape wearing one form; this is one state having two accounts of itself.)
- **Eliminate zero-information entities**: if a place on screen holds what "state is zero" necessarily produces, that area informs nothing and should carry something else. On first use the previous rating is always 0, so it is not a reference, it is empty. Together with the rule above this settles which value the readout reports: agreement only asks the readout to move with the state — "the value about to be given" and "the value held" are both self-consistent — and this rule decides between them.
- **Write on change**: no Save button. A form that needs confirmation is a form that can sit there showing a value the browser is not using.

When *not* to layer:

- Controls whose value is their state (a switch, a swatch): their read shape must stay visible, or nobody knows the current state without hovering.
- A set of values meant to be compared: they must be visible at once.
- Dangerous actions: never behind a hover.

Three criteria decide whether a control can be layered: **discoverability** (hidden, can someone still tell it can be changed), **stability** (does revealing move what was already there — §3), **reachability** (can keyboard and outside integrations get to it — usually the command surface answers this; see §8).

### Touch: a gesture instead of hover

Touch has no hover, so the act of entering the write shape needs another representation — the way in changes, the layering does not. **Press and hold** stands in for hover:

- A finger down opens the input surface; sliding without lifting is the input; lifting commits. On a pointer device, hovering has already expressed "I mean this row", so write-on-change is safe. On touch, a press is the beginning of an action, not an intention, and acting on it immediately is dangerous — so the drag is a preview and the release is the commit. Not an inconsistency: the two devices have different **granularity of confirmation**, and a finger needs an explicit end.
- One-dimensional values (a number): pressing anywhere on the row raises a slider; dragging horizontally sets the value. No need to hit a track a few pixels wide — where the finger lands is the origin. That is the large target touch gives for free; a pointer device has to hit the control because hover already narrowed the target from "the row" to "the control".
- Multi-dimensional values (a colour): drag vertically to choose the dimension (H/S/L/A) and horizontally to set its value. The criterion is the **number of dimensions**: when they would take half the screen stacked, fold them into a two-dimensional gesture; with two or three, one-dimensional dragging plus an explicit switch is clearer, because "up/down means switch dimension" costs a lesson of its own.
- **Occlusion is a constraint touch has and a pointer does not**: the float must avoid the touch point and expand **above** it. A finger covers what is below the contact, and that area is not sensed either (the sensor and the display share a layer, so a covered region cannot read a second finger's motion). Expending below the touch hands the readout and the slider to a place the user can neither see nor feel. Leave a short gap as well, or the readout sits under the fingertip.
- Gestures collide with scrolling: the list scrolls, and "press, then drag" begins exactly like "press, then flick". A hold threshold (about a quarter second before the gesture takes over) or locking the row on press is required, or a scroll attempt edits a value.
- Touch has no hover preview, so the read shape has to say it is interactive more plainly (an underline on the value, a small mark at the row's end); otherwise "you have to press to find out" is a cost charged on every value.

The gesture and the pointer scheme are one principle shaped for two devices, not two designs: the read shape is the same, the write shape is the same (slider, palette, box), and only *how you enter* and *when it commits* follow the device.

## 3. Interface stability: an expansion must not move what was there

**When a state appears, the previous state has to stay put.** Entering the edit shape is an addition, not a re-layout: the new part grows right, down or outward, and nothing that already existed moves a single pixel.

- Good case (fluxen's colour field): the header does not move when the panel opens — the swatch and the literal stay where they were and the panel unfolds below. Someone is looking at the swatch to judge the colour; the swatch moving voids that judgement.
- Failure case (the same page before this rule): hovering raised a slider and the number jumped from the left edge to the right, because it had been placed inside an "slider left, number right" edit row. The number was already there; moving it makes the reader find it again. The current shape keeps the number where it was and grows the slider to its right.
- The rule has three layers:
  1. **Position and size do not change**: the original element keeps its left / top / width / height exactly; a new control neither takes its place nor pushes it.
  2. **Appearance may change**: border, background, shadow, highlight colour. Double-clicking a tag to edit it keeps the frame and the glyphs in place while the border and background colours change — that is where stability ends and "nothing may change" begins.
  3. **Hidden is not moved**: when an input replaces the read value, keep the value's space (`visibility: hidden`) rather than removing it from layout (`display: none`), or everything after it shifts left or up.
- Why it matters: what stability protects is **attention**. Locating a value by saccade costs more than reading it, and a moved element voids the scan that was just done. The more often states change (hover, focus, expand, error), the more this costs.
- Relation to layering: layering answers "what appears, and when"; stability answers "what happens to what was already there". They are independent — a control that does not layer at all (a tag's double-click editing) is bound by this one just the same.
- It is testable: take `getBoundingClientRect()` before and after the transition; the original element's left/top/width/height must match item by item. An assertion, not a feeling.

## 4. Emergence is layering, at the control scale

Emergence is not a second principle standing beside layering — **it is layering**: layering answers "when does an expansion appear", emergence answers "what does it look like and who decides". Together they are one rule: form follows state, state comes from the data, and no page arranges it in advance.

At the control level: **the control is not chosen by whoever wrote the page, it is decided by what the value is.** A bounded number gets a slider, a colour gets a palette, a string gets a text box, a boolean gets a switch.

Two consequences:

- Adding a config key does not require designing a UI. The key enters the table and the page grows its row and its control, because the key's shape was already part of what the key is.
- One page's controls diverge on their own with the data: thirty config rows come out as fourteen sliders, nine palettes and five text boxes, with none of that arranged by hand.

The second consequence carries a trade-off: **the control's type must not be shown separately.** A type column is for implementers; users read the control itself. A text box already says "this is text" — adding `str` is redundant. A swatch and sliders already say "this is a colour" — adding `color` is an admission that the control failed to say it.

## 5. Composability

A control does not stand alone: it sits in a container, next to other entities, and it is itself combined into larger controls. This layer governs size and overflow, and size and overflow decide whether the layering above survives — one control that takes a row's width hands back all the density layering saved.

- **Dynamic-size entities should expand**: containers, text, images — their content grows with the space, so withholding space means waste or truncation. An image that expands must keep its aspect ratio, or "filling the space" becomes distortion.
- **Fixed-size components do not expand; they shrink within a range**: a number slider, a switch, a stepper carries a fixed amount of information. More space shows nothing more and only pushes its neighbours out. Each has a natural width, and shrinks to a floor when the container narrows.
- **Overflow belongs to the container, not the content**: when it does not fit, the answer is for the container to absorb it (scroll, wrap, truncate plus a hint), not for every entity to shrink a little. Solving overflow at the entity level spreads the container's shortage across every control, and in the end none of them reads well.
- **Composition is the next scale**: parts of the same kind combine into a new control, and the result is stronger than a stack.
  - Putting the value on the slider's own track (fluxen's colour field): more information in the same area — one track carries both "where it is" and "what it is".
  - Several sliders compose into a palette: four one-dimensional controls plus a swatch become a multi-dimensional input. Composition is not side-by-side placement; it is wiring their read and write faces into one chain — any channel's change writes the same value, and any reader sees the same result.

One line: **a control deserves more space only if its content grows with that space.** If it does, expand; if not, fix the size and let it shrink when needed. mudra's setting page filling the row with a number slider was the counter-example: the slider's content does not grow with its track, so the extra space only pushed the value away and made fine adjustment harder to hit.

## 6. Aggregation: the expansion must include its trigger

When an expansion appears, the region that triggered it belongs inside the region that can be operated. The test is hard: **draw the path from the trigger to the expansion; every pixel along it must belong to one of the two.**

- **Menus connect**: a menu exists to be clicked, so the pointer's path necessarily passes through the trigger item. The menu must therefore be attached to it, or at least the strip between them must belong to one side. A few detached pixels belong to neither: the pointer entering that strip fires the trigger's leave event, and the menu is gone before the hand arrives.
- **Tooltips separate**: the hint is drawn apart from its trigger, and both reasons hold. It has nothing to operate, so nobody needs to move the pointer into it; and if it were attached, "the pointer moved into the hint" would have no defined meaning — should it stay, what does a click on it do, is leaving it leaving? **Things you operate connect; things you only read separate.**
- Not aggregating costs two things: the target is unclear (you cannot see which item this edit is about, and visual continuity is the target indication), and the operation is unreliable (the physical path above).
- Two ways to fix it: remove the gap and draw the separation with a border and a shadow (it takes no room), or give the expansion a transparent bridge (a `::before` hovering over the distance) so the visual gap survives and the hit area stays continuous.
- Instances: mudra's colour panel had `margin-top: 2px` and the pointer moving down from the swatch landed on the next row for that pixel, closing the panel; the header filter pill's menu used `top: calc(var(--cap-h) + 4px)`, and inside those 4px the pointer had already left the wrapper — the menu was gone by y=25 (pill bottom 22, menu top 28). The first lost its gap and separates with border and shadow; the second gained a 5px transparent bridge. Stepping the pointer one pixel at a time, both now go from trigger into expansion without breaking.
- It is testable: sample `elementFromPoint` along the path, or move the pointer a pixel at a time and assert the expansion is still there.

## 7. Why it matters more now

Two ratios are growing at once:

- **Per-item complexity**: a modern setting is no longer an on/off. It is "four colour channels plus a pasteable literal" or "a quantity with a unit, a range and a step". The editing side inflates while one-shape design still has to fit it into a single line's width.
- **Read-to-write ratio**: settings are read far more often than changed — configured once, then read on every open. That ratio multiplies the cost of the read shape, while the depth of the write shape is paid for only in the rare moments it is used. Which is why **the write shape can safely be made deep**: its cost is amortised by how seldom it appears.

Conventional design was not always wrong: with few settings and simple controls, one shape overflowed very little, and the predictability of uniformity was worth more. The principle does not flip because of taste — it flips because **complexity crossed the point where uniformity stops paying**, and modern applications have crossed it.

## 8. Interaction dimensions

One capability, three ways in, by audience — rather than one layer's shape trying to serve them all:

- **Pointer (beginner)**: hover to open, click to pin, drag the slider. Zero learning cost, the default path.
- **Keyboard (advanced)**: shortcuts for high-frequency actions such as switching panes; bindings never fire while an input has focus.
- **Command surface (integration)**: verbs are the API. Scripts, extensions and other agents call them directly, without the interface.

The existence of the last two is what makes layering legitimate: **hiding the edit shape costs no reachability, because advanced and external users were never operating at that layer.** The converse is the real condition for "a display must be full of controls": an interface whose only entry point is the pointer has no standing to hide anything.

In one line: **hiding the edit shape is legitimate only when the same action has a scriptable equivalent.** The panel and the command line must be two entrances to one command surface, not two implementations — two implementations diverge, and after they diverge the hiding becomes a defect.

### The Novice Assumption

The default of idiot-proofing and what it leaves out — the depth of the operation space — is developed in [The Novice Assumption](novice-assumption-en.md). Only the relation to this document stays here: layering is how novices and practiced users coexist, and the either-or applies only when layering fails; the criterion itself (serve the advanced user), and its forms in games, AI and content, belong to that document.

## 9. Instances

- **fluxen's colour field**: at rest, a swatch and a literal; on entry, a panel with H/S/L/A sliders and a literal input. Reading takes a capsule's width, editing takes a float; the four sliders are themselves a composed control (§5).
- **mudra's setting page** (`~/world/mudra`, panel `setting.rs`): twenty-eight config rows whose read shape is `name = value`; hovering raises a slider at a fixed width to the right of the number (the number does not move), a double-click swaps the number for an in-place box of the same font, and clicking the name pins the row; a colour row keeps its swatch and literal visible and floats a panel whose first line is a pasteable CSS literal. The colour is OKLCH plus alpha (L/C/H/A), and each slider's track is painted with that channel's own ramp — "where it is" and "what it would become" occupy the same pixels, which is this document's §5 rule at its smallest. A changed value is a saved value; there is no Save.
- **The ladder (fluxen's picker, mudra's rank)**: the read shape is one number, the write shape a column of rungs. As the pointer stands on a rung the capsule carrying the value follows it, and lit count and digit come from one function, so they cannot say 3 in one place and 5 in another. It reports the rung **about to be given**, not the one held: a person scores the thing itself rather than adjusting a previous score, and most people score once — on that first pass "the previous score" is always 0, an area carrying nothing. The digit duplicates the lit rungs almost always (seeing them beats reading them), but at a hundred candidates the eye cannot count rungs, and then the number starts earning its place. reflux declares the control on `/controls`, and `tools/gate_interval.py` measures it in a real Chromium: hovering the fifth rung reads 5, the first reads 1, leaving the ladder brings back the stored 3, and pressing the rung already held clears it.
- **Breath of the Wild's stamina wheel**: it appears only for actions that spend stamina — running, climbing, swimming, drawing a bow — and not while standing, walking or talking. A scarce resource looks like something that should always be visible, but when nothing is spending it the wheel informs no decision, so its presence is not a harmless reminder but noise; worse, it dilutes the signal — the wheel appearing no longer means "something is costing you right now". The same rule outside software: the cost happens locally, so the interface appears locally.
- **Recorded failure**: the same page's first version spread every control out, added a type column and put a Save at the bottom. The read state looked like a form (frames ate the density) and the write state had no room (slider and number box crammed into a fixed row height): both goals lost at once. That is one shape for two states, demonstrated. The same page later gave the slider the whole row — the same mistake in a different place: a fixed-size control used as a dynamic one.

## 10. Costs and boundaries

- **Touch** has no hover: the write shape is entered by a press gesture instead (§2, "Touch: a gesture instead of hover"). Devices with neither a pointer nor touch (a remote, a keyboard-only terminal) are left with the command surface alone.
- **Hiding needs teaching**: a first-time user does not know the row is editable. Cursor shape, a faint affordance in the value, and a grey line of help; "they will try it" is not a plan.
- **Long values truncate in the read shape**: a truncated read is a defect, not restraint — a hover title or a click-to-expand is required to read it whole.
- **Not for tabular comparison**: data read column-wise (rankings, P&L, time series) belongs in a table, with editing on its own page. Flattening it into "one value per row, hover to edit" is the same failure in a different costume.

## 11. Restraint: a region identifies itself by its content

**A region identifies itself mainly through its own content, not through a big heavy heading laid over it.** A heading is not a default; it is the most expensive kind of label — always present, taking a row and competing for attention, while often only repeating an identity the reader can already read from the content.

When a label is truly needed, it must obey the attention rule: **findable when looked for, invisible when not.** The status marker on the composer border is the positive example: small, muted, tucked onto the border — someone looking for status finds it; someone typing is not forced to read it first.

Interactive controls follow the same principle:

- **Use an icon, not a button shell.** The edit/delete actions revealed on hover in a history row are icons, not bordered primary buttons; a button shell declares "a standalone action lives here", while these are row-local auxiliary actions.
- **A self-evident symbol carries no caption.** The `+` in the session area is "new conversation": position (the session list) and the universal symbol already say it; adding the words would only repeat them. The test: after removing the caption, can the target user still identify it unambiguously? If yes, remove it.

The criterion in one line: **remove the heading, caption or button shell first and see whether the region is still recognisable.** When content, position and a universal symbol already do the identifying, add nothing; only when identification fails, add the lightest mark that fixes it. Dangerous actions are exempt — a dangerous action must not hide behind hover (see §2).

## 12. Layout modes: partition, containment, overlay, switching

Layout modes sort first along two axes: the spatial relation between regions (partition, containment, overlay, spatial translation) and visibility (simultaneous, switched by state, temporary float). "Slicing a cake" and "Towers of Hanoi" correspond to Partition and Containment; calling both "layering" blurs containment with z-order overlap.

**Partition**: regions are mutually exclusive, share boundaries, and fill the container; the cut may be recursive or straight.

- **Guillotine / tiling**: recursive straight cuts — the basic cake-slice form; the master-stack of tiling window managers is a common variant; the classic Web Holy Grail (header/footer plus sidebars) belongs to the same family.
- **Spiral / Fibonacci tiling**: each cut rotates direction and shrinks in ratio, as in dwm's spiral layout — a spiral cake slice.
- **Master-detail / split view**: after the cut, the two panes are coupled by the selected item — mail list and message, settings group and detail; Finder's Miller columns (cascading columns) are the horizontal chain variant.
- **Masonry / waterfall**: brick-laying, not a full cut; content height fills the shortest column — Pinterest, waterfall feeds.
- **Dashboard / Bento grid**: regular cells plus spans; Bento is the product-name for the pattern, suited to metric cards and tool entry points.

**Containment**: a smaller container sits inside or on a larger one; hierarchy is carried by tonal difference, radius and gap.

- **App shell**: a navigation shell plus content area shared by every page; often combined with Partition.
- **Nested cards / layered panels**: outer dark, inner light; Mattermost's Global Layout Updates calls this Panels (overlapping panels), where each area occupies a depth given by its layer order. It is adjacent panels with gaps, not literal overlap.
- **Docking / tool windows**: IDE, Photoshop and Blender tool panels docked around a central workspace; collapsible and draggable, a mix of Containment and Partition.
- **Tree / outline / nested navigation**: a tree is recursive containment; Miller columns are its horizontal partitioned form.
- **Accordion / disclosure**: sections expand and collapse along one dimension; the change is the visibility height of content, not a new spatial partition.

**Overlay**: sibling layers stacked in z-order, usually with a scrim; not containment, since each float remains a whole region.

- **Z-stack / modal / popover**: a stack of sheets — modal dialogs, popovers, toasts, HUDs.
- **Drawer / bottom sheet / sheet stack**: temporary panels sliding in from an edge, stackable; common on mobile and used on desktop too.
- **Floating windows / MDI**: classic desktop windows, movable and overlapping, with window z-order and a taskbar; Mac, Windows and old MDI belong here.
- **Picture-in-picture**: a small container floating over content, not a partition.

**State switching**: no new spatial partition; one footprint switches views by state or time.

- **Tabs / deck / carousel**: multiple views stacked in one place, one visible at a time, switched by tabs or swipe — browser tabs, settings tabs, carousels.
- **Wizard / stepper**: steps over time, one screen each; the same switching family as tabs, but order is enforced.
- **Stack navigation**: the mobile page stack, pushed and popped from an edge — essentially Tabs as a back-history stack.

**Spatial layouts**: the viewport is a window onto a larger space; position comes from coordinates, not container boundaries.

- **Canvas / infinite canvas**: a continuous canvas with pan and zoom — Figma, Miro, node editors.
- **Map / spatial UI**: objects have real coordinates; spatial relations decide layout.
- **Feed / stream / timeline**: a conveyor of content with no fixed partition, continued by scrolling — chat streams, timelines, feeds.

In one line: cake-slicing is Partition, Towers of Hanoi is Containment, stacking plates is Overlay, flipping cards is Tabs, a bento box is Bento, a map is Canvas, a pulled accordion is Disclosure; an IDE is Docking, combining Partition, Containment, Tabs and Overlay.

## Cross references

- [Flex UI](flex-ui-en.md): UI as data, components driven by events — the framework layer. This document is about one control's two states: one idea at two scales, where that side decides a whole page's form from data and this side lets one value decide its own shape.
- [What a Framework Does, CSS Already Does](css-without-a-framework-en.md): variables as protocol; the visual half of a control's shape lives on the style side.