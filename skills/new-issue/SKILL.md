---
name: new-issue
description: Create and initialize issues other than release checklist issues.
---

# Create a new issue

Use this skill when Eli asks to create an issue. Use `$checklist` for release checklist issues.

## Scope

Create and verify the issue only. Do not modify repository files, run project tests, commit, push, or run TagIt preflight while creating an issue.

Stop after verifying the issue and reporting its link and metadata.

## Confirm the repository and request

Confirm the target repository from Eli's request. If the repository is unclear, ask Eli before creating an issue.

Read the repository's `AGENTS.md`, applicable issue templates, labels, and issue types. Follow all applicable rules in `eliware/test/specs/conventions/`.

Inspect the target repository's open issues for a matching request. If one exists, show Eli its link and ask before creating a duplicate.

## Prepare the issue

Write an action-oriented title. Keep one code or documentation outcome in the confirmed repository. Use the repository's issue template when one applies.

Keep development issue scope inside that repository. Do not include release, package or image publication, deployment, or production validation in pass criteria. Keep those actions in the release checklist and role workflows.

Use linked issues and references to other repositories as context only. They do not authorize changes outside the target repository. Report related work to Eli for a separate assignment.

If no template applies, include a goal or outcome and checks that show the work is done. Add scope and related issue links when they add context.

Use a verified GitHub dependency relationship when one issue prevents progress on this issue. Use an ordinary issue link for other related work.

Do not add unrequested work, unsupported assumptions, secrets, or private data to the issue.

## Set issue metadata

Select an issue type that suits the work. Use `Task`, `Bug`, `Feature`, `Incident`, `Release`, or `Epic` when available.

Use existing repository labels that match the issue. Add one related `area:` label when the repository has area labels. Do not invent labels.

Read `gh api orgs/eliware/issue-fields` to find current organization field names, types, and options. Do not use stored field IDs.

Set `Urgency` and `Importance` for every issue. Select `Urgency` by the time available to start. Select `Importance` by the result if work stays incomplete.

Use `Critical` importance when failure risks an outage, data exposure, or release failure. Use `High` for major user or cross-repository effect. Use `Medium` for standard planned value. Use `Low` for small or optional value.

Set `Effort` to `High`, `Medium`, or `Low` when the issue scope supports an estimate. Do not confuse this estimate with importance.

Set `Agent` to the AI role for the upcoming action when known. If the role is unknown, keep `Agent` and `Contact` blank and use the repository's label for unassigned work.

Set `Contact` to a valid `codex://threads/<thread-id>` URI only when it points to a Codex chat with related work.

Set `Start date` and `Target date` only when Eli provides or approves those dates. Do not use the issue creation date as a start date.

Set other custom fields only when issue details support a value. Do not guess field values.

## Create and verify the issue

Create the issue in the confirmed repository with `gh issue create --repo`. Set its title, body, issue type, and labels.

On Windows, write multiline issue text in a single-quoted PowerShell here-string. Save it to a temporary file and pass it with `--body-file`. Do not nest issue text inside a quoted `powershell -Command` argument.

```powershell
$title = 'Add the requested check'
$body = @'
## Outcome

Add the requested check.

## Pass criteria

- Verify the check reports the expected result.
'@
$bodyPath = Join-Path $env:TEMP ("eliware-issue-{0}.md" -f [guid]::NewGuid())
try {
    Set-Content -LiteralPath $bodyPath -Value $body -Encoding utf8NoBOM
    gh issue create --repo eliware/repository --title $title --body-file $bodyPath
    if ($LASTEXITCODE -ne 0) { throw 'Issue creation failed.' }
} finally {
    Remove-Item -LiteralPath $bodyPath -ErrorAction SilentlyContinue
}
```

After creation, set custom fields through `repos/eliware/<repository-name>/issues/<number>/issue-field-values`. Use the field IDs and options from the current organization field list.

Add verified GitHub dependency relationships when they apply. Verify the issue type, labels, custom fields, and dependency links after each update.

If a field update fails after GitHub creates the issue, update that issue. Do not create a second issue. Report any field or relationship that you could not set.

## Report the result

Report each created issue in this format:

- `Created: [eliware/repository#number — title](issue-url) · YYYY-MM-DD`
- `Type: value · Labels: values`
- `Urgency/Importance: value/value · Effort: value`
- `Agent/Contact: values or not set`
- `Dates: start or not set · target or not set`
- `Blocked by: issue links or none`

State if GitHub could not create the issue. Do not report success when creation or metadata verification fails.
