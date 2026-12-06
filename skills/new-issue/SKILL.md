---
name: new-issue
description: Create and initialize issues other than release checklist issues.
---

# Create a new issue

Use this skill when Eli asks to create an issue. Use `$checklist` for release checklist issues.

## Confirm the repository and request

Confirm the target repository from Eli's request. If the repository is unclear, ask Eli before creating an issue.

Read the repository's `AGENTS.md`, applicable issue templates, labels, and issue types. Follow all applicable rules in `eliware/test/specs/conventions/`.

Search the target repository's open issues for a matching request. If a likely match exists, show Eli its link and ask before creating a duplicate.

## Prepare the issue

Write an action-oriented title. Keep one outcome in one repository. Use the repository's issue template when one applies.

If no template applies, include a goal or outcome and verifiable acceptance criteria. Add scope and links to related issues when they clarify the work.

Use a verified GitHub dependency relationship when another issue blocks progress. Use an ordinary issue link for related work that does not block progress.

Do not add unrequested work, unsupported assumptions, secrets, or private data to the issue.

## Set issue metadata

Choose an issue type that fits the work. Use `Task`, `Bug`, `Feature`, `Incident`, `Release`, or `Epic` when available.

Use existing repository labels that fit the issue. Add one relevant `area:` label when the repository has area labels. Do not invent labels.

Read `gh api orgs/eliware/issue-fields` to find current organization field names, types, and options. Do not reuse stored field IDs.

Set `Urgency` and `Importance` for every issue. Choose `Urgency` by how soon the team must act. Choose `Importance` by the impact if the work remains incomplete.

Use `Critical` importance when failure creates severe service, security, or release risk. Use `High` for major user or cross-repository impact. Use `Medium` for normal planned value. Use `Low` for limited or optional value.

Set `Effort` to `High`, `Medium`, or `Low` when the issue scope supports an estimate. Do not confuse effort with importance.

Set `Agent` to the AI role for the next action when it is clear. If no role is clear, leave `Agent` and `Contact` blank and use the repository's existing label for unassigned work.

Set `Contact` to a valid `codex://threads/<thread-id>` URI only when it points to a thread that contains relevant work.

Set `Start date` and `Target date` only when Eli provides or approves those dates. Do not use the issue creation date as a start date.

Set other custom fields only when the issue provides enough information. Do not guess field values.

## Create and verify the issue

Create the issue in the confirmed repository with `gh issue create --repo`. Set its title, body, issue type, and labels.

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

State if GitHub could not create the issue. Never report success when creation or metadata verification fails.
