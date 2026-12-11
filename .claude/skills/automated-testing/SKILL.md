---
name: automated-testing
description: >
  Plan and implement useful automated tests for Python services and web applications, including unit, integration, API, regression, and end-to-end tests.
---

# Automated Testing

## Test strategy
- Inspect the existing test framework, fixtures, naming, factories, coverage settings, and CI commands.
- Derive tests from acceptance criteria, business rules, risks, and previous defects.
- Prefer deterministic tests that are fast, isolated, and meaningful.
- Test behavior and contracts, not private implementation details.

## Test levels
- Unit: pure functions, domain rules, validators, and isolated services.
- Integration: database, cache, queue, filesystem, and external adapters.
- API: authentication, authorization, validation, status codes, response schemas, and pagination.
- End-to-end: critical user journeys and cross-service workflows when infrastructure permits.
- Regression: reproduce each reported defect before applying the fix, then retain the test.

## Coverage checklist
- Happy path and expected outputs.
- Missing, malformed, boundary, empty, and oversized inputs.
- Authentication and authorization failures, including cross-user/tenant access.
- Duplicate submissions, retries, idempotency, and concurrent updates.
- Database rollback, constraints, and transaction boundaries.
- External service timeout, error, malformed response, and partial failure.
- Time zones, date boundaries, and ordering where relevant.

## Test quality
- Use fixtures/factories and clear arrange-act-assert structure.
- Mock external boundaries, not the internal logic being tested.
- Avoid brittle assertions on incidental implementation details.
- Freeze or inject time, randomness, and environment dependencies when needed.
- Clean up test data and avoid shared mutable state.
- Never use production credentials or real customer data in tests.

## Python ecosystem
Use the repository's existing tools (for example pytest, Django TestCase, unittest, HTTPX TestClient, coverage). Do not add a new test dependency without justification.

## Completion
Run focused tests first, then broader relevant tests. Report exact commands and results, skipped tests, environment limitations, and coverage only when measured. Do not weaken or delete tests merely to make a build pass.
