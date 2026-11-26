# ADR-0052: Version, tag, contract and release on GitHub

- Status: Accepted
- Date: 2026-11-26
- Drafted by: agent (OpenCode, DeepSeek V4.1 Flash 1017); decision and reason by owner

## Context

`tabellion-core` has a CI workflow and a portable binary. The owner wants
semantic versioning from conventional commits, a new tag from a successful
`main` run, a release built from that tag, and the OpenAPI contract copied from
`tabellion-specs` at release time. The ESCO database comes from the separate
`tabellionhq/tabellion-esco` project as `esco.tar.gz`.

The release needs a version and a tag before it can build the tag's artifact.
The tag must be created after the `main` tests pass; the GitHub release must be
created only after every test and the artifact are done.

## Options

| Option | Issues | Impacts |
|---|---|---|
| A. semantic-release in the successful `main` run; a downstream release job builds the tag | The release runs in the same workflow run; a failure makes that run red. A reusable release workflow allows a rerun on the tag. | No PAT; the tag is a real Git tag; the release is built from it. |
| B. semantic-release tags with a PAT and a separate `on: push: tags` workflow builds | The tag push must use a PAT or App token; `GITHUB_TOKEN` tag pushes start no workflow. A long-lived token with `contents: write` is needed. | Separate, rerunnable release runs; more secret and branch-protection management. |
| C. release-please or a hand-written Go bump tool | Either a release PR (not release-on-merge) or a new tool to maintain. | Different workflow; not the owner's chosen tool. |
| D. Publish the GitHub release at tag time, or after the tests and artifact | A release at tag time is visible without binaries; an early failure leaves an empty release. | The release after the artifact has no empty window; a failed build leaves a tag and can be rerun. |

## Decision

A, with D's second half: **same run**, **release after all tests and the
artifact**. The `main` workflow has `check` → `tag` → `release`. The `tag` job
runs semantic-release, copies the contract from the pinned `tabellion-specs`
checkout, commits it with DCO sign-off, and creates the tag. The `release` job
is a reusable workflow called after the tag; it checks out the tag, downloads
`esco.tar.gz` from `tabellionhq/tabellion-esco`, verifies and records its
SHA-256, runs all tests, builds the linux/amd64 portable binary and image,
uploads the assets, and only then creates the GitHub release with the
CHANGELOG section. The release can be rerun by `workflow_dispatch` with the tag.

## Reason

The owner's words, 2026-11-26: "A1. ok B. release when all tests are done and
when artifact is done." The owner earlier: "spec to core is right. semantic
release is right. the release is built on a new tag. A new tag is created on a
new successful main push." The core repository is
`github.com/tabellionhq/tabellion-core`; the ESCO asset is `esco.tar.gz`.

## Consequences

- No PAT is needed for the tag trigger; the tag job uses `GITHUB_TOKEN`.
- The GitHub release appears only after the tests and the artifact; the tag
  exists earlier, so a failed build leaves a tag to rerun.
- The release job runs inside the `main` workflow; its failure is visible on the
  run that produced the tag. The reusable release workflow can be dispatched
  with the tag.
- The release records the ESCO release and its SHA-256; for now only linux/amd64.
- The contract is copied from `tabellion-specs` at the commit in `api/SOURCE`;
  the release tag carries the copy and the release uploads the YAML and JSON.
- semantic-release and its plugins are a new release dependency.

## References

- ADR-0024: the specification is the source of truth
- ADR-0025: the Developer Certificate of Origin
- ADR-0026: GitHub flow, conventional commits, semantic versioning
- ADR-0049: the portable binary and the ESCO artifact
