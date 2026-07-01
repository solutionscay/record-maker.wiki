# record-maker

**Build real database apps by talking to them.**

record-maker is an agentic-first RAD tool: the spiritual descendant of those old-school "build your own database" desktop apps, rebuilt for a world where you describe what you want and an agent wires it up. You end up with an actual app — real tables, real records, real layouts — that you can use today or hand to someone else.

> **Honest status:** this thing is early, and we are vibecoding it into existence in the open. A surprising amount already works. Some of it is held together with good intentions. The headline feature (an agent that builds the app *for* you) is still up ahead. This wiki is the map, not a victory lap.

> This wiki is the single home for docs and Architecture Decision Records. The code repo stays code-only.

## What already works

No hand-waving — here's what you can do in the app right now:

- **Make a table, get a form for free.** Create a table and a default Form layout is generated on the spot. No blank-canvas paralysis.
- **See your data three ways.** Form, List, and Table views, each its own independent design surface.
- **Flip through records** like a paper Rolodex: first / prev / next / last, "N of M", found-set aware.
- **Edit inline.** Click a field and it opens and locks the record; click away and it commits. Same story in Form, List, and Table.
- **Design on a real canvas.** Drag, resize, and marquee-select objects; geometry saves straight to the database; undo/redo that only remembers the moves *you* made.
- **Run it as a desktop app.** A Tauri 2 window wrapping the exact same engine that runs in a plain browser.

## What's coming

- **The agent.** The whole reason we're here: describe an app in plain language and watch it get built. (Epic [#6](https://github.com/solutionscay/record-maker/issues/6) — the hill we're climbing.)
- **Calcs & relationships.** Single-expression calc fields ([#12](https://github.com/solutionscay/record-maker/issues/12)) and dot-path relationships like `Invoice.customer.name` ([#11](https://github.com/solutionscay/record-maker/issues/11)).
- **A grown-up layout editor.** A proper inspector, create/delete/duplicate objects, real fill/line styling, field names on field objects.

Full play-by-play → **[Build Plan & Status](Build-Plan-and-Status)**.

## Why the decisions matter (ADRs)

We're building a platform, which means the file format under every app people make is a promise we have to keep. The ADRs are where we write those promises down and, just as importantly, *why* we made them — so future-us doesn't quietly break past-us.

ADRs **0001–0004** are the **permanent contract**: the stuff user apps bake in, changed only by an explicit versioned migration (migrate, never silently break). **0005+** are **architecture**: durable conventions plus the chrome we're free to swap.

| ADR | Decision |
|-----|----------|
| [ADR-0001](ADR-0001-Storage-Real-SQLite-Tables) | Storage: real SQLite tables (not EAV, not JSON blobs) |
| [ADR-0002](ADR-0002-Two-Database-Split) | Two-database split — `app.db` (the app) / `data.db` (your data) |
| [ADR-0003](ADR-0003-No-Table-Occurrences) | No table occurrences — plain named-path relationships |
| [ADR-0004](ADR-0004-Versioned-Metadata-Format) | Versioned metadata format from commit #1 |
| [ADR-0005](ADR-0005-App-Shell-And-Modes) | App shell & modes — one layout model, two renderers; navigate by layout |
| [ADR-0006](ADR-0006-Layout-Mode-Canvas-Architecture) | Layout Mode canvas — shared DOM renderer, Svelte 5 + moveable/selecto, diff/mark undo |

## Contract vs implementation (the one idea to keep in your head)

- **Contract (permanent):** the metadata schema, calc semantics, the relationship/path model, the file format. If a user app can observe it, it's sacred. → ADRs 0001–0004.
- **Implementation (swap freely):** a Tauri 2 shell around an embedded **axum** server (that same binary is also the web-publish target), **askama + HTMX** for Browse Mode, one **Svelte** island for Layout Mode, and a **Rust** engine doing the calc / scripts / query-building / CRUD. None of this leaks into the contract, so we can rip any of it out later.

## Design references

- **[Layout-Mode Sidebar](Layout-Mode-Sidebar)** — the design-mode tool rail: Navigate / Create / Style / Zoom.

## The whole map

- Big-picture epics live in [Issues](https://github.com/solutionscay/record-maker/issues): foundation, metadata & storage, engine, Browse runtime, Layout editor, and the vibecoding/NL layer.
- Where each piece stands → **[Build Plan & Status](Build-Plan-and-Status)**.
