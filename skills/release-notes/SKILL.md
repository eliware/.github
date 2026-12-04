---
name: release-notes
description: Write accurate release notes from changes since the latest stable Git tag.
---

# Update release notes

Use this skill when Eli invokes `$release-notes` or asks for release notes work.

At the start, use `$repo-map` to set this repository's `stage` to `finalization` when needed. Identify the record by repository name and `package.json` `eliware.id`.

Read repository instructions and inspect Git status. Find the latest stable tag. Restore `RELEASE_NOTES.md` from that tag, run `tagit notes`, and compare the output with Git history. Add all changes since the tag with today's date and the existing format. Preserve unrelated changes. Stop if the tagged notes file is missing.

Do not run CodeScope during this skill. Run CodeScope only when Eli invokes `$refactor` or `$codescope`.

Run `npm test`. Fix release-note related failures and rerun the test. Commit and push the notes after required checks pass. Run `tagit preflight` when TagIt applies. Do not publish a package unless Eli asks.

Use `$repo-map` to keep this repository's stage at `finalization` when the work is complete. Run `npm test` in this repository after the release-note changes. Commit and push the notes after tests pass. Report the tag, notes changes, checks, and blockers.
