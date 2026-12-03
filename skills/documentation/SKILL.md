---
name: documentation
description: Maintain accurate end-user documentation in a repository.
---

# Update documentation

Use this skill when Eli invokes `$documentation` or asks for documentation work.

At the start, set this repository's `stage` to `finalization` in `../docs/repo-map.yaml` if the current stage differs. Identify the entry by repository name and `package.json` `eliware.id`. Run `npm run validate` and `npm test` from Docs after editing the map.

Read repository instructions and current documentation. Keep documentation accurate, concise, and aligned with current behavior. Remove redundant guidance from `AGENTS.md` and `README.md` when no convention requires it. Preserve unrelated changes.

Do not run CodeScope during this skill. Run CodeScope only when Eli invokes `$refactor` or `$codescope`.

Run the repository's required documentation checks. Fix issues caused by the changes.

Keep the Docs map stage at `finalization` when the work is complete. Run `npm run validate` and `npm test` from Docs after a stage change. Report changed files and checks.
