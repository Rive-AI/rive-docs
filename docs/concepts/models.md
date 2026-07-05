# The open models

RIVE ships pointed at the open frontier of coding models. All three are **open-weight** — public weights you can inspect, pin, and self-host — served on Chutes.

| Model | Chutes ID | Context | Best for |
| --- | --- | --- | --- |
| **GLM 5.2** | `zai-org/GLM-5.2-TEE` | **1,048,576** | Default. SOTA-class agentic coding; huge context for whole-repo work. |
| **Kimi K2.6** | `moonshotai/Kimi-K2.6-TEE` | 262,144 | Long-horizon, autonomous multi-step runs. ~80% SWE-bench Verified. |
| **DeepSeek V3.2** | `deepseek-ai/DeepSeek-V3.2-TEE` | 131,072 | Fast, cheap, strong generalist coder. |

> The `-TEE` suffix denotes Chutes' confidential-compute (Trusted Execution Environment) variants. Non-TEE variants may also exist for some models.

## Which to use

- **GLM 5.2** — the default. Reach for it when context is large or judgment matters (architecture, multi-file refactors, reading a big codebase). The 1M window means whole-repo context without aggressive trimming.
- **Kimi K2.6** — long autonomous runs where the agent keeps iterating over many tool calls with minimal hand-holding.
- **DeepSeek V3.2** — quick, cheap iterations; great default for tight loops and simpler edits.

## Switching & adding

Set the default in `opencode.json` (`"model": "chutes/<id>"`), pick in the TUI, or pass `--model chutes/<id>`. Add any other Chutes model by adding its exact id to `provider.chutes.models`. A strong fourth option to consider is **Qwen3.5** (`Qwen/Qwen3.5-397B-A17B-TEE`).

## Honest notes

- **The frontier is a moving target.** These ids are current as of writing; the open-model landscape turns over roughly monthly (Kimi, DeepSeek, GLM all ship fast). **Always reconcile against the live catalog:**
  ```bash
  curl -s -H "Authorization: Bearer $CHUTES_API_KEY" https://llm.chutes.ai/v1/models | jq '.data[].id'
  ```
- **Open vs closed.** The very best closed models still hold a slim lead on the hardest benchmarks (and benchmark saturation — e.g. SWE-bench Verified vs the harder SWE-bench Pro — means take headline numbers with care). RIVE's bet is that a frontier *open* model inside a good agent clears the bar for most real work, and the sovereignty is worth the trade.
- **Tool calling varies by model.** All three advertise tool/function calling, but behavior isn't uniform across a decentralized fleet — test your chosen model's tool use on your workload.

## Next

→ [Decentralized inference](decentralized-inference.md)
