---
id: b2-20
title: "Exempt help wanted and good first issue from the stale bot"
labels: ci, good first issue
wave: 3
---

**Complexity:** Low · **Estimated effort:** 30 min

## Context
`.github/workflows/stale.yml` marks issues stale after 90 days and closes them 30 days later, and exempts only `pinned` and `security`. Issues labelled `help wanted` or `good first issue` are open invitations to contributors and should not be closed by inactivity.

## Work
Add `help wanted` and `good first issue` to `exempt-issue-labels`. Verify with a manual run of the workflow using `debug-only: true` so nothing is changed.

## Acceptance criteria
- The updated workflow lints and a debug run lists no labelled issue as stale.
- `CONTRIBUTING.md` mentions that these labels are exempt.
