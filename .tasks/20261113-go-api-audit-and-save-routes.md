# Go API audit and the data save location routes

- Status: Proposed. Audit and plan only; no code changed.
- Date: 2026-11-13
- Agent: OpenCode, DeepSeek V4.1 Flash Free
- Scope: `/reference/tabellion-core` at `d207416`; `/repo` at `71e2dbe`; `api/openapi.yaml` (identical in both, verified with `cmp`).
- Owner: the owner assigned the agent the Go API code: `internal/http`, `internal/cli/serve.go`, and the API contract changes they drive.

## Bottom line

The API's bones are sound. The Save path cannot be built on the current boot-time store: the store is chosen once, the RAM store is a map adapter, the key is the rejected raw-key model, and the contract has no storage state, transition routes or 503.

The routes are thin. Most of the work is below them: a store lifecycle port, in-memory SQLite, the envelope key header and provider, and a locked start. The contract must change in `/repo` first, then be synced and generated into the core.

Recommended route set, on the assumption that "data save location routes" means ADR-0043's Save path (the state is `memory` or `file`, `saved` false or true, the first real save asks for the password, a restart asks to unlock):

| # | Method and path | Purpose |
|---|---|---|
| 1 | `GET /api/server` | State and actions: `storage.kind`, `path`, `saved`, `locked`, `demo` |
| 2 | `POST /api/server/password` | Set the password, create the encrypted file, copy the RAM store, swap, return the state |
| 3 | `POST /api/server/unlock` | Open the encrypted file with the password at start |
| 4 | `POST /api/server/save` | Retry the persist after a failed first save; the RAM store is still alive |
| 5 | `POST /api/server/demo` | Open a RAM store tagged demo; ADR-0043's explicit demo action |

If the owner meant a location chooser (`PUT /server/storage {path}`), that is a different and dangerous feature. The data directory is a server flag; letting the API choose arbitrary paths is a file-write primitive. I did not plan it.

## Docs pass (2026-11-13)

Done before any code:

- Core `README.md`: a "Status and accepted changes" section; current-prototype labels on the Docker and CLI examples; the API link. The examples stay because the code still runs that way.
- Core `docs/ARCHITECTURE.md`: port list (`WikidataLabelStore`), memory/SQLite roles, a store lifecycle and gap section, the AgDR number blocks retired.
- Core `docs/API.md`: new; current routes, authentication, errors, `GET /server`, and the Save path marked not implemented.
- Core `docs/baseline.md`: historical banner.
- Spec `ADR-0029`: amendment to v0.37.0 or later; `ADR-0035`: amendment to per-file DEKs and local plaintext preferences; index statuses.

Still open: the contract/OpenAPI (D3) is ready to change now that ETags and the Docker volume are settled; the code comments (D7) change with the code; the AgDR files (D5) wait for the owner's numbering choice. D6 is history and stays.

## What I read

- Layers and wiring: `internal/domain`, `internal/port`, `internal/app`, `internal/adapter/{memory,sqlite}`, `internal/http`, `internal/cli`.
- Contract and generated interface: `api/openapi.yaml`, `internal/http/api/api.gen.go`, `internal/http/actions.go`.
- Store: `internal/adapter/sqlite/{open,key,records,prefs,schema}.go`, `go.mod`.
- Entry points: `internal/cli/{serve,ui,init,owner,datadir}.go`, `internal/http/{server,handler,session,demo,record,reply}.go`.
- Docs: `README.md`, `docs/ARCHITECTURE.md`, `docs/baseline.md`, `docs/agdr/`, ADR-0022, ADR-0029, ADR-0035, ADR-0043, ADR-0044, ADR-0045.
- UI touchpoints: `web-ui/app/src/storage.ts`, `pages/TestPage.vue`.
- Not run: Go tests. There is no `go` on `PATH` here. The last full run recorded is `make e2e-all` exit 0 (Go 179 pass, 2 skip; web 180 pass; `e2e/web` 221 tests, 220 pass, 1 skip; load-anne 11 pass). This audit is static; it does not claim a green run today.

## Architecture audit

Verdict: good structure, three blockers for the Save path, two for the routes.

### Strengths

