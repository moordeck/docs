# Moordeck Public Changelog

## 2026-11-20 — SEO/GEO, Markdown Content Negotiation & Streamable HTTP MCP

- Published public Streamable HTTP MCP server at `https://moordeck.com/mcp` with 5 stateless read-only tools (`moordeck_inspect_ip`, `moordeck_check_ai_env`, `moordeck_get_releases`, `moordeck_estimate_plan`, `moordeck_get_local_api_guide`).
- Added RFC 9727 `/.well-known/api-catalog`, `/.well-known/mcp/server-card.json`, Agent Skills Discovery `/.well-known/agent-skills/index.json`, OpenAPI 3.1 `/api/v1/openapi.json`, `/llms.txt`, `/llms-full.txt`, `/skill.md`, `/auth.md`, and `Accept: text/markdown` content negotiation (plus `.md` sibling URLs in English and Chinese).
- Added `Content-Signal: search=yes, ai-input=yes, ai-train=yes` across `robots.txt` and public HTML/Markdown responses.
- Published `moordeck/docs` as the central public documentation and Agent Skill repository.

## 2026-11-19 — Moordeck Launch (`v0.1.4`)

- Launched `https://moordeck.com` (English and Simplified Chinese) combining product homepage, downloads, USD pricing (`Free`, `Founding Solo`, `Pro`, `Team`), Local API documentation, stateless diagnostic tools (`/check`, `/ip`, `/ai-check`, `/resources`), and cloud workspace console (`/app`).
- Published signed macOS Apple Silicon (`v0.1.4`) desktop installer, Homebrew Tap (`moordeck/tap/moordeck`), and Linux headless daemon.
