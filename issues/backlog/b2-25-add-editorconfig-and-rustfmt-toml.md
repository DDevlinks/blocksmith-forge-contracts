---
id: b2-25
title: "Add .editorconfig and rustfmt.toml"
labels: ci, good first issue
wave: 3
---

**Complexity:** Low · **Estimated effort:** 30 min

## Context
The repository root has neither `.editorconfig` nor `rustfmt.toml`. Editors default to different indentation and line endings, and the formatting settings are implicit.

## Work
Add an `.editorconfig` (UTF-8, LF line endings, final newline, trim trailing whitespace, 4 spaces for Rust, 2 for YAML, JSON and Markdown, tabs for `Makefile`) and a minimal `rustfmt.toml` that records the current settings explicitly. Make sure `.gitattributes` agrees on line endings.

## Acceptance criteria
- `cargo fmt --all -- --check` still passes without reformatting any existing file.
