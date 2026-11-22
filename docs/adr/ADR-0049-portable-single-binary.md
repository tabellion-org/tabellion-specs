# ADR-0049: One portable binary

- Status: Accepted
- Date: 2026-11-22
- Amended: 2026-11-22 (the owner removed the `ui` subcommand; the UI is the default; the data folder and port come from a static settings file)
- Drafted by: agent (OpenCode, DeepSeek V4.1 Flash 1017)

## Context

The owner's first real install is one binary at `/usr/local/bin/tabellion`.
Running it alone in a plain container showed three gaps: `/ui/` is 404 because
the UI is not in the binary (ADR-0016/ADR-0042), the ESCO searches return an
empty list because `reference.db` is not there, and the default command picks
a random port so a bookmark and its session cookie break.

Measured on `bin/tabellion` of `f30a534`: the binary is static, SQLite is pure
Go, and nothing else is needed to run it. The UI build is 364 KB, the binary
17 MB, the full ESCO database 29.9 MB, 11.3 MB with gzip -9.

The goal: one file, copied anywhere, that works: no `--ui-dir`, no database
file, no separate install. Pre-release; no `!`, no version migration.

This amends ADR-0016 (the GUI is actually in the binary), ADR-0003 (ESCO is
embedded, with its licence), ADR-0042 (the UI build feeds an embedding
package), ADR-0020 (which targets are published) and ADR-0047 (the reference
database of the default data folder).

## Amendment (owner, 2026-11-22)

The owner: "i don't want 'ui', it's the default." The `ui` subcommand is
therefore removed. Running `tabellion` with no subcommand opens the UI;
`tabellion serve` stays the headless server. The data folder and the port come
from a static settings file, not from a command name. This amendment removes
the old `tabellion ui` subcommand; the text below is updated.

The static settings file is `settings.json` in the platform configuration
folder (`$XDG_CONFIG_HOME/tabellion/settings.json` on Linux,
`%APPDATA%\tabellion\settings.json` on Windows,
`~/Library/Application Support/tabellion/settings.json` on macOS). It holds
`data_dir` and `port`. The server reads it at start and never writes it; an
absent file or key uses the existing defaults (ADR-0047 for the data folder;
8080 for the port). `--data-dir` and `--listen` stay as development
overrides.

## Options

### The web UI

| Option | Issues | Impacts |
|---|---|---|
| A: the build writes the UI into an embedding package; `go:embed` serves it; `--ui-dir` overrides | The embedding package must hold files at compile time; a development build needs a placeholder or `--ui-dir` | A bare binary serves `/ui/`; no separate `dist` |
| B: keep the UI on disk with `--ui-dir` | The link leads nowhere without the folder | Not portable; ADR-0016 not met |
| C: no UI in the binary; an external web server | Two artifacts and a URL to configure | Breaks the one-file promise |

### The ESCO database

| Option | Issues | Impacts |
|---|---|---|
| A: a release build embeds the gzip and extracts it on first use | The release needs the 29.9 MB file; the binary grows by about 11.3 MB (about 29 MB); a version stamp and a forced refresh are needed | One file; searches work at first start; no network |
| B: ship `reference.db` next to the binary | Two files; the extract/refresh logic moves to packaging | Not portable |
| C: fetch the ESCO pages at first start | About 50 minutes and network at first use | Not portable; a bad first experience |

### A development build

| Option | Issues | Impacts |
|---|---|---|
| A: no embedded database; searches answer 503 with "no reference database is loaded" | A developer needs `--reference` or `reference fetch` | The failure is visible, not an empty list |
| B: embed the fixture database in every build | The fixture is not the real ESCO set; the release and development behave differently | Searches return partial results without saying so |

### The stable port

| Option | Issues | Impacts |
|---|---|---|
| A: `127.0.0.1:8080` (or the `port` in `settings.json`) for the default UI, failing when the port is taken | 8080 is a common port; the message must give the way out | The bookmark and the session cookie survive a restart |
| B: keep `127.0.0.1:0` (a free port) | The URL changes at every start; the bookmark and the cookie do not survive | No stable session |
| C: a fixed port other than 8080 | Any fixed port can be taken; the number is arbitrary | Same as A with another number |

### The release targets

| Option | Issues | Impacts |
|---|---|---|
| A: linux/amd64 first; add linux/arm64, darwin/arm64 and windows/amd64 when tested | Four builds; Windows has no real file lock (`datadir_other.go`), so the warning must be explicit | Publish only the targets the acceptance test covers |
| B: every GOOS/GOARCH pair | Untested binaries look supported | Broken downloads |
| C: linux/amd64 only | The owner's machine works; other users wait | Smallest first step |

### The ESCO acknowledgement

| Option | Issues | Impacts |
|---|---|---|
| A: `tabellion version` prints it; `GET /server` states a `licences` member (name, source, notice) and the UI About page shows it | A contract change; the text is short | The binary and the page carry the acknowledgement the licence requires |
| B: the version command alone | The About page needs the words a second time, in the UI | Two copies to keep in step |
| C: the UI carries the notice; the server does not state it | The server has no way to tell a client what data it ships | The orchestrator cannot show it from the server |

## Recommendation

A for the UI, A for the database, A for the development build, A for the port
(8080), A for the targets (linux/amd64 first, then linux/arm64, darwin/arm64,
windows/amd64 as each passes the acceptance test), and A for the licence.

Concretely:

- The default command is the UI; there is no `ui` subcommand. The static
  settings file sets `data_dir` and `port`; absent keys use the existing
  defaults; `--data-dir` and `--listen` override them for development.
