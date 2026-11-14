# ADR-0045: Embedded store and encryption

- Status: Accepted
- Date: 2026-11-13
- Drafted by: agent (OpenCode, DeepSeek V4.1 Flash Free)
- Replaces: [ADR-0022](ADR-0022-store-engine.md), rejected on 2026-11-13

## Context

The objective is ADR-0022's and does not change: one person's record, thousands
of rows, mostly added and rarely deleted (ADR-0008); one embedded store, with no
database server to install (APR-0002); `CGO_ENABLED=0` builds for Linux, macOS
and Windows on amd64 and arm64 (ADR-0020); hosted instances that start fast,
scale to zero, and keep the store encrypted with a key held by the service or by
the person (APR-0005); full-text search on ESCO labels and vectors for Wikidata
concepts later (ADR-0018, ADR-0038).

The facts around that objective changed after ADR-0022:

- Two stores, not one file: `Records.sqlite` and `Preferences.sqlite`
  (ADR-0035).
- Wikidata labels live in the encrypted record store, not in a rebuildable copy
  next to it (ADR-0040).
- The record lives in RAM until the owner sets a password; there is no plaintext
  store on disk (ADR-0043).
- The key is an envelope: a random data key (DEK) per store, wrapped by a
  key-encryption key (KEK) from the owner's passphrase or the service key
  (ADR-0044).
- `ncruces/go-sqlite3` v0.37.0 fixes WAL data corruption in the Adiantum and XTS
  VFSes. ADR-0022 and ADR-0029 pin v0.35.6, before the fix.

ADR-0022's decision is rejected. Its objective stands; its methods do not.

## Options

| Option | Method | Issues | Impacts |
|---|---|---|---|
| A. ADR-0022 | `ncruces` v0.35.6, Adiantum file layer, raw key from the service or the person, one file, PostgreSQL later | Raw key, one file, version before the WAL fix, no envelope, preferences key undecided | Rejected |
| B. Same engine, new methods | `ncruces` v0.37.0 or later, Adiantum, envelope DEK/KEK, one DEK per encrypted file, two stores, no PostgreSQL commitment | Adiantum is deterministic and unauthenticated, so backups need a signature; one more VFS path to test | Recommended |
| C. `modernc.org/sqlite` | Newest SQLite, BSD-3-Clause, application-level encryption of the whole file | No encryption VFS: the live file is plaintext on disk, or every write rewrites the file; fails ADR-0043; vectors need sqlite-vec | Rejected |
| D. Key-value engine | bbolt, Badger or Pebble, an encrypted filesystem, Bleve or a vector index beside it | No SQL, FTS5 or vec1; every query and index is ours; a rewrite of the store adapter | Rejected |
| E. PostgreSQL server | Server or disk encryption, one server per person | A second program to install; against APR-0002; heavy for one record | Rejected; a multi-tenant or compute-heavy service is a separate decision |

Cipher within B:

| Cipher | Key | Issues |
|---|---|---|
| Adiantum | 32-byte DEK | Deterministic and without tamper protection; fast without AES acceleration; already tested |
| AES-XTS | 64-byte DEK for AES-256-XTS | NIST and FIPS 140 approved primitives; needs a larger DEK and a format migration; no compliance requirement today |

## Recommendation

B with Adiantum. The engine stays because no other pure-Go option we found gives
SQL, FTS5, vec1 and an encryption VFS in one build. The methods change:

- Version: v0.37.0 or later; never v0.35.6.
- Key: envelope, a random 32-byte DEK per encrypted file, wrapped by a KEK from
  Argon2id (local) or the service key (hosted). No raw file key from an
  environment variable (ADR-0044).
- Files: one DEK per encrypted file. `Records.sqlite` is encrypted.
  `Preferences.sqlite` is unencrypted locally and needs no password (ADR-0035,
  ADR-0043); in hosted mode it gets its own DEK if it holds personal data. "One
  key for both files" in ADR-0035 is replaced.
- Concurrency: one writer; one connection per file until the v0.37.0 WAL fix is
  verified on our six targets. Then re-test and relax.
- Long run: no PostgreSQL commitment. The Store port keeps that option open; a
  multi-tenant or compute-heavy service is a separate decision.

## Decision

Owner, 2026-11-13: "don't amend, reject and write a superseding ADR: same
objective, different methods."

ADR-0022 is rejected. This record replaces it. The methods chosen under that
direction:

