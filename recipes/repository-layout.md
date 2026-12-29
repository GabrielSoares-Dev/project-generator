# Generated repository layout

What `/new-project` writes into every repository it creates, besides the code; what each rule file holds is in `recipes/agent-rules.md`. Rules reach the agent in three layers:

1. **`AGENTS.md`, short and always loaded** (through `CLAUDE.md` → `@AGENTS.md`): the essential rules and pointers to the detailed docs. Written following `/writing-for-agents`; long always-loaded files hurt the agent, so detail lives in `docs/`.
2. **Detailed docs, read when a task needs them**, already **resolved for the chosen stack**: a Spring Boot + PostgreSQL project's `docs/architecture.md` speaks only of Spring Boot and PostgreSQL, never of the alternatives.
3. **Tools enforce**: ArchUnit, Checkstyle, PMD, ESLint, dependency-cruiser and the Quality Gates fail CI on a violation, so a rule holds even if a doc is ignored.

```
<project>-backend/
├── CLAUDE.md                 "@AGENTS.md" only
├── AGENTS.md                 essential rules + where to find the rest
├── CODING_STANDARDS.md       from recipes/coding-standards.md; /code-review's criterion
├── README.md                 how to run the repository: getting started, the dev commands, how to run each Quality Gate, layout, configuration
├── project                   dev commands script: `./project start:dev`, `./project check`... (recipes/dev-commands.md)
├── .template-version         the Template version this repository's rules came from (used by /sync-template)
├── GLOSSARY.md               the project's domain vocabulary
├── docs/
│   ├── architecture.md       the stack recipe, resolved for this project
│   ├── conventions.md        naming, API, database, errors, logs, mechanisms in use
│   ├── adr/                  the /new-project choices as ADRs, then future decisions
│   └── agents/               rendered by the agent team (ADR-0014): issue-tracker.md, triage-labels.md, domain.md, agent-team-setup.md
├── .agents/
│   ├── config.json           the agent team's repository, pinned version, the repository's kind, the dispatcher's settings
│   ├── modules.json          the module map: which files belong to which domain module (*The module map* below)
│   ├── agents-install        installs and updates the pinned agent team (rendered)
│   ├── skills/               the skills, for Codex (rendered)
│   ├── scheduled-tasks.json  the scheduled tasks this repository needs, for the platform (rendered)
│   └── agent-team.manifest   the files the agent team wrote (rendered)
├── agents/overrides/         this project's additions to a role, appended at render time (only when there are any)
├── .claude/
│   ├── agents/               the agent team's roles for Claude Code (rendered)
│   ├── skills/               the skills, for Claude Code (rendered)
│   ├── hooks/guardrails.sh   blocks what an agent must never run (recipes/agent-rules.md)
│   └── settings.json         agent permissions and hooks for this project
├── .codex/agents/            the same roles in Codex's format (rendered, not used yet)
├── .vscode/                  extensions.json (frontend and mobile) and settings.json: the stack's VS Code extensions and format on save (recipes/vscode-extensions.md)
├── lefthook.yml              pre-commit and pre-push hooks calling the project script
├── .github/workflows/        thin callers: `ci.yml`, `deploy.yml`, and the agent team's `agent-paths.yml`; no dispatcher workflow, the dispatcher is Ensemble's (recipes/github-setup.md, recipes/vps-deploy.md)
├── .github/ISSUE_TEMPLATE/   `ticket.md`, the agent-ready ticket shape (recipes/agent-rules.md)
├── docker-compose.prod.yml   production stack run by Portainer on the VPS (recipes/vps-deploy.md)
├── .env.example              local runtime variables with placeholders (backend: also stack.env.example, the production ones)
└── src/, tests/, Dockerfile (`dev` and `prod` targets), docker-compose.yml, .devcontainer/ (backend and web frontend; lists the extensions), ...
```

## The agent team

The agents that work in the repository (PM, Architect, Designer, the Dev of its kind, QA, Reviewer), the skills they load and `docs/agents/` come from the **agent-team repository** (`github.com/GabrielSoares-Dev/agent-team`) at a pinned release, rendered into the repository and committed (ADR-0014). The Template no longer clones mattpocock/skills: agent-team vendors every skill the projects use, so the skill list lives there. How `/new-project` installs it is in `recipes/agent-rules.md` (*The agent team*); rendered files are never edited by hand, and `project check` fails when they drift.

## The module map

`.agents/modules.json`, written by `/new-project` and versioned with the code, says which files belong to which **module** (a domain of the product: order, payment, message; never a technical layer). Ensemble reads it with the tickets' `Modules:` line to run tickets of one repository in parallel when their modules are disjoint (ensemble-backend ADR-0038, ensemble-backend#384); `project modules:check` keeps it true (`recipes/dev-commands.md`, *The module map check*); the PM and the Architect write the `Modules:` line from it with agent-team's `module-map` skill (v0.10.0 or later). The format is that skill's:

```json
{
  "version": 1,
  "modules": {
    "core": ["**/health/**", "**/Health*"],
    "order": ["**/order/**", "**/Order*"]
  },
  "shared": ["*", "openapi.json", "docs/**"],
  "exclusive": {
    "migrations": ["<the stack's migrations folder>/**"],
    "config": ["<the stack's config loader>", ".env.example"]
  },
  "tests": ["<the stack's test helpers>/**"],
  "generated": ["openapi.json", "pnpm-lock.yaml"],
  "ignore": []
}
```

