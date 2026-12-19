---
id: b2-13
title: "Property test: a round-trip swap never returns more than the input"
labels: tests, help wanted
wave: 3
---

**Complexity:** Medium · **Estimated effort:** 2-3 h

## Context
For a constant-product pool with rounding that favours the pool, swapping `x` of token A for token B and then swapping the received B back should never yield more than `x`. This is a basic no-free-money property, and it is not tested directly.

## Work
Using `quote_swap_output` directly (no contract environment needed), loop over many deterministic pseudo-random reserves, amounts and fee rates from `0` to `1_000`. For each: quote A to B, update the reserves the way `swap_exact_tokens_for_tokens` does, quote B back to A, and assert the final amount is less than or equal to the starting amount. Skip inputs where either quote returns an error and count how many were skipped.

## Acceptance criteria
- Runs in under a second in `cargo test`.
- Uses a fixed seed and prints it on failure.
- Covers fee rates `0`, `30` and `1_000` explicitly.
