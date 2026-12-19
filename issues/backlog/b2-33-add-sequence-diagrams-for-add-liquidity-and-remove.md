---
id: b2-33
title: "Add sequence diagrams for add_liquidity and remove_liquidity"
labels: docs, good first issue
wave: 3
---

**Complexity:** Low · **Estimated effort:** 1-2 h

## Context
`ARCHITECTURE.md` section 5 has a sequence diagram for `swap_exact_tokens_for_tokens` only. `add_liquidity` and `remove_liquidity` follow the same checks-effects-interactions pattern but have extra steps (quote, slippage minimums, position update, LP share accounting).

## Work
Add two Mermaid sequence diagrams that follow the order in `lib.rs`: validation and deadline check, reentrancy lock, quote, slippage check, state and position writes, TTL extension, token transfers, event, lock release. Mark where each `ContractError` can be returned.

## Acceptance criteria
- Diagrams render on GitHub.
- The step order matches the code (cite function names in the PR).
