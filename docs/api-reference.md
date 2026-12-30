# API Reference

- **Pipeline:** Canonical events → Merkle tree → CRDT merge → HLC ordering → SDK
- **Verification Strategy:** Convergence/property tests; reordered/duplicate events; serialization compatibility
- Every entrypoint validates finite numbers, bounded lengths, and returns explicit typed errors rather than crashing.
