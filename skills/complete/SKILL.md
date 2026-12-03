---
name: complete
description: Complete issue work, validate changes, update release notes, and close resolved issues.
---

# Complete issue work

Use this skill when Eli invokes `$complete` or asks for the complete skill.

## Check before work

Read repository instructions and inspect Git status. Preserve unrelated changes. Read the assigned issues and confirm that they apply to this repository.

Do not run CodeScope during this skill. Run CodeScope only when Eli invokes `$refactor` or `$codescope`.

For npm packages, compare the latest stable Git tag with `package.json`'s version before proceeding. Ignore a leading `v` in the tag. If the versions match, stop and direct Eli to use `$bump` first.

## Complete and verify

Make only the requested issue changes. Update `RELEASE_NOTES.md` in its existing format. Run `npm test` and fix related failures.

For repositories that build container images, build and smoke-test the image when Docker is available. Stop if a required check fails or its environment is unavailable.

Commit and push the changes after required checks pass. Run `tagit preflight` when TagIt applies. Fix actionable failures, then retest, commit, push, and rerun preflight.

Update each resolved issue with the result, commit, and validation proof. Close an issue only after its requirements pass. Keep unresolved issues open.

## Complete

Set this repository's `stage` to `development` in `../docs/repo-map.yaml` if the current stage differs. Identify the entry by repository name and `package.json` `eliware.id`. Preserve unrelated map changes and run `npm run validate` from Docs.

Do not create tags, publish packages or images, or deploy services unless Eli asks.
