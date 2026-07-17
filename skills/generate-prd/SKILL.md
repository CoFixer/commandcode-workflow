---
name: generate-prd
description: Generate PRD from client input or requirements. Invoke with '/skill:generate-prd'.
---

# Generate PRD

Converts client input or rough requirements into a structured PRD.

## When to Use

- Starting a new feature
- Client provides requirements
- Converting notes to formal spec
- Creating implementation specs

## Process

1. **Read input** — requirements, notes, client messages
2. **Clarify** — identify missing information
3. **Structure** — organize into PRD format
4. **Add details** — acceptance criteria, edge cases
5. **Validate** — check completeness

## PRD Structure

```markdown
# PRD: [Feature Name]

## Overview
...

## Goals
...

## Requirements
### Functional
- ...
### Non-Functional
- ...

## User Stories
- As a [role], I want [feature] so that [benefit]

## Acceptance Criteria
- [ ] Criteria 1
- [ ] Criteria 2

## Technical Notes
...

## Edge Cases
- ...

## Dependencies
- ...

## Timeline
...
```

## Invocation

```
/skill:generate-prd
```

With input:

```
/skill:generate-prd "User wants a login page with email and password"
```
