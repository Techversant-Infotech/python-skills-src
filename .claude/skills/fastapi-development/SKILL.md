---
name: fastapi-development
description: >
  Develop FastAPI services with clear routers, schemas, dependencies, service boundaries, async correctness, validation, security, and tests.
---

# FastAPI Development

## Repository inspection
Check Python and FastAPI versions, Pydantic version, ASGI server, package/dependency manager, application factory, routers, dependency injection, persistence layer, settings, and test setup.

## Application structure
- Separate routers, schemas, domain/business logic, persistence, and infrastructure according to project scale.
- Keep route handlers thin and delegate substantial business logic.
- Use Pydantic models for request/response contracts and settings.
- Use dependency injection for shared resources, authentication, authorization, and request-scoped sessions.
- Avoid circular imports and global mutable request state.

## API behavior
- Declare response models and explicit status codes.
- Validate path, query, header, and body inputs.
- Use consistent error response conventions and meaningful HTTP exceptions.
- Add pagination, filtering, and sorting with bounded inputs.
- Preserve backward compatibility unless a breaking change is explicitly approved.
- Configure CORS narrowly for known origins; never use wildcard origins with credentials.

## Async and resource handling
- Use `async def` only when the call path is genuinely async.
- Do not run blocking database, filesystem, or network calls directly on the event loop.
- Use async-compatible clients/drivers in async paths, or deliberately isolate blocking work.
- Set connection, read, and total timeouts for outbound requests.
- Close clients, sessions, and generators with lifespan/context management.
- Design retries with idempotency and bounded backoff.

## Security
- Enforce authentication and authorization on every protected operation.
- Validate JWT issuer, audience, expiry, signature, and allowed algorithms using trusted libraries.
- Store secrets in environment/secret management, never source control.
- Limit upload size/type and validate file content, not only filename extensions.
- Avoid leaking stack traces, internal paths, SQL, or secrets in responses.

## Testing and operations
- Test routers with dependency overrides, service logic independently, and persistence integration where appropriate.
- Cover validation failures, authorization, concurrency-sensitive behavior, and external-service failures.
- Provide health/readiness checks where required.
- Use structured logs, correlation/request IDs, metrics, and graceful shutdown.
- Run tests, lint, type checks, and formatting checks configured by the repository.
