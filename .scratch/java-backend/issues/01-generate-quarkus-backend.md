# 01: Java Quarkus backend generated and green

**What to build:** `/new-project` generates the Java backend in its Quarkus variant (`recipes/backend/java.md`: Quarkus REST, Hibernate ORM with Panache, Flyway, PostgreSQL) the way it generates Laravel, Node and Go: the clean-architecture structure, PostgreSQL in Docker Compose, `GET /health` with the live version, `POST /v1/client-errors`, a committed `openapi.json`, the `project` script and the `prod` image, with every backend Quality Gate run one by one. A new section *Generating the project (Quarkus)* in `recipes/backend/java.md` records the steps, and the skill and `recipes/new-project.md` list Java Quarkus as available. Needed by the draft of issue #30 (`life-control`), which asked for Java Quarkus and Angular and was told Java was not yet available.

**Blocked by:** None

**Status:** the code gates, each gate failing once, the hooks, the `prod` image and hot reload are proven; the agent-team pull request is open; the dev container in VS Code and a run with a frontend are pending

- [x] `recipes/backend/java.md` has *Status* and *Generating the project (Quarkus)*, proven by a run (`life-control-backend`, 2026-12-19)
- [x] `project lint`, `typecheck`, `arch` (10 rules), `coverage` (80% of lines, branches and methods on domain + application), `test:integration` (13 tests on real PostgreSQL 18), `openapi:check` and `audit` pass one by one, and `./project check` as a whole (61 s), typed on the host (it hands the command to Docker)
- [x] Each gate proven failing once (an `io.quarkus` annotation in `domain`; an `infra` class, `jakarta.transaction` and a second public method in a use case; a method after `execute`; field `@Inject`; a comment, a `double`, `System.out`, a boolean flag parameter, unformatted code and a duplicated block; a raw type; coverage at 60% of branches; a stale `openapi.json`; `log4j-core` 2.14.1), and a commit with a comment rejected by Lefthook
- [x] `prod` image: distroless, `jlink` runtime, non-root (uid 65532), migrates at start, answers `GET /health` with the build's version, health check `healthy`, `docker stop` graceful (exit 143, the JVM's `SIGTERM` code), size measured (**224 MB**)
- [x] `start:dev`: Quarkus dev mode in the container, a changed use case live on the next request
- [x] `recipes/new-project.md`, `recipes/vps-deploy.md`, `recipes/agent-rules.md`, `recipes/quality-gates.md`, `recipes/vscode-extensions.md` and `.claude/skills/new-project/SKILL.md` name Java Quarkus where they name PHP, Node and Go
- [x] agent-team's Dev backend carries the Quarkus standards: a pull request in `GabrielSoares-Dev/agent-team` updating the Java column of `roles/dev-backend.md`: GabrielSoares-Dev/agent-team#90
- [ ] The dev container opened in VS Code
- [ ] The two repositories together in a headless browser: no Angular recipe exists yet (the draft asks for Angular), and React with a Quarkus backend was not generated in this run

## Decisions taken in the run (to confirm in review)

| Decision | Why |
|---|---|
| Java 25 (Temurin), Maven 3.10.3 installed in the image, no Maven Wrapper | latest LTS Quarkus 4 supports; everything runs in the container, so the wrapper would only download Maven a second time |
| Quarkus 4.0.2 | latest platform release; it brings Jackson 3 (`tools.jackson.*`) and JUnit 6 (`quarkus-junit`) |
| Own `GET /health` controller and use case, no SmallRye Health | the contract needs the live version and a Problem Details 503 with the request's `traceId`, as in the other backends |
| Integration tests on the Compose `db` service (`app_test`), Dev Services off | same reason as Node and Go: Testcontainers needs the Docker socket inside the dev container and CI's `docker compose run` |
| `quarkus-logging-json` with the context object as a JSON string in the MDC | Quarkus has no Logback; its JSON format writes the MDC but not the call's parameters |
| Quarkiverse Bucket4j (`@RateLimited`, `IpResolver`) for the client-error rate limit | the recipe's choice; runtime configuration, so a test profile can lower it |
| Trivy over `target/quarkus-app` for `audit`, `.trivyignore.yaml` as the allowlist | OSS Index needs an account and the NVD an API key (and both hosts were unreachable); Trivy's database comes from `mirror.gcr.io`, and its ignore file has a statement and an expiry per entry |
| `prod` = `jlink` runtime on `distroless/cc-debian13:nonroot` with an own `HealthCheck` class | 224 MB against 315 MB for the Temurin JRE Alpine image alone; no shell or `curl` in the image |
| google-java-format 2.0.0 | 1.37 fails on every file under Java 25 |
| Format on save off for Java in VS Code; the pre-commit hook applies `project format` | the Java extension formats with Eclipse's formatter, which differs from google-java-format |
| `final` on every parameter and local (Checkstyle `FinalParameters`, `FinalLocalVariable`) | `recipes/coding-standards.md`, *Immutable by default* |
| PMD `AvoidFieldNameMatchingMethodName` left out | record-style accessors (`errorCode()`) are the idiom |
| Test suites chosen by package through `-Dtest.suite` | no tag to forget on a new test |

## Progress

- 2026-12-19: issue #30 of this repository (`Draft: life-control`) asked for Java Quarkus and Angular; the user asked for the Quarkus recipe. The recipe is written from a real generation, in a sandbox with Docker and a proxy that re-signs TLS and rate-limits Maven Central (the sandbox used a JDK base trusting the proxy's CA and a Maven settings file with the proxy and Google's Maven Central mirror: not part of the project).
- Learned: Quarkus 4 means Jackson 3 packages and the `quarkus-junit` artifact; an environment variable overrides the property of the same name in every profile; google-java-format 1.x breaks on Java 25; Maven's transport ignores the JVM's `https.proxyHost` (a proxy goes in `settings.xml`), and Quarkus's test bootstrap reads `~/.m2/settings.xml`, not `MAVEN_ARGS`; a Claude Code cloud session sets `PROJECT_LOCAL=1`, so the host hand-off of `./project` is tested with `env -u PROJECT_LOCAL`; the JVM exits 143 on a graceful `SIGTERM`.
