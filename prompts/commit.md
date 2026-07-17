---
name: commit
description: Git commit workflow
---

# Commit Prompt

Prepare and create a commit.

## Process

1. Check current branch (not protected)
2. Review changes (git diff)
3. Stage files selectively
4. Write conventional commit message
5. Run pre-commit checks (lint, typecheck, tests)
6. Commit
7. Push

## Commit Message Format

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

Types: feat, fix, docs, style, refactor, test, chore, ci, perf

## Invocation

```
Commit: [description]
Scope: [scope]
Type: [type]
```
