---
name: find-gaps
description: Find design-to-code gaps and compliance issues. Invoke with '/skill:find-gaps'.
---

# Find Gaps

Systematically compares specifications against implementation to find gaps.

## When to Use

- After implementing a feature
- Before code review
- When requirements change
- During QA process

## Process

1. **Read specifications** — PRD, tickets, design docs
2. **Read implementation** — code, tests, docs
3. **Compare across categories**:
   - Features: missing functionality
   - API: missing endpoints, wrong contracts
   - UI: missing screens, wrong behavior
   - Data: missing fields, wrong types
   - Auth: missing permissions, wrong access
4. **Document gaps** — list with severity
5. **Suggest fixes** — specific actions

## Output Format

```markdown
# Gap Analysis Report

## Summary
- Total gaps: X
- Critical: Y
- Warnings: Z

## Gaps

### [Category] — [Severity]
**Expected:** ...
**Actual:** ...
**Location:** ...
**Fix:** ...
```

## Invocation

```
/skill:find-gaps
```

Or specify scope:

```
/skill:find-gaps --scope api
/skill:find-gaps --scope ui
/skill:find-gaps --scope auth
```
