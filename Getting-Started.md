# Getting started

One page to go from zero to a running Horde node. For a plain-language story that continues from here to **two more computers** on an invite mesh, see [[Three-Machine-Mesh]]. For full install notes (Windows + Linux, env table, mesh safety), see [INSTALL.md in the repo](https://github.com/horde-ai-project/horde-ai-project/blob/main/docs/INSTALL.md). Day-to-day tasks: [[Operations]]. Endpoint reference: [[API]].

Copyright (c) 2026 Adam Webber.

## What Horde is

Invite-bounded **P2P GPU compute** for AI studios. Studios call the HTTP API. Horde ships a **localhost operator UI** (Host / Nodes / Jobs / Monitor) — not an AI studio — and does not use cryptocurrency.

## 1. Install Rust

Get a stable toolchain from [https://rustup.rs](https://rustup.rs), then confirm:

```bash
cargo --version
```

On Linux you may also need a C linker and build tools (for example `build-essential` on Debian/Ubuntu).

## 2. Clone and build

```bash
git clone https://github.com/horde-ai-project/horde-ai-project.git
cd horde-ai-project
cargo check --workspace
cargo test --workspace
```

GPU hardware is **not** required for install, build, or stub tests.

## 3. Set `HORDE_PASSPHRASE` and run

`HORDE_PASSPHRASE` is **required**. There is no embedded default. Pick your own passphrase; never commit it. Use the **same** passphrase whenever you reopen an existing data directory.

Copy the example env file locally (`.env` is gitignored):

```bash
cp .env.example .env
# edit .env — set HORDE_PASSPHRASE=<set-your-own-passphrase>
```

**Windows (PowerShell):**

```powershell
$env:HORDE_PASSPHRASE = '<set-your-own-passphrase>'
$env:HORDE_DATA_DIR = './horde-data'
$env:HORDE_BIND = '127.0.0.1:8787'
cargo run -p horde-api
```

**Linux (bash):**

```bash
export HORDE_PASSPHRASE='<set-your-own-passphrase>'
export HORDE_DATA_DIR=./horde-data
export HORDE_BIND=127.0.0.1:8787
cargo run -p horde-api
```

Or use the host launcher scripts (they load `.env`, write `horde.pid` / `horde.log`):

```bash
./scripts/horde-start.sh
# optional: HORDE_OPEN_BROWSER=1 ./scripts/horde-start.sh
./scripts/horde-stop.sh
```

```powershell
.\scripts\horde-start.ps1
# optional: .\scripts\horde-start.ps1 -OpenBrowser
.\scripts\horde-stop.ps1
```

The browser **cannot** start or stop the binary. The passphrase is never accepted over HTTP.

Copy the studio API key from the startup log (`horde.log` or console). Check liveness:

```bash
curl -s http://127.0.0.1:8787/health
curl -s http://127.0.0.1:8787/v1/meta
```

Open the operator UI at `http://127.0.0.1:8787/ui/` and paste the API key in the top bar → **Save**. A dismissible first-run checklist walks bind → mint → join → submit.

## Useful environment variables

| Variable | Required | Meaning |
|----------|----------|---------|
| `HORDE_PASSPHRASE` | **yes** | Unlocks / creates the local encrypted keystore |
| `HORDE_DATA_DIR` | no | Data directory (default `./horde-data`) |
| `HORDE_HOSTNAME` | no | Friendly host label |
| `HORDE_BIND` | no | HTTP API bind (default `127.0.0.1:8787`) |
| `HORDE_MESH_BIND` | no | **Startup** mesh listen address; omit for local-only. Override while running via UI or API |
| `HORDE_BOOTSTRAP_PEERS` | no | Comma-separated publish-only peer addresses |
| `HORDE_PUBLIC_DHT` | no | Set `1` only to opt into the public DHT stub (default off) |
| `HORDE_UI_DIR` | no | Path to operator UI assets (default: resolve `./ui`) |
| `HORDE_OPEN_BROWSER` | no | `1` / `true` opens the UI when using start scripts |

The `horde` binary does not auto-load `.env`. Export variables in your shell, or use `scripts/horde-start.*` which source `.env` when present.

## 4. Call the API

Authenticated routes need:

`Authorization: Bearer <api_key>`

Example job (local stub):

```bash
curl -s -X POST http://127.0.0.1:8787/v1/jobs \
  -H "Authorization: Bearer <api_key>" \
  -H 'Content-Type: application/json' \
  -d '{
    "fingerprint": {
      "model_id": "stub/echo",
      "revision_hash": "deadbeefcafebabe",
      "precision": "fp16"
    },
    "kind": "stub_echo",
    "payload": "hello horde",
    "routing": "local"
  }'
```

Every job must pin `model_id` + `revision_hash`.

## 5. Optional: join an invite mesh

Mesh traffic uses its **own** listen address (not `HORDE_BIND`).

### Set the mesh bind

**At start (env default):**

```bash
export HORDE_MESH_BIND=127.0.0.1:9797
```

Omit it to stay in local-only mode until you enable mesh later.

**While Horde is already running (no process restart):**

1. Open `http://127.0.0.1:8787/ui/` and paste your API key.
2. On **Host**, use **Mesh bind** → enter `host:port` (for example `127.0.0.1:0` or `0.0.0.0:9100`) → **Apply bind**.
3. Or on **Nodes**, use **Set bind** the same way.

Same change over HTTP:

```bash
curl -s -X POST http://127.0.0.1:8787/v1/admin/mesh/bind \
  -H "Authorization: Bearer <api_key>" \
  -H 'Content-Type: application/json' \
  -d '{"bind":"127.0.0.1:0"}'
```

`HORDE_MESH_BIND` is only the **startup** default. A runtime bind overrides it for the running process. Host status reads redacted `GET /v1/admin/config` (current `mesh_bind` / `mesh_enabled`). The passphrase is never sent or shown over HTTP.

### Invite and dial

1. Inviter mints `purpose: "mesh_join"` via `POST /v1/admin/invites` (or Nodes → Mint invite).
2. Joiner dials `POST /v1/admin/mesh/join` with the peer mesh address and invite token.
3. Bootstrap peers are publish-only; invite join is still required for soft trust.

Quick demo script: `./scripts/demo-two-node.sh`.

## Where next

| Page / doc | Use when |
|------------|----------|
| [[Three-Machine-Mesh]] | Example story: first host + two joiners |
| [[Operations]] | Host, Nodes, Jobs, Monitor, drain, mute, export, diagnostics |
| [[API]] | Endpoint overview and OpenAPI link |
| [[Troubleshooting]] | Join checks and common failures |
| [INSTALL.md](https://github.com/horde-ai-project/horde-ai-project/blob/main/docs/INSTALL.md) | Full install notes in the repo |

## Safety reminders

- Keep the admin HTTP API on loopback unless you know what you are doing.
- Treat `HORDE_PASSPHRASE`, API keys, and invite plaintext as secrets.
- Soft reputation never replaces your local blocklist.
