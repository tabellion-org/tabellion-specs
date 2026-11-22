# ADR-0050: Persisting access requests

- Status: Accepted
- Date: 2026-11-22
- Drafted by: agent (OpenCode, DeepSeek V4.1 Flash 1017)

## Context

An agent with no credential may ask the owner for access (RFC 8628 flow). The
request holds the grantee's name, an optional purpose, the rights asked, a
short code and a secret hash; it is not record data and gives no access.
The owner accepts or rejects it in the web UI; an accepted request creates a
grant.

The owner answered, 2026-11-22: pending requests are **persisted**, not kept
in memory only. The first draft's "a restart clears floods" no longer holds.
This note settles where they are stored, what a locked or first-use store
answers, how the caps are enforced and how a separate file would be protected.

This changes the storage method, security and personal data: an ADR. It
amends ADR-0013 (access control) and the storage decisions of ADR-0043 and
ADR-0047.

## Options

| Option | Issues | Impacts |
|---|---|---|
| A: a table in the encrypted records store | The unauthenticated endpoint writes to the same file as the record, though only to its own table; the store must be unlocked; a first-use memory store has nothing to persist | One encrypted file and key; the owner's password protects the names and purposes; the requests are purged with the record |
| B: a separate encrypted file, `AccessRequests.sqlite`, with its own key header | A second file and key lifecycle; the service key or password opens it too; a locked store has two locks | The record file is untouched; more moving parts and a second key header |
| C: a separate plaintext file, mode 0600 | Names, purposes and codes sit in clear next to the encrypted record; a local user can read them | Simple; weaker than the record it asks to enter |

## Recommendation

A, in the encrypted records store.

- A new `access_requests` table holds only the request fields: id, grantee
  (bounded to 80), purpose (280), read, propose kinds, duration, user code,
  secret hash, status (pending, accepted, rejected), from (loopback or the
  remote address), created, expires. No record data, no views, no identities.
- The unauthenticated `POST /access-requests` writes only that table. A
  locked store answers 503 `store-locked`; the agent retries after the owner
  unlocks. A first-use memory store answers 503 `store-unavailable` ("the
  record is not saved yet; the owner must save it before an agent can ask"):
  the request is then persisted, never held in memory only.
- Caps are enforced on the table, not in memory: at most 3 pending requests;
  at most 10 requests per remote address per hour; 15 minutes to live. The
  purge runs at start and before each new request, dropping rejected and
  expired rows; an accepted request is dropped after the next poll.
- Only the secret hash is stored; the secret is sent once. The name, purpose
  and code are stored in clear and bounded, because the owner must read them
  and compare the code; the record's password protects them.
- The table is in the same file as the record, so a backup, a save, an unlock
  and an uninstall cover it. Uninstall removes pending requests with the
  record; a revoked grant keeps its consents.

## Decision

A: access requests are a table in the encrypted records store, with the caps,
purge, hash and clear fields above. They are encrypted with the record.

## Reason

The owner's words, 2026-11-22: "A. It is part of privacy too, so it has to be
encrypted."

## Next steps

- After acceptance: a port/store for access requests, a records migration,
  the endpoints of the request flow (slices 1, 2, 3 and 5 of the note), the
  owner's list and decisions, and the UI.
- The `propose` grant (slice 4) is served without this ADR; its acceptance is
  the sequence in the note's "what to do first".
- Update the ADR-0013, ADR-0043 and ADR-0047 amendment lines when the owner
  accepts.
