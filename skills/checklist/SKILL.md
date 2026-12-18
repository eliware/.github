---
name: checklist
description: Open a project release checklist and record verified readiness proof.
---

# Open a release checklist

Use this skill when the project dev agent opens a release checklist at Eli's direction.

## Start the workflow

Before task work, use `$repo-map` to inspect the repository record.

Set `stage` to `finalization` when needed. Verify the saved stage before continuing.

Keep the current stage when a required check fails.

## Prepare the issue

Read the project instructions, inspect Git status, and confirm the repository, package, version, target branch, scope, and applicable profiles.

Open one release checklist issue in the project repository at Eli's direction. Use the [release checklist template](../../.github/ISSUE_TEMPLATE/release-checklist.yml).

For repositories ending in `-template`, mark deployment and published-artifact smoke as not applicable.

For templates, follow the approved publication workflow when the package profile requires publication.

Keep release scope, candidate SHA, project readiness, and project records in the initial issue body. Keep DBA, Marketing, QA, DevOps, and GitOps results in separate role comments. Keep all role results out of the issue body.

Work only in the confirmed project repository and checklist. Use linked issues as context only. They do not authorize changes to those repositories or issues. Report cross-repository work to Eli.

On Windows, use a single-quoted PowerShell here-string for multiline issue bodies or comments. Write the text to a temporary file and pass it with `--body-file`. Do not embed issue text in a quoted `powershell -Command` argument.

Do not replace the full issue body to update a role result. Each role posts a comment when its work starts, then edits only that comment.

Use these exact comment markers so each role can find its comment:

- DBA: `<!-- eliware-release-checklist:dba -->`
- Marketing: `<!-- eliware-release-checklist:marketing -->`
- QA: `<!-- eliware-release-checklist:qa -->`
- DevOps: `<!-- eliware-release-checklist:devops -->`
- GitOps: `<!-- eliware-release-checklist:gitops -->`

Post a role comment with `gh issue comment --body-file` when its marker is missing. When the marker exists once, edit that comment by its ID with the GitHub API. Confirm that the authenticated user authored it first. Stop if the marker appears more than once or a different user authored it. Do not edit comments for other roles.

After updating a role comment, read the saved comment by ID. Confirm its marker, role heading, candidate SHA, result, and records. Keep unrelated comments and the issue body unchanged.

Use this PowerShell example to find and edit one role comment. Set `$roleMarker` and `$roleBody` for the current role.

```powershell
$owner = 'eliware'
$repository = 'repository'
$issueNumber = 123
$roleMarker = '<!-- eliware-release-checklist:dba -->'
$roleBody = @'
<!-- eliware-release-checklist:dba -->

## DBA review

Candidate SHA:
Result:
Checks and findings:
Blocker links:
'@
$comments = @(gh api "repos/$owner/$repository/issues/$issueNumber/comments" --paginate --jq '.[] | {id, body, author: .user.login}' | ConvertFrom-Json)
if ($LASTEXITCODE -ne 0) { throw 'Could not read checklist comments.' }
$matches = @($comments | Where-Object { $_.body.Contains($roleMarker) })
if ($matches.Count -gt 1) { throw 'The role marker appears in multiple comments.' }

if ($matches.Count -eq 0) {
    $bodyPath = Join-Path $env:TEMP ("eliware-checklist-role-{0}.md" -f [guid]::NewGuid())
    try {
        Set-Content -LiteralPath $bodyPath -Value $roleBody -Encoding utf8NoBOM
        gh issue comment $issueNumber --repo "$owner/$repository" --body-file $bodyPath
        if ($LASTEXITCODE -ne 0) { throw 'Could not create the role comment.' }
    } finally {
        Remove-Item -LiteralPath $bodyPath -ErrorAction SilentlyContinue
    }
} else {
    $comment = $matches[0]
    $login = gh api user --jq .login
    if ($LASTEXITCODE -ne 0) { throw 'Could not identify the authenticated user.' }
    if ($comment.author -ne $login) { throw 'The existing role comment belongs to another user.' }
    $payloadPath = Join-Path $env:TEMP ("eliware-checklist-role-{0}.json" -f [guid]::NewGuid())
    try {
        @{ body = $roleBody } | ConvertTo-Json -Compress | Set-Content -LiteralPath $payloadPath -Encoding utf8NoBOM
        gh api --method PATCH "repos/$owner/$repository/issues/comments/$($comment.id)" --input $payloadPath
        if ($LASTEXITCODE -ne 0) { throw 'Could not update the role comment.' }
    } finally {
        Remove-Item -LiteralPath $payloadPath -ErrorAction SilentlyContinue
    }
}

$verifiedComments = @(gh api "repos/$owner/$repository/issues/$issueNumber/comments" --paginate --jq '.[] | {id, body, author: .user.login}' | ConvertFrom-Json)
if ($LASTEXITCODE -ne 0) { throw 'Could not verify checklist comments.' }
$verified = @($verifiedComments | Where-Object { $_.body.Contains($roleMarker) })
if ($verified.Count -ne 1 -or $verified[0].body -ne $roleBody) {
    throw 'The role comment update could not be verified.'
}
```

