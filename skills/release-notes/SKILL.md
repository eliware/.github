---
name: release-notes
description: Write accurate release notes from changes since the latest stable Git tag.
---

# Update release notes

Use this skill when Eli invokes `$release-notes` or asks for release notes work.

## Start the workflow

Before task work, use `$repo-map` to inspect the repository record.

Set `stage` to `finalization` when needed. Verify the saved stage before continuing.

Keep the current stage when a required check fails.

Read repository instructions and applicable conventions before editing. Inspect Git status and preserve unrelated changes outside `RELEASE_NOTES.md`.

You may revise a local commit before its first push. Do not rewrite a commit after you push it. Do not force-push. Push later fixes as new commits.

Use `$repo-map` to find this repository by its full name and set its `stage` to `finalization` when needed.

Use the numeric ID from the database row that matches the repository name. Use that ID as the authoritative Eliware ID. Do not change the database ID.

## Repositories with a stable tag

Find the latest stable release tag. Restore `RELEASE_NOTES.md` from that tag before writing. This intentionally replaces the current file when it has uncommitted changes.

Stop if the tagged `RELEASE_NOTES.md` file does not exist.

Run `tagit notes` and compare its output with Git history from the tag through `HEAD`.

When `tagit notes` fails, truncates, or omits changes because its output limit was reached, inspect Git history directly. Inspect commits and related diffs from the tag through `HEAD` until the full change set is covered.

Write one complete section for the current `package.json` version. Use today's date and the existing release-note format.

Make the newest heading match `package.json.version`. Keep version headings in descending SemVer order and dates in non-increasing order.

Describe user-visible changes since the tag. Include breaking changes and migration steps when they apply. Omit internal development changes unless they change user behavior.

## Repositories without a stable tag

Do not run `tagit notes` when no stable release tag exists.

Replace the current contents with the first and only release-note section for `package.json.version` and today's date. Use only the `Added` category.

Describe the baseline functions available in the initial release. Do not list changes or fixes made during initial development.

Confirm baseline features against maintained code, documentation, configuration, and specifications.

Do not run CodeScope during this skill. Run CodeScope only when Eli invokes `$refactor` or `$codescope`.

Run the required release-note checks and `npm test` after editing. Fix release-note failures and rerun the affected checks.

When `RELEASE_NOTES.md` does not change, do not create a commit or run preflight. Report that it covers the required changes.

When the notes change, commit and push them after the checks pass. Run `tagit preflight` immediately after the push when TagIt applies.

Wait for the preflight result. Confirm that the pushed `HEAD` matches the SHA that preflight validated. If CI has no passing run for that SHA, inspect the workflow result and resolve the cause before reporting success.

If preflight finds an actionable failure, fix it, rerun `npm test` and affected checks, commit and push the fix, then rerun preflight. Report a blocker when a failure repeats without a safe fix.

Use `$repo-map` to keep this repository's `stage` at `finalization` when the work is complete.

Report the stable tag or initial-release status, changes to `RELEASE_NOTES.md`, full commit SHA, checks and results, exact-commit preflight and CI results, repository stage, and blockers.

## Verify the final stage

When all required checks pass, use `$repo-map` to inspect the repository record.

Set `stage` to `finalization` after all required checks pass. Verify the saved stage and report it.

If a required check fails, keep the current stage and report the blocker.
