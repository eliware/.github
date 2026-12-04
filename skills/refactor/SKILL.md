---
name: refactor
description: Apply actionable Codescope refactoring findings, then move the repository to the Codescope stage.
---

# Refactor a repository

Use this skill when Eli invokes `$refactor` or asks for the refactor skill.

## Start

Read repository instructions and inspect Git status. Preserve unrelated changes. Use `$repo-map` to set this repository's `stage` to `refactoring`.

Identify the record by repository name and `package.json` `eliware.id`. Update no other record.

## Refactor

Run `codescope refactor` only during this skill. Before each run, record the full commit SHA. Inspect each result and fix actionable items in scope. Run `npm test` after each iteration and commit that iteration after tests pass. Repeat until no actionable result remains or no safe fix remains.

Report the full SHA inspected by the final run, its result, and any remaining issues. Report a pass only when no actionable issue remains.

Push the refactor changes and run `tagit preflight` when TagIt applies. Fix actionable failures, then test, commit, push, and rerun preflight. Do not publish packages or images.

## Complete

After refactoring and required checks pass, use `$repo-map` to set this repository's stage to `codescope`. Run `npm test` in this repository. Report the results, changes, checks, and blockers.
