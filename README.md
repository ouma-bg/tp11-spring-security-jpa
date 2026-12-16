# Spring Security: JPA Authentication

Academic lab: database-backed authentication with Spring Security, JPA roles and MySQL.

## What this project demonstrates

CustomUserDetailsService loads users and roles through JPA repositories. DatabaseInitializer seeds demonstration accounts. Configure MySQL security_db before startup.

## Technology

- Java 17 and Maven
- `spring-boot-starter-web`
- `spring-boot-starter-security`
- `spring-boot-starter-data-jpa`
- `mysql-connector-j`
- `spring-boot-starter-thymeleaf`
- `thymeleaf-extras-springsecurity6`
- `lombok`
- `spring-boot-devtools`
- `spring-boot-starter-test`

## Repository layout

| Path | Purpose |
| --- | --- |
| [tp11-spring-security-jpa-main/pom.xml](tp11-spring-security-jpa-main/pom.xml) | Build and dependency definitions |
| [tp11-spring-security-jpa-main/src/main/java/](tp11-spring-security-jpa-main/src/main/java/) | Application source |
| [tp11-spring-security-jpa-main/src/main/resources/application.properties](tp11-spring-security-jpa-main/src/main/resources/application.properties) | Runtime configuration |

## Local setup

Install a compatible JDK and Maven. Start any database or identity provider described above, then configure the connection locally. Spring Boot datasource values can be overridden with SPRING_DATASOURCE_URL, SPRING_DATASOURCE_USERNAME and SPRING_DATASOURCE_PASSWORD.

Commands below start at the repository root:

```bash
cd tp11-spring-security-jpa-main
mvn clean package -DskipTests
mvn spring-boot:run
```

## Verification

Run `mvn test` from `tp11-spring-security-jpa-main`. This invokes the existing Maven test lifecycle; it does not imply that an automated test suite exists. Database-backed integration tests require their configured services. For Spring Boot modules, open http://localhost:8080 after startup and exercise the routes described above.

## Configuration and security

This is an academic learning project. Demonstration accounts, permissive local settings and sample secrets are unsuitable for public deployment. Keep credentials in environment variables or untracked local configuration, and review the dependency versions before deployment. Existing generated files remain tracked until a separate cleanup is approved.

## Module documentation

The [original module guide](tp11-spring-security-jpa-main/README.md) contains additional endpoints and configuration examples. Run its commands from the module directory shown above.
