# ADR-0039: Data grids in the web UI

- Status: Rejected by ADR-0041 (2026-11-12)
- Date: 2026-11-07
- Drafted by: agent (Claude Code, claude-opus-5-5); decision and reason by owner

## Context

Screens are HTML rendered by the server, with HTMX to render parts of pages and send forms (ADR-0021).

Most of the web UI is the upkeep of lists: facts by status, grouped, filtered, searched, shown as cards or as a table (design guide). Sorting, filtering and grouping must be fast. With HTMX alone, each of them is a round trip to the server, and the state of the list (filters, sort, grouping, mode) lives in the URL or on the server. On the hosted service (APR-0005), network latency shows on every change.

A person's record holds tens to a few hundred facts, not millions. Not verified on real records.

Constraints:

- No JavaScript build in CI; files embedded in the binary (ADR-0016, ADR-0020).
- WCAG 2.2 AA (ADR-0027): a table readable by a screen reader, sortable from the keyboard, with announced results.
- Messages and sorting in the owner's language (ADR-0019).
- Dependencies compatible with AGPL-3.0 (ADR-0025).
- The server stays the authority: every change goes through the core.

## Options

| Option | Issues | Impacts |
|---|---|---|
| A. Hand-written script that enhances the server's table | Sorting, filtering, grouping and ARIA all written and tested by us | No dependency; most code to keep |
| B. Alpine.js on the server's table | Binds state to the DOM; the grid behaviour is still ours | One small dependency (MIT) |
| C. Lit web component, e.g. `<data-grid>`, around the server's table | Shadow DOM breaks ARIA references across its boundary: render in the light DOM | One small dependency (BSD-3-Clause); a reusable component, which the cards view can share |
| D. Grid library: Tabulator, Grid.js, AG Grid Community | The library owns the DOM and its look; accessibility varies by library | Medium to heavy dependency (MIT); features ready-made; hard to fit the art direction |

## Recommendation

A, or C if the cards view shares the same state.

## Decision

C: a Lit web component for data grids. Other screens stay bare HTML with HTMX.

## Reason

Lightweight, fits the local boundary, works with HTMX, allows good accessibility.

## Consequences

- The server renders a plain `<table>`, with `<caption>` and `<th scope>`, and the forms and links of each row. It is readable and usable without the script.
- The component keeps the view state in the browser: rows, sort, filters, grouping, cards or table. It renders in the light DOM.
- It reads its rows from the server's table, or from a `<script type="application/json">` block in the same page; it calls no JSON endpoint. `/ui` remains the only adapter the web UI uses.
- Changes go through HTMX forms to the core. Within the component:
  - re-sorting moves the existing row nodes (Lit `repeat` with keys), so HTMX bindings and focus are kept;
  - rows it creates are processed by HTMX (`htmx.process`);
  - a row swapped by HTMX is picked up, and the sort and filters apply to it.
- Accessibility: sort buttons in the headers with `aria-sort`; an `aria-live` region announces the row count after a filter. No `role="grid"` unless cells become editable in place.
- Text sorted with `Intl.Collator` in the owner's language; partial dates compared as in the specification, Section 4.5.
- Lit is vendored as a single ES module file, embedded in the binary: no package manager or bundler in CI. Its licence is checked with the other dependencies.
- ADR-0021 stands for every screen other than data grids.

Not verified: the size of the Lit bundle; whether Lit publishes a single-file build to vendor, or one must be built once and committed.

## References

- [ADR-0016: GUI in the main binary](ADR-0016-gui-in-the-binary.md)
- [ADR-0019: Internationalisation](ADR-0019-internationalisation.md)
- [ADR-0020: Target platforms](ADR-0020-target-platforms.md)
- [ADR-0021: Frontend framework of the web UI](ADR-0021-frontend-framework.md)
- [ADR-0025: Licences](ADR-0025-licences.md)
- [ADR-0027: Accessibility standard](ADR-0027-accessibility-standard.md)
- [Design guide](../design/guide.md)
- Lit 3.3.3, BSD-3-Clause: <https://lit.dev>
- WAI-ARIA Authoring Practices, sortable table: <https://www.w3.org/WAI/ARIA/apg/patterns/table/examples/sortable-table/>
