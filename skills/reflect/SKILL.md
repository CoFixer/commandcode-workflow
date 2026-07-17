---
name: reflect
description: Analyze conversation for learnings, patterns, and improvements. Invoke with '/skill:reflect'.
---

# Reflect

Analyzes the current session for learnings and patterns.

## When to Use

- End of session
- After completing a feature
- When discovering new patterns
- Before creating new skills

## Analysis Areas

1. **Learnings**
   - New patterns discovered
   - Mistakes made and how to avoid
   - Better approaches found
   - Project-specific conventions

2. **Patterns**
   - Repetitive tasks that could be automated
   - Common code patterns
   - Useful abstractions
   - Testing patterns

3. **Improvements**
   - Process improvements
   - Documentation gaps
   - Tool suggestions
   - Workflow optimizations

## Output Format

```markdown
# Session Reflection

## Learnings
- ...

## Patterns Discovered
- ...

## Automation Opportunities
- ...

## Documentation Needs
- ...

## Action Items
- [ ] ...
```

## Storage

Save to `.project/memory/LEARNINGS.md` and `.project/memory/DECISIONS.md`.

## Invocation

```
/skill:reflect
```

With focus:

```
/skill:reflect --focus patterns
/skill:reflect --focus learnings
/skill:reflect --focus automation
```
