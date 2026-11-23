# ADR-0047: A data folder by default, and uninstall

- Status: Accepted
- Date: 2026-11-20
- Drafted by: agent (OpenCode, DeepSeek V4.1 Flash 1017)

> Amendment 2026-11-20: Wikidata is on by default; `--wikidata-online=false`
> (or `WIKIDATA=0` in `make run`) opts out. This replaces the offline default
> in the Next steps. The owner's words: "wikidata should be default on".
>
> Amendment 2026-11-22: the UI is the default command; its data folder and port
> come from `settings.json` (ADR-0049).

## Context

`make run` with no `DATA_DIR` starts `tabellion ui --demo` with no data
directory. `CanSave` is false, the server never offers "Set the store
password", and the page shows no way to save. The owner ran that flow, added an
occupation and a practice, and found that the record could not be saved.

The owner decided on 2026-11-20:

> "No Datadir should not be the default. When running docker, generate a new
> volume. Otherwise attempt to create a home directory for the user. That
> means the CLI must gain an 'uninstall' action that purges databases."

> "No datadir should be a warning in the data footer."

The decisions below answer the review sheet. They touch the storage method,
the deployment and the purge of personal data, so they are an ADR, not an
AgDR. The contract member `Server.storage.canSave` is the last of them.

## Options

### Default data folder

| Option | Issues | Impacts |
|---|---|---|
| A: the system's data folder, and `/data` in a container | More paths by system and container; an unusable home directory needs a clear answer | One stable location per user; follows XDG on Linux; the Docker image's declared volume is used |
| B: `~/.tabellion` everywhere | Simple, but not the platform convention | A dot directory in every home, on every system |
| C: keep `--data-dir` mandatory | The owner's failure stays | No default; the record cannot be saved |

### A folder that cannot be used

| Option | Issues | Impacts |
|---|---|---|
| A: start in memory and warn, with `canSave: false` | The person can use the app, but the record is at risk; the footer must explain | No silent loss, but two rules |
| B: refuse to start | A broken home directory blocks the app | One rule; the message names the folder and the way out |

### RAM only

| Option | Issues | Impacts |
|---|---|---|
| A: `--memory`, or `--data-dir ""` | Go cannot tell an explicit empty flag from an unset one without `fs.Visit`; the same for `TABELLION_DATA_DIR`; one more mode | A second way to choose storage |
| B: a data folder on a RAM-backed filesystem | The person must give a path (`/dev/shm/tabellion`, a tmpfs mount, a RAM disk) | One rule; the folder can save, and is lost at reboot |

### A volatile folder

| Option | Issues | Impacts |
|---|---|---|
| A: detect it on Linux, say `volatile: true` | Linux only; mount-table or `statfs`; `ramfs` and tmpfs differ; the container's own root is another case | The footer warns that the record is lost at reboot |
| B: do not detect it | One less member | The tmpfs choice is invisible to the page |

### The Docker volume

| Option | Issues | Impacts |
|---|---|---|
| A: one named volume for `make run`, owned by the host user; the production image keeps its own volume for UID 65532 | `make run` needs a one-shot chown; two volumes, one per deployment | A fresh volume is writable; dev and production do not share ownership |
| B: run the dev container as root | Files become root-owned; the next run as the host user fails | Simple, unsafe |
| C: bind-mount a folder instead of a volume | The owner asked for a volume | No Docker volume; the host folder must exist |

### Uninstall and the derived ESCO database

| Option | Issues | Impacts |
|---|---|---|
| A: keep `reference.db` | It is not the person's data, and rebuilding it is expensive | An uninstall leaves derived data |
| B: remove everything in the folder | A custom folder may hold other files; the ESCO database is not personal data | The folder is empty; other files may be lost |
| C: remove `reference.db` by default, with `--keep-reference` | The opt-out must be named in the help and the dry-run | The volume is purged consistently |

### The contract

| Option | Issues | Impacts |
|---|---|---|
| A: `Server.storage.canSave`, required | The UI reads it instead of inferring from the actions | One contract member; old clients ignore it |
| B: keep the inference | The UI guesses; the no-folder case is already wrong | No contract change |

## Recommendation

A for the default folder, B for an unusable folder, B for RAM only, A for
volatile detection, A for the Docker volume ownership, C for uninstall, and A
for the contract.

## Decision

The owner's answers, 2026-11-20:

1. **Default data folder: A.** The system's data folder, and `/data` in a
   container.
2. **Docker, `make run`: A.** The named volume `tabellion-data`, created when
   missing and kept. The owner's earlier words: "reuse the same one. One named
   volume, created when it is missing and kept between starts. A new volume at
   each start is not wanted."
3. **RAM only: a data folder on a RAM-backed filesystem.** The owner asks:
   "wouldn't --data-dir tmpfs work? With a default mktemp -d and a ram mount?"
   Yes: on Linux `/dev/shm/tabellion` or any tmpfs mount; on macOS and Windows
   a folder on a RAM disk. There is no `--memory` flag and no `--data-dir ""`.
   Tests use a disk temporary folder; they need a folder, not RAM.
