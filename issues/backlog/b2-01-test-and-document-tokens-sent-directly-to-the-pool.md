---
id: b2-01
title: "Test and document tokens sent directly to the pool address"
labels: tests, docs, security
wave: 3
---

**Complexity:** Medium · **Estimated effort:** 3-4 h

## Context
`PoolInfo.reserve_a` and `reserve_b` are tracked values that only `add_liquidity`, `remove_liquidity` and swaps change. A token transfer made straight to the pool contract address through the token contract raises the pool's token balance but not its reserves. `SECURITY.md` says reserve accounting assumes exact transfers, but it does not describe this case, and the invariant checks in `tests/integration.rs` only compare `token.balance(pool)` with the reserves on flows that never include a direct transfer.

## Work
1. Add a test that sends tokens directly to the pool and asserts that reserves, swap quotes, LP withdrawals and `lp_token_supply` are unchanged.
2. State in `SECURITY.md` (known limitations) that directly transferred tokens are credited to nobody and cannot be recovered by the current code.
3. Write a short design note (PR description or `ARCHITECTURE.md`) on whether an admin-only `skim`/`sync` entrypoint is wanted. Do not implement it here.

## Acceptance criteria
- The test passes and asserts exact reserve and balance values.
- `SECURITY.md` documents the behaviour.
- No production code changes.

Related: #13.
