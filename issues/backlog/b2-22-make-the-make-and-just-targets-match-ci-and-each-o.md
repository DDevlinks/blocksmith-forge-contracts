---
id: b2-22
title: "Make the make and just targets match CI and each other"
labels: ci, good first issue
wave: 3
---

**Complexity:** Low · **Estimated effort:** 1-2 h

## Context
Local commands drift from CI:
- `make audit` and `just audit` run plain `cargo audit`, while CI runs `cargo audit --target-arch wasm32 --ignore RUSTSEC-2026-0387` (see `SECURITY.md` for why), so a local run can fail where CI passes.
- `justfile` has `demo-testnet`, but the `Makefile` has no equivalent.
- The `Makefile` `.PHONY` list does not include `fmt-fix`.
- CI runs `cargo deny` and the benchmark job, but neither has a local target.

## Work
Align both files: use the CI audit command, add `deny` and `bench` targets to both, add `demo-testnet` to the `Makefile`, and fix `.PHONY`. Update the commands listed in `CONTRIBUTING.md` if needed.

## Acceptance criteria
- Every CI job has a matching `make` and `just` target with the same flags.
- Both files list the same targets.
