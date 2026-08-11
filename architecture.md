# High-Level Architecture

```text
Client
  |
  v
ASP.NET Core API
  |
  +--> Middleware (global errors/logging)
  |
  +--> Controllers
          |
          v
      Application Service
          |
          v
      EF Core / Infrastructure
          |
          v
       SQL Server
```

Layers:
- API: HTTP, authentication, controllers, middleware.
- Application: DTOs, interfaces, validation.
- Domain: entities and business model.
- Infrastructure: EF Core and service implementations.
