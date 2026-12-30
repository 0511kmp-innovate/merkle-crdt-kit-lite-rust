# Contributing — Merkle-CRDT & Hybrid Logical Clock Engine

1. Preserve strict DAG layering across:
1. **Stage 1 — Canonical events**
2. **Stage 2 — Merkle tree**
3. **Stage 3 — CRDT merge**
4. **Stage 4 — HLC ordering**
5. **Stage 5 — SDK**
2. Run `cargo test` with zero compiler warnings before submitting PRs.
