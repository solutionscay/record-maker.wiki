# ADR-0001 — Storage: Real SQLite Tables

**Status:** Accepted · **Layer:** Contract (permanent) · **Issues:** [#2](https://github.com/solutionscay/record-maker/issues/2), [#9](https://github.com/solutionscay/record-maker/issues/9)

## Context

When someone makes a table, its rows have to live somewhere. This is the most load-bearing decision in the whole project, so we weighed three ways to do it:

1. **Real SQLite tables** — `CREATE TABLE` / `ALTER TABLE` at runtime from field metadata (schema-on-write).
2. **JSON-per-record** — one `records` table with a `data JSON` column, queried via `json_extract` + expression indexes.
3. **EAV** (entity-attribute-value) — a generic `values(record_id, field_id, value)` table.

## Decision

Store user data in **real SQLite tables**, created at runtime from field metadata.

- **EAV is rejected outright** — the classic "inner-platform" anti-pattern: slow, untyped, every query becomes a self-join.
- **JSON-per-record is rejected as the default** — loses real column types, native indexing, and relational queries; acceptable only as a future opt-in for genuinely schemaless fields.

## Consequences

- Real types, indexes, fast joins, real `WHERE` / `ORDER BY`. The user's app is a **real database** — performant, queryable, exportable — not a toy on a blob.
- Schema changes require DDL. Modern SQLite (3.35+) provides `ADD` / `DROP` / `RENAME COLUMN`; anything harder uses the standard 12-step table rebuild, scripted once in Rust.
- The generic CRUD layer builds SQL **at runtime** from metadata — compile-time ORMs / `sqlx::query!` macros can't see dynamically-created tables. See [ADR-0002](ADR-0002-Two-Database-Split).

## Why this is permanent

Every user app's data physically lives in these tables. Changing the storage model would mean migrating every app's data — exactly the kind of break the contract exists to prevent.
