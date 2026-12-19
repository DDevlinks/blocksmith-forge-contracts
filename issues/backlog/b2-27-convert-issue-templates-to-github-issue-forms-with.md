---
id: b2-27
title: "Convert issue templates to GitHub issue forms with required fields"
labels: enhancement, good first issue
wave: 3
---

**Complexity:** Low · **Estimated effort:** 2-3 h

## Context
The templates in `.github/ISSUE_TEMPLATE/` (`bug_report.md`, `feature_request.md`) are free-form Markdown and blank issues are disabled, so reports often miss the details a contract bug needs.

## Work
Replace them with YAML issue forms:
- **Bug report** with required fields: affected entrypoint (dropdown), `ContractError` code if any, steps or a failing test, commit or release, and a checkbox confirming it is not a security vulnerability (point to `SECURITY.md`).
- **Feature request** with problem, proposal and alternatives.
- **Docs or test request** with the file or function concerned.

Keep `config.yml` and its private-advisory link.

## Acceptance criteria
- The forms render on GitHub's "New issue" page (screenshot in the PR).
- Required fields cannot be left empty.
