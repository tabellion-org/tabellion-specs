# History

How the project reached its current form. Seven phases, from the first commit
(2026-10-14) to the server sprints (2026-11-11).

This file is the chronology. It settles nothing. Where it disagrees with the RFC,
an ADR or the OpenAPI contract, those win.

| # | Phase | Dates | Question asked | Ended with |
|---|---|---|---|---|
| 1 | Knowledge checks | 10-14 → 10-26 | Can a developer prove they understand code an agent merged? | A quiz format. Samples moved to another repo. |
| 2 | Skills record | 10-14 → 10-15 | How to record a skill? | ESCO skills, Wikidata concepts, levels 1–5. |
| 3 | Functional design | 10-15 → 10-22 | Who uses it, for what, with which data? | Personas, user stories, data model, RFC and contract drafts, licenses. |
| 4 | CV round trip | 10-22 → 10-31 | Import a CV, export one for an offer. | Screens and contracts, then deferred to a CV roadmap. |
| 5 | Plugins and AI pivot | 10-23 → 11-01 | Where does generative AI run? | No plugins. AI at the user level. Embeddings for search only. |
| 6 | Prototype and UI study | 11-01 → 11-09 | Does the design survive real use? | A core prototype. A rejected grid spike. A revised UI design. |
| 7 | Specification and server | 11-05 → now | Build it. | Sprints 1–4 in `tabellion-core`. |

## Phase 1: Knowledge checks

Dates: 2026-10-14 → 2026-10-26.
Task: `.tasks/20261014-poc-knowledge-validation.md`.

Question. A developer must explain code they merged from agent-written commits.
Can exercises be generated from those commits?

Produced. The quiz format: 1–2 code blocks of one commit, 3 questions easy to
hard, everything needed in the blocks. A first quiz against `pp_rust_tracer`.
The APR/ADR/AgDR review cycle (`docs/apr/`, `docs/adr/`, `docs/agdr/`).

Decisions. APR-0001 free and open. AgDR-0002 and AgDR-0003 withdrawn: storage
was not asked for. The review cycle of AgDRs by a second agent.

Ended. Closed 2026-10-26. The samples moved to their own repository (commit
`22a3d65`). Open items went to the design backlog.

May resurface. The README keeps knowledge checks as a potential use case. It is
not in the RFC.

## Phase 2: Skills record

Dates: 2026-10-14 → 2026-10-15. The same start as phase 1.
Task: `.tasks/20261014-poc-knowledge-validation.md`.

Question. What is a skill, and how is it identified?

Produced. `docs/research/skills-standards-benchmark.md`. The first data model.
The first personas.

Decisions.
- ADR-0001: a concept is a Wikidata item. A skill is an action on a concept in a
  context.
- ADR-0002: levels 1–5.
- ADR-0003: ESCO is the professional skills referential. Wikidata covers gaps.

Ended. The vocabulary never changed in substance. ESCO and Wikidata remain the
two references (ADR-0040 adds label storage).

May resurface. Nothing here is dormant.

## Phase 3: Functional design

Dates: 2026-10-15 → 2026-10-22.
Artifacts: `docs/design/personas.md`, `user-stories/`, `data-model.md`,
`functions.md`, `resources.md`, `adapters.md`, `data-first.md`; `docs/RFC.md`.

Question. Who uses the system, for which need, and with which data?

Produced. Personas Anne, Claude, Ismael, Michaela, Thomas. Use cases UC1–UC11.
User stories US-01–US-11. The data model and its functions. The HTTP resources.
The first OpenAPI draft (2026-10-21) and the RFC draft (2026-10-22). The name
Tabellion. `testdata/anne`.

Decisions. ADR-0004 trust out of scope. ADR-0005 assessment method out of scope.
ADR-0006 model agnostic of organisation. ADR-0007 the person decides what is
exposed. ADR-0008 normalisation. ADR-0009 track skills, not assessments.
ADR-0010 identifiers. ADR-0011 freshness. ADR-0012 HTTP. ADR-0013 access.
ADR-0014 language. ADR-0015 JSON-LD and level 3. ADR-0016 web UI in the binary.
ADR-0017 no plugins (reversed in phase 5). ADR-0018 composed concepts.
ADR-0019 PO files. ADR-0020 platforms. ADR-0021 HTMX. ADR-0022 SQLite.
ADR-0023 Go HTTP stack. ADR-0024 the specification is the source of truth.
ADR-0025 licences and DCO. ADR-0026 git workflow. ADR-0027 WCAG 2.2 AA.
APR-0002 simple adoption. APR-0003 defer to existing standards.

Ended. The design was complete enough to start the contract and the prototype.

May resurface. All user stories still stand (owner, 2026-11-01). The parts that
describe plugins and imports are stale, not wrong: the need stayed, the method
changed.

## Phase 4: CV round trip

Dates: 2026-10-22 → 2026-10-31.
Artifacts: `ROADMAP-CV.md`, `docs/history/design/cv-adapter.md`,
`cv-standards.md`, `screens/03-reading.md`, `screens/06-export.md`; US-01, US-08.

Question. Take an old CV in, and write a fresh one for a job offer.

Produced. The JSON Resume comparison. Six screens from the role-play of Anne
(10-22 → 10-28): home, import, reading, check, import epilogue, export. The
export model: who, what, look, file. Saved CVs, CV themes, drag-and-drop check
screen.

Decisions. The CV work moved to the `cv` plugin contracts. ADR-0035 preferences
store.

Ended. Deferred to the CV roadmap on 2026-10-28 (commit `271f336`). The core came
first.

May resurface. `ROADMAP-CV.md` is written for that. The import flow (US-01,
US-09) is closest: it is the first thing a new person does.

