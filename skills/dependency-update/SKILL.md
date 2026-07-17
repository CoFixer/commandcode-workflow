---
name: dependency-update
description: Update dependencies safely with validation. Invoke with '/skill:dependency-update'.
---

# Dependency Update

Updates project dependencies safely.

## When to Use

- Regular maintenance
- Security patches
- Feature updates
- Performance improvements

## Process

1. **Check outdated** — list outdated packages
2. **Review changelogs** — breaking changes
3. **Update incrementally** — one at a time
4. **Run tests** — verify functionality
5. **Fix issues** — resolve breaking changes
6. **Commit** — document updates

## Safety Rules

- Update one major dependency at a time
- Run full test suite after each update
- Check for breaking changes first
- Have rollback plan
- Update lock files

## Commands

```bash
# Check outdated
npm outdated

# Update specific
npm update package-name

# Update all (careful)
npm update

# Security audit
npm audit
npm audit fix
```

## Invocation

```
/skill:dependency-update
```

With options:

```
/skill:dependency-update --package react
/skill:dependency-update --security-only
/skill:dependency-update --all
```

## Output

- Updated packages
- Test results
- Breaking changes handled
- Documentation
