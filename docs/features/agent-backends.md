# Agent backends

**Free** for all four backends, the Default model rotation profile and API-key billing. **Pro** adds subscription billing and named rotation profiles. Each task runs on a [model rotation profile](model-rotation.md) and switches model by itself when a provider fails.

## Vendors

| Vendor | Agent CLI | Notes |
|---|---|---|
| Anthropic | Claude Code | Most exercised path |
| OpenAI | Codex | |
| Google | Antigravity | Gemini 4 (Hydrogen default, Neon, Carbon, Helium). Effort level is in the model name. Also serves Claude Opus / Sonnet |
| Pi | Pi coding agent | Any OpenAI-compatible endpoint. Off by default |

Worktree, verifier, retries and delivery stay the same for every vendor.

## Features

- **Floating aliases.** "Latest Opus" resolves to the newest model. Settings shows the mapping.
- **Model rotation.** An ordered profile of vendor + model + billing steps. Quota, outage or rejected key → next step with a handover (diff, commits, last failure, your messages). Work failures never switch. Replaced the per-task backup vendor. See [Model rotation](model-rotation.md).
- **Switch on demand.** **Switch model** on the task page, or `model:<name>` in the text — also per phase (`for planning model:a`).
- **Rate limits.** A short limit is retried once on the same model, then the next step. No task attempt spent.
- **Model statistics.** Which model does which work best, on your own tasks. See [Model statistics](model-statistics.md).
- **Token accounting.** Input, cache-read and output tokens per attempt. Feeds cost charts.
- **Vendor switch.** Settings → Vendors → **Active**. Inactive: hidden, new tasks refused, queued fail, running finish.
- **System LLM.** Fill Task, plans, compaction and Ask Agent use a separate, cheaper model.

```mermaid
flowchart LR
  T["Task"] --> P["Primary agent"]
  P -- "short 429" --> B["Retry once"]
  B --> P
  P -- "quota, outage, bad key" --> F["Next rotation step + handover"]
  P -- "success" --> V["Verifier, delivery"]
  F --> V
```

## Billing modes

| Mode | Edition | How |
|---|---|---|
| API key | **Free** | Per-token billing. Needed for cost tracking and dollar budgets |
| Subscription | **Pro** | API key removed from agent env. CLI uses host login: Claude Max, ChatGPT Plus, Google AI Pro or Ultra. Reports zero cost |

An API-key run never falls back to a subscription. Missing or rejected key: the task stops and says why. An API step needs that vendor's key; without it the step shows as unavailable.

## Pi

1. Settings → Vendors → turn Pi on, install.
2. Add an endpoint. Presets: OpenRouter, Z.AI, Z.AI Coding Plan, Phase Router. Or **Import** this machine's own Pi setup.
3. Press **Test**. It proves the model can call tools.
4. **Scan** finds models on saved endpoints and local model servers.
5. Set per-token prices on paid models to enforce dollar budgets.

- Always billed by API key.
- macOS and Linux: OS sandbox by default. Writes only task folders. No SSH, cloud or agent credentials. Network open.
- Windows or no sandbox: run untrusted repositories on a disposable VM.
- Approved Pi packages pin to an exact version, install once, enable per run.

**Claude on Microsoft Foundry:** `CLAUDE_CODE_USE_FOUNDRY=1` plus the Foundry resource or base URL. Bills as API.

Every vendor has outages. Same harness, swappable agent: route each job to the best model and compare on verified results.

**Related:** [Product docs](https://capitaltools.app/devagentforce/docs#vendors) · [Agents, models and billing](../handbook/vendors.md) · [Settings](../handbook/settings.md) · [Architecture](../engineering/architecture.md) · [Design decisions](../engineering/design-decisions.md) · [Context economy](../engineering/context-economy.md) · [Overnight multi-vendor batch](../../use-cases/03-overnight-multi-vendor-batch.md) · [Free vs Pro](../editions.md)
