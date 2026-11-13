# Task: Prototype of the core

- Date: 2026-11-01
- Model: Claude Opus 5.5 (claude-opus-5-5)
- Tool: Claude Code, orchestrator with sub-agents (architect, store, api, search, ui, qa)
- Status: Closed, 2026-11-13: superseded by the stage 2/3 rewrite ([task](20261109-stages-2-3-rewrite.md)). The prototype's findings stay in the blackboard.
- Asked by: owner, unattended run
- Code: `~/code/tabellion-core` (separate repository)
- Coordination: `~/code/tabellion-blackboard` (one folder per agent, notes between agents)
- Spec: `docs/RFC.md`, `api/openapi.yaml` at commit `61ceb6b`

## Steps

- [ ] Phase 1: foundation (layout, domain, ports, codegen, Docker toolchain); embeddings spike.
- [ ] Phase 2: store, api, search, ui in parallel worktrees; merged on `main`.
- [ ] Phase 3: conformance and security tests; fix rounds.
- [ ] Report to the owner: what works, what does not, contract questions raised.
