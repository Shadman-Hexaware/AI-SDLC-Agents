---
applyTo: "docs/**"
---
Artifacts under docs/ follow these conventions:
- IDs: R-### requirements, N-### non-functional, M-## modules, M-##.F-## features,
  T-### tickets, ADR-### decisions. Never renumber; mark superseded items instead.
- Every artifact ends with "## Assumptions" and "## Open Questions" sections.
- Dates in DD-MM-YYYY. Status values are lower-case single words.
- Acceptance criteria use Given / When / Then and never mention a technology.
- Tables over prose for anything comparative or enumerable.
- When editing docs/sdlc-state.md, change only the rows you own and update the date.