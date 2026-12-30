# Overview — Merkle-CRDT & Hybrid Logical Clock Engine

- **Suitable Users:** Local-first app builders, collaborative editors & edge sync startups
- **Pain Point:** Raw wall-clock timestamps drift backwards and corrupt distributed state during offline edits.
- **Pipeline:** Canonical events → Merkle tree → CRDT merge → HLC ordering → SDK
- **ROI Benchmark:** Saves 2–3 weeks of distributed sync bug-hunting
