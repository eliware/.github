---
name: complete
description: Complete issue work, validate changes, update release notes, and close resolved issues.
---

# Complete issue work

Use this skill when Eli invokes `$complete` or asks for the complete skill.

## Check before work

Read repository instructions and inspect Git status. Preserve unrelated changes. Read the assigned issues and confirm that they apply to this repository.

For every development task, follow the rules in `@eliware/test/specs/conventions/` that apply to this repository. Read those files before editing, not only after test failures.

Do not run CodeScope during this skill. Run CodeScope only when Eli invokes `$refactor` or `$codescope`.

For npm packages, compare the latest stable Git tag with `package.json`'s version before proceeding. Ignore a leading `v` in the tag. If the versions match, stop and direct Eli to use `$bump` first.

## Complete and verify

Make only the requested issue changes and convention fixes that apply to those changes. Update `RELEASE_NOTES.md` in its existing format.

If a check finds a failure caused by your changes, fix it and rerun the check. If a check finds an unrelated existing failure, do not expand the issue scope silently. Tell Eli and ask if Eli wants it included or filed as a separate issue.

For repositories that build container images, check the Docker Engine. If the engine is stopped, start it and retry the check. Do not stop only because the engine was stopped. Build and smoke-test the image. Stop if the engine cannot start or a required image check fails.

Run all required repository checks before committing. Run `npm test` in every npm package. Fix related failures and rerun the checks before committing.

For repositories with TagIt, commit and push the changes after `npm test` and other required checks pass. Then run `tagit preflight` immediately. Preflight also runs `npm test` and waits for GitHub CI.

If preflight finds an actionable failure, fix it, rerun `npm test` and other affected checks, commit and push the fix, then rerun preflight. Stop if a failure repeats without a safe fix.

## Complete

Use `$repo-map` to set this repository's `stage` to `development` when needed. Identify the record by repository name and `package.json` `eliware.id`.

Post each resolved issue's result, commit, and validation proof as a comment. Edit the issue description only to correct or clarify its requirements. Close an issue only after its requirements and required checks pass. Keep unresolved issues open.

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
