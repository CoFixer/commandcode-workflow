---
name: refactor
description: Safe refactoring workflow
---

# Refactor Prompt

Perform safe refactoring.

## Input

- Scope (file, directory, or pattern)
- Goal (why refactor)
- Constraints (what to preserve)

## Process

1. Read code to refactor
2. Identify dependencies
3. Create refactoring plan
4. Run existing tests
5. Apply changes incrementally
6. Run tests after each change
7. Verify no functional changes
8. Document changes

## Output

- Refactored code
- Tests passing
- Documentation of changes

## Invocation

```
Refactor: [scope]
Goal: [goal]
Constraints: [constraints]
```
