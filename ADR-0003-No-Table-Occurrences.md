# ADR-0003 — No Table Occurrences (named-path relationships)

**Status:** Accepted · **Layer:** Contract (permanent) · **Issues:** [#11](https://github.com/solutionscay/record-maker/issues/11), [#2](https://github.com/solutionscay/record-maker/issues/2)

## Context

Here's the thing we're deliberately *not* copying. The dominant legacy desktop database model binds each layout to exactly one **table occurrence** and routes all related data through a graph of **duplicated nodes**. The same table related two different ways requires two occurrences. This is the single most limiting and frustrating aspect of that model — and the well-known community "anchor/buoy" organizing convention exists only as a workaround for the resulting node explosion. It is a workaround for a modeling mistake, not a feature.

The tension: a layout genuinely needs a predictable *"what record am I?"* context (the one good thing occurrences provide), but the rigid "one occurrence + everything flows from one anchor" model is too constraining.

## Decision

**No table occurrences.** Instead:

1. **A layout binds to a primary _table_** (not an occurrence) — preserving an unambiguous "current record" so navigation, Find, and "Set Field on this record" all have clear meaning.
2. **Relationships are _named associations between tables_** (Rails-style: `belongs_to :bill_to, class: Contact` and `belongs_to :ship_to, class: Contact`). Two relationships to the same table coexist **by name** — no node duplication.
3. **Objects bind by dot-path** from the primary table: `Invoice.bill_to.name`, `Invoice.line_items[].amount`. Ambiguity is resolved by the relationship name in the path.
4. **Escape hatch:** any object or portal may bind to an **independent named query** (a "data source") for data not reachable from the primary record at all.

**Governing principle:** one clear primary context per layout (predictability) + named-path navigation (no node duplication) + independent queries as a deliberate escape hatch (flexibility).

## Consequences

- **The anchor/buoy workaround becomes unnecessary** — there are no occurrences to organize.
- Path resolution over named associations is **less** engine code than a table-occurrence graph.
- One concession to re-earn: "the same relationship filtered/sorted two different ways in two places" is handled by **per-binding filter/sort** on the path or a named query — never by cloning the relationship.

## Why this is permanent

Once apps bake in paths like `Invoice.customer.name`, path semantics are sacred — changing them would silently break every layout binding.
