# Example user story: three computers on an invite mesh

This walkthrough follows **you** from download and install through a small invite-only mesh: **Computer A** (first host) plus **Computer B** and **Computer C** (two joiners). Facts match [[Getting-Started]], [[Operations]], and the repo install docs. No invented features.

Copyright (c) 2026 Adam Webber.

Horde is invite-only P2P GPU compute for AI studios. Licensed under [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). There is no cryptocurrency and no spendable credits.

Replace placeholders such as `<set-your-own-passphrase>`, `<api_key>`, `<invite_token>`, and `<computer-a-lan-ip>` with your own values. Never put real secrets in docs or commits.

---

## What you will end up with

| Computer | Role |
|----------|------|
| **A** | First host — you install here first, bind the mesh, mint invites |
| **B** | Joiner — installs its own node, then joins A with an invite |
| **C** | Second joiner — same as B, with a **fresh** invite from A |

Each computer keeps its **own** data directory, passphrase, and localhost API key. Mesh traffic uses a **separate** listen address from the HTTP UI (`HORDE_BIND`). Soft trust comes from invite join — bootstrap peer lists alone do not grant it.

GPU hardware is **not** required for install, stub tests, or this story’s optional echo job.

---

## Part 1 — Download and install on Computer A

### 1. Install Rust

