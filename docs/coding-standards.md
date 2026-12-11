# DevSync Coding Standards

## Backend (Java, Spring Boot)
- The base package is com.devsync.backend.
- Controllers live in the controller package, services in service, and data transfer objects in dto.
- Controllers never contain business logic. They only call a service.
- All REST endpoints start with /api.
- Every request body is validated with Jakarta Validation annotations such as @NotBlank and @Size.
- Class names use PascalCase. Methods and variables use camelCase.
- Every public service method has a short Javadoc comment.

## Error handling
- API errors return JSON with the fields timestamp, status and message.
- Stack traces are never returned to the client.

## Git
- Branch names look like feature/short-name.
- Commit messages start with a present-tense verb, for example "Add ping endpoint".
- API keys and passwords are never committed to Git.