# ADR-0043: First use and the owner password

- Status: Proposed
- Date: 2026-11-12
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

## Next steps

- Detect first use by the absence of a records file. Preferences may exist and are
  not the record; they need no password (ADR-0035).
- Demo and test data live in a store in RAM. They never create a records file. A
  page reload reaches the same server; a server restart loses the RAM demo and
  the fixture is loaded again.
- On the first save of data that is not demo or test, show the password page. The
  data waits in RAM. The page explains: the password derives the store key, it is
  asked at each start, there is no recovery, and an export comes first. The form
  creates the password, then the store is written encrypted.
- No plaintext conversion: the first write is already encrypted. Check the
  encrypted write with the Adiantum VFS before relying on it.
- The password is the store passphrase, not a web login. The local session stays
  the one-time token and cookie of ADR-0016. Confirm this scope.
- Declining the password keeps the data in RAM only. It is lost when the process
  ends; the page says so.
- A hosted instance must open the store without the owner present. That needs a
  key held by the service. It is a separate decision, not this one.