Get a stable toolchain from [https://rustup.rs](https://rustup.rs), then check:

```bash
cargo --version
```

On Linux you may also need a C linker and build tools (for example `build-essential` on Debian/Ubuntu).

### 2. Clone and build

```bash
git clone https://github.com/horde-ai-project/horde-ai-project.git
cd horde-ai-project
cargo check --workspace
cargo test --workspace
```

### 3. Set a passphrase and start Horde

`HORDE_PASSPHRASE` is required. There is no default. Pick your own; never commit it.

```bash
cp .env.example .env
# edit .env — set HORDE_PASSPHRASE=<set-your-own-passphrase>
```

Or export in the shell, then run:

```bash
export HORDE_PASSPHRASE='<set-your-own-passphrase>'
export HORDE_DATA_DIR=./horde-data
export HORDE_BIND=127.0.0.1:8787
cargo run -p horde-api
```

Windows (PowerShell) is the same idea with `$env:HORDE_PASSPHRASE = '<set-your-own-passphrase>'` and `cargo run -p horde-api`.

Or use the start scripts (they load `.env`):

```bash
./scripts/horde-start.sh
# optional: HORDE_OPEN_BROWSER=1 ./scripts/horde-start.sh
```

```powershell
.\scripts\horde-start.ps1
# optional: .\scripts\horde-start.ps1 -OpenBrowser
```

### 4. Open the operator UI and save the API key

1. Copy the studio API key from the startup log (`horde.log` or the console). Treat it like a password.
2. On Computer A, open `http://127.0.0.1:8787/ui/`.
3. Paste the key in the top bar → **Save**.

Quick check:

```bash
curl -s http://127.0.0.1:8787/health
```

You should see the Host / Nodes / Jobs / Monitor panels. A dismissible first-run checklist may appear; you can follow it or dismiss it.

---

## Part 2 — Turn on the mesh on Computer A

Mesh is off until you bind it. The mesh address is **not** the same as the HTTP address (`127.0.0.1:8787`).

**Option A — at start:** set `HORDE_MESH_BIND` before you start (for example `0.0.0.0:9797` so other machines on your network can dial in).

**Option B — while running (no restart):**

1. On **Host**, use **Mesh bind** (or **Nodes → Set bind**).
2. Enter a listen address such as `0.0.0.0:9797` → **Apply bind**.
3. Note the address joiners will dial: Computer A’s reachable host/IP plus that port (for example `<computer-a-lan-ip>:9797`). Port `0` asks the OS for a free port; the response shows the real one.

B and C must be able to reach that mesh address on your network. Keep the **admin HTTP API** on loopback (`127.0.0.1`) unless you know what you are doing — only the mesh listen needs to be reachable by peers.

Confirm on Host (or with redacted config):

```bash
curl -s http://127.0.0.1:8787/v1/admin/config \
  -H "Authorization: Bearer <api_key>"
```

Look for `mesh_enabled` and `mesh_bind`. The passphrase is never shown.

---

## Part 3 — Invite Computer B

Still on **Computer A**, open **Nodes**.

### Mint an invite for B

1. **Nodes → Mint invite**.
2. Purpose: `mesh_join`.
3. TTL in seconds (default 3600 is fine for a lab join).
4. Optional note (for example `computer-b`) → **Mint**.
5. Copy the plaintext token **once** — it is not shown again.
6. When mesh is bound, the UI also shows a **QR** and a copyable `horde://join?…` link, plus an expiry countdown. You can **Renew (re-mint)** if the invite expires.

Out-of-band, get that invite to whoever sits at Computer B (show the QR, send the `horde://` link, or paste the mesh address + token). Treat invite plaintext as a secret.

---

## Part 4 — Install and join on Computer B

### Install and start B’s own node

On Computer B, repeat the install steps: Rust, clone, build, set **B’s own** `HORDE_PASSPHRASE` and data directory, start `horde-api`, open `http://127.0.0.1:8787/ui/` on **B**, paste **B’s** API key from **B’s** startup log.

Do not reuse A’s data directory or assume A’s API key works on B.

Optionally bind mesh on B as well (Host → Mesh bind) if you want B reachable as a mesh peer for later joins; joining A only requires dialing **A’s** mesh address.

### Join A’s mesh

On **Computer B → Nodes → Join with invite**:

1. Paste the `horde://join?…` link from A, **or** scan/use the QR if that is easier, **or** fill in:
   - Peer mesh address: A’s mesh bind as B can reach it (for example `<computer-a-lan-ip>:9797`) — **not** A’s HTTP UI address.
   - Token: `<invite_token>` from A’s mint.
2. Click **Join**.

If join fails, on A use **Host → Why can’t I join?** (diagnostics) or see [[Troubleshooting]].

---

## Part 5 — Invite and join Computer C

Same pattern, with a **new** invite:

1. On **Computer A → Nodes → Mint invite** again (`mesh_join`, optional note `computer-c`). Copy the new plaintext / QR / `horde://` link once.
2. On **Computer C**, install, start, save C’s own API key in C’s UI.
3. On **C → Nodes → Join with invite**, use A’s mesh address and C’s invite (QR, `horde://`, or paste).

You now have three machines: A invited B, A invited C.

---

## Part 6 — Verify the mesh

On any of the three computers (with that computer’s API key saved):

1. Open **Nodes → Refresh mesh**.
2. Check bind, peers, and related status.
3. Open **Nodes → Mesh health** for per-peer last-seen / RTT (read-only).
4. Optionally open **Monitor** for collective overview and recent jobs.

You should see the other invite-trusted peers listed. Soft reputation scores are local and non-transferable — not money. Local blocklists always win over soft scores.

---

## Part 7 — Optional: submit a first job

On Computer A (or B/C), open **Jobs → Submit**:

1. Kind: `stub_echo` is a safe first check.
2. Routing: `local` exercises this node only; `mesh` or `auto` can involve invite peers once the mesh is up.
3. Fill required fingerprint fields (`model_id` + `revision_hash`) and a small payload → **Submit job**.
4. Use **Track job → Poll** (and **Result** when it succeeds).

Example (on the computer whose API key you use):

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

Every job must pin `model_id` and `revision_hash`.

---

## Reminders that save pain

- **HTTP vs mesh:** UI stays on `http://127.0.0.1:8787` per machine; join uses the inviter’s **mesh** address.
- **One invite per joiner (recommended):** mint separately for B and C; copy plaintext once; renew if expired.
- **Bootstrap peers** (if you set them) are publish-only — they do not replace invite join.
- **Mute** pauses accepting inbound jobs from a peer; **blocklist** denies; neither is required for this story.
- Public DHT stays **off** unless you explicitly opt in; invite join remains the normal path.
- Keep admin HTTP on loopback; treat passphrases, API keys, and invite plaintext as secrets.

Same-machine loopback practice (two processes on one box) is covered by `./scripts/demo-two-node.sh` in the repo — useful before you move to three physical computers.

## Where next

| Page | Use when |
|------|----------|
| [[Getting-Started]] | Shorter zero-to-running checklist |
| [[Operations]] | Host, Nodes, Jobs, Monitor, drain, mute, export, diagnostics |
| [[Troubleshooting]] | Join diagnostics and common mistakes |
| [[API]] | Endpoint tables and OpenAPI link |