Set the title to include the release version.

Keep the candidate SHA empty until project checks pass. Then record the full pushed SHA and update it after every candidate change.

Create a DBA comment only when the `database` profile applies or Eli requests the check. When the check does not apply, record why in Project records.

Create a GitOps comment only when `ghcr-published` applies, the repository is not a template, and a matching deployment exists.

When a non-template package includes `ghcr-published` in `package.json` `eliware.apply`, check `/eliware/gitops-k8s` for a matching deployment. Record the lookup result in Project records when no matching deployment exists.

For a template repository, record that GitOps deployment does not apply. Do not require or create a matching deployment.

When a matching deployment exists, inspect the candidate and add deployment notes to Project records before role inspections start. List required image, configuration, secret-name, UID/GID, port, health, or runtime changes. Do not include secret values. State when no special deployment changes apply.

When a matching deployment exists, tell GitOps to record the applied image pin and configuration changes in its comment.

## Record project readiness

Mark each candidate-specific check complete only when the issue links proof for the current candidate. Record project issues, required documentation, refactoring, CodeScope, `npm test`, CI, TagIt preflight, and full smoke results for applicable published artifacts.

For a singleton Discord bot, build the candidate image and run its configured command without credentials.

Accept the expected failure for missing Discord or SQL configuration only when no imports are missing.

Record the command, image identity, sanitized output, and result. Mark connected readiness unverified.

Do not start a second production bot for smoke verification.

For other non-template `ghcr-published` packages, require full smoke of the candidate image with its configured `ENTRYPOINT` and `CMD`. Verify application startup and documented readiness or one core user path.

For a non-template `npm-published` package, install the candidate tarball in a disposable consumer. Verify documented public entrypoints and one core user path. Helper-module tests, package packing alone, source-only imports, and `npm test` do not count.

For a template repository, record published-artifact smoke as not applicable.

Read earlier messages in this chat for smoke proof. Accept proof only when it identifies the exact candidate SHA, artifact, command, path, result, and sanitized logs.

If proof is missing, incomplete, failed, or mismatched, run full smoke and record its result in the checklist. If smoke fails, record the blocker and keep the checklist open. Do not mark project readiness complete until each required smoke passes.

Read earlier messages in the current chat for the final `$refactor` and `$codescope` reports.

For infrastructure repositories or workspaces without scripts or JavaScript code, mark `codescope refactor` as not applicable only when the inventory confirms the scope.

Record the repository inventory and applicable configuration in Project records. Require the separate `codescope all` report regardless of refactor applicability.

Follow the [inspection policy](../../docs/inspection-policy.md). Require separate native CodeScope reports for new inspections.

Preserve the attribution of prior valid inspections.

Record the actual inspector, report name, scope, full inspected SHA, and final result for each check. These reports can identify commits before the release candidate.

Do not infer a result or SHA from Git history. Do not run or rerun CodeScope during checklist work. If proof or authorization remains missing or ambiguous, mark the affected check unverified and tell Eli what is missing.

Keep the candidate SHA empty until all required candidate checks pass. Confirm that the full candidate SHA matches the pushed `HEAD`. Update the candidate after every change and rerun affected checks against the new candidate.

If a check fails, record the blocker and keep the issue open. Eli coordinates the required reviews. Do not route work through the COO.

After all applicable candidate checks and smoke tests pass, run `npm test` in the project repository. Record the result in the checklist.

After the post-readiness test passes, use `$repo-map` to find this repository by its full name. Use the numeric ID from the matching database row. Do not change the database ID.

Set `stage` to `dba` when `database` applies. Set it to `marketing` when `database` does not apply.

Keep the checklist open for DBA, Marketing, QA, release, and any required GitOps work. Report the issue link, full candidate SHA, repo-map stage, proof links, role comments, and remaining checks to Eli.

## Verify the final stage

When all required checks pass, use `$repo-map` to inspect the repository record.

Set `stage` to `dba` when the database profile applies. If the database profile does not apply, set it to `marketing`. Verify the saved stage and report it.

If a required check fails, keep the current stage and report the blocker.
