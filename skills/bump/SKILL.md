---
name: "\u0062ump"
description: Prepare npm releases with dependency updates, repository metadata, Docs map entries, release notes, tests, commits, pushes, and TagIt preflight.
---

# Prepare an npm release

Use this skill only when the user invokes `$bump` or requests this skill by name.

## Preserve pending changes

Check for `/eliware/docs/eliware-test.lock` before changing files. If the file exists, make the planned Docs map edits and run `npm run validate` in Docs only. Keep all task changes uncommitted. Do not run `npm test`, commit, push, or run `tagit preflight`. Continue only with steps that do not require those actions.

If the file does not exist, preserve all existing uncommitted Docs changes. Include those changes with the Docs map edit in the Docs commit.

## Inspect the repository

1. Confirm that the repository has `package.json`, an npm lockfile, and the `tagit` command. Read repository instructions and inspect Git status.
2. List Git tags. Identify the latest stable semantic version tag. Inspect the package version, lockfile version, and newest release notes section.
3. Preserve unrelated user changes. Stage only release changes and fixes from this task.
4. If the latest tag or package version is unclear, stop and report the problem. If `tagit` is unavailable, stop and report the problem. If you cannot safely restore release notes, stop and report the problem.

## Update dependencies

1. Run `npm outdated`. Include development dependencies. Use its nonzero exit code as an outdated-package report.
2. Install the `@latest` version of every outdated package declared in `package.json`. Include development dependencies and `eliware/test`.
3. Run `npm update`. Then run `npm install`.
4. Read the installed `eliware/test` version. Check the resulting `package.json` and lockfile.

## Select the package version

Use semantic versions in `MAJOR.MINOR.PATCH` format. Let `T` be the latest stable Git tag. Let `E` be the installed `eliware/test` version.

- If `T` and `E` share major and minor numbers, use `T`'s major and minor numbers. Increase `T`'s patch by one.
- If the major or minor numbers do not match, use the full `E` version.
- If `package.json` currently has the target version, keep it. If not, set `package.json` and the npm lockfile to the target, regardless of its current version.
- If the target sorts lower than `T`, stop and describe the conflict before changing the version.
- Report `T`, `E`, and the target version in the final summary.

## Update specification version

Set the top-level `version` in `specs/directives.yaml` to the target package version's `MAJOR.MINOR` value. For example, use `16.0` for package version `16.0.0`.

## Update repository metadata

1. Read `/eliware/docs/AGENTS.md` and inspect the Docs repository's Git status.
2. Find this repository's entry in `/eliware/docs/repo-map.yaml` by its repository name and `package.json` `eliware.id`.
3. Set the entry's `version.released` to `T`, the latest stable Git tag.
4. Set the entry's `version.development` to the version in `package.json`.
5. Set the entry's `stage` to `development`.
6. Compare the entry's description and keywords with `package.json`.
7. When repository purpose or features changed, update `package.json` description and keywords to match maintained files and behavior.
8. When package description or keywords changed, update the Docs entry and README text to match.
9. Keep README description text equal to `package.json` description.
10. Update README claims when a keyword change makes them incomplete or inaccurate.
11. Preserve existing Docs repository changes and include them with this repository's map edit in the Docs commit.
12. Run `npm run validate` and `npm test` in the Docs repository.
13. Commit and push the Docs map update separately from this repository's release commit.
14. If the Docs map entry is missing, stop and report the blocker.

## Refresh release notes

1. Restore `RELEASE_NOTES.md` to its contents at `T`. Follow the repository's heading and date format.
2. Run `tagit notes`. Inspect its result. Include every change since `T`. Compare the notes with Git history and the diff.
3. Add or update one unreleased section above the tagged sections. Use the target version and today's local date.
4. If `RELEASE_NOTES.md` does not exist at `T`, stop and report the problem. If `tagit notes` lacks sufficient information, stop and report the missing information.

## Test and fix

1. Run `npm test` after dependency and metadata updates and after you update `RELEASE_NOTES.md`.
2. If tests fail, read their output. Fix issues caused by updated dependencies or new `eliware/test` requirements. Follow fixes described by the test output.
3. After each fix, run `npm test` again. Continue until tests pass or the failure lacks a safe, evidence-based fix.
4. Do not commit or push while `npm test` fails.

## Commit, push, and preflight

1. After tests pass, stage the package manifest, lockfile, README, release notes, and related fixes. Keep unrelated changes unstaged.
2. Create a commit that follows the repository's message style. Push the current branch.
3. Run `tagit preflight`. It runs tests and checks CI. Do not check CI separately when preflight succeeds.
4. If preflight reports a CI failure, inspect the CI logs. Fix the cause, run `npm test`, commit and push the fix, then run preflight again.
5. Continue when each failure has an actionable fix. If CI fails externally, logs are unavailable, or the same failure repeats, stop and report the blocker.
6. Summarize the target version, dependency updates, Docs map and metadata updates, test result, commit and push results, and preflight result.

## Release restrictions

Do not create or push Git tags. Do not publish container images. Do not run 'tagit release'.
