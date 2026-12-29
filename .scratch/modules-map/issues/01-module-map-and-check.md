# 01: Generated projects get a module map and `./project modules:check`

**What to build:** every repository `/new-project` creates gets `.agents/modules.json`, the module map of ensemble-backend ADR-0038 (plan `docs/design/384-parallel-tickets-by-module.md`, sections 4.1 and 4.6, ensemble-backend#384), and a `./project modules:check` command that runs agent-team's `modules-check.js` (agent-team v0.10.0, GabrielSoares-Dev/agent-team#98 and #99). The command is a Quality Gate, part of `./project check` and of the CI `gates`, so the map stays true: a tracked file in no module and no list, or in two modules, fails the build. Ensemble reads the map and the tickets' `Modules:` line to run tickets of one repository in parallel when their modules are disjoint.

**Blocked by:** agent-team v0.10.0 (GabrielSoares-Dev/agent-team#98 and #99, the `module-map` skill and its check)

**Status:** in review

## Acceptance criteria

- [ ] `recipes/dev-commands.md` has `project modules:check`, running `node .agents/skills/module-map/modules-check.js`, how a stack without Node in its image runs it, and its place in `project check` with the reason.
- [ ] `recipes/quality-gates.md` lists the gate; `recipes/github-setup.md` and `recipes/shared-workflows.md` add it to the CI `gates`.
- [ ] `recipes/repository-layout.md` describes `.agents/modules.json` precisely: the keys, the patterns, how modules, `shared`, `exclusive`, `tests`, `generated` and `ignore` are filled, and what a new project starts with.
- [ ] `recipes/backend/clean-architecture.md`, `recipes/frontend/architecture.md` and every backend and frontend Stack Recipe say how the map is filled for that stack's folders.
- [ ] `recipes/agent-rules.md` and `recipes/agent-team-activation.md` mention the map and the tickets' `Modules:` line; the minimum agent-team release is v0.10.0.
- [ ] `/new-project` writes the map and proves `./project modules:check` passes, then fails on a file outside the map.

## Comments
