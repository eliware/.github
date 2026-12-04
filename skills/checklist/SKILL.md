---
name: checklist
description: Open a project release checklist and record verified readiness proof.
---

# Open a release checklist

Use this skill when the project dev agent opens a release checklist at Eli's direction.

## Prepare the issue

Read the project instructions, inspect Git status, and confirm the repository, package, version, target branch, scope, and applicable profiles.

Open one release checklist issue in the project repository. The project dev agent owns the issue. Use the [release checklist template](../../.github/ISSUE_TEMPLATE/release-checklist.yml).

Set the title to include the release version. Set the project owner to `eliware/<repository>`.

Keep the candidate SHA empty until project checks pass. Then record the full pushed SHA and update it after every candidate change.

Remove the DBA section when `database` is missing from `package.json` `eliware.apply`. Remove GitOps when `ghcr-published` is missing. Do not mark removed steps as not applicable.

## Record project readiness

Mark each candidate-specific check complete only when the issue links proof for the current candidate. Record project issues, required documentation, refactoring, CodeScope, `npm test`, CI, and TagIt preflight results. Record the full SHAs inspected by the final `codescope refactor` and `codescope all` runs, with each result. Those CodeScope runs can use commits before the release candidate.

Do not run or rerun CodeScope during checklist work. Use the run results from the `$refactor` and `$codescope` skills. If one run or its SHA is missing, mark that proof unverified and report the missing proof to Eli.

If a check fails, record the blocker and keep the issue open. Eli coordinates the required reviews. Do not route work through the COO.

After project readiness passes, use `$repo-map` to find this repository's record by repository name and `package.json` `eliware.id`. Set `stage` to `dba` when `database` applies. Set it to `marketing` when `database` does not apply.

Run `npm test` in the project repository after readiness checks pass. Record the test result in the checklist.

Keep the checklist open for DBA, Marketing, QA, and release work. Report the issue link, candidate SHA, map stage, and remaining checks to Eli.
