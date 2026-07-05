# Optimized skills

> **Status: in active development.** This page describes RIVE's intended edge over a vanilla open-model agent. Today RIVE ships opencode's strong harness plus the open-model wiring and identity; the curated RIVE skill/agent library is being built. We'd rather document the direction honestly than overclaim a finished moat.

## Why this layer exists

The best *closed* models still hold a slim lead on the hardest tasks. The way an open-model agent closes that gap is not by waiting for a bigger model — it's by building a **better harness around the model**: sharper system prompts, well-scoped tools, curated skills, and agent workflows tuned to how these specific open models actually behave.

A frontier open model in a great harness can outperform a stronger model in a sloppy one. That harness is where RIVE intends to differentiate.

## The substrate (from opencode)

RIVE inherits opencode's extension points:

- **Agents** — named, scoped agent configurations.
- **Skills** — reusable capabilities the agent can invoke.
- **Plugins** — deeper behavioral hooks.
- **Config-level prompts & rules** — project and global instructions.

## What RIVE is building on top

- **Model-specific tuning.** GLM 5.2, Kimi K2.6, and DeepSeek V3.2 have different strengths and quirks (context handling, tool-call formatting, long-run stability). RIVE's skill set is being tuned per model rather than assuming one-size-fits-all.
- **A curated skill library** for common engineering workflows, shipped as sensible defaults.
- **Harness hardening** for the realities of decentralized inference — retries/backoff, fallback routing, and graceful degradation when a model is saturated.

## Contributing

This is the most valuable area to contribute to. If you have skills, prompts, or agent workflows that make open models punch above their weight inside the RIVE loop, open a PR. See the [Roadmap](../roadmap.md).
