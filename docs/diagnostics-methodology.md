# Diagnostic Tools Methodology (`/check`, `/ip`, `/ai-check`)

Moordeck provides three free, stateless online diagnostic suites on `moordeck.com` with `Referrer-Policy: no-referrer` and `Cache-Control: no-store`.

---

## 1. 82-Vector Browser Environment & Fingerprint Audit (`/check`)

URL: <https://moordeck.com/check> (中文：<https://moordeck.com/zh/check>)

Covers six core verification domains in the browser and against live HTTP wire headers (`/api/v1/wire`):

1. **Automation & Runtime Hygiene**: Inspects `navigator.webdriver`, DevTools runtime traces, native function serialization parity, stack trace hygiene, and 8 AI automation environment checks.
2. **Cross-Realm & ServiceWorker Parity**: Compares Window Main World, same-origin `iframe`, and `ServiceWorker` execution realms for consistent hardware, User-Agent, Client Hints (`Sec-CH-UA*`), and locale parameters.
3. **Graphics, Media & Fonts**: Evaluates Canvas 2D, WebGL renderer strings, AudioContext output, device memory, hardware concurrency, and OS font availability.
4. **Network, DNS & WebRTC UDP Containment**: Probes STUN ICE candidates for unmasked local or direct IP addresses, DNS resolver alignment, and HTTP proxy leakage headers.
5. **Human Verification Sandboxes**: Live stateless testbeds for Cloudflare Turnstile and Google reCAPTCHA v3 scoring.

---

## 2. Proxy IP & Egress Reputation Inspector (`/ip`)

URL: <https://moordeck.com/ip> (REST API: `GET` / `POST https://moordeck.com/api/v1/ip/inspect`)

Inspects direct caller egress or supplied `HTTP`, `HTTPS`, and `SOCKS5` proxies:

- **RIR Allocation & Native Ownership**: Verifies registry prefix (`ARIN`, `RIPE`, `APNIC`, `LACNIC`, `AFRINIC`), country consistency, and allocation date.
- **Usage & PTR Classification**: Distinguishes residential/ISP, business, cellular, and datacenter ASNs alongside reverse PTR records.
- **Reputation & Leak Signals**: Checks Spamhaus DNSBL listings, ASN abuse score, VPN/WARP signals, and forwarded proxy headers.
- **Workspace Alignment Hints**: Outputs recommended IANA timezone, UTC offset, and `Accept-Language` locale matching the exit IP.

---

## 3. AI & Claude Environment Readiness Check (`/ai-check`)

URL: <https://moordeck.com/ai-check> (REST API: `GET` / `POST https://moordeck.com/api/v1/ai-check/inspect`)

Combines a **12-dimension regional consistency index** with **6 single-point readiness gates**:

- Audits egress IP country against supported AI service regions (`Claude API`, `Claude Web`, `OpenAI`, `Gemini`).
- Cross-checks browser language stacks, OS timezone offsets, font indicators, and wire headers for regional mismatch signals.
- Includes a client-side CLI environment variable check for local API endpoint overrides (`ANTHROPIC_BASE_URL`).

---

## 4. Third-Party Cross-Verification Directory (`/resources`)

URL: <https://moordeck.com/resources> lists 20+ independent benchmark tools across browser environment parity, automation hygiene, WebRTC/DNS leak analysis, and TLS/JA4 handshake testing.
