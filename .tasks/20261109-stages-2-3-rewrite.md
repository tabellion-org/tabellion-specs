# Task: Stages 2 and 3, choice of the JS library and the data grid, then rewrite of the server and the web interface

- Date: 2026-11-09
- Model: Claude Sonnet 5.5 (claude-sonnet-5-5)
- Tool: Claude Code
- Status: Open, sprint 5 (Write page) remains
- Asked by: owner
- Needs: sprints and a blackboard

## Scope

- Stage 2.a: study the data grid for Vue (search, filter, group). One analyst; the owner decides from the output.
- Stage 2.b: write the JS client of the API (tabellion-js), semi-automatic (analysis in the stage 1 output).
- Stage 3.a: write the back: one agent rewrites the Go server (`tabellion-core`) from the RFC, then the contract (`api/openapi.yaml`, `api/contexts/curriculum.jsonld`).
- Stage 3.b: write the front: one agent writes the web interface in `tabellion-core/web-ui/app/`, with the library of 2.b in `web-ui/lib/`.
- Stage 3 runs in sprints with the blackboard. Sprint 1 is the setup; more sprints follow.
- Sprints after the setup (owner, 2026-11-09): sprint 2, the home page and a basic API connection; sprint 3, import the test data programmatically and show the list; sprint 4, edit various resources with forms.
- Not in stages 2 and 3: search without embeddings ([task](20261109-search-without-embeddings.md)).

## Owner's inputs

- UI stack, replacing ADR-0039 (a Lit data grid, a dead end per the closed spike [task](20261109-spike-ui-grid.md)): data binding (the interface nodes follow the data: refreshed data updates them in real time, as in Angular or Ember), VueJS and a data grid library "look promising".
- State store: Pinia.
- Data grid: TanStack Table v9 (`@tanstack/vue-table`, MIT), chosen from the grid study. It holds search, filter, sort, grouping and the row model for cards and table; the markup, ARIA, live region and focus return are ours.
- Build and delivery (ADR-0042): the fat Go binary and a distroless single-file image; no Node in the image. The web UI is built outside the image (`make run` uses npm in Docker when available, a plain target otherwise) and embedded; the release is the binary with the assets.
- The JS client is semi-automatic: generated types and calls, a hand-written hypermedia layer (analysis in the stage 1 output).
- Client libraries are never copyleft.

## Steps

- [x] Blackboard: folders `backend` and `frontend` added to `~/code/tabellion-blackboard`; `orchestrator` is kept.
- [x] `tabellion-core/web-ui/` created (`lib/` for tabellion-js, `app/` for the front).
- [x] 2.a: brief of the grid analyst approved by the owner.
- [x] 2.a: grid study run; owner chose TanStack Table v9 and the Docker multi-stage build.
- [x] 2.b: library written and committed (`a4fc648`) on branch `agent/web-lib` of `tabellion-core`, worktree `tabellion-core-wt/web-lib`.
- [x] UI stack recorded: ADR-0041 (Vue 3.5, Pinia, TanStack Table v9); ADR-0039 and ADR-0021 rejected.
- [x] 3: sprints defined; sprint 1 is the setup. Sprints 1 to 4 ran; sprint 5 is the Write page.
- [x] 3.a and 3.b: brief of each agent handed to the owner before it runs (sprints 1 to 4; the sprint 5 brief is still to write).
- [x] 3.a: server rewrite, including the open server items of [realign task](20261106-realign-binding-and-server.md).
- [ ] 3.b: the front; sprint 5 (Write page) is still text with no control.
- [x] Old `ui/` and its `/ui` mount removed from main (the old UI is kept on branch `spike/ui-adminlte`).

## Owner's decisions, 2026-11-10 (frontend sprint 1 triage)

- Sprint 2 home page: start from the PNG drafts (`Tabelio-UI-3-Home.png`, `Tabelio-UI-2-tables.png`); owner reviews in a browser before the next sprint.
- MPL-2.0 dev tools accepted: `axe-core`, `lightningcss` and its two platform binaries.
- Dev dependencies accepted: `vite`, `@vitejs/plugin-vue`, `vue-tsc`, `typescript`, `@types/node`, `axe-core`; `vue-router` with hash routing.
- Credential: ADR-0043 (first use, RAM until the owner password exists) and ADR-0044 (envelope encryption, key providers).
- Live-region wording: the agent drafts, the owner approves.
- Counts computed in the client up to about 1,000 facts.
- Component tests: no deferral, TDD always; tool to choose.
- UI stack ADR (supersedes 0039, 0021): ADR-0041, accepted.
- Open: action names (ADR-0019 translates them; the library keys on them).
