# Release Notes

## 17.0.0 — 2026-12-04

### Added

- Add an end-user guide for repository-map access and updates.
- Add a dedicated documentation skill for end-user guidance.

### Changed

- Update the package to version 17.0.0 and `@eliware/test` to 17.0.0.
- Set the package repository ID to E-11, which matches the repository map.
- Update repository directives to Convention 17 and align the directive ID with E-11.
- Rewrite the release checklist for a single candidate SHA, project readiness, DBA, Marketing, QA, and deployment.
- Revise repository skills to use repository-map records for release versions and workflow stages.
- Limit CodeScope runs to the refactor and CodeScope skills and require inspected SHA records.
- Remove role-specific handoff skills and add guidance for database map queries from PowerShell.
- Update the shared-file guide, package instructions, and workflow configuration for the new release process.

## 15.2.0 — 2026-11-24

### Added

- Add seven repository skills and a validator for their metadata.
- Add six skills for role handoffs and open issue lists.
- Run skill validation in GitHub Actions and both Knit deployment targets.
- Add the NAS Knit deployment target and run repository checks there.

### Changed

- Set the package version to 15.2.0 and update `@eliware/test` to 15.2.0.
- Refresh the lockfile and add a YAML parser for skill validation.
- Allow `.env.example` exceptions at the root and nested paths.
- Refine release skills for role handoffs, checklist status, and issue work.

## 15.1.0 — 2026-10-31

### Changed

- Set the package version and update `@eliware/test` to 15.1.0.
- Refresh the dependency lockfile for the updated test tool and its dependencies.
- Clarify default file precedence, local issue template overrides, and public profile placement in the shared-files guide.
- Document release checklist steps and the separate GitOps issue for GHCR releases. Record the source SHA, image digest, pin, deployment request, and results.
- Align AGENTS.md with repository purpose, owner, scope, and guide maintenance. Remove guidance for source and test modules. This repository has no such modules.

## 15.0.1 — 2026-10-26

### Changed

- Set the package version to 15.0.1. Update `@eliware/test` to 15.0.1 and refresh its dependency lockfile.
- Require DevOps to close the release checklist after publication. For GHCR, DevOps links a separate GitOps issue with the source SHA, image digest, pin, and deployment request. Record later deployment results on that issue.

## 15.0.0 — 2026-10-21

### Changed

- Align package metadata and repository directives with Convention 15. Update `@eliware/test` to version 15.0.0 and refresh the dependency lockfile.
- Update the release checklist for v15. Allow Eli or Operations to start Marketing inspection after project readiness.
- Expand Marketing checks to cover tracked Markdown files, presentations, links, images, badges, package fields, and repo-map fields. Record metadata sync, prior issues, and the full candidate SHA.
- Require Operations to send DevOps one handoff after Eli confirms publication. Record the checklist link, repository, version, full candidate SHA, Marketing and QA results, TagIt preflight result, and Eli's publication decision.
- Require DevOps to verify the handoff and record the reviewed candidate separately from the release commit and tag target. Record the npm version and workflow result or the GHCR workflow result, image digest, registry digest match, and immutable-digest inspection.
- Require GitOps to check the candidate and image data. GitOps reports the deployment diff, checks, risks, and proposed action. Eli must accept the exact change before GitOps commits or pushes it.
- Require each inspection role to report all blockers together. Close the checklist after publication with DevOps when GHCR does not apply, or after rollout with Operations when GHCR applies.

## 14.0.0 — 2026-10-20

### Added

- Add an end-user guide for shared GitHub files, release checklists, and the organization profile.

### Changed

- Align package metadata and repository directives with Convention 14.
- Update `@eliware/test` to version 14.0.0.
- Align the root README and AGENTS.md with the maintained documentation and repository conventions.
- Open the release checklist before readiness checks and record results as work proceeds.
- Allow checklist creation before a candidate commit exists.
- Keep approval records tied to the full candidate commit and repeat inspections when that commit changes.
- Require complete readiness, Marketing, QA, and DevOps results before Operations closes the checklist.
- Record coverage, status, blockers, corrective issues, and pre-publication checks.
- Separate nonblocking suggestions from release blockers.
- Replace private Operations links with organization-neutral release guidance.

## 13.0.0 — 2026-10-19

### Added

- Add a complete release checklist with readiness, Marketing, QA, authorization, publication, deployment, and required records.
- Require Marketing to record its first inspection and the candidate commit before QA inspection.
- Require full Git history in CI so repository checks can inspect tags and prior commits.

### Changed

- Align package metadata and repository directives with Convention 13.
- Update `@eliware/test` to version 13 and refresh the npm dependency lockfile.
- Align the CI workflow with Eliware Test and use `actions/checkout@v7`.
- Update the Knit deployment command to pull the configured branch.
- Update the organization profile heading to “Community.”
- Align the README and AGENTS.md files with required repository guidance.
- Restore contributor context and development guidance in AGENTS.md.
- Simplify the shared CI workflow formatting.
- Align the release checklist with project readiness gates and Operations-led cross-role inspections and closure.
- Give Marketing, QA, and DevOps separate checklist records.
- Expand Marketing inspection to all Markdown files and public package metadata.
- Add curated public project links and a public documentation link to the organization profile.
