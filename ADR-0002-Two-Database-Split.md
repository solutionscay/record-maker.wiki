# ADR-0002 — Two-Database Split (`app.db` / `data.db`)

**Status:** Accepted · **Layer:** Contract (permanent) · **Issues:** [#2](https://github.com/solutionscay/record-maker/issues/2), [#8](https://github.com/solutionscay/record-maker/issues/8)

## Context

An app's **definition** (the metadata) and its **records** (the data people type in) are two very different animals with two very different lifecycles: the metadata schema is **fixed** (we control it), while the user-table schema is **dynamic** (created at runtime from metadata). Mixing them in one schema-space muddies migrations, backups, and publishing.

## Decision

Use **two physical SQLite files**:

- **`app.db`** — the meta tables (`meta_table`, `meta_field`, `meta_layout`, `meta_part`, `meta_object`, `meta_relationship`, …). Fixed schema, versioned (see [ADR-0004](ADR-0004-Versioned-Metadata-Format)).
- **`data.db`** — the user's tables, created dynamically from metadata (see [ADR-0001](ADR-0001-Storage-Real-SQLite-Tables)).

## Consequences

- **Publish the app definition without the data** — trivially, by shipping `app.db` alone. Directly serves the "use it or publish it" goal.
- Clean, independent backup / migration boundaries for definition vs. data.
- The meta layer can use typed queries / a real ORM (fixed schema); the data layer must use a runtime query builder (`sea-query` / parameterized SQL).
- Cross-database reads use SQLite `ATTACH` when a query genuinely needs both.

## Why this is permanent

The publish/runtime model and every tool that opens a solution assume this split. It is part of the file format contract.
