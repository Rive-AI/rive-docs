# Quickstart

This assumes you've [installed](installation.md) RIVE and set `CHUTES_API_KEY`.

## 1. Start a session

From inside a project:

```bash
rive            # or: bun dev   (from the repo, during development)
```

RIVE opens its TUI, loads the `rive` theme, and connects to Chutes with GLM 5.2 as the default model. Type a request:

```
> add a /healthz endpoint that returns {status:"ok"} and a test for it
```

RIVE will read the relevant files, propose edits, run commands (with your approval), and iterate.

## 2. Switch models mid-task

Open the model picker in the TUI, or restart with a flag:

```bash
rive --model chutes/moonshotai/Kimi-K2.6-TEE     # long-horizon / autonomous
rive --model chutes/zai-org/GLM-5.2-TEE          # 1M context, default
rive --model chutes/deepseek-ai/DeepSeek-V3.2-TEE # fast + cheap
```

A reasonable rule of thumb: **GLM 5.2** for large-context, judgment-heavy work; **Kimi K2.6** for long autonomous runs; **DeepSeek V3.2** for quick, cheap iterations. See [The open models](../concepts/models.md).

## 3. One-shot (non-interactive) mode

For scripts, CI, or quick questions without the full TUI:

```bash
rive run "summarize what this service does and list its external dependencies"
```

## 4. Useful commands

```bash
rive                     # start the TUI in the current project
rive run "<message>"     # one-shot
rive models              # list available models
rive providers           # manage providers / credentials  (alias: rive auth)
rive serve               # headless server
rive debug config        # print the resolved config (confirm provider + models)
rive --help              # everything
```

> `rive debug config` is the fastest way to confirm your Chutes provider and the three models resolved correctly.

## Next

→ [How it works](../concepts/architecture.md) · [Decentralized inference](../concepts/decentralized-inference.md)
