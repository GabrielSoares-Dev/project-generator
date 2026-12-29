# Dev commands

Every repository `/new-project` creates has a `project` script at its root: one short, memorable vocabulary for running the repository, the same in every stack and every repository kind (backend, web frontend, mobile). The human types it in the dev container or the host terminal; the agent uses it too, so `AGENTS.md` lists the commands instead of the stack's tool invocations.

```
./project start:dev
./project check
```

## Vocabulary

| Command | What it does |
|---|---|
| `project setup` | First run: install dependencies, create the local environment file, prepare the database (backend) and run the development seed. Safe to repeat. |
| `project start:dev` | Run the application for local work, in the foreground, reachable at the URL printed on start. Backend: the HTTP server (the database is already up as a Docker Compose service). Frontend: the dev server pointed at the configured API URL. Mobile: the Expo development server. |
| `project test` | Unit and integration tests. |
| `project test:unit` | Unit tests only (fast). |
| `project test:integration` | Integration tests only. |
| `project coverage` | Unit tests with the coverage threshold check (80%, scope per `recipes/quality-gates.md`). |
| `project lint` | Lint and format **check**, without changing files. |
| `project format` | Apply the formatter. |
| `project typecheck` | Static types / static analysis. |
| `project arch` | Architecture validation. |
| `project audit` | Dependency audit. |
| `project size` | Build and check the initial bundle size (frontend and mobile). |
| `project modules:check` | Fail when a tracked file is in no module and no list of `.agents/modules.json`, or in two modules, or when the map is invalid; skip, successfully, when the repository has no map (`node .agents/skills/module-map/modules-check.js`, *The module map check* below). |
| `project check` | **Every Quality Gate that can run locally**, in the order CI runs them, stopping at the first failure: `modules:check` first, then the stack's gates, then `agents:check`. If `check` passes, the pull request's gates pass. |
| `project db:migrate` | Apply pending migrations (backend). |
| `project db:seed` | Run the development seed (backend). |
| `project db:reset` | Drop the local database, migrate and seed (backend). Local data only. |
| `project openapi` | Regenerate `openapi.json` (backend) or the API client from it (frontend). |
| `project openapi:check` | Fail when `openapi.json` (backend) or the generated API client (frontend) is out of date. |
| `project agents:sync` | Render the pinned agent team again (`sh .agents/agents-install --project .`), after changing `agents/overrides/`. |
| `project agents:update <tag>` | Move to another agent-team release: the version in `.agents/config.json` and in the agent team's workflows, then render it (`--update <tag>`); the result is a pull request like any other. |
| `project agents:check` | Fail when a rendered agent file differs from the pinned agent team (`--check`); part of `project check`. |
| `project help` | List the commands. |

## The module map check

`project modules:check` runs agent-team's check (v0.10.0 or later, ensemble-backend ADR-0038) over the repository's module map (`recipes/repository-layout.md`, *The module map*). It lives in the `project` script itself, beside the `agents:*` commands, in every stack, because its tool comes from the agent team and not from the stack's package manager:

```sh
modules:check)
  if [ -f .agents/skills/module-map/modules-check.js ]; then
    node .agents/skills/module-map/modules-check.js "$@"
  else
    echo "modules:check: the agent team is not installed, skipped"
  fi ;;
```

