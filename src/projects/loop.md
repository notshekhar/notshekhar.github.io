---
title: "Loop - Terminal Coding Agent"
date: "2026-07-11"
updated: "2026-07-11"
slug: "loop"
github: "https://github.com/notshekhar/loop"
demo: "https://github.com/notshekhar/loop"
technologies: ["TypeScript", "Bun", "AI SDK", "LLM", "CLI", "TUI", "SQLite", "MCP"]
type: "ml"
status: "active"
details-included: true
---

# Loop — Terminal Coding Agent

**Loop** is a bring-your-own-model coding agent that lives in your terminal. One TUI, many providers — switch models mid-session, fork conversation trees, run background goals on OS timers, wire up MCP servers, and keep full control of keys and data on your machine.

Prebuilt binaries for macOS, Linux, and Windows. No Node required at runtime.

```bash
# macOS / Linux / WSL
curl -fsSL https://raw.githubusercontent.com/notshekhar/loop/main/install.sh | bash
loop login
loop
```

```powershell
# Windows (PowerShell)
irm https://raw.githubusercontent.com/notshekhar/loop/main/install.ps1 | iex
```

Then open a repo and talk:

```bash
cd your-project
loop
# or one-shot:
loop run "explain this repo and list the top risks"
```

---

## Why Loop

Most coding agents lock you into one vendor, one UI, and one linear chat history. Loop is built around a few opinions:

| Opinion | What that means in practice |
| --- | --- |
| **Your models** | xAI, Anthropic, OpenAI, Google, OpenRouter, Copilot, Bedrock, Ollama, custom gateways — same TUI |
| **Sessions are trees** | Branch, fork, and rejoin work instead of losing context when you change direction |
| **Local first** | Auth, sessions, cost ledger, goals, and memory live under `~/.loop/` on your machine |
| **Composable** | MCP, JS extensions, Claude Code–compatible hooks, skills, and JSON-RPC for automation |
| **Honest sandboxes** | Kernel-level bash isolation when available; fail-open with a warning (fail-closed for plan agent) |

---

## How it works

### High-level architecture

Loop is a TypeScript monorepo compiled with **Bun** into a single binary:

```
packages/
  core/   @notshekhar/loop-core  — auth, providers, catalog, sessions, agent loop, tools, hooks, RPC
  tui/    @notshekhar/loop-tui   — terminal renderer (fork of earendil-works/pi `pi-tui`)
  cli/    @notshekhar/loop       — `loop` / `agent` binary (interactive TUI + run + RPC)
  sandbox/@notshekhar/loop-sandbox — OS-enforced bash boundaries (macOS / Linux / Windows)
```

**Runtime flow (interactive):**

1. You type a prompt (or slash command) in the TUI editor.
2. **Core** builds the turn: system prompt (workspace context, agents, skills, memory index, MCP tools), model messages, and tool definitions.
3. **Vercel AI SDK** streams the model response — text, reasoning, and tool calls.
4. Tools run locally (`read`, `bash`, `edit`, `write`, `grep`, `find`, `ls`, `sql`, `task`, …) with approvals, denylists, and optional sandboxing.
5. Results stream back into the TUI (diffs, syntax-highlighted output, subagent boxes).
6. The turn is appended to an **append-only session tree** in SQLite (`~/.loop/agent.db`), with cost and usage recorded in a ledger.

