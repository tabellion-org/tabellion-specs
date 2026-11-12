# ADR-0043: Local access without login

- Status: Proposed
- Date: 2026-11-12
- Drafted by: agent (OpenCode, DeepSeek V4.1 Flash Free); decision and reason by owner

## Context

The owner runs the server on their own machine, on the loopback address, with
`make run`. ADR-0016 asks for authentication on every request: a one-time token
is swapped for a session cookie. Demo mode uses `--insecure` and refuses hosts
other than loopback.

A token kept in the session was debated. The owner calls the change easy and
down the lane.

## Options

| Option | Issues | Impacts |
|---|---|---|
| A. No login on loopback only, with a Host allowlist and an explicit flag | Any local process of the same user can read the record; a hostile page needs the Host check to fail | No friction. The record is as exposed as the user's files. |
| B. One-time token printed at start, exchanged for an HttpOnly session cookie | Token handling and session lifetime; the debate the owner remembers | Protects against other local users and stray pages. Some friction. |
| C. Unix socket with peer credentials | A browser cannot use a socket; CLI only | Strong local identity. No web UI on the socket. |
| D. Operating-system keychain | Platform-specific code | Strong, but a dependency per platform |

## Recommendation

A for loopback with a Host allowlist and a flag that names the exposure. B for
any TCP address. A can ship first. B is a later change with no data migration.

## Decision

Owner's words. Pending.

## Reason

Owner's words. Pending.

## Next steps

Choose A, B or A then B. Then the server flag and the UI entry point follow.
