# Horde

**Horde** is an invite-only peer-to-peer GPU compute substrate for AI studios. Studios call the HTTP API. Operators use a localhost browser UI (Host / Nodes / Jobs / Monitor) — not a built-in AI studio.

There is no cryptocurrency and no spendable credits. Soft reputation is a local score among invite-trusted peers only.

Copyright (c) 2026 Adam Webber.

Licensed under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0).

## Wiki pages

| Page | What it covers |
|------|----------------|
| [[Getting-Started]] | Install Rust, build, set passphrase, first run, open the UI |
| [[Three-Machine-Mesh]] | Example story: install on a first host, then invite two more computers |
| [[Operations]] | Day-to-day how-to: Host, Nodes, Jobs, Monitor, drain, mute, templates, export, diagnostics, shortcuts |
| [[API]] | HTTP endpoint overview for operators and studio integrators |
| [[Troubleshooting]] | Join diagnostics and common setup checks |

## Source in the repo

Canonical docs live on `main` in the project repository:

- [README](https://github.com/horde-ai-project/horde-ai-project/blob/main/README.md)
- [INSTALL](https://github.com/horde-ai-project/horde-ai-project/blob/main/docs/INSTALL.md)
- [GETTING_STARTED](https://github.com/horde-ai-project/horde-ai-project/blob/main/docs/GETTING_STARTED.md)
- [OPERATIONS](https://github.com/horde-ai-project/horde-ai-project/blob/main/docs/OPERATIONS.md)
- [API guide](https://github.com/horde-ai-project/horde-ai-project/blob/main/docs/api/README.md)
- [OpenAPI 3](https://github.com/horde-ai-project/horde-ai-project/blob/main/docs/api/openapi.yaml)

## Quick facts

- Default HTTP bind: `http://127.0.0.1:8787`
- Operator UI: `http://127.0.0.1:8787/ui/`
- Bundled help in a running node: `http://127.0.0.1:8787/ui/help/`
- Mesh listen address is separate from the HTTP API
- Mesh is invite-bounded by default; public DHT is an explicit opt-in stub

Replace placeholders such as `<api_key>` and `<set-your-own-passphrase>` with your own values. Never put real secrets in docs or commits.
