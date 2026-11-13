# Task: Contract gaps found by the prototype

- Date: 2026-11-03
- Model: Claude Opus 5.5 (claude-opus-5-5)
- Tool: Claude Code
- Status: Closed, 2026-11-13: the binding and the server now carry the gaps; any surviving gap is a new issue.
- Asked by: owner
- Source: notes from the prototype agents in `~/code/tabellion-blackboard/orchestrator/`, and the CV spike (`~/code/tabellion-spikes/spike-cv/SPIKE_RESULTS.md`)
- Spec: `docs/RFC.md`, `api/openapi.yaml` at commit `61ceb6b`

The RFC and `openapi.yaml` disagree in several places, and the RFC is silent in others. Each item names the section, the gap and a recommendation. Every gap was checked against the spec text on 2026-11-04.

## The binding breaks a MUST in the RFC

- [x] 1. Labels (4.9, 8). The RFC says a server MUST return labels in the owner's `languages`. The binding has no member for skill or context labels; `Concept.label` is the owner's own name, not a reference label. Done: a read-only `labels` map, URI to label, on every fact; input shapes unchanged.
- [x] 2. Withdrawing a grant's consent (4.10). The RFC says the owner MUST be able to withdraw any consent at any time. The binding offers Withdraw only `when: kind is not grant`, and the prototype answers 409. Rec: withdrawing a grant's consent also revokes the grant.
- [x] 3. Owner creates accepted facts (4.1). `OccupationHeldInput` and `PracticeInput` have no `status`. Rec: add an optional `status`, honoured for the owner only.
- [x] 4. Owner changes any field (4.1). `OccupationReview` has no `description`; `PracticeReview` has no `occupation`. Rec: add them. `evidence` stays out on purpose: 4.1 says changing a fact does not change its evidence.
- [x] 5. Owner sets any status (4.1). `Review.status` is `[accepted, rejected]`; the owner cannot set a fact back to proposed. Rec: add `proposed`.

## Data model: owner decides

- [x] 6. Practice without `to` (3.5). A missing `to` means "a single date, or ongoing", and a server cannot tell which. On an occupation held (3.4) it means ongoing. Rec: a missing `to` means ongoing, as on 3.4; a single date is written `to` equal to `from`.
- [x] 7. Dates (3). The types paragraph does not say a full date must exist; the `PartialDate` pattern accepts `2021-02-30`. Nothing refuses `to` before `from`. Rec: a server MUST refuse a date that does not exist, and a `to` before its `from` (compared as in 4.5: `from` at its first day, `to` at its last).
- [x] 8. Identity URL (3.2, 4.2). The binding has no `GET` for one identity, so its `@id` is `urn:uuid:…`. Rec: add `GET /persons/{personId}/identities/{identityId}`.
- [x] 9. Wikidata URI form (4.2). "Wikidata item URIs" does not name a form: `http://www.wikidata.org/entity/Q…`, its https form and `/wiki/Q…` all name the same item. Owner: full URI kept as the identifier; canonical protocol and host `http://www.wikidata.org`; a mirror replaces them when fetching.
- [x] 10. Proposals by other authors (4.1, 4.10). No rule on whether an author may change or withdraw their own proposals. Rec: an author may delete their own fact while it is proposed, and nothing more.
- [x] 11. View rules (4.5). Readings implemented by the prototype, the narrowest ones. Rec: write them into 4.5:
  - with no `include` rule, a view selects only `include_facts`;
  - an empty list matches nothing;
  - a rule that does not apply to a kind of fact excludes it (`skill_under` on an occupation held);
  - `include.occupation` and `include.occupation_kind` select the occupation held and the practices at it;
  - the status filter also applies to `include_facts`.
