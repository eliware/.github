---
name: checklist
description: Open a project release checklist and record verified readiness proof.
---

# Open a release checklist

Use this skill when the project dev agent opens a release checklist at Eli's direction.

## Prepare the issue

Read the project instructions, inspect Git status, and confirm the repository, package, version, target branch, scope, and applicable profiles.

Open one release checklist issue in the project repository at Eli's direction. Use the [release checklist template](../../.github/ISSUE_TEMPLATE/release-checklist.yml).

Set the title to include the release version.

Keep the candidate SHA empty until project checks pass. Then record the full pushed SHA and update it after every candidate change.

Remove the DBA section when `database` is missing from `package.json` `eliware.apply`. Do not mark removed steps as not applicable.

Remove the GitOps section when `ghcr-published` is missing from `package.json` `eliware.apply`.

When the package includes `ghcr-published` in `package.json` `eliware.apply`, check `/eliware/gitops-k8s` for a matching deployment. Keep the GitOps section only when a matching deployment exists. Record the lookup result in project records when the section does not apply.

When a matching deployment exists, list its image version pin and required changes to configuration, secrets, UID/GID values, ports, and runtime settings.

## Record project readiness

Mark each candidate-specific check complete only when the issue links proof for the current candidate. Record project issues, required documentation, refactoring, CodeScope, `npm test`, CI, and TagIt preflight results.

Read earlier messages in the current chat for the final `$refactor` and `$codescope` reports before marking their proof missing. Use a report only when its command, full SHA, and result are stated.

Record the full SHAs inspected by the final `codescope refactor` and `codescope all` runs, with each result. Those CodeScope runs can use commits before the release candidate.

Do not infer a CodeScope result or SHA from Git history. Do not run or rerun CodeScope during checklist work. If the required report remains missing after checking chat history, mark that proof unverified and tell Eli what is missing.

Keep the candidate SHA empty until all required candidate checks pass. Confirm that the full candidate SHA matches the pushed `HEAD`. Update the candidate after every change and rerun affected checks against the new candidate.

If a check fails, record the blocker and keep the issue open. Eli coordinates the required reviews. Do not route work through the COO.

Run `npm test` in the project repository after candidate checks pass. Record the result in the checklist.

After the post-readiness test passes, use `$repo-map` to find this repository by its full name. Use the numeric ID from the matching database row. Do not change the database ID.

Set `stage` to `dba` when `database` applies. Set it to `marketing` when `database` does not apply.

Keep the checklist open for DBA, Marketing, QA, release, and any required GitOps work. Report the issue link, full candidate SHA, repo-map stage, proof links, and remaining checks to Eli.
