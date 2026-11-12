# ADR-0042: Delivery of the web UI build

- Status: Accepted
- Date: 2026-11-12
- Drafted by: agent (OpenCode, DeepSeek V4.1 Flash Free); decision and reason by owner

## Context

ADR-0016 puts the web UI in the server binary. ADR-0020 targets Windows, macOS
and Linux with full builds on release. The UI is a Vue application (ADR-0041),
so it needs a Node build before the server binary can embed it.

The candidate waits in a stash in the frontend worktree: a Docker Node stage
builds the app, and the Go binary embeds `dist`. The owner doubts that way. He
did not yet name the defect.

## Options

| Option | Issues | Impacts |
|---|---|---|
| A. Node stage in the server image, `go:embed dist` | Node toolchain and npm cache in every server build; supply chain in the release image | One artifact. The binary carries the UI. Slow builds. |
| B. Build `dist` in CI, embed the artifact | Two steps; the artifact must match the Go source; release needs the artifact | One artifact. No Node in the server image. Reproducible. |
| C. Server image carries `dist`, served from disk | Two paths in the image; config for the directory; no embed | UI changes need no Go rebuild. Still one image. Not a single binary. |
| D. Separate frontend container or static host | Two services; proxy, CORS, versions | Independent deploy. Breaks the single-binary promise (ADR-0016). |
| E. Dev server locally, embed on release | Two modes to keep | Fast local loop. The release is A or B. |

## Recommendation

B. The defect is Node in the server image. Build the UI outside the image.

## Decision

Build the Vue app outside the server image and embed the built `dist` in the Go
binary. The server image contains no Node.

## Reason

I don't want node in the image. that sucks.

## Next steps

The release build produces `dist` first, then builds the Go binary with it. The
delivery stash is reworked to drop the Node stage from the server Dockerfile.
