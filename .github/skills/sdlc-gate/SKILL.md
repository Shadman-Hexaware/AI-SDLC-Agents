---
name: sdlc-gate
description: Reads and updates docs/sdlc-state.md to enforce phase gates. Use whenever a phase is completed, when the user types "approved", or when an agent needs to check whether it is allowed to start.
user-invocable: false
---
# SDLC Gate

## State file format (`docs/sdlc-state.md`)
| Phase | Status | Artifact | Updated |
|---|---|---|---|
| requirements | pending / in-progress / in-review / approved | docs/requirements.md | YYYY-MM-DD |
| architecture | ... | docs/project-profile.md, docs/architecture.md | |
| modules | ... | docs/modules.md | |
| tickets | ... | docs/tickets/ | |
| implementation | per-ticket, see Ticket Board | | |
| verification | per-ticket | docs/test-reports/ | |
| release | per-ticket | docs/pr/ | |

A "Ticket Board" table follows with one row per ticket:
`| T-### | title | todo / in-progress / implemented / verified / released |`

## Procedures
### Check permission to start phase P
1. Read the state file. Find the phase immediately before P.
2. If its status is not `approved`, respond: "Phase <prev> is <status>. I cannot start
   <P> until it is approved." and stop.

### Mark phase complete
1. Set status to `in-review`, update date.
2. Print: artifact path, 5-line summary, and "Type `approved` to continue or list changes."

### Approve
1. Accept only the exact token `approved` (case-insensitive, no other words).
2. Set status to `approved`, set the next phase to `pending`.
3. Print the next agent and message to send.