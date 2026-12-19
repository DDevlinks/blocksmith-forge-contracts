---
id: b2-11
title: "Enforce the no-unwrap and no-panic rule with clippy lints"
labels: ci, security, help wanted
wave: 3
---

**Complexity:** Medium · **Estimated effort:** 3-4 h

## Context
`CONTRIBUTING.md` forbids `unwrap()` and `panic!` on untrusted input in contract code, but nothing enforces it. The crate is `#![no_std]` and contains no `unsafe`, but that is also unchecked.

## Work
1. For non-test code, deny `clippy::unwrap_used`, `clippy::expect_used` and `clippy::panic`, for example with `#![cfg_attr(not(test), deny(...))]` in `lib.rs` or a `[workspace.lints]` table.
2. Add `#![forbid(unsafe_code)]`.
3. Try `clippy::arithmetic_side_effects` as a warning in `math.rs` and fix or justify each finding with a comment (the plain operators in `integer_sqrt` and `div_ceil` are the first candidates).
4. Keep `cargo clippy --workspace --all-targets --locked -- -D warnings` green.

## Acceptance criteria
- A new `unwrap()` in contract code fails CI.
- Every `allow` has a comment explaining why it is safe.
- `CONTRIBUTING.md` mentions the enforced lints.
