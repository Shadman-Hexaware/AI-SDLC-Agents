---
name: architecture-design
description: Produces docs/architecture.md (context, containers, components, data model, cross-cutting concerns) and one ADR per significant decision in docs/adr/. Use after docs/project-profile.md exists.
---
# Architecture Design

## Inputs
`docs/requirements.md`, `docs/project-profile.md`.

## docs/architecture.md (use templates/architecture.md)
1. Context: system, actors, external systems (text + a Mermaid flowchart is acceptable).
2. Containers: frontend app, backend API, database, background jobs, each with
   responsibility and the stack element from project-profile.md.
3. Components inside the backend: domain modules and their boundaries. State which
   module owns which entity. No module reaches into another module's tables directly.
4. Data model: entities, key fields, relationships, invariants (e.g. "account balance
   never negative unless overdraft flag").
5. API surface: resource list or GraphQL schema outline, auth required per endpoint.
6. Cross-cutting: auth/authz, validation, error format, logging, audit trail, config,
   secrets handling, migrations.
7. Folder layout for the implementation repo.
8. NFR mapping: each `N-###` -> the mechanism that satisfies it.

## ADRs (use templates/adr-template.md, file `docs/adr/ADR-###-kebab-title.md`)
Write one ADR for every decision where a reasonable engineer could have chosen
differently. Mandatory set: database, auth strategy, API style, testing strategy and
layers, repository layout, error handling convention, money/precision handling if the
domain involves currency. Status starts as `proposed`; the user's `approved` on the
phase flips all to `accepted`.

## Rules
- Reference `R-###` / `N-###` IDs in every design choice.
- Keep it as simple as the requirements allow. No microservices unless an NFR demands it.