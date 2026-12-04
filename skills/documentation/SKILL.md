---
name: documentation
description: Maintain accurate end-user documentation in a repository.
---

# Update documentation

Use this skill when Eli invokes `$documentation` or asks for documentation work.

At the start, use `$repo-map` to set this repository's `stage` to `finalization` when needed. Identify the record by repository name and `package.json` `eliware.id`.

Read repository instructions and current documentation. Ensure `docs/` contains comprehensive and accurate end-user documentation.

Remove content from `AGENTS.md` and `README.md` when the [Eliware Test conventions](https://github.com/eliware/test/tree/main/specs/conventions) do not require that content. Preserve unrelated changes.

Do not run CodeScope during this skill. Run CodeScope only when Eli invokes `$refactor` or `$codescope`.

Run the repository's required documentation checks. Fix issues caused by the changes.

Run `npm test` after the documentation checks pass. Fix related failures and rerun the test. Commit and push the documentation changes after the test passes. Run `tagit preflight` after the push. Fix actionable failures, then test, commit, push, and rerun preflight.

Use `$repo-map` to keep this repository's stage at `finalization` when the work is complete. Run `npm test` in this repository after the documentation checks pass. Report changed files, commits, checks, preflight results, and blockers.
