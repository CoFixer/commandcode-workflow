---
name: generate-docs
description: Generate API, database, and knowledge documentation. Invoke with '/skill:generate-docs'.
---

# Generate Docs

Generates comprehensive project documentation.

## When to Use

- After API changes
- For new features
- During onboarding
- For knowledge sharing

## Documentation Types

1. **API Documentation**
   - OpenAPI/Swagger specs
   - Endpoint documentation
   - Request/response examples

2. **Database Documentation**
   - Entity relationship diagrams
   - Schema documentation
   - Migration history

3. **Knowledge Documentation**
   - Architecture decisions
   - Development guides
   - Troubleshooting docs

## Process

1. **Read code** — understand current state
2. **Extract information** — APIs, entities, patterns
3. **Generate docs** — structured documentation
4. **Cross-reference** — link related docs
5. **Validate** — check accuracy

## Output

- Markdown documentation
- OpenAPI specs
- Diagrams (if supported)
- README updates

## Invocation

```
/skill:generate-docs
```

With specific type:

```
/skill:generate-docs --type api
/skill:generate-docs --type database
/skill:generate-docs --type all
```
