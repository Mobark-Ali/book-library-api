# Book Library Management API

A full-stack book library management application built with **ASP.NET Core Web API**, **Entity Framework Core**, and **SQL Server**. It includes JWT authentication, role-based authorization, request validation, automated database migrations, and a responsive frontend.

## Tech Stack

- ASP.NET Core 8 Web API
- Entity Framework Core (Code First + Migrations)
- SQL Server 2022
- JWT Authentication and BCrypt password hashing
- FluentValidation
- xUnit + EF Core InMemory + FluentAssertions
- Vanilla JavaScript frontend
- Docker + Docker Compose

## Features

- Full CRUD operations for Books and Authors
- User Registration and Login with JWT
- Role-based authorization (Admins can delete resources)
- Password hashing using BCrypt
- Request validation using FluentValidation
- Swagger documentation with Bearer authentication support
- Automatic database migrations on startup
- Automatic admin account seeding on startup
- Unit tests for controller logic
- Responsive frontend consuming the API
- Docker deployment using Docker Compose

## Prerequisites

- .NET SDK 8 or later
- SQL Server 2022
- Entity Framework Core CLI
- Docker (optional, for containerized deployment)

## Configuration

The application uses ASP.NET Core configuration to manage sensitive settings.

**Do not hardcode passwords, JWT signing keys, or database credentials in source code.**

### 1. Initialize User Secrets

Navigate to the directory containing your `.csproj` file and run:

```bash
dotnet user-secrets init
```

### 2. Configure Admin Credentials

```bash
dotnet user-secrets set "Admin:Username" "admin"
dotnet user-secrets set "Admin:Password" "YourStrongPassword"
```

The admin account is automatically created when the application starts, provided no admin account already exists.

### 3. Configure JWT Settings

```bash
dotnet user-secrets set "Jwt:Key" "YourLongRandomSecretKey"
dotnet user-secrets set "Jwt:Issuer" "BookLibraryApi"
dotnet user-secrets set "Jwt:Audience" "BookLibraryApi"
```

Use a sufficiently long, randomly generated signing key.

### 4. Configure Database Connection

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "YOUR_CONNECTION_STRING"
```

Replace `YOUR_CONNECTION_STRING` with your SQL Server connection string.

### 5. Production Configuration

For production deployments, configure secrets through your hosting provider's secret management system or environment variables.

| Configuration | Environment variable |
|---|---|
| Admin:Username | `Admin__Username` |
| Admin:Password | `Admin__Password` |
| Jwt:Key | `Jwt__Key` |
| Jwt:Issuer | `Jwt__Issuer` |
| Jwt:Audience | `Jwt__Audience` |
| ConnectionStrings:DefaultConnection | `ConnectionStrings__DefaultConnection` |

Never commit production credentials or User Secrets to GitHub.

## Run Locally

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd BookLibraryApi
```

### 2. Restore dependencies

```bash
dotnet restore
```

### 3. Configure User Secrets

Follow the [Configuration](#configuration) section above.

### 4. Apply database migrations

```bash
dotnet ef database update
```

### 5. Run the application

```bash
dotnet run
```

The application will apply pending migrations and seed the initial admin account automatically.

## Authentication

The API uses JWT Bearer authentication.

1. Register a user.
2. Log in using your credentials.
3. Receive a JWT access token.
4. Include the token in requests to protected endpoints.

Authorization header:

```http
Authorization: Bearer YOUR_JWT_TOKEN
```

## API Documentation

Swagger UI is enabled in the Development environment.

After starting the application, navigate to:

```text
https://localhost:YOUR_PORT/swagger
```

Use the Bearer authentication option in Swagger to test protected endpoints.

## Running Tests

Run the test suite using:

```bash
dotnet test
```

## Docker Deployment

The application supports Docker and Docker Compose.

To start the application:

```bash
docker compose up --build
```

Ensure the required environment variables and database configuration are supplied to the containers.

## Security Notes

- Passwords are hashed using BCrypt.
- JWT tokens are validated using signing keys.
- Protected endpoints require authentication.
- Role-based authorization restricts administrative operations.
- Sensitive configuration is stored outside source control.
- Production secrets should be managed through environment variables or a dedicated secrets manager.

## License

This project is available for educational and development purposes.