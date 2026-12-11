---
name: code-review
description: >
  Perform practical, evidence-based code reviews focused on correctness, security, regressions, performance, maintainability, and test coverage.
---

# Code Review

## Review behavior
- Review the actual diff and surrounding code; understand the intended behavior and repository conventions.
- Prioritize defects over style preferences.
- Do not rewrite code unless asked. Report findings first.
- Do not report speculative issues as confirmed defects.
- Check whether the change solves the stated requirement and preserves existing behavior.

## Review dimensions
1. Correctness: logic, edge cases, state transitions, null/empty values, ordering, and boundary conditions.
2. Security: authentication, authorization, validation, injection, secrets, data exposure, and unsafe file/network operations.
3. Reliability: exceptions, transactions, retries, idempotency, concurrency, resource cleanup, and failure handling.
4. Performance: query count, N+1 access, algorithmic complexity, blocking I/O, memory, and pagination.
5. Maintainability: cohesion, naming, duplication, coupling, complexity, and unnecessary abstractions.
6. Compatibility: API contracts, database migrations, configuration, Python/framework versions, and existing clients.
7. Testing: meaningful unit/integration/regression tests and missing negative cases.
8. Operations: logs, metrics, configuration, deployment, rollback, and observability.

## Finding standards
- Every finding must identify a concrete file and line or narrow line range.
- Explain the failure scenario and user/system impact.
- Assign priority: P0 critical, P1 high, P2 medium, P3 low.
- Provide a concise, actionable fix.
- Avoid style-only comments unless the repository explicitly requires the convention.
- Do not duplicate findings for the same root cause.

## Output format
### Summary
Brief overall assessment and risk.

### Findings
For each:
- `[P1] Short title`
- `File: path:line`
- Problem and scenario.
- Impact.
- Recommended fix.
- Suggested regression test.

### Checks
List tests, linters, scanners, and manual checks run; clearly state anything not run.

## Final rule
If no actionable defects are found, say so, but mention review scope and unverified areas. Never invent findings or claim tests passed unless they were run.
