# Backend

[Engineering Notes](../README.md) › Backend

How server-side applications receive requests, apply business logic, manage state, and return responses reliably and securely.

The backend is where most application complexity lives: it validates input, enforces permissions, talks to databases and other services, and must keep working under load and partial failure. The documents in this category explain the mechanisms behind common backend building blocks, not the specifics of any one framework.

## Status

**Planned.** No documents have been written yet. The topics below show the intended scope; contributions are welcome. See [CONTRIBUTING.md](../CONTRIBUTING.md).

## Planned Topics

### APIs and communication

- REST API design
- GraphQL
- gRPC and Protocol Buffers
- API versioning
- Webhooks
- Idempotency

### Authentication and authorization

- Authentication vs authorization
- Session-based authentication
- Token-based authentication and JWT
- OAuth 2.0 and OpenID Connect
- Role-based access control

### Performance and reliability

- Caching
- Connection pooling
- Rate limiting
- Background jobs and task queues
- Retries, timeouts, and backoff
- Pagination

### Concurrency

- Synchronous vs asynchronous processing
- Threads, event loops, and async I/O

## Recommended Background

- [Networking](../networking/README.md), especially ports, TCP, and HTTP
- [Databases](../databases/README.md) for persistence topics
- [Security](../security/README.md) for authentication topics
