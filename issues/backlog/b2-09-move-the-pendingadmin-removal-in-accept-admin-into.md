---
id: b2-09
title: "Move the PendingAdmin removal in accept_admin into storage.rs"
labels: enhancement, good first issue
wave: 3
---

**Complexity:** Low · **Estimated effort:** 1 h

## Context
Every other storage access goes through a helper in `storage.rs`, but `accept_admin` in `lib.rs` removes the pending admin directly:

    env.storage().instance().remove(&PoolDataKey::PendingAdmin);

That bypasses the module that is meant to own key handling.

## Work
Add `clear_pending_admin(env: &Env)` (with rustdoc) to `storage.rs`, call it from `accept_admin`, and drop any import that becomes unused.

## Acceptance criteria
- No behaviour change; all existing tests pass unchanged.
- `cargo clippy --workspace --all-targets --locked -- -D warnings` passes.
