---
name: security-auditing
description: >
  Review application code and configuration for security weaknesses using threat modeling, secure coding principles, dependency checks, and actionable remediation.
---

# Security Auditing

## Scope and approach
- Identify assets, trust boundaries, entry points, sensitive data, user roles, and likely abuse cases.
- Review code and configuration in context; distinguish confirmed vulnerabilities from risks requiring verification.
- Prioritize by exploitability, impact, exposure, and business context. Do not claim a tool finding is exploitable without validation.

## Core review areas
- Authentication, session handling, password storage, MFA, token validation, and account recovery.
- Authorization, tenant isolation, object-level access, privilege escalation, and insecure direct object references.
- Input validation, injection (SQL/NoSQL/OS/template), unsafe deserialization, SSRF, path traversal, and file upload handling.
- XSS, CSRF, CORS, clickjacking, security headers, and cookie settings.
- Secrets management, cryptography, key rotation, and sensitive logging.
- Rate limiting, brute-force controls, resource exhaustion, and denial-of-service exposure.
- Dependency vulnerabilities, outdated runtimes, insecure defaults, and supply-chain risks.
- Data retention, privacy, audit trails, backups, and access controls.

## Secure implementation rules
- Validate at trust boundaries and use parameterized queries.
- Apply least privilege and deny by default.
- Use maintained cryptographic libraries and safe algorithms; do not invent cryptography.
- Store password hashes using an appropriate password-hashing algorithm and library.
- Keep secrets out of source, logs, exceptions, and client bundles.
- Avoid verbose production errors and debug mode.
- Set explicit timeouts, payload limits, and safe redirect/URL policies.

## Tooling
Use repository-configured tools such as Bandit, Semgrep, pip-audit, dependency scanners, secret scanners, and static analysis where available. Inspect findings and suppress only with documented justification. Never run destructive or intrusive security tests against systems without explicit authorization.

## Finding format
For each finding report:
- Severity and confidence.
- File and line.
- Vulnerability and realistic impact.
- Evidence with secrets and personal data masked.
- Preconditions/exploitability.
- Specific remediation.
- Regression test or verification step.

## Completion
Summarize coverage, confirmed findings, unresolved risks, tools/checks run, and recommended next actions. Do not expose exploit instructions beyond what is necessary for authorized remediation.
