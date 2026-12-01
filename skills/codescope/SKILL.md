---
name: codescope
description: Run Codescope, resolve actionable findings, and move a repository to finalization.
---

# Resolve Codescope findings

Use this skill when Eli invokes `$codescope` or asks for the Codescope skill.

## Start

Read repository instructions and inspect Git status. Preserve unrelated changes. If this repository's `stage` in `../docs/repo-map.yaml` differs, set it to `codescope`. Identify the entry by repository name and `package.json` `eliware.id`. Run `npm run validate` from Docs after a map edit.

## Run Codescope

Run `codescope all`. Inspect each result and fix actionable items in scope. Run `npm test` after each iteration and commit that iteration after tests pass. Repeat until no actionable result remains or no safe fix remains.

Push the changes and run `tagit preflight` when TagIt applies. Fix actionable failures, then test, commit, push, and rerun preflight. Do not publish packages or images.

## Complete

After Codescope work and required checks pass, set this repository's Docs map stage to `finalization`. Preserve unrelated map changes. Run `npm run validate` and `npm test` from Docs. Report results, fixes, checks, and blockers.
