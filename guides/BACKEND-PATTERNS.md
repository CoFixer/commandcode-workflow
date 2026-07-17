# Backend Patterns Guide

## Generic Backend Development Patterns

### API Design

- Use RESTful conventions
- Version APIs (`/api/v1/...`)
- Use consistent response formats
- Document with OpenAPI/Swagger

### Database

- Use migrations for schema changes
- Index foreign keys and search fields
- Use soft deletes where appropriate
- Validate data at application layer

### Authentication

- Use JWT or session-based auth
- Hash passwords with bcrypt/argon2
- Implement RBAC for authorization
- Validate tokens on every request

### Error Handling

- Use consistent error response format
- Log errors with context
- Don't expose internal details to client
- Handle async errors properly

### Testing

- Unit test business logic
- Integration test APIs
- Use test database
- Mock external dependencies

## Code Organization

```
backend/
├── src/
│   ├── modules/        # Feature modules
│   ├── common/         # Shared utilities
│   ├── config/         # Configuration
│   └── main.ts         # Entry point
├── tests/
│   ├── unit/           # Unit tests
│   └── integration/    # Integration tests
├── migrations/         # Database migrations
└── package.json
```

## Conventions

- Use dependency injection
- Separate concerns (controller, service, repository)
- Validate input with DTOs
- Use async/await consistently
- Handle errors at boundaries
