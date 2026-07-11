---
title: "Digg - Kubernetes TUI"
date: "2026-06-23"
updated: "2026-06-23"
slug: "digg"
github: "https://github.com/notshekhar/digg"
demo: "https://github.com/notshekhar/digg"
technologies: ["TypeScript", "Bun", "Kubernetes", "kubectl", "CLI", "TUI"]
type: "bed"
status: "active"
details-included: true
---

# Digg — Kubernetes TUI

**Digg** is a fast Lens/k9s-style Kubernetes cockpit for your terminal. Browse **any** resource — built-ins and CRDs — with a rich per-kind dashboard, live **events** on every object, log streaming, **shell into pods**, **port-forwarding**, and day-2 actions like scale, restart, cordon/drain, and suspending crons.

It wraps your local `kubectl`, so every auth method (client certs, tokens, and exec plugins like aws/gcp/oidc) works out of the box. Built in Bun on `@earendil-works/pi-tui`.

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/notshekhar/digg/main/install.sh | bash
```

Prebuilt binary — no Node or Bun required at runtime. `kubectl` must be on your PATH.

## Usage

```bash
digg            # launch the cluster browser
digg update     # update to the latest version
digg version    # print the version
```

## Highlights

- **Any resource kind** — press `:` and jump to built-ins or any CRD in the cluster
- **Live events** on every object, right where you're looking
- **Logs, exec, port-forward** without leaving the TUI
- **Day-2 actions** — scale, restart, cordon/drain, suspend cron
- **Namespace and context switching**, YAML view/edit, and describe
- Vim-style navigation (`j`/`k`, `g`/`G`, `/` to filter)
