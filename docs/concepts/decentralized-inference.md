# Decentralized inference

RIVE runs its model inference on **[Chutes](https://chutes.ai)**, a decentralized inference network built on **[Bittensor](https://bittensor.com)**. This is the layer that removes the *infrastructure* off-switch — open weights alone don't, if you run them through one company's API.

## What Chutes is

Independent operators run model endpoints on their own GPUs; the Bittensor-based network discovers, routes, and meters demand; you pay per token. Capacity for any given model is supplied by **many** operators, not one company — so there's no single party who can rate-limit you to zero, no single billing relationship to sever, and no single account to suspend.

## How RIVE talks to it

Chutes exposes a standard **OpenAI-compatible** API, so RIVE needs no Chutes-specific code:

- **Base URL:** `https://llm.chutes.ai/v1`
- **Auth:** `Authorization: Bearer cpk_...` (keys are prefixed `cpk_`)
- **Endpoints:** `/v1/chat/completions` (streaming), `/v1/models` (live catalog), with `tools`, `json_mode`, and `reasoning` supported.

In RIVE this is just the `chutes` provider block in [configuration](../getting-started/configuration.md).

## Getting a key & paying

Sign up at [chutes.ai](https://chutes.ai) and create an API key. Billing is **pay-as-you-go** per token — payable in fiat or in **TAO** from a Bittensor wallet. There are low-cost entry plans; check the dashboard for current free-tier/deposit specifics (they change). Indicative pricing at time of writing: GLM 5.2 ≈ $1.40 in / $4.40 out per 1M tokens; DeepSeek V3.2 ≈ $1.00 — well below frontier closed-model rates.

## Reliability: the honest part

Decentralized inference behaves differently from a single hyperscaler, and you should design for it:

- **Per-model saturation.** Availability is per-model, not platform-wide — one model can be busy while others are fine. Expect occasional **429s** under load.
- **Back off, don't hammer.** Use exponential backoff; rapid retries can extend cooldowns.
- **Keep a fallback route.** Don't make a single model the sole path for anything latency-critical — fall back to a second model (or a second provider) on repeated failure.
- **TEE variants** (the `-TEE` ids) run in confidential compute (a privacy upside) but can have different availability/latency than non-TEE.

These are tradeoffs, not dealbreakers — the price of not having one company hold the off-switch.

## Not locked to Chutes

Chutes is RIVE's *default* open network, not a hard dependency. Because RIVE inherits opencode's provider system, you can point it at any OpenAI-compatible endpoint — another decentralized provider, or your own local GPU (vLLM, llama.cpp, Ollama). The principle is what matters: **the inference layer should be one you can replace.**

## Next

→ [Optimized skills](optimized-skills.md) · [$RIVE](../token.md)
