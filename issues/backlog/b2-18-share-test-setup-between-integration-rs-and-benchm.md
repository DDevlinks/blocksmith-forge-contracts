---
id: b2-18
title: "Share test setup between integration.rs and benchmark.rs"
labels: tests, good first issue
wave: 3
---

**Complexity:** Low · **Estimated effort:** 1-2 h

## Context
`tests/integration.rs` and `tests/benchmark.rs` each repeat the same setup: register two Stellar asset contracts, register the pool, create actors and mint balances. Inline tests have `TestContext` in `src/test.rs`, but integration tests cannot reach it.

## Work
Create `tests/common/mod.rs` with a small helper that returns the environment, the two token clients, the pool client and the admin, and use it from both test files. Keep the existing assertions unchanged.

## Acceptance criteria
- Setup code appears once for the integration test crates.
- `cargo test --workspace --locked` and the ignored benchmark still pass.
