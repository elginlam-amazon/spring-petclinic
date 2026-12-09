# Java 25 upgrade: build verification

## Result
- `mvn clean verify` on JDK 25 (Corretto 25.0.5.1): BUILD SUCCESS, zero compilation errors.
- Tests: 79 run, 0 failures, 0 errors, 2 skipped.
- No code or POM changes were needed beyond the OpenRewrite output (java.version 25, Gradle toolchain 25,
  jacoco 0.8.16, Mockito agent configured on Surefire, Java 25 idioms in test sources).
- The stack was already on Spring Boot 4.1.0 / Jakarta EE. No Java EE `javax.*` imports remain.
  `javax.cache:cache-api` (JSR-107) has no jakarta equivalent and stays as is.

## Next steps
- `MySqlIntegrationTests` (2 tests) and `PostgresIntegrationTests` did not run because no Docker
  environment was available (Testcontainers is disabled without Docker). Run them in an environment
  with Docker to confirm they pass on Java 25.
- The Gradle build (`build.gradle`, toolchain 25) was not exercised in this cycle; only the Maven build was verified.
