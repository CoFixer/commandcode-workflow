---
name: security-audit
description: Run security audit on codebase. Invoke with '/skill:security-audit'.
---

# Security Audit

Performs comprehensive security audit of the codebase.

## When to Use

- Before release
- Regular security checks
- After major changes
- Compliance requirements

## Audit Areas

1. **Authentication**
   - Password handling
   - Session management
   - Token security
   - MFA

2. **Authorization**
   - RBAC implementation
   - Permission checks
   - Resource access
   - API protection

3. **Data Protection**
   - Encryption
   - PII handling
   - Data retention
   - Secure transmission

4. **Common Vulnerabilities**
   - OWASP Top 10
   - Injection attacks
   - XSS
   - CSRF

## Process

1. **Read code** — security controls
2. **Identify risks** — potential vulnerabilities
3. **Test assumptions** — verify security claims
4. **Document findings** — with severity
5. **Suggest fixes** — specific actions

## Output Format

```markdown
# Security Audit Report

## Summary
- Critical: X
- High: Y
- Medium: Z
- Low: W

## Findings

### [Severity] — [Category]
**Issue:** ...
**Risk:** ...
**Fix:** ...

## Recommendations
- ...

## Compliance
- [ ] Requirement met
```

## Invocation

```
/skill:security-audit
```

With scope:

```
/skill:security-audit --scope api
/skill:security-audit --scope auth
/skill:security-audit --scope all
```
