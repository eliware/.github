---
name: codescope
description: Run Codescope, resolve actionable findings, and move a repository to finalization.
---

# Resolve Codescope findings

Use this skill when Eli invokes `$codescope` or asks for the Codescope skill.

## Start

Read repository instructions and inspect Git status. Preserve unrelated changes. Use `$repo-map` to set this repository's `stage` to `codescope` when needed. Identify the record by repository name and `package.json` `eliware.id`.

## Run Codescope

Run `codescope all` only during this skill. Before each run, record the full commit SHA. Inspect each result and fix actionable items in scope. Run `npm test` after each iteration and commit that iteration after tests pass. Repeat until no actionable result remains or no safe fix remains.

Report the full SHA inspected by the final run, its result, and any remaining issues. Report a pass only when no actionable issue remains.

Push the changes and run `tagit preflight` when TagIt applies. Fix actionable failures, then test, commit, push, and rerun preflight. Do not publish packages or images.

## Complete

After Codescope work and required checks pass, use `$repo-map` to set this repository's stage to `finalization`. Run `npm test` in this repository. Report results, fixes, checks, and blockers.
