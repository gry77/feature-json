# CLAUDE.md

Guidance for Claude Code working in this repository.

## What this is

`feature-json` is a minimal repository that currently holds a single data
file. There is no application code, build system, dependency manifest, or test
suite.

## Contents

- `gpa.json` — a small JSON document. Current contents:

  ```json
  {
      "active": true
  }
  ```

  It appears to act as a simple feature-flag / configuration payload (an
  `active` boolean), likely consumed by an external service or fetched directly
  from the repo (e.g. via raw GitHub content).

## Working notes

- This is a **data-only** repo. Keep `gpa.json` valid JSON; a malformed file
  would break any consumer reading it.
- 4-space indentation is used; preserve it for consistency.
- There is nothing to build, lint, or test here. Changes are content edits to
  the JSON file(s).
- If this grows into a set of feature flags, prefer one well-named key per flag
  and document its meaning here.

## Status

Single commit history (`Add files via upload`). The current working branch for
documentation work is `claude/repo-documentation-7OhWo`.
