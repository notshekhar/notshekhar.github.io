---
title: "Markdown - Terminal Renderer"
date: "2026-06-15"
updated: "2026-07-11"
slug: "markdown"
github: "https://github.com/notshekhar/markdown"
demo: "https://github.com/notshekhar/markdown"
technologies: ["TypeScript", "Bun", "CLI", "TUI", "LaTeX", "Mermaid"]
type: "bed"
status: "active"
details-included: true
---

# Markdown — Terminal Renderer

**Markdown** (`md`) renders markdown — and even LaTeX source — right in your terminal, with syntax highlighting, math, and mermaid diagrams. Point it at a file for a rich interactive viewer, or at a folder to browse everything in it.

Built in Bun on `@earendil-works/pi-tui`, the renderer behind pi.

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/notshekhar/markdown/main/install.sh | bash
```

Prebuilt binary — no Node or Bun required at runtime. Installs both `markdown` and the shorter `md` alias.

## Usage

```bash
markdown                 # browse the current folder (interactive)
markdown <dir>           # browse under <dir>
markdown <file.md>       # open a markdown file in the interactive viewer
markdown <file.tex>      # open a LaTeX file as a readable preview
markdown <file> -p       # print rendered output and exit (also used when piped)

markdown update          # update to the latest version
```

## Highlights

- **Full markdown rendering** with syntax-highlighted code blocks
- **Math support** — inline and block LaTeX math
- **Mermaid diagrams** rendered in the terminal
- **LaTeX files** open as a readable preview, not raw source
- **Interactive folder browser** for reading docs trees
- Pipe-friendly: `-p` prints and exits for use in shell pipelines
