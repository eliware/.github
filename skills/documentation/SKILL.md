---
name: documentation
description: Maintain accurate end-user documentation in a repository.
---

# Update documentation

Use this skill when Eli invokes `$documentation` or asks for documentation work.

## Start the workflow

Before task work, use `$repo-map` to inspect the repository record.

Set `stage` to `finalization` when needed. Verify the saved stage before continuing.

Keep the current stage when a required check fails.

Read repository instructions and the applicable Eliware Test conventions before editing. Read the current documentation and compare its claims with maintained code, configuration, schemas, package scripts, workflows, and tests.

You may revise a local commit before its first push. Do not rewrite a commit after you push it. Do not force-push. Push later fixes as new commits.

Use `$repo-map` to find this repository by its full name and set its `stage` to `finalization` when needed.

Use the numeric ID from the database row that matches the repository name. Use that ID as the authoritative Eliware ID. Do not change the database ID.

When repository files have a different Eliware ID, update those files only when the current task includes that work. Report the mismatch when it falls outside the task.

Ensure `docs/` contains comprehensive and accurate end-user documentation. Use maintained behavior and approved specifications as sources for documentation claims.

When the [Eliware Test conventions](https://github.com/eliware/test/tree/main/specs/conventions) do not require content in `AGENTS.md` or `README.md`, move useful end-user guidance into `docs/` before removing it.

Keep the `docs/README.md` index current and preserve valid links from repository documentation. Preserve unrelated changes.

Do not run CodeScope during this skill. Run CodeScope only when Eli invokes `$refactor` or `$codescope`.

Run the repository's required documentation checks. Fix issues caused by the changes.

If documentation changed, run `npm test` after the documentation checks pass. Fix related failures and rerun the test before committing.

Commit and push the documentation changes after required checks pass. Run `tagit preflight` immediately after the push when TagIt applies.

Wait for the preflight result. Confirm that the pushed `HEAD` matches the SHA that preflight validated. If CI has no passing run for that SHA, inspect the workflow result and resolve the cause before reporting success.

If preflight finds an actionable failure, fix it, rerun `npm test` and affected checks, commit and push the fix, then rerun preflight. Report a blocker when a failure repeats without a safe fix.

Use `$repo-map` to keep this repository's `stage` at `finalization` when the work is complete.

Report changed file paths, the full commit SHA, checks and results, exact-commit preflight and CI results, repository stage, and blockers.

## Verify the final stage

When all required checks pass, use `$repo-map` to inspect the repository record.

Set `stage` to `finalization` after all required checks pass. Verify the saved stage and report it.

If a required check fails, keep the current stage and report the blocker.
