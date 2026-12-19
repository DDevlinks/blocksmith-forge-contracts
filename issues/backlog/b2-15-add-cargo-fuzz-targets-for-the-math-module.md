---
id: b2-15
title: "Add cargo-fuzz targets for the math module"
labels: tests, help wanted
wave: 3
---

**Complexity:** Medium · **Estimated effort:** 4-5 h

## Context
`math` is a public module, so its functions can be fuzzed without a Soroban environment. Fuzzing finds panics and overflow bugs that seeded loops miss.

## Work
1. Create a `fuzz/` directory with targets for `integer_sqrt` (assert `r * r <= v` and `(r + 1)^2 > v` without overflowing), `quote_swap_output`, `quote_deposit` and `quote_withdrawal` (assert they return `Ok` or a typed error and never panic).
2. Exclude `fuzz/` from the workspace so `cargo test --workspace` is unaffected, and document that it needs a nightly toolchain (`cargo +nightly fuzz run ...`) even though `rust-toolchain.toml` pins stable.
3. Optionally add a scheduled CI job that runs each target for about a minute.

## Acceptance criteria
- `cargo +nightly fuzz run <target>` works from a clean checkout following the documented steps.
- Default CI jobs are unchanged.
