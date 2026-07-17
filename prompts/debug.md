---
name: debug
description: Systematic debugging workflow
---

# Debug Prompt

Systematically debug an issue.

## Input

- Error message or symptom
- Context (recent changes, environment)
- Steps to reproduce (if known)

## Process

1. Read error carefully
2. Check recent changes (git log, git diff)
3. Identify likely cause
4. Add logging or breakpoints
5. Test hypothesis
6. Apply fix
7. Verify fix
8. Check for similar issues

## Output

- Root cause identified
- Fix applied
- Tests added/updated
- Verification complete

## Invocation

```
Debug: [error description]
Context: [context]
Reproduce: [steps]
```