- `make portable` builds the UI, compresses `esco-full/reference.db`
  (or `ESCO_DB=...`) into the embedding packages with the `portable` build tag,
  and builds the static binary with `CGO_ENABLED=0`. A plain `go build` has no
  UI and no database and says so. `--ui-dir` still wins.
- The embedding packages are compiled only with `-tags portable`; the
  development build does not need the UI build or the database file.
- The embedded database is extracted to `DATA_DIR/reference.db` only when that
  file is absent and `--reference` is not given: a temporary file, a size or
  checksum check, a rename; never an overwrite. `tabellion reference extract
  [--force]` is the refresh path. A newer binary with an older on-disk database
  prints the version stamp and the refresh command; it does not replace it.
- `tabellion reference fetch` stays for a fresh fetch. A development build with
  no database answers 503 "no reference database is loaded, use --reference or
  reference fetch", not an empty list.
- `tabellion version` prints the ESCO notice; `GET /server` states `licences`;
  the UI reads it for the About page and the footer.
- The acceptance test is a plain Docker container, a non-root user, only the
  binary at `/usr/local/bin/tabellion`: `tabellion --no-open` prints a link
  whose `/ui/` serves; a search for "soft" finds ESCO skills; the first save
  asks for a password; a restart asks to unlock.

## Build process

One source, two profiles. The code is the same; only the asset packages and
the `portable` build tag differ.

| Profile | Command | Tags | Assets | What it is for |
|---|---|---|---|---|
| development | `make build`, `go build` | none | none; `--ui-dir`, `--reference` or `reference fetch` | fast local loop, unit tests, `make run` |
| portable | `make portable` | `portable` | UI `dist` and `reference.db.gz` | the one-file release, the image, the acceptance test |

### The asset packages

- `internal/http/webui`: with `!portable` the embedded file system is nil; with
  `portable` `//go:embed dist` serves the built UI. `--ui-dir` overrides both.
- `internal/assets/esco`: with `!portable` the gzip is nil; with `portable`
  `//go:embed reference.db.gz` carries the database.
- `make portable` prepares both directories, then fails before the Go build if
  either input is missing. A development `go build` never looks for them.

### Local development

- `make run` stays as today: it builds `web-ui/app/dist` (Node in Docker) and
  passes `--ui-dir`; the database comes from `esco-full/reference.db`, the
  fixture or `reference fetch`.
- `make build` builds the development binary; `tabellion --ui-dir ...` is
  the local loop. A bare `tabellion` with no embedded UI says so and prints
  no dead link.
- `make portable ESCO_DB=esco-full/reference.db` and `make portable-e2e` test
  the release path locally.

### Remote CI

- The existing check job stays development: generate, diff, lint, test,
  `make build`, `make e2e`. It needs no UI embedding and no database.
- A portable job runs on main and release tags:
  1. Download the separate ESCO database build artifact (for example
     `esco-reference.db.gz` with a `SHA256SUMS` file), keyed by its SHA-256;
     fail if it is absent. Never substitute the fixture.
  2. Build the UI with the pinned Node image and `npm ci`.
  3. Run `make portable` for the matrix: linux/amd64 first; then linux/arm64,
     darwin/arm64, windows/amd64 as each passes the acceptance test.
  4. Run `make portable-e2e` on the linux/amd64 binary: a plain container, a
     non-root user, only the binary; the UI link, the search, the save, the
     restart.
  5. Upload the binaries and a `SHA256SUMS` file.
- `make image` consumes the portable linux binary; the Dockerfile copies it
  into the scratch image. Node and the database file never enter the image.

### Inputs and provenance

- UI: `package-lock.json` and the pinned `NODE_IMAGE`; `npm ci`; the `dist`
  directory. Node runs in the build, never in the release image.
- ESCO database: `ESCO_DB` (default `esco-full/reference.db`) and
  `ESCO_SHA256` (pinned). The build refuses a missing file or a mismatch. The
  database carries `built_at`, `source` and `licence` in its `meta` table; the
  binary states the embedded `built_at` and the licence.
- Version: `VERSION` from `git describe --tags --always --dirty`; CI passes the
  tag; the E2E asserts the binary's `version`.
- Reproducible flags: pinned images, `npm ci`, `-trimpath`,
  `-buildvcs=false`, `CGO_ENABLED=0`, `gzip -n`; the release writes
  `SHA256SUMS`.

### The same target locally and in CI

`make portable` and `make portable-e2e` are not CI-only. Local and CI run the
same targets and the same acceptance test; only the input paths and `VERSION`
differ. A local developer proves the release with the same commands the CI
runs.

## Decision

A for every choice: the `ui` subcommand is removed and the default command is
the UI; the UI is embedded; the ESCO database is embedded as a gzip and
extracted on first use; a development build embeds none and answers
503; the default command reads `settings.json` for the data folder and uses
`127.0.0.1:8080` or its `port`; linux/amd64 is first, then
linux/arm64, darwin/arm64 and windows/amd64 as each passes acceptance; and the
licence is stated by `tabellion version` and `GET /server`. The CI ESCO
database is a separate, checksummed build artifact; the portable job consumes
that artifact.

## Reason

The owner's words, 2026-11-22: "A for all. CI db artifact to be provided as a
different build artifact." The owner, same day, on the command: "i don't want
'ui', it's the default."

## Next steps

- Owner decides, then the UI embedding package, the database embedding and
  extraction, the stable port, the release targets and the licence member.
- Build input: the owner's `esco-full/reference.db` by hand for now; a cached
  CI artifact later. The 50-minute fetch is not part of a build.
- Say which earlier ADRs the accepted decision amends; update their amendment
  lines and the index.
- Remove the `ui` subcommand and make the UI the default command; add
  `settings.json`; update the README, the Makefile, the tests and the portable
  acceptance test.
