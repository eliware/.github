---
name: "\u0062ump"
description: Prepare an npm package release and set its repository stage to development.
---

# Prepare an npm package release

Use this skill only when Eli invokes `$bump`.

## Check the repository

Read the repository instructions and inspect Git status. Confirm that the project has `package.json`, an npm lockfile, and TagIt. Preserve unrelated changes.

Do not run CodeScope during this skill. Run CodeScope only when Eli invokes `$refactor` or `$codescope`.

Find the latest stable Git tag, package version, installed `@eliware/test` version, and release notes at the tag. Stop if you cannot identify these values or restore the tagged notes.

## Update the package

Run `npm outdated` to find outdated dependencies, such as development dependencies and `@eliware/test`. Install the latest version of each declared outdated dependency. Run `npm update` and `npm install`.

Set the target version from the latest stable tag and installed `@eliware/test` version:

- If their major and minor numbers match, increase the tag patch by one.
- If the major or minor values do not match, use the full `@eliware/test` version.
- If the target sorts lower than the latest tag, stop and state the conflict.
- Set `package.json` and the lockfile to the target version.
- Set `specs/directives.yaml` to the target major and minor version.

Restore `RELEASE_NOTES.md` from the latest tag. Run `tagit notes`, compare its output with Git history, and add every change since the tag to an unreleased section.

Update the matching entry in `../docs/repo-map.yaml`. Set `version.released` to the latest stable tag and `version.development` to the package version. Keep other entries and unrelated changes unchanged. Run `npm run validate` and `npm test` from Docs after the map edit.

Update package description and keywords only when maintained features changed. Match the README description and Docs map values to `package.json`.

Run `npm test`. Fix related failures and rerun it. Do not commit or push while required tests fail.

Commit and push the package changes after tests pass. Run `tagit preflight`. Fix actionable failures, then test, commit, push, and rerun preflight. Stop if a failure repeats without a safe fix.

## Complete

After all package work and preflight pass, set this repository's Docs map `stage` to `development`. Update only this entry. Run `npm run validate` and `npm test` from Docs. Report the prior tag, test package version, target version, checks, and blockers.

Do not create tags, publish packages or images, or run `tagit release`.