- **Before the agent team is installed** (the first gate runs of `/new-project`, a repository pinned to a release older than v0.10.0) the checker is not there, so the command prints that it skipped and exits `0`, as `check` does for `agents:check`.
- **Exit codes**: `0` when every tracked file is in exactly one module or in a list, and also when `.agents/modules.json` does not exist (it prints that it skipped); `1` naming each problem (invalid JSON or shape, a file in no pattern, a file in two modules); `2` on a wrong argument or when `git ls-files` fails. The script passes them through unchanged.
- **Where it runs**: like every other command, inside the `dev` container, or on the host with `PROJECT_LOCAL=1` (the cloud session, a frontend without Docker). It needs **Node 18 or later and Git**, nothing else: the script has no dependency and reads the file list with `git ls-files`. The Node backend, the web frontends and mobile already have both. **Stacks whose `dev` image has no Node** (PHP, Go, Java) copy the official binary into the `dev` stage, pinned to the same LTS major as the frontend: `COPY --from=node:<LTS major>-trixie-slim /usr/local/bin/node /usr/local/bin/node`, one layer of about 120 MB, never in the `prod` stage. All three `dev` images are glibc based (Debian FrankenPHP, `golang:<version>-trixie`, Ubuntu Temurin) and already carry Git, so the binary runs as it is. A separate `node:<major>-alpine` container was rejected: the command would need Docker inside the `dev` container (CI's gates and the dev container run there), and the Alpine image has no Git.
- **First in `check`**: it reads only the file list and the map, needs no build, no dependency install and no database, and takes under a second, while the stack's gates take minutes; its failure is fixed in the map, not in the code, so it should not wait behind the tests. It is also the first entry of the CI caller's `gates` (`recipes/github-setup.md`), so `check` and CI keep the same order. It is not in the Lefthook hooks: CI and `check` are enough, and the map is changed in the same pull request as the folder.
- **Prove it** when the repository is generated: `./project modules:check` passes on the new map; a tracked file outside every pattern (`git add` of an empty `src/stray.txt`, or the stack's equivalent) makes it exit `1` naming the file; the file is removed and it passes again.

## README

Every generated repository's `README.md` is written for the person who just cloned it, not for the agent (`AGENTS.md` is the agent's). It is resolved for the chosen stack and holds, in this order:

0. **Requirements**, stated first and short: Docker is the only thing the machine needs. The dev container route also needs VS Code with the Dev Containers extension; the plain route needs nothing else. Language runtimes and tools are never listed as requirements because they live in the container (backends and web frontends); a repository that also supports running on the host says which Node and pnpm versions that needs, and mobile repositories, which run on the host, list them as requirements.
1. **Getting started**: the dev container path, then the plain path (`docker compose` for a backend, pnpm on the host for a frontend or mobile app), ending with a command that shows it works (`curl /health`, the URL to open).
2. **The command table**: every command of the vocabulary above with what it does in this repository.
3. **Quality Gates**: a table with one row per gate, the command that runs that gate alone, and what makes it fail, plus how to run all of them (`project check`) and what the Lefthook hooks run. Gates are listed and run one at a time, so a failure points at one tool. A repository whose tools live in the container (every backend and web frontend) adds that the Lefthook hooks exist only there: a commit made from the host terminal skips them.
4. **Project layout**, a short tree with one line per folder.
5. **Configuration**: the environment variables and what they are for.
6. **The Docker image** (backend): the targets and how to build the production one.
7. **Working with the agent**: one line pointing to `AGENTS.md`.

Detail that belongs to the architecture or the conventions is linked from the README, never copied into it.

## Rules

- **Same names everywhere.** A stack may add commands (`project e2e` on mobile) but never renames or drops one from the vocabulary above; a gate the stack has no tool for (such as `arch` in a stack without one) prints that it does not apply and exits successfully.
- **A thin wrapper.** `project` only maps each name to the stack's own scripts (Composer scripts in PHP, `package.json` scripts in Node and React, Gradle or Maven tasks in Java, `Makefile` targets in Go, where `:` becomes `-`), so the real definitions live where that stack's tools expect them. The wrapper is POSIX `sh` with no dependencies beyond the stack's package manager.
- **A container never starts the server by itself.** The `dev` target of every `Dockerfile` ends in `sleep infinity`, so `docker compose up`, the dev container and a restart leave the container idle; the server runs only when someone calls `project start:dev`. After changing a `Dockerfile`, rebuild (`docker compose build`): Compose keeps using the old image otherwise.
- **Run one gate at a time.** Each gate has its own command so a failure points at one tool; `project check` exists as the all-in-one shortcut for before opening a pull request, never as the only way to run a gate. The skill that generates a repository runs the gates one by one and reads each result.
- **The script is committed executable.** A file created on Windows has no executable bit, so the generator records it in Git (`git update-index --chmod=+x project`) and the README says that, if `./project` ever reports "permission denied", `sh project <command>` works the same.
- **Runs anywhere, and the dev container is optional.** Inside a container the script runs the command directly. On the host terminal it hands the command to Docker Compose (`docker compose run --rm app ./project <command>`, and `start:dev` becomes `docker compose up -d app` followed by `docker compose exec app ./project start:dev`, so it reuses the container that already publishes the port; a second container asking for the same port fails), detected by the absence of `/.dockerenv`, so `./project test` typed on the host works with only Docker installed. `PROJECT_LOCAL=1` skips that and runs on the host (a web frontend on Node and pnpm; a backend never, its toolchain lives in the container), and a frontend without Docker installed falls back to the host on its own. `help` never needs Docker. Mobile apps, which have no container, run the commands directly with pnpm.
- **`check` is the contract with CI.** The CI workflows run the same gates; a change to a gate edits the stack's scripts and the Shared Workflow together.
- **Documented, not repeated.** `AGENTS.md` carries the short table (`start:dev`, `test`, `check`) and points to `docs/conventions.md` for the rest; the Lefthook hooks call `project lint` and `project typecheck` (pre-commit) and `project test:unit` and `project arch` (pre-push).
