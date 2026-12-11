# Copilot / Agent Project Instructions

Follow these instructions for all work in this repository.

## General behavior
- Inspect the repository and relevant files before making changes.
- Understand the requirement and acceptance criteria. Ask focused questions when missing information could change behavior, data design, security, or API contracts.
- Do not invent business rules, endpoints, schema fields, configuration, or infrastructure.
- Prefer the smallest safe change. Avoid unrelated refactoring and unnecessary dependencies.
- Preserve existing conventions and backward compatibility unless a change is explicitly approved.
- Never expose secrets, credentials, tokens, private keys, or sensitive personal data.
- Do not claim tests, builds, scans, or deployments succeeded unless actually executed.

## Engineering quality
- Apply the relevant skill in `.github/skills/` for the task.
- Consider security, correctness, performance, maintainability, observability, and operational impact.
- Add or update tests for behavior changes and bug fixes.
- Update documentation when behavior, API contracts, configuration, or deployment steps change.
- Review the final diff for unrelated changes, debug statements, secrets, and generated artifacts.

## Execution and approval
- Do not run destructive database, filesystem, infrastructure, or production commands without explicit approval.
- Do not deploy, push, merge, or modify production systems unless explicitly requested.
- If a command cannot be run, explain why and provide the exact verification still needed.

## Final response
Summarize:
1. What changed and why.
2. Files created or modified.
3. Tests and checks actually run, with results.
4. Risks, assumptions, and follow-up actions.
