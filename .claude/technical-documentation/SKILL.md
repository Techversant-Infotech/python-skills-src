---
name: technical-documentation
description: >
  Create accurate, maintainable technical documentation from confirmed requirements and the actual codebase, including setup guides, API references, architecture, and runbooks.
---

# Technical Documentation

## Accuracy rules
- Inspect the current implementation and configuration before documenting behavior.
- Distinguish implemented behavior, planned behavior, assumptions, and known limitations.
- Never invent endpoints, environment variables, commands, database fields, or deployment details.
- Keep examples safe: use placeholders for secrets and non-production sample data.
- Prefer concise, task-oriented documentation with clear ownership and update points.

## Documentation types
- README: purpose, prerequisites, setup, configuration, run, test, and contribution workflow.
- Architecture: context, components, data flow, dependencies, decisions, and diagrams.
- API: methods, paths, authentication, permissions, parameters, request/response examples, status codes, and errors.
- Database: entities, relationships, constraints, indexes, migrations, and data lifecycle.
- Deployment: infrastructure assumptions, environment variables, build/release, health checks, rollback, and troubleshooting.
- Runbook: symptoms, diagnosis, safe recovery steps, escalation, and verification.
- Change notes: compatibility impact, migration steps, and deprecation schedule.

## Structure and style
- Use descriptive headings, short paragraphs, numbered procedures, and tables for reference data.
- Include prerequisites and expected outcomes for procedures.
- Use Mermaid diagrams when they clarify architecture or sequences.
- Provide copyable commands and mark the working directory and environment.
- Explain placeholders and avoid commands that can damage data without warnings.
- Link related documentation and identify the source of truth.

## Maintenance
- Update docs in the same change as code/API/config changes.
- Check examples against current code where feasible.
- Remove stale instructions and duplicate sources of truth.
- Include version/date context when behavior is version-dependent.

## Completion checklist
Confirm that a new team member can understand the purpose, configure the system, run it, test it, deploy or operate it, and troubleshoot common failures using the documentation.
