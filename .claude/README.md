# VS Code Python Lead Agent Skill Pack

This pack contains 12 reusable Agent Skills and a sample repository-wide instruction file.

## Contents
- `.claude/skills/*/SKILL.md` — individual skills
- `.claude/instructions.md` — global repository instructions

## Installation

The resulting layout should be:

```text
your-project/
└── .claude/
    ├── instructions.md
    └── skills/
        ├── architecture-technical-design/SKILL.md
        ├── python-development/SKILL.md
        ├── django-development/SKILL.md
        ├── fastapi-development/SKILL.md
        ├── postgresql-optimization/SKILL.md
        ├── rest-api-standards/SKILL.md
        ├── security-auditing/SKILL.md
        ├── code-review/SKILL.md
        ├── automated-testing/SKILL.md
        ├── debugging-root-cause-analysis/SKILL.md
        ├── docker-deployment/SKILL.md
        └── technical-documentation/SKILL.md
```

## Usage
Ask the agent to perform a task normally. It should select relevant skills from their descriptions. You can also explicitly request a skill, for example:
- "Use the architecture-technical-design and rest-api-standards skills to design this endpoint."
- "Use security-auditing and code-review to review this pull request."

Review and adapt these standards to your project's actual Python/framework versions, architecture, and team conventions.
