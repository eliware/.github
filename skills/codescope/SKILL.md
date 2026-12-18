---
name: codescope
description: Inspect CodeScope results, apply safe fixes, and report the final scan.
---

# Resolve Codescope findings

Use this skill when Eli invokes `$codescope` or asks for the Codescope skill.

## Start the workflow

Before task work, use `$repo-map` to inspect the repository record.

Set `stage` to `codescope` when needed. Verify the saved stage before continuing.

Keep the current stage when a required check fails.

## Start

Read earlier messages in this chat before starting a scan. Check for a prior `codescope all` report.

Use that report only when its full SHA matches the current `HEAD` and no files have changed since the scan. A `codescope refactor` report does not replace an all-category scan.

Read repository instructions and inspect Git status. Preserve unrelated changes.

You may revise a local commit before its first push. Do not rewrite a commit after you push it. Do not force-push. Push later fixes as new commits.

Work only in the confirmed target repository. Use linked issues and references to other repositories as context only. They do not authorize changes to those repositories or issues. Report cross-repository work to Eli and wait for a separate assignment.

Use `$repo-map` to find this repository by its full name and set its `stage` to `codescope` when needed.

Use the numeric ID from the database row that matches the repository name. Use that ID as the authoritative Eliware ID. Do not change the database ID.

When repository files have a different Eliware ID, update those files only when the current task includes that work. Report the mismatch when it falls outside the task.

## Run Codescope

Follow the [inspection policy](../../docs/inspection-policy.md) before each inspection.

When the Codex approval applies, do a Codex full repository inspection. Record its inspector, scope, full inspected SHA, and final result.

When the approval ends, run `codescope all` during this skill. Use `$refactor` for the refactoring inspection.

Do not run CodeScope during checklist, marketing, QA, or release work. Read the saved scan report during those tasks.

Before each inspection, confirm that the worktree is clean and record the full `HEAD` SHA. Inspect that commit.

Inspect every CodeScope item against repository instructions, specifications, tests, and the requested scope. Fix each actionable item that can be addressed safely.

For each item that you do not fix, record why it is not actionable. Cite the matching repository requirement, test, or policy.

After each fix iteration, run `npm test`. Commit the iteration after its tests pass. Repeat the scan until no actionable item remains or no safe fix remains.

Do not run full smoke tests between scan and fix iterations. After the final scan, run `npm test` and full smoke when this skill changed files.

For repositories ending in `-template`, skip published-artifact smoke tests. Deployment does not apply.

For `ghcr-published`, run the candidate image with its configured `ENTRYPOINT` and `CMD`. Verify full application startup and documented readiness or one core user path.

For `npm-published`, install the packed candidate in a disposable consumer. Verify documented public entrypoints and one core user path. Do not count helper-module tests, package packing alone, or source-only imports as full smoke tests.

Record the full SHA, artifact identity, command, result, and sanitized logs in the final chat report. If smoke fails, fix the cause and rerun `npm test` and the affected inspection under the inspection policy. Then run full smoke again. Do not push until smoke passes.

Report a pass only when no actionable item remains. Include the full SHA that the final scan inspected and its result.

Push all commits included in the final scan before running `tagit preflight`. Confirm that the pushed `HEAD` matches the final scanned SHA.

Run `tagit preflight` immediately after the push when TagIt applies. If a preflight fix changes code, rerun `npm test`, the applicable full smoke test, and affected checks before committing. Push the fix and rerun preflight. Do not publish packages or images.

## Complete

After CodeScope work and required checks pass, use `$repo-map` to set this repository's `stage` to `finalization`. Run `npm test` in this repository.

Write a final status report in this chat so later tasks can find it. Include the final scanned SHA, command and result, what you did with each CodeScope item, changed commits, validation and preflight results, repository stage, and blockers.

When a later task needs CodeScope proof, read earlier messages in this chat before reporting it missing or asking Eli. Use the final report when it applies to the requested candidate.

## Verify the final stage

When all required checks pass, use `$repo-map` to inspect the repository record.

Set `stage` to `finalization` after all required checks pass. Verify the saved stage and report it.

If a required check fails, keep the current stage and report the blocker.
