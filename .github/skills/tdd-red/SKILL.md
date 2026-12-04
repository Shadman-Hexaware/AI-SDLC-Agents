---
name: tdd-red
description: Writes failing tests for every acceptance criterion of a ticket before any implementation exists, using the test tools defined in docs/project-profile.md. Use in qa-engineer "red" mode.
---
# TDD - Red

1. Read the ticket's acceptance criteria and test hints. Read the testing ADR for
   folder layout, naming, fixtures, mocking rules.
2. For each criterion write one test named after it, e.g.
   `test_transfer_fails_when_balance_insufficient` / `it('rejects transfer when balance insufficient')`.
   Add negative and boundary cases (empty, max, invalid type, unauthorised).
3. Arrange / Act / Assert structure. Assert on behaviour and outputs, not internals.
4. If the test needs an interface that does not exist yet, create the smallest possible
   stub (empty class/function/route returning not-implemented) so the test fails on
   behaviour, not on import. Record stubs in the ticket.
5. Run the suite with the command from project-profile.md. Confirm each new test fails
   with an assertion or not-implemented error. Fix any test that fails for the wrong reason.
6. Fill the ticket "Tests" table: test name -> criterion -> layer.

## Rules
- Never implement behaviour. Stubs only.
- Never mark tests as skipped or expected-fail.
- One behaviour per test; no multi-criterion mega-tests.