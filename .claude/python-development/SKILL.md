---
name: python-development
description: >
  Create, modify, and review Python code using clear, typed, maintainable, efficient, and secure practices. Use for Python modules, services, scripts, and shared libraries.
---

# Python Development

## Repository-first workflow
- Inspect the Python version, package manager, dependency files, project layout, formatter/linter configuration, and existing patterns.
- Follow the repository's conventions. Do not introduce a second tool or style without a reason.
- Make the smallest change that meets the requirement.

## Coding standards
- Follow PEP 8 and PEP 20 where applicable.
- Use descriptive names, focused functions, small cohesive modules, and explicit interfaces.
- Add type hints to public functions and non-trivial data structures.
- Use dataclasses, enums, protocols, and generics when they improve clarity.
- Use pathlib for filesystem paths and context managers for managed resources.
- Prefer standard-library solutions unless a dependency adds clear value.
- Avoid mutable default arguments, wildcard imports, unexplained constants, and duplicated logic.
- Use f-strings and modern syntax supported by the project's Python version.
- Document public APIs and non-obvious business rules.

## Reliability and errors
- Catch only exceptions that can be handled meaningfully.
- Preserve exception context with `raise ... from exc` when translating errors.
- Never silently swallow exceptions or return misleading success values.
- Validate external input at boundaries.
- Use deterministic behavior and explicit time zones for date/time logic.
- Ensure resources such as files, sockets, and database sessions are closed reliably.

## Security
- Never hard-code secrets, credentials, tokens, or private keys.
- Avoid unsafe deserialization, shell injection, path traversal, and dynamic code execution.
- Do not log passwords, tokens, personal data, or sensitive payloads.
- Use secure randomness for security-sensitive values.

## Performance
- Measure before optimizing.
- Avoid N+1 I/O, repeated expensive work, unbounded collections, and blocking operations in async paths.
- Use generators/streaming for large data where appropriate.
- Add caching only with a clear invalidation strategy.

## Completion checks
- Run focused tests and relevant lint/type checks available in the repository.
- Review the diff for unrelated changes, debug code, secrets, and compatibility issues.
- Report changed files, behavior, checks run, and any remaining risks.