- The hexagonal boundary is real, not decorative. `domain` has no IO; `app` imports only `domain` and `port`; adapters never import `app` (`docs/ARCHITECTURE.md:44`).
- Contract-first is enforced: `api/openapi.yaml` is the source, `internal/http/api` is generated, the strict server interface is implemented, and `actions_test.go` checks the action table against the contract.
- Every port has contract tests in `internal/port/porttest`; every adapter runs them.
- Errors are mapped in one place: `reply.go:135-178` (RFC 9457 problem details).
- Security checks are central: Host allow-list, Origin, content type, body limit, UTF-8, owner/reader roles, constant-time token compare, If-Match, CSRF guard for cookie changes (`handler.go:45-130`, `server.go:214-255`).
- The complex part is documented: the one-connection rule and the Adiantum WAL hazard (`sqlite/open.go:54-64`).

### Findings

| ID | Severity | Finding | Evidence | Recommendation |
|---|---|---|---|---|
| A1 | High | The store is immutable at boot. There is no lifecycle port, no swap, no locked state. | `cli/serve.go:351-368` picks memory or SQLite; `cli/serve.go:420-433` wires `app.Deps`; `http/server.go:74-89` holds a static `storage`; `http/record.go:27-43` serves it | Add `port.StoreAdmin` (state, set password, unlock, save, open demo) and a swappable store. HTTP calls an `app` use case; it never sees SQLite. |
| A2 | High | The RAM store is a map adapter, not in-memory SQLite. ADR-0043's copy-with-backup plan has no source database. | `cli/serve.go:351` uses `memory.NewStore()`; `memory/store.go:16-35` is maps; `sqlite/open.go:39-52,96-113` requires a directory and a key, and always opens files | Server's RAM phase uses `sqlite.OpenMemory` with the same schema. Keep the map adapter for tests; the demo can use SQLite memory too. |
| A3 | High | The key model is ADR-0022's, rejected by ADR-0045: one raw key for both files, from an environment variable. No envelope, no key header, no KEK provider, no per-file DEK. | `sqlite/open.go:41` "used for both files"; `open.go:96-113` opens both with it; `sqlite/key.go:16-23` `TABELLION_KEY` / `_FILE`; `cli/serve.go:232`; `go.mod` `v0.35.6` | Upgrade to `v0.37.0`; per-file key references; key header with wrapped DEK; Argon2id local / service key hosted; preferences unencrypted locally, own DEK hosted; remove the raw key as the file key. |
| A4 | High | The contract has no storage lifecycle: no `saved`/`locked`, no transition routes, no 503. | `api/openapi.yaml:74-88` only `GET /server`; `:965-990` `Server.storage` has only `kind`, `volume`, `project`, `path`; no 503 anywhere; no actions for password, unlock, save or demo | Change `/repo/api/openapi.yaml` first, sync with `scripts/sync-contract.sh`, then `make generate`. Add the state, the five routes, a 503 response and the Server actions. |
| A5 | Medium | Write serialization lives in the HTTP adapter, not the app. The connection swap also needs a lock that covers reads. | 16 `s.writes.Lock()` in `internal/http`; `app.Service` has no write mutex (`app/app.go:69-77`); `sqlite.Store` has no swap lock (`open.go:65-67`) | Move the write lock to `app` (one use-case lock) and add a `RWMutex` in the store for the swap. Keep `If-Match` in HTTP, not the serialization. |
| A6 | Medium | A locked encrypted store cannot start: the owner is resolved by reading the store. | `cli/serve.go:420-433` `NewServer` calls `ResolveOwner`; `cli/owner.go:17-33` reads `GetPerson`/`ListPersons`; there is no plaintext owner file | Start a minimal locked server: only `/server`, `/server/unlock`, `/ui`, contexts. Read the person id from the key header (public metadata) or a plaintext `Owner` sidecar; resolve/verify after unlock. |
| A7 | Medium | Error mapping cannot express wrong key, locked or key unavailable. | `reply.go:135-150` has no 401-not-hidden/503/423; `:171-177` hides `Unauthorized`/`Forbidden` as 404 for the owner | Add explicit store errors and mappings: wrong key → 401 (not hidden), locked/key unavailable → 503; add them to the contract. |
| A8 | Medium | The contract is a copy; the core cannot add public routes alone. | `api/SOURCE` (spec commit `67003f0`); `scripts/sync-contract.sh`; Makefile `check-contract`; the two `openapi.yaml` files are identical today | Contract change in `/repo`, then sync and generate in the core. `make check-contract` must pass. |
| A9 | Low | The `docker-volume` storage kind is dead: the server never emits it. | Contract enum `:984` and `volume`/`project` fields; `cli/serve.go:351-368` sets only `memory` or `path`; no `Storage{Kind:"docker-volume"}` in Go | Remove `docker-volume`/`volume`/`project`, or implement the detection. ADR-0043's "file" is `path` for now. |
| A10 | Medium | Demo is a global flag that bypasses authentication, not an explicit action. | `cli/serve.go:174-181,234`; `http/server.go:237-241` makes every TCP request the owner in demo; `http/demo.go:15-18` gates the profile on `s.demo` | Remove the `--demo` auth bypass. `POST /server/demo` opens the demo store; `Server.demo` means the current store is demo. `make run` uses `tabellion ui` (session) or a token. |
| A11 | Low | `app` has no transaction boundary; a use case makes several store calls. | e.g. `http/facts.go` read-check-write sequences under `s.writes`; no app-level unit of work | The app write lock fixes the immediate race. A port-level transaction is a later decision; do not add it for this feature. |
| A12 | Low | Startup assumes the store can be opened before the HTTP server exists; there is no health/readiness distinction. | `cli/serve.go:420-433`; `http.New` validates a non-empty person (`server.go:98-100`) | The locked server needs an empty person allowed, or a person from the key header. Document readiness as "listening, locked" vs "open". |

