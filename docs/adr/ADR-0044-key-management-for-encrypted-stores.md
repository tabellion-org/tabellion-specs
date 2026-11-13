# ADR-0044: Key management for encrypted stores

- Status: Accepted
- Date: 2026-11-13
- Drafted by: agent (OpenCode, DeepSeek V4.1 Flash Free); decision and reason by owner

## Context

A local instance has the owner at the keyboard. A hosted instance must open its
stores with nobody present (APR-0005). One key arrangement cannot serve both: a
key derived only from the owner's passphrase keeps the server shut after a
restart, and a key held only by the service lets the service read every local
record.

A user's password is also not a store key. Passwords are reused and leaked. A
server must never store one, or be able to recover one. Login needs a one-way
verifier; encryption needs a key.

ADR-0043 sets the local flow: the record lives in RAM until the owner sets a
passphrase, then it is written encrypted and the passphrase is asked at each
start. This record covers the key format that flow writes, and the hosted case.

## Options

| Option | Issues | Impacts |
|---|---|---|
| A. Passphrase-derived key everywhere | A hosted server cannot restart without the owner; no background work | Strongest for the owner; no hosting |
| B. Service key everywhere | The service can open a local record | Hosting works; local loses its protection from the service |
| C. Envelope encryption, one format, two key providers | Two providers to build and test | Local keeps the passphrase; hosted opens with a service key; one store format |
| D. Wrap with both the service key and the passphrase | The service wrap is the weak link; the passphrase adds nothing against the service | False sense of end-to-end encryption |

## Recommendation

C.

## Decision

C looks good. One store format, two key providers. Local uses the owner's
passphrase. Hosted uses a key held by the service. In hosted mode the password is
authentication, not the data key.

## Reason

A hosted instance must open its store with no user present. A local instance must
not depend on a service key. Envelope encryption covers both with one format. The
user's password is never stored or recoverable.

## Key hierarchy

- A random data key (DEK), 32 bytes, encrypts one store.
- A key-encryption key (KEK) wraps the DEK. Only the wrapped DEK is stored.
- A key header in the store holds: format version, key id, wrapping algorithm,
  nonce, wrapped DEK, and the KDF parameters for local mode (Argon2id salt,
  memory, iterations, parallelism). It holds no key and no password.
- Local provider: KEK = Argon2id(passphrase, salt). The passphrase is typed at
  each start. No verifier is stored; a wrong passphrase fails to unwrap.
- Hosted provider: KEK = the service master key, from a secret file,
  environment, Vault, or a KMS. The server unwraps the DEK at boot or on first
  access. The user's password is an Argon2id verifier for login (ADR-0013).
- One DEK per store. One record per instance or many records per server both
  work.
- Password change: local rewraps the DEK; hosted replaces the verifier. Neither
  rewrites the data.
- Master key rotation: rewrap the DEKs. No data rewrite.
- Deleting a wrapped DEK makes its data unreadable, including in old backups.

## Consequences

- A hosted operator can read the data. That is the trust model of option C. If
  the owner of a record must be protected from the operator, that is option B
  with no service wrap, and server-side search and embeddings (ADR-0038) must
  move to the client.
- The DEK is in memory while its store is open. Encryption at rest protects the
  disk and backups, not a compromised running host.
- A secure enclave is not required. It would need the whole process and its
  memory inside the enclave, and is platform-specific. A KMS or HSM is the usual
  way to keep the master key out of the process; a secret file or environment is
  the simple self-hosted way.
- The service master key is outside the store backups. Losing it loses every
  store it wraps; keep it in the secret store with its own backup.
- A local encrypted backup is useless without the passphrase. The key header
  travels with the store; the passphrase does not.

## Next steps

- Store adapter: write and read the key header; implement the KEK provider
  interface.
- Local: unwrap on the unlock page at each start (ADR-0043).
- Hosted: a provider from a secret file or environment first. A Vault or KMS
  provider when hosting starts; it adds a dependency or a paid service, so it
  needs its own decision.
- Test the format with a wrong passphrase, a rotated master key, a rewrapped DEK
  and a deleted DEK.
- Preferences stay outside the record key (ADR-0035).

## References

- [APR-0001: Free and open](../apr/APR-0001-free-and-open.md)
- [APR-0005: Hosted service possible](../apr/APR-0005-hosted-service-possible.md)
- [ADR-0013: Access control](ADR-0013-access-control.md)
- [ADR-0022: Store engine](ADR-0022-store-engine.md)
- [ADR-0029: Go toolchain and store dependencies](ADR-0029-go-toolchain-and-store-dependencies.md)
- [ADR-0035: Preferences store](ADR-0035-preferences-store.md)
- [ADR-0038: Core pivot](ADR-0038-core-pivot.md)
- [ADR-0043: First use and the owner password](ADR-0043-first-use-and-owner-password.md)
- NIST SP 800-57, key management: <https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final>
- OWASP Password Storage Cheat Sheet: <https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html>
