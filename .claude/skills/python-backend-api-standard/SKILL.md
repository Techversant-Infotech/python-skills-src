---
name: python-backend-api-standard
description: Mandatory standard for Python backend APIs (Django, Django REST Framework, FastAPI). Use when creating, changing or reviewing endpoints, URLs, routers, serializers, Pydantic schemas, views, auth, ORM queries, error handling, API tests or deployment config, and before opening a backend pull request.
---

# Python Backend API Development Standard

Applies to Django, Django REST Framework (DRF) and FastAPI.

## How to use this skill

- **Writing code:** follow every relevant rule below without being asked.
- **Reviewing code or preparing a PR:** go through the "PR review checklist" and report each item as Pass, Fail or N/A, with `file:line` evidence and a fix for each failure. Do not mark an item Pass unless you checked it.
- **Existing code that breaks a rule:** point it out. Do not rename or change live routes or response shapes without the user's approval, because clients may depend on them.

## 1. URLs and routing

- RESTful, lowercase paths, plural nouns for collections, hyphens between words.
- **No trailing slashes.**
- Version every API under `/api/v1/`.
- Keep URL structure consistent across modules. No duplicate routes.
- No unnecessary redirects. Clients must never depend on an automatic redirect.
- Routes behave consistently for GET, POST, PUT, PATCH and DELETE.
- Path parameters identify resources. Query parameters filter, sort and paginate.
- Never expose internal database table names in URLs.

| Operation | Method | Endpoint |
|---|---|---|
| List leads | GET | `/api/v1/leads` |
| Create lead | POST | `/api/v1/leads` |
| Lead details | GET | `/api/v1/leads/{id}` |
| Update lead | PUT | `/api/v1/leads/{id}` |
| Partial update | PATCH | `/api/v1/leads/{id}` |
| Delete lead | DELETE | `/api/v1/leads/{id}` |
| Lead activities | GET | `/api/v1/leads/{id}/activities` |
| Assign BD member | POST | `/api/v1/leads/{id}/assign-bd-member` |

### Framework settings for no trailing slash

DRF:

```python
# settings.py
APPEND_SLASH = False

# urls.py
router = DefaultRouter(trailing_slash=False)
router.register("leads", LeadViewSet, basename="lead")
urlpatterns = [path("api/v1/", include(router.urls))]
```

FastAPI:

```python
app = FastAPI(redirect_slashes=False)
router = APIRouter(prefix="/api/v1/leads", tags=["leads"])

@router.get("")          # /api/v1/leads
@router.get("/{lead_id}")  # /api/v1/leads/{lead_id}
```

## 2. Request handling and validation

- Validate all parameters, and every body with a DRF serializer or Pydantic schema.
- Validate required and optional fields, data types and formats, including email, phone and date.
- Validate resource IDs before database operations, and handle missing or invalid parameters.
- Reject unexpected fields where appropriate. Pydantic: `model_config = ConfigDict(extra="forbid")`. DRF ignores unknown fields by default, so add an explicit check.
- Prevent mass assignment: list serializer fields explicitly (no `fields = "__all__"` on writes) and mark server-controlled fields read-only.
- Apply request size limits. Never rely on frontend validation alone.

## 3. Response structure

Success:

```json
{
  "success": true,
  "message": "Leads retrieved successfully",
  "data": [],
  "meta": { "page": 1, "limit": 20, "total": 100 }
}
```

