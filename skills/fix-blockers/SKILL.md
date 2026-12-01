---
name: fix-blockers
description: Resolve release blockers and prepare the candidate for required inspection.
---

# Fix release blockers

Use this skill when Eli invokes `$fix-blockers` or asks to resolve release blockers.

## Start

Read repository instructions and inspect Git status. Preserve unrelated changes. Set this repository's `stage` to `finalization` in `../docs/repo-map.yaml`. Identify the entry by repository name and `package.json` `eliware.id`. Run `npm run validate` and `npm test` from Docs after editing the map.

## Resolve blockers

List open issues in the current repository. Fix only issues that prevent this release and that repository proof supports. Keep unrelated issues open.

Run `npm test` after fixes. Commit and push fixes after required checks pass. Run `tagit preflight` when TagIt applies. Fix actionable failures, then retest, commit, push, and rerun preflight.

Update each resolved issue with the fix and validation proof. Close it only after its requirements pass. Keep unresolved issues open. Update the release checklist with the new candidate SHA and results. Keep Marketing and QA results incomplete if the candidate changed.

## Complete

After all blocker issues are resolved, set this repository's Docs map stage to `dba` if a DBA must sign off. If not, set it to `marketing`. Use the `database` profile to confirm DBA sign-off. Preserve unrelated map changes and run `npm run validate` and `npm test` from Docs. Report resolved and remaining blockers, candidate SHA, checks, and map stage.

Do not publish or deploy. Eli directs required inspections and approvals.