- `ncruces/go-sqlite3` v0.37.0 or later, Adiantum, with envelope encryption.
- One random 32-byte DEK per encrypted file; KEK from Argon2id or the service
  key (ADR-0044).
- `Records.sqlite` encrypted; `Preferences.sqlite` unencrypted locally, its own
  DEK in hosted mode if it holds personal data.
- No PostgreSQL commitment; a multi-tenant or compute-heavy service is a
  separate decision.

## Reason

Owner: "same objective, different methods." The objective is still one embedded,
encrypted store. The methods of ADR-0022 — a raw key, one file, v0.35.6, and
PostgreSQL later — are not kept.

## What changes

| Method | ADR-0022 | ADR-0045 |
|---|---|---|
| Engine | `ncruces` v0.35.6 | `ncruces` v0.37.0 or later |
| File encryption | Adiantum, raw key | Adiantum, random DEK |
| Key wrap | none | KEK from passphrase or service key |
| Files | one file | `Records.sqlite` and `Preferences.sqlite` |
| Preferences key | one key for both | none locally; own DEK hosted |
| Long run | PostgreSQL | no commitment; separate decision |

## Consequences

- The file cipher is Adiantum: deterministic and without tamper protection.
  Backups are signed or wrapped in an authenticated archive. The envelope
  protects the DEK, not the file's integrity.
- A wrong KEK fails to unwrap the DEK; it does not open the file. A deleted DEK
  makes the file unreadable, backups included.
- One DEK per encrypted file: a preference store and a record store can be
  backed up, restored or deleted separately.
- v0.37.0 is a minimum, not a pin: follow releases within three months
  (ADR-0029).
- The one-connection restriction can be relaxed only after the WAL fix passes on
  the six targets. Until then, it stays.
- The Store port still speaks in facts, views, preferences and consents, never in
  SQL. The Adiantum VFS and the key header stay in the adapter.

## Amendments

- 2026-11-13, by the owner: there is no migration from the raw-key format. The
  project has never run outside development and no store exists. The new code
  detects an old `Records.sqlite` without a key header and refuses to open it,
  with a backup warning; it never writes or converts it. A conversion of the old
  format is out of scope.
- 2026-11-14, by the owner: "no migration" means the old raw-key **data
  format**, not schema version migrations. Schema migrations remain the normal
  forward path when the schema changes; there is no data to migrate today
  because the project has never run outside development.

## Next steps

- Upgrade `go.mod` to `ncruces/go-sqlite3` v0.37.0; update the dependency table
  and licences in ADR-0029.
- Re-run the store checks (AgDR-0005) on v0.37.0: start, binary size, memory,
  FTS5, vec1, Adiantum, and the six targets.
- Test WAL concurrency with more than one connection; keep one writer; drop the
  one-connection workaround only if the test is clean.
- Implement the key header and the KEK provider (ADR-0044); remove the raw
  `TABELLION_KEY` and `TABELLION_KEY_FILE` use as the file key.
- Preferences: unencrypted locally, no password; own DEK hosted if personal data;
  replace "one key for both files" in ADR-0035.
- Update the index: ADR-0022 rejected, ADR-0045 replaces it.

## References

- [ADR-0022: Store engine](ADR-0022-store-engine.md) (rejected)
- [ADR-0008: Normalisation](ADR-0008-normalisation.md)
- [ADR-0018: Concepts missing from Wikidata](ADR-0018-concepts-missing-from-wikidata.md)
- [ADR-0020: Target platforms](ADR-0020-target-platforms.md)
- [ADR-0029: Go toolchain and store dependencies](ADR-0029-go-toolchain-and-store-dependencies.md)
- [ADR-0035: Preferences store](ADR-0035-preferences-store.md)
- [ADR-0038: Core pivot](ADR-0038-core-pivot.md)
- [ADR-0040: Labels of Wikidata items](ADR-0040-wikidata-labels-table.md)
- [ADR-0043: First use and the owner password](ADR-0043-first-use-and-owner-password.md)
- [ADR-0044: Key management for encrypted stores](ADR-0044-key-management-for-encrypted-stores.md)
- [APR-0002: Simple adoption curve](../apr/APR-0002-simple-adoption-curve.md)
- [APR-0005: Hosted service possible](../apr/APR-0005-hosted-service-possible.md)
- ncruces/go-sqlite3 v0.37.0: <https://github.com/ncruces/go-sqlite3/releases/tag/v0.37.0>
- Adiantum VFS: <https://pkg.go.dev/github.com/ncruces/go-sqlite3/vfs/adiantum>