Error:

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": { "email": ["Invalid email address"] }
}
```

- Keep this shape and consistent data types everywhere. List endpoints return pagination `meta`.
- A 204 response has no body.
- Dates and datetimes use ISO 8601. Handle null and optional values consistently.
- Return only necessary fields. Never expose internal exception details.
- Framework defaults do not match this shape. Use a custom renderer, paginator and exception handler in DRF, and a response model plus exception handlers (including `RequestValidationError` and `HTTPException`) in FastAPI.

## 4. HTTP status codes

| Code | Use |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 204 | Success with no body |
| 400 | Invalid request or validation error |
| 401 | Authentication required |
| 403 | Permission denied |
| 404 | Resource not found |
| 405 | Method not allowed |
| 409 | Conflict or duplicate entry |
| 422 | Request data cannot be processed (common in FastAPI) |
| 429 | Too many requests |
| 500 | Internal server error |
| 503 | Service temporarily unavailable |

For validation errors, follow the project's existing choice of 400 or 422 and use it consistently.

## 5. Authentication and authorization

- Centralized authentication, with token validation (including expiry) on protected endpoints.
- Handle invalid and expired tokens.
- Role-based access control **and** resource-level permission checks. Scope querysets to what the user may access, to prevent IDOR.
- Apply requirements consistently across endpoints. Never rely only on frontend permission checks.
- Never return passwords, access tokens or secrets.

## 6. Database and ORM

- Prefer the ORM. Raw SQL must be parameterized.
- Avoid N+1 queries (`select_related` / `prefetch_related` in Django).
- Add appropriate indexes. Avoid unnecessary queries and writes.
- Use transactions for multi-step operations.
- Handle database exceptions and validate foreign key relationships.
- Soft delete where business requirements demand it.
- Review query performance for list and reporting APIs.

## 7. Performance

- Paginate list endpoints and return no unnecessary records.
- Cache where appropriate.
- No blocking calls inside `async` endpoints.
- Run long operations as background tasks.
- Set request timeouts, avoid unnecessary external calls, and rate limit where required.
- Monitor slow endpoints. Do not load large files into memory unnecessarily.

## 8. Security

- Validate and sanitize input. Prevent SQL injection, command injection, path traversal, IDOR and broken access control.
- CORS allows approved origins only. Never use a wildcard origin with credentialed requests.
- Protect sensitive endpoints.
- Secrets live in environment variables or a secrets manager. Never commit them to Git.
- No stack traces in production. No sensitive data in logs.
- Validate upload types and sizes, and apply correct file permissions.
- HTTPS in production.

## 9. Exception handling and logging

- Centralized exception handling. No broad `except` without proper logging.
- Log unexpected errors with stack traces internally only.
- Include a request or correlation ID.
- Log API failures and important business operations at appropriate levels.
- Never log passwords, tokens or sensitive data.
- Integrate error monitoring such as Sentry.

## 10. Documentation

- Maintain Swagger/OpenAPI: parameters, body schemas, response structures, status codes, authentication, pagination and filtering.
- Update docs in the same change as the code. Documented URLs must match real routes.

## 11. Testing

- Unit tests for business logic and integration tests for APIs.
- Cover success, validation failure, authentication and authorization, invalid IDs, duplicates, transaction failure, pagination, filtering and every supported method.
- Test URLs with and without trailing slashes, and confirm nothing depends on a redirect.
- Test concurrency where relevant.
- Verify behavior through direct backend calls **and** the Next.js proxy.

## 12. Deployment and configuration

- Separate development, staging and production configurations with correct environment variables.
- Consistent API base paths across environments.
- Nginx: check `proxy_pass` path handling, forwarding of methods and headers, body size limits and timeouts.
- Debug mode off in production. Run migrations safely.
- Verify production CORS and HTTPS, then test APIs after deployment.

## Tools

| Purpose | Tool |
|---|---|
| Formatting and linting | Ruff |
| Security | Bandit, Semgrep |
| Dead code | Vulture |
| Tests and coverage | Pytest, Coverage.py |
| API testing | Postman |
| API docs | Swagger / OpenAPI |
| Error monitoring | Sentry |
| Dependency vulnerabilities | pip-audit |
| Type checking | MyPy |

Run the tools the project has configured. If one is missing, say so instead of reporting it as passed.

## PR review checklist (mandatory)

| # | Item | Priority |
|---|---|---|
| 1 | RESTful URL naming | High |
| 2 | No trailing slash in endpoints | High |
| 3 | Request validation | High |
| 4 | Correct HTTP methods and status codes | High |
| 5 | Authentication and authorization | Critical |
| 6 | Optimized database queries | High |
| 7 | SQL injection and security checks | Critical |
| 8 | Centralized exception handling | High |
| 9 | Consistent response structure | Medium |
| 10 | API documentation updated | Medium |
| 11 | Unit and integration tests added | High |
| 12 | Logging and monitoring | Medium |
| 13 | No sensitive information exposed | Critical |
| 14 | Tested through frontend interactions | High |

## Definition of done

An API is complete only when the URL follows the convention; validation, authentication and authorization are verified; queries are optimized; responses are standardized; exception handling and logging are in place; security checks are complete; unit and integration tests pass; Swagger is updated; it has been tested by direct calls and through the frontend; code review is complete; and no critical security issues remain.

Never claim a manual step (frontend testing, code review, deployment checks) is done without confirmation. List it as pending.
