# ADR-0048: Cross-origin reads of the public documents

- Status: Accepted
- Date: 2026-11-22
- Drafted by: agent (OpenCode, DeepSeek V4.1 Flash 1017)

## Context

The server publishes its contract at `GET /openapi.json` and the specification
at `GET /specification`. Both are public, read-only, embedded in the binary and
hold no record data. They answer without a credential, as the context document
does.

An agent that runs in a browser on another origin cannot read them today: the
handler's Origin guard answers 403 to a request whose `Origin` is not the
server's own, and no CORS header is sent. The guard exists for changes and for
the owner's API; these two documents are not personal and are not changes.

The task allowed `Access-Control-Allow-Origin: *` "only if you judge it safe".
The reviewer refuses it as a security decision without an ADR. The code keeps
the guard and sends no CORS header until the owner decides.

## Options

| Option | Issues | Impacts |
|---|---|---|
| A: no CORS, keep the Origin guard | A browser agent on another origin cannot read the documents; server-side agents, curl and the same origin can | No security change; the public documents are less useful to a browser agent |
| B: wildcard CORS and skip the Origin guard for the two paths | Any page may read the two documents; they hold no record data and need no credential; the guard stays for every other path | Browser agents can read the contract and the specification; no cookies or personal data cross |
| C: an allow-list of agent origins | The agent's origin is unknown; the list would need an owner action for every agent | The most restrictive and the least useful |

## Recommendation

B, limited to `GET /openapi.json` and `GET /specification`: a wildcard
`Access-Control-Allow-Origin: *`, no `Access-Control-Allow-Credentials`, and
the Origin guard skipped for those two paths only. The documents are public,
read-only and hold no personal data; a browser agent is the reader the brief
targets. The guard and CORS stay unchanged for every other route.

If the owner prefers no cross-origin reads, A is the current behaviour and
needs no code change.

## Decision

A: no CORS, keep the Origin guard. A browser agent on another origin cannot
read the two public documents for now.

## Reason

The owner's words, 2026-11-22: "A is sufficient for now. We'll see later for
more elaborate CORS."

## Next steps

- If B: skip the Origin guard for the two paths, set the CORS header in the
  document reply, and add the cross-origin test: 200 with the header for the
  two paths, 403 for `/server`.
- If A: keep the current code and the test that another origin meets the
  guard.
