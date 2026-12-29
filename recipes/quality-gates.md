# Quality Gates

The automated checks every repository a Derived Project owns must pass before a pull request can merge. They run in CI through the Shared Workflows (ADR-0004), and branch protection on `main` blocks the merge while any of them fails.

## The rule

Every repository runs **all** of the following gates **whenever its stack has a tool for it**. A Stack Recipe must name the tool it uses for each gate, or state explicitly that the stack has none. A gate is never skipped silently.

| Gate | What it enforces |
|---|---|
| **Lint & format** | Code style and common mistakes; formatting is checked, not just applied. Frontend lint also bans raw HTML injection (`recipes/frontend/security.md`). |
| **Typecheck** | The code compiles / type-checks with strict settings. |
| **Unit tests + coverage** | Unit tests pass and coverage stays at or above **80%** (backend: `domain` + `application` only; frontend: everything except the design-system components generated into `components/atoms/` and config). |
| **Integration tests** | Backend: HTTP API end to end against a real database in a container (ADR-0003). Frontend: component tests against an API mocked with MSW. |
| **Accessibility** (frontend) | Accessibility lint rules (`eslint-plugin-jsx-a11y` in React, angular-eslint template accessibility rules in Angular) plus automated **axe** checks inside component tests. |
| **Architecture validation** | The dependency rules of the architecture hold, checked by a tool rather than by review. |
| **Bundle size** (frontend) | Initial bundle at most 500 KB (warning) / 1 MB (error): Angular budgets, size-limit in React. |
| **Dependency audit** | `pnpm audit` (or the language's equivalent) blocks high and critical vulnerabilities. Known, unfixable or non-applicable ones go in a versioned allowlist, each entry with a reason and an expiry date; a small script over the package manager's JSON report applies it and also fails when an entry has expired. |
| **Module map** | Every tracked file is in exactly one module of `.agents/modules.json`, or in its `shared`, `exclusive`, `tests` or `generated` lists, and the map has a valid shape (`project modules:check`, agent-team's `modules-check.js`, the same in every stack; ensemble-backend ADR-0038). A new folder fails the gate until the same pull request adds it to the map, so Ensemble's parallel tickets never run on a stale map. A repository without a map skips it. |
| **IaC checks** | When the repository holds Terraform: format, validate and lint. |

## Local hooks

The same gates also run before code leaves the machine, through **Lefthook** (language-agnostic git hooks), so both the human and the agent in a cloud session catch failures before opening a pull request:

- **pre-commit**: lint & format, typecheck. Fast checks only.
- **pre-push**: unit tests, architecture validation.

CI remains the authority: hooks can be bypassed, CI cannot.

## Conventions

- **Commit messages** follow Conventional Commits (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`, `ci:`…), in English. The agent and the human follow it; no commitlint tool enforces it.
- **Test names** read as a specification, in English, front and back: "should <result> when <condition>". Java: `shouldThrowWhenRoleAlreadyExists()` with `@DisplayName("should throw when role already exists")`; frontend: `it('should show an error when the name is empty')`. Test classes and files are named after what they test (`CreateRoleUseCaseTest`, `button/button.spec.tsx`).
- **Environment variables**: `UPPER_SNAKE_CASE` with a subject prefix (`DB_HOST`, `DB_NAME`, `AUTH_JWT_SECRET`, `LOG_LEVEL`); frontend ones carry the framework prefix (`VITE_API_URL`).
- **Events**: past tense, PascalCase (`RoleCreated`, `OrderPaid`).
- **Queues and topics**: kebab-case `<project>-<subject>`, `-dlq` suffix for dead-letter queues and `-dev` for the Local Review resources (`invoice-manager-order-paid`, `invoice-manager-order-paid-dlq`).
- **Cloud resources** (Terraform): `<project>-<environment>-<resource>` (`invoice-manager-prod-api`), every resource tagged with `project` and `environment` so the bill can be read per project.
- **Rebase and merge only** (the user's choice): each commit of a pull request lands on `main` as it was written, on top of the latest `main`, so `main` stays linear and keeps the steps of each ticket. Every commit, not only the pull request title, follows Conventional Commits and leaves the code passing; a pull request holds no merge commits (it is brought up to date by rebasing, GitHub's "Update with rebase"), and history on a pushed branch is never rewritten by force-pushing. Reverting a ticket is reverting its commits. Repository settings allow only rebase merging.
- **Branch names**: `<type>/<ticket-number>-<description>` with the commit types (`feature/42-create-role`, `fix/57-login-timeout`), linking each branch to its issue. A CI check rejects pull requests from branches outside the pattern.

## Deploy versions and rollback

- The manual deploy workflow **tags** the deployed commit and the Docker Hub image (`deploy-2026-10-02.1`; the image also moves `latest`) and publishes a GitHub Release whose notes are generated from the pull request titles (Conventional Commits).
- **Rollback is the same workflow run with an earlier tag**: it pushes that image as `latest` and calls the Portainer webhook (`recipes/vps-deploy.md`); the code goes back, migrations do not, which is safe because every migration is backward compatible (expand, then contract).
- `GET /health` returns the version currently live.

## Dependency updates

**Renovate** keeps dependencies current, conservatively, and every update pull request goes through all gates and a human merge:

- **Security fixes**: one pull request as soon as available.
- **Patch and minor**: grouped into a single pull request per week.
- **Major**: one separate, labelled pull request per dependency, never grouped; the human decides when to take it on, and the migration can become its own ticket for the agent.

## Architecture rules to validate

**Backend** (`recipes/backend/clean-architecture.md`):
- `domain` imports nothing from `application`, `infra` or any framework.
- `application` imports only `domain`.
- Only `infra` may import frameworks, database drivers, HTTP libraries or platform SDKs.
- ORM models (`infra/models`) are not imported outside `infra`.

**Frontend** (`recipes/frontend/architecture.md`):
- Each level of `components/` (atoms → molecules → organisms → templates) imports only from the levels below it.
- Atoms, molecules and templates never import `state/` or `services/`.
- Only the `hooks/` folders of `pages` import `services/` and `state/`; only `services/` imports `shared/http`.
- `shared/` imports nothing from the rest of the app.

## Candidate tools per stack

Confirmed in the backend recipes (Java, PHP, Node, Go); frontend and mobile versions are confirmed (current versions, still maintained) when each Stack Recipe is written.

| Stack | Lint & format | Typecheck | Tests + coverage | Architecture |
|---|---|---|---|---|
| Java | Spotless (google-java-format), Checkstyle, PMD + CPD | compiler with warnings as errors | JUnit Jupiter + Mockito + JaCoCo; integration with `@QuarkusTest` against the Compose PostgreSQL | ArchUnit |
| Go | golangci-lint v2 (broad rule set), gofmt / goimports | `go build` + `go vet` | `go test -race` with `-coverpkg` on domain + application, testify, mockery; integration against the Compose PostgreSQL | arch-go |
| Node (TypeScript) | ESLint + Prettier, jscpd | `tsc --noEmit` (strict) | Vitest + Testcontainers | dependency-cruiser |
| PHP | Pint, PHPMD | PHPStan at max level (Larastan on Laravel) | PHPUnit + Mockery + coverage | Deptrac |
| React | ESLint + Prettier | `tsc --noEmit` | Vitest + Testing Library + MSW | dependency-cruiser or eslint-plugin-boundaries |
| Mobile (Expo) | ESLint + Prettier, eslint-plugin-react-native-a11y | `tsc --noEmit` | Jest (`jest-expo`) + React Native Testing Library + MSW; Maestro in CI | dependency-cruiser |
| Angular | ESLint (angular-eslint, template accessibility) + Prettier, jscpd | `ng build` (strict templates) + `tsc` on the specs | Vitest (CLI `unit-test` builder) + Testing Library + MSW | dependency-cruiser |
| Terraform | `terraform fmt -check`, TFLint | `terraform validate` | — | — |
