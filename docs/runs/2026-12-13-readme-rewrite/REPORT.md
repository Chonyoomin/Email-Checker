# README rewrite review

2026-12-13. The independent reviewer approved the documentation change.

## Changes

- [README](../../../README.md) now covers the app, use cases, setup and usage,
  and Mermaid flows for preview, scanning, and opt-in feedback.
- [Setup](../../SETUP.md#fast-checks) now holds the verification commands.
  Contributor and workflow references point to the current instructions.

## Findings and verification

- Review confirmed both corrections. The scan flow checks extraction before the
  model context limit, and feedback instructions match the eligible result labels.
  No findings remain open.
- `node --test tests/ui/*.cjs` passed all 36 tests. `git diff --check` passed.
- Reviewed 13 local links and anchors, parsed 10 PowerShell blocks, checked both
  diagrams for connected and defined nodes, and found no stale README anchors.
- Mermaid rendering remains unverified. The full Python suite, installation,
  checkpoint download, real inference, and live Gmail checks were unrun.

## Next action

The README rewrite is complete. Continue project work when the owner supplies
another bounded task.
