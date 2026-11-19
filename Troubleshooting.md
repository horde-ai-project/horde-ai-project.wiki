# Troubleshooting

Short checks when something will not start, join, or answer. Full day-to-day how-to: [[Operations]]. Install and first run: [[Getting-Started]].

Copyright (c) 2026 Adam Webber.

## Health and API key

1. Confirm the process is up:

```bash
curl -s http://127.0.0.1:8787/health
curl -s http://127.0.0.1:8787/v1/meta
```

2. Authenticated routes need `Authorization: Bearer <api_key>`. Copy the studio API key from the startup log (`horde.log` or console). Paste it in the operator UI top bar → **Save**.

3. If the UI shows **API unreachable**, destructive actions stay frozen until `horde-api` responds again. Start the binary with the host scripts or `cargo run -p horde-api` — the browser cannot start it.

4. Wrong or missing `HORDE_PASSPHRASE` for an existing `HORDE_DATA_DIR` will fail to unlock the keystore. Use the same passphrase you used when that data directory was created.

## Mesh bind vs HTTP bind

Mesh traffic uses a **separate** listen address from `HORDE_BIND`.

- Set startup default with `HORDE_MESH_BIND`, **or**
- While running: **Host → Mesh bind** / **Nodes → Set bind**, or `POST /v1/admin/mesh/bind`

Check the live redacted view (passphrase is never included):

```bash
curl -s http://127.0.0.1:8787/v1/admin/config \
  -H "Authorization: Bearer <api_key>"
```

Look for `mesh_enabled` and `mesh_bind`.

When joining, `peer_addr` must be the inviter’s **mesh** address, not the HTTP API address.

## Why can’t I join? (diagnostics)

**Host → Why can’t I join?** runs pre-connect checks: API key presence, mesh bind, peer address parse, invite validity on this node, and clock skew vs the server.

```bash
curl -s -X POST http://127.0.0.1:8787/v1/admin/diagnostics/join \
  -H "Authorization: Bearer <api_key>" \
  -H 'Content-Type: application/json' \
  -d '{"peer_addr":"127.0.0.1:9797","token":"<invite_token>","client_time":"2026-11-19T12:00:00Z"}'
```

Common join mistakes:

| Symptom / mistake | What to check |
|-------------------|----------------|
| Invite expired | Mint again (Nodes → Mint invite / Renew); copy plaintext once |
| Wrong peer address | Use inviter mesh bind, not `HORDE_BIND` |
| Mesh not bound | Apply bind on Host or Nodes, or set `HORDE_MESH_BIND` at start |
| Bootstrap only | Bootstrap peers are publish-only; soft trust still needs invite join |
| Clock skew | Align system clocks; diagnostics reports skew vs server |

Two-node loopback demo: `./scripts/demo-two-node.sh`.

## Mute vs block vs drain

| Action | Effect |
|--------|--------|
| **Mute** | Soft-pause accepting inbound jobs from one peer; mesh session kept |
| **Blocklist** | Deny peer; overrides soft reputation |
| **Drain** | Stop accepting new jobs; finish in-flight; then process exits |

## Soft reputation reminders

- Local and non-transferable — not credits or currency.
- Never replaces your local blocklist.
- No effect in local-only mode (no mesh).

## Safety

- Keep the admin HTTP API on loopback unless you know what you are doing.
- Treat `HORDE_PASSPHRASE`, API keys, and invite plaintext as secrets. Placeholders only in docs.
- Public DHT is off by default and does not discover public peers even when opted in as a stub.

## Related

- [[Operations]] — Host, Nodes, Jobs, Monitor
- [[API]] — endpoint tables and OpenAPI link
- [OPERATIONS.md](https://github.com/horde-ai-project/horde-ai-project/blob/main/docs/OPERATIONS.md) in the repo
