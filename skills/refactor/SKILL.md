---
name: refactor
description: Plan and execute safe refactoring. Invoke with '/skill:refactor'.
---

# Refactor

Plans and executes safe, systematic refactoring.

## When to Use

- Code cleanup
- Pattern updates
- Performance improvement
- Technical debt reduction

## Process

1. **Analyze scope** — what needs refactoring
2. **Identify dependencies** — affected code
3. **Create plan** — step-by-step
4. **Execute** — small, safe changes
5. **Verify** — tests pass after each step
6. **Document** — what changed and why

## Refactoring Types

- Extract function/component
- Rename symbols
- Move code
- Simplify logic
- Remove duplication
- Update patterns
- Optimize imports

## Safety Rules

- Never refactor without tests
- Run tests after each change
- Commit after each step
- Keep changes small
- Have rollback plan

## Invocation

```
/skill:refactor
```

With scope:

```
/skill:refactor --file src/auth.ts
/skill:refactor --pattern "extract-function"
/skill:refactor --scope "remove-duplication"
```

## Output

- Refactoring plan
- Executed changes
- Verification results
- Documentation
