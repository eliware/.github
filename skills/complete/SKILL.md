---
name: complete
description: Complete issue work, validate changes, update release notes, and close resolved issues.
---

# Complete issue work

Use this skill when Eli invokes `$complete` or asks for the complete skill.

## Check before work

Read repository instructions and inspect Git status. Preserve unrelated changes. Read the assigned issues and confirm that they apply to this repository.

Before every development change, follow all applicable rules in `@eliware/test/specs/conventions/`. Read the relevant convention files before editing, not only after a test failure.

Do not run CodeScope during this skill. Run CodeScope only when Eli invokes `$refactor` or `$codescope`.

For npm packages, compare the latest stable Git tag with `package.json`'s version before proceeding. Ignore a leading `v` in the tag. If the versions match, stop and direct Eli to use `$bump` first.

## Complete and verify

Make only the requested issue changes and convention fixes that apply to those changes. Update `RELEASE_NOTES.md` in its existing format.

If a check finds a failure caused by your changes, fix it and rerun the check. If a check finds an unrelated existing failure, do not expand the issue scope silently. Report it to Eli and ask whether to include it or track it separately.

For repositories that build container images, check the Docker Engine. If the engine is stopped, start it and retry the check. Do not stop only because the engine was stopped. Build and smoke-test the image. Stop if the engine cannot start or a required image check fails.

For repositories without TagIt, run all required repository checks. Run `npm test` for npm packages. Fix related failures before committing.

For repositories with TagIt, commit and push the changes after edits and other required checks are ready. Then run `tagit preflight` immediately. Preflight runs `npm test` and waits for GitHub CI, so do not run a separate `npm test` in this path.

If preflight finds an actionable failure, fix it, commit and push the fix, then rerun preflight. Stop if a failure repeats without a safe fix.

## Complete

Use `$repo-map` to set this repository's `stage` to `development` when needed. Identify the record by repository name and `package.json` `eliware.id`.

Post each resolved issue's result, commit, and validation proof as a comment. Preserve the original issue text. Edit it only when necessary to correct or clarify its requirements. Close an issue only after its requirements and required checks pass. Keep unresolved issues open.

Do not create tags, publish packages or images, or deploy services unless Eli asks.