4. **A data folder that cannot be used: B.** Refuse to start. One rule for the
   default folder and for an explicit `--data-dir`. The message on stderr
   names the folder, the reason, and the way out (`--data-dir` or
   `TABELLION_DATA_DIR`). A hosted server keeps today's rule: it refuses
   without a folder.
5. **Volatile folder: A.** Detect it on Linux and say `volatile: true`;
   elsewhere omit the member. Reuse the mount-table read of `docker.go`. A
   tmpfs or ramfs data folder is volatile; the container's own root is not
   marked volatile, because it is lost with the container, not at reboot.
6. **`uninstall` and `reference.db`: C.** Remove the derived ESCO database by
   default. The opt-out is `--keep-reference`, named in the help and in the
   dry-run. `make uninstall` removes the volume, so the reference database goes
   with it.
7. **The contract says whether it can save: A.** `Server.storage.canSave`,
   required. The UI then drops its inference.

## Reason

The owner's words and the reasons he gives:

- "No Datadir should not be the default." A record that cannot be saved is the
  failure he found.
- The volume is reused: "A new volume at each start is not wanted."
- RAM only is a folder on a RAM-backed filesystem: "datadir can be tmpfs or
  something like that." One rule, and the folder can still save.
- A folder that cannot be used refuses to start: one rule, and the message
  names the folder, the reason and the way out.
- Volatile detection is cheap and sure on Linux, so the page can warn.
- `uninstall` removes the derived ESCO database by default, and the volume goes
  with it, consistently.
- `canSave` is required so the UI does not infer it from the actions.

## Next steps

- **Default folder.** `--data-dir` and `TABELLION_DATA_DIR` win. In a container,
  `/data`; detect Docker, Podman (`/run/.containerenv`) and Kubernetes
  (`KUBERNETES_SERVICE_HOST`), not only `/.dockerenv`. Elsewhere
  `$XDG_DATA_HOME/tabellion`, else `$HOME/.local/share/tabellion`; macOS
  `$HOME/Library/Application Support/tabellion`; Windows
  `%LOCALAPPDATA%\tabellion`; mode `0700`. Create it, or refuse with the folder,
  the reason and the way out. No memory fallback. Fix the E2E harness and the
  tests that assume no flag means memory: `e2e/harness_test.go` (`DataDir:
  "-"`, `HOME=os.TempDir()`), `e2e/sprint2_test.go`, `e2e/security_test.go`;
  give each its own temporary folder.
- **Docker volume.** `make run` creates the named volume `tabellion-data` when
  missing and keeps it. A fresh volume is root-owned, and `make run` runs as
  the host user in the Go image; chown it once with a one-shot root container
  before the server runs. The production image keeps its own `/data` volume
  for UID 65532; dev and production do not share a volume. Prove it with a
  Docker test that starts on a fresh volume and can save. `TABELLION_VOLUME`
  and `TABELLION_PROJECT` make `deployment()` report the name. The name is
  shared by the Docker host; label the volume `tabellion.project=<project>` and
  refuse a volume whose label names another project, or document the
  single-checkout assumption.
- **Volatile.** Reuse the mount-table read of `docker.go` and/or `statfs`
  `TMPFS_MAGIC`; add `storage.volatile` optional. The container's own root is
  reported by `dataPlace` as the container's filesystem, not as volatile.
- **The contract.** Add required `canSave`; add `reason` for a store that
  cannot save only; add `volatile` optional. `canSave` is false for a demo
  store (RAM by design, never written); there is no other false case. The demo
  store keeps its warning; a first-use memory store with a folder has
  `canSave: true` and the save link. Regenerate `api.gen.go`,
  `e2e/testdata/openapi.json` and `web-ui/lib/src/generated/schema.ts`; remove
  `noDataFolder` and its inference in `web-ui/app/src/storeState.ts`.
- **Uninstall.** `tabellion uninstall [--data-dir] [--dry-run] [--yes]
  [--keep-reference]`. Hold the data-directory lock for the whole run,
  not a `dataDirFree` check. On Windows the lock is advisory and does nothing:
  say so. Delete the key files first, then the databases and SQLite sidecars,
  report each path in YAML, and make a second run finish. Resolve the folder
  before deleting; do not follow file symlinks. Do not remove the folder
  itself. Require an explicit `--data-dir` with `--yes`; the output names the
  host folder or the Docker volume. Refuse while a server holds the lock.
  `make uninstall` removes the named volume after the CLI succeeds and no
  container uses it; `DRY_RUN=1` prints the `docker volume rm`.
- **`make run`.** Wikidata is online by default; `WIKIDATA=0` (or
  `--wikidata-online=false`) stays offline. A saved store in the default folder
  starts locked, and the demo is no longer offered: `make run` stops being a
  demo once something is saved. A second server on the same machine now fails
  on the lock; say so.
- **Tests.** Add uninstall E2E (dry-run, delete, second run, lock refusal,
  reference kept with `--keep-reference`), the fresh-volume Docker test, and a
  whole-object `storage` contract test. Update the harness so no test shares a
  HOME or a default folder.
- **Docs.** `README.md`, `make help`, the `--data-dir` text and the `uninstall`
  usage and examples. Tell the orchestrator when `GET /server` answers
  `canSave`, `reason` and `volatile`.
