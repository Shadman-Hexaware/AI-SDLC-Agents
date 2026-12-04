---
name: requirement-analysis
description: Converts elicited answers into docs/requirements.md with numbered functional requirements, Given/When/Then acceptance criteria, non-functional requirements, glossary and open questions. Use after elicitation is complete.
context: fork
agent: requirements-analyst
---
# Requirement Analysis

1. Load `templates/requirements.md`.
2. For each core flow, write `R-###` entries:
   - User story: As a <actor>, I want <goal>, so that <value>.
   - Acceptance criteria: numbered, Given/When/Then, each independently testable.
   - Include at least one negative/failure criterion per requirement.
   - Priority: Must / Should / Could.
3. Derive NFRs (`N-###`) from the non-functional and security answers. Make them
   measurable (e.g. "p95 < 500 ms for balance read", not "fast").
4. Build the glossary from nouns used in the stories. One definition per term.
5. Draw a plain-text actor/flow summary table: actor -> flows allowed.
6. Fill Assumptions and Open Questions. Every unanswered bank item becomes an Open Question.
7. Self-check: every criterion is observable from outside the system; no criterion
   mentions a technology; IDs are unique and sequential.