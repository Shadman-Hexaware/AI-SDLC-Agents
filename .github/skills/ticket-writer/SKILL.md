---
name: ticket-writer
description: Writes implementable ticket files in docs/tickets/ from docs/modules.md using templates/ticket.md, including acceptance criteria, test hints for qa-engineer, dependencies and definition of done. Use when creating or re-slicing tickets.
---
# Ticket Writer

For each planned ticket:
1. File: `docs/tickets/T-###-kebab-title.md` from `templates/ticket.md`.
2. Copy the acceptance criteria verbatim from the referenced `R-###` (do not paraphrase;
   qa-engineer turns these into tests one-to-one).
3. Test hints: which layer each criterion is best tested at (unit / integration / e2e),
   fixtures or seed data needed, external calls to mock.
4. Implementation hints: files/modules likely touched, ADRs to respect. Hints, not
   prescriptions.
5. Dependencies: ticket IDs that must be `verified` first.
6. Definition of done (fixed list): all QA tests green, lint clean, no skipped tests,
   ticket updated, test report exists, conventional commits, PR body prepared.
7. Size S/M/L and risk tag from modules.md.
8. Add the ticket to the Ticket Board as `todo`.