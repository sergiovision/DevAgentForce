# Agents, models and billing

Every task runs on a coding-agent CLI, chosen by its **model rotation profile** (see *Model rotation*).

| Vendor | CLI | Notes |
|---|---|---|
| **Anthropic** | `claude` | Claude Code. Most exercised |
| **Google** | `agy` | Antigravity. Effort in the name: `gemini-4-hydrogen-high` (default), `gemini-4-neon-high`, `gemini-4-carbon-high` (ex-Argon), `gemini-helium-high`. agy also serves `claude-opus-5-5-high` / `claude-sonnet-5-5-high` |
| **OpenAI** | `codex` | |
| **Pi** | `pi` | Any OpenAI-compatible endpoint (OpenRouter, Z.AI). Off by default |

- `claude-opus-latest`, `gpt-latest` float to the newest; Settings shows the mapping.
- CLI missing on the worker → instant *"CLI not found"*.
- **Active** off (Settings → Vendors): hidden from pickers; new tasks refused, queued fail, running finish. Saved records keep the value.

## Pi

**Settings → Vendors**: on → install (Node 22.19+) → endpoint (OpenRouter, Z.AI, Z.AI Coding Plan, Phase Router — a Coding Plan key needs its own preset; **Import** reads this machine's own Pi setup) → **Test** (proves tool calls). Models show as `provider/model`. Always API billing; never System LLM.
- **OS sandbox** macOS/Linux (`pi_sandbox`: Off, Auto, Required): writes only task folders, no credentials, network open. Otherwise, and on Windows: untrusted repos on a disposable VM.
- Price paid models so a dollar budget (Pro) applies.
- **Pi packages** — pinned `npm:`/`git:`. **Install**, enable. They run in Pi and can read the endpoint key.

## Billing

- **Max (subscription)** — API key stripped; host OAuth login (Claude Max, ChatGPT Plus, Google AI Pro). Flat fee. Usual choice. Cost charts read `$0`; Statistics shows its list price.
- **API Platform** — CLI uses your key, per-token. Needed for cost tracking.

## Which model a task uses

- **Model rotation profile** — ordered vendor + model + billing steps; switches by itself on quota, outage or a rejected key. Settings → Vendors → Model rotation; see *Model rotation*. It replaced the per-task backup vendor/model.
- **429**: a short limit is retried once, then the next step of the profile — no retry spent. Cause: too many concurrent tasks per vendor.
- Compare models on your own tasks: Settings → Statistics (*Model statistics*).

## Claude on Microsoft Foundry

`CLAUDE_CODE_USE_FOUNDRY=1` and `ANTHROPIC_FOUNDRY_RESOURCE` (or `ANTHROPIC_FOUNDRY_BASE_URL`), plus `ANTHROPIC_FOUNDRY_API_KEY` unless the host has an Azure identity. Bills as API.

**System LLM** (Settings) is separate: a cheaper model for Fill Task, DevPlan, compaction, this assistant. Own vendor, model, billing.

---

[← Handbook index](README.md) · [Full documentation on capitaltools.app](https://capitaltools.app/devagentforce/docs#vendors)