## Documentation quality audit

Verdict: the code comments are above average; the user-facing docs lag the decisions by one to three ADRs. Three places actively mislead.

| ID | Severity | Finding | Evidence | Recommendation |
|---|---|---|---|---|
| D1 | High | The README teaches the removed model: `make run` uses `--demo`, `DATA_DIR` and `TABELLION_KEY`; Docker uses `init` with `TABELLION_KEY`; the CLI examples use `--demo`. | `README.md:18`; `:50-57`; `:64-69` | Rewrite after the code: first use, the password page, unlock, hosted service key, `tabellion ui`. Add a "Where the data is saved" section with the state table. |
| D2 | High | `docs/ARCHITECTURE.md` encodes the rejected AgDR numbering (00xx–07xx) and describes a store the code does not have. | `docs/ARCHITECTURE.md:59-61`; `:25` omits `WikidataLabelStore`; `:28` says memory is "for tests"; `:30` says SQLite/Adiantum but not envelope/header; `:54` api ownership | Replace the numbering rule with the owner's decision. Add the store lifecycle and key header to the diagram and layers. Fix the port list and the memory role. |
| D3 | Medium | The contract's demo description says `serve --demo`, which ADR-0043 rejects. `storage` has no `saved`/`locked`; `docker-volume` is dead. | `api/openapi.yaml:89-115`; `:965-990` | Change with A4/A9/A10: demo store action, state fields, remove or implement `docker-volume`. |
| D4 | Medium | `docs/baseline.md` is a historical log presented as a baseline, with results from old commits and a known bug. | `docs/baseline.md:1-10` and the "After sprint 2" tables | Mark it "historical, not current" at the top, or move it under `docs/history/`. Keep one current baseline in the README or CI. |
| D5 | Medium | The AgDR series is 61 numbered records with no index, while the owner rejected the 00xx series scheme. The architecture doc still states the scheme. | `docs/agdr/AgDR-0001` … `AgDR-0611`; `docs/ARCHITECTURE.md:59-61` | Await the owner's numbering decision. Do not move files. Meanwhile cite by subject. Option A (core-only renumber 0001–0061 by timestamp plus an index; leave the 62 blackboard notes) remains the recommendation. |
| D6 | Low | `AgDR-0210` says `/server` uses `path` with null for memory "as the contract has no kind for memory"; the contract has `memory` and `AgDR-0213` supersedes item 6. | `AgDR-0210-data-dir-lock-and-owner.md:21`; contract `:984` | Leave the record as history; the contract is current. Do not rewrite an AgDR. |
| D7 | Low | Stale code comments track the rejected model. | `sqlite/open.go:41`; `sqlite/key.go:16-23`; `cli/serve.go:232,234`; `http/demo.go` | Fix with the code change. The comments are otherwise strong; keep the style. |
| D8 | Medium | There is no API reference beyond the OpenAPI and the handlers. No auth, state machine or error-code page. | `README.md:78-84` links only the contract and architecture | Add `docs/API.md`: authentication, owner-only routes, the storage state machine, 503/401 semantics, and a route table generated/checked against `api/openapi.yaml`. |
| D9 | Low | The README does not link the decisions that shape the API (ADR-0043/0044/0045) or state which parts are not implemented. | `README.md:3-5` "Status: prototype" only | Add a short "Decisions" and "Not implemented yet" list. This prevents the next reader from assuming the Save path exists. |

