# ADR-0005 — App Shell & Modes

**Status:** Accepted · **Layer:** Architecture (durable conventions + swappable chrome) · **Issues:** epic [#18](https://github.com/solutionscay/record-maker/issues/18) (#19–#24)

## Context

record-maker has two modes, borrowed from the classic desktop-database playbook: **Browse** (use the app) and **Layout** (design it). Both need a home, and we need one shell that hosts them without feeling like two different programs bolted together. The reference behaviour: such tools keep most chrome **persistent** and swap only specific regions when the mode changes.

- *Browse:* record-navigation chrome (the "flipbook": prev/next, "N of M", found-set), a layout pop-up, Form/List/Table view toggle, and live, editable fields.
- *Layout:* part labels (Header/Body/Footer bands), a tools palette, the Inspector (Position/Style/Appearance/Data), and objects shown as editable rectangles with handles — no live data.

## Decision

### 1. One layout model, two renderers
Browse and Layout render the **same** layout (`meta_layout → meta_part → meta_object`). Layout mode *edits* the objects; Browse mode *renders* them live with data. They are projections of one model, never parallel implementations.

### 2. Navigate by layout, not by table
The primary navigation unit is the **layout** (each bound to a primary table — ADR-0003). A layout selector switches layouts. The existing field auto-grid is reinterpreted as **Table view** — a layout-independent rendering; **Form** and **List** views render the layout's objects.

### 3. Persistent chrome + swapping centre
A server-rendered shell (askama/HTMX) provides persistent chrome:
- **Top bar:** mode toggle (Browse/Layout) + layout selector
- **Left rail:** tables + layouts
- **Status bar:** adapts per mode (record nav in Browse; coordinates/selection in Layout)

The **main region** swaps per mode: Browse = askama + HTMX; Layout = a **Svelte island**.

### 4. Mode routing by URL
`/browse/:layout` and `/design/:layout`. Bookmarkable; the Svelte canvas mounts **only** on `/design`. The mode toggle links the current layout's two routes. Browse is default.

## Durable vs swappable

- **Durable:** "one layout model, two renderers"; navigate-by-layout; the `/browse` & `/design` URL shapes; Table/Form/List view semantics.
- **Swappable:** the specific chrome layout, styling, which regions dock where, and the toolkit used for the design canvas.

## Consequences

- Browse (#14) and Layout (#15) become two ends of one feature: the canvas writes `meta_object`; Browse reads it.
- Requires a **default layout per table** so by-layout navigation has something to render (#21).
- The shell works identically embedded in Tauri (#16 / #13b) and in a browser — it is the same axum server.

## Cross-refs

Epic [#18](https://github.com/solutionscay/record-maker/issues/18): #19 shell chrome · #20 mode routing · #21 default layout · #22 Table view · #25 Form view · #26 List view · #23 record nav · #24 canvas mount. Related: [ADR-0003](ADR-0003-No-Table-Occurrences), [ADR-0002](ADR-0002-Two-Database-Split).
