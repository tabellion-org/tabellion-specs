# Task: Pivot to the core

- Date: 2026-11-01
- Model: Claude Opus 5.5 (claude-opus-5-5)
- Tool: Claude Code
- Status: Open
- Decision: [ADR-0038 core pivot](../docs/adr/ADR-0038-core-pivot.md)
- Start: git tag `pre-pivot`

## Steps

Each step is committed before the next starts.

- [x] 1. Pivot recorded: ADR-0038; ADR-0036 and ADR-0037 superseded.
- [x] 2. User stories: all stand (owner). The need is right; importing through the core was the wrong method. Tooling sections of US-01, US-08, US-09, US-10 and US-11 are rewritten in step 5.
- [x] 3. Specification and API trimmed: tasks, plugins, plugin resources, plugin contracts, endpoints and consent `remote-endpoint` removed; `/imports`, `/tasks/*` and plugin preference scopes removed; sections renumbered.
- [x] 4. ADRs: 0028, 0030 to 0033 superseded by ADR-0038, in `docs/adr/reversed`; update notes on 0016, 0020, 0022, 0035.
- [ ] 5. Design documents rewritten from the specification.
- [ ] 6. Tasks and roadmaps: items of the old model closed or rewritten (spike, spec review, security review, design backlog, ROADMAP-CV).

## Open (owner)

- US-09: facts are filtered by recording time (`recordedFrom`, `recordedTo`). Origin: `author` is set by the server to the authenticated person, so facts an agent writes as the owner have the owner as author.