## Plan

### Interpretation and scope

The plan implements ADR-0043's Save path and ADR-0044's key providers, not the hosted multi-tenant case (ADR-0045 leaves it separate). It does not change the record model, the rules of Section 4, or the existing resources. It adds one state object, five routes (one existing), one store lifecycle port, one key format, and the CLI/UI/docs that use them.

### State machine

| State | `storage.kind` | `saved` | `locked` | `demo` | Who opens it | Writes |
|---|---|---|---|---|---|---|
| Local first use | `memory` | false | false | false | server at boot | RAM, lost on exit |
| Demo | `memory` | false | false | true | `POST /server/demo` | RAM, lost on exit |
| Local locked | `path` | true | true | false | server at boot, waits for `POST /server/unlock` | 503 |
| Local unlocked | `path` | true | false | false | password at boot | encrypted file |
| Hosted open | `path` | true | false | false | service key at boot | encrypted file |
| Hosted key unavailable | `path` | true | true | false | no password route; 503 | 503 |
| Persist failed | `memory` | false | false | false | password set, file not written | RAM kept; retry |

The four booleans/strings are deliberate: `saved` and `locked` are the ADR-0043 vocabulary; `kind` says where; `demo` says what the RAM holds. `locked=true` on a hosted key failure means "no key available"; the unlock route is 404 there, and the 503 detail says why. If this proves ambiguous, replace `saved`/`locked` with `state: unsaved|locked|unlocked|unavailable` in a follow-up; do not add both now.

### Routes

All routes are owner-only. A reader, or a non-owner socket peer, gets 404 (the existing hiding rule). They are local-only: on a hosted instance the password, unlock, save and demo routes answer 404, and the Server actions omit them. The password is the store passphrase, not the web login; the session stays the one-time token and cookie of ADR-0016.

| Route | Request | Success | Errors | Notes |
|---|---|---|---|---|
| `GET /api/server` | — | 200 `Server` | 401, 404 | Existing. Add `storage.saved`, `storage.locked`; `demo` now means the store is demo. `ETag` covers the state. |
| `POST /api/server/password` | `PasswordInput` + `If-Match` | 200 `Server` | 400 empty, 401/404 not owner, 409 already set, 412/428 If-Match, 503 persist failed | One-time transition. Derive KEK, generate DEK, write the temp header and database, rename the header first, copy RAM DB, swap, clear `saved=false`. Never store or log the password. A second attempt is 409. |
| `POST /api/server/unlock` | `PasswordInput` | 200 `Server` | 401 wrong password, 404 no file/not owner, 409 already unlocked, 429 throttled, 503 IO | Wrong password is 401 with a generic detail; it must not be hidden as 404 (A7). Rate limit attempts. |
| `POST /api/server/save` | empty + `If-Match` | 200 `Server` | 404 hosted, 409 no password/already saved/locked, 412/428 If-Match, 503 | Retry after a failed persist; the RAM store is still alive. Not useful after a restart; the page says so. A second attempt is 409. |
| `POST /api/server/demo` | empty | 200 `Server` | 404 no demo data/not local, 409 a file or real data exists, 503 | Opens a new RAM store tagged demo. Then `POST /demo/profile` loads the profile. Guard: never replace a record that holds something. |

The owner keeps ETags (2026-11-14): the new password and save routes require `If-Match` on the `GET /server` ETag; 412 when stale, 428 when missing. The one-time transitions also answer 409, so the state guard does not depend on the header alone. The existing record and view ETags stay. A reverse proxy must pass `ETag` and `If-Match` unchanged; a stripped header fails loudly as 428/412 instead of dropping the guard. Send `Cache-Control: private, no-cache, no-transform` so a transforming proxy does not silently change the representation.

