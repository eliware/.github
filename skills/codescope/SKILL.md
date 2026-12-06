---
name: codescope
description: Inspect CodeScope results, apply safe fixes, and report the final scan.
---

# Resolve Codescope findings

Use this skill when Eli invokes `$codescope` or asks for the Codescope skill.

## Start

Read earlier messages in this chat before starting a scan. Check for a prior `codescope all` report.

Use that report only when its full SHA matches the current `HEAD` and no files have changed since the scan. A `codescope refactor` report does not replace an all-category scan.

Read repository instructions and inspect Git status. Preserve unrelated changes.

Use `$repo-map` to find this repository by its full name and set its `stage` to `codescope` when needed.

Use the numeric ID from the database row that matches the repository name. Use that ID as the authoritative Eliware ID. Do not change the database ID.

When repository files have a different Eliware ID, update those files only when the current task includes that work. Report the mismatch when it falls outside the task.

## Run Codescope

Run `codescope all` only during this skill. Do not run `codescope refactor` here. Use the separate `$refactor` skill for refactor scans.

Do not run CodeScope during checklist, marketing, QA, or release work. Read the saved scan report during those tasks.

Before each scan, confirm that the worktree is clean and record the full `HEAD` SHA. Run the scan against that commit.

Inspect every CodeScope item against repository instructions, specifications, tests, and the requested scope. Fix each actionable item that can be addressed safely.

For each item that you do not fix, record why it is not actionable. Cite the matching repository requirement, test, or policy.

After each fix iteration, run `npm test`. Commit the iteration after its tests pass. Repeat the scan until no actionable item remains or no safe fix remains.

Report a pass only when no actionable item remains. Include the full SHA that the final scan inspected and its result.

Push all commits included in the final scan before running `tagit preflight`. Confirm that the pushed `HEAD` matches the final scanned SHA.

Run `tagit preflight` immediately after the push when TagIt applies. Fix actionable failures, then test, commit, push, and rerun preflight. Do not publish packages or images.

## Complete

After CodeScope work and required checks pass, use `$repo-map` to set this repository's `stage` to `finalization`. Run `npm test` in this repository.

Write a final status report in this chat so later tasks can find it. Include the final scanned SHA, command and result, what you did with each CodeScope item, changed commits, validation and preflight results, repository stage, and blockers.

When a later task needs CodeScope proof, read earlier messages in this chat before reporting it missing or asking Eli. Use the final report when it applies to the requested candidate.
