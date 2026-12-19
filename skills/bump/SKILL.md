---
name: "\u0062ump"
description: Prepare an npm package release and set its repository stage to development.
---

# Prepare an npm package release

Use this skill only when Eli invokes `$bump`.

## Start the workflow

Before task work, use `$repo-map` to inspect the repository record.

If the stage is `not started` or any value other than `development`, set it to `development`.

Verify `development` with a new repository lookup before running package commands or editing package files.

Keep the current stage when a required check fails.

## Check the repository

Read the repository instructions and inspect Git status. Confirm that the project has `package.json`, an npm lockfile, and TagIt. Preserve unrelated changes.

You may revise a local commit before its first push. Do not rewrite a commit after you push it. Do not force-push. Push later fixes as new commits.

Do not run CodeScope during this skill. Run CodeScope only when Eli invokes `$refactor` or `$codescope`.

Find the latest stable Git tag, package version, installed `@eliware/test` version, and release notes at the tag. Stop if you cannot identify these values or restore the tagged notes.

## Update the package

Run `npm outdated` to identify newer dependency versions. Check the output if npm returns a nonzero status.

Install each declared dependency with its `@latest` tag. Preserve each dependency's existing section in `package.json`.

Use the npm flag for the existing section, such as `--save-dev` for `devDependencies`.

Run `npm update` and `npm install` after the explicit installs.

Use `npm view PACKAGE version` to verify the published latest version of each declared dependency.

Compare the declared ranges and locked versions with the published versions. Flag any Eliware dependency outside the matching release set.

Verify the current matching Eliware release set against the registry. Resolve mismatches or report them before proceeding.

Update scoped overrides when the updated packages require changes. Preserve unrelated overrides.

Verify dependency compatibility and run `npm audit`. If an override or dependency prevents the latest version, report the incompatibility.

Do not silently accept older versions. Resolve or report audit findings before proceeding.

Set the target version from the latest stable tag and installed `@eliware/test` version:

- If their major and minor numbers match, increase the tag patch by one.
- If the major or minor values do not match, use the full `@eliware/test` version.
- If the target sorts lower than the latest tag, stop and state the conflict.
- Set `package.json` and the lockfile to the target version.
- Set `specs/directives.yaml` to the target major and minor version.

If the package version is lower than `15.2.0`, complete the repository's one-time migration to single default export modules. Do not repeat this migration on later bumps after it is complete.

Restore `RELEASE_NOTES.md` from the latest stable tag. Run `tagit notes` and compare its output with Git history. Put every change since the tag in a section for the target package version. Do not add an `Unreleased` section or a version section without a matching Git tag, except for the current target version.

Use `$repo-map` to find this repository's row by its full `owner/repository` name. Set `released_version` to the latest stable tag version and `development_version` to the package version in the same update. Verify that only the intended row changed.

Update package description and keywords only when maintained features changed. Match the README description and keywords to `package.json`. Use `$repo-map` to match the repository record's description and keywords to the package metadata.

## Verify and push

Run `npm test` after all edits and before committing. Fix any failures caused by the changes, then rerun `npm test`.

After `npm test` passes, commit the package changes with the message `Bump to vX.Y.Z`. Replace `X.Y.Z` with the target version. Do not use a release message because this skill prepares a development version and does not release it.

Push the commit after it passes local checks.

Run `tagit preflight` immediately after the push. Mark the work verified only after preflight and GitHub CI pass. Fix actionable failures, then rerun `npm test`, commit and push the fixes, and rerun preflight. Stop if a failure repeats without a safe fix.

## Complete

After preflight passes, use `$repo-map` to set this repository's `stage` to `development`. Identify the row by its full `owner/repository` name and package `eliware.id`. Update only that row, then verify its stage and version fields.

Report the prior tag, test package version, target version, changed files, commit SHA, push status, preflight result, repository map versions, stage, and blockers.

Do not create tags, publish packages or images, or run `tagit release`.

## Verify the final stage

When all required checks pass, use `$repo-map` to inspect the repository record.

Set `stage` to `development` after all required checks pass. Verify the saved stage and report it.

If a required check fails, keep the current stage and report the blocker.
