# MechanicShop � ASP.NET Core Clean Architecture Project

## ?? Overview

MechanicShop is a production?grade ASP.NET Core application built using **Clean Architecture**, implementing **CQRS with MediatR**, **Entity Framework Core**, **FluentValidation**, **AutoMapper**, **SignalR**, and modern API development practices.

This project demonstrates a real-world workshop management system following industrial standards and scalable architecture.

---

## ??? Architecture

The solution follows **Clean Architecture** with strict separation of concerns:

* **Domain Layer** � Entities, Value Objects, Domain Events, Interfaces.
* **Application Layer** � CQRS (Commands/Queries), Handlers, Validators, Services.
* **Infrastructure Layer** � EF Core, Repositories, Persistence, Email/Identity providers.
* **API Layer** � Controllers/Endpoints, Filters, Middlewares, DI setup, JWT Auth.

---

## ?? Technologies Used

* **ASP.NET Core 8 Web API**
* **Entity Framework Core 8** (Code?First, Migrations)
* **MediatR** � CQRS implementation
* **AutoMapper** � Object mapping
* **FluentValidation** � Request validation
* **SignalR** � Real?time notifications
* **JWT Authentication & Authorization**
* **Serilog / Logging Providers**
* **Caching (Memory & Distributed)**
* **Docker & Docker Compose**
* **OpenAPI/Swagger** Documentation
* **Unit & Integration Testing** (xUnit)

---

## ?? Features

* Manage Mechanics, Work Orders, Customers, Vehicles, Parts
* Full CRUD using CQRS
* Real?time dashboard updates using SignalR
* Global error handling + API responses wrapping
* Logging, Caching, Versioning
* Authentication & Role-based Authorization
* Database seeding

---

## ?? How to Run

### 1?? Clone the repository

```bash
git clone https://github.com/USERNAME/MechanicShop.git
cd MechanicShop
```

### 2?? Apply migrations

```bash
dotnet ef database update -p MechanicShop.Infrastructure -s MechanicShop.API
```

### 3?? Run the API

```bash
dotnet run --project MechanicShop.API
```

### 4?? Access API documentation (Swagger)

```
https://localhost:5001/swagger
```

---

## ?? Run with Docker

```bash
docker-compose up --build
```

---

## ?? Testing

To run all tests:

```bash
dotnet test
```

---

## ?? Project Structure

```
MechanicShop
?
??? src
?   ??? MechanicShop.Domain
?   ??? MechanicShop.Application
?   ??? MechanicShop.Infrastructure
?   ??? MechanicShop.API
?
??? tests
    ??? MechanicShop.Tests
```

---

## ?? Contribution

Pull requests are welcome. For major changes, please open an issue first.

---

## ?? License

This project is licensed under the MIT License.

---

## ? Show Support

If you like this project, please ? the repository to support future improvements.
