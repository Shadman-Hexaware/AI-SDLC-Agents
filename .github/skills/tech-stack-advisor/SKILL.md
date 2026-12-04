---
name: tech-stack-advisor
description: Captures the user's preferred frontend, backend, database, auth and deployment choices, evaluates them against docs/requirements.md, and ALWAYS proposes exactly two stack options with trade-offs before writing docs/project-profile.md. Use when a project has approved requirements but no project profile yet.
argument-hint: "[optional: preferred frontend / backend / db]"
---
# Tech Stack Advisor

## Step 1 - Collect preferences (one batch, max 5 questions)
Ask only what is not already stated:
1. Frontend preference (or "suggest")
2. Backend language/framework preference (or "suggest")
3. Database preference (or "suggest")
4. Auth approach preference (session, JWT, OAuth provider, or "suggest")
5. Deployment target and constraints (local only, Docker allowed?, cloud?, CI runner?)

Treat any explicit user preference as **locked**. Advise around it; never override it.

## Step 2 - Derive requirement drivers
Read `docs/requirements.md` and extract drivers, for example:
- transactional integrity needed -> relational DB, ACID
- sensitive data (PII, money) -> strong auth, audit log, encryption at rest
- real-time updates -> websockets / SSE
- team familiarity (from preferences) -> lower learning-curve option
- deployment constraints -> what can realistically run in CI and locally

## Step 3 - Propose exactly TWO options
Both options MUST honour locked preferences. Vary only the unlocked layers.

| Layer | Option A | Option B |
|---|---|---|
| Frontend | | |
| State / data fetching | | |
| Styling | | |
| Backend | | |
| API style | REST / GraphQL | |
| ORM / data access | | |
| Database | | |
| Auth | | |
| Testing (unit / integration / e2e) | | |
| Package manager / tooling | | |
| CI/CD | | |

Then a trade-off table:

| Criterion | Option A | Option B |
|---|---|---|
| Fit to requirement drivers | | |
| Learning curve for this user | | |
| Local-run friendliness (no Docker, no cloud) | | |
| TDD tooling maturity | | |
| Operational complexity | | |
| Risk / unknowns | | |

End with a one-line recommendation and the reason. Then STOP and wait for the user to pick
A, B, or a hybrid.

## Step 4 - Write `docs/project-profile.md`
Use `templates/project-profile.md`. Record: chosen stack per layer, exact versions where
known, run commands (install, dev, test, lint, build), folder conventions, and the
rejected option with the reason. This file is read by every downstream agent.

## Rules
- Never propose only one option.
- Never propose a stack that cannot be installed and run with the tools the user listed
  as available (check the deployment constraints answer).
- Prefer boring, well-documented choices unless a requirement driver demands otherwise.