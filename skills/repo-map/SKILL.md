---
name: repo-map
description: Query or update repository records in the MySQL repo_map database when Eli requests repo-map work.
---

# Manage the repository map

Use this skill when Eli asks you to query or update the repository map in MySQL.

## Connect to MySQL

The `mysql -e` command has preconfigured credentials and a server connection. Do not add credentials or connection details to commands or files.

Select the `repo_map` database with `-D repo_map`:

```sh
mysql -D repo_map -e "SELECT id, repository, stage FROM repositories ORDER BY id;"
```

Use integer repository IDs without the `E-` prefix. Find an ID by its full repository name before you update a record.

## Run SQL from PowerShell

When you run SQL from PowerShell, use a single-quoted here-string for queries with quotes, backticks, or multiple statements:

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

Update a stage with the repository ID and full name:

```sh
mysql -D repo_map -e "UPDATE repositories SET stage = 'development' WHERE id = 200 AND repository = 'eliware/discord';"
```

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

Store each profile link in `repository_profiles`. The `profiles` table lists allowed values. It contains `repository`.

```sh
mysql -D repo_map -e "SELECT profile FROM profiles ORDER BY profile;"
```

Replace a repository's profiles in one transaction:

```sh
mysql -D repo_map -e "START TRANSACTION; DELETE FROM repository_profiles WHERE repository_id = 200; INSERT INTO repository_profiles (repository_id, profile) VALUES (200, 'general'), (200, 'library'), (200, 'npm-published'); COMMIT;"
```

Do not add `documentation` or `mcp-server`. Those profiles were removed from the allowed list.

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

Check the affected rows after an update. When the connection closes before `COMMIT`, MySQL discards uncommitted changes.
