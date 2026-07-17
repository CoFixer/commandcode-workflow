---
name: crud-module-generator
description: Generate a complete CRUD module. Invoke with '/skill:crud-module-generator'.
---

# CRUD Module Generator

Generates a complete CRUD module for backend frameworks.

## When to Use

- Creating new resources
- Standard CRUD operations
- Rapid prototyping
- Boilerplate reduction

## Generated Files

1. **Entity** — Database model
2. **DTOs** — Create, Update, Response
3. **Repository** — Data access layer
4. **Service** — Business logic
5. **Controller** — API endpoints
6. **Module** — NestJS/Angular module
7. **Tests** — Unit and integration tests

## Process

1. **Read requirements** — entity fields, relations
2. **Read project patterns** — existing modules
3. **Generate files** — following conventions
4. **Add to module** — register in app module
5. **Create migration** — database migration
6. **Verify** — type check, tests

## Invocation

```
/skill:crud-module-generator
```

With specification:

```
/skill:crud-module-generator --name User --fields "name:string,email:string,age:number"
/skill:crud-module-generator --name Product --relations "category:ManyToOne"
```

## Output

- Complete module files
- Migration file
- Test files
- Updated module registration