- **Keys**: `version` (`1`) and `modules` are required; the others are optional and no other key is allowed. Names of modules and exclusive groups are kebab-case (`order`, `user-profile`), and an exclusive group never has a module's name. Every module has at least one pattern.
- **Patterns** are relative to the repository root. `**` matches any depth, including none (`**/order/**` matches `order/a.ts` and `src/application/useCases/order/a.ts`); `*` matches inside one path segment only (`**/Order*` matches `src/infra/http/controllers/OrderController.ts`, not a folder's contents; `*` alone matches every file at the root and nothing below it). No other character is special, and the match is case-sensitive.
- **The check**: every tracked file must be in exactly one module, or in `shared`, an `exclusive` group, `tests` or `generated`; a file in two modules is an error, a file in a module and in a list is fine. Files under `.agents/`, `.claude/`, `.codex/` and `.github/` are skipped, and so is `ignore`.

How each key is filled, in every stack (the stack's folders are in its recipe, *The module map*):

1. **`modules`, one per domain.** A folder per feature (`useCases/<feature>/`, `repositories/<feature>/`, a page folder) is covered by `**/<feature>/**` in the stack's folder casing; a flat folder of files named after the domain (`entities/`, `enums/`, `controllers/`, `models/`, a frontend's `components/<level>/`) by a name prefix, `**/<Feature>*` (`**/<feature>-*/**` for kebab-case component folders); a per-controller test folder (`tests/integration/http/<Feature>Controller/`) by `**/<Feature>*/**`. Tests follow the module of the code they test, so the same patterns cover them; never write a layer folder (`src/domain/**`) into a module, or it swallows every other module's files. When two domains share a prefix (`Order` and `OrderItem`), the check reports the overlap: write the longer one's files into its own module and narrow the other (`**/Order/**`, `**/OrderController*`).
2. **`core`, the code no domain owns**: the server bootstrap, the global error handler and Problem Details, the HTTP filters, the logger, `GET /health` and `POST /v1/client-errors` in a backend; the providers, the layout template, the HTTP client and the generic `shared/` helpers in a frontend; the design-system atoms are their own module, `ui`. Its patterns name files and folders that hold only that code, never a folder where domain files also land (`infra/config/`, `application/services/`), which would overlap every module.
3. **`shared`, generated or append-only files** that many tickets touch and that never block one, because the later pull request rebases and regenerates: the OpenAPI document (backend `openapi.json`, frontend `openapi/openapi.json`) and the generated API client; the composition root or dependency registry; the error code enum and its details map; the router; the translation files; the global CSS; the development seed; `docs/**`; and the repository's own tooling, which no ticket owns: `*` (the root files: README, package manifest and lock, tool configurations, Dockerfile, Compose files, the `project` script), `docker/**`, `scripts/**`, `.devcontainer/**`, `.vscode/**`.
4. **`exclusive`, two named groups**, each of which makes a ticket run alone in the repository: `migrations` (the migrations folder, its journal or metadata, and in Go the SQL queries) and `config` (the configuration loader and `.env.example`, `stack.env.example` in a backend; the build-time configuration and `.env.example` in a frontend). A ticket declares them as `Modules: exclusive:migrations`.
5. **`tests`**: the test files no module covers: shared helpers, builders, fixtures, the test application, the test setup files. **`generated`**: generated files (the OpenAPI document, the API client, the lock file, sqlc's output, the migration journal), which Ensemble's size rule does not count (ADR-0038, 4.6) and which are often also in `shared`. **`ignore`**: tracked files nobody owns that should not be counted at all; empty by default.

**A new project starts** with `core`, `ui` in a frontend, and one module per main domain of the product the interview named (the entities of `GLOSSARY.md`: `order`, `payment`), written ahead with the patterns the first features will create; a pattern that matches nothing yet is valid. The Dev adds a domain the map lacks in the pull request that creates its first file, and `project modules:check` fails until it does.

## Agent guardrails

The generated `.claude/settings.json` blocks what an autonomous agent must never do, so "the human always merges" is enforced by rule and not only by agreement:

- no `terraform apply` or any infrastructure change command;
- no `gh pr merge` and no merge by any other means;
- no `git push --force` and no push to `main`;
- no reading `.env` files or secrets;
- no triggering the deploy workflows.

The run's steps reach Ensemble through two more hooks of `.claude/settings.json`, `PostToolUse` and `PostToolUseFailure` of Bash, which call agent-team's `ensemble-event.sh hook` (`recipes/agent-rules.md`).

The rules live in `permissions.deny` and in a `PreToolUse` hook, `.claude/hooks/guardrails.sh` (`recipes/agent-rules.md`). The hook is the vendored `git-guardrails-claude-code` script adapted: the original blocks every `git push`, but an Autonomous Run must push its own branch to open a pull request, so only pushes to `main`, force pushes and branch deletions are blocked. To verify during construction: how the agent's pull requests appear on GitHub (author), to see whether a required approval from the human can be added on top of these rules.

Web frontend and mobile app repositories have the same files, with their own architecture and conventions; the web frontend has a dev container too, the mobile app has none (it runs on the host).
