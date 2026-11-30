---
name: refactor
description: Run Codescope refactoring recommendations and apply actionable changes with a full npm test and commit between runs.
---

# Apply Codescope refactoring

Use this skill only when the user explicitly invokes $refactor or asks to use the refactor skill.

## Preserve pending changes

Check for `/eliware/docs/eliware-test.lock` before changing files. If the file exists, make the planned Docs map edits and run `npm run validate` in Docs only. Keep all task changes uncommitted. Do not run `npm test`, commit, push, or run `tagit preflight`. Continue only with steps that do not require those actions.

If the file does not exist, preserve all existing uncommitted Docs changes. Include those changes with each Docs map edit in its Docs commit.

## Mark the repository as refactoring

1. Read instructions and inspect Git status in this repository and `/eliware/docs`. Preserve unrelated changes in both repositories.
2. Find this repository's entry in `/eliware/docs/repo-map.yaml` by its repository name and package `eliware.id`.
3. Set only this entry's `stage` to `refactoring`.
4. Run `npm run validate` and `npm test` in `/eliware/docs`.
5. Commit the preserved Docs changes with this repository's map entry, then push the Docs branch.
6. If the entry is missing or Docs checks fail, stop and report the issue.

## Run the refactoring loop

1. Run `codescope refactor` in this repository.
2. Inspect every result. Apply each actionable recommendation without changing unrelated code.
3. If no findings are actionable, stop the loop and report that result.
4. After each iteration, run `npm test`. Fix related failures and rerun the test command.
5. After tests pass, commit only that iteration's refactoring changes.
6. Run `codescope refactor` again only after the previous iteration passes tests and has a commit.
7. Continue until Codescope reports no actionable findings or no safe changes remain.

## Verify and publish the refactoring

1. Push this repository's refactoring commits after the loop finishes.
2. Run `tagit preflight`. Fix actionable failures, then commit, push, and rerun preflight.
3. If this repository builds a container app, build its image in Docker Engine and run a local container smoke test.
4. If this repository is an npm package, run `npm pack`, install the tarball in a clean temporary consumer, and run its smoke test.
5. If the package has both artifact types, smoke test both. Do not publish packages or container images.
6. If a required smoke test fails, fix the cause, commit, push, and rerun preflight and the smoke test.
7. Do not update the Docs stage until preflight and all applicable smoke tests pass.

## Set the repository stage to Codescope

1. Set this repository's `stage` to `codescope` in its `/eliware/docs/repo-map.yaml` entry.
2. Run `npm run validate` and `npm test` in `/eliware/docs`.
3. Commit the preserved Docs changes with this repository's map entry, then push the Docs branch.
4. If Docs checks fail, fix the map entry and rerun both checks before committing and pushing.
5. Report the findings, changes, test results, smoke tests, and commits.

## Release restrictions

Do not create or push Git tags. Do not publish container images. Do not run 'tagit release'.
