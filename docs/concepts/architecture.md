# How it works

RIVE is three open layers stacked so that no single one of them owns you.

```
  You ──▶ RIVE agent ──▶ Chutes (decentralized) ──▶ open model ──▶ back to you
          (open source)   (OpenAI-compatible API)    (open weights)
```

## The agent layer (RIVE / opencode)

RIVE is a fork of **[opencode](https://github.com/sst/opencode)** — a mature, MIT-licensed, provider-agnostic terminal coding agent written in TypeScript and run on Bun. We forked it rather than reimplementing an agent (and explicitly rather than building on leaked proprietary code) because it is *genuinely* open and designed to be repointed and rebranded.

From opencode, RIVE inherits a production-grade agent harness:

- **The TUI** — a full terminal UI (built on `@opentui`) with streaming, a model picker, diff review, theming, and a one-shot `run` mode plus a headless `serve` mode.
- **Tools** — file read/edit, shell execution (with approval), search, and more — the loop that lets the model actually change your codebase.
- **Config** — discovered as `opencode.json` / `.jsonc` / `config.json` at the project and global level, with `{env:...}`/`{file:...}` interpolation.
- **Providers** — a pluggable model-provider system; any OpenAI-compatible endpoint is a first-class citizen via `@ai-sdk/openai-compatible`.
- **Agents, skills & plugins** — extension points for customizing behavior.

### What RIVE changes

- **Wires Chutes** as the default provider (`opencode.json`) and the three open models.
- **Rebrands** the identity — the `rive` terminal theme (dithered-dread / amber palette), the RIVE wordmark, titles and labels.
- **(In progress)** a curated skill/harness layer tuned for open models — see [Optimized skills](optimized-skills.md).

## The inference layer (Chutes)

RIVE talks to **[Chutes](https://chutes.ai)** over a standard OpenAI-compatible API (`https://llm.chutes.ai/v1`). Chutes is a decentralized inference network on Bittensor: many independent operators serve model endpoints, the network meters demand, and you pay per token. Because it speaks the OpenAI protocol, the agent doesn't need any Chutes-specific code — just a base URL and a key. See [Decentralized inference](decentralized-inference.md).

## The model layer (open weights)

The intelligence is supplied by **open-weight** frontier coding models — GLM 5.2, Kimi K2.6, DeepSeek V3.2 — selected in config and swappable in one line. Open weights mean you can pin a version, audit behavior, and, in extremis, self-host. See [The open models](models.md).

## A request, end to end

1. You type a request in the RIVE TUI.
2. The agent assembles context (your message, relevant files, tool definitions, RIVE's system/skill prompts) and sends an OpenAI-format chat completion to `chutes/<model>`.
3. Chutes routes it to an operator serving that model; the model streams back text and tool calls.
4. RIVE executes tool calls (reading/editing files, running commands — gated by your approval), feeds results back, and loops until the task is done.
5. Nothing in this path depends on a single company's continued permission: the client is yours, the model's weights are public, and the inference is supplied by a network.

## Next

→ [The open models](models.md) · [Decentralized inference](decentralized-inference.md) · [Optimized skills](optimized-skills.md)
