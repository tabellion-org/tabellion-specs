# ADR-0041: Web UI stack

- Status: Accepted
- Date: 2026-11-12
- Drafted by: agent (OpenCode, DeepSeek V4.1 Flash Free); decision and reason by owner

## Context

The web UI is built with Vue 3.5, Pinia, TanStack Table v9, vue-router 4.6.4
with hash routing, Vite, and strict TypeScript. That is the code on the ground.

ADR-0021 chose HTMX with HTML rendered by the server. ADR-0039 chose a Lit data
grid. The grid spike of 2026-11-09 ended as a dead end: Lit is not a table
library, about 780 lines were hand-written, the page reached 1.2 MB, and rows
were rendered twice.

## Options

| Option | Issues | Impacts |
|---|---|---|
| A. Vue 3.5, as built | Node toolchain in the build; two languages; dependency updates | The shipped app. TanStack Table carries sort, filter, groups and status tabs. Strict TypeScript. |
| B. HTMX and server HTML (ADR-0021) | The table work is hand-written; each sort or filter is a round trip | Reverses the shipped app |
| C. Lit (ADR-0039) | The spike failed on the table work | Reverses the spike |
| D. React or Svelte | A rewrite with no proven gain | Cost only |

## Recommendation

A. It is the code that exists. It passes the browser and accessibility checks.
It carries the table.

## Decision

VueJS for the web UI, and TanStack for the data grid.

## Reason

HTMX didn't work for a data based app, and we don't want to rewrite a data grid
component. So VueJS is best for a light client side app and TanStack can be
plugged in.

## Next steps

ADR-0021 and ADR-0039 are Rejected. The delivery of the build is ADR-0042.
