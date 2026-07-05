---
description: A frontier open-source coding agent that runs on the open network.
---

# Introduction

**RIVE** is a frontier open-source coding agent for your terminal. It reads your codebase, edits files, runs commands, and drives multi-step engineering work — the same loop you expect from a top-tier coding agent — but its intelligence comes from **open models running on a decentralized network**, not a single vendor's closed cloud.

It rests on three commitments.

### Open source

RIVE is a real, inspectable, forkable program — a fork of [opencode](https://github.com/sst/opencode) (MIT). There is no black box and no terms-of-service that can quietly change the deal. You can read every line, run it locally, fork it, and ship your own.

### Open models

RIVE comes pointed at the current frontier of **open-weight** coding models — models whose weights are public and whose behavior you can pin, audit, and self-host if you ever need to:

| Model | Why it's here |
| --- | --- |
| **GLM 5.2** | SOTA-class agentic coding, **1M-token context**. RIVE's default. |
| **Kimi K2.6** | Best-in-class long-horizon / autonomous runs (~80% SWE-bench Verified). |
| **DeepSeek V3.2** | Strong, efficient generalist coder. |

Swap any of them, add your own, or point RIVE at a fourth — it's one line of config.

### Decentralized inference

RIVE runs inference on **[Chutes](https://chutes.ai)**, the inference network built on **Bittensor**. There is no single company that can rate-limit, reprice, deprecate, or deplatform your agent. The off-switch isn't in one set of hands.

---

> A coding agent is becoming core infrastructure for how software gets built. Infrastructure that critical shouldn't be a black box you rent from one company. **RIVE is the version you own.**

Start with the **[Whitepaper](whitepaper.md)** for the full argument and architecture, or jump straight to **[Installation](getting-started/installation.md)**.
