---
name: fix-blockers
description: Resolve release blockers and prepare the candidate for required inspection.
---

# Fix release blockers

Use this skill when Eli invokes `$fix-blockers` or asks to resolve release blockers.

## Start

Read repository instructions and inspect Git status. Preserve unrelated changes.

You may revise a local commit before its first push. Do not rewrite a commit after you push it. Do not force-push. Push later fixes as new commits.

Use `$repo-map` to find this repository by its full name and set its `stage` to `finalization` when needed.

Use the numeric ID from the database row that matches the repository name. Use that ID as the authoritative Eliware ID. Do not change the database ID.

## Resolve blockers

Confirm the current repository from its Git root and `origin` remote.

Work only in the confirmed target repository. Use linked issues and references to other repositories as context only. They do not authorize changes to those repositories or issues. Report cross-repository work to Eli and wait for a separate assignment.

From the CEO repository root, run `npm run issues -- --include-low --include-blocked --repo eliware/repository-name` with the confirmed repository name. Check the command exit status.

When the report command fails, report the error. Do not report zero open issues after this error.

Inspect each open issue. Fix only issues that prevent this release, as shown by repository tests, specifications, or release requirements. Keep unrelated issues open.

Translate every blocker pass criterion into an observable result. Reproduce the failing user path before the fix when practical. Run the same path after the fix and inspect its output or resulting state.

For reports, commands, generated documents, and other user-visible outputs, run the actual entry point with representative input. Confirm that the result meets the blocker criteria.

For the end-to-end behavior check, mock only external boundaries. Do not mock the changed code or its internal call chain as the only proof that the user path works.

Before you run a live command, inspect its effects. Run a read-only command when the task permits it and access is available. Keep private output out of issue comments and reports.

When a command writes external data, sends messages, publishes, deploys, or may cost money, use a test environment or ask Eli before you run it.

If no safe path can verify a blocker criterion, keep the candidate in finalization and tell Eli what remains unverified. Do not send the candidate to Marketing or QA or mark the blocker resolved from mocks or unrelated tests.

Fix every defect exposed during blocker work. Fix other defects when QA will reject the candidate unless you correct them before Marketing and QA inspect it again.

Do not send a candidate to Marketing or QA while a known release-blocking defect remains.

Run required repository checks and `npm test` after fixes. Then run one full smoke test for each applicable published artifact before committing.

For repositories ending in `-template`, mark deployment as not applicable. Skip published-artifact smoke tests.

For templates, keep applicable publication checks and the approved publication workflow.

For `ghcr-published` packages, check Docker Engine. Start it if stopped. Build the candidate image and run it with its configured `ENTRYPOINT` and `CMD`. Verify full application startup and documented readiness or one core user path. Do not override the entrypoint. Do not count helper-module tests as full smoke tests.

For `npm-published` packages, pack the candidate and install that tarball in a disposable consumer. Verify documented public entrypoints and one core user path. Do not count `npm test`, package packing alone, or source-only imports as full smoke tests.

Record the candidate SHA, artifact identity, exact smoke command, exercised path, result, and sanitized logs. If a check fails, fix the cause and rerun `npm test` and full smoke before committing. If Docker Engine cannot start or smoke fails, keep the candidate in finalization and report the blocker.

Commit and push the fixes after required checks pass. Run `tagit preflight` immediately after the push when TagIt applies. Confirm that the pushed `HEAD` matches the SHA that preflight validated.

If preflight finds an actionable failure, fix it, rerun `npm test`, the applicable full smoke test, and affected checks, commit and push the fix, then rerun preflight. Report a blocker when a failure repeats without a safe fix.

Update each resolved issue with the fix, exact validation command, representative input, observed output, and validation proof. Close it only after its requirements pass. Keep unresolved and unrelated issues open.

On Windows, write multiline issue comments in a single-quoted PowerShell here-string and pass a temporary file with `gh issue comment --body-file`. For issue bodies, use `gh issue edit --body-file`. Do not put multiline text inside a quoted `powershell -Command` argument.

```powershell
$comment = @'
Resolved the blocker.

- Commit: `FULL_SHA`
- Validation: `npm test` passed.
'@
$commentPath = Join-Path $env:TEMP ("eliware-blocker-{0}.md" -f [guid]::NewGuid())
try {
    Set-Content -LiteralPath $commentPath -Value $comment -Encoding utf8NoBOM
    gh issue comment 123 --repo eliware/repository --body-file $commentPath
    if ($LASTEXITCODE -ne 0) { throw 'Issue update failed.' }
} finally {
    Remove-Item -LiteralPath $commentPath -ErrorAction SilentlyContinue
}
```

Update the release checklist with the full pushed candidate SHA, issue results, checks, CI, and preflight proof. Confirm that the candidate matches the pushed `HEAD` after every fix.

When the candidate changes, mark prior Marketing and QA results incomplete until reviewers inspect the new candidate.

## Complete

After all release blockers pass required checks, run `npm test` in this repository and record the result in the checklist.

Use `$repo-map` to find this repository by its full name. Use the numeric ID from the matching database row. Do not change the database ID.

Set `stage` to `dba` when `database` applies. Set `stage` to `marketing` when DBA sign-off does not apply.

Report resolved release blockers, remaining blockers, unrelated open issues, the full candidate SHA, checks, preflight results, and repo-map stage.

Do not publish or deploy. Eli directs required inspections and approvals.
