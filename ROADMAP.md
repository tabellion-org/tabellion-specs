# Roadmap

- Deployment modes, updating ADR-0016: a demo `compose.yaml` running `tabellion serve --insecure` (no login, discreet "Demo mode: not for production" banner, published on `127.0.0.1` only, requests refused unless `Host` is `localhost`, `127.0.0.1` or `[::1]`); production setups as infrastructure as code, with login and HTTPS.
- Development image: a Docker image kept locally with the design and build tools installed (Go, oapi-codegen, a YAML and OpenAPI validator), so that checking the contract does not download and install them on every run.
- JS client of the API: a reusable library, MIT, that the web UI uses. Spike of the data view: [task](.tasks/20261109-spike-ui-grid.md).
- Search without embeddings: indexed search, the user's agent turns text into terms. Options and impacts: [task](.tasks/20261109-search-without-embeddings.md).
