# Layout-Mode Sidebar

The tool rail down the left of the canvas when you're in Layout (design) mode. It's the design-mode twin of the Browse rail: over in Browse that rail walks you through *records*, here it walks you through *layouts* and hands you the tools to build them. One vertical rail, three zones plus zoom.

> **A note on where this came from (and the lawyers' peace of mind):** we studied a mature desktop database builder's layout tools as a *functional* reference — what a good design rail needs to do. Everything you see here is rebuilt in our own visuals, icons, and plain-english vocabulary. No borrowed assets, names, or pixel layouts. Ideas and functionality aren't copyrightable; distinctive look-and-feel is what we stay well clear of, so this rail wears its own clothes.

## At a glance

| Zone | What it does | Status |
|------|--------------|--------|
| **Navigate** | layout picker · prev/next · index + total | ✅ built (#57 / #59) |
| **Create** | tool palette: pointer · text · line · rect · ellipse · field · part | ✅ built (#62) |
| **Style** | fill and line controls for the current selection | ✅ built (#62); deeper styling via #49 / #67 |
| **Zoom** | canvas zoom % + in/out | ✅ built (#62) |

The whole rail landed in PR #63. What's left is depth, not existence — a fuller inspector ([#47](https://github.com/solutionscay/record-maker/issues/47)), the object style model ([#49](https://github.com/solutionscay/record-maker/issues/49)), and object lifecycle ([#48](https://github.com/solutionscay/record-maker/issues/48)) all plug into these zones.

## Navigate

Reuses the Browse rail's geometry, just swapping records for layouts:

- **Layout picker** — a dropdown to jump to any layout.
- **Layout navigator** — prev/next page-step through the layout list. Literally the Browse record stepper repurposed: in design mode it steps *layouts* while holding your current view.
- **Index + total** — where you are in the list, and how many there are.

## Create — the heart of the rail

Pick a tool, draw the object. Each tool maps to exactly one object **kind** from the object model ([#60](https://github.com/solutionscay/record-maker/issues/60)) — which is the neat part: the palette *is* the proof that the kind set is the right shape. If a tool needs a kind that doesn't exist, the model is wrong.

| Tool | Creates | Notes |
|------|---------|-------|
| **Pointer** | — | select / move (via the interaction layer) |
| **Text** | `text` object | a static label; renders from its own `content` slot |
| **Line** | `line` shape | drawn from `props` |
| **Rectangle** | `rect` shape | drawn from `props` |
| **Ellipse** | `ellipse` shape | drawn from `props` |
| **Field** | `field` object | dropdown picks the field; a caption label auto-spawns beside it (#60) |
| **Part** | a band | dropdown picks the `PartKind`: header / body / footer / sub-summary / grand-summary |

`pointer + text + {rect, line, ellipse} + field + part` is the entire creation surface, and every kind already exists thanks to #60.

## Style — appearance of the selection

Selection-aware controls that edit the current object's `props` appearance bag:

- **Fill** — color (+ pattern).
- **Line / stroke** — color (+ pattern) and width.

These aren't a new concept bolted on — the server already derives an object's `shape_style` from exactly these keys (`fill` / `stroke` / `strokeWidth` / `radius`), so the controls are just a friendly editor over that bag. They live in the rail as a compact swatch strip: the inspector ([#47](https://github.com/solutionscay/record-maker/issues/47)) in miniature, not a separate panel.

## Zoom

Canvas zoom percentage with in/out. A pure viewport concern that never had a home in the plan until the rail needed one — now it's folded in.

## Related

- Object model & kinds → object foundation (#60) · [ADR-0006](ADR-0006-Layout-Mode-Canvas-Architecture)
- Parts / bands → the per-view page-and-part model (#57)
- Editor reactive core, undo history, and the shared DOM renderer → [ADR-0006](ADR-0006-Layout-Mode-Canvas-Architecture)
