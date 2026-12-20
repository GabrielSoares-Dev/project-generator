# 01: Angular frontend generated and green

**What to build:** `/new-project` generates the web frontend in Angular with spartan/ui (`recipes/frontend/angular.md`) the way it generates React: Atomic Design, the page's data in its own folder over TanStack Query, the generated API client, the HTTP layer with Problem Details and retry, error reporting, the `project` script, the dev container and the `prod` image, with every frontend Quality Gate run one by one, and the frontend proven in a browser against a real backend. Needed by the draft of issue #30 (`life-control`), which asked for Java Quarkus and Angular.

**Blocked by:** `.scratch/java-backend/issues/01-generate-quarkus-backend.md` (done)

**Status:** the code gates, each gate failing once, the hooks, the `prod` image and the browser checks are proven; the agent-team pull request is open; the dev container in VS Code is pending

- [x] `recipes/frontend/angular.md` exists, proven by a run (`life-control-frontend`, 2026-12-19)
- [x] `project lint`, `typecheck`, `arch`, `coverage` (24 tests; 96.8% statements, 91.4% branches), `audit`, `size` (289.5 kB initial) and `openapi:check` pass one by one, `test:unit` (15) and `test:integration` (9) apart, and `./project check` as a whole (17 s), typed on the host
- [x] Each gate proven failing once (an atom importing an organism, an organism importing a service, a page importing `shared/http`, `shared/` importing a page, a barrel; a type outside `types/`, a default export, `bypassSecurityTrustHtml`, `ChangeDetectionStrategy.Eager`, an `<img>` without `alt`, a camelCase file; a template reading a missing property; a coverage threshold above the real one; an error budget below the real size; a stale contract; `zod` 4.6.5), and a commit rejected by Lefthook
- [x] `prod` image: nginx-unprivileged, uid 101, **21.1 MB**, `/` and a deep link 200, a missing asset 404, hashed files immutable, `index.html` `no-cache`, health check `healthy`
- [x] Both repositories in headless Chrome: dev servers (`ng serve` and Quarkus dev mode) and production containers, the backend's version on screen, clean console; light only proven by searching the sources and the built CSS
- [x] `start:dev` with polling: a changed file rebuilt and the page reloaded
- [x] `recipes/frontend/architecture.md`, `libraries.md`, `recipes/coding-standards.md`, `recipes/quality-gates.md`, `recipes/vps-deploy.md`, `recipes/shared-workflows.md`, `recipes/agent-rules.md`, `recipes/vscode-extensions.md`, `recipes/new-project.md` and `.claude/skills/new-project/SKILL.md` name Angular where they name React
- [x] agent-team's Dev frontend carries the Angular standards: GabrielSoares-Dev/agent-team#91 updating `roles/dev-frontend.md`
- [ ] The dev container opened in VS Code

## Decisions taken in the run (to confirm in review)

| Decision | Why |
|---|---|
| Angular 22.3 with the 2025 style guide (no type suffix), zoneless, default OnPush | the user chose the current guide; the CLI writes it since Angular 20, and Angular 22 made OnPush the default |
| spartan/ui, its CLI used only while generating atoms | the user's choice; kept installed, the CLI's old `zod` and friends fail `audit` |
| `@tanstack/angular-query` (stable, signals) in the page's `data/` injection function | the user's choice: TanStack when stable, with signals; it is stable since 2026-09 and returns signals |
| orval `client: 'angular'` services, never `angular-query` | the architecture keeps the query in the page, not in generated code |
| API URL through the builder's `define` (`BUILD_API_URL`), provided as the `API_URL` token | one value from the build argument, no per-environment file; tests provide the token |
| Dev server on port 4200 | Angular's own port; the backend's CORS names it |
| Unit and integration suites by folder (`shared/`, pages' `data/` vs the rest) | every Angular test is `.spec.ts` |
| No `@angular-eslint/template/no-call-expression` | every signal read is a call; template complexity rules instead |
| jscpd ignores import statements | two specs with the same imports counted as a clone |
| Shared client state is a root service with signals, no NgRx | the user's choice: signals cover what Zustand does in React |
| `@emnapi/*` pinned to 1.x through `overrides` | an optional wasm binding of `@angular/build` pulls an alpha its own runtime rejects as a peer |

## Progress

- 2026-12-19: the user asked for the Angular recipe after the Java Quarkus one, answering: spartan/ui, the current style guide, TanStack Query for Angular if stable with signals, and `life-control-frontend` against the Quarkus backend as the proof. Run in a sandbox whose proxy re-signs TLS (the Node image got the proxy's CA: not part of the project).
- 2026-12-20: the user dropped NgRx and kept SSR out for now. A throwaway `FiltersStore` proved the signals store and found that rule 3 of dependency-cruiser (React's too) blocked a store from importing its own `types/`, and that `state/` specs fell into the integration suite.
- Learned: Angular 22 defaults to OnPush and deprecates `withFetch()`; `provideTanStackQuery` takes a factory; MSW 3 renamed `onUnhandledRequest` to `onUnhandledFrame`; rxjs `timer` uses `setInterval`; ESLint 10 needs `@eslint/js` installed explicitly; spartan's CLI prompts without `components.json`; stripping `^` from `package.json` and reinstalling downgrades to each range's lowest version.
