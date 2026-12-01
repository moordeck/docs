# MCP Server, Machine Discovery & Agent Integration

Moordeck implements open agent discovery standards (`Content-Signal`, `Accept: text/markdown`, RFC 9727 `api-catalog`, Streamable HTTP MCP, and Agent Skills Discovery v0.2.0) across `https://moordeck.com`, paired with a 12-tool Local MCP runtime (`http://127.0.0.1:9112/mcp` and stdio `mdk mcp`) inside Moordeck Desktop and `mdkd`.

---

## 1. Local Zero-CDP MCP Runtime (`http://127.0.0.1:9112/mcp` / `mdk mcp`)

Connect Claude Code, Cursor, Codex, or OpenClaw directly to local isolated workspaces over kernel-native IPC (zero exposed DevTools ports), with offscreen SoM screenshots, HTTP 423 human takeover fences, NetTap `curl_cffi` handoff, and deterministic zero-LLM Flows. See [moordeck/skills](https://github.com/moordeck/skills) for complete skill definitions and framework providers.

---

## 2. Public Streamable HTTP MCP Server (`https://moordeck.com/mcp`)

Connect any MCP-compatible client (Claude Code, Cursor, Codex CLI, or custom agents) using the public stateless endpoint:

```json
{
  "mcpServers": {
    "moordeck": {
      "type": "streamable-http",
      "url": "https://moordeck.com/mcp"
    }
  }
}
```

### Exposed Read-Only Tools

- `moordeck_inspect_ip`: Audit an HTTP/HTTPS/SOCKS5 proxy or caller IP for RIR allocation, DNSBL, ASN risk, and timezone/locale alignment.
- `moordeck_check_ai_env`: Evaluate outbound region consistency signals and AI endpoint reachability (`Claude API`, `Claude Web`, `OpenAI`, `Gemini`).
- `moordeck_get_releases`: Retrieve latest signed desktop installer URLs, SHA-256 digests, and signed isolated Chromium kernel release manifests.
- `moordeck_estimate_plan`: Recommend the lowest-cost Moordeck plan (`Free`, `Founding Solo`, `Pro`, `Team`) for given workspace counts, seats, and cloud sync needs.
- `moordeck_get_local_api_guide`: Return Playwright TS/Python CDP code, `mdk` CLI commands, and loopback `http://127.0.0.1:9112` endpoints.

All 5 public MCP tools declare `readOnlyHint: true`, `destructiveHint: false`, and `idempotentHint: true`. Discovery and read-only tools execute without credentials; outbound network inspection tools apply per-IP sliding-window rate limits and private-network egress filtering.

---

## 3. Discovery Endpoints

| Standard | URL |
|---|---|
| `llms.txt` Index | <https://moordeck.com/llms.txt> |
| Extended Reference (`llms-full.txt`) | <https://moordeck.com/llms-full.txt> |
| Agent Skill (`SKILL.md`) | <https://moordeck.com/skill.md> |
| Auth Documentation (`auth.md`) | <https://moordeck.com/auth.md> |
| OpenAPI 3.1 Specification | <https://moordeck.com/api/v1/openapi.json> |
| RFC 9727 API Catalog | <https://moordeck.com/.well-known/api-catalog> |
| MCP Server Card | <https://moordeck.com/.well-known/mcp/server-card.json> |
| Agent Skills Index (v0.2.0) | <https://moordeck.com/.well-known/agent-skills/index.json> |

---

## 4. Markdown Content Negotiation

Every public page on `moordeck.com` (in both English `/` and Chinese `/zh`) returns structured Markdown when requested with `Accept: text/markdown`, or directly via `.md` sibling paths:

```bash
curl -s -H "Accept: text/markdown" https://moordeck.com/pricing
curl -s https://moordeck.com/zh/pricing.md
```
