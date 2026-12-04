---
name: module-breakdown
description: Breaks docs/architecture.md into modules and features with a dependency order and full requirement traceability, producing docs/modules.md. Use after architecture is approved.
---
# Module Breakdown

1. Create `docs/modules.md` with one section per module `M-##`:
   - Purpose, owned entities, public interface (API endpoints / UI routes).
   - Features `M-##.F-##`: one line each, with the `R-###` they satisfy.
   - Depends on: other modules.
2. Traceability matrix: `R-###` -> `M-##.F-##`. Every requirement appears exactly once.
   List orphan requirements and features with no requirement; fix or flag them.
3. Dependency order: topologically sorted list of modules. Foundation first
   (scaffold, CI, test harness, auth), then domain modules, then reporting/admin.
4. Risk notes: modules touching money, PII, or external systems get a "high-risk" tag
   that ticket-writer will carry forward.