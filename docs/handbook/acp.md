# Editor integration via ACP (Zed, JetBrains) (Pro)

`devagentforce-acp` is an **Agent Client Protocol** bridge: start and steer tasks from Zed or JetBrains IDEs without giving the editor your internal API. VS Code: use its own extension.

## How it works

The editor runs `devagentforce-acp` over stdio. It forwards prompts to `/api/pro/a2a` with an Agent Peer token, streams progress and plan approvals back, and offers the resulting `combined.mbox` patch to apply uncommitted.

## Setup

1. **Agent Peers** (`/pro/a2a`) → **ACP editor** preset.
2. Tick **Allowed repos** (defaults pre-filled: `coding`/`research`, human plan approval, `patch` flow, `ACP` keys, daily quota, cost and wall-clock caps) → **Issue credential**.
3. On the editor machine: `devagentforce-acp --setup` — instance URL (`https://…`, `localhost` or `.ts.net`) and the one-shot token. Checked, saved at mode `0600`.
4. Add **DevAgentForce** in Zed or JetBrains via the ACP registry, or as a custom agent pointing at `devagentforce-acp`.

## Plans and patches

- A plan shows its steps: **Approve plan** / **Reject plan**. Dismissing pauses; the gate is never bypassed.
- On finish: **Apply to working tree** (`git apply --3way` after `--check`). Uncommitted; your edits survive. Declined or conflict → the `.mbox` path is printed.
- Free instance: prompts return a Pro licence notice, not a protocol error.

---

[← Handbook index](README.md) · [Full documentation on capitaltools.app](https://capitaltools.app/devagentforce/docs#acp)
