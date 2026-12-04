---
name: cicd-scaffold
description: Creates or updates a GitHub Actions CI workflow that installs, lints, tests and builds the project using the commands in docs/project-profile.md. GitHub Actions only. Use in release-engineer or for ticket T-002.
---
# CI/CD Scaffold (GitHub Actions)

1. Read `docs/project-profile.md` commands and package managers.
2. Create `.github/workflows/ci.yml` if absent:
   - Triggers: `pull_request` to main, `push` to main.
   - One job per side (backend, frontend) or a matrix; cache dependencies
     (`actions/setup-node` with pnpm cache, `actions/setup-python` with pip cache).
   - Steps: checkout, setup runtime (versions from profile), install, lint, test with
     coverage, build. Upload coverage artifact.
   - Services block for the database if integration tests need one (e.g. postgres).
3. If the workflow exists, diff it against the profile commands and update only what
   is missing.
4. Secrets: reference as `${{ secrets.NAME }}`; list each name and tell the user to add
   it under Settings -> Secrets and variables -> Actions in the web UI.
5. Deployment: leave a commented `deploy` job placeholder. Do not implement until the
   user adds a hosting target to project-profile.md (future enhancement).
6. Add a status badge snippet for README.md.