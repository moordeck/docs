> **This is the official Moordeck public documentation and agent integration repository.** The Moordeck desktop and cloud platform source code remains private.

# Moordeck: Local-First Isolated Browser Workspaces & AI Agent Runtime

[Moordeck](https://moordeck.com) provides local-first isolated Chromium workspaces with per-workspace proxies, encrypted local vaults, Zero-CDP Native IPC, a 12-tool Local MCP server (`http://127.0.0.1:9112/mcp` and `mdk mcp`), deterministic zero-LLM Flow replay, standard Local API (`http://127.0.0.1:9112`) and `mdk` CLI for Playwright / Puppeteer automation, optional envelope-encrypted team sync with exclusive lease locks, and free stateless browser environment (`/check`), proxy IP (`/ip`), and AI region readiness (`/ai-check`) diagnostics.

**Moordeck（中文版官网：[moordeck.com/zh](https://moordeck.com/zh)）** 是本地优先的隔离浏览器工作区与 AI Agent 运行时：免费单机免登录启动 5 个隔离工作区与单路 MCP / Local API，支持 Zero-CDP 原生 IPC、确定性 Flow 回放、团队信封加密云同步与独占租约锁，并开放免费无状态 82 项浏览器环境、代理 IP 与 AI 区域在线检测。

---

## Key Pages & Machine Entrypoints

| Resource | URL | Notes |
|---|---|---|
| **Website (EN / 中文)** | <https://moordeck.com> · <https://moordeck.com/zh> | Product overview & architecture |
| **AI Runtime & Zero-CDP MCP** | <https://moordeck.com/ai> · [moordeck/skills](https://github.com/moordeck/skills) | Native IPC (`fd 7/8`), 12-tool MCP, offscreen SoM & HTTP 423 handoff |
| **Download Desktop & CLI** | <https://moordeck.com/download> | Signed macOS DMG, Homebrew Cask, Linux x64 `mdkd` daemon, SHA-256 checksums |
| **Pricing & Plans** | <https://moordeck.com/pricing> | Free (\$0), Founding Solo (\$79), Pro (\$9/mo), Team (\$29/mo) |
| **Local API & CLI Docs** | <https://moordeck.com/docs> · [docs/local-api-and-cli.md](docs/local-api-and-cli.md) | Playwright, Python, cURL & `mdk` CLI reference |
| **82-Vector Environment Audit** | <https://moordeck.com/check> | Free stateless cross-realm, WebGL, WebRTC/DNS, wire & AI automation probes |
| **Proxy & Egress Audit** | <https://moordeck.com/ip> | Free HTTP/HTTPS/SOCKS5 RIR, DNSBL, ASN & timezone alignment check |
| **AI Region Readiness** | <https://moordeck.com/ai-check> | 12-dimension regional consistency & AI gateway reachability audit |
| **MCP Server (Streamable HTTP)** | <https://moordeck.com/mcp> · [docs/mcp-and-agents.md](docs/mcp-and-agents.md) | Public stateless MCP endpoint with 5 read-only tools |
| **Agent Discovery Files** | <https://moordeck.com/llms.txt> · [llms-full.txt](https://moordeck.com/llms-full.txt) · [SKILL.md](https://moordeck.com/skill.md) | Markdown docs (`Accept: text/markdown` supported on all public URLs) |
| **OpenAPI 3.1 & Catalog** | <https://moordeck.com/api/v1/openapi.json> · <https://moordeck.com/.well-known/api-catalog> | RFC 9727 linkset, MCP Server Card, Agent Skills Index v0.2.0 |
| **Releases & Homebrew** | [moordeck/releases](https://github.com/moordeck/releases) · [moordeck/homebrew-tap](https://github.com/moordeck/homebrew-tap) | `brew install --cask moordeck/tap/moordeck` |

---

## 30-Second Quickstart

### 1. Install on macOS (Apple Silicon)

```bash
brew install --cask moordeck/tap/moordeck
open -a Moordeck
```

### 2. Drive an Isolated Workspace from Playwright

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

### 3. Connect an AI Agent via MCP

- **Local 12-Tool Zero-CDP Runtime**: point MCP clients to `http://127.0.0.1:9112/mcp` or stdio `mdk mcp` (see [moordeck/skills](https://github.com/moordeck/skills)).
- **Public Cloud Diagnostics MCP**: add `https://moordeck.com/mcp` as a Streamable HTTP MCP server, or load [skills/moordeck/SKILL.md](skills/moordeck/SKILL.md).

---

## Documentation Index

- [Local API & `mdk` CLI Reference](docs/local-api-and-cli.md)
- [Diagnostic Tools Methodology (`/check`, `/ip`, `/ai-check`)](docs/diagnostics-methodology.md)
- [MCP Server, `llms.txt`, Content Negotiation & Agent Skills](docs/mcp-and-agents.md)
- [Pricing Plans, Local Encryption & Team Sync Security](docs/plans-and-security.md)
- [Moordeck Agent Skill (`SKILL.md`)](skills/moordeck/SKILL.md)
- [Changelog](CHANGELOG.md)
