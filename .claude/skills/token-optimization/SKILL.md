---
name: token-optimization
description: >
  Minimize AI agent token consumption, context usage, unnecessary tool calls,
  and output verbosity while maintaining correctness, security, and code quality.
---

# Token Optimization

## Core Objective
Use the minimum necessary tokens to complete development tasks accurately without compromising code quality, security, or functionality.

## Context Management
- Read only files relevant to the current task.
- Avoid scanning the entire repository unless necessary.
- Do not repeatedly read files already available in context.
- Focus on relevant functions, classes, and modules.
- Avoid loading unnecessary documentation and dependencies.
- Reuse established project context.

## Code Generation
- Modify only the required files and code sections.
- Avoid rewriting unchanged code.
- Do not generate unnecessary comments or documentation.
- Reuse existing utilities, services, and components.
- Avoid unnecessary abstractions and dependencies.
- Prefer concise, maintainable implementations.

## Tool Usage
- Avoid unnecessary terminal commands and repeated tool calls.
- Combine independent inspection operations where practical.
- Run focused tests before broader test suites.
- Avoid repeatedly searching for information already established.
- Do not run expensive operations without a clear purpose.

## Response Optimization
- Provide concise implementation summaries.
- Avoid repeating the user's requirements.
- Report only relevant files and changes.
- Show errors and important warnings directly.
- Avoid lengthy explanations unless requested.

## Debugging
- Start with the reported error and relevant execution path.
- Avoid unrelated code reviews.
- Identify the root cause before modifying code.
- Do not repeatedly retry unsuccessful approaches without new evidence.

## Safety and Quality
- Never skip security validation to save tokens.
- Never omit necessary tests for critical functionality.
- Never ignore relevant project instructions.
- Never sacrifice correctness for shorter responses.
- Ask questions when missing requirements could cause incorrect implementation.

## Completion Report
Provide only:
1. Changes made.
2. Files modified.
3. Tests executed and results.
4. Important risks or pending items.