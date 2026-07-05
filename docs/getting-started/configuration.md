# Configuration

RIVE configures the same way opencode does — a JSON config the agent discovers as `opencode.json` / `opencode.jsonc` / `config.json` (project root or `~/.config/`). RIVE ships with one wired for Chutes out of the box.

## The shipped config

`opencode.json` at the repo root:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "theme": "rive",
  "model": "chutes/zai-org/GLM-5.2-TEE",
  "provider": {
    "chutes": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Chutes (decentralized)",
      "options": {
        "baseURL": "https://llm.chutes.ai/v1",
        "apiKey": "{env:CHUTES_API_KEY}"
      },
      "models": {
        "zai-org/GLM-5.2-TEE":        { "name": "GLM 5.2 · 1M ctx",      "limit": { "context": 1048576, "output": 65535 } },
        "moonshotai/Kimi-K2.6-TEE":   { "name": "Kimi K2.6 · long-horizon", "limit": { "context": 262144,  "output": 65535 } },
        "deepseek-ai/DeepSeek-V3.2-TEE": { "name": "DeepSeek V3.2",        "limit": { "context": 131072,  "output": 65536 } }
      }
    }
  }
}
```

### What each piece does

- **`provider.chutes`** — a custom provider. The id (`chutes`) can be anything.
- **`npm: "@ai-sdk/openai-compatible"`** — tells the agent to talk to any OpenAI-compatible API.
- **`options.baseURL`** — Chutes' endpoint, `https://llm.chutes.ai/v1`.
- **`options.apiKey`** — `{env:CHUTES_API_KEY}` reads the key from your environment. `{env:...}` and `{file:...}` interpolation are supported.
- **`models`** — a map of **exact Chutes model IDs** → display metadata. The key must match an `id` from `GET https://llm.chutes.ai/v1/models`.
- **`model`** (top level) — the default, in `provider/model` form: `chutes/zai-org/GLM-5.2-TEE`.
- **`theme: "rive"`** — the RIVE terminal theme (the dithered-dread / amber palette).

## Switching models

In the TUI, use the model picker. Or set the default in config, or pass it per run:

```bash
rive --model chutes/moonshotai/Kimi-K2.6-TEE
rive run --model chutes/deepseek-ai/DeepSeek-V3.2-TEE "explain this repo"
```

## Adding a model

Add an entry to `provider.chutes.models` with the exact id from `/v1/models`. For example, to add a Qwen coder:

```json
"Qwen/Qwen3.5-397B-A17B-TEE": { "name": "Qwen 3.5", "limit": { "context": 262144, "output": 65535 } }
```

> **Model IDs drift fast.** Chutes' catalog turns over often. Before relying on an id, list the live catalog:
> ```bash
> curl -s -H "Authorization: Bearer $CHUTES_API_KEY" https://llm.chutes.ai/v1/models | jq '.data[].id'
> ```

## Pointing somewhere other than Chutes

Because RIVE inherits opencode's provider system, you can add any other OpenAI-compatible endpoint the same way — a different decentralized provider, or your own local GPU server (vLLM/llama.cpp/Ollama). RIVE is not locked to Chutes; Chutes is just the default open network.

## Next

→ [Quickstart](quickstart.md)
