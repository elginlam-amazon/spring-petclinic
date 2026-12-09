# ☕ Java 25 Upgrade: Iteration 3 Executive Report  
  
## 📋 Executive summary  
- 🎯 Spring PetClinic (`spring-petclinic` 4.0.0-SNAPSHOT) moved from Java 17 to Java 25 using the OpenRewrite recipe `com.amazonaws.java.migrate.UpgradeToJava25`, followed by an Amazon Kiro CLI build-fix pass.  
- ✅ The post-upgrade verification build succeeded, with 79 tests run, 0 failures, 0 errors and 2 skipped.  
- 🌱 The Spring Boot upgrade was skipped because the project is already on Spring Boot 4.1, which meets the 4.0 target (code-upgrade.log). Runtime validation reported "OK (static): no Java-17-incompatible Spring detected (effective Spring n/a: no build file pins a Spring Framework version; a Spring Boot parent or imported BOM, if present, manages it)."  
- ⚠️ Runtime validation also reported "Smoke-start tier skipped (opt-in: export ENABLE_RUNTIME_VALIDATION=true to enable an advisory app-boot check)." The application was not started, so its runtime behaviour on Java 25 is unverified.  
- 🛠️ The Kiro CLI pass found no compilation errors and made no code or build fixes. It added only `summary.md`.  
  
## 📁 Application changes  
- 📦 8 files changed, with 50 insertions and 15 deletions (report.json, `git diff --stat`).  
- 🔧 Build files: `pom.xml` and `build.gradle`.  
- 🧪 Test sources:  
  - `MysqlTestApplication.java`  
  - `PetClinicConcurrencyTests.java`  
  - `PetClinicIntegrationTests.java`  
  - `PostgresIntegrationTests.java`  
  - `service/ClinicServiceTests.java`  
- 📝 Documentation: `summary.md`, written by the Kiro CLI pass.  
- 🚫 No production source under `src/main` was changed.  
  
## 🧰 Tools used  
- ☕ Java SDK: Amazon Corretto 25.0.5.1 (OpenJDK 25).  
- 🔄 OpenRewrite: `rewrite-maven-plugin` 6.42.0 running `com.amazonaws.java.migrate.UpgradeToJava25`. This includes the `UpgradeBuildToJava25`, `UpgradePluginsForJava25`, `UpgradeJaCoCo`, `AddMockitoJavaAgentToMavenSurefirePlugin`, `MigrateMainMethodToInstanceMain`, `ListFirstAndLast`, `ReplaceSystemOutWithIOPrint` and `ReplaceUnusedVariablesWithUnderscore` sub-recipes.  
- 🤖 Amazon Kiro CLI 3.10.0 (kiro-cli) with the claude-opus-5.5 model, used for the build-fix and report pass.  
- 🏗️ Apache Maven 3.9.16 for the build and tests.  
  
## 💻 Code changes  
- 🔧 **`pom.xml`**  
  - `java.version` changed from `17` to `25`.  
  - `jacoco.version` changed from `0.8.15` to `0.8.16`.  
  - An empty `<argLine></argLine>` property was added.  
  - `maven-dependency-plugin` was added with the `properties` goal.  
  - `maven-surefire-plugin` was added with `<argLine>@{argLine} -javaagent:${org.mockito:mockito-core:jar}</argLine>`, which loads Mockito as a Java agent.  
- 🔧 **`build.gradle`**: the toolchain `JavaLanguageVersion.of(17)` changed to `JavaLanguageVersion.of(25)`.  
  - code-upgrade.log also lists Byte Buddy transitive-upgrade recipes for this file. The branch diff shows only the toolchain line.  
- 🚀 **`MysqlTestApplication.java` and `PetClinicIntegrationTests.java`**: `public static void main(String[] args)` changed to `void main()`, the Java 25 instance main method.  
- 🚀 **`PostgresIntegrationTests.java`**: `public static void main(String[] args)` changed to `void main(String[] args)`.  
- 🔤 **`PetClinicConcurrencyTests.java`**  
  - `catch (Exception e)` changed to `catch (Exception _)`, using the unnamed variable.  
  - Five `System.out.println(...)` calls changed to `IO.println(...)`.  
