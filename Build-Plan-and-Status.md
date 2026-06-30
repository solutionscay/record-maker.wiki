# Build Plan & Status

Dependency-ordered plan for the remaining work, from a planning pass over every open issue (2026-06-29). Each PR is a coherent, independently mergeable unit that builds + tests green and yields observable behaviour.

## Tracks
- **A — UI spine** (critical path): #19 → #21 → #10+14 → #20 → #22 → #23 → #25 → #26 — ✅ **complete** (Browse shell, mode routing, Form/List/Table views, record flipbook all live)
- **B — Design canvas** (starts once #21 lands): #15 → #24
- **C — Pure-Rust engine** (independent, no UI deps — anytime): #11, #12
- **D — Desktop** (after #10+14; blocked on sudo Tauri toolchain): #16

## PR sequence
| Order | PR | Issue(s) | Depends on |
|--:|----|----|----|
| 1 | Shell chrome — base shell + Chrome ctx + `layouts()` | #19 | — |
| 2 | Engine: default Form layout on `create_table` | #21 | — |
| 3 | Record update — `update_record`/`get_record` + edit form | #10+14 | — |
| 4 | Engine: relationship dot-path resolver | #11 | — (Track C) |
| 5 | Engine: single-expression calc parser + evaluator | #12 | — (Track C) |
| 6 | Layout-scoped mode routing + toggle | #20 | #21, #10+14 |
| 7 | Layout canvas — Svelte island + geometry round-trip | #15 | #21 |
| 8 | Re-home Table view + Form/List/Table toggle | #22 | #19, #20, #21 |
| 9 | Record flipbook (first/prev/next/last + N of M) | #23 | #19, #20, #21 |
| 10 | Form view — positioned objects, live values | #25 | #21, #23 |
| 11 | Mount canvas on `/design/:layout` (server half) | #24 | #15, #20, #21 |
| 12 | List view — Body repeated per record | #26 | #21, #25 |
| 13 | Tauri 2 desktop shell + offline htmx | #16 | #10+14, **sudo toolchain** |

## Critical path
#19 → #21 → #10+14 → #20 → #23 → #25 → #26

## Frozen contracts
> The one-way doors. Filled in as each introducing PR merges, so parallel tracks don't diverge.
- **Routing** — `:layout` is the `meta_layout` **id** (i64), never name (name isn't unique). `GET /browse/:layout` (default; `?view=table|form|list`), `GET /design/:layout`. *(set by #20 ✓)*
- **Binding** — default field binding `<TableName>.<FieldName>`; resolver case-insensitive per segment; `[]` to-many reserved/deferred. *(set by #21, #11)*
- **Geometry** — object `x/y/w/h` are INTEGER, **part-relative**, clamped ≥ 0. Form/List render objects via a shared `_band.html` macro (`render_part`); canvas width = rightmost object edge + margin. *(render side set by #25/#26 ✓; canvas write side #15)*
- **Calc** — functions If/IsEmpty/Upper/Lower/Trim/Length/Abs/Round; `;` arg separator; typed `CalcError`. *(set by #12)*
- **Design island** — mount `#rm-canvas[data-layout-id][data-post-base]`; objects JSON in `#rm-objects`; bundle at `/assets/island.js`; geometry POST → 204. ServeDir at top-level `/assets` (NOT under `/design/*` — matchit conflict). *(set by #15, #24)*
- **Record selection** — `?rec=N` (1-based, clamped to `[1, total]`; `0` when empty); the **found set** is `record_ids` (ordered ids), `found == total` until Find exists. *(set by #23 ✓)*
- **Shell** — base template `shell.html`, blocks `content` / `statusbar` / `head_extra`; `Chrome { mode, tables, layouts, current_layout }`; `LayoutMeta` + `layouts()` / `layout_by_id()` live in `crates/engine/src/layout.rs`. *(set by #19 ✓)*

## Engine accessor ledger (define each ONCE)
- `LayoutMeta` + `layouts()` / `layout_by_id()` → `crates/engine/src/layout.rs` (#19 / #20)
- `generate_default_form` (#21) · `parts` / `objects` (#25, ✓) · `get_record` / `table_by_id` (✓) · `layout_objects` / `update_object_geometry` (#15 / #24) · `record_ids` (#23 ✓, the found-set primitive — supersedes the planned `count_records`; count = `len()`) · `resolve_path` / `eval_path` (#11) · `calc::*` (#12)
- Server render helpers (not engine): `by_name_map` / `render_part` / `layout_canvas_width` / `resolve_object` — the **interim** binding resolver (last dot-path segment = field name, case-insensitive). The full relationship resolver `resolve_path`/`eval_path` (#11) replaces `resolve_object`.

## Status
| Issue | Track | State |
|----|--|--|
| #19 | A | ✅ merged (PR #27) |
| #21 | A | ✅ merged (PR #28) |
| #10+14 | A | ✅ merged
| #11 | C | ⬜ |
| #12 | C | ⬜ |
| #20 | A | ✅ merged
| #15 | B | ⬜ |
| #22 | A | ✅ merged (PR #31) |
| #23 | A | ✅ merged (PR #32) |
| #25 | A | ✅ merged (PR #33) |
| #24 | B | ⬜ |
| #26 | A | ✅ merged (PR #34) |
| #16 | D | ⬜ blocked (sudo toolchain) |

*Updated as PRs merge.*