## Phase 5: Plugins and AI pivot

Dates: 2026-10-23 → 2026-11-01.
Artifacts: `docs/adr/reversed/` (8 ADRs), `docs/apr/APR-0007-ai-as-a-helper.md`,
`.tasks/20261101-pivot-core.md`, branch and tag `pre-pivot`.

Question. Where does generative AI run, and how do plugins host it?

Produced. A plugin architecture with services, HTTP binding, contracts, versions
and slow calls. A preferences store. Two ADRs on AI (ADR-0036, ADR-0037). A spike
on local inference. Then the pivot: ADR-0038.

The plugins question was decided twice. ADR-0017 said no plugins (10-19).
ADR-0028 reversed it to plugins as services (10-23). ADR-0038 removed plugins
again (11-01).

Decisions. ADR-0038: generative AI at the user level by clients and agents.
Embeddings are the only AI step in the system, for search. The core keeps
records, views, grants, preferences, consents and search.

Ended. The specification and contract were trimmed (commits `b85a18f`,
`8362087`, `61ceb6b`). Eight ADRs moved to `docs/adr/reversed/`.

Left unfinished. `.tasks/20261101-pivot-core.md` steps 5 and 6 are unchecked:
rewrite the design documents from the specification, and close or rewrite the
old tasks and roadmaps. This is the work that makes the tree look noisy today.

May resurface. Local embeddings for search. An external agent takes the place
the plugins were designed for.

## Phase 6: Prototype and UI study

Dates: 2026-11-01 → 2026-11-09.
Artifacts: `.tasks/20261101-prototype-core.md`,
`.tasks/20261104-design-study-ui.md`, `.tasks/20261109-spike-ui-grid.md`,
`docs/design/guide.md`.

Question. Does the design survive real records and real use?

Produced. `tabellion-core`: a prototype with agents on separate branches, then
the first sprints. A second design study of the web UI after the first UI proved
cluttered. A spike of a data view with HTMX and Lit on 340 practices.

Decisions. ADR-0039 data grids with Lit. The design guide: progressive
disclosure, fewer than five items, three affects (reassurance, understanding,
focus).

Ended. The grid spike was a dead end (2026-11-09): Lit is not a table library,
about 780 lines hand-written, a 1.2 MB page, duplicated rendering. The UI design
was revised. The web stack that replaces ADR-0021 (HTMX) and ADR-0039 (Lit) is
still owed by the owner.

May resurface. The spike's findings on accessibility and on server-owned rows are
kept in `tabellion-spikes/ui-grid`.

## Phase 7: Specification and server

Dates: 2026-11-05 → now.
Artifacts: `docs/RFC.md`, `api/openapi.yaml`, `api/contexts/curriculum.jsonld`,
`tabellion-core`.

Question. Build the core, in sprints, against the specification.

Produced. The contract realigned on the RFC: write grants, `author` as uuid,
date forms, problem details with rule and field. Sprints 1–4 in
`tabellion-core`: home, the list of practices with status tabs and review, the
Test and status pages, the Import page. ADR-0040 stores Wikidata labels.

Decisions. RFC wins over the contract. The contract wins over the code. Feature
sprints only. Bugs go to the ROADMAP item "Server bug fixes"
(commit `0eebd02`).

Ended. Ongoing.

May resurface. The Write page (sprint 5). The web stack ADR. Local access without
login.

## Where each kind of artifact comes from

| Artifact | Phases | State |
|---|---|---|
| `docs/RFC.md` | 2, 3, 5, 7 | Current. Wins over all. |
| `api/openapi.yaml` | 3, 5, 7 | Current. |
| `api/contexts/curriculum.jsonld` | 3, 5, 7 | Current. |
| `docs/apr/` | 1–7 | Current principles. |
| `docs/adr/` (32 files) | 2–7 | Records. Some superseded in place. |
| `docs/adr/reversed/` (8 files) | 5 | Superseded (ADR-0028, ADR-0038). Keep as record. |
| `docs/design/personas.md` | 2, 3 | Current. |
| `docs/design/user-stories/` | 3, 4 | Stories stand. Plugin and import wording stale. |
| `docs/design/data-model.md`, `functions.md`, `resources.md` | 3 | Core. Check against the RFC. |
| `docs/design/adapters.md` | 3, 5 | Partly stale: written around plugin ports. Check first. |
| `docs/history/design/` | 4 | Archived pre-pivot: MVP session, screens, CV contracts. |
| `docs/design/data-first.md` | 3 | Position and lineage. Current. |
| `docs/design/guide.md` | 6 | Current web UI design. |
| `docs/research/skills-standards-benchmark.md` | 1, 2 | Evidence for ADR-0001 and ADR-0003. |
| `.tasks/` | 1–7 | Work logs. Finished ones are history. |
| `spikes/sqlite/` | 3 | Evidence for ADR-0022. |
| `testdata/anne/` | 3 | Current test record. |

## Dormant, may resurface

- The CV round trip: import, filtered export, themes, saved CVs. `ROADMAP-CV.md`.
- Knowledge checks: a potential use case in the README, samples in their own repo.
- Import flow: US-01 and US-09, the first act of a new person.
- Local embeddings for search: ADR-0038 keeps them.
- Preferences and consents: ADR-0035, in the RFC.
- Saved CVs as a preference reference, not a document.
- The check screen and drag and drop: deferred with the CV work.
- Local access without login: an owner ADR still owed.

## Do not resurrect

- Plugins, tasks, plugin contracts, plugin resources: removed by ADR-0038.
  External agents take their place.
- Evidence of a level, and assessment methods: out of scope (ADR-0004, ADR-0005).
- Generative AI inside the binary: ADR-0038.
