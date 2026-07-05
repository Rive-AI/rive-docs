# Installation

RIVE is a [Bun](https://bun.sh) monorepo (a fork of opencode). Until published builds land (see [Roadmap](../roadmap.md)), you install from source.

## Prerequisites

- **[Bun](https://bun.sh)** ≥ 1.3 — `curl -fsSL https://bun.sh/install | bash`
- **Git**
- A **Chutes API key** (`cpk_...`) — sign up at [chutes.ai](https://chutes.ai). This is what pays for inference (per-token, fiat or TAO). RIVE itself is free and open source.

## From source

```bash
# clone your RIVE fork
git clone https://github.com/<your-org>/rive.git
cd rive

# install dependencies (respects the committed lockfile)
bun install

# run it
bun dev          # = bun run --cwd packages/opencode --conditions=browser src/index.ts
```

`bun dev` launches the RIVE TUI in the current directory. To run it against another project, pass a path: `bun dev ./path/to/project`.

> **Note on native deps:** one optional dependency (`tree-sitter-powershell`, a PowerShell syntax grammar) compiles via `node-gyp`. If you don't have a C toolchain, install with `bun install --ignore-scripts` — the core agent works fine without it; you only lose PowerShell syntax highlighting.

## Set your key

```bash
export CHUTES_API_KEY="cpk_xxxxxxxx"
```

Add it to your shell profile to persist it. RIVE reads it via `{env:CHUTES_API_KEY}` in `opencode.json` (see [Configuration](configuration.md)). Alternatively, run `rive auth login` and add the `chutes` provider interactively.

## Building a standalone binary

```bash
bun run packages/opencode/script/build.ts
```

This produces a distributable build you can put on your `PATH` as `rive`. (A first-class one-line installer is on the [Roadmap](../roadmap.md).)

## Next

→ [Configuration](configuration.md) — the Chutes provider, the models, the theme.
→ [Quickstart](quickstart.md) — your first session.
