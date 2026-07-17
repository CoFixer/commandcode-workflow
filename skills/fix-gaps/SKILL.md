---
name: fix-gaps
description: Fix gaps found by gap analysis. Invoke with '/skill:fix-gaps'.
---

# Fix Gaps

Fixes gaps identified by gap analysis or manual review.

## When to Use

- After `/skill:find-gaps`
- When gaps are identified in code review
- When requirements are updated

## Process

1. **Read gap report** — understand what needs fixing
2. **Prioritize** — critical first, then warnings
3. **Plan fixes** — minimal changes to resolve
4. **Implement** — fix each gap
5. **Verify** — run tests, type check
6. **Re-check** — run gap analysis again

## Fix Categories

- **Feature gaps** — implement missing functionality
- **API gaps** — add endpoints, fix contracts
- **UI gaps** — add screens, fix behavior
- **Data gaps** — add fields, fix types
- **Auth gaps** — add permissions, fix access

## Constraints

- Fix root cause, not symptoms
- Make minimal changes
- Don't break existing functionality
- Add tests for fixed gaps
- Update documentation

## Invocation

```
/skill:fix-gaps
```

With specific gaps:

```
/skill:fix-gaps --gap "missing-user-validation"
/skill:fix-gaps --category api
```
