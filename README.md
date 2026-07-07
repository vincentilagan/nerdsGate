# Nerds Gate Relay Server

Nerds Gate is the public relay for **Nerds Portal Internet Mode**.

It lets two Nerds Portal users communicate internationally by connecting outbound to the same Gate server:

```text
User A Nerds Portal
  -> outbound WebSocket
Nerds Gate public server
  <- outbound WebSocket
User B Nerds Portal
```

This avoids the usual router problem. Users do not need LAN, ngrok, or per-user port forwarding.

## What This Is

- Public WebSocket relay for Nerds Portal
- Routes messages by `+153` Nerds Number
- Works with Render, VPS, or any Python-capable web host
- Designed for `ws://` testing and `wss://` production
- No external Python packages required

## What This Is Not

- Not a full social network backend
- Not permanent storage
- Not a database
- Not a replacement for client-side identity or encryption

The Gate routes traffic. Nerds Portal clients keep their own identity and device data.

## Files

```text
nerds_gate.py    Nerds Gate relay server
render.yaml      Render Blueprint config
README.md        GitHub README
```

For the Luci OS app, copy `nerdsPortal.vx` into:

```text
Vinx-Desktop\programfiles\
```

## Quick Local Test

Run the Gate:

```bash
python nerds_gate.py --host 0.0.0.0 --port 15300
```

In Nerds Portal:

```text
Network > Mode: Internet Mode
Gate URL: ws://YOUR_SERVER_IP:15300/ws
Connect Gate
```

For local testing on the same machine:

```text
ws://127.0.0.1:15300/ws
```

## Deploy On Render

1. Create a GitHub repository, for example `Nerds-Gate`.
2. Upload:

```text
nerds_gate.py
render.yaml
README.md
```

3. Open Render.
4. Create a new Blueprint or Web Service from the GitHub repo.
5. Use these settings if creating manually:

```text
Runtime: Python
Build Command: python -m py_compile nerds_gate.py
Start Command: python nerds_gate.py
```

Render provides the `PORT` environment variable automatically, and `nerds_gate.py` uses it.

After deploy, Render gives you a URL like:

```text
https://nerds-gate.onrender.com
```

Use this in Nerds Portal:

```text
wss://nerds-gate.onrender.com/ws
```

## Render Free Plan Note

Render free web services may sleep when idle. If the Gate is sleeping, the first connection can take about a minute while Render wakes it up.

For always-online use, run Nerds Gate on a paid Render instance, a VPS, or another always-on server.

## Nerds Portal Modes

```text
LAN Mode
  Direct local discovery and direct HTTP messaging.

Internet Mode
  Sends through Nerds Gate only.

Hybrid Auto Mode
  Tries LAN direct first, then falls back to Nerds Gate.
```

## Current MVP Features

- Register online `+153` number
- Keep WebSocket connection open
- Route messages to target `+153` number
- Basic private room code scaffold
- Online list endpoint through Gate protocol

## Planned

- File chunk relay
- Public live feed list
- Private live room approval
- Live stream signaling
- Client-side encryption layer

## Security Model

Nerds Gate should be treated as a router, not the owner of user identity.

Recommended design:

- Nerds Portal owns device identity
- Nerds Portal owns private keys
- Gate routes messages only
- Private content should be encrypted client-side
- Gate should not impersonate users

## License

Prototype by Vincent Ilagan for Luci OS / Nerds Portal.
