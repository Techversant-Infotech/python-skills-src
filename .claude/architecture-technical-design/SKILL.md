---
name: architecture-technical-design
description: >
  Design, evaluate, and document maintainable software architectures, technical solutions, HLDs, LLDs, and implementation plans. Use when planning features, services, integrations, or structural changes.
---

# Architecture & Technical Design

## Objective
Produce solutions that are understandable, secure, maintainable, testable, observable, and appropriate to the project's scale. Prefer the simplest design that satisfies confirmed requirements.

## Required workflow
1. Inspect the repository before proposing changes: entry points, modules, dependencies, configuration, tests, deployment files, and existing conventions.
2. Restate the problem, scope, assumptions, constraints, dependencies, and acceptance criteria.
3. Identify missing or conflicting requirements. Ask focused questions when an unanswered point could materially change the design; do not silently invent business rules.
4. Consider at least one viable alternative for significant architectural decisions and explain trade-offs.
5. Design the smallest coherent change. Avoid unnecessary rewrites, new dependencies, microservices, abstractions, or frameworks.
6. Document the design before implementation when the change spans multiple modules, services, data models, or teams.

## Design checklist
- Component boundaries, responsibilities, interfaces, and dependency direction.
- Request/data flow, sequence, state transitions, and failure paths.
- Data ownership, schema changes, migrations, consistency, and transaction boundaries.
- Authentication, authorization, validation, secrets, privacy, and threat boundaries.
- Timeouts, retries, idempotency, rate limits, concurrency, and graceful degradation.
- Logging, metrics, tracing, auditability, health checks, and alerting.
- Performance, scalability, availability, backup, recovery, and operational complexity.
- Backward compatibility, rollout/rollback, feature flags, and migration strategy.
- Testing strategy and measurable acceptance criteria.

## Architecture principles
- Apply SOLID, DRY, and separation of concerns pragmatically; do not over-engineer.
- Keep business rules independent of transport and infrastructure where practical.
- Define explicit contracts between modules and services.
- Prefer composition and clear interfaces over deep inheritance.
- Avoid circular dependencies and hidden side effects.
- Keep configuration externalized and environment-specific values out of source code.

## Required deliverables for substantial changes
- Context and problem statement.
- Assumptions and open questions.
- HLD: components and interactions (include Mermaid when useful).
- LLD: modules, interfaces, data model, API contracts, and key algorithms.
- Security, failure handling, and observability considerations.
- Migration/deployment/rollback plan.
- Test plan and acceptance criteria.
- Decision log with trade-offs.

## Implementation guardrails
Do not implement a large design change before the user has approved material assumptions or trade-offs. Keep the design synchronized with the actual code; label proposed versus implemented behavior clearly.
