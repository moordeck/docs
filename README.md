> **This is the official Moordeck public documentation and agent integration repository.** The Moordeck desktop and cloud platform source code remains private.

# Moordeck: Local-First Multi-Account Anti-Detect Browser, Local API & Free Diagnostics

[Moordeck](https://moordeck.com) isolates hardware fingerprints, cookies, and proxy egress per browser profile with zero login required locally, exposes a standard loopback Local API (`http://127.0.0.1:9112`) and `mdk` CLI for Playwright / Puppeteer automation, provides optional envelope-encrypted cloud team sync with exclusive lease locks, and offers free stateless browser fingerprint (`/check`), proxy IP (`/ip`), and AI region readiness (`/ai-check`) checks.

**Moordeck（中文版官网：[moordeck.com/zh](https://moordeck.com/zh)）** 是本地优先的多账号防关联指纹浏览器：免费单机免登录启动 5 个独立环境与单窗口 Local API，支持团队信封加密云同步与防双开独占锁，并开放免费无状态 70 项指纹、IP 纯净度与 AI/Claude 环境在线检测。

---

## Key Pages & Machine Entrypoints

| Resource | URL | Notes |
|---|---|---|
| **Website (EN / 中文)** | <https://moordeck.com> · <https://moordeck.com/zh> | Product overview & architecture |
| **Download Desktop & CLI** | <https://moordeck.com/download> | Signed macOS DMG, Homebrew Cask, Linux runner, SHA-256 checksums |
| **Pricing & Plans** | <https://moordeck.com/pricing> | Free (\$0), Founding Solo (\$79), Pro (\$9/mo), Team (\$29/mo) |
| **Local API & CLI Docs** | <https://moordeck.com/docs> · [docs/local-api-and-cli.md](docs/local-api-and-cli.md) | Playwright, Python, cURL & `mdk` CLI reference |
| **70-Vector Fingerprint Check** | <https://moordeck.com/check> | Free stateless CDP, cross-realm, WebGL, WebRTC/DNS & sandbox probes |
| **Proxy IP Purity Inspector** | <https://moordeck.com/ip> | Free HTTP/HTTPS/SOCKS5 RIR, DNSBL, ASN & timezone alignment check |
| **AI & Claude Env Check** | <https://moordeck.com/ai-check> | 12-dimension region exposure & AI platform reachability audit |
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

### 2. Drive a Profile from Playwright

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

Add `https://moordeck.com/mcp` as a Streamable HTTP MCP server, or load [skills/moordeck/SKILL.md](skills/moordeck/SKILL.md).

---

## Documentation Index

- [Local API & `mdk` CLI Reference](docs/local-api-and-cli.md)
- [Diagnostic Tools Methodology (`/check`, `/ip`, `/ai-check`)](docs/diagnostics-methodology.md)
- [MCP Server, `llms.txt`, Content Negotiation & Agent Skills](docs/mcp-and-agents.md)
- [Pricing Plans, Local Encryption & Team Sync Security](docs/plans-and-security.md)
- [Moordeck Agent Skill (`SKILL.md`)](skills/moordeck/SKILL.md)
- [Changelog](CHANGELOG.md)
