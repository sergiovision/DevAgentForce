# Model rotation

**Free:** the Default profile. **Pro:** named profiles, fleet-wide cooldowns, model recommendations. One setting decides which models run a task, in order — and the task switches by itself when a provider fails.

## What you get

- **Profiles, not fields.** An ordered list of 1–8 steps, each vendor + model + billing. One **Model rotation profile** select on New Task, Edit task, Quick Task, templates and repositories. Replaced the old Vendor / Model / Billing and backup-model fields; existing tasks were migrated.
- **Switches only on provider failure.** Quota or usage limit, outage, rejected API key, missing CLI. A short rate limit retries once on the same model first. Red tests, verifier failures and running out of turns are ordinary retries — never a switch.
- **Handover, not a cold start.** The next model gets the diff, commits, last failure and your messages.
- **Waits instead of failing.** Every step cooling down → the task goes back to `queued` (*waiting for quota*) and resumes by itself. After 6 hours of waiting: `rotation_exhausted`.
- **Manual switch.** **Switch model** on the task page, or `model:<name>` in the description or a message (`model:opus-latest`, `model:<endpoint>/<model>` for Pi). No retry spent.
- **Models per phase.** `for planning model:a`, `for subtask write the docs model:b`, `for verification and tests model:c` — each its own pass.
- **Safe billing.** Google steps bill by subscription, Pi steps by API key; a Max step needs the Max entitlement. An API-billed task never moves to a subscription.
- **Pro.** Named profiles (Add, Duplicate, Set as default, Delete); cooldowns shared by every task; *Best for bugfix: …* recommendations and **Apply order** from [model statistics](model-statistics.md).

```mermaid
flowchart LR
  T["Task"] --> S1["Step 1"]
  S1 -- "short 429" --> R["Retry once"] --> S1
  S1 -- "quota, outage, bad key" --> S2["Step 2 + handover"]
  S2 -- "all steps cooling" --> Q["Waiting for quota"] --> S1
  S1 -- "success" --> V["Verifier, delivery"]
  S2 -- "success" --> V
```

An overnight batch keeps moving when one vendor runs dry, without a human and without spending retries.

**Related:** [Handbook: model rotation](../handbook/rotation.md) · [Agent backends](agent-backends.md) · [Model statistics](model-statistics.md) · [Design decisions](../engineering/design-decisions.md) · [Overnight multi-vendor batch](../../use-cases/03-overnight-multi-vendor-batch.md) · [Product docs](https://capitaltools.app/devagentforce/docs#rotation)
