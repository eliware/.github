---
name: refactor
description: Apply actionable Codescope refactoring findings, then move the repository to the Codescope stage.
---

# Refactor a repository

Use this skill when Eli invokes `$refactor` or asks for the refactor skill.

## Start

Read repository instructions and inspect Git status. Preserve unrelated changes. Set this repository's `stage` to `refactoring` in `../docs/repo-map.yaml`. The map schema uses `refactoring` for this stage.

Identify the entry by repository name and `package.json` `eliware.id`. Change no other entry. Run `npm run validate` from Docs.

## Refactor

Run `codescope refactor` only during this skill. Before each run, record the full commit SHA. Inspect each result and fix actionable items in scope. Run `npm test` after each iteration and commit that iteration after tests pass. Repeat until no actionable result remains or no safe fix remains.

Report the full SHA inspected by the final run, its result, and any remaining issues. Report a pass only when no actionable issue remains.

Push the refactor changes and run `tagit preflight` when TagIt applies. Fix actionable failures, then test, commit, push, and rerun preflight. Do not publish packages or images.

## Complete

After refactoring and required checks pass, set this repository's Docs map stage to `codescope`. Preserve unrelated map changes. Run `npm run validate` and `npm test` from Docs. Report the results, changes, checks, and blockers.
