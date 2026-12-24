# InventoryPro - Inventory Management API

An inventory management REST API built with ASP.NET Core and organised by Clean Architecture: the domain model and the business rules stay independent of EF Core, the database and the web layer.

## Structure

- `Domain` - the entities (`Product`, `Supplier`, `User`, all deriving from `BaseEntity`) and the repository interfaces.
- `Application` - DTOs, the services that hold the use cases (`ProductService`, `AuthService`) and the FluentValidation validators.
- `Infrastructure` - the EF Core `AppDbContext` and the repository implementations.
- `API` - the controllers, the JWT setup and a global exception middleware.
- `Migrations` - the EF Core migrations for the initial schema.

## Stack

ASP.NET Core, EF Core with SQL Server, JWT bearer authentication with role-based authorization, FluentValidation, Swagger.

## Endpoints

- `POST /api/auth/register` and `POST /api/auth/login` - registration and login, issuing a JWT.
- `GET /api/products`, `GET /api/products/{id}`, `GET /api/products/category/{category}`, `GET /api/products/search` - read access for authenticated users.
- `POST /api/products`, `PUT /api/products/{id}`, `DELETE /api/products/{id}` - restricted to the Admin role.

## Configuration

`appsettings.json` holds the `DefaultConnection` SQL Server connection string and the `Jwt` section (`Key`, `Issuer`, `Audience`). Both need to be set before the API is started, and the schema is applied with `dotnet ef database update`.
