---
title: "SQLBot - Talk to Your Databases"
date: "2026-01-15"
updated: "2026-08-02"
slug: "sqlbot"
github: "https://github.com/notshekhar/sqlbot"
demo: "https://github.com/notshekhar/sqlbot"
technologies: ["TypeScript", "Bun", "React", "AI SDK", "tRPC", "SQLite", "SQL", "CLI"]
type: "ml"
status: "active"
details-included: true
---

# SQLBot — Talk to Your Databases

**SQLBot** answers questions about your data in plain English. Ask "top 10 customers by revenue last quarter" and it writes the SQL, runs it against your connection, and renders the answer — table, chart, map, or a downloadable file — in one reply.

It runs on your machine. Your schema, your queries and your credentials never leave it.

```bash
curl -fsSL https://raw.githubusercontent.com/notshekhar/sqlbot/main/install.sh | bash
sqlbot
# → http://127.0.0.1:1121
```

## One Binary

v2 is a single executable: a Bun HTTP server with the entire React UI embedded inside it as a string. No Node to install, no `node_modules` beside it, no Docker, no Python, and — the constraint that shaped everything — **no native addons**, because `bun build --compile` cannot embed one.

That constraint removed three dependencies and about 400MB of download:

| v1 | v2 | why |
|---|---|---|
| `better-sqlite3` (native) | `bun:sqlite` | part of the runtime; nothing to prebuild per platform |
| `sqlite-vec` (5 platform libs) | embeddings as BLOBs, compared in TypeScript | at knowledge-base scale a linear scan is microseconds |
| `onnxruntime` + transformers | the provider's embedding API | SQLBot already needs a provider key |

Five targets — macOS arm64/x64, Linux arm64/x64, Windows x64 — cross-compiled from one host and published on every tag.

## What It Does

- **Connections** — PostgreSQL, MySQL, SQLite, and CSV files (imported into a local SQLite database).
- **Agent loop** — a tool-using model that picks between running SQL, drawing a chart, rendering a map or number card, building an artifact, searching the knowledge base, and asking you a question when something is genuinely ambiguous.
- **Artifacts** — code, CSV and document artifacts stream into a side panel you can edit and download, the way a canvas works in a chat app.
- **Knowledge base** — schema, relationships and business rules the agent discovers get saved, then retrieved by embedding search before later queries.
- **Resumable streams** — close the tab mid-answer and the generation keeps running; reopen and it reattaches where it was.
- **Query editor** — Monaco, saved queries, saved charts and history, for when you want to write the SQL yourself.

## Providers and the Model Catalog

Seventeen providers — OpenAI, Anthropic, Google, xAI, DeepSeek, Kimi, GLM, z.ai, Groq, Cerebras, Mistral, Inception, OpenRouter, ZenMux, Vercel AI Gateway, Ollama and Oboe — each declared as one row in a registry that the settings page, the credential lookup, the model picker and the SDK construction all read from. Adding a provider used to mean four edits in three files, and a provider could appear in settings and then throw "not supported" when you picked a model from it.

The models themselves are **not** a hand-written list. 850+ come from [models.dev](https://models.dev), snapshotted into the binary at build time and refreshed hourly at runtime, with Ollama's local pulls and Oboe's account models asked for directly. A hand-written list is correct on the day it is written and quietly wrong afterwards — the model you picked still exists, it is just three generations old.

## Usage, Context and Cost

The catalog carries prices, so SQLBot shows what a conversation is doing to your bill:

- a ring in the header for how full the model's context window is;
- tokens and cost under every answer;
- a **Context** dialog — a stacked bar and a row per category (system prompt, tools, knowledge, user context, messages) with each one's share of the window;
- a **Usage** dialog — this thread, today, the last 7 days, this month, lifetime, split by provider and by model, plus a year of tokens as a contribution grid.

**Caching is priced as its own line** — fresh input, cache read, cache write, output. On a SQL chat that is not a detail: the schema and the knowledge block are resent on every turn, so the cache is usually the largest item, and "is caching working?" is unanswerable until you can see it apart from everything else. Cached input is billed once, at the cache rate. Every billed round-trip is written to a ledger with the prices it was billed at, because money is a record, not a derivation — re-pricing history against today's catalog would silently rewrite what yesterday cost.

## Some Decisions

**Why local instead of hosted?** Nobody wants to paste a production connection string into someone else's dashboard. Running locally removes the trust question entirely: the binary is auditable and nothing leaves the machine except the model call you configured.

**Why a browser UI for a CLI tool?** The UI is genuinely non-trivial — streaming markdown, Monaco, interactive charts, a resizable artifact panel. The browser is the best renderer available and it is already installed. The binary serves it from memory and opens it for you.

**Why not Next.js anymore?** v1 was a Next.js app; v2 is Vite plus a small shim that reimplements the three `next/navigation` hooks the UI actually used, so 166 component files were carried across untouched. What Next was providing — a server, a router, RSC — a single binary does not need.

**The bug that shipped with the port.** The shim derived the rendered page from the URL and re-rendered on any history change. But the chat page silently rewrites `/` to `/chat/<id>` while it sends the first message — which Next allows and this did not — so the home page unmounted mid-send and the answer streamed into a component nobody was looking at. The fix: the route is its own state now. The router moves it; a raw history call only moves the address bar.

## What's Next

- [x] One binary, five targets, install script
- [x] PostgreSQL / MySQL / SQLite / CSV
- [x] 17 providers from a single registry
- [x] models.dev catalog with runtime refresh
- [x] Artifacts, charts, maps, knowledge base, resumable streams
- [x] Usage, context and per-turn cost with caching broken out
- [ ] Saved dashboards (pin answers, refresh on a schedule)
- [ ] Read-only / row-level guards for shared use
- [ ] Scheduled reports

## Try It

```bash
curl -fsSL https://raw.githubusercontent.com/notshekhar/sqlbot/main/install.sh | bash
sqlbot
```

Source and releases: [github.com/notshekhar/sqlbot](https://github.com/notshekhar/sqlbot)
