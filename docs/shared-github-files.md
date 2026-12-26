# Using eliware shared GitHub files

## Purpose

The public `eliware/.github` repository supplies default community health files for eliware repositories.
It also supplies the public eliware organization profile README.

GitHub uses an organization default when a repository does not provide a file of that type.
GitHub can use these defaults for repositories with any visibility.
The `.github` repository itself must remain public.

GitHub does not copy default files into target repositories or their clones.
Commit shared file changes to this repository's default branch before target repositories use them.
Keep project rules, code, and settings in each target repository.

## Available files

This repository currently provides these shared files:

- `.github/ISSUE_TEMPLATE/release-checklist.yml` provides a release checklist template.
- `profile/README.md` provides the public eliware organization profile text.

This repository does not provide other default community health files.

## How GitHub selects default files

GitHub uses a supported file from the target repository when that file exists.
For supported files with more than one valid location, GitHub checks `.github/`, the repository root, then `docs/`.
If the target repository has no matching file, GitHub uses the default from `eliware/.github`.
GitHub applies the same location order in this repository.

Issue templates follow a special rule.
If a target repository has a valid issue template or template configuration in its `.github/ISSUE_TEMPLATE/` folder, GitHub does not use this repository's issue templates.
GitHub reads issue templates from the target repository's default branch.

## Override shared content

Add a supported community file to a target repository when that project needs different guidance.
Use a file location that GitHub supports for that file type.
Keep project-specific rules in the target repository.

For a local issue template, add a valid template or `config.yml` to the target repository's `.github/ISSUE_TEMPLATE/` folder.
GitHub then uses the target repository's templates rather than this repository's templates.

## Use the development template

Use the [development template](../.github/ISSUE_TEMPLATE/development.yml) for features, bugs and chores.
Apply the [development scope](https://github.com/eliware/skills/blob/main/skills/new-issue/SKILL.md#separate-development-from-release-work).

## Use the release checklist

Use the [release checklist template](../.github/ISSUE_TEMPLATE/release-checklist.yml) to record one release candidate.

Before the `bump` step, the COO finds or opens one draft for each repository and cycle.
The COO records progress until the developer finalizes the same issue. Record the version after the `bump` step confirms it.
Opening a checklist alone grants no authority. Submission to the COO grants standing approval after required checks.
The MySQL `repo_map` database stores each repository's released version, development version, and workflow stage.

Use `repo-map inspect owner/repository --json` to read a record. Replace `owner/repository` with the repository name.
Use the repo-map CLI to preview changes before applying them.

1. If GitHub offers the checklist, select it from the target repository's issue chooser.
2. Record the repository, package, version, target branch, and release scope in the issue body.
3. Record the full current commit SHA immediately. Keep the candidate SHA current while checks remain pending.
4. Record smoke proof for applicable artifacts at the tested SHA. Keep valid results after documentation or release notes alone.
5. If the repository name ends in `-template`, mark deployment and artifact smoke as not applicable.
6. For templates, keep the reference workflows and verify the expected registry result when applicable.
7. After each change, update the candidate SHA. Keep the actual SHA of each inspection and test in Project records.
8. Before handoff, verify that the candidate is pushed, all required checks pass, and no blocker remains.
9. Keep project readiness and records in the issue body. Keep all role results in separate role comments.
10. When DBA checks apply, create the DBA comment when that work starts and record its result there.
11. Start Marketing after project readiness and required DBA sign-off pass for the candidate.
12. Start QA after Marketing passes for the same candidate.
13. Verify the submitted candidate and applicable approvals under the [release procedure](https://github.com/eliware/ceo/blob/main/docs/unattended-operations.md#complete-usual-releases).
14. Record publication results in the DevOps comment.

When `database` applies or Eli requests a DBA check, create a DBA comment.
When no DBA check applies, state why in Project records.
When `ghcr-published` applies and a matching deployment exists, create a GitOps comment unless the repository name ends in `-template`.
When a non-template repository has a matching deployment, record the image digest, the standing approval, deployment changes, checks, and rollout result in the GitOps comment.
When the package has `ghcr-published` and no matching deployment exists, record the lookup result in Project records.
When a non-template repository has a matching deployment, deploy by digest and record the GitOps commit and resulting `repo_map` stage.

Keep the issue open while any required check or blocker remains.
When a non-template repository has a matching deployment, GitOps sets the `repo_map` stage to `complete` and closes the issue after deployment passes.
When deployment does not apply, DevOps verifies the release and applicable publication before closure.
When GitHub does not offer the checklist, check for a template or template configuration in the target repository.
If the target repository needs a project-specific release checklist, maintain that checklist in the target repository.

## View the organization profile

GitHub shows `profile/README.md` on the public eliware organization Overview page.
The README must remain in the `profile/` folder of this public repository.
GitHub shows the public profile after a maintainer commits the file to the default branch.

## Troubleshoot missing content

If GitHub does not show a default file, check that the target repository has no file of that type in a higher-priority location.
If an issue template does not appear, check the target repository's `.github/ISSUE_TEMPLATE/` folder for valid templates or `config.yml`.
If GitHub does not show the organization README, check that `profile/README.md` is nonempty and exists on the default branch.

## References

- [GitHub default community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
- [GitHub issue templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/about-issue-and-pull-request-templates)
- [GitHub issue forms](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository)
- [GitHub organization profile README](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile)
