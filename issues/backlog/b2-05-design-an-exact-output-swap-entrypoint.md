---
id: b2-05
title: "Design an exact-output swap entrypoint"
labels: enhancement, help wanted
wave: 3
---

**Complexity:** Medium · **Estimated effort:** 4-6 h

## Context
`quote_swap_output` in `math.rs` documents that this exact-input interface has no inverse quote and that any future exact-output interface must round the required input up. There is no spec for that interface yet.

## Work
Write a design document (for example `docs/EXACT_OUTPUT_SWAP.md`) that defines:
- the signature, for example `swap_tokens_for_exact_tokens(trader, token_out, amount_out, amount_in_max, deadline)`;
- the required-input formula with the basis-point fee, rounded up, and the proof that executing it never leaves `reserve_a * reserve_b` lower;
- edge cases: `amount_out >= output_reserve`, zero output, overflow in intermediate products, `amount_in_max` slippage;
- a test list, including a property that quoting an exact-output swap and then running the exact-input swap with the result returns at least the requested amount.

## Acceptance criteria
- A maintainer can approve or reject the design without further questions.
- No contract code changes in this issue.
