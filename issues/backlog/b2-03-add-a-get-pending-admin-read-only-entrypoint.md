---
id: b2-03
title: "Add a get_pending_admin read-only entrypoint"
labels: enhancement, good first issue
wave: 3
---

**Complexity:** Low · **Estimated effort:** 2-3 h

## Context
`propose_admin` stores a `PendingAdmin` address in instance storage, but no entrypoint returns it. `docs/API_REFERENCE.md` lists `get_admin`, `get_fee_rate` and `get_paused` only. A UI or script cannot tell whether a transfer is in progress or who must accept it without reading raw storage.

## Work
1. Add `get_pending_admin(env) -> Result<Address, ContractError>` that returns `PendingAdminNotSet` when no transfer is pending (matching how `get_admin` returns `AdminNotSet`). If you prefer `Option<Address>`, explain why in the PR.
2. Use the existing `read_pending_admin` helper in `storage.rs`.
3. Add tests for: nothing proposed, proposed, proposed then accepted, proposed then overwritten.
4. Update `docs/API_REFERENCE.md` and `CHANGELOG.md`.

## Acceptance criteria
- The new entrypoint has rustdoc listing its error.
- Tests cover all four states.
- No change to existing entrypoint behaviour.
