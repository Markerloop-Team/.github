# Markerloop

**AI-native product studio. We take AI-built prototypes to production.**

You can build a prototype with AI in a weekend. Payments, roles, load, security and app store releases are a different job, and that is the one we do. We are an engineering team from Almaty, Kazakhstan. The core team has been shipping products together since 2019; Markerloop as a company started in 2026. We build with AI agents ourselves:

- **Our own platform** where an AI agent builds and publishes sites through 36 MCP tools. The source is below.
- **A two-sided marketplace** launched in three months and used by nearly 200,000 people every month.
- **Live demos** of shipped products at [showroom.markerloop.com](https://showroom.markerloop.com), and two open-source Mac apps.

## Markerloop platform

Our own product: a shared backend and site builder where an AI agent builds and publishes sites through MCP. Go microservices behind one gateway; each repo is a source snapshot with tests and a design write-up.

| Repository | Role |
|---|---|
| [mcp-service](https://github.com/Markerloop-Team/mcp-service) | MCP server: 36 tools an AI agent uses to build and publish sites |
| [auth-service](https://github.com/Markerloop-Team/auth-service) | Sessions, workspace tokens, OAuth 2.1 for MCP clients |
| [gw-service](https://github.com/Markerloop-Team/gw-service) | API gateway: routing, permission checks, workspace binding |
| [pages-service](https://github.com/Markerloop-Team/pages-service) | Routes, pages, components, themes, immutable publishing |
| [collections-service](https://github.com/Markerloop-Team/collections-service) | Workspaces, roles, CMS collections, public data API |
| [files-service](https://github.com/Markerloop-Team/files-service) | Uploads, dedup, quotas, usage index, garbage collection |
| [user-service](https://github.com/Markerloop-Team/user-service) | Users and RBAC |
| [dictionary-service](https://github.com/Markerloop-Team/dictionary-service) | Translations and reference data |
| [notification-service](https://github.com/Markerloop-Team/notification-service) | Email, Telegram delivery with retries, deploy webhooks |
| [markerloop-bot](https://github.com/Markerloop-Team/markerloop-bot) | Telegram bot: login, OAuth tokens, idempotent notifications |
| [go-sdk](https://github.com/Markerloop-Team/go-sdk) | Shared Go SDK: JWT, middleware, response envelope |
| [markerloop-landing](https://github.com/Markerloop-Team/markerloop-landing) | markerloop.com (Astro) |

## Slices of client systems

**Showcase slices** of systems we have shipped to production. Each one isolates a single hard part of a real product, with tests, CI and a short write-up of the design decisions.

| Repository | What it shows | Stack |
|---|---|---|
| [marketplace-split-payments](https://github.com/Markerloop-Team/marketplace-split-payments) | One checkout split across many sellers: commission, double-entry ledger, payouts, partial refunds | Go, PostgreSQL, Kafka |
| [pim-bulk-import](https://github.com/Markerloop-Team/pim-bulk-import) | Bulk catalogue import from Excel with per-category attribute validation | Python, FastAPI, PostgreSQL |
| [ticketing-seat-hold](https://github.com/Markerloop-Team/ticketing-seat-hold) | Season poster, two halls, 15-minute seat hold, QR tickets and entry validation | Django, Celery, Vue 3 |

## Open source

Tools we built for ourselves and gave away. Free to use, MIT, pull requests welcome.

| Repository | What it is | Stack |
|---|---|---|
| [tynda](https://github.com/Markerloop-Team/tynda) | A small Mac app for talking instead of typing: hold fn, speak, and the text is typed where the cursor is. Speech is recognised on the Mac itself and nothing is saved · [tynda.markerloop.com](https://tynda.markerloop.com) | Objective-C, Whisper on MLX |
| [retab](https://github.com/Markerloop-Team/retab) | Command-Tab for the Mac with every Chrome profile as its own icon — the account's picture and colour, incognito and guest included. Drop files and links on an icon to open them there. Listens to no keys and never looks at the screen · [retab.markerloop.com](https://retab.markerloop.com) | Objective-C |

Live demos of products we shipped: [showroom.markerloop.com](https://showroom.markerloop.com)

**Products behind them:** a B2C marketplace inside a banking ecosystem (Alatau City Market, ex-Jmart), a wholesale B2B marketplace, a travel booking app, theatre ticketing ([demo](https://showroom.markerloop.com/ticketing-seat-hold/)), an event platform for Kazakhstan's national postal operator ([demo](https://showroom.markerloop.com/event-platform/)).

Portfolio with case studies: [markerloop.notion.site/Portfolio](https://markerloop.notion.site/Portfolio-3b1c38e36647810c84efc624f5d91f74) · Site: [markerloop.com](https://markerloop.com)
