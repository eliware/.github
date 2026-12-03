---
name: documentation
description: Maintain accurate end-user documentation in a repository.
---

# Update documentation

Use this skill when Eli invokes `$documentation` or asks for documentation work.

At the start, set this repository's `stage` to `finalization` in `../docs/repo-map.yaml` if the current stage differs. Identify the entry by repository name and `package.json` `eliware.id`. Run `npm run validate` and `npm test` from Docs after editing the map.

Read repository instructions and current documentation. Ensure `docs/` contains comprehensive and accurate end-user documentation.

Remove content from `AGENTS.md` and `README.md` when the [Eliware Test conventions](https://github.com/eliware/test/tree/main/specs/conventions) do not require that content. Preserve unrelated changes.

Do not run CodeScope during this skill. Run CodeScope only when Eli invokes `$refactor` or `$codescope`.

Run the repository's required documentation checks. Fix issues caused by the changes.

Run `npm test` after the documentation checks pass. Fix related failures and rerun the test. Commit and push the documentation changes after the test passes. Run `tagit preflight` after the push. Fix actionable failures, then test, commit, push, and rerun preflight.

Keep the Docs map stage at `finalization` when the work is complete. Run `npm run validate` and `npm test` from Docs after a stage change. Report changed files, commits, checks, preflight results, and blockers.
