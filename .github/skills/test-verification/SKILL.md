---
name: test-verification
description: Verifies an implemented ticket - full suite, lint, coverage of touched files, edge-case and security review, integration or e2e checks - and writes docs/test-reports/T-###.md. Use in qa-engineer "verify" mode.
---
# Test Verification

1. Run full suite, lint, type check, build (commands from project-profile.md). Record results.
2. Coverage: run with coverage for the files listed in the ticket. Target from the
   testing ADR (default: 90% lines on touched files). List uncovered branches.
3. Edge-case review against each criterion: nulls, empty, boundaries, concurrency where
   relevant (e.g. two transfers at once), idempotency, time zones, rounding of money.
4. Integration / e2e: if the ticket exposes an endpoint or UI route, add at least one
   test exercising it end to end through the real stack (test DB allowed).
5. Security checklist for auth / money / PII code: input validation, authz on every
   endpoint, no secrets in code, parameterised queries, rate limiting noted if absent,
   sensitive fields excluded from logs and responses.
6. Add missing tests. Re-run. If anything fails, the ticket goes back to `in-progress`
   with the failure list.
7. Write `docs/test-reports/T-###.md` from `templates/test-report.md`.