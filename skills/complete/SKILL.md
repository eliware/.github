---
name: complete
description: Complete issue work, validate changes, update release notes, and close resolved issues.
---

# Complete issue work

Use this skill when Eli invokes `$complete` or asks for the complete skill.

## Start the workflow

Before task work, use `$repo-map` to inspect the repository record.

Set `stage` to `development` when needed. Verify the saved stage before continuing.

Keep the current stage when a required check fails.

## Check before work

Read repository instructions and inspect Git status. Preserve unrelated changes. Read the assigned issues and confirm that they apply to this repository.

You may revise a local commit before its first push. Do not rewrite a commit after you push it. Do not force-push. Push later fixes as new commits.

Work only in the confirmed target repository. Use linked issues and references to other repositories as context only. They do not authorize changes to those repositories or issues. Report cross-repository work to Eli and wait for a separate assignment.

For every development task, follow the rules in `@eliware/test/specs/conventions/` that apply to this repository. Read those files before editing, not only after test failures.

Do not run CodeScope during this skill. Run CodeScope only when Eli invokes `$refactor` or `$codescope`.

For npm packages, compare the latest stable Git tag with `package.json`'s version before proceeding. Ignore a leading `v` in the tag. If the versions match, stop and direct Eli to use `$bump` first.

## Complete and verify

Make only the requested issue changes and convention fixes that apply to those changes. Update `RELEASE_NOTES.md` in its existing format.

Translate every pass criterion into an observable result. Run the changed user path and inspect its output or resulting state before calling the issue complete.

For reports, commands, generated documents, and other user-visible outputs, run the actual entry point with representative input. Inspect the produced result against the issue requirements.

For the end-to-end behavior check, mock only external boundaries. Do not mock the changed code or its internal call chain as the only proof that the user path works.

Before you run a live command, inspect its effects. Run a read-only command when the task permits it and access is available. Keep private output out of issue comments and reports.

When a command writes external data, sends messages, publishes, deploys, or may cost money, use a test environment or ask Eli before you run it.

If no safe path can verify a pass criterion, keep the issue open and tell Eli what remains unverified. Do not claim the issue is resolved from mocks or unrelated tests.

If a check finds a failure caused by your changes, fix it and rerun the check. If a check finds an unrelated existing failure, do not expand the issue scope silently. Tell Eli and ask if Eli wants it included or filed as a separate issue.

Run all required repository checks. Run `npm test` in every npm package. Then run one full smoke test for each applicable published artifact before committing.

For repositories ending in `-template`, mark deployment as not applicable. Skip published-artifact smoke tests.

For templates, keep applicable publication checks and the approved publication workflow.

For `ghcr-published` packages, check Docker Engine. Start it if stopped. Build the candidate image and run it with its configured `ENTRYPOINT` and `CMD`. Verify full application startup and documented readiness or one core user path. Do not override the entrypoint. Do not count helper-module tests as full smoke tests.

For `npm-published` packages, pack the candidate and install that tarball in a disposable consumer. Verify documented public entrypoints and one core user path. Do not count `npm test`, package packing alone, or source-only imports as full smoke tests.

Record the candidate SHA, artifact identity, exact smoke command, exercised path, result, and sanitized logs. If a check fails, fix the cause and rerun `npm test` and full smoke before committing. If Docker Engine cannot start or smoke fails, stop and report the blocker.

For repositories with TagIt, commit and push the changes after `npm test` and other required checks pass. Then run `tagit preflight` immediately. Preflight also runs `npm test` and waits for GitHub CI.

If preflight finds a failure, fix it. Rerun `npm test`, full smoke, and affected checks. Commit and push the fix. Then rerun preflight. Stop if a failure repeats without a safe fix.

## Complete

Use `$repo-map` to set this repository's `stage` to `development` when needed. Identify the record by repository name and `package.json` `eliware.id`.

Post each resolved issue's result, commit, exact validation command, representative input, observed output, and validation proof as a comment. Edit the issue description only to correct or clarify its requirements. Close an issue only after its requirements and required checks pass. Keep unresolved issues open.

On Windows, put multiline comments in a single-quoted PowerShell here-string, save them to a temporary file, and pass the file with `gh issue comment --body-file`. Do not nest issue text inside a quoted `powershell -Command` argument.

```powershell
$comment = @'
Resolved the requested change.

- Commit: `FULL_SHA`
- Validation: `npm test` passed.
'@
$commentPath = Join-Path $env:TEMP ("eliware-comment-{0}.md" -f [guid]::NewGuid())
try {
    Set-Content -LiteralPath $commentPath -Value $comment -Encoding utf8NoBOM
    gh issue comment 123 --repo eliware/repository --body-file $commentPath
    if ($LASTEXITCODE -ne 0) { throw 'Issue comment failed.' }
} finally {
    Remove-Item -LiteralPath $commentPath -ErrorAction SilentlyContinue
}
```

Do not create tags, publish packages or images, or deploy services unless Eli asks.

## Verify the final stage

When all required checks pass, use `$repo-map` to inspect the repository record.

Set `stage` to `development` after all required checks pass. Verify the saved stage and report it.

If a required check fails, keep the current stage and report the blocker.
