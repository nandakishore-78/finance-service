# Finance Service

A RESTful microservice that handles student finance accounts and invoices for a university student management system. Part of a three-service microservices architecture built for the Software Engineering for Service Computing module at Leeds Beckett University.

The service exposes a HATEOAS-compliant REST API and integrates with both the Student Portal and Library Service. It also includes a Thymeleaf-based payment portal so students can pay outstanding invoices through a browser.

## Features

- Create and query finance accounts linked to student IDs
- Create, view, pay, and cancel invoices
- Outstanding balance check used for graduation eligibility
- Web-based payment portal (`/portal`)
- HATEOAS links on all responses

## Tech stack

- Java 11
- Spring Boot
- Gradle
- MariaDB
- Docker / Docker Compose
- Spring HATEOAS
- Thymeleaf

## Running with Docker Compose

This is the recommended way to run the service locally. Start this service before the Student Portal, as the portal depends on it.

1. Copy `.env.example` to `.env` and fill in your values (see Configuration below)
2. Start the containers:
   ```bash
   docker-compose up
   ```

The service starts on port `8081`.

## Running locally (without Docker)

1. Start a MariaDB instance on port `3308`
2. In `src/main/resources/application.properties`, uncomment and set the datasource username, password, and local URL lines
3. Run the migrations in `migrations/mysql-migrations.sql`
4. Build and run:
   ```bash
   ./gradlew bootRun
   ```

## Configuration

Create a `.env` file in the project root with the following variables (not committed for security):

```
DB_NAME=finance
DB_APPLICATION_USER=<your_db_user>
DB_APPLICATION_PASSWORD=<your_db_password>
DB_ROOT_PASSWORD=<your_root_password>
```

These are injected by Docker Compose at runtime. The `application.properties` file reads credentials from environment variables — no hardcoded passwords anywhere in the codebase.

## API reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/accounts` | Create a finance account for a student |
| GET | `/accounts/student/{studentId}` | Get account by student ID (includes balance status) |
| GET | `/invoices` | List all invoices |
| GET | `/invoices/{id}` | Get a single invoice |
| POST | `/invoices` | Create an invoice (requires student ID and type) |
| PUT | `/invoices/{id}/pay` | Mark an invoice as paid |
| DELETE | `/invoices/{id}` | Cancel an invoice |

A Postman collection covering all endpoints is in the `postman/` directory.

## Running the tests

Integration tests run against an in-memory H2 database — no external services needed:

```bash
./gradlew test
```

## Architecture

This is one of three services in the system:

```
Student Portal  ──►  Finance Service  (this)
                ──►  Library Service
Library Service ──►  Finance Service
```

When a student enrols in a course, the portal calls this service to generate an invoice. When checking graduation eligibility, the portal queries this service to confirm no outstanding balances. The Library Service also calls this service when a book is returned late, raising a fine as an invoice.

## Module

Software Engineering for Service Computing — Leeds Beckett University