The contract additions:

```yaml
    PasswordInput:
      type: object
      additionalProperties: false
      required: [password]
      properties:
        password: {type: string, minLength: 1, maxLength: 1024, writeOnly: true}

    Server:
      allOf:
        - $ref: "#/components/schemas/Resource"
        - type: object
          required: [demo, storage]
          properties:
            demo: {type: boolean, description: "the store is a demo store; records are lost when the server stops"}
            storage:
              type: object
              required: [kind, saved, locked]
              properties:
                kind: {type: string, enum: [path, memory], description: "path: an encrypted file under the data directory; memory: RAM"}
                path: {type: [string, "null"]}
                saved: {type: boolean, description: "false while the record is only in RAM"}
                locked: {type: boolean, description: "true when the key is not available; unlock first"}
            deployment:
              type: object
              description: "How the server runs; informational, owner only"
              properties:
                kind: {type: string, enum: [docker-volume]}
                volume: {type: [string, "null"]}
                project: {type: [string, "null"]}
```

The owner accepted the Docker volume in an optional `deployment` member of `GET /server` (2026-11-14); `storage.kind` stays `path` or `memory`. No `/healthz` is needed for deployment information; if a health probe is added, it is liveness only, outside this contract. Add a `503` response component and reference it from every store operation; the owner accepted that breadth. Add the Server `x-actions` for the five transitions in the one-line flow style that `actions_test.go` parses. Add `ETag` to the `GET /server` 200 and `If-Match` to the password and save routes.

The "a write answers saved: false" requirement (ADR-0043:92) has no contract expression today. The owner chose a reusable `Tabellion-Saved: true|false` response header on every write and store transition, read by the UI.

### The part below the routes

1. **Contract first.** Edit `/repo/api/openapi.yaml` (and the JSON-LD context if a term is needed), sync with `scripts/sync-contract.sh` to the core, run `make generate`, and update `internal/http/actions.go`. `make check-contract` must pass.
2. **Store lifecycle port.** Add `port.StoreAdmin`:
   ```go
   type StoreState struct {
       Kind, Path, Volume, Project string
       Saved, Locked, Demo         bool
       Person                      domain.ID // from the key header, when locked
   }
   type StoreAdmin interface {
       State(ctx context.Context) StoreState
       SetPassword(ctx context.Context, password string) error
       Unlock(ctx context.Context, password string) error
       Save(ctx context.Context) error
       OpenDemo(ctx context.Context) error
   }
   ```
   Add `ErrNoKey`, `ErrWrongKey`, `ErrAlreadySet`, `ErrLocked`, `ErrUnavailable`; map them in `app` to domain errors. HTTP maps wrong key to 401 (not hidden), locked/unavailable to 503.
