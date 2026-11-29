# Route Intelligence API

REST API to create and manage routes made of multiple geographic locations, per user.
A learning/practice project focused on layered architecture, JPA, DTOs and MapStruct.

## Stack
- Java 21, Spring Boot 4.0.3, Maven (wrapper `./mvnw`)
- Spring Web, Spring Data JPA (Hibernate), Bean Validation
- H2 in-memory database (`jdbc:h2:mem:route_db`, data is lost on restart)
- Lombok + MapStruct (`@Mapper(componentModel = "spring")`)
- springdoc-openapi (Swagger UI)
- Tests: JUnit 5 + Mockito (spring-boot-starter-test)

## Structure (package `com.routeintelligence.routeapi`, layered)
- `controller/` -> `UserController` (`/users`), `RouteController` (`/routes`), `LocationController`
  (`/locations`), `HealthController` (`/health`), `HelloController` (`/hello`)
- `service/` -> `UserService`, `RouteService`, `LocationService`
- `repository/` -> Spring Data JPA repositories
- `model/` -> entities `User`, `Route`, `Location`
- `dto/` -> `*CreateDTO` (input), `*ResponseDTO` (output)
- `mapper/` -> MapStruct mappers (`UserMapper`, `RouteMapper`)
- `exception/` -> `ResourceNotFoundException` + `GlobalExceptionHandler` (`@RestControllerAdvice`)

## API
- `POST /users`, `GET /users`
- `POST /routes?userId={id}`, `GET /routes?page=0&size=10` (paginated)
- `POST /locations?routeId={id}`, `GET /locations/route/{routeId}`
- `GET /health`
- Swagger UI: http://localhost:8080/swagger-ui.html · H2 console: http://localhost:8080/h2-console

## Commands
- Build and test: `./mvnw clean verify`  (Windows: `.\mvnw clean verify`)
- Tests only: `./mvnw test`  ·  single test: `./mvnw test -Dtest=UserServiceTest`
- Run: `./mvnw spring-boot:run` (port 8080)

## Conventions
- Layered: controller -> service -> repository. Controllers never return entities.
- Entity <-> DTO mapping only through MapStruct mappers in `mapper/`; add new mappings there.
- Not found -> throw `ResourceNotFoundException`, handled by `GlobalExceptionHandler`.
- Lists that can grow are paginated (`Pageable`), like `GET /routes`.
- Service unit tests with Mockito, no Spring context.

## Known gaps (fix on their own branch, with a plan)
- No authentication: any client can create users and routes.
- `ddl-auto=update` on H2; moving to PostgreSQL would need Flyway migrations (write an ADR first).
- `HelloController` is a leftover example endpoint.
- Test coverage is minimal (`UserServiceTest` only).

## Workflow
- New feature -> `feature-planning` skill (`docs/specs/`, `docs/architecture/`, `docs/adr/`) before code.
- One branch per change (`feature/`, `refactor/`, `critical/`, `docs/`) from `master`; Conventional Commits.
- Before saying "done": `./mvnw clean verify` green, then `code-reviewer`.
