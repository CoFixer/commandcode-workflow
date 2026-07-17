# Frontend Patterns Guide

## Generic Frontend Development Patterns

### Component Design

- Use functional components
- Keep components small and focused
- Extract reusable logic into hooks
- Use composition over inheritance

### State Management

- Use local state for component-specific data
- Use global state for shared data
- Keep state normalized
- Avoid prop drilling

### API Integration

- Use custom hooks for data fetching
- Handle loading and error states
- Cache data appropriately
- Invalidate cache on mutations

### Styling

- Use consistent design system
- Prefer CSS-in-JS or utility classes
- Make components responsive
- Support dark mode if applicable

### Testing

- Unit test components and hooks
- Integration test user flows
- Mock API calls
- Test accessibility

## Code Organization

```
frontend/
├── src/
│   ├── components/     # Reusable components
│   ├── pages/          # Page components
│   ├── hooks/          # Custom hooks
│   ├── services/       # API services
│   ├── store/          # State management
│   ├── types/          # TypeScript types
│   └── utils/          # Utilities
├── public/             # Static assets
└── package.json
```

## Conventions

- Use TypeScript strictly
- Prefer explicit types over `any`
- Handle errors gracefully
- Show loading states
- Optimize re-renders
- Follow accessibility guidelines