3. **In-memory SQLite.** `sqlite.OpenMemory` opens two `:memory:` databases with the same schema and no encryption. The server's first-use RAM store and the demo store use it. The map adapter stays for port tests.
4. **Envelope key.** `Records.key` sidecar (JSON, 0600) holds version, key id, person, wrap algorithm, nonce, wrapped DEK, and KDF parameters. Local: KEK = Argon2id(password, salt); hosted: KEK = service key. The DEK is 32 random bytes per encrypted file. The header is authenticated with AES-256-GCM (AAD = the header fields without the wrapped DEK). `Preferences.sqlite` is unencrypted locally, with its own DEK/header hosted. Remove `TABELLION_KEY`/`TABELLION_KEY_FILE` as file keys; introduce `TABELLION_SERVICE_KEY`/`_FILE` as the hosted KEK, with a clear error for the old names.
5. **Persist.** Spike first: copy a `:memory:` database into an Adiantum-encrypted file and read it back after restart. Try the SQLite backup API; fall back to `VACUUM INTO` with the Adiantum VFS only if it proves to write through the VFS. If neither works, a row-level copy in the adapter is the fallback. Write to temp names, fsync, rename the header then the file; on startup, a header without a file is an incomplete save, never a silent data loss. The first save is the only window where a crash loses RAM; the page says so.
6. **Locked start.** `sqlite.OpenLocked` reads the header without the key, returns a store whose methods return `ErrLocked`, and exposes the person id. `NewServer` uses the header person (or `--person`) instead of `ResolveOwner` when locked. The HTTP middleware allows `/api/server`, `/api/server/unlock`, `/ui`, the context and a minimal `/api/` entry; everything else is 503 until unlock.
7. **Write lock and swap.** Move the serialization to `app` (`Service.writeMu`) for use cases; add `Store.mu` (`RWMutex`) so `Save`/`Unlock` wait for in-flight store calls and readers see either the old or the new connection. `Persist` copies, swaps, closes the old memory DB, updates state, releases. Do not close a connection a reader can still hold.
8. **CLI and modes.** Local first use: no data dir, memory, `saved=false`. Local with a data dir and a header: locked until unlock. Hosted: data dir + service key, opens at boot, no password routes. Demo: no `--demo` auth bypass; `POST /server/demo`. `make run` becomes `tabellion ui` (loopback session) or a token, not `serve --demo`. `init` either prompts for a passphrase (local) or takes the service key (hosted); the first save no longer needs it.
9. **UI.** Add a password page (set and unlock modes), a storage banner driven by `saved`/`locked`, the first-save prompt, and the Test page flow: `POST /server/demo` then `POST /demo/profile`. The API library needs the new operations. Do not let the UI send the password anywhere except the same-origin API over the session; the CSRF Origin guard already applies.
10. **Docs and records.** Rewrite README (first use, save, unlock, hosted), ARCHITECTURE (lifecycle, key header, numbering), add `docs/API.md`, mark `docs/baseline.md` historical, and write AgDRs for: the in-memory SQLite choice, the key header format/placement, the persist mechanism, the write-lock move, and the route shape. Cite them by subject until the owner settles the numbering.

### Files

Spec repo (`/repo`):

- `api/openapi.yaml`, `api/contexts/curriculum.jsonld` (if needed), `api/SOURCE`.
- `.tasks/20261113-go-api-audit-and-save-routes.md` (this file).
- `docs/adr/README.md` only if a decision changes; the route shape is an AgDR, not an ADR, unless the owner escalates it.

Core (`/reference/tabellion-core`):

- `go.mod`, `go.sum`: `ncruces/go-sqlite3` v0.37.0; `golang.org/x/crypto` direct (Argon2id). No new module.
- `internal/port/store.go` (new): `StoreAdmin`, `StoreState`, store errors.
- `internal/port/porttest/store.go` (new): contract tests for the admin.
- `internal/app/store.go` (new): state, set password, unlock, save, demo use cases; map store errors.
- `internal/app/app.go`: `Deps.StoreAdmin`, `Service.writeMu`.
- `internal/domain/errors.go`: a non-hidden 401 code and a 503 code, or a typed store error the HTTP layer maps.
- `internal/adapter/sqlite/open.go`: memory/locked/open modes, per-file options, state, swap lock.
- `internal/adapter/sqlite/key.go`: remove the raw env key; keep parsing helpers.
- `internal/adapter/sqlite/keyheader.go` (new): header format, Argon2id, AES-GCM wrap/unwrap.
- `internal/adapter/sqlite/persist.go` (new): copy memory to file, temp/rename, cleanup.
- `internal/adapter/sqlite/*_test.go` (new): memory, persist, restart, wrong password, header tamper, per-file keys, prefs plaintext/encrypted, v0.37.0 checks.
- `internal/adapter/memory/store.go`: comment only; it stays for tests.
- `internal/http/server.go`: remove the static `Storage` and the demo auth bypass; add `StoreAdmin` through the service; allow a locked person.
- `internal/http/record.go`: `GetServer` from the state; ETag.
- `internal/http/store.go` (new): the four transition handlers.
- `internal/http/handler.go`: locked middleware, allowed paths, 503.
- `internal/http/reply.go`: wrong key/locked/unavailable mappings; `Tabellion-Saved` header helper.
- `internal/http/actions.go`: Server actions and state conditions.
- `internal/http/visit.go`: new `Visit*` methods.
- `internal/cli/serve.go`: flags, providers, state, remove `--demo`.
- `internal/cli/ui.go`, `internal/cli/init.go`, `internal/cli/owner.go`: first use, passphrase/service key, person before unlock.
- `web-ui/app/src/storage.ts`, `src/pages/PasswordPage.vue` (new), `src/pages/TestPage.vue`, `src/router.ts`, `src/messages.ts`, `web-ui/lib` client methods.
- `README.md`, `docs/ARCHITECTURE.md`, `docs/API.md` (new), `docs/baseline.md`, `CHANGELOG.md`, `docs/agdr/` (new records).

