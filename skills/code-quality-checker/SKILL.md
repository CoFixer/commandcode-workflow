---
name: code-quality-checker
description: Check code quality and suggest improvements. Invoke with '/skill:code-quality-checker'.
---

# Code Quality Checker

Analyzes code for quality issues and suggests improvements.

## When to Use

- Before committing
- During code review
- Refactoring preparation
- Quality assurance

## Checks

1. **Code Style**
   - Consistency
   - Naming conventions
   - Formatting

2. **Complexity**
   - Function length
   - Cyclomatic complexity
   - Nesting depth

3. **Best Practices**
   - DRY principle
   - SOLID principles
   - Design patterns

4. **Security**
   - Input validation
   - Authentication checks
   - Data exposure

5. **Performance**
   - Algorithm efficiency
   - Database queries
   - Memory usage

## Output Format

```markdown
# Code Quality Report

## Score: X/100

## Issues

### [Severity] — [Category]
**Location:** ...
**Issue:** ...
**Suggestion:** ...

## Positive Findings
- ...

## Recommendations
- ...
```

## Invocation

```
/skill:code-quality-checker
```

With scope:

```
/skill:code-quality-checker --file src/auth.ts
/skill:code-quality-checker --directory src/
/skill:code-quality-checker --type security
```
