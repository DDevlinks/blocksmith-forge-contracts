---
id: b2-23
title: "Clean up the CodeQL workflow triggers"
labels: ci, good first issue
wave: 3
---

**Complexity:** Low · **Estimated effort:** 30 min

## Context
`.github/workflows/codeql.yml` runs on pushes to `main` and a branch named `activity-readiness`, which looks like a leftover. It is also worth confirming that the Rust analysis really runs on pull requests.

## Work
1. Check whether `activity-readiness` still exists. If not, remove it from the trigger list.
2. Open the repository's Security tab and the latest workflow runs, and confirm the Rust analysis completes and uploads results.
3. Note any warnings in the PR.

## Acceptance criteria
- The trigger list contains only branches that exist.
- The PR states what the latest CodeQL run reported.
