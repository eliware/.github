---
name: fix-blockers
description: Resolve release blockers and prepare the candidate for required inspection.
---

# Fix release blockers

Use this skill when Eli invokes `$fix-blockers` or asks to resolve release blockers.

## Start

Read repository instructions and inspect Git status. Preserve unrelated changes.

Use `$repo-map` to find this repository by its full name and set its `stage` to `finalization` when needed.

Use the numeric ID from the database row that matches the repository name. Use that ID as the authoritative Eliware ID. Do not change the database ID.

## Resolve blockers

Confirm the current repository from its Git root and `origin` remote.

From the CEO repository root, run `npm run issues -- --include-low --include-blocked --repo eliware/repository-name` with the confirmed repository name. Check the command exit status.

When the report command fails, report the error. Do not report zero open issues after this error.

Inspect each open issue. Fix only issues that prevent this release, as shown by repository tests, specifications, or release requirements. Keep unrelated issues open.

Fix every defect exposed during blocker work. Fix other defects when QA will reject the candidate unless you correct them before Marketing and QA inspect it again.

Do not send a candidate to Marketing or QA while a known release-blocking defect remains.

Run required repository checks and `npm test` after fixes. Fix related failures and rerun affected checks.

Commit and push the fixes after required checks pass. Run `tagit preflight` immediately after the push when TagIt applies. Confirm that the pushed `HEAD` matches the SHA that preflight validated.

If preflight finds an actionable failure, fix it, rerun `npm test` and affected checks, commit and push the fix, then rerun preflight. Report a blocker when a failure repeats without a safe fix.

Update each resolved issue with the fix and validation proof. Close it only after its requirements pass. Keep unresolved and unrelated issues open.

Update the release checklist with the full pushed candidate SHA, issue results, checks, CI, and preflight proof. Confirm that the candidate matches the pushed `HEAD` after every fix.

When the candidate changes, mark prior Marketing and QA results incomplete until reviewers inspect the new candidate.

## Complete

After all release blockers pass required checks, run `npm test` in this repository and record the result in the checklist.

Use `$repo-map` to find this repository by its full name. Use the numeric ID from the matching database row. Do not change the database ID.

Set `stage` to `dba` when `database` applies. Set `stage` to `marketing` when DBA sign-off does not apply.

Report resolved release blockers, remaining blockers, unrelated open issues, the full candidate SHA, checks, preflight results, and repo-map stage.

Do not publish or deploy. Eli directs required inspections and approvals.
