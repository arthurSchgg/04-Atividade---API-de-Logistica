# Logistics Management API

A Java REST API for managing customers, drivers, orders and deliveries.

## Overview

The application models logistics operations and tracks delivery status and movement history.

## Features

- Customer, driver and order registration.
- Delivery management and status updates.
- Movement history and operational reports.
- Request validation and global exception handling.
- Swagger/OpenAPI documentation.

## Technology stack

Java 21, Spring Boot 4.1.1, Spring Web MVC, Spring Validation, Spring Data, Lombok, SpringDoc OpenAPI and Maven.

## Architecture

```mermaid
flowchart LR
    C[HTTP client] --> A[Controller]
    A --> S[Service]
    S --> R[Repository]
    A --> M[DTO / Mapper]
```

Controllers handle HTTP requests, services implement business rules, repositories manage data access, and DTOs and mappers separate API contracts from domain objects.

## Getting started

Requirements: Java 21 and Maven 3.9+.

```bash
git clone https://github.com/arthurSchgg/04-Atividade---API-de-Logistica.git
cd 04-Atividade---API-de-Logistica
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`.

The documented local address is `http://localhost:8089`. Consult the configured OpenAPI interface for endpoint contracts.

## Author

[Arthur Miguel Schlichting](https://github.com/arthurSchgg)
