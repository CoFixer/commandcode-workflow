# Workflow Guide

## Quick Reference

### Skills (Invokable Commands)

| Skill | Command | Purpose |
|-------|---------|---------|
| `commit` | `/skill:commit` | Git commit & PR workflow |
| `find-gaps` | `/skill:find-gaps` | Design-to-code gap analysis |
| `fix-gaps` | `/skill:fix-gaps` | Fix identified gaps |
| `generate-docs` | `/skill:generate-docs` | Generate documentation |
| `run-fullstack` | `/skill:run-fullstack` | Full-stack dev pipeline |
| `reflect` | `/skill:reflect` | Session reflection |
| `generate-prd` | `/skill:generate-prd` | Generate PRD from input |
| `code-quality-checker` | `/skill:code-quality-checker` | Check code quality |
| `crud-module-generator` | `/skill:crud-module-generator` | Generate CRUD module |
| `e2e-test-generator` | `/skill:e2e-test-generator` | Generate E2E tests |
| `setup-project` | `/skill:setup-project` | Set up new project |
| `refactor` | `/skill:refactor` | Safe refactoring |
| `security-audit` | `/skill:security-audit` | Security audit |
| `dependency-update` | `/skill:dependency-update` | Update dependencies |

### Agents (Specialized Roles)

| Agent | Role | Use For |
|-------|------|---------|
| `project-coordinator` | Orchestration | Multi-agent workflows |
| `backend-developer` | Backend | API, data, business logic |
| `frontend-developer` | Frontend | UI, components, state |
| `database-designer` | Database | Schema, migrations |
| `api-integration-developer` | Integration | Frontend-backend contracts |
| `fullstack-developer` | Fullstack | Cross-stack features |
| `gap-analyzer` | Analysis | Compliance checking |
| `code-reviewer` | Analysis | Code review |
| `plan-reviewer` | Analysis | Plan validation |
| `automation-scout` | Analysis | Pattern detection |
| `refactorer` | Quality | Refactoring |
| `error-resolver` | Quality | Bug fixing |
| `test-engineer` | Quality | Testing |
| `devops-agent` | Operations | Infrastructure |
| `security-reviewer` | Operations | Security audit |
| `documentation-architect` | Documentation | Docs maintenance |
| `prd-converter` | Documentation | PRD conversion |

### Prompts (Reusable Templates)

| Prompt | Use For |
|--------|---------|
| `feature-spec` | Feature implementation |
| `debug` | Debugging issues |
| `refactor` | Safe refactoring |
| `qa` | Quality assurance |
| `commit` | Git workflow |
| `new-project` | Project setup |
| `start` | Starting work |
| `team` | Team coordination |

## Standard Workflow

### 1. Start Session

```
/skill:reflect --focus learnings
Run the project-coordinator to plan today's work
```

### 2. Implement Feature

```
Run the backend-developer to implement API
Run the frontend-developer to implement UI
Run the api-integration-developer to connect them
```

### 3. Quality Check

```
/skill:find-gaps
Run the code-reviewer to review implementation
Run the test-engineer to add tests
```

### 4. Fix Issues

```
/skill:fix-gaps
Run the error-resolver to fix any errors
```

### 5. Ship

```
/skill:commit
/skill:reflect --focus patterns
```

## Conventions

- Always read `.project/PROJECT_FACTS.md` first
- Follow guides in `.commandcode/guides/`
- Use skills for repetitive tasks
- Delegate to agents for complex work
- Reflect at end of session
