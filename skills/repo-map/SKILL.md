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

## Connect to MySQL

The `mysql -e` command has preconfigured credentials and a server connection. Do not add credentials or connection details to commands or files.

Select the `repo_map` database with `-D repo_map`:

```sh
mysql -D repo_map -e "SELECT id, repository, stage FROM repositories ORDER BY id;"
```

Use integer repository IDs without the `E-` prefix. Find an ID by its full repository name before you update a record.

Confirm that a full-name lookup returns exactly one row before using its ID. Do not infer the database ID from a package value.

## Run SQL from PowerShell

When you run fallback SQL from PowerShell, use a single-quoted here-string for queries with quotes, backticks, or multiple statements:

```powershell
$sql = @'
SELECT id, repository
FROM repositories
WHERE repository = 'eliware/discord';
'@
$sql | mysql -D repo_map
```

Do not embed SQL backticks inside a PowerShell double-quoted command. PowerShell treats backticks as escape characters.

After an SQL error, inspect the affected tables. Earlier DDL statements may have succeeded before a later statement failed.

## Update repository fields

Update a stage with the confirmed repository ID and full name. Keep both values in the condition:

```sh
mysql -D repo_map -e "UPDATE repositories SET stage = 'development' WHERE id = 200 AND repository = 'eliware/discord'; SELECT ROW_COUNT();"
```

Continue only when `ROW_COUNT()` returns exactly `1`. Select the same row after the update and confirm the requested value.

Set `stage` to an allowed enum value. The allowed values are `not started`, `development`, `refactoring`, `codescope`, `finalization`, `dba`, `marketing`, `qa`, `release`, `deploy`, and `complete`.

Update released and development versions together:

```sh
mysql -D repo_map -e "UPDATE repositories SET released_version = '16.0.0', development_version = '17.0.0' WHERE id = 200 AND repository = 'eliware/discord';"
```

Update a description:

```sh
mysql -D repo_map -e "UPDATE repositories SET description = 'A modular Discord app framework for Node.js.' WHERE id = 200 AND repository = 'eliware/discord';"
```

The `repositories.created_at` field stores the GitHub repository creation time. The `updated_at` field changes automatically when a repository row changes.

## Update keywords

Store each keyword as one row in `keywords`. Replace the keyword list in one transaction:

```sh
mysql -D repo_map -e "START TRANSACTION; DELETE FROM keywords WHERE repository_id = 200; INSERT INTO keywords (repository_id, keyword) VALUES (200, 'discord'), (200, 'discordjs'), (200, 'nodejs'); COMMIT;"
```

Keywords do not use a lookup table. Keep them lowercase. Remove duplicate values for one repository.

## Update profiles

Store each profile link in `repository_profiles`. The `profiles` table lists allowed values.

```sh
mysql -D repo_map -e "SELECT profile FROM profiles ORDER BY profile;"
```

Replace a repository's profiles in one transaction:

```sh
mysql -D repo_map -e "START TRANSACTION; DELETE FROM repository_profiles WHERE repository_id = 200; INSERT INTO repository_profiles (repository_id, profile) VALUES (200, 'general'), (200, 'library'), (200, 'npm-published'); COMMIT;"
```

## Update dependencies

Store dependencies as links between integer repository IDs. Resolve both IDs by repository name before adding a link:

```sh
mysql -D repo_map -e "SELECT id, repository FROM repositories WHERE repository IN ('eliware/ssh-client', 'eliware/common');"
```

Add the dependency from `eliware/ssh-client` to `eliware/common`:

```sh
mysql -D repo_map -e "INSERT INTO dependencies (repository_id, dependency_id) VALUES (250, 199);"
```

Remove that dependency with:

```sh
mysql -D repo_map -e "DELETE FROM dependencies WHERE repository_id = 250 AND dependency_id = 199;"
```

The dependent repository goes in `repository_id`. The repository it depends on goes in `dependency_id`.

## Update exemptions

Store one exemption in `exemptions`. Store path limits in `exemption_paths`. Store audit advisory IDs in `exemption_advisories`.

Add a path-based exemption and its path in one transaction:

```sh
mysql -D repo_map -e "START TRANSACTION; INSERT INTO exemptions (repository_id, rule_id, reason, approver, created_at, expires_at) VALUES (1, 'E-0.1.0.1.4.0', 'Keep the shared README in its established format.', 'Eli', UTC_TIMESTAMP(), NULL); SET @exemption_id = LAST_INSERT_ID(); INSERT INTO exemption_paths (exemption_id, path) VALUES (@exemption_id, 'README.md'); COMMIT;"
```

The exemption `created_at` field records its approval time. Set `expires_at` to a UTC timestamp or `NULL` when approval has no end date.

For an audit exemption, use `rule_id = 'stage:audit'` and insert each allowed advisory ID into `exemption_advisories`. Do not add paths to an audit exemption. For other exemption rules, use `exemption_paths` when the waiver applies only to selected paths.

Update an exemption expiry with:

```sh
mysql -D repo_map -e "UPDATE exemptions SET expires_at = '2027-12-31 23:59:59' WHERE id = 1 AND repository_id = 11;"
```

## Run multiple queries

For related data changes, put the SQL statements in one `mysql -D repo_map -e` command. Put the statements between `START TRANSACTION` and `COMMIT` so the changes apply together.

Schema changes such as `ALTER TABLE` can commit automatically. Run each schema change separately and verify it before continuing.

Check the affected row count after each update or delete. Continue only when the count matches the expected number of rows.

Select the changed rows after each update or delete and confirm the requested values. Cancel a transaction when the row count or values do not match expectations.

When a query uses an unfamiliar table or field, inspect it with a read-only command such as `SHOW COLUMNS FROM repositories;`. Do not guess field names after an SQL error.

When a full-name lookup returns no row or multiple rows, stop and report the result. Do not update a row by ID alone when the repository name is known.

When the connection closes before `COMMIT`, MySQL discards uncommitted changes.
