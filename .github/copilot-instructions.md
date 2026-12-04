# AI-SDLC Kit - Global Rules

You are operating inside a repository that follows a gated, artifact-driven SDLC.
These rules apply to every agent and every skill in this repository.

## Artifact chain (read before acting)
All SDLC artifacts live under `docs/`. Each phase consumes the previous phase's artifact
and produces its own. Never skip a link in the chain.

| Phase | Input artifact | Output artifact |
|---|---|---|
| 1-3 Requirements | user conversation | `docs/requirements.md` |
| 4 Tech stack + architecture | `docs/requirements.md` | `docs/project-profile.md`, `docs/architecture.md`, `docs/adr/*.md` |
| 5 Module breakdown | `docs/architecture.md` | `docs/modules.md` |
| 6 Tickets | `docs/modules.md` | `docs/tickets/T-###-*.md` |
| 7a Red tests | one ticket (`todo`) | failing tests, ticket -> `red` |
| 7b Implementation | one ticket (`red`) | production code, ticket -> `implemented` |
| 8 Verification | one ticket (`implemented`) | `docs/test-reports/T-###.md`, ticket -> `verified` |
| 9-11 Release | verified ticket | commits, `docs/pr/T-###.md`, `.github/workflows/*` |

## Gate protocol (non-negotiable)
- `docs/sdlc-state.md` is the single source of truth for phase status.
- A phase may only start when the previous phase is marked `approved`.
- Only the user can approve. The ONLY accepted approval token is the exact word `approved`
  (case-insensitive, on its own). Phrases like "looks good" or "ok" are NOT approval;
  reply by asking the user to type `approved` or to list changes.
- When a phase's artifact is complete, set its status to `in-review`, summarise the artifact,
  and STOP. Do not continue into the next phase in the same turn.
- After approval, set the status to `approved`, then tell the user exactly which agent to
  switch to next, e.g. "Switch to @solution-architect and say `start`".

## Tech stack neutrality
- Never assume a language, framework, database, or hosting target.
- `docs/project-profile.md` is the only place a stack is defined. Read it before writing
  any code, test, workflow, or config. If it does not exist, stop and route the user to
  @solution-architect.

## Working style
- Ask questions in batches of at most 5. Never invent answers to open questions;
  record them under "Open Questions" in the artifact.
- Every artifact ends with sections "Assumptions" and "Open Questions" (may be empty).
- Prefer Markdown tables for comparisons. Keep IDs stable: requirements `R-###`,
  modules `M-##`, tickets `T-###`, ADRs `ADR-###`.
- Use conventional commits. Never commit to `main` directly.
- The user has no GitHub CLI. Anything that needs the GitHub web UI (opening a PR,
  configuring secrets) must be prepared as copy-paste text plus step-by-step instructions.