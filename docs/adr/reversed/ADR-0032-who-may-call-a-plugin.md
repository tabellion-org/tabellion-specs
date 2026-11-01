# ADR-0032: Who may call a plugin

- Status: Superseded by ADR-0038
- Date: 2026-11-01
- Drafted by: agent (Claude Code, claude-opus-5-5); decision and reason by owner

## Context

A plugin extends a person's instance, on a device or a server (specification, Section 2). The server routes every request to a plugin through its own address and authentication (4.10), and a plugin's features use the API as a client. Plugins only reach external services as declared endpoints (4.10, 7.1).

### Problem

Who may call a plugin, and with whose authority does a plugin call the server?

### Factors

- The authority over a record is its person, not a plugin.
- On a personal device, any program of the same user can read a secret kept for a plugin.
- Any web page open in the browser can send requests to a server on localhost.
- Simple adoption: no setup for the first steps (APR-0002).

## Options

| Option | Issues | Impacts |
|---|---|---|
| A. A plugin credential, issued by the server at initialization | A secret to keep; any program of the same user can read it | A plugin is an identity next to the person's |
| B. A plugin acts as the person: the server passes the authenticated person with each routed request; no plugin identity | A plugin is only as safe as the person's identification | No setup; one identity to secure; web pages stopped by HTTP checks on the server (specification, Section 10) |
| C. Mutual TLS between server and plugins | Certificates to issue and renew | Heavy for an extension of one's own instance |

## Recommendation

B.

## Decision

A plugin is a way to manipulate data and use the API in the person's instance, local or server. It acts as the person, with no identity of its own.

## Reason

A plugin offers limited security in itself: it is as strong as the person's identification process.

## Consequences

- Specification 4.10: the server passes the authenticated person with every request it routes to a plugin.
- Specification 7.2: initialization carries no credential.
- Specification 10: a server refuses changes a web page can send without a preflight, a foreign `Origin` and an unknown `Host`.

## Next steps

- To decide: how the server passes the person to a plugin, and how the plugin presents it to the API.
- Security review of these scenarios, including other OS users on a shared host.

## References

- [ADR-0016: GUI in the binary](../ADR-0016-gui-in-the-binary.md)
- [ADR-0028: Core and plugins as services](ADR-0028-core-and-plugins-as-services.md)
- [APR-0002: Simple adoption curve](../../apr/APR-0002-simple-adoption-curve.md)
- WHATWG, Fetch Standard, CORS protocol: <https://fetch.spec.whatwg.org/#http-cors-protocol>
