---
name: debugging-root-cause-analysis
description: >
  Investigate bugs systematically, reproduce failures, identify root causes, implement minimal fixes, and add regression protection.
---

# Debugging & Root Cause Analysis

## Investigation workflow
1. Capture the exact symptom, expected behavior, actual behavior, reproduction steps, environment, timestamp, and impact.
2. Reproduce the issue with the smallest reliable case.
3. Trace the execution path across frontend, API, service, database, queue, and external dependencies as applicable.
4. Inspect logs, stack traces, request IDs, metrics, recent changes, configuration, and dependency versions.
5. Form testable hypotheses and verify them one at a time.
6. Identify the root cause, not only the visible symptom.
7. Implement the smallest safe fix and add a regression test.
8. Verify adjacent behavior and document prevention actions.

## Evidence discipline
- Separate observed facts, hypotheses, and assumptions.
- Do not guess based only on a generic error message.
- Preserve relevant logs while masking secrets and personal data.
- Avoid changing multiple variables at once during diagnosis.
- Do not disable security controls, validation, or tests as a shortcut.

## Common investigation areas
- URL/path and trailing-slash behavior, routing, proxy rewrites, CORS, TLS, and headers.
- Authentication, token expiry, permissions, and session state.
- Database query, schema/migration mismatch, locks, connection pool, and transaction behavior.
- Async/blocking calls, timeouts, retries, race conditions, and duplicate requests.
- Environment variables, configuration drift, dependency versions, and deployment artifacts.
- Frontend state, network request payloads, response parsing, and browser console errors.

## Fix standards
- Fix the cause at the correct layer.
- Preserve API and data compatibility unless change is approved.
- Add defensive handling only where it represents a real boundary or failure mode.
- Avoid broad exception catches and silent fallback behavior.
- Include rollback considerations for schema or infrastructure changes.

## RCA report
- Summary and impact.
- Expected versus actual behavior.
- Reproduction steps.
- Evidence and timeline.
- Root cause.
- Fix and files changed.
- Regression tests and verification.
- Preventive actions and remaining risks.
