---
name: moordeck
description: Operate isolated Moordeck browser workspaces safely with Zero-CDP native IPC control, 12-tool Local MCP, human handoff fences, NetTap tracing, deterministic Flows, and stateless cloud diagnostics (https://moordeck.com/mcp).
---

# Moordeck Isolated Browser & Diagnostics Skill

Use this skill when an agent needs to:
1. Operate local isolated Moordeck browser workspaces via the 12-tool Local MCP server (`http://127.0.0.1:9112/mcp` or stdio bridge `mdk mcp`) or `mdk` CLI using Zero-CDP native IPC.
2. Audit an HTTP/HTTPS/SOCKS5 proxy IP or outbound network environment for RIR native ownership, DNSBL listings, ASN risk, and AI platform readiness (Claude, OpenAI, Gemini) via `https://moordeck.com/mcp`.
3. Retrieve verified Moordeck Desktop, `mdk` CLI, or signed isolated Chromium kernel versions and SHA-256 checksums.
4. Recommend an optimal Moordeck tier (`Free`, `Founding Solo`, `Pro`, `Team`) based on workspace count, team seats, and cloud sync requirements.

---

## 1. Local Zero-CDP Agent Loop (`http://127.0.0.1:9112/mcp` or `mdk`)

1. **Check daemon health**:
   ```bash
   mdk doctor --json
   ```
2. **Launch an isolated Zero-CDP session** (`mode: "agent"` uses the Zero-CDP native IPC bridge on kernel `mc-155-v3+`, keeping `--remote-debugging-port` disabled):
   ```bash
   mdk browser start --serial 1 --mode agent --trace-net --json
   ```
   Optional guardrails: `--allowed-domains example.com,*.example.com`, `--background`.
3. **Inspect before acting** (snapshot + line diff + compact `@eN` refs):
   ```bash
   mdk page snapshot --serial 1 --interactive-only --diff --json
   ```
4. **Act through humanized input & deterministic batching**:
   ```bash
   mdk page click @e3 --serial 1 --json
   mdk page fill @e5 "query" --serial 1 --json
   mdk page press Enter --serial 1 --json
   ```
   Send multi-step flows in a single `mdk page run-batch` (or `moordeck_exec`) request.
5. **Respect Human-in-the-Loop Fences (`HTTP 423`)**:
   If Sentinel or the operator enters `human_takeover`, write operations return `423`. Call:
   ```bash
   mdk browser focus --serial 1 --json
   mdk handoff wait --serial 1 --json
   ```
   Resume only after the human releases control back to the agent.
6. **Convert to `curl_cffi` or replay deterministic Flows**:
   Full progressive-disclosure references (`page.md`, `net.md`, `security.md`) and framework providers live in [github.com/moordeck/skills](https://github.com/moordeck/skills).

---

## 2. Public Streamable HTTP MCP (`https://moordeck.com/mcp`)

- Endpoint: `https://moordeck.com/mcp`
- Authentication: open read-only discovery and stateless tools; zero API key required.

| Tool | Inputs | Output |
|---|---|---|
| `moordeck_inspect_ip` | `{ "proxyUrl"?: string, "proxyProtocol"?: "http" | "https" | "socks5" }` | Egress reputation score (0-100), RIR prefix/allocation, DNSBL hits, PTR class, security signals, recommended timezone & locale |
| `moordeck_check_ai_env` | `{ "proxyUrl"?: string, "proxyProtocol"?: "http" | "https" | "socks5" }` | Outbound IP assessment, AI platform reachability (`claude_api`, `claude_web`, `openai`, `gemini`), wire leak hints |
| `moordeck_get_releases` | `{ "channel"?: "stable" | "beta" }` | Latest macOS ARM64 DMG / Linux x86_64 daemon versions, URLs, SHA-256 digests, and signed kernel manifest metadata |
| `moordeck_estimate_plan` | `{ "profileCount": number, "seatCount"?: number, "needsCloudSync"?: boolean, "billingCycle"?: "annual" | "monthly" }` | Recommended tier, annual/monthly USD breakdown, extra seat/workspace pack counts |
| `moordeck_get_local_api_guide` | `{ "topic"?: "quickstart" | "endpoints" | "cli" | "all" }` | Copy-ready Playwright TS/Python CDP code, `mdk` CLI commands, and `127.0.0.1:9112` endpoint reference |

### Quick MCP JSON-RPC Test

```bash
curl -sS -X POST https://moordeck.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

---

## 3. Direct Stateless REST & Markdown Endpoints

- `POST https://moordeck.com/api/v1/ip/inspect` with JSON `{ "proxyUrl": "socks5://user:pass@host:1080" }`
- `POST https://moordeck.com/api/v1/ai-check/inspect` with JSON `{ "proxyUrl": "http://user:pass@host:8080" }`
- `GET https://moordeck.com/api/v1/releases/client/latest.json?channel=stable`
- `GET https://moordeck.com/api/v1/releases/kernels/manifest.json?channel=stable`
- `GET https://moordeck.com/api/v1/openapi.json`
- Request any public page with `Accept: text/markdown` or `.md` (`https://moordeck.com/index.md`, `https://moordeck.com/pricing.md`, `https://moordeck.com/docs.md`, `https://moordeck.com/download.md`).

Private, loopback, loopback-mapped IPv6, and CGNAT proxy hosts are blocked by origin egress validation. Rate limits apply per client IP (`429` with `Retry-After`).
