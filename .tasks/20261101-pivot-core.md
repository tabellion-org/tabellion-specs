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
- [ ] 4. ADRs: rejected or amended, ADR-0038 as reason (owner).
- [ ] 5. Design documents rewritten from the specification.
- [ ] 6. Tasks and roadmaps: items of the old model closed or rewritten (spike, spec review, security review, design backlog, ROADMAP-CV).

## Open (owner)

- US-09: rejecting in one operation every fact of an import went with tasks. Nothing groups the facts a client proposes.
- US-11 S3: a client's own data, such as CV filters, has no server scope; the client keeps it (specification 4.9).
- Persona P6 Sam: not needed as such (owner); kept until removal is asked.
