# Model rotation profiles

An ordered list of 1–8 steps, each vendor + model + billing. It replaced the Vendor / Model / Billing and backup-model fields: New Task, Edit task, Quick Task, templates and the repository form show one **Model rotation profile** select, with the step chain and each step's availability. Pin one model = a one-step profile.

## When it switches

- Starts on the first healthy step. Moves on only when the **provider** fails: quota or usage limit, outage, rejected API key, missing CLI. A short rate limit is retried once on the same model first.
- **Work failures never switch** — red tests, verifier, out of turns are ordinary retries.
- The next model gets a handover: diff, commits, last failure, your messages.
- Every step cooling down → back to `queued` (*waiting for quota*), resumes by itself. After 6 h total wait: fails with `rotation_exhausted`. Pro: cooldowns shared by all tasks.

## Edit

**Settings → Vendors → Model rotation**: add, remove, reorder, Save. Google steps bill Max only, Pi steps API only; a Max step needs the Max entitlement. `-latest` aliases keep a step current.
- **Free** — the **Default** profile's steps.
- **Pro** — named profiles: **Add profile**, **Duplicate**, **Set as default**, **Delete profile** (users of a deleted one move to Default; Default cannot be deleted).

New task opens on its repo's profile, else your last one, else Default.

## Switch a running task

- Task page: pick a step → **Switch model**. Current attempt stops; the chosen model continues from a handover. No retry spent.
- Or `model:<name>` in the description or a message: `model:opus-latest`, `model:neon-4-low`, `model:<endpoint>/<model>` (Pi). Last one wins; unknown or ambiguous is refused with candidates; ignored inside backticks or code blocks.
- Per phase: `for planning model:a`, `for subtask write the docs model:b`, `for verification and tests model:c`. Each runs as its own pass; the main model does the rest.
- An API-billed task never moves to a subscription this way.

## Step unavailable

The badge says why: vendor inactive, needs a licence, API key or Pi endpoint, or cooling down after a provider failure. Saving a profile clears a rejected key's cooldown.

---

[← Handbook index](README.md) · [Full documentation on capitaltools.app](https://capitaltools.app/devagentforce/docs#rotation)
