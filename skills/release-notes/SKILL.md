---
name: release-notes
description: Write accurate release notes from changes since the latest stable Git tag.
---

# Update release notes

Use this skill when Eli invokes `$release-notes` or asks for release notes work.

At the start, set this repository's `stage` to `finalization` in `../docs/repo-map.yaml` if the current stage differs. Identify the entry by repository name and `package.json` `eliware.id`. Run `npm run validate` and `npm test` from Docs after editing the map.

Read repository instructions and inspect Git status. Find the latest stable tag. Restore `RELEASE_NOTES.md` from that tag, run `tagit notes`, and compare the output with Git history. Add all changes since the tag with today's date and the existing format. Preserve unrelated changes. Stop if the tagged notes file is missing.

Do not run CodeScope during this skill. Run CodeScope only when Eli invokes `$refactor` or `$codescope`.

Run `npm test`. Fix release-note related failures and rerun the test. Commit and push the notes after required checks pass. Run `tagit preflight` when TagIt applies. Do not publish a package unless Eli asks.

Keep the Docs map stage at `finalization` when the work is complete. Run `npm run validate` and `npm test` from Docs after a stage change. Report the tag, notes changes, checks, and blockers.