### Tests (red then green)

- Contract: `make generate`; `actions_test.go`; `make check-contract`.
- `GET /server` states: memory/unsaved, file/locked, file/unlocked, demo; ETag changes when the state changes.
- `POST /server/password`: 200 and state; empty 400; second call 409; non-owner 404; persist failure 503 and the RAM store still answers; no password in the log.
- `POST /server/unlock`: 200; wrong password 401 (not 404); already 409; no file 404; throttle 429 after N attempts; no password in the log.
- `POST /server/save`: retry after a forced persist failure; 409 without a password, when saved, when locked.
- `POST /server/demo`: 200 on an empty local store; 409 when a record has data or a file exists; 404 without demo data; the profile route follows.
- Store: memory→file→restart keeps facts; exit before the password loses them; `Records.sqlite` is unreadable without the header/passphrase; `Preferences.sqlite` is plaintext locally and encrypted hosted; wrong key; tampered header; per-file DEKs; `v0.37.0` FTS5, vec1, Adiantum, six targets; one writer/one connection.
- e2e: first write, warning, password page, save, restart, unlock, data; wrong password; demo restart; hosted boot without a prompt; service key failure 503; no plaintext `Records.sqlite` on disk; `make e2e-all`.
- UI: storage banner, password/unlock page, Test page flow, no password in localStorage/sessionStorage or the URL.
- Docs: README commands run with `--dry-run`; `make check-contract`; link check.

### Sequencing

1. **Spike (1 day):** persist mechanism; key header; memory→file→restart. If this fails, the plan changes before the routes are written.
2. **Contract + fake (2 days):** OpenAPI change, sync, generate; `StoreAdmin` + fake; HTTP routes and tests red/green against the fake. This gives the owner the route shape early.
3. **SQLite (3–4 days):** upgrade v0.37.0; re-run AgDR-0005 checks; memory/locked/open; header/provider; persist; swap; tests.
4. **App/CLI (2 days):** use cases, error mapping, modes, remove `--demo`/raw key, `init`, locked start.
5. **UI + e2e (2–3 days):** password/unlock page, banner, Test page, e2e.
6. **Docs + records (1 day):** README, ARCHITECTURE, API.md, CHANGELOG, AgDRs.

Each step is a commit; the owner pushes. No history rewrite.

### Risks

- **Persist is unproven.** The backup API or `VACUUM INTO` may not write through the Adiantum VFS. Spike first; fall back to a row copy in the adapter, never a second domain model.
- **Crash during the first save.** RAM is the only copy until the file is durable. Write temp database and temp header, fsync both, rename the header first, then the database. A header without a database is an incomplete save and is removed; a database without a header is an old store and is refused. A crash before the renames loses the RAM; that is the accepted ADR-0043 window.
- **Existing raw-key stores.** None exist: the project has never run outside development (owner, 2026-11-13). There is no data-format migration. The new code detects a `Records.sqlite` without a key header and refuses it with a backup warning; it never writes or converts it. ADR-0045 records the decision. This is not a schema version migration; schema migrations remain normal when the schema changes.
- **Locked start person.** The key header or a plaintext owner sidecar must carry the person id. If neither is acceptable, `--person` becomes mandatory at every start (bad friction).
- **Contract churn.** The owner accepted 503 on every store operation, `Tabellion-Saved` on every write, and ETags. The new password and save routes require `If-Match`; the existing record and view ETags stay. The diff is large but mechanical. A reverse proxy that strips `ETag`/`If-Match` fails loudly as 428/412; the server sends `Cache-Control: private, no-cache, no-transform`.
- **Demo removal.** `--demo` currently makes `make run` frictionless and gives every TCP request owner rights. Removing it changes the developer flow and the Test page; `tabellion ui` is the replacement. If `make run` must stay a one-liner, it can call `tabellion ui --no-open` and print the login URL.
- **`docker-volume` removal** may break a Docker deployment that expects `volume`/`project`. The Go code never emits them; check the image entrypoint before removing. The owner accepted an optional `deployment` member on `GET /server`; `storage.kind` stays `path` or `memory`.
- **Argon2id cost** must be measured on the six targets. 64 MiB × 3 iterations is a sane default; put the parameters in the header so they can change. The unlock is per start, not per request.
- **Password handling.** Go strings cannot be zeroed reliably; keep the password only in the request body and the provider's memory for the duration of the derive, never in logs, errors, URLs or the UI's storage. The HTTP error log must not wrap the password.
- **Write lock move.** Removing `s.writes` is a behavior change for the handlers; do it with the app lock in the same commit and run the concurrency tests. Do not leave two locks with an unclear order.

