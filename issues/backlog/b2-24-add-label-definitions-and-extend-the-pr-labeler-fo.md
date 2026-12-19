---
id: b2-24
title: "Add label definitions and extend the PR labeler for tests and scripts"
labels: ci, good first issue
wave: 3
---

**Complexity:** Low · **Estimated effort:** 1-2 h

## Context
`.github/labeler.yml` labels pull requests as `contracts`, `docs`, `ci` or `security`. Issues use a different set (`tests`, `good first issue`, `help wanted`, `enhancement`, `bug`, `docs`, `ci`, `security`), and nothing in the repository defines them, so they have to be created by hand.

## Work
1. Add `.github/labels.yml` listing every label with a colour and a one-line description.
2. Add a `tests` rule (for example `contracts/**/tests/**` and `contracts/amm_pool/src/test*`) and a `scripts` rule to `labeler.yml`.
3. Mention the label list in `CONTRIBUTING.md`.

## Acceptance criteria
- Every label used by the issue templates and backlog exists in `labels.yml`.
- A PR touching only test files receives the `tests` label.