- 📚 **`ClinicServiceTests.java`**: three `.get(0)` calls changed to `.getFirst()` (sequenced collections). `.get(1)` is unchanged.  
  
## 📦 Dependencies  
- ➕ Added (report.json):  
  - `org.apache.maven.plugins:maven-dependency-plugin` (version LATEST). It is a build plugin, so it has no dependency scope, and the pom diff declares no version, leaving it to the Spring Boot parent.  
  - `org.apache.maven.plugins:maven-surefire-plugin` (version LATEST). It is a build plugin, so it has no dependency scope, and the pom diff declares no version, leaving it to the Spring Boot parent.  
  - 🟢 Neither addition is packaged with the application, so neither creates a classloader-conflict risk.  
- ➖ Removed: none.  
- ⬆️ Upgraded: none in report.json. The JaCoCo plugin version property moved from 0.8.15 to 0.8.16 in the pom diff.  
  
## ⚠️ Risks  
- 🔴 **Runtime is unverified.** The smoke-start tier was skipped ("Smoke-start tier skipped (opt-in: export ENABLE_RUNTIME_VALIDATION=true to enable an advisory app-boot check)."), so the application was never started on Java 25.  
- 🐳 **Database integration tests did not run.** No Docker environment was available, so `MySqlIntegrationTests` skipped 2 tests and `PostgresIntegrationTests` ran 0 tests. MySQL and PostgreSQL behaviour on Java 25 is untested.  
- 🧩 **Instance main methods.** The test launchers in `MysqlTestApplication`, `PetClinicIntegrationTests` and `PostgresIntegrationTests` now use non-static `void main`. They need a Java 25 launcher, and IDE or script entry points that call them statically will break.  
- 🔌 **Mockito agent argLine.** Surefire now depends on `${org.mockito:mockito-core:jar}`, which the `maven-dependency-plugin` `properties` goal resolves. Removing either plugin config, or running Surefire without that goal, will break test forks.  
- 🟡 **Gradle build not exercised.** Only Maven was verified. The `build.gradle` toolchain 25 change is untested.  
- 🟢 **Spring.** Runtime validation reported no Java-17-incompatible Spring, and Spring Boot 4.1 already meets the target. No incomplete Spring upgrade was detected.  
  
## ⏱️ Time savings  
- ⏳ Transformation duration: 4 minute(s).  
- 💰 Estimated time saved: 30 minute(s).  
  
## 🚀 Next steps  
- ▶️ Enable the smoke-start tier (`ENABLE_RUNTIME_VALIDATION=true`) or run the application in a staging environment to confirm it starts on Java 25.  
- 🐳 Run `MySqlIntegrationTests` and `PostgresIntegrationTests` on an agent with Docker.  
- 🏗️ Run `./gradlew build` to validate the Gradle toolchain 25 path, and check whether a Byte Buddy constraint is needed there.  
- 🔍 Review the instance-main changes in the test launchers and update any IDE run configurations.  
- 🐳 Update CI images, `.devcontainer`, Dockerfiles and k8s base images to a Java 25 runtime.  
- 📈 Optional improvement: apply more Java 21/25 idioms to production code under `src/main` in a separate, reviewed change.

## Verification results

Copied from this iteration's report.json, progress.json and runtime-validation.log after the final build. This section is not written by the AI.

- 🛠️ Post-upgrade verification build: SUCCESS
- 🧪 Automated tests: 79 tests run
- ⏱️ Transformation duration: 4 minute(s)
- ⏳ Estimated time saved: 30 minute(s)
- 🚦 Runtime validation (runtime-validation.log):
  - OK (static): no Java-17-incompatible Spring detected (effective Spring n/a: no build file pins a Spring Framework version; a Spring Boot parent or imported BOM, if present, manages it).
  - Smoke-start tier skipped (opt-in: export ENABLE_RUNTIME_VALIDATION=true to enable an advisory app-boot check).

## Kiro credit usage

💳 Kiro CLI credits used: 5.76  
Includes 0.67 for job setup (startup smoke test and knowledge-base indexing).  

## MCP servers

- 🔌 MCP servers: Microsoft Learn 0 calls; Context7 0 calls
