---
name: e2e-test-generator
description: Generate end-to-end tests for APIs and flows. Invoke with '/skill:e2e-test-generator'.
---

# E2E Test Generator

Generates end-to-end tests for critical user flows.

## When to Use

- New features
- Critical flows
- Regression prevention
- CI/CD pipeline

## Test Types

1. **API E2E**
   - Endpoint testing
   - Request/response validation
   - Authentication flows
   - Error handling

2. **UI E2E**
   - User journeys
   - Form submissions
   - Navigation flows
   - Cross-browser testing

## Process

1. **Identify flows** — critical user journeys
2. **Read implementation** — understand endpoints/UI
3. **Generate tests** — following project patterns
4. **Add fixtures** — test data
5. **Verify** — run tests

## Invocation

```
/skill:e2e-test-generator
```

With specification:

```
/skill:e2e-test-generator --flow "user-registration"
/skill:e2e-test-generator --endpoint "POST /api/users"
/skill:e2e-test-generator --all
```

## Output

- E2E test files
- Test fixtures
- Page objects (if UI)
- Test documentation
