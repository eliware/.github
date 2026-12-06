---
name: issues
description: List open issues in the current Eliware repository with the CEO report.
---

# List open issues

Use this skill when Eli invokes `$issues` or asks for the issues skill.

## Confirm the repository

Identify the current repository from its Git root and `origin` remote.

If the remote does not identify the repository, use the repository Eli named. If the target remains unclear, report that and stop.

## Get the report

Run the CEO issue report from the CEO repository root with the confirmed repository name:

```sh
npm run issues -- --include-low --include-blocked --repo eliware/repository-name
```

Replace `eliware/repository-name` with the confirmed repository name. Check the command exit status.

Report the complete Markdown output without changing its rows or totals. It includes urgency/importance codes, creation dates, linked issue titles, blocker status, counts, and totals.

If the command succeeds and reports zero issues, report that no open issues exist. If the command fails, report the failure and any returned entries. Do not report an empty list after a command failure.

## Scope

This skill only lists and reports issues. Do not create, edit, close, or update issues.

Do not modify files, run tests, commit, push, or run TagIt preflight.