### Answers (2026-11-13 and 2026-11-14)

- **1A.** State plus four transitions; no location chooser. The data directory stays a server flag.
- **2A.** `Tabellion-Saved` response header on every write and store transition.
- **3.** 503 on every store operation. The flow, the state table and the route/status table are in ADR-0043, "Save path flow (2026-11-13)".
- **4.** ETags stay. The new password and save routes require `If-Match`; the existing record and view ETags stay. The Docker volume moves to an optional `deployment` member of `GET /server`; no `/healthz` for deployment.
- **Hosted key failure.** 503 for a missing service key at boot, per ADR-0043; no fail-fast.
- **5.** The project has never run outside development; no data exists. No migration of the old raw-key data format: old stores are refused, never overwritten (ADR-0045, amendment). This is not a schema version migration; schema migrations remain normal.

Can follow, with defaults:

6. **Owner before unlock.** Put the person id in the `Records.key` header (public metadata, recommended) or a plaintext `Owner` file beside the store. Without one, `--person` is mandatory at each start.
7. **Demo.** Remove the `--demo` authentication bypass and use `POST /server/demo` (recommended, ADR-0043). `make run` switches to `tabellion ui`.
8. **Passphrase policy.** No strength rule beyond non-empty for now, with a UI meter and Argon2id in the header; no recovery. Or set a minimum length. The owner decides; the security review gets the choice.
9. **`init`.** Keep it for hosted/scripted provisioning (service key) and drop it from the local path (the first save creates the store), or keep a local form that prompts for the passphrase.

## Build and contract validation (2026-11-14)

- The proposed contract validates as OpenAPI 3.1 (`openapi-spec-validator`): 27 paths, 42 operations.
- The project's `oapi-codegen` v2.8.1 accepts it and generates 8,971 lines.
- The working image `tabellion:d213894` was built from the current main and starts (`running=true`, exit 0). It uses the current contract: the four Save path routes are not in it.
- Syncing the proposed contract without the handlers would break the build: the generated `ServerInterface` gains `setServerPassword`, `unlockServer`, `saveServer` and `useDemoStore`, and the `Server` does not implement them. The contract stays proposed until the handlers exist.

## Evidence commands

```sh
cmp -s /repo/api/openapi.yaml /reference/tabellion-core/api/openapi.yaml && echo same
grep -nE '^  /' /repo/api/openapi.yaml
grep -nE 's.writes.Lock' /reference/tabellion-core/internal/http/*.go
grep -n 'TABELLION_KEY\|--demo\|demo' /reference/tabellion-core/README.md
sed -n '25,61p' /reference/tabellion-core/docs/ARCHITECTURE.md
sed -n '39,113p' /reference/tabellion-core/internal/adapter/sqlite/open.go
sed -n '16,65p' /reference/tabellion-core/internal/adapter/sqlite/key.go
sed -n '135,178p' /reference/tabellion-core/internal/http/reply.go
sed -n '965,990p' /repo/api/openapi.yaml
```

Not run: `make test`, `make e2e-all` (no Go toolchain on PATH; the contract and the image were checked as above; the last recorded `make e2e-all` is green).

## Implementation (2026-11-14)

The contract is now synced and the four routes exist. The core implements the
lifecycle in `internal/adapter/store`, the envelope key header in
`internal/adapter/sqlite`, the first-use in-memory SQLite store, the locked
start, the explicit demo store, and the `Tabellion-Saved` / ETag / 503 rules.
`go test ./...` and `go test -tags e2e ./e2e` pass; the image
`tabellion:d213894-dirty` (24.4 MB) starts and its first-save, restart-locked
and unlock flow was smoke-tested on a named volume. The implementation task is
`/reference/tabellion-core/.tasks/20261114-save-path-implementation.md`.
