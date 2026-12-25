# Release Notes

## 26.0.0 — 2026-12-25

### Changed

- Update the release checklist to record each stage at its actual commit.
- Keep the NAS deployment on pushes and add notification-only version tags.
- Use lowercase scoped names for eliware projects in shared docs and the organization profile.
- Remove private policy links from public release handoff guidance.

## 24.0.0 — 2026-12-20

### Changed

- Update `@eliware/test` to 24.0.0 and refresh the lockfile.

## 23.0.0 — 2026-12-20

### Changed

- Update `@eliware/test` to 23.0.0.
- Align the scoped `minimatch` override and refresh the lockfile.
- Use the general profile and repository ID `E-1`.
- Restore public CI validation with the Ubuntu runner.
- Move shared skills to the `eliware/skills` repository.
- Clarify template deployment and GitOps guidance.

## 21.0.0 — 2026-12-19

### Changed

- Update `@eliware/test` to 21.0.0 and refresh the dependency lockfile.
- Align the scoped `minimatch` override with the test dependency.
- Use signed repo-map CLI changes and document rollback and recovery.
- Set and verify repository stages at skill boundaries.
- Require the latest declared dependencies during bumps.
- Restore native `@eliware/codescope` reviews and clarify refactor applicability.
- Document singleton Discord smoke verification.
- Use passing candidate checks across release skills.

## 20.1.0 — 2026-12-17

### Changed

- Update `@eliware/test` to 20.1.0.
- Refresh the dependency lockfile.

## 20.0.0 — 2026-12-17

### Changed

- Allow approved publication workflows for template packages with published profiles.
- Exclude template deployments and artifact smoke tests.
- Align checklist and inspection guidance for templates.
- Prefer the repo-map CLI for repository records and changes.
- Use direct MySQL access only when the CLI cannot complete the approved operation.
- Update `@eliware/test` to 20.0.0.

## 19.2.0 — 2026-12-16

### Changed

- Require separate proof for each checklist inspection.
- Apply the inspection policy to refactoring and full repository inspections.
- Remove private details from the public inspection policy.
- Restore the DBA checklist heading.
- Update `@eliware/test` to 19.2.0.
- Scope `glob` and `minimatch` overrides to the test dependency.
- Refresh the lockfile.

## 19.0.0 — 2026-12-12

### Added

- Add the issue-report skill for evidence-based release findings.
- Add the refactoring-report skill for module and test organization findings.

### Changed

- Let the issue-report skill inspect the available repository with tools before reporting.
- Apply the approved description and keywords to package metadata and the README.
- Set the package and `@eliware/test` to 19.0.0 and refresh the lockfile.

## 18.0.0 — 2026-12-11

### Added

- Add a skill for creating issues outside the release checklist workflow.

### Changed

- Move release role results from issue fields to separate comments that each role maintains.
- Require exact-candidate smoke proof for published artifacts and define template exceptions.
- Require behavior checks and blocker resolution before checklist closure.
- Add repo-map visibility guidance and verify database writes by row count and saved values.
- Add examples for issue comments and repo-map queries.
- Update issue listing guidance to use the CEO report and keep the issue-list skill read-only.
- Clarify commit, release, issue, refactoring, `@eliware/codescope`, and repo-map skill workflows.
- Update package metadata and the README to describe the repository skills.
- Set the package and `@eliware/test` to 18.0.0 and refresh the lockfile.

## 17.0.1 — 2026-12-04

### Changed

- Set the package version to 17.0.1 and refresh the lockfile.
- Align release checklist instructions and the shared GitHub guide with MySQL `repo_map` procedures.
- Link the shared GitHub guide to the checklist and repo-map skills.
- Clarify shared-file and project-rule placement in repository guidance and directives.
- Simplify profile guidance and release checklist instructions.

## 17.0.0 — 2026-12-04

### Added

- Add a documentation skill for end-user guides.
- Add the repo-map skill for repository record queries and updates.

### Changed

- Set the package and `@eliware/test` to 17.0.0, use E-11, and align directives with Convention 17.
- Replace the release checklist with candidate-based readiness, DBA, Marketing, QA, publication, and conditional GitOps steps.
- Route release versions, workflow stages, and exemption procedures through repo-map instructions.
- Consolidate role workflow guidance and remove repository-local role handoff skills.
- Align repository skills and CI configuration with shared skill checks and `repo_map` stages.
- Update the shared-file guide with candidate SHA updates, inspection order, release authorization, and issue closure.
- Refresh the dependency lockfile and update the release process instructions.

## 15.2.0 — 2026-11-24

### Added

- Add seven repository skills and a validator for their metadata.
- Add six skills for role handoffs and open issue lists.
- Run skill validation in GitHub Actions and both `@eliware/knit` deployment targets.
- Add the NAS `@eliware/knit` deployment target and run repository checks there.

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
- Align AGENTS.md with repository purpose, scope, and guide maintenance. Remove guidance for source and test modules. This repository has no such modules.

## 15.0.1 — 2026-10-26

### Changed

- Set the package version to 15.0.1. Update `@eliware/test` to 15.0.1 and refresh its dependency lockfile.
- Require DevOps to close the release checklist after publication. For GHCR, DevOps links a separate GitOps issue with the source SHA, image digest, pin, and deployment request. Record later deployment results on that issue.

## 15.0.0 — 2026-10-21

### Changed

- Align package metadata and repository directives with Convention 15. Update `@eliware/test` to version 15.0.0 and refresh the dependency lockfile.
- Update the release checklist for v15. Allow Eli or Operations to start Marketing inspection after project readiness.
- Expand Marketing checks to cover tracked Markdown files, presentations, links, images, badges, package fields, and repo-map fields. Record metadata sync, prior issues, and the full candidate SHA.
- Require Operations to send DevOps one handoff after Eli confirms publication. Record the checklist link, repository, version, full candidate SHA, Marketing and QA results, `@eliware/tagit` preflight result, and Eli's publication decision.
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
- Align the CI workflow with `@eliware/test` and use `actions/checkout@v7`.
- Update the `@eliware/knit` deployment command to pull the configured branch.
- Update the organization profile heading to “Community.”
- Align the README and AGENTS.md files with required repository guidance.
- Restore contributor context and development guidance in AGENTS.md.
- Simplify the shared CI workflow formatting.
- Align the release checklist with project readiness gates and Operations-led cross-role inspections and closure.
- Give Marketing, QA, and DevOps separate checklist records.
- Expand Marketing inspection to all Markdown files and public package metadata.
- Add curated public project links and a public documentation link to the organization profile.
