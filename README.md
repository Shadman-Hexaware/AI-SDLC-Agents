# AI-SDLC-Agents(kit)

Reusable GitHub Copilot agents and skills implementing a gated, TDD-first SDLC.
No code lives here; it is installed into each implementation repository.

## Install into a new project
1. Create the implementation repo, clone it, open it in VS Code.
2. Copy `.github/` and `templates/` from this kit into the repo root (or
   `git subtree add --prefix=.sdlc <kit-url> main --squash` and symlink `.github`).
3. Commit: `chore(sdlc): add ai-sdlc-kit`.
4. In Copilot Chat choose `@sdlc-orchestrator` and send `start`.

## Phase flow
requirements -> architecture -> modules -> tickets -> per ticket: red -> implement -> verify -> release

Each phase ends in `in-review`; type the single word `approved` to advance.

## Agents
| Agent | Say | Produces |
|---|---|---|
| sdlc-orchestrator | start / resume | routing, docs/sdlc-state.md |
| requirements-analyst | start | docs/requirements.md |
| solution-architect | start | project-profile, architecture, ADRs, modules |
| delivery-planner | start | docs/tickets/ |
| qa-engineer | red T-### / verify T-### | failing tests / test report |
| feature-implementer | implement T-### | production code |
| release-engineer | release T-### | commits, PR body, CI workflow |

## Requirements
VS Code with GitHub Copilot, git, and the runtimes your chosen stack needs.
No GitHub CLI required.