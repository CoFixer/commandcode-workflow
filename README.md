# .commandcode Workflow

A generic, comprehensive, and 100% invokable workflow system for CommandCode agents.

## Overview

This directory contains a complete workflow system that enables CommandCode to:

- **Orchestrate** multi-agent workflows
- **Invoke** specialized skills with `/skill:<name>`
- **Delegate** to specialized agents for complex tasks
- **Maintain** consistent patterns and quality gates

## Directory Structure

```
.commandcode/
├── README.md                          # This file
├── settings.json                      # Workspace configuration
├── agents/
│   ├── agent-registry.json            # Agent definitions registry
│   ├── orchestration/
│   │   └── project-coordinator.md     # Multi-agent orchestration
│   ├── development/
│   │   ├── backend-developer.md       # Backend specialist
│   │   ├── frontend-developer.md      # Frontend specialist
│   │   ├── database-designer.md       # Database specialist
│   │   ├── api-integration-developer.md # Integration specialist
│   │   └── fullstack-developer.md     # Cross-stack specialist
│   ├── analysis/
│   │   ├── gap-analyzer.md            # Gap analysis
│   │   ├── code-reviewer.md           # Code review
│   │   ├── plan-reviewer.md           # Plan validation
│   │   └── automation-scout.md        # Pattern detection
│   ├── quality/
│   │   ├── refactorer.md              # Refactoring
│   │   ├── error-resolver.md          # Error fixing
│   │   └── test-engineer.md           # Testing
│   ├── operations/
│   │   ├── devops-agent.md            # DevOps
│   │   └── security-reviewer.md       # Security audit
│   └── documentation/
│       ├── documentation-architect.md # Docs maintenance
│       └── prd-converter.md           # PRD conversion
├── skills/
│   ├── skill-rules.json               # Skill activation rules
│   ├── commit/                        # Git commit & PR workflow
│   ├── find-gaps/                     # Gap analysis
│   ├── fix-gaps/                      # Fix identified gaps
│   ├── generate-docs/                 # Generate documentation
│   ├── run-fullstack/                 # Full-stack pipeline
│   ├── reflect/                       # Session reflection
│   ├── generate-prd/                  # PRD generation
│   ├── code-quality-checker/          # Code quality check
│   ├── crud-module-generator/         # CRUD module generation
│   ├── e2e-test-generator/            # E2E test generation
│   ├── setup-project/                 # Project setup
│   ├── refactor/                      # Safe refactoring
│   ├── security-audit/                # Security audit
│   └── dependency-update/             # Dependency updates
├── prompts/
│   ├── feature-spec.md                # Feature implementation
│   ├── debug.md                       # Debugging workflow
│   ├── refactor.md                    # Refactoring workflow
│   ├── qa.md                          # Quality assurance
│   ├── commit.md                      # Git commit workflow
│   ├── new-project.md                 # New project setup
│   ├── start.md                       # Project startup
│   └── team.md                        # Team coordination
└── guides/
    ├── WORKFLOW-GUIDE.md              # Quick reference
    ├── BACKEND-PATTERNS.md            # Backend patterns
    └── FRONTEND-PATTERNS.md           # Frontend patterns
```

## How It Works

### Skills

Skills are invokable commands triggered with `/skill:<name>`:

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

### Agents

Agents are specialized roles for complex tasks. Register them in `agents/agent-registry.json`:

**Development Agents (5):**
- `backend-developer` — Backend specialist (`agents/development/backend-developer.md`)
- `frontend-developer` — Frontend specialist (`agents/development/frontend-developer.md`)
- `database-designer` — Database specialist (`agents/development/database-designer.md`)
- `api-integration-developer` — Integration specialist (`agents/development/api-integration-developer.md`)
- `fullstack-developer` — Cross-stack coordinator (`agents/development/fullstack-developer.md`)

**Analysis Agents (4):**
- `gap-analyzer` — Gap analysis (`agents/analysis/gap-analyzer.md`)
- `code-reviewer` — Code review (`agents/analysis/code-reviewer.md`)
- `plan-reviewer` — Plan validation (`agents/analysis/plan-reviewer.md`)
- `automation-scout` — Pattern detection (`agents/analysis/automation-scout.md`)

**Quality Agents (3):**
- `refactorer` — Refactoring (`agents/quality/refactorer.md`)
- `error-resolver` — Error fixing (`agents/quality/error-resolver.md`)
- `test-engineer` — Testing (`agents/quality/test-engineer.md`)

**Operations Agents (2):**
- `devops-agent` — DevOps (`agents/operations/devops-agent.md`)
- `security-reviewer` — Security audit (`agents/operations/security-reviewer.md`)

**Documentation Agents (2):**
- `documentation-architect` — Docs maintenance (`agents/documentation/documentation-architect.md`)
- `prd-converter` — PRD conversion (`agents/documentation/prd-converter.md`)

**Orchestration (1):**
- `project-coordinator` — Multi-agent orchestration (`agents/orchestration/project-coordinator.md`)

### Prompts

Reusable prompt templates for common tasks:

| Prompt | Purpose |
|--------|---------|
| `feature-spec` | Feature implementation from spec |
| `debug` | Systematic debugging |
| `refactor` | Safe refactoring |
| `qa` | Quality assurance |
| `commit` | Git commit workflow |
| `new-project` | New project setup |
| `start` | Project startup |
| `team` | Team coordination |

## Usage Examples

### Invoke a Skill

```
/skill:commit
/skill:find-gaps
/skill:generate-docs
/skill:run-fullstack
```

### Delegate to an Agent

```
Run the backend-developer to implement the user API
Run the frontend-developer to create the login page
Run the test-engineer to add tests for the auth flow
Run the project-coordinator to plan this feature
```

### Use a Prompt

```
Implement feature: User authentication
Requirements: Users can login with email and password
Acceptance criteria: JWT token returned, password hashed
```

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

## Creating New Skills

1. Create folder: `skills/{skill-name}/`
2. Add `SKILL.md` with frontmatter:
   ```markdown
   ---
   name: skill-name
   description: What this skill does and when to use it
   ---
   ```
3. Register in `skills/skill-rules.json`
4. Invoke with `/skill:skill-name`

## Creating New Agents

1. Create file: `agents/{category}/{agent-name}.md`
2. Add frontmatter with role and tags
3. Register in `agents/agent-registry.json`
4. Invoke with: `Run the {agent-name} to...`

## Configuration

Edit `settings.json` to customize:

- Workspace packages
- Skill auto-activation
- Default agent
- Preferences (code style, testing, etc.)

## Integration with .project

All frameworks share `.project/`:
- `.project/docs/` — Technical docs
- `.project/memory/` — Decisions, learnings
- `.project/status/` — Implementation status
- `.project/prd/` — Product requirements

**Rule**: Always update `.project/memory/DECISIONS.md` when making architectural choices, and `.project/memory/LEARNINGS.md` when discovering reusable patterns.
