# Layout-Mode Sidebar

The **status rail** down the left of the canvas in Layout (design) mode. It is the
design-mode counterpart of the Browse status rail: the Browse rail navigates
*records*, this one navigates *layouts* and carries the design tools. One vertical
rail, **three functional zones + zoom**.

> Distilled from a mature desktop database builder's layout-mode tool palette as a
> **functional** reference. We reproduce the *function* with our own visuals, icons,
> and neutral vocabulary — never third-party assets, names, or pixel layout (the
> project's neutral-naming rule). Functionality and ideas aren't copyrightable; the
> distinctive look-and-feel is what to keep clear of, so the rail is rebuilt in our
> own design language.

Implementation is tracked in **[issue #62](https://github.com/solutionscay/record-maker/issues/62)**;
it builds on the object model from **[issue #60](https://github.com/solutionscay/record-maker/issues/60)**.

## At a glance

| Zone | Controls | Status | Maps to |
|------|----------|--------|---------|
| **Navigate** | layout picker · layout navigator (prev/next) · current index + total | ✅ built | #57 / #59 |
| **Create** | tool palette: pointer · text · line · rect · ellipse · field · part | ▢ new | #48 — object/part lifecycle |
| **Style** | fill color/pattern · line color/pattern/width — for the selection | ▢ new | #47 inspector / #49 styling |
| **Zoom** | canvas zoom % + in/out | ▢ new | viewport (newly surfaced) |

## Navigate — already built (#57 / #59)

- **Layout picker** — a dropdown that switches the active layout.
- **Layout navigator** — prev/next page-step through the layout list. The Browse
  record stepper, repurposed: in design mode the pager steps *layouts*, holding the
  current view.
- **Index + total** — the current layout's position in the list and the count.

No new work; design mode reuses the Browse rail geometry, swapping records → layouts.

## Create — the heart of the rail (#48)

An **object tool palette**: pick a tool, draw the object on the canvas. Each tool is
exactly one object **kind** from the object model (#60), which is why the palette is
the practical proof that the kind set is right-grained.

| Tool | Creates | Notes |
|------|---------|-------|
| **Pointer** | — | select / move (exists via the interaction layer) |
| **Text** | `text` object | a static label; renders from its own `content` slot |
| **Line** | `line` shape | drawn from `props` |
| **Rectangle** | `rect` shape | drawn from `props` |
| **Ellipse** | `ellipse` shape | drawn from `props` |
| **Field** | `field` object | dropdown picks which field; a caption label auto-spawns beside it (#60) |
| **Part** | a band | dropdown picks the `PartKind`: header / body / footer / sub-summary / grand-summary |

`pointer + text + {rect, line, ellipse} + field + part` is the entire creation
surface, and every kind already exists after #60.

## Style — selection appearance (#47 / #49)

Selection-aware controls acting on the currently selected object's `props`
appearance bag:

- **Fill** — color (+ pattern).
- **Line / stroke** — color (+ pattern) and width.

The server already derives an object's `shape_style` from exactly these keys
(`fill` / `stroke` / `strokeWidth` / `radius`), so these controls are simply an
editor onto that bag. Surfaced as a compact **swatch strip** in the rail — the
inspector (#47) in miniature, rather than a separate panel.

## Zoom — newly surfaced

Canvas **zoom percentage** with in/out. A viewport concern that had no prior home in
the plan; surfaced by the distillation and folded into #62.

## Related

- Object model & kinds → object foundation (#60) · [ADR-0006](ADR-0006-Layout-Mode-Canvas-Architecture).
- Parts / bands → per-view page-and-part model (#57).
- Editor reactive core, history, and the DOM-shared renderer → [ADR-0006](ADR-0006-Layout-Mode-Canvas-Architecture).
