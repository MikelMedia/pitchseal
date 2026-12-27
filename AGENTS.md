# Mikel Media Proposals Engine (PitchSeal Fork)

> **Branch:** `main` (active production branch, forked from `Bibarud/pitchseal`).
> **Local canonical path:** `~/Projects/pitchseal` (do **not** edit legacy copy in `~/dev/pitchseal`).
> **Production URL:** `https://proposals.mikel.media` (Docker container `pitchseal` on port `8080`, internal bridge URL `http://pitchseal:8080`).
> **Ecosystem Hub:** `MikelMedia/mikel-media-stack` (private central architecture & multi-company blueprint).

This repository runs **PitchSeal** (`Rust` + `Axum 0.8` + bundled `SQLite WAL`) customized for **Mikel Media**: interactive web proposals, dynamic pricing tables, SHA-256 tamper-evident e-signatures, embedded hybrid MSA/NDA legal terms, chapter view analytics, Kanban board, and a native `/mcp` JSON-RPC 2.0 server.

---

## 1. Mikel Media Customizations (vs. Upstream `Bibarud/pitchseal`)

Keep the Rust backend (`src/`) cleanly aligned with upstream whenever possible. All current Mikel Media customizations live in `web/`:

| File | Customization |
|---|---|
| `web/assets/mikel-cover.svg` | Mikel Media Cyber Navy brand cover SVG (replaces upstream NordStream mountain cover). |
| `web/assets/mikel-logo.svg`, `web/assets/mikel-favicon.svg` | Mikel Media brand logo and favicon SVGs. |
| `web/assets/contrato-msa-nda.html` | Hybrid Master Services Agreement (MSA) + Mutual NDA legal viewer for Mikel Media LLC (Puerto Rico). Linked directly from proposal terms. |
| `web/assets/client.js` | Self-contained rich terms renderer with clickable links to `/assets/contrato-msa-nda.html` and CDN cache busting. |
| `web/assets/shell.js` | Client-facing header branding. |
| `web/assets/pitchseal.css` | Dark Cyber Navy palette (`#233559`, `#7D468C`, `#4EBFBF`, `#F2785C`), grid/glow backdrop, and contract modal/link styling. |
| `web/assets/theme.js` | Defaults UI surface to dark mode. |
| `web/index.html`, `web/proposal.html`, `web/app/*.html` | Mikel Media `<title>`, favicon, logo references, and cache-busted asset links across all 13 HTML pages. |

---

## 2. Role in the Mikel Media Stack & Bidirectional Bridge

PitchSeal acts as the **client-facing interactive proposal & SHA-256 signing surface**, paired bidirectionally with **Invoice Ninja (`MikelMedia/invoiceninja`)**:

1. **Inbound from Invoice Ninja (`PitchSealBridgeService`):**
   - `GET/POST/PUT /api/catalog` — syncs the live 32-SKU Mikel Media service catalog by `sku`.
   - `POST /api/proposals` — publishes human-approved A.I. Quotes from Invoice Ninja `/mikel` into interactive `/p/{slug}` web proposals with pricing items, deposit percentage, summary, and clickable MSA/NDA terms.
2. **Outbound to Invoice Ninja (Signed Webhook):**
   - When a client completes the SHA-256 e-signature (`POST /api/public/proposals/{slug}/sign`), PitchSeal dispatches a signed webhook (`X-PitchSeal-Signature` = `sha256(secret + raw_body)`) to:
     `POST https://invoice.mikel.media/api/v1/mikel/bridges/pitchseal`
   - Invoice Ninja receives `proposal.signed`, creates the Invoice + Payment Plan + native client invitation, emails the 1-click Stripe payment link, updates TwentyCRM, and alerts Telegram.

---

## 3. Key Endpoints & Native MCP Server

### Public Client Proposal API
- `GET /p/{slug}` — interactive web proposal UI
- `POST /api/public/proposals/{slug}/pricing` — dynamic add-ons / quantity updates
- `POST /api/public/proposals/{slug}/comments` — threaded Q&A comments
- `POST /api/public/proposals/{slug}/sign` — SHA-256 e-signature capture & certificate seal
- `POST /api/public/proposals/{slug}/onboarding` — post-sign onboarding capture

### Agency Workspace REST API
- `GET /api/health` — live SQLite health check
- `GET /api/dashboard`, `GET /api/analytics/overview`
- `GET/POST /api/proposals`, `POST /api/proposals/bulk`, `GET /api/proposals/export`
- `GET/PUT/DELETE /api/proposals/{id}`, `PATCH /api/proposals/{id}/status`, `POST /api/proposals/{id}/duplicate`, `GET /api/proposals/{id}/analytics`, `POST /api/proposals/{id}/comments`
- `GET/POST /api/templates`, `DELETE /api/templates/{id}`, `POST /api/templates/{id}/use`
- `GET/POST /api/catalog`, `PUT/DELETE /api/catalog/{id}`

### Native MCP Server (`POST /mcp`)
JSON-RPC 2.0 endpoint exposing 4 tools for A.I. agents (Claude, Codex, Antigravity, Hermes):
- `list_proposals`
- `create_proposal`
- `get_proposal_analytics`
- `list_catalog_items`

---

## 4. Development, Docker & Guardrails

- **Run locally with Cargo (Rust 1.86+):**
  ```bash
  cargo run --release
  # or run tests:
  cargo test
  ```
- **Run with Docker Compose:**
  ```bash
  docker compose up -d --build
  ```
  Env vars: `PITCHSEAL_HOST=0.0.0.0`, `PORT=8080`, `PITCHSEAL_DB=/data/pitchseal.db`, `PITCHSEAL_WEB=/app/web`.
- **Zero frontend build step:** `web/` is served directly as static HTML/CSS/vanilla JS. After editing `web/assets/client.js` or `pitchseal.css`, bump the query-string cache buster in `web/proposal.html` (Cloudflare CDN caches static assets).
- **Public repo hygiene:** `MikelMedia/pitchseal` is a **public** GitHub fork. **Never** commit `.env`, `*.db` SQLite databases, webhook secrets, or real client proposals/PII.
- **White-label note:** When cloning this stack for another company, replace only the brand assets (`mikel-cover.svg`, `mikel-logo.svg`, `mikel-favicon.svg`), palette tokens in `pitchseal.css`, page titles, and `contrato-msa-nda.html` (each company requires its own lawyer-reviewed legal terms). See `MikelMedia/mikel-media-stack` for the full white-label blueprint.
