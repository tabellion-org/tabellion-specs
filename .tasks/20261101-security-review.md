# Task: Security review

- Date: 2026-11-01
- Model: Claude Opus 5.5 (claude-opus-5-5)
- Tool: Claude Code; review by a security reviewer sub-agent
- Status: Open, not started
- Scope: `docs/RFC.md` (Sections 4.10, 7.2, 10, 11), `api/openapi.yaml`, ADR-0016, ADR-0032, ADR-0035

## Goal

A security reviewer imagines attack scenarios against an instance, local or server, and tests each against the specification and the contract. Each scenario: attacker, entry point, steps, what the specification stops, what gets through, a test that proves it.

## Model under review

- A plugin extends a person's instance and calls the API as the person it acts for. It has no identity of its own (Section 4.10).
- A plugin is as strong as the identification of that person. A stolen credential is out of scope.
- A server refuses changes with a content type a web page can send without a preflight, a foreign `Origin` and an unknown `Host` (Section 10).

## Scenarios to start from

- [ ] A web page in the person's browser calls a local server: simple request, DNS rebinding.
- [ ] Another program of the same user, or another OS user on a shared host, calls the server or a plugin.
- [ ] Mallory, with his own identity on a shared server, writes or reads Anne's records, preferences, consents or plugin resources.
- [ ] A plugin reaches scopes of another plugin, or data outside its declared resources.
- [ ] A plugin calls an external endpoint it does not declare.
- [ ] A forged plugin answers an initialization, or a plugin changes its declaration between versions.
- [ ] A reader with a grant reads beyond the granted view, or after revocation or expiry.
- [ ] Evidence or a description carries active content.

## Known issue

- [ ] `POST /imports` accepts `text/plain`, which Section 10 now refuses. Owner decision: another content type, or an exception.

## Steps

- [ ] Owner confirms scope and scenarios.
- [ ] Reviewer writes scenarios and verdicts as YAML in this task.
- [ ] Tests for the scenarios that the code can run, in Docker.
- [ ] Owner decides the findings.
