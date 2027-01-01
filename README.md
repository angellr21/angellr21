# Ángel Armando López Ramírez — ANGELLR21

**Systems & AI Automation Engineer — Production MCP/Agent Infrastructure, Go/TypeScript Edge Backends & High-Speed Web Engineering**

Founder of [**ANGELLR21**](https://angellr21.com/). I design and ship production MCP servers, multi-source intelligence pipelines, official Meta/e-commerce integrations, and sub-second mobile web systems across the **United States, Latin America, Venezuela, and Europe**.

[![Website](https://img.shields.io/badge/Website-angellr21.com-ADFF1C?style=for-the-badge&logo=googlechrome&logoColor=090B0E)](https://angellr21.com/)
[![Official MCP Registry](https://img.shields.io/badge/Official_MCP_Registry-angellr21--radar-11141B?style=for-the-badge)](https://registry.modelcontextprotocol.io/v0/servers/io.github.angellr21%2Fangellr21-radar/versions/latest)
[![Glama](https://img.shields.io/badge/Glama-MCP_Connector-16A34A?style=for-the-badge)](https://glama.ai/mcp/connectors/io.github.angellr21/angellr21-radar)
[![mcptry](https://mcptry.com/badge/io.github.angellr21/angellr21-radar)](https://mcptry.com/servers/io.github.angellr21/angellr21-radar)
[![Meta Tech Provider](https://img.shields.io/badge/Meta-Tech_Provider-0866FF?style=for-the-badge&logo=meta&logoColor=white)](https://angellr21.com/conectar-whatsapp/)
[![Google Reviews](https://img.shields.io/badge/Google_Reviews-5.0%E2%98%85-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://g.page/r/CVWPgRgqWvfPEBM/review)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-angellr21-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/angellr21)

---

## Flagship Systems

### 1. ANGELLR21 Radar — Production Remote MCP Server
**Repo:** [`angellr21/angellr21-radar-mcp`](https://github.com/angellr21/angellr21-radar-mcp) · **Portal:** [radar.angellr21.com](https://radar.angellr21.com) · **Docs:** [radar.angellr21.com/docs](https://radar.angellr21.com/docs)

- **Problem:** AI agents and agencies rely on brittle HTML scraping and uncalibrated local heuristics that break under rate limits, leak tenant data, or burn credits on retries.
- **Architecture:** Multi-tenant **Go 1.24** backend behind **Cloudflare Workers + D1** serving **dual-era Remote MCP (`Streamable HTTP · 2026-07-28` + `2025-11-25`/`06-18`/`03-26`)** and REST `/v1` (`OpenAPI 3.1`), exposing `server/discover`, SEP-2575 `_meta`, SEP-2243 method/name headers, SEP-2549 cache hints, and typed `outputSchema`/`structuredContent`. Runs **`3×3` spatial grid** or optional concentric **`hex` (`7`/`19`-point)** sampling with **95% Wilson confidence intervals** and `SoLV`/`ARP`/`ATRP` KPIs, native web-gap probing, **`ai-demand`** analysis across 5 live AI sources (Anthropic Economic Index, AllenAI WildChat, LMSYS-Chat-1M with third-party license guard, OpenRouter Data API, and Cloudflare Radar AI), AI crawler visibility telemetry (`ClaudeBot`, `PerplexityBot`, `GPTBot`), and HMAC-signed shareable SVG cards (`/share/grid/{id}.svg`, `noindex`), returning `< 4 KB` derived JSON payloads (`agent_compact`).
- **Safeguards:** Constant-time SHA-256 Bearer key auth locked to `role = "client"` for BOLA safety + DNS-rebinding origin checks; atomic `(owner_sub, idem_key)` idempotency before credit deduction; IP-pinned **`SafeDialContext`** egress proxy ([`go-safedial v0.3.0`](https://github.com/angellr21/go-safedial)) preventing SSRF/DNS rebinding with hop-by-hop stripping; Cloudflare D1 HMAC + `X-Radar-D1-Nonce` replay guard ([`go-d1-hmac-bridge v0.1.0`](https://github.com/angellr21/go-d1-hmac-bridge)); `https://`-only Standard Webhooks (`X-Radar-*` compat); automated 30-day TTL purge; hardened **`Zero-PII Radar Pulse`** closed-loop telemetry.
- **Proof:** Published and live on the [**Official MCP Registry** (`io.github.angellr21/angellr21-radar`, v3.1.0)](https://registry.modelcontextprotocol.io/v0/servers/io.github.angellr21%2Fangellr21-radar/versions/latest), [**Glama**](https://glama.ai/mcp/connectors/io.github.angellr21/angellr21-radar), [**mcptry**](https://mcptry.com/servers/io.github.angellr21/angellr21-radar), and accepted in community MCP catalogs ([`TensorBlock/awesome-mcp-servers#14472`](https://github.com/TensorBlock/awesome-mcp-servers/pull/14472), [`Sagargupta16/awesome-mcp-servers#2497`](https://github.com/Sagargupta16/awesome-mcp-servers/pull/2497)), verified with `@modelcontextprotocol/conformance@0.2.0` (`2026-07-28` & `2025-11-25`, `wire-schema-valid` PASS).

---

### 2. Market Intelligence (`market-intel`) — Live Multi-Source Research Engine
- **Problem:** Manual competitive research across maps, ad libraries, speed telemetry, and developer ecosystems produces stale spreadsheets with irreproducible scores.
- **Architecture:** **Python `FastMCP` stdio server** paired with a modular CLI orchestrating **25+ live APIs** (Google Places with optional `square` or concentric `7`/`19`-cell `hex` grids, PageSpeed/CrUX, Google Ads, Meta Ad Library & Delivery Estimate, YouTube, LinkedIn, TikTok, GitHub, Reddit, Hacker News) plus **BigQuery** public datasets (`maximumBytesBilled` cost ceiling) and reproducible **`numpy` / `scipy`** statistical scoring.
- **Safeguards:** Strict separation between open public signals and authorized client analytics, derived metrics only (no raw API dumps stored), and hard BigQuery byte caps per query.
- **Proof:** Powers the research engine and scientific methodology behind ANGELLR21 Radar (engine/server scope only — no private prospect lists or client datasets exposed).

---

### 3. TypeAssist v4.4.0 — Android Text Automation, Local MCP & Team Sync
**Repo:** [`angellr21/TypeAssist`](https://github.com/angellr21/TypeAssist) · **Release:** [`v4.4.0`](https://github.com/angellr21/TypeAssist/releases/tag/v4.4.0) · **Case Study:** [angellr21.com/journal/typeassist-mcp](https://angellr21.com/journal/typeassist-mcp/)

- **Problem:** Android accessibility expanders break under Android 14–17 foreground service restrictions and lack programmable snippet management or safe team-wide sync.
- **Architecture:** Maintained **GPLv3 fork** of [`estiaksoyeb/TypeAssist`](https://github.com/estiaksoyeb/TypeAssist) (**Android 14–17 Kotlin / Jetpack Compose**, `arm64-v8a`, zero extra Gradle dependencies). Combines `AccessibilityService` with `specialUse` FGS compliance, dynamic macros (`#{date}`, `#{time}`, `#{clipboard}`, `#{cursor}`), an opt-in **256-bit Bearer local MCP/REST server** (`/mcp`) for natural-language macro editing, and opt-in **`ETag`/`304` HTTPS remote pull sync**.
- **Safeguards:** Opt-in local MCP with strict key redaction and 1-tap rollback; remote sync never reads or overwrites local AI keys/providers; `Matcher.quoteReplacement` `$` safety, MainLooper dispatch, and Undo re-entrancy guards.
- **Proof:** Signed `v4.4.0` builds (`Full` + `F-Droid`), **28/28 unit tests passing**, **2 merged upstream PRs** on `estiaksoyeb/TypeAssist` ([`#26`](https://github.com/estiaksoyeb/TypeAssist/pull/26) Android 14–17 FGS, [`#27`](https://github.com/estiaksoyeb/TypeAssist/pull/27) Macros — merged Jan 1, 2027) and **2 open upstream PRs** ([`#28`](https://github.com/estiaksoyeb/TypeAssist/pull/28) Local MCP/REST, [`#29`](https://github.com/estiaksoyeb/TypeAssist/pull/29) Remote HTTPS Sync).

---

### 4. TableroWOD & Transactional Systems

- **TableroWOD** *(architecture-only · private repository)*
  - **Problem:** Community fitness boxes need multi-tenant leaderboards, athlete progression, and retention jobs without per-seat SaaS bloat or cross-tenant leaks.
  - **Architecture:** Strict **`box_id` multi-tenant isolation** across transactional **PHP 8.2 PDO** workflows, a static **Go CLI** for cron leaderboards and retention processing, and a client-side **Rust → WASM** analytics module powering `1RM` curves, recovery/load metrics, and `WODIS`/CSV exports. Server-rendered PHP views handle `MET` calculations outside the WASM module.
- **ANGELLR21 Shopify App** *(architecture-only)*
  - **Problem:** Merchants selling across currency fluctuations need embedded WhatsApp ordering and exchange-rate sync without brittle external dashboards or hardcoded theme scripts.
  - **Architecture:** Embedded **React Router + TypeScript + Polaris + Prisma + billing** app storing configuration exclusively in app-owned metafields (`currentAppInstallation`, namespace `a21_config` in `a21-config.server.ts`), paired with a **`Theme App Extension`** (`whatsapp-concierge`), automated BCV rate sync, GDPR compliance webhooks, and a PHP OAuth bridge.

#### Additional Open-Source & Production Systems

| System | Sector / Region | Highlights |
| --- | --- | --- |
| [**`go-safedial` (`v0.3.0`)**](https://github.com/angellr21/go-safedial) | Open Source · Go Security | Zero-dependency Go 1.24 IP-pinned SSRF-proof `DialContext` (blocking RFC1918/loopback/CGNAT/NAT64/6to4/Teredo/doc/discard/metadata) + loopback HTTP/CONNECT egress proxy with RFC 9110 hop-by-hop stripping and idle tunnel deadlines |
| [**`go-d1-hmac-bridge` (`v0.1.0`)**](https://github.com/angellr21/go-d1-hmac-bridge) | Open Source · Go + Cloudflare D1 | Zero-dependency Go + Cloudflare Worker HMAC-SHA256 bridge with per-request nonce replay protection, idempotent-only retries, atomic SQLite/D1 batching, and active-passive failover |
| [**`whatsapp-coexistence-starter`**](https://github.com/angellr21/whatsapp-coexistence-starter) | Open Source · Meta API | Zero-dependency Node.js + Go starter for WhatsApp Business App Coexistence & Cloud API (HMAC `X-Hub-Signature-256`, `smb_message_echoes`, BSUID parsing, n8n forwarding) |
| [**Mercado Libre Sync Portal**](https://angellr21.com/conectar-mercadolibre/) | E-Commerce · LATAM | Official OAuth 2.0 + S256 PKCE catalog, pricing, inventory, question, and order alert sync |
| [**Placca**](https://placca.co/) | Manufacturing B2B (CO) | Custom pins, coins & medals platform ([case study](https://angellr21.com/journal/placca/)): live online quote engine, Colombia payments (Wompi, Bold, PSE, Nequi, cards), blueprint approval portal, 12-stage automated emails |
| [**La Pasta**](https://lapastave.com/) | Food & Dining (VE) | Sub-second mobile PWA menu, Gemini AI virtual waiter, commission-free WhatsApp orders |
| [**TrustGo**](https://angellr21.com/journal/trustgo/) | Logistics (VE) | Urban delivery & fleet control for 55+ partner merchants and 30+ couriers with offline-tolerant mobile ops and 0% external commissions |
| [**Eickermanns Services**](https://eickermannshandyman.com/) | Home Services (US · FL) | Bilingual EN/ES platform with instant photo quote intake and local search optimization |
| [**Studio 3150**](https://studio3150.com/) | Editorial Photography (US · DMV) | High-ticket portfolio & inquiry intake (<0.8s mobile load) |
| [**Dra. Biulimar Alejos**](https://biulimaralejos.com/) | Healthcare (ES · Barcelona) | International booking platform with automatic timezone detection, GDPR compliance, and prepaid intake |
| [**Hoper Guard Insurance**](https://hoperguardinsurance.com/) | Insurance (US) | Bilingual interactive assistant, instant PDF quote generator, and automated booking |
| [**ARO Group Services**](https://github.com/angellr21/Technical-Case-Study) | Legal / Immigration | Client-side WASM/ONNX biometric image processing & OAuth2 tracking ([public case study](https://github.com/angellr21/Technical-Case-Study)) |

---

## Anonymized Production Patterns

- **Offline-first geospatial fleet dispatch:** SQLite write-ahead buffering and location constraint validation designed to tolerate sustained mobile connectivity drops without losing dispatch events.
- **Real-time screen/transcript capture assistant:** Low-latency capture pipeline routed over a private ADB bridge with deterministic fallback controls.

---

## Connect

- **Website:** [angellr21.com](https://angellr21.com/) · Listed in [`llms-txt-hub` (#4262)](https://github.com/thedaviddias/llms-txt-hub/pull/4262)
- **Official WhatsApp Onboarding (Meta Tech Provider):** [angellr21.com/conectar-whatsapp](https://angellr21.com/conectar-whatsapp/)
- **24-Hour Project Assessment & Agency Partnerships:** [angellr21.com/evaluacion](https://angellr21.com/evaluacion/)
- **Email:** `angel@angellr21.com`
- **Google Reviews (5.0★):** [View Verified Profile](https://g.page/r/CVWPgRgqWvfPEBM/review)
- **LinkedIn:** [linkedin.com/in/angellr21](https://linkedin.com/in/angellr21)
- **Direct WhatsApp:** [+58 424-6865535](https://wa.me/584246865535)
