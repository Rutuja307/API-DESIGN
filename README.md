# CRN Product REST API Assessment

A .NET 8 ASP.NET Core RESTful API for Product CRUD operations.

## Stack
- .NET 8 / C#
- ASP.NET Core Web API
- SQL Server + Entity Framework Core
- JWT authentication
- FluentValidation
- Swagger/OpenAPI
- xUnit + Moq
- Docker Compose

## Run locally with Docker

```bash
docker compose up --build
```

Open:
- Swagger: http://localhost:8080/swagger
- API: http://localhost:8080/api/v1/products

## Run with Visual Studio

1. Start SQL Server locally.
2. Update `src/API/appsettings.json` connection string.
3. Set `API` as startup project.
4. Run the application.
5. Open Swagger.

The application creates the database automatically on startup for assessment/demo purposes.

## Demo login

```text
Username: admin
Password: Admin@123
```

Call `POST /api/v1/auth/login`, copy the access token, then use Swagger's Authorize button with:

```text
Bearer <token>
```

## Endpoints

```text
POST   /api/v1/auth/login
GET    /api/v1/products?page=1&pageSize=10
GET    /api/v1/products/{id}
POST   /api/v1/products
PUT    /api/v1/products/{id}
DELETE /api/v1/products/{id}
GET    /api/v1/products/{id}/items
```

## Tests

```bash
dotnet test
```

## Notes

The refresh token endpoint is represented by a demo refresh-token value for assessment simplicity. For production, implement persisted refresh-token rotation, secure token storage, key management, HTTPS certificates, and secret management through environment variables or a vault.

Do not commit real production secrets to GitHub.
