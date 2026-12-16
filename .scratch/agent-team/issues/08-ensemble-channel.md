# 08: The agents report to Ensemble live

**What to build:** the activation recipe turns on the agents channel of Ensemble (ensemble-backend ADR-0036) for a project: the project's agent token, the two environment variables and the network host, with a check that events arrive.

**Blocked by:** agent-team v0.8.0 (GabrielSoares-Dev/agent-team#84), ensemble-backend#352 and ensemble-frontend#219 (the per-project token and its screen)

**Status:** in review

## Acceptance criteria

- [ ] `recipes/agent-team-activation.md` section 2 lists `ENSEMBLE_API_URL`, `ENSEMBLE_AGENT_TOKEN` and the host `api.ensemble.gstech.tech`, where the token comes from, and how to check it.
- [ ] It says the channel is optional: without it the agents work through comments alone.