**One-shot / CI:** `loop run "…"` (or stdin via `loop run -`) uses the same agent loop without the full interactive chrome. The [GitHub Action](https://github.com/notshekhar/loop) wraps that for PR review and automation.

### Session trees (not flat chats)

Every message is a node with a parent. The “leaf” is where the next message lands.

- **`/tree`** — ASCII tree of the whole session: fold branches, filter (no-tools / user-only / labeled), search, bookmark with labels. Selecting an earlier point **branches** there; loop can **summarize the abandoned branch** so that context isn’t lost.
- **`/fork`** — pick a previous user message, copy the path into a **new session**, and put the text back in the editor to rewrite.
- **`/clone`** — duplicate the current conversation into a new session.

Flat legacy sessions migrate automatically on first open.

### Agent loop & tools

Each turn is multi-step: the model can call tools, read results, and continue until it finishes or hits a step cap (`--max-steps` in run mode).

**Built-in tools**

| Tool | Role |
| --- | --- |
| `read` | Files **or** `http(s)` URLs as text; `offset` / `limit` for large files |
| `write` / `edit` | Create or patch files (read-before-modify enforced per session); colored diffs |
| `bash` | Shell with denylist + optional OS sandbox |
| `grep` / `find` / `ls` | Search and navigate the tree |
| `sql` | Query configured datasources (data-analyst agent) |
| `task` | Spawn a **subagent** in a fresh context; only the final report returns |
| `plan` | Plan agent deliverable — ends the turn with a full markdown plan |
| `todo` | Optional pinned checklist for multi-step work (`/settings → todos`) |
| `skill` | Model invokes a named skill’s instructions in one step |
| `websearch` | Optional DuckDuckGo search (no API key) |
| `ask` | Agent pauses for multiple-choice questions (with a review step before submit) |

**Agents**

- **`default`** — full toolset for implementation work  
- **`plan`** — read-only investigator; plans land via the `plan` tool, then you **implement** (hand off to another agent) or keep refining  
- **`data-analyst`** — SQL-first (`/datasource`)  
- **Custom agents** — system prompt + tool allowlist + optional pinned model via `/agents`, invokable as `/name …`

Tab / Shift+Tab cycles agents. Subagents can run **in parallel** (capped by `subagentMaxParallel`).

### Goals (background + scheduled)

A **goal** is a background task bound to a directory. Natural language is parsed with your current model:

```text
/goal convert utils.js to typescript                       → runs NOW, headless
/goal remind me to rebase in 45 minutes                    → once, delayed
/goal check outdated deps every day at 9am with plan agent → cron + pinned agent
```

- **Immediate** goals detach and notify on completion.  
- **Scheduled** goals run via the goals **daemon** (`/daemon` or `loop goals daemon install`) — launchd (macOS), systemd user timer (Linux), or Task Scheduler (Windows) — even when the TUI is closed.  
- Each run is a normal resumable session (`goal: …`), with model/agent pins per goal.

### Providers & auth

| Provider | Auth |
| --- | --- |
| xAI (Grok) | OAuth (SuperGrok) or API key — default `xai/grok-build-0.1` |
| Anthropic | API key (Claude 4.x) |
| OpenAI | API key (GPT-5 family) |
| Google | API key (Gemini) |
| OpenRouter | API key (100+ models) |
| GitHub Copilot | OAuth device flow |
| AWS Bedrock | AWS creds / SSO (auto-detected) |
| DeepSeek, Mistral, GLM, Z.AI, Groq, Cerebras, ZenMux | API key |
| Ollama | Local daemon (auto-detected) |
| **Custom** | Any OpenAI / Anthropic / Google-compatible gateway |

Custom providers support **six** auth methods: API key, bearer token, OAuth/SSO (with `.well-known` discovery), environment variable, command key-helper (JSON expiry supported), and none/headers-only (mTLS, open endpoints).

Thinking levels (`/thinking off | minimal | low | medium | high | xhigh`) map per provider (budget tokens, reasoning effort, `thinkingConfig`). Vision via paste, `/attach`, or file picker.

### Safety layers

1. **Bash denylist** — defaults block `git commit` / `git push`; resolves real command names past `sudo`, `sh -c`, paths, etc. Guardrail, not a security boundary.  
2. **Sandbox** (`@notshekhar/loop-sandbox`) — OS-enforced network and filesystem rules. Fail-open with an explicit warning if isolation can’t apply; **plan** agent is fail-closed (read-only, network denied).  
3. **Project trust** — first open of a repo with hooks/skills asks before executing project config.  
4. **Hooks** — Claude Code–compatible lifecycle hooks (PreToolUse, PostToolUse, SessionStart, Stop, …); `~/.claude` and `.claude/` import automatically.

### MCP, extensions, skills

- **MCP** — stdio + HTTP/SSE, OAuth, `${env:VAR}` secrets, per-project `.loop/mcp.json`. Server tools join the agent toolset.  
- **Extensions** — JS packages add tools, slash commands, providers, status-line segments, and turn middleware (`loop install` / `/extensions`). Built-ins include LSP, statusline themes, persona extensions.  
- **Skills** — `*.md` under `~/.loop/agent/skills/` or `.loop/skills/` → `/skill:name` and the `skill` tool.  
- **Workspace context** — `AGENTS.md` / `CLAUDE.md` loaded automatically.  
- **Memory** — durable per-project facts as markdown under `~/.loop/agent/memory/`; small index always loaded, full notes on demand (`/memory`).

### Cost & data on disk

```text
~/.loop/
├── auth.json        # tokens (mode 600)
├── settings.json    # model, thinking, hooks, mcp, sandbox, …
├── models.json      # catalog overrides / private models
├── agent.db         # SQLite: session trees, cost ledger, goals, reminders, memory index
├── agents/*.md
├── extensions/
└── agent/{prompts,skills,themes,memory}/
```

Footer shows live cost/usage/context (including subagents). `/cost` breaks down by session, directory, day, week, month, lifetime per provider. Anthropic prompt caching is handled across multi-step turns.

Per-project config lives in `<repo>/.loop/` and is gated by trust.

---

## Feature map

### Interactive TUI

- Streaming text, reasoning, tool calls, and diffs inline  
- **UI modes**: classic `loop` and **noir** (flat tool rows, deep canvas) via `/ui`  
- **Transcript navigation** (`ctrl+e`): walk every entry, expand/fold, copy, jump between user turns  
- Themes: built-in dark/light (+ mode-specific themes); custom pi-format JSON themes  
- Queued input while the agent is generating  

### CLI surface

```bash
loop                              # interactive
loop run "…" | loop run -         # one-shot / stdin
loop login | logout | whoami
loop sessions | models | upgrade
loop goals <list|add|rm|run|tick|daemon …>
loop mcp <add|list|remove|login …>
loop install | extensions
loop cost audit
loop rpc [--socket]               # JSON-RPC for programmatic control
```

### Automation

- **Goals daemon** on OS timers  
- **GitHub Action** `notshekhar/loop@v0` — headless prompts in CI, optional PR comments  
- **JSON-RPC** over stdio or Unix socket for external UIs later  

### What it is *not* (yet)

- No cloud-hosted agents (daemon is on **your** machine only)  
- No multi-device sync  
- No web/desktop UI (terminal + RPC only; web client is on the roadmap)  

---

## Stack

- **TypeScript** (strict ESM), **Bun** ≥ 1.2 — compile to single binary  
- **[Vercel AI SDK](https://sdk.vercel.ai/)** — multi-provider agent loop, streaming, tools, reasoning, subagents  
- **SQLite** (WAL) — sessions, cost, goals  
- **zod** schemas, configstore, platform installers  
- TUI core forked from **[earendil-works/pi](https://github.com/earendil-works/pi)** (`pi-tui`), with custom message/tool renderers, session tree UI, themes, and skills  

---

## Install & update

| Platform | Install |
| --- | --- |
| macOS / Linux / WSL | `curl -fsSL …/install.sh \| bash` |
| Windows PowerShell | `irm …/install.ps1 \| iex` |
| From source | `bun install && bun run build && bun run link` |

Self-update: `/update` in the TUI or `loop update`. Pin with `LOOP_VERSION`. Uninstall with `LOOP_UNINSTALL=1` (keeps `~/.loop` config).

---

## Links

- **Source:** [github.com/notshekhar/loop](https://github.com/notshekhar/loop)  
- **License:** MIT  
- **Credits:** built on [pi](https://github.com/earendil-works/pi) (Mario Zechner / earendil-works) and the Vercel AI SDK  

If you already use Claude Code hooks, MCP servers, or `AGENTS.md`, Loop is designed to meet you where you are — same machine, more models, tree-shaped history.
