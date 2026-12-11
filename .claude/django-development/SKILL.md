---
name: django-development
description: >
  Build and maintain Django and Django REST Framework applications using the project's established patterns, secure ORM usage, migrations, serializers, views, and tests.
---

# Django Development

## Repository inspection
Identify Django version, installed apps, settings layout, URL structure, middleware, authentication, database, DRF configuration, task queues, and test conventions before editing.

## Application structure
- Keep models focused on persistence and domain invariants.
- Put reusable business workflows in clearly named service/domain functions when that matches the project.
- Keep views/viewsets thin: authenticate, authorize, validate, call business logic, and shape the response.
- Use serializers for input/output validation and representation.
- Use managers/querysets for reusable query behavior; avoid hiding complex workflows in model properties or signals.
- Use signals only for decoupled side effects that genuinely fit signal semantics; avoid implicit core business flows.

## ORM and database
- Prevent N+1 queries with `select_related` and `prefetch_related`.
- Select only required columns when beneficial.
- Use database constraints for invariants that must hold under concurrency.
- Use `transaction.atomic()` for multi-step writes that must succeed or fail together.
- Make migrations small, reversible where possible, and safe for production-sized tables.
- Never edit an already-applied migration to change history.
- Avoid raw SQL unless ORM cannot express the operation clearly or efficiently; parameterize raw SQL.

## API and security
- Enforce object-level and action-level permissions; authentication alone is not authorization.
- Validate query parameters, request bodies, uploads, and pagination limits.
- Use explicit serializer fields; avoid exposing internal model fields by default.
- Apply CSRF protections where relevant, secure cookie settings, throttling, and safe CORS configuration.
- Return consistent status codes and error formats in line with existing API contracts.

## Performance and operations
- Avoid queries in loops and expensive work in request/response paths.
- Use background jobs for suitable long-running tasks with retry/idempotency design.
- Use structured logging and avoid sensitive data.
- Keep settings environment-specific and secrets outside version control.

## Tests
Test model constraints, serializers, permissions, API behavior, edge cases, migrations where relevant, and transaction behavior. Include regression tests for reported bugs.

## Before completion
Run relevant Django checks, migrations check, tests, and configured lint/type checks. Review generated migrations and API compatibility.
