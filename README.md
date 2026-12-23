# Inventory API

A RESTful backend API for managing products, categories, suppliers, and stock levels, built with **ASP.NET Core**, **Dapper**, and **Microsoft SQL Server**, secured with **JWT Bearer Authentication**.

---

## Tech Stack

- **Framework:** ASP.NET Core (.NET 10 LTS)
- **Language:** C#
- **Database:** Microsoft SQL Server
- **ORM:** Dapper with ADO.net
- **Authentication & Authorization:** JWT Bearer Tokens (`Microsoft.AspNetCore.Authentication.JwtBearer`) & ASP.NET Core Identity
- **API Documentation:** Swagger / OpenAPI
- **Testing:** Unit Testing (`inventory-system-api.unitTests`), Integration Testing (`inventory-system-api.integrationTests`)
---

## Features

- **JWT Authentication & Role-Based Authorization:** Secure user registration, login, and role-based access control (`Admin`, `User`).
- **Inventory Management:** Full CRUD operations for inventory items, categories/groups, sales/purchase invoice.
- **Stock Tracking:** Real-time stock quantity updates, stock-in/stock-out adjustments.
- **Data Validation & Global Error Handling:** Standardized HTTP error responses and DTO validation.
- **Interactive API Docs:** Built-in Swagger UI with Bearer token support for testing protected endpoints.

---

## Project Structure
```text
inventory-system-api/
├── inventory-system-api/                 # Presentation / Web API Layer (Controllers, Middleware, Program.cs, Swagger)
├── inventory-system-api.Application/     # Application Layer (Use Cases, Services, DTOs, Interfaces, Validators)
├── inventory-system-api.Infrastructure/  # Infrastructure Layer (Services, Database, Repositories)
├── inventory-system-api.integrationTests # Integration Tests (Service, Handler, and Business Logic Tests)
├── inventory-system-api.Shared/          # Shared Kernel (Common Constants, Utilities)
├── inventory-system-api.unitTests/       # Unit Tests (Service, Handler, and Business Logic Tests)
└── .gitignore
