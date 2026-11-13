# Task: Realign the HTTP binding with the RFC, then patch the server

- Date: 2026-11-06
- Model: Claude Opus 5.5 (claude-opus-5-5)
- Tool: Claude Code
- Status: Closed, 2026-11-13: shipped with the stage 2/3 core rewrite.
- Asked by: owner
- Source: `docs/RFC.md` after the contract gaps (`.tasks/20261103-contract-gaps.md`) and write grants (item 22)
- Code: `~/code/tabellion-core`; its copy of the contract is at commit `61ceb6b` (`api/SOURCE`)

The RFC wins over the binding (`api/openapi.yaml`, `api/contexts/curriculum.jsonld`), and the binding wins over the server.

## 1. Binding: `api/openapi.yaml` and `api/contexts/curriculum.jsonld`

Write grants (RFC 3.8, 4.6, 4.10, 9, 10):

- [x] `GrantInput` and `Grant`: `views` (list of view ids, optional), `propose` (`all`, or a list: occupation held, practice; optional), at least one of the two; `reader` renamed `grantee`.
- [x] Grant actions and paths that assume one view: reading a view under a grant, the resume export, the access log.
- [x] Access log entries: the act (read of a view, proposal of a resource) and the id.
- [x] Proposals under a grant: the create operations of occupations held and practices accept a grantee's credential; the fact is created proposed; 403 or 404 outside `propose`.
- [x] Consents: a grant with `views` records a `grant` consent; with `propose`, a `proposal` consent with the grantee as subject.
- [x] `GrantAuth` method `oidc`: `issuer` and `subject`.
- [x] JSON-LD context: `grantee`, `views`, `propose`, `labels`.

RFC changes of 2026-11-09:

- [x] `author` is a UUID: the person's UUID for the owner, or the grant id for a proposal (RFC 3.3). Type `string` becomes `uuid` on facts and inputs.
- [x] A reader sees only the identity chosen in its grant; `?identity=` on the resume is for the owner only (RFC 4.6).
- [x] A preference may refer to a document by identifier, not hold one (RFC 4.9).
- [ ] No text of a record goes to a third party without the owner's consent; label lookups by identifier are allowed (RFC 10). Check the server's Wikidata and ESCO lookups.
- [x] Consent `subject`: a URL of terms or a Grant id (RFC 3.10).
- [x] The `proposal` consent has the grant as subject (RFC 4.10): the server records the grant id, not the grantee.
- [x] Identity and view ids are `uuid` (RFC 3.2, 3.7): binding schemas and the server.
- [x] `show.level` default true, `show.evidence` and `show.description` default false, all optional (RFC 3.7): already so in the binding; check the server.

Fixes with no decision (contract gaps 14 to 19):

- [x] 14. `Preferences` schema: `unevaluatedProperties: false` on `Preferences`, or `additionalProperties` on the request body only.
- [x] 15. Statuses returned but not listed: 400, 401, 403, 404, 412, 413, 415, 421, 428, 501 (detail in the contract gaps task). Done except 403, 415 and 421, which wait for the owner's decision on the browser rule.
- [x] 16. SearchAction `{?status,recordedFrom,recordedTo}` on `OccupationList` and `PracticeList`.
- [x] 17. Accept the `@id` where a parameter takes a UUID only: occupation `to` on delete, resume `identity`, `GrantInput.identity`.
- [x] 18. `Server.storage.kind`: `memory`.
- [x] 19. `x-actions-format`: actions listed are those available to the caller; map `header: If-Match`.

Then:

- [ ] Validate `api/openapi.yaml` (openapi-spec-validator, in Docker).
- [ ] Changelog; commit.

## 2. Server: `~/code/tabellion-core`

- [ ] Sync the contract (`scripts/sync-contract.sh`, then `make generate`); `api/SOURCE` names the new commit.
- [ ] Failing tests first, from the RFC, for each rule below; then the code. Tests and builds in Docker.
- [ ] `author` stored as a UUID (owner: the person; proposal: the grant); the server stops accepting free text.
- [ ] Rules from the contract gaps (items 1 to 11):
  - labels of ESCO and Wikidata URIs on facts, in the owner's `languages` first;
  - the owner creates facts with status accepted;
  - the owner changes an occupation's description and a practice's occupation; sets status back to proposed;
  - withdrawing a consent a grant recorded revokes the grant;
  - `GET /persons/{personId}/identities/{identityId}`;
  - a missing practice `to` means ongoing; a single date is `to` equal to `from`;
  - a full date must exist; a `to` that ends before its `from` is refused;
  - Wikidata URIs stored in the form `http://www.wikidata.org/entity/Q<n>`; other forms of the same item accepted;
  - an author other than the owner deletes their own fact while it is proposed, and nothing more;
  - view rules of 4.5, written down from the readings already implemented (AgDR-0006): check the tests state them.
- [ ] Write grants: `views`, `propose`, grantee credentials for proposals, consents, access log of reads and proposals; a grant never changes views, grants, consents, identities or preferences.
- [ ] Store: grant and access log schema changes, as a migration (`PRAGMA user_version`).
- [ ] End-to-end: `e2e/SCENARIOS.yaml` updated; every response validated against the new contract.
- [ ] AgDR for each decision taken while implementing.

## Out of scope

- The web UI: under design study (`.tasks/20261104-design-study-ui.md`).
- Identities proposed by a grantee: identities have no status (contract gaps item 22, open).
