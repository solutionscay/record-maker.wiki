# record-maker

A metadata-driven RAD / LowCode platform — a **modern, natural-language ("vibecoding") take on the classic build-your-own-database desktop tool.** Build apps in natural language, then use them immediately or publish them.

> This wiki is the **single home for all documentation and Architecture Decision Records (ADRs)**. The code repository stays code-only.

## Architecture Decision Records

ADRs 0001–0004 capture the **permanent contract** — decisions user apps encode and depend on, evolved only by versioned migration (the discipline by which long-lived desktop database formats cross breaking version bumps — migrate, never silently break). 0005+ capture **architecture** decisions (durable conventions + swappable chrome).

| ADR | Decision |
|-----|----------|
| [ADR-0001](ADR-0001-Storage-Real-SQLite-Tables) | Storage: real SQLite tables (not EAV, not JSON blobs) |
| [ADR-0002](ADR-0002-Two-Database-Split) | Two-database split — `app.db` (meta) / `data.db` (user data) |
| [ADR-0003](ADR-0003-No-Table-Occurrences) | No table occurrences — named-path relationships |
| [ADR-0004](ADR-0004-Versioned-Metadata-Format) | Versioned metadata format from commit #1 |
| [ADR-0005](ADR-0005-App-Shell-And-Modes) | App shell & modes — one layout model, two renderers; navigate by layout |
| [ADR-0006](ADR-0006-Layout-Mode-Canvas-Architecture) | Layout Mode canvas — DOM renderer shared with Browse; Svelte 5 + moveable/selecto; diff/mark history; axum transport |

## Contract vs Implementation

The mental model that governs every decision:

- **Contract (permanent):** metadata schema, calc language semantics, relationship/path model, file format. → ADRs 0001–0004. Design to last; migrate, never silently break.
- **Implementation (swappable — no user app can observe it):** Tauri 2 shell + embedded **axum** server (same binary = the web-publish target), **askama + HTMX** for Browse Mode, a single **Svelte** island for Layout Mode, the engine (calc / scripts / query builder / generic CRUD) in **Rust**.

## Roadmap

→ **[Build Plan & Status](Build-Plan-and-Status)** — the dependency-ordered PR sequence, critical path, and frozen contracts (the living build doc).

Tracked in [Issues](https://github.com/solutionscay/record-maker/issues): **epics** #1–#6 (foundation, metadata & storage, engine, Browse runtime, Layout editor, NL layer) and **#18 App shell & modes** (#19–#24); the **MVP milestone** "contract-first vertical slice" (#7–#15) — #7, #8, #9, #13a shipped.

## Design references

- **[Layout-Mode Sidebar](Layout-Mode-Sidebar)** — the design-mode status rail: Navigate / Create / Style + Zoom. Functional distillation behind issue #62 (builds on the object model, #60).
