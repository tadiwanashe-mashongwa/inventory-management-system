# StockFlow Deployment and Local Development

**Status:** Initial guide outline; exact commands will be added with the
runnable application.

## 1. Prerequisites

-   Supported JDK version selected by the project.
-   Maven Wrapper committed to the repository.
-   Docker Engine and Docker Compose.
-   Git.

## 2. Configuration

Configuration should be externalized using environment variables or a
local ignored environment file.

Expected configuration categories:

-   Database URL, username, and password.
-   Application port.
-   JWT signing/verification configuration, if JWT is selected.
-   Logging level.
-   CORS origins, if a browser client is introduced.

Never commit real credentials, signing keys, production connection
strings, or personal data.

## 3. Database migrations

Flyway owns schema evolution. Application startup should apply approved
migrations in the configured environment. Production migration
permissions and deployment ordering must be considered separately from
local development.

## 4. Local startup

Exact commands will be documented after `compose.yaml`, Maven Wrapper,
and application configuration exist.

The completed guide should cover:

1.  Clone the repository.
2.  Configure local environment variables.
3.  Start PostgreSQL.
4.  Run Flyway migrations.
5.  Start the Spring Boot application.
6.  Run automated tests.
7.  Stop local services.

## 5. Production considerations

-   Use managed secrets.
-   Restrict database network access.
-   Use TLS at the ingress layer.
-   Configure backups and test restoration.
-   Apply least-privilege database credentials.
-   Monitor application health and database capacity.
-   Avoid logging credentials, tokens, or sensitive customer data.
-   Define a migration and rollback strategy.
