---
id: b2-37
title: "Add a response timeline and supported-versions table to SECURITY.md"
labels: docs, good first issue
wave: 3
---

**Complexity:** Low · **Estimated effort:** 1 h

## Context
The "Responsible disclosure" section gives an email address but no acknowledgement or triage timeline, no statement of which versions are supported (the crate is `0.1.0`), and no mention of the private advisory link that `.github/ISSUE_TEMPLATE/config.yml` already offers.

## Work
Add a supported-versions table, a reporting section that lists both the email and the GitHub private advisory form, and a timeline section for acknowledgement, triage and disclosure. The maintainers must choose the actual durations, so leave clearly marked `TODO` values and ask in the PR.

## Acceptance criteria
- No timeline is stated that the maintainers have not approved.
- Both reporting channels are listed.
