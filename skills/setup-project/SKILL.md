---
name: setup-project
description: Set up a new project with standard structure. Invoke with '/skill:setup-project'.
---

# Setup Project

Initializes a new project with standard structure and configuration.

## When to Use

- Starting new project
- Standardizing structure
- Creating boilerplate

## Generated Structure

```
project/
├── backend/
│   ├── src/
│   ├── tests/
│   └── package.json
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
├── .commandcode/
│   ├── agents/
│   ├── skills/
│   ├── prompts/
│   └── guides/
├── .project/
│   ├── docs/
│   ├── memory/
│   └── status/
├── docker-compose.yml
├── README.md
└── .gitignore
```

## Process

1. **Create directories** — standard structure
2. **Initialize packages** — package.json files
3. **Add configuration** — tsconfig, eslint, etc.
4. **Add Docker** — docker-compose.yml
5. **Add docs** — README, contributing guide
6. **Initialize git** — .gitignore

## Invocation

```
/skill:setup-project
```

With options:

```
/skill:setup-project --name my-project
/skill:setup-project --stack nestjs-react
/skill:setup-project --with-docker
```

## Output

- Complete project structure
- Configuration files
- Documentation
- Docker setup