- [ ] 12. Gaps raised by the CV spike. Checked against the RFC, all three are client work:
  - Organisation of an occupation: 3.4 `label` already holds it, as stated ("Backend developer, ACME"). Rec: no new field.
  - Certifications as evidence: 4.1 says evidence is any JSON and the server does not interpret it. Rec: a convention for clients, outside the RFC.
  - CEFR to level: 4.3 says how a level is evaluated is outside the document, and CEFR has six levels against five. Rec: no table in the RFC; a client keeps the CEFR level in evidence.
- [ ] 13. Storage format (ADR-0035; AgDR-0100 in tabellion-core). Typed columns, UTC times as fixed-width text, partial dates as text at their precision, `PRAGMA user_version` per file. Rec: keep it until the first release keeps data, then write an ADR.

- [ ] 22. Write grants (3.8, 4.6, 4.10). Owner: a grant gives read access through a view AND/OR write access to resources (not XOR). A write grant is allowed on all resources or a subset. Use: an agent imports a CV by proposing facts, under a grant the person gives. Today a grant requires a view and only reads; an author other than the owner has no credential.
  - [x] RFC: grantee; grant with `views` (one or more) and `propose` (`all`, or occupation held, practice), at least one; proposals checked, logged and consented (`proposal`, grantee as subject); a grant never changes views, grants, consents, identities or preferences.
  - [x] Binding: `GrantInput` and `Grant` (`views`, `propose`, `grantee`), access log entries, OIDC `issuer` and `subject`, author credentials for proposals.
  - [x] Open: identities have no status, so they cannot be proposed. Closed: RFC 4.6 makes identities owner-only; a grantee never changes an identity.

## Binding fixes, no decision

- [x] 14. The `Preferences` schema rejects the server's own responses: `additionalProperties: false` on `PreferencesInput` inside an `allOf`. Fix: `unevaluatedProperties: false` on `Preferences`, or `additionalProperties` on the request body only.
- [x] 15. Statuses returned but not listed: 400 (invalid change, bad query, path id that is not a UUID), 401 (TCP without credentials, reader without a valid grant), 403 (foreign `Origin`), 404 (unknown person under `/persons/{personId}`, `GET /server` for a reader), 412 (`If-Match`), 413 (body over 1 MiB), 415 (content types in Section 9), 421 (`Host`), 428 (`PUT` view without `If-Match`), 501 (oidc grants, no reference configured). Done except 403, 415 and 421, which wait for the owner's decision on the browser rule.
- [x] 16. Filter by recording time: no action carries `recordedFrom` and `recordedTo`, and `OccupationList` has no filter action. Fix: a SearchAction `{?status,recordedFrom,recordedTo}` on `OccupationList` and `PracticeList`.
- [x] 17. Some parameters accept a UUID only, while resources expose only an `@id`: occupation `to` on delete, resume `identity`, `GrantInput.identity`. Fix: accept the `@id` as well.
- [x] 18. `Server.storage.kind`: add `memory` (records are lost when the server stops).
- [x] 19. `x-actions-format`: say that the actions listed are the ones available to the caller. Map `header: If-Match`. Consider `result: {"@type": …}` (schema.org `Action.result`).
- [ ] 20. `PracticeInput` lists `from` as required and nullable: a client sends `from: null` on a proposed practice without a period. Matches 3.5; no change unless the owner prefers the member optional.
- [ ] 21. `ViewFacts` has no `Last-Modified`, because facts carry no modification time. No change.

## Not in this task

- Embeddings model and runtime (ADR needed), the US-02 cut-off, and whether `/reference/*` should say which search mode answered.
- Socket grants usable only by root (Section 9, ADR-0013).

## Steps

- [x] Owner answers items 6 to 11: recommendations kept, except 9 (see item). Items 12 and 13 open.
- [x] Items 1 to 11 applied to `docs/RFC.md` and `api/openapi.yaml`; OpenAPI validated.
- [x] Draft items 14 to 19 in `docs/RFC.md` and `api/openapi.yaml`; validate the OpenAPI file; one commit for review.
- [x] `CHANGELOG.md` updated for items 1 to 11.
- [ ] Send the contract changes to the prototype agents.
