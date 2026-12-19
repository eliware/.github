---
name: repo-map
description: Query and update repository records with the repo-map CLI, using direct MySQL only when the CLI cannot complete an approved operation.
---

# Manage the repository map

Use this skill when Eli asks you to query or update the repository map. Use it when a separate active skill names a repository map operation.

## Database authority

The numeric `repositories.id` value is the authoritative Eliware ID. The database row ID and Eliware ID must always match.

Match package IDs written as `E-<id>` and IDs in `specs/directives.yaml` to `repositories.id`. Match default port numbers to that ID when repository conventions require it.

When a repository file has a different ID, update the file to match the database. Do not change a database ID to match a repository file.

Do not change database values unless Eli asks for the change or the active skill names the exact fields. Change only those named fields.

When the current task does not include correcting mismatched files, report the mismatch without expanding the task.

## Schema reference

The `repositories` table has `id`, `repository`, `released_version`, `development_version`, `stage`, `description`, `visibility`, `created_at`, and `updated_at` fields. The `visibility` field appears after `description` and before `created_at`.

The `repositories.id` field is an integer primary key. The `repository` field is the unique full name, such as `eliware/discord`. This table has no `name` or `package_id` field.

The `visibility` field is an enum with `public` and `private` values. It defaults to `private` and records the repository's GitHub visibility.

The `stage` field accepts `not started`, `development`, `refactoring`, `codescope`, `finalization`, `dba`, `marketing`, `qa`, `release`, `deploy`, or `complete`.

The `keywords` table has `repository_id` and `keyword` fields. The `profiles` table has a `profile` field. The `repository_profiles` table has `repository_id` and `profile` fields.

The `dependencies` table has `repository_id` and `dependency_id` fields. Both fields reference `repositories.id`. The first field identifies the dependent repository.

The `exemptions` table has `id`, `repository_id`, `rule_id`, `reason`, `approver`, `created_at`, and `expires_at` fields. The `exemption_paths` table has `id`, `exemption_id`, and `path` fields.

The `exemption_advisories` table has `exemption_id` and `advisory_id` fields. Inspect the schema before using fields that this list does not include.

## Use the repository map CLI

Use the globally available `repo-map` command for reads and changes first. Run `repo-map --help` to inspect supported commands.

Run `repo-map doctor` to check the connection when a command fails. Read records with `repo-map list --json`, `repo-map pending --json`, or `repo-map inspect owner/repository --json`. Replace `owner/repository` with the full name.

Use `repo-map profiles --json` and `repo-map stages --json` to inspect allowed values. Use `repo-map history ID --json` to inspect recorded changes.

Before changing a record, inspect its full name and numeric ID. Match the ID to the repository conventions. Use only the fields that the task authorizes.

## Preview and apply changes

Use the administrator token only in the approved environment. Keep tokens out of commands, logs, and Git.

Prepare one JSON input file outside Git. Use `--stdin` for input from a pipeline. Do not use both input methods.

For an update, include the verified ID and only the approved fields. The example uses ID 1234.

```json
{ "id": 1234, "fields": { "stage": "development" } }
```

Preview the change and save the signed plan outside Git.

```powershell
repo-map update --input $inputFile --preview --json | Set-Content -Encoding utf8 $planFile
```

Inspect the target and every proposed difference. Stop if the plan differs from the request. Keep the plan private.

Apply the saved plan with a unique request ID.

```powershell
repo-map update --apply $planFile --request-id $requestId --json
```

Use one request ID for each approval. If the response is missing, check the record and history. Retry with the same plan and ID.

Approvals expire after five minutes. If the record changed or the approval expired, read the record again and request a new preview.

Include the snapshot revision as `expectedRevision` when the change must reject changes since the snapshot. Do not bypass a conflict with direct SQL.

Inspect the record after applying the plan. Remove temporary input and plan files when verification is complete.

## Failed and uncertain changes

If an apply fails, the transaction discards its business changes. The audit record can record the failed request.

If the outcome is uncertain, inspect the record and history before retrying. Use the same request ID and signed plan for a safe retry.

To restore prior values after a commit, request a new approved preview for the affected fields. Apply the new plan with a new request ID.

Preserve audit records. Do not use direct SQL to change committed values or bypass a conflict.

## Other CLI operations

Use the same preview and apply process with the matching command and input.

- Use `keywords` or `profiles-set` with `id`, `mode`, and `values`. Modes are `add`, `remove`, and `replace`.
- Use `dependency` with `id`, `dependency_id`, and `mode`. Include `confirm: true` for removal.
- Use `exemption` with `id`, `mode`, and `exemption`. Modes are `create`, `edit`, and `revoke`.
- Include `confirm: true` for revocation. Include `confirmScope: true` only if Eli approved clearing path limits.
- Omit exemption paths or advisories to preserve them. Do not broaden an exemption without Eli's approval.
- Use `archive` or `restore` only when Eli authorizes the change.

Use `repo-map progress VERSION` for exact version coverage. Add `--line` for a major and minor release line.

Use `order`, `ready`, or `blocked` with `--targets FILE` for release planning. Include each candidate's full SHA and package identity.

Use `--policy FILE` with approved deployment records when the task requires deployment coverage. Publication alone does not verify deployment.

## Use direct MySQL only as a fallback

If the CLI is unavailable, fails because the server is unavailable, or lacks the required operation, use the configured MySQL client for the approved task. Record why you needed the fallback. Do not bypass an access denial, validation failure, or conflicting change. Resolve the cause first.

### Fallback SQL rules

Use SQL only under the fallback conditions above. Apply these rules to every SQL example or operation.

- Record the CLI failure or unsupported operation before using MySQL.
- Use the configured `mysql -D repo_map` connection. Keep credentials out of commands and files.
- Resolve the full repository name and confirm exactly one matching ID.
- Match the ID and full name in repository updates. Resolve related IDs before changing linked records.
- Use a transaction for related changes. Check row counts and saved values before committing.
- Stop on a conflict, validation failure, or access denial. Resolve the cause through the CLI.
- For PowerShell queries, use a single-quoted here-string. Pipe the query to `mysql -D repo_map`.

The CLI supports repository fields, keywords, profiles, dependencies, and exemptions. Use its signed preview and apply process when available.

When the CLI lacks a required operation, inspect the schema before writing SQL. Use only the fields and scope that Eli approved.

When a connection closes before `COMMIT`, MySQL discards uncommitted changes. Inspect saved values after any uncertain result.
