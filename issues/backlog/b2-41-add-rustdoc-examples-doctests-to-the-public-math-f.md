---
id: b2-41
title: "Add rustdoc examples (doctests) to the public math functions"
labels: docs, good first issue
wave: 3
---

**Complexity:** Low · **Estimated effort:** 2 h

## Context
`math` is a public module, but none of `integer_sqrt`, `quote_swap_output`, `quote_deposit`, `quote_withdrawal` or the `checked_*` helpers has an `# Examples` section. Doctests are run by `cargo test --workspace` and double as documentation.

## Work
Add short runnable examples with concrete numbers, for instance `integer_sqrt(99) == 9`, and a swap on equal reserves of `1_000_000` with an input of `10_000` at `30` bps (verify the result by hand before committing it to the doctest). Include one error example such as `quote_swap_output` with zero reserves returning `InvalidReserve`.

## Acceptance criteria
- Every public function in `math.rs` has at least one example.
- `cargo test --workspace --locked` runs and passes the doctests.
