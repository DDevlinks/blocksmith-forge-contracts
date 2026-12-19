---
id: b2-04
title: "Decide whether swap and liquidity events should include post-operation reserves"
labels: enhancement, help wanted
wave: 3
---

**Complexity:** Medium · **Estimated effort:** 3-4 h

## Context
`SwapEvent` carries trader, `token_in`, `amount_in`, `token_out` and `amount_out`. `LiquidityEvent` carries provider, both token amounts, `lp_tokens` and `is_add`. Neither includes the reserves after the operation, so an indexer must replay every event from deployment to know the current price, or call `get_pool_info` separately at a matching ledger.

## Work
Write a short design note (PR description or `docs/`) comparing: (a) adding `reserve_a` and `reserve_b` to the existing payloads, (b) emitting a separate reserves-sync event, (c) leaving events as they are and documenting the replay approach. Cover the compatibility cost of changing event payloads for existing decoders, and the extra ledger-footprint cost if any.

Pick one option. Implement it only after a maintainer approves the note, as a follow-up issue.

## Acceptance criteria
- The note names the chosen option and the reasons for rejecting the others.
- It lists every payload, test and doc that would change.

Related: #38, #40.
