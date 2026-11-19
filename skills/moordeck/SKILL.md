---
name: moordeck-browser-and-diagnostics
description: Inspect proxy IP purity and AI environment readiness via Moordeck's stateless cloud APIs/MCP (https://moordeck.com/mcp), look up verified desktop/kernel releases, estimate Moordeck plan pricing, and drive local isolated anti-detect browser profiles via Playwright CDP or mdk CLI.
---

# Moordeck Browser & Diagnostics Skill

Use this skill when an agent needs to:
1. Audit an HTTP/HTTPS/SOCKS5 proxy IP or outbound network environment for RIR native ownership, DNSBL listings, ASN risk, and AI platform readiness (Claude, OpenAI, Gemini).
2. Retrieve verified Moordeck Desktop, `mdk` CLI, or anti-detect Chromium kernel versions and SHA-256 checksums.
3. Recommend an optimal Moordeck tier (`Free`, `Founding Solo`, `Pro`, `Team`) based on profile count, team seats, and cloud sync requirements.
4. Automate isolated anti-detect Chromium profiles locally via `http://127.0.0.1:9112` and `chromium.connectOverCDP(wsEndpoint)`.

## 1. Connect via Streamable HTTP MCP (Recommended)

Endpoint: `https://moordeck.com/mcp`
Authentication: open read-only discovery and stateless tools; zero API key required.

Exposed read-only tools:

| Tool | Inputs | Output |
|---|---|---|
| `moordeck_inspect_ip` | `{ "proxyUrl"?: string, "proxyProtocol"?: "http" | "https" | "socks5" }` | IP purity score (0-100), RIR prefix/allocation, DNSBL hits, PTR class, security signals, recommended timezone & locale |
| `moordeck_check_ai_env` | `{ "proxyUrl"?: string, "proxyProtocol"?: "http" | "https" | "socks5" }` | Outbound IP assessment, AI platform reachability (`claude_api`, `claude_web`, `openai`, `gemini`), wire leak hints |
| `moordeck_get_releases` | `{ "channel"?: "stable" | "beta" }` | Latest macOS ARM64 DMG / Linux x86_64 runner versions, URLs, SHA-256 digests, and kernel manifest metadata |
| `moordeck_estimate_plan` | `{ "profileCount": number, "seatCount"?: number, "needsCloudSync"?: boolean, "billingCycle"?: "annual" | "monthly" }` | Recommended tier, annual/monthly USD breakdown, extra seat/profile pack counts |
| `moordeck_get_local_api_guide` | `{ "topic"?: "quickstart" | "endpoints" | "cli" | "all" }` | Copy-ready Playwright TS/Python CDP code, `mdk` CLI commands, and `127.0.0.1:9112` endpoint reference |

### Quick MCP JSON-RPC Test

```bash
curl -sS -X POST https://moordeck.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## 2. Direct Stateless REST Endpoints

- `POST https://moordeck.com/api/v1/ip/inspect` with JSON `{ "proxyUrl": "socks5://user:pass@host:1080" }`
- `POST https://moordeck.com/api/v1/ai-check/inspect` with JSON `{ "proxyUrl": "http://user:pass@host:8080" }`
- `GET https://moordeck.com/api/v1/releases/client/latest.json?channel=stable`
- `GET https://moordeck.com/api/v1/releases/kernels/manifest.json?channel=stable`
- `GET https://moordeck.com/api/v1/openapi.json`

Private, loopback, loopback-mapped IPv6, and CGNAT proxy hosts are blocked by origin egress validation. Rate limits apply per client IP (`429` with `Retry-After`).

## 3. Drive Local Browser Profiles via Playwright CDP

When Moordeck Desktop or `mdkd` is running locally on `http://127.0.0.1:9112`:

```ts
import { chromium } from 'playwright'

const startRes = await fetch('http://127.0.0.1:9112/api/v1/browser/start', {
  method: 'POST',
  headers: {
    'content-type': 'application/json',
    authorization: `Bearer ${process.env.MOORDECK_API_KEY}`,
  },
  body: JSON.stringify({ serialNumber: 1, cdp: true }),
})
if (!startRes.ok) throw new Error(`Start failed: ${startRes.status}`)
const { wsEndpoint } = await startRes.json()

const browser = await chromium.connectOverCDP(wsEndpoint)
const context = browser.contexts()[0] ?? (await browser.newContext())
const page = await context.newPage()
await page.goto('https://moordeck.com/check')
```

## 4. Machine-Readable Markdown Pages

Request any public page with `Accept: text/markdown` or append `.md`:
- `https://moordeck.com/index.md` (or `https://moordeck.com/zh/index.md`)
- `https://moordeck.com/pricing.md`
- `https://moordeck.com/docs.md`
- `https://moordeck.com/download.md`
