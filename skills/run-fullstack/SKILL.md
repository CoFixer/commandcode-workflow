---
name: run-fullstack
description: Full development lifecycle pipeline orchestrator. Invoke with '/skill:run-fullstack'.
---

# Fullstack Pipeline

Orchestrates the full development lifecycle from setup to deployment.

## Pipeline Phases

| # | Phase | Tier | Prerequisites | Output |
|---|---|------|---------------|--------|
| 1 | init | base | - | Project structure |
| 2 | prd | backend | init | Requirements doc |
| 3 | database | backend | prd | Entities, migrations |
| 4 | backend | backend | database | API endpoints |
| 5 | frontend | frontend | prd | UI screens |
| 6 | integrate | frontend | backend, frontend | Connected UI |
| 7 | test | stack | integrate | Test suite |
| 8 | qa | frontend | test | Quality verified |
| 9 | ship | base | qa | Deployment |

## Commands

```bash
# Show pipeline status
/skill:run-fullstack my-project

# Run next pending phase
/skill:run-fullstack my-project --run

# Run specific phase
/skill:run-fullstack my-project --phase backend

# Run all remaining phases
/skill:run-fullstack my-project --run-all

# Reset a phase
/skill:run-fullstack my-project --reset database
```

## Process

1. **Check current state** — what's completed
2. **Determine next phase** — based on dependencies
3. **Execute phase** — run appropriate agent
4. **Validate** — quality gates
5. **Update state** — mark complete
6. **Repeat** — next phase

## Quality Gates

Each phase must pass:
- Type check
- Tests
- Code review
- Gap analysis

## Invocation

```
/skill:run-fullstack
```

With options:

```
/skill:run-fullstack --phase backend
/skill:run-fullstack --run-all
/skill:run-fullstack --reset
```
