# ADR-0004 — Versioned Metadata Format

**Status:** Accepted · **Layer:** Contract (permanent) · **Issues:** [#7](https://github.com/solutionscay/record-maker/issues/7), [#2](https://github.com/solutionscay/record-maker/issues/2)

## Context

The metadata schema **is** the platform's public file format — our equivalent of the binary file a boxed desktop-database product ships. Get this wrong and every app anyone ever builds inherits the mistake. For a platform, this is load-bearing under every app ever built on it. It must be able to **evolve without breaking existing apps** and, equally, without **ossifying** (refusing to change is also death — arguably the incumbent desktop tools' real sin is under-investment, not refusing to break compatibility).

The real discipline is therefore **not** "freeze forever." Even long-lived desktop database formats have migrated across breaking version bumps. The rule is: **migrate, never silently break.**

## Decision

- Stamp a **`schema_version`** in `app.db` from **commit #1**.
- All metadata-format changes ship as **numbered forward migrations**, run on open.
- A **migration runner exists from day one** (initially a no-op) — so the mechanism that lets the contract evolve safely is present *before any app exists*.

## Consequences

- Older-version apps upgrade automatically when opened.
- Every format change is an explicit, reviewable migration — never an in-place break.
- The migration runner is itself part of the contract and must be conservative and well-tested.

## Why this is permanent

This is the very mechanism that allows the rest of the contract to change safely. It cannot be retrofitted after apps exist — by then there are already un-versioned files in the wild. It must be first.
