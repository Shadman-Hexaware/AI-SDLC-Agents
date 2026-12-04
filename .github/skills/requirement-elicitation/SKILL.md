---
name: requirement-elicitation
description: Structured question bank and gap detection for gathering requirements from a user. Use at the start of a project or feature when the problem space is not yet fully described.
---
# Requirement Elicitation

## Question bank (ask in batches of max 5, highest impact first)
1. Purpose: what problem does this solve, for whom, and what does success look like?
2. Actors: who uses it (roles), who administers it, any external systems?
3. Core flows: the 3-7 things a user must be able to do. Which is the single most important?
4. Data: what entities exist, which are sensitive (PII, money, health), retention needs?
5. Rules: business rules, limits, validations, edge cases the user already knows about.
6. Non-functional: expected users/load, availability, response time, browsers/devices,
   accessibility, localisation, audit/compliance.
7. Security: authentication, authorisation levels, password/MFA policy, session rules.
8. Integrations: email, payments, third-party APIs, imports/exports.
9. Out of scope: what explicitly should NOT be built in this version.
10. Constraints: deadline, team, hosting limits, tools the user can or cannot use.

## Gap detection
After each batch, compare answers against the bank and list "Still unknown" items.
Stop when every item is answered or explicitly deferred to Assumptions.

## Rules
- Never propose technology here.
- Paraphrase each answer back in one line to confirm understanding.
- Record anything the user defers as an Assumption with a default you will use.