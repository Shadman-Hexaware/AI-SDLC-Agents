---
name: tdd-green
description: Turns pre-written failing tests green one at a time with minimal production code, then refactors safely. Use in feature-implementer after the plan is approved.
---
# TDD - Green and Refactor

Loop over failing tests in the order given in the approved plan:
1. Run only that test. Read the failure.
2. Write the minimum code to pass it. No speculative features, no extra parameters.
3. Run the whole suite. Confirm the green count increased and nothing regressed.
4. Refactor: duplication, naming, module boundaries from architecture.md, error format
   from the ADR. Run the suite again.
5. Commit nothing yet; release-engineer owns commits.

When all QA tests pass: run lint, type checks, build. Fix issues. Record in the ticket any
deviation from the plan and why.

## Rules
- Never edit a QA test except to fix a syntax error, and record even that in the ticket.
- If a test seems wrong, do not change it: add it to "Disputed tests" and stop.
- Keep changes inside the files listed in the approved plan; if you must touch more,
  say so before doing it.