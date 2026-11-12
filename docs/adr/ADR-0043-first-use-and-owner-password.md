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

Demo and test data are not the owner's record. They must not ask for a password.

## Options

| Option | Issues | Impacts |
|---|---|---|
| A. No password on loopback, ever | The record stays readable by any process of the user; no encryption at rest | No friction; no protection |
| B. One-time token only (ADR-0016) | The record stays plaintext | No password; the transport is guarded, the file is not |
| C. Password before the first use | Friction before any data exists; nothing to protect yet | Encrypted from the start |
| D. First use open; password when real data arrives | Detect demo/test data; a plaintext window until the password is set; convert the store | Least friction; the warning comes when the data matters |
| E. Portainer-style claim without a token | Any local page can claim the install first | Simple; a race |

## Recommendation

D. Let the owner in while there is nothing to decrypt. Ask for the password when
the record starts to matter, and explain what it protects.

## Decision

We reduce friction as much as possible. It's really easy to detect a first use:
no preferences and no database. We let the user come in: no database equal no
need to decrypt it so no password. Then when the user saves some data that is not
demo/test data, we put up a warning for password set up which leads to a page
explaining the process and offering the password create form.

## Reason

Reduce friction as much as possible. Nothing needs a key until the record holds
data.

## Next steps

- Detect first use before writing either file. No database and no preferences
  means no password.
- Mark demo and test data. Define the marker that tells a demo or test load from
  the owner's own data.
- On the first save of data that is not demo or test, show the warning. The page
  explains: the password derives the store key, it is asked at each start, there
  is no recovery, and an export comes first. The form creates the password.
- Convert the existing plaintext store to an encrypted one when the password is
  set. Check the conversion with the Adiantum VFS before relying on it.
- The password is the store passphrase, not a web login. The local session stays
  the one-time token and cookie of ADR-0016. Confirm this scope.
- A declined warning never blocks. It can be shown again.
