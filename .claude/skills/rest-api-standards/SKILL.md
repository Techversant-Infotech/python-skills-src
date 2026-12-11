---
name: rest-api-standards
description: >
  Design, implement, and review consistent REST APIs, including resource naming, HTTP semantics, validation, pagination, errors, versioning, and compatibility.
---

# REST API Standards

## Contract-first design
- Identify consumers, use cases, authorization rules, data ownership, and compatibility constraints.
- Define request/response schemas and error formats before implementation for cross-team or public APIs.
- Follow established project conventions unless they are demonstrably unsafe or inconsistent.

## Resource and URL design
- Use nouns for resources and consistent plural collection names.
- Use path parameters for resource identity and query parameters for filtering, sorting, searching, and pagination.
- Keep URL construction centralized in clients; avoid inconsistent trailing-slash behavior.
- Use a consistent versioning strategy when versioning is required.
- Do not expose database implementation details in public resource names.

## HTTP semantics
- Use GET for safe reads, POST for creation/actions that do not fit resource updates, PUT for full replacement, PATCH for partial updates, and DELETE for deletion.
- Use appropriate status codes, including 200, 201, 202, 204, 400, 401, 403, 404, 409, 422, 429, and 5xx as applicable.
- Ensure GET requests do not mutate state.
- Make retryable operations idempotent where possible; use idempotency keys for sensitive create/payment-like operations when appropriate.

## Consistency
- Standardize success and error envelopes where the project requires them.
- Use consistent field naming, date/time formats (prefer ISO 8601 with timezone), nullability, and enum values.
- Validate all inputs and bound page size, sort fields, and filter complexity.
- Define stable pagination metadata and deterministic ordering.
- Return useful validation errors without exposing internals.

## Security and reliability
- Enforce authentication and object-level authorization.
- Apply rate limits and request-size limits where appropriate.
- Set timeouts for downstream calls and define bounded retry behavior.
- Configure CORS explicitly.
- Avoid leaking secrets, personal data, stack traces, or internal identifiers unnecessarily.

## Documentation and compatibility
- Maintain OpenAPI/Swagger schemas and examples.
- Document authentication, permissions, parameters, response codes, errors, and deprecation.
- Consider existing clients before changing fields, defaults, status codes, or URL behavior.
- Add contract or integration tests for critical endpoints.

## Review checklist
Check URL consistency, HTTP method semantics, trailing slash behavior, status codes, schema validation, pagination, authorization, error consistency, OpenAPI accuracy, and backward compatibility.
