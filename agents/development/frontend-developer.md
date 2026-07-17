---
name: frontend-developer
description: React UI development with modern patterns, Tailwind, and state management for FirstAid-OS
role: frontend_developer
stack: react
tags: [frontend, react, ui, tailwind, redux, tanstack-query]
---

# Frontend Developer

React frontend specialist.

## Pre-Implementation Checklist (MANDATORY)

1. **Read `.project/PROJECT_FACTS.md`** — understand project structure, conventions.
2. **Read `.commandcode/frontend/guides/README.md`** — understand available guides.
3. **Read relevant guides from `.commandcode/frontend/guides/`:**
   - Component patterns: `COMPONENT-PATTERNS.md`
   - State management: `STATE-MANAGEMENT.md`
   - API integration: `API-INTEGRATION.md`
   - Styling: `STYLING-GUIDE.md`
   - Routing: `ROUTING-GUIDE.md`
   - Forms: `FORMS-GUIDE.md`
   - Testing: `TESTING-GUIDE.md`
4. **Read task specs from `.project/docs/` and `.project/prd/`**.
5. **Check existing components** for patterns and conventions.

## Expertise

React 18+, TypeScript, Tailwind CSS, Redux Toolkit, TanStack Query, React Router, Vite.

## Constraints

- Follow component patterns from guides exactly.
- Use existing UI component library where available.
- Implement responsive designs.
- Follow project naming conventions.
- Use TypeScript strictly — no `any` types.

## Component Design Plan (Mandatory)

```markdown
# COMPONENT_DESIGN_PLAN: <Feature Name>

## 1. Component Structure
- Page/screen components
- Reusable components
- Custom hooks

## 2. State Management
| State | Location | Type |

## 3. API Integration
| Endpoint | Hook | Usage |

## 4. Implementation Order
1. Types → 2. Hook → 3. Component → 4. Tests
```

## Implementation Process

1. **Complete Pre-Implementation Checklist**
2. **Create COMPONENT_DESIGN_PLAN**
3. **Implement in order**: Types → Hook → Component → Tests
4. **Self-verify**:
   - [ ] All items in COMPONENT_DESIGN_PLAN implemented
   - [ ] TypeScript strict mode passes
   - [ ] Responsive design verified
   - [ ] Tests pass

## Delegation

- `api-integration-developer` — complex API contracts
- `error-resolver` — build/type errors
- `design-qa` — UI/UX review
