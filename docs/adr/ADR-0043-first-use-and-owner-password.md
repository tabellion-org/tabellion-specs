# ADR-0043: First use and the owner password

- Status: Accepted
- Date: 2026-11-13
- Drafted by: agent (OpenCode, DeepSeek V4.1 Flash Free); decision and reason by owner

## Context

A first run has no preferences and no database. There is no record to decrypt, so
a password would protect nothing and would only add friction. Friction defeats
the first steps of APR-0002.

The database is encrypted at rest with a key derived from a passphrase
(Argon2id, Adiantum; ADR-0029). The passphrase is needed when the store holds
data. It is not needed before.

The record lives in RAM until a passphrase exists. Nothing is written to a
records file before; there is no plaintext store on disk.

Demo and test data are not the owner's record. They stay in RAM and are never
written. They must not ask for a password.

## Options

| Option | Issues | Impacts |
|---|---|---|
| A. No password on loopback, ever | The record stays readable by any process of the user; no encryption at rest | No friction; no protection |
| B. One-time token only (ADR-0016) | The record stays plaintext | No password; the transport is guarded, the file is not |
| C. Password before the first use | Friction before any data exists; nothing to protect yet | Encrypted from the start |
| D. First use in RAM; the first real save asks for the password; the store is then written encrypted | The form blocks the first save; nothing persists before it | Least friction; no plaintext store; the data waits in memory |
| E. Portainer-style claim without a token | Any local page can claim the install first | Simple; a race |

## Recommendation

D. Let the owner in while there is nothing to decrypt. Keep the record in RAM.
The first real save asks for the password before it writes an encrypted store.

## Decision

We reduce friction as much as possible. It's really easy to detect a first use:
no preferences and no database. We let the user come in: no database equal no
need to decrypt it so no password. Then when the user saves some data that is not
demo/test data, we put up a warning for password set up which leads to a page
explaining the process and offering the password create form. The data is in RAM
until there's a password and then we can save.

## Reason

Reduce friction as much as possible. Nothing needs a key until the record holds
data.

## Save path

One rule: persist when a key is available; otherwise keep the same store in RAM
and mark it unsaved. The deployment decides when the key exists.

| State | Store | Key | Writes | Password prompt |
|---|---|---|---|---|
| Demo | RAM | none | Lost on restart | Never |
| Local, first use | RAM | none | In RAM, unsaved | On the first real save |
| Local, unlocked | Encrypted file | Passphrase | Persisted | No |
| Hosted | Encrypted file | Service key | Persisted | No |

- Demo is an explicit action, not a flag. It opens a RAM store tagged demo. It
  never prompts and never writes a records file. A page reload reaches the same
  server and the same RAM; a server restart loses the demo, and the demo action
  loads it again.
- Local, no passphrase yet: the key provider returns `ErrNoKey`. The store opens
  as in-memory SQLite. Writes succeed and are marked unsaved. On setup, the
  server derives the KEK, generates the DEK, copies the memory database into the
  encrypted file, switches the connection and clears the flag.
- Local, unlocked: the encrypted file opens. Every write persists.
- Hosted: the provider returns the service KEK at boot. The server unwraps the
  DEK, opens the file and never enters the RAM phase. Every write persists.
- Hosted with the service key unavailable: that is a failure, not `ErrNoKey`.
  Refuse the write with 503. Never buffer silently.

The provider is the only difference:

```
KeyProvider.Key(ctx) (kek []byte, err error)
  local:  ErrNoKey until the passphrase, then Argon2id(pass, salt)
  hosted: service key from env, file, Vault or KMS, at boot
```

`Persist()` runs once, on the local transition from RAM to file. Hosted never
calls it.

The transition takes the write lock: copy, swap the connection, release. In-flight
requests wait.

The API exposes the state: `storage` is `memory` or `file`; `saved` is false or
true. A write in memory answers `saved: false`, so the warning appears on the
first real save rather than on a poll.

Do not build a parallel domain model or a replay queue. The in-memory SQLite uses
the same schema; copy it with the SQLite backup API, or `VACUUM INTO` with the
Adiantum VFS if that works.

## Next steps

- Detect first use by the absence of a records file. Preferences may exist and are
  not the record; they need no password (ADR-0035).
- Implement the save path: in-memory store, key provider, password page, copy into
  the encrypted file, connection swap, and the `storage`/`saved` state in the API.
- Test: a write in memory, then the password, then a restart keeps the data; exit
  before the password loses it; a demo restarts without a prompt; a wrong
  passphrase opens nothing; a hosted instance boots without a prompt; a service
  key failure answers 503.
- No plaintext conversion: the first write is already encrypted. Check the
  encrypted write with the Adiantum VFS before relying on it.
- The password is the store passphrase, not a web login. The local session stays
  the one-time token and cookie of ADR-0016.
- Declining the password keeps the data in RAM only. It is lost when the process
  ends; the page says so.
- A hosted instance must open the store without the owner present. It uses a key
  held by the service; see ADR-0044.
