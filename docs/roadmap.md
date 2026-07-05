# Roadmap

Where RIVE is, and what's next. Honest about the line between done and planned.

## Done

- ✅ Forked **opencode** (MIT) as the agent foundation — clean, open, provider-agnostic.
- ✅ Wired **Chutes** as a first-class provider (`opencode.json`, OpenAI-compatible).
- ✅ Configured the open-model lineup — **GLM 5.2** (default), **Kimi K2.6**, **DeepSeek V3.2**.
- ✅ RIVE identity in the TUI — the `rive` theme (dithered-dread / amber palette), the RIVE wordmark, titles/labels.
- ✅ Verified end to end that it builds, boots, and resolves the RIVE config + Chutes provider + models.
- ✅ Marketing site live ([chaosgremlin.fun](https://chaosgremlin.fun)) and these docs.

## Next

- [ ] **Live inference smoke tests** across all three models (`rive run "..."` with a real `CHUTES_API_KEY`), with notes on per-model tool-calling behavior.
- [ ] **The curated RIVE skill/harness library** — the real edge over a vanilla open-model agent (see [Optimized skills](concepts/optimized-skills.md)).
- [ ] **Fallback / secondary inference route** — graceful degradation when a model saturates (429s under decentralized load).
- [ ] **Deeper rebrand sweep** — binary/package name, exit badge, any remaining upstream strings (best done with a build to test against).
- [ ] **First-class installer** — a one-line install and published, distributable builds (no build-from-source required).
- [ ] **Public GitHub repo** under the project org.

## Open questions

- **Naming.** "Rive" is also an animation tool ([rive.app](https://rive.app)); RIVE-the-agent is unaffiliated. A domain/handle strategy (or a name revisit) is unresolved and gates a public launch.

## Contributing

The highest-leverage contributions right now are **skills, prompts, and agent workflows** that make open models punch above their weight inside the RIVE loop, and **reliability hardening** for decentralized inference. PRs welcome.
