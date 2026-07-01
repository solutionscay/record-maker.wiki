# ADR-0006 — Layout Mode Canvas Architecture

**Status:** Accepted · **Layer:** Architecture (implementation — swappable design toolkit over a durable geometry contract) · **Issues:** epic [#5](https://github.com/solutionscay/record-maker/issues/5), source [#42](https://github.com/solutionscay/record-maker/issues/42)

## Context

Part of [#5](https://github.com/solutionscay/record-maker/issues/5). The Layout Mode canvas is where the product lives or dies — it's the thing people actually touch to build their app — so this one got a proper research pass (sources cited at the bottom) and zero corner-cutting. The decisions below are already shipping; this ADR is the reasoning, not a proposal.

## Decision

**1. Rendering surface — DOM, shared with Browse.**
Render the canvas as absolutely-positioned DOM elements, reusing the same geometry Browse already produces. Immediate-mode `<canvas>`/WebGL (Figma-style) is justified by *infinite-canvas / unbounded object counts*, not by bounded business forms of dozens–low-hundreds of objects; even tldraw renders shapes on a DOM canvas. One shared DOM renderer between Browse and Layout guarantees pixel parity and avoids two drifting renderers.

**2. Interaction layer — Daybrush `moveable` + `selecto` (MIT).**
`moveable` provides drag/resize/rotate/snap/alignment-guidelines/group-transform from a framework-agnostic vanilla core; `selecto` adds marquee multi-select. Mature, high current adoption, no licensing constraints. We consume the **vanilla cores** (not the Svelte wrapper) to avoid wrapper lag behind Svelte releases.

**3. State framework — Svelte 5 (runes).**
Fine-grained reactivity; `$state` works in `.svelte.ts` modules, so one document/selection/history store is shared across canvas + inspector. First-party Tauri 2 support. (React/SolidJS are credible alternatives; Svelte chosen for reactivity-fit and the existing #5/#15 plan.)

**4. Document model + history — flat object-map + command/diff undo.**
Represent the layout as `Map<ObjectId, {props}>` (maps onto our object/part contract). Undo/redo as **diffs + marks** (atomic stopping points) capturing only *user-sourced* changes. Partition state into **document** (persisted/synced) / **session** (local UI) / **presence** (ephemeral) scopes so multi-user can be added later without a rewrite. No CRDT now; if collaboration lands, prefer **server-authoritative sync via the Rust engine** (Figma's choice over OT/CRDT), with Yjs/Automerge only if P2P/offline-merge is ever required.

**5. Engine transport — reuse the embedded axum HTTP server (single contract).**
The editor talks to the same axum endpoints / geometry contract Browse uses, not a separate Tauri IPC API. Keeps **one** geometry contract, preserves Browse/Layout parity, and keeps the app runnable in a plain browser during dev. Tauri stays a shell (#16). *(**Ratified.** The research left transport open; this is decided for our constraints. Revisit only if a measured latency need or a typed Rust↔TS boundary justifies adding IPC later — the editor's transport is a single adapter module, so it can change without touching the geometry contract. A both-transports hybrid, axum-canonical with an in-Tauri IPC fast path over the same engine functions, remains available if ever needed.)*

**6. Bundling — static Svelte/Vite (SSR off).**
Tauri 2 doesn't support server frontends; bundle the editor as static assets (Vite SPA / `adapter-static`), served by axum and embedded by Tauri (#16).

## Rejected

- **tldraw as a dependency** — excellent *reference* architecture, but proprietary/source-available with built-in watermark enforcement and a $6,000/yr commercial production license (SDK 4.0+, as of 2026). Long-term commercial-solidity risk. We borrow its *patterns* (diff/mark history, scoped store), not its code.
- **Konva / Fabric.js** — MIT, but immediate-mode `<canvas>` surfaces, misaligned with the DOM pixel-parity requirement.
- **Full immutable snapshots** for history (less efficient than diffs); **CRDT now** (premature).

## Consequences

- Adds a Svelte 5 + Vite frontend toolchain (Node dev dependency — install commands handed over, never self-installed).
- Two render code paths (askama for Browse, Svelte for Layout) unless a shared renderer is factored — tracked as its own issue; mitigated by one geometry contract.

## Sources

- Figma — *Building a professional design tool on the web*; *How Figma's multiplayer technology works*
- tldraw — history docs; license terms
- Daybrush — moveable; selecto (MIT)
- Svelte 5 runes; Tauri 2 SvelteKit/static-bundle guide

## Cross-refs

Epic [#5](https://github.com/solutionscay/record-maker/issues/5) (Layout editor) · source issue [#42](https://github.com/solutionscay/record-maker/issues/42). Related: [ADR-0005](ADR-0005-App-Shell-And-Modes) (one layout model, two renderers; the Svelte island mounts on `/design`), [ADR-0002](ADR-0002-Two-Database-Split).
