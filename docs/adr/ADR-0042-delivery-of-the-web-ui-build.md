# ADR-0042: Delivery of the web UI build

- Status: Accepted
- Date: 2026-11-12
- Drafted by: agent (OpenCode, DeepSeek V4.1 Flash Free); decision and reason by owner

> Amendment 2026-11-22: the UI build feeds the embedding package of the
> portable binary (ADR-0049).

## Context

ADR-0016 puts the web UI in the server binary. ADR-0020 targets Windows, macOS
and Linux with full builds on release. The UI is a Vue application (ADR-0041),
so it needs a Node build before the server binary can embed it.

The candidate waits in a stash in the frontend worktree: a Docker Node stage
builds the app, and the Go binary embeds `dist`.

Owner constraint, 2026-11-12: "I don't want node in the image. that sucks."
Option A is out.

## Options

| Option | Issues | Impacts |
|---|---|---|
| A. Node stage in the server image, `go:embed dist` | Node toolchain and npm cache in every server build; supply chain in the release image | One artifact. The binary carries the UI. Slow builds. |
| B. Build `dist` before the Go binary, embed the artifact | Two steps; the artifact must match the Go source; release needs the artifact | One artifact. No Node in the server image. Reproducible. |
| C. Server image carries `dist`, served from disk | Two paths in the image; config for the directory; no embed | UI changes need no Go rebuild. Still one image. Not a single binary. |
| D. Separate frontend container or static host | Two services; proxy, CORS, versions | Independent deploy. Breaks the single-binary promise (ADR-0016). |
| E. Dev server locally, embed on release | Two modes to keep | Fast local loop. The release is A or B. |

## Recommendation

B. A fat binary carries the UI (ADR-0016). Node runs in the build, never in the
release image.

## Decision

We deliver a fully built fat binary Go executable for users, as a download or as
a Docker image. Distroless Docker with a single file is the target. If we use
`make run`, it should opportunistically run npm in Docker, or at worst without
Docker as a specific make target.

## Reason

Users get one file. The local run uses Docker when it is there; the host needs
no Node.

## Next steps

The release builds `dist` before the Go binary. Node runs in a build step, not in
the final image. `make run` detects Docker and runs npm in a Node container; a
specific target covers hosts without Docker. The delivery stash is reworked under
this.
