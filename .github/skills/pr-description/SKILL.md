---
name: pr-description
description: Generates a PR title and body from the branch diff, ticket and test report, saved to docs/pr/T-###.md for pasting into the GitHub web UI. Use in release-engineer after commits exist.
---
# PR Description

1. Gather: `git log main..HEAD --oneline`, `git diff main...HEAD --stat`, the ticket,
   the test report.
2. Write `docs/pr/T-###.md`:
   - Title: `<type>(<scope>): <title> (T-###)`
   - Summary: 2-4 lines, business language, links requirement IDs.
   - Changes: bullets grouped by area (API, UI, DB, tests, CI).
   - Test evidence: suite counts, coverage figure, e2e flows run (from the report).
   - ADRs touched or added.
   - Checklist: DoD items from the ticket, each ticked or explained.
   - Reviewer notes: risk tag, anything needing extra eyes (money, auth).
3. Print web UI steps:
   1. `git push -u origin <branch>`
   2. Open `[https://github.com/<owner>/<repo>/compare/main...<branch>`](https://github.com/<owner>/<repo>/compare/main...<branch>`)
   3. Paste title and body; set base `main`.
   4. Add labels/reviewers if used.