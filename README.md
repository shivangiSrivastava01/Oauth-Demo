# OAuth Demo

Spring Boot demo of OAuth 2.0 client login with Spring Security.

## Tech stack
- Java 17, Spring Boot 3.3.1
- Spring Security, Spring OAuth2 Client, Spring Web
- Maven

## Run
Configure your OAuth provider client credentials via environment variables / `application.properties` (never commit secrets), then:

```bash
./mvnw spring-boot:run
```

## Structure
- `src/main/java` — application and security configuration
- `src/main/resources` — configuration
- `pom.xml` — dependencies
