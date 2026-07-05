# FAQ

### Is RIVE really open source?

Yes. RIVE is a fork of [opencode](https://github.com/sst/opencode), which is MIT-licensed. You can read it, run it, fork it, and ship your own. The MIT license and upstream attribution are retained.

### Why fork opencode instead of Claude Code (or the leaked Claude Code source)?

Because we wanted a foundation that is *actually* open and that we can build a public product on without legal landmines. The "openclaude" / leaked-Claude-Code repositories are derived from Anthropic's **proprietary** source (a 2026 source-map leak); their MIT labels don't cover code they don't own the copyright to, and that code is under active takedown. opencode is genuinely MIT, provider-agnostic, and designed to be rebranded — the right base for a real, public, open tool.

### Do I need the $RIVE token to use it?

No. The agent works with no token at all. `$RIVE` is a community/publicity flag, not a requirement and not how you pay for anything. See [$RIVE](token.md).

### How do I pay for inference, then?

You pay **Chutes** per token (fiat or TAO) with a `cpk_...` API key from [chutes.ai](https://chutes.ai). RIVE itself is free.

### Which model should I use?

**GLM 5.2** (default) for big-context, judgment-heavy work; **Kimi K2.6** for long autonomous runs; **DeepSeek V3.2** for fast, cheap iterations. See [The open models](concepts/models.md).

### Are open models as good as the top closed models?

Close, not identical. The best closed models still hold a slim lead on the hardest tasks. RIVE's bet is that a frontier *open* model in a good agent clears the bar for most real work — and that owning your stack is worth the trade. We don't claim "strictly better."

### Is my code private?

Your prompts and code go to whichever Chutes operator serves your model. Chutes offers confidential-compute (`-TEE`) model variants where the operator can't read the payload — RIVE defaults to these. As always, understand your provider's trust model before sending anything sensitive; nothing here is a guarantee.

### Is it reliable? It's "decentralized."

Decentralized inference can hit per-model rate limits (429s) under load. RIVE should use backoff and a fallback route; don't make one model the sole path for latency-critical work. This is the tradeoff for not having one company hold the off-switch. See [Decentralized inference](concepts/decentralized-inference.md).

### Can I use a different provider or my own GPU?

Yes. RIVE inherits opencode's provider system — point it at any OpenAI-compatible endpoint (another network, or local vLLM/llama.cpp/Ollama). Chutes is the default, not a lock-in.

### Is "RIVE" affiliated with rive.app?

No. rive.app is an animation/graphics tool; RIVE here is an unaffiliated coding agent. A naming/domain strategy is on the [roadmap](roadmap.md).

### Where's the website?

[chaosgremlin.fun](https://chaosgremlin.fun).
