---
id: b2-02
title: "Close the deploy-then-initialize front-running window in deploy-testnet.sh"
labels: security, enhancement, help wanted
wave: 3
---

**Complexity:** Medium · **Estimated effort:** 2-3 h

## Context
In `scripts/deploy-testnet.sh` a freshly deployed contract is only initialized when `TOKEN_A_ADDRESS`, `TOKEN_B_ADDRESS` and `ADMIN_ADDRESS` are all set. Otherwise the script prints "Pool deployed but not initialized" and exits successfully. `AMMPool::initialize` only requires authorization from the `admin` address it is given, so anyone who learns the contract ID can initialize an uninitialized pool with their own admin and token pair.

## Work
1. When the script is about to deploy a new contract, check that the three variables are set before building or deploying, and fail with a clear message if they are not.
2. Run the `initialize` invoke immediately after the deploy step.
3. If deploying without initializing is still useful, require an explicit opt-in such as `ALLOW_UNINITIALIZED=true` and print a warning.
4. Document the risk in the README deployment section and `SECURITY.md`.

## Acceptance criteria
- The default flow never leaves a newly deployed pool uninitialized.
- Existing repeat-safe marker-file behaviour is unchanged.
- `--help` output documents the new variable.
