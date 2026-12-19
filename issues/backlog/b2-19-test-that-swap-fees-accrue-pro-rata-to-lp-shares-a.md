---
id: b2-19
title: "Test that swap fees accrue pro rata to LP shares across several providers"
labels: tests, help wanted
wave: 3
---

**Complexity:** Medium · **Estimated effort:** 3-4 h

## Context
Fees stay in the reserves and accrue to LPs through their share of `lp_token_supply`. Existing tests check conservation and the `k` invariant, but not that several providers with different share sizes each receive their proportional part of the accrued fees.

## Work
Write a scenario with three providers holding shares in a known ratio (for example 3:2:1 of the non-locked supply). Run a series of swaps in both directions at a non-zero fee. Have all providers withdraw everything. Assert that each provider's payout in each token equals their proportional share of the reserves at the time of withdrawal within one unit of rounding, and that total payouts plus the pool's remaining reserves equal the pre-withdrawal reserves.

## Acceptance criteria
- Exact tolerances are justified in comments.
- Passes for fee rates `30` and `1_000`.
