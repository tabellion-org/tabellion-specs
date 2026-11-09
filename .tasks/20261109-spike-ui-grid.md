# Task: Spike of the data view with HTMX and Lit

- Date: 2026-11-09
- Model: Claude Opus 5.5 (claude-opus-5-5)
- Tool: Claude Code
- Status: Closed (dead end; findings kept)
- Asked by: owner
- Code: `~/code/tabellion-core`, branch `spike/ui-grid`, worktree `~/code/tabellion-spikes/ui-grid`, from `6b0fdf3`, committed as `feb7c70`. The spike lives in `spike/` and `internal/spikeui/`, plus edits to `internal/http/handler.go` and `internal/http/server.go`.
- Source: mockups `Tabelio-UI-2-tables.png` and `Tabelio-UI-3-Home.png`; ADR-0039 (Lit data grid); the owner's CV data, read at run time only.

## Goal

Render the owner's record as a data view (cards and table, search, group, filter, tabs by status), served by the existing server, with HTMX screens and a Lit data grid (ADR-0039).

## Rounds

1. Lit renders rows itself; it could not adopt the server's rows.
2. The server owns the rows; Lit renders the controls only.
3. Tab reaches each item; A accept, R reject, E edit on the focused item.
3b. Edit covers every field of a fact.

Notes per round: `spike/NOTES.md`; design: `spike/DESIGN.md`; brief: `spike/BRIEF.md`.

## Results

Worked:

- 340 practices; sort 3-18 ms in round 2, 46-72 ms in round 3; layout shift 0; axe 0 violations.
- Accessibility pattern: native links and buttons, no ARIA grid; single-key shortcuts only on a focused item (WCAG 2.1.4); focus kept after each swap; row and card updated together.
- The data view design derived from the mockups (`spike/DESIGN.md`).

Did not work:

- Lit is not a table library: about 780 lines of sort, filter and group were hand-written. This was the point the owner wanted to avoid.
- Page of 1.2 MB in round 3, rows and cards rendered twice.
- The client script grew into a tangle: crawling, N+1 requests, a label cache, duplicated display logic in Go and JS.
- Form posts from a page with Referrer-Policy `no-referrer` carry `Origin: null`; the spike added a CSRF exemption for `/spike/` in `handler.go`. This is a security change made without an ADR; it must not reach main.

Found in the core, independent of the stack:

- `Practice.Validate` does not refuse a `to` before `from` (RFC 4.1; see `.tasks/20261106-realign-binding-and-server.md`).
- 216 of 340 practices cannot be accepted without a `from` date.
- Skill and concept labels are not served.

## Outcome

- ADR-0039 recommended Lit against the goal; its status needs the owner's decision (superseded or withdrawn).
- Next: a JS client of the API (MIT), then the UI stack decision (ready-made data table first).
- The spike code is not reused. The worktree and branch stay as they are.
