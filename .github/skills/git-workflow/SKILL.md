---
name: git-workflow
description: Branch naming, logical staging and Conventional Commits for one ticket, without GitHub CLI. Use in release-engineer before committing.
---
# Git Workflow

1. `git status` and `git diff --stat`. Confirm only files related to T-### changed.
2. Branch: `git switch -c feat/T-###-short-title` (types: feat, fix, chore, test, docs, ci).
   If already on the branch, continue.
3. Group changes into logical commits, typically:
   - `test(scope): add failing tests for T-### <title>`
   - `feat(scope): implement <behaviour> (T-###)`
   - `refactor(scope): ...` if significant
   - `docs(sdlc): update ticket and test report for T-###`
   - `ci: add workflow` when applicable
4. Commit message body: what and why, reference `R-###` IDs, `Refs: T-###`.
5. Show `git log --oneline main..HEAD` for approval before executing commits.
6. Never push without the explicit word `push`. Never commit to main.