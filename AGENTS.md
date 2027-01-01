# AGENTS.md

## Project overview

Book the House is a Java 21 / Spring Boot 3.4.1 multi-module Maven application.

Modules:
- `bth-ui`: Spring MVC + Thymeleaf web UI.
- `bth-post-service`: GraphQL service for posts and subscriptions, backed by PostgreSQL/PostGIS.
- `bth-image-service`: REST service for image operations through MinIO's S3-compatible API.
- `bth-notificator`: consumes RabbitMQ messages and sends email notifications.
- `bth-common`: shared contracts, configuration, and common code.

The local environment is defined in `docker-compose.yaml`. The messaging broker is RabbitMQ; do not introduce Kafka or assume it is present.

## Build and verification

- Use the Maven wrapper if one is present; otherwise use Maven (`mvn`).
- Build all modules with `mvn clean verify`.
- Run a module's tests with `mvn -pl <module> test`; add `-am` when required dependencies from other reactor modules must also be built.
- Preserve the Java version declared in the root `pom.xml` (Java 21).
- If a full build cannot be run, state exactly what was and was not verified.

## Change guidelines

- Keep changes scoped to the requested task and follow the existing module boundaries.
- Reuse existing Spring configuration, shared contracts, and dependency versions before introducing alternatives.
- Keep service-to-service contracts compatible unless the task explicitly requires a breaking change.
- Follow the existing Checkstyle configuration in `checkstyle.xml`; avoid unrelated formatting changes.
- Add or update tests for behavior changes, especially service logic, message handling, and persistence.
- Keep secrets, credentials, tokens, and environment-specific values out of source control. Use the existing environment-file/configuration approach.
- Update the README when changing externally relevant architecture, setup steps, or application features.

## Messaging

- Use RabbitMQ for asynchronous messaging in the current architecture.
- Keep producer and consumer changes compatible with the shared messaging configuration in `bth-common`.
- Do not silently change queue names, routing keys, message payloads, or delivery semantics; coordinate producer/consumer changes and cover them with tests where practical.

## Repository hygiene

- Do not commit generated build output, local IDE state, or machine-specific files.
- Do not modify production configuration or database migrations unless they are part of the task.
- Never commit real credentials or populate tracked files with local secrets.
