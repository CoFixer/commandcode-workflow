---
name: feature-spec
description: Feature implementation from specification
---

# Feature Spec Prompt

Implement a feature from specification.

## Input

- Feature name
- Requirements (PRD, ticket, or description)
- Acceptance criteria

## Process

1. Read `.project/PROJECT_FACTS.md` if exists
2. Read relevant guides from `.commandcode/guides/`
3. Analyze requirements
4. Create implementation plan
5. Implement feature
6. Add tests
7. Verify with gap analysis

## Output

- Implementation code
- Tests
- Documentation updates
- Gap analysis report

## Invocation

```
Implement feature: [feature name]
Requirements: [requirements]
Acceptance criteria: [criteria]
```
