# Build Plan & Status

Where record-maker actually stands. Every line below is a real, merged, builds-green unit of work — or an honest "not yet." Kept current as PRs land (last swept 2026-07-01).

The shape of the build: get a real database and a real layout engine standing up first, *then* point an agent at them. You can't vibecode apps on top of nothing, so the unglamorous foundation goes in before the magic.

## The tracks, in one breath

- **A — UI spine** ✅ **done.** Browse shell, Browse/Layout mode routing, Form/List/Table views, the record flipbook, inline editing, New/Delete. You can drive the app.
- **B — Layout canvas** ✅ **the first wave is in.** A real design surface: Svelte island, shared DOM renderer, object/part model, drag-to-persist geometry, undo history, the tool rail. Polish wave is now the active front (see below).
- **C — Pure-Rust engine** 🚧 **the next real gap.** Calc fields ([#12](https://github.com/solutionscay/record-maker/issues/12)) and relationship path resolution ([#11](https://github.com/solutionscay/record-maker/issues/11)) are still open. No UI dependencies — buildable any time.
- **D — Desktop** ✅ **landed.** Tauri 2 window wrapping the embedded axum server ([#16](https://github.com/solutionscay/record-maker/issues/16), PR #74). The old "blocked on the toolchain" note is history.
- **E — The agent** ⬜ **the horizon.** The vibecoding / natural-language layer (epic [#6](https://github.com/solutionscay/record-maker/issues/6)). Everything above is the runway for this.

## What shipped

**The spine (Track A)** — shell chrome (#36) · default Form on table create (#21) · Browse/Layout mode routing (#20) · Form / List / Table views (#22, #25, #26) · record flipbook, ⏮◀ N of M ▶⏭ (#23) · New + Delete (#38) · inline open/commit/revert editing across all three views (#40) · keyboard shortcuts + a standard confirm dialog (#73) · header/footer bands in Table view.

**The layout canvas (Track B / epic [#5](https://github.com/solutionscay/record-maker/issues/5))** — Svelte 5 + Vite island mounted on `/design` (#24) · the object/part contract: kinds, z-order, part resize, read-only flag (#43) · a shared DOM renderer so Browse and Layout are pixel-identical (#44) · editor document store with command/diff/mark undo (#45) · moveable + selecto interaction layer (#46) · drag → POST → persisted geometry (#15) · independent per-view layouts, Form/List/Table each their own design surface (#57) · value-only fields + separate labels + shape objects (#60) · the Create / Style / Zoom tool rail (#62) · structured diagnostic logging (#64).

**Desktop (Track D)** — Tauri 2 shell around the axum server, offline HTMX (#16).

## What's next

**Finish the engine (Track C).** The two open primitives that unlock calcs and related data:
- **Relationship path resolver** — `Invoice.customer.name`, named associations, case-insensitive segments ([#11](https://github.com/solutionscay/record-maker/issues/11)).
- **Single-expression calc** — parser + evaluator, typed `CalcError` ([#12](https://github.com/solutionscay/record-maker/issues/12)).

**Layout editor, polish wave.** The canvas exists; now it needs to feel good:
- Inspector / property panel + per-object read-only ([#47](https://github.com/solutionscay/record-maker/issues/47)), made contextual per object type ([#69](https://github.com/solutionscay/record-maker/issues/69))
- Object & part lifecycle: create / delete / duplicate / z-order ([#48](https://github.com/solutionscay/record-maker/issues/48))
- Real styling: fill / border / font / color model ([#49](https://github.com/solutionscay/record-maker/issues/49)) applied to field + text objects ([#67](https://github.com/solutionscay/record-maker/issues/67)), plus text formatting controls ([#68](https://github.com/solutionscay/record-maker/issues/68))
- Field names shown on field objects ([#66](https://github.com/solutionscay/record-maker/issues/66)) · better field placement ([#65](https://github.com/solutionscay/record-maker/issues/65)) · part ordering ([#71](https://github.com/solutionscay/record-maker/issues/71)) · Table layout mode: grid vs hybrid ([#70](https://github.com/solutionscay/record-maker/issues/70)) · an icon system ([#72](https://github.com/solutionscay/record-maker/issues/72))

**Then the agent (Track E).** Epic [#6](https://github.com/solutionscay/record-maker/issues/6).

## Frozen contracts

The one-way doors. Change one of these and you break apps in the wild, so they get written down the moment the PR that sets them lands.

- **Routing** — `:layout` is the `meta_layout` **id** (i64), never the name (names aren't unique). `GET /browse/:layout` (default; `?view=table|form|list`), `GET /design/:layout`. *(set ✓)*
- **Binding** — default field binding is `<TableName>.<FieldName>`; resolver is case-insensitive per segment; `[]` to-many is reserved and deferred. *(interim resolver ✓; full path resolver #11 pending)*
- **Geometry** — object `x/y/w/h` are INTEGER, **part-relative**, clamped ≥ 0. Form/List render objects through a shared `_band.html` macro (`render_part`); canvas width = rightmost object edge + margin. *(both render and write sides set ✓)*
- **Calc** — functions If / IsEmpty / Upper / Lower / Trim / Length / Abs / Round; `;` argument separator; typed `CalcError`. *(pending #12)*
- **Design island** — mount `#rm-canvas[data-layout-id][data-post-base]`; objects JSON in `#rm-objects`; bundle at `/assets/island.js`; geometry POST → 204. ServeDir sits at top-level `/assets`, **not** under `/design/*` (matchit conflict). *(set ✓)*
- **Record selection** — `?rec=N`, 1-based, clamped to `[1, total]` (`0` when empty). The **found set** is `record_ids` (ordered ids); `found == total` until Find exists. *(set ✓)*
- **Shell** — base template `shell.html`, blocks `content` / `statusbar` / `head_extra`; `Chrome { mode, tables, layouts, current_layout }`; `LayoutMeta` + `layouts()` / `layout_by_id()` live in `crates/engine/src/layout.rs`. *(set ✓)*

## Engine accessors (define each once)

Live in `crates/engine`: `layouts()` / `layout_by_id()` / `LayoutMeta` · `generate_default_form` · `parts` / `objects` · `get_record` / `table_by_id` · `layout_objects` / `update_object_geometry` · `record_ids` (the found-set primitive; count = `len()`). Still to add: `resolve_path` / `eval_path` (#11) · `calc::*` (#12).

Server-side render helpers (not engine): `by_name_map` / `render_part` / `layout_canvas_width` / `resolve_object` — the interim binding resolver (last dot-path segment = field name, case-insensitive), which the full `resolve_path`/`eval_path` (#11) will replace.

## Status board

| Area | Issue | State |
|------|-------|-------|
| Spine | #19 #21 #20 #22 #23 #25 #26 #36 #38 #40 #73 | ✅ shipped |
| Layout canvas | #24 #43 #44 #45 #46 #15 #57 #60 #62 #64 | ✅ shipped |
| Desktop | #16 | ✅ shipped (PR #74) |
| Engine | #11 relationship paths | ⬜ open |
| Engine | #12 calc evaluation | ⬜ open |
| Layout polish | #47 #48 #49 #65 #66 #67 #68 #69 #70 #71 #72 | 🚧 active front |
| Agent / NL | #6 (epic) | ⬜ horizon |
