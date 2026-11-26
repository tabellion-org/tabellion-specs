# Architecture decisions

This folder holds the decision records. A record states one decision, its
reason, and what replaced it. The decision text stays as written; a later change
is an amendment line or a new record.

The table below is the index. It lists every live record and its status. The
superseded records are in [`reversed/`](reversed/); they are history, not
current decisions.

Vocabulary: **Accepted** is in force. **Proposed** awaits the owner's decision
and reason. **Rejected** is refused. **Superseded** is replaced by a later
record.

## Index

| ADR | Subject | Area | Status |
|---|---|---|---|
| [0001](ADR-0001-describe-concepts-with-wikidata.md) | Describe concepts with Wikidata | spec | Accepted |
| [0002](ADR-0002-skill-level-scale.md) | Skill level scale | spec | Accepted |
| [0003](ADR-0003-professional-skills-referential.md) | Professional skills referential | spec | Accepted |
| [0004](ADR-0004-trust-and-progress-out-of-scope.md) | Trust and progress are out of scope | spec | Accepted |
| [0005](ADR-0005-scope-assessment-method.md) | Scope is skill curriculum recording | spec | Accepted |
| [0006](ADR-0006-model-agnostic-of-organisation.md) | The model is agnostic of the human organisation | spec | Accepted |
| [0007](ADR-0007-person-decides-exposed-views.md) | The person decides what is exposed | spec | Accepted |
| [0008](ADR-0008-normalisation.md) | Normalisation of the data model | spec | Accepted |
| [0009](ADR-0009-track-skills-not-assessments.md) | Track skills, not assessments | spec | Accepted |
| [0010](ADR-0010-person-identifier.md) | Person identifier | spec | Accepted |
| [0011](ADR-0011-view-freshness.md) | View freshness | spec | Accepted |
| [0012](ADR-0012-http-api.md) | HTTP API | spec | Accepted |
| [0013](ADR-0013-access-control.md) | Access control | backend | Accepted |
| [0014](ADR-0014-language.md) | Language | spec | Accepted |
| [0015](ADR-0015-api-maturity-richardson-level-3.md) | API maturity, Richardson level 3 | spec | Accepted |
| [0016](ADR-0016-gui-in-the-binary.md) | GUI in the main binary | frontend | Accepted |
| [0017](ADR-0017-where-a-feature-belongs.md) | Where a feature belongs: core, adapter or external system | spec | Accepted (restored by ADR-0038) |
| [0018](ADR-0018-concepts-missing-from-wikidata.md) | Concepts missing from Wikidata | spec | Accepted |
| [0019](ADR-0019-internationalisation.md) | Internationalisation of UI and command line messages | libraries | Accepted |
| [0020](ADR-0020-target-platforms.md) | Target platforms | project | Accepted |
| [0021](ADR-0021-frontend-framework.md) | Frontend framework of the web UI | frontend | Rejected by ADR-0041 |
| [0022](ADR-0022-store-engine.md) | Store engine | backend | Rejected by ADR-0045 |
| [0023](ADR-0023-http-stack.md) | HTTP stack | backend | Accepted |
| [0024](ADR-0024-specification-source-of-truth.md) | The specification is the source of truth | spec | Accepted |
| [0025](ADR-0025-licences.md) | Licences | project | Accepted |
| [0026](ADR-0026-git-workflow.md) | Git workflow | project | Accepted |
| [0027](ADR-0027-accessibility-standard.md) | Accessibility standard | frontend | Accepted |
| [0029](ADR-0029-go-toolchain-and-store-dependencies.md) | Go toolchain and store dependencies | backend | Accepted (amended by ADR-0045) |
| [0034](ADR-0034-po-library.md) | Go library for PO files | libraries | Accepted |
| [0035](ADR-0035-preferences-store.md) | Preferences store | backend | Accepted (amended by ADR-0045) |
| [0038](ADR-0038-core-pivot.md) | Core pivot: generative AI at the user level, search through embeddings | spec | Accepted |
| [0039](ADR-0039-data-grids.md) | Data grids in the web UI | frontend | Rejected by ADR-0041 |
| [0040](ADR-0040-wikidata-labels-table.md) | Labels of Wikidata items | backend | Accepted |
| [0041](ADR-0041-web-ui-stack.md) | Web UI stack | frontend | Accepted |
| [0042](ADR-0042-delivery-of-the-web-ui-build.md) | Delivery of the web UI build | project | Accepted |
| [0043](ADR-0043-first-use-and-owner-password.md) | First use and the owner password | backend | Accepted |
| [0044](ADR-0044-key-management-for-encrypted-stores.md) | Key management for encrypted stores | backend | Accepted |
| [0045](ADR-0045-embedded-store-and-encryption.md) | Embedded store and encryption | backend | Accepted; replaces ADR-0022 |
| [0046](ADR-0046-unstemmed-prefix-index.md) | Unstemmed prefix index for ESCO search | backend | Accepted |
| [0047](ADR-0047-data-folder-and-uninstall.md) | A data folder by default, and uninstall | backend | Accepted |
| [0048](ADR-0048-public-documents-cors.md) | Cross-origin reads of the public documents | backend | Accepted |
| [0049](ADR-0049-portable-single-binary.md) | One portable binary | backend | Accepted (amended 2026-11-22) |
| [0050](ADR-0050-persisted-access-requests.md) | Persisting access requests | backend | Accepted |
| [0051](ADR-0051-grantee-entry-and-search-permissions.md) | What a grantee sees on the entry, and the reference searches | backend | Accepted |
| [0052](ADR-0052-release-pipeline.md) | Version, tag, contract and release on GitHub | project | Accepted |

## Superseded

Seven records are in [`reversed/`](reversed/): ADR-0028, ADR-0030, ADR-0031,
ADR-0032, ADR-0033, ADR-0036 and ADR-0037. All are superseded by ADR-0038.

ADR-0017 was reversed by ADR-0028 and restored by ADR-0038. It is live again.

## Amendments

An accepted record may gain a dated amendment line. It points to the decision
that changed it, usually the specification. The record is not rewritten.

- ADR-0010, ADR-0013, ADR-0018, ADR-0024: the specification moved to per-grant
  identity, write grants, and mutable facts.
- ADR-0011: freshness is carried by HTTP entity tags.
- ADR-0016: the UI stack is ADR-0041, not ADR-0021.
- ADR-0026: main is not pull-request only.
- ADR-0025: client libraries are MIT; the licence list is the record.
- ADR-0003, ADR-0016, ADR-0020, ADR-0042, ADR-0047: the portable single
  binary embeds the UI and ESCO, with its licence, and fixes the port
  (ADR-0049).
- ADR-0049: the UI is the default command; `settings.json` carries the data
  folder and the port (amendment 2026-11-22).
