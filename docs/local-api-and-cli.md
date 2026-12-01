# Local API & `mdk` CLI Reference

Canonical web documentation: <https://moordeck.com/docs>

Moordeck Desktop and the Linux headless daemon (`mdkd`) expose a standard HTTP REST Local API and 12-tool Local MCP server on `http://127.0.0.1:9112`. Pass `Authorization: Bearer <MOORDECK_API_KEY>` (available inside the desktop client).

---

## Quickstart Examples

### Playwright (TypeScript)

```ts
import { chromium } from 'playwright'

const res = await fetch('http://127.0.0.1:9112/api/v1/browser/start', {
  method: 'POST',
  headers: {
    'content-type': 'application/json',
    authorization: `Bearer ${process.env.MOORDECK_API_KEY}`,
  },
  body: JSON.stringify({ serialNumber: 1, cdp: true }),
})
const { wsEndpoint } = await res.json()
const browser = await chromium.connectOverCDP(wsEndpoint)
```

### Playwright (Python)

```python
import os
import requests
from playwright.sync_api import sync_playwright

res = requests.post(
    "http://127.0.0.1:9112/api/v1/browser/start",
    headers={"Authorization": f"Bearer {os.environ['MOORDECK_API_KEY']}"},
    json={"serialNumber": 1, "cdp": True},
).json()

with sync_playwright() as p:
    browser = p.chromium.connect_over_cdp(res["wsEndpoint"])
```

### cURL

```bash
curl -s -X POST http://127.0.0.1:9112/api/v1/browser/start \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $MOORDECK_API_KEY" \
  -d '{"serialNumber": 1, "cdp": true}'
```

---

## Endpoint Reference (`http://127.0.0.1:9112`)

| Methods | Path | Description |
|---|---|---|
| `POST` | `/mcp` | 12-tool Streamable HTTP Local MCP server (Zero-CDP Native IPC, SoM, Flows, NetTap) |
| `POST` | `/api/v1/browser/start` | Launch an isolated workspace (`mode: "agent"` or `cdp: true`) and return session endpoints |
| `POST` | `/api/v1/browser/stop` | Gracefully close a browser window and save local state |
| `GET` | `/api/v1/browser/active` | List running browser windows and active endpoints |
| `POST` | `/api/v1/browser/arrange` | Tile or arrange open desktop windows (`grid`, `columns`) |
| `GET`, `POST`, `DELETE` | `/api/v1/profiles` | List, create, or delete isolated browser workspaces |
| `GET`, `POST`, `DELETE` | `/api/v1/groups` | Manage workspace organization groups |
| `GET`, `POST`, `DELETE` | `/api/v1/proxies` | Store and manage HTTP, HTTPS, and SOCKS5 proxies |
| `GET`, `POST`, `PATCH`, `DELETE` | `/api/v1/extensions` | Configure default browser extensions |
| `GET` | `/api/v1/status` | Read local daemon health, active count, and plan concurrency |
| `GET`, `POST` | `/api/v1/browser/check` | Run built-in environment & alignment verification |

---

## `mdk` CLI Cheatsheet

```bash
# Check client & signed isolated Chromium kernel updates
mdk updates check && mdk kernels update

# Launch workspace #1 in Zero-CDP agent mode with NetTap tracing
mdk browser start --serial 1 --mode agent --trace-net --json

# Launch workspace #1 in headed mode with Playwright CDP enabled
mdk browser start --serial 1 --cdp --headless false

# Tile open windows into a 2-column grid
mdk browser arrange --layout grid --columns 2

# Stop workspace #1 cleanly
mdk browser stop --serial 1
```
