# VS Code extension

A chat panel in VS Code where an agent edits the folder you have open. Talks only to DevAgentForce on **the same machine**. Zed and JetBrains: *ACP*.

## Connect

1. Install the `.vsix`: Extensions → **…** → *Install from VSIX*. DevAgentForce must be installed; the extension starts it if stopped.
2. Open a Git folder, the DevAgentForce panel, **Connect**.
3. The browser opens **Connect editor**: check the code matches, **Approve**. Code lasts 5 min; no token copied by hand.
4. Unknown folder? **Add this folder** registers it as a local repository.

## How a chat works

- One message = one turn. Edits stay **uncommitted** for review in Source Control: no commit, push, PR, plan gate, verifier or work retries.
- Each chat is also a task (`VSC-…` key), open in the dashboard. Its Messages panel feeds the chat; **Run** and **Continue** do not apply.
- Uses your models, rotation profiles and MCP servers; still switches model when a provider fails.
- **Stop** ends the turn; the chat stays usable. After a worker restart the cut turn shows failed — send again.

## Free and Pro

- **Free** — one chat at a time, API-key billing, Default profile.
- **Pro** — named profiles, up to 4 chats (Settings → General → **Parallel editor chats**), messages that reach a working agent (Claude, Codex, Pi). Subscription billing needs the Max entitlement.

## Problems

- **"Waiting"** — another chat or task holds the folder, or the parallel limit; starts by itself.
- **Pairing expired** — **Connect** again.
- **Asked to connect again** — token revoked, or unused 90 days.
- **Disconnect a machine** — Settings → **Integrations** → **Revoke**. Disconnecting in VS Code only removes the local token.
- **Error 400 after an update** — update worker and dashboard together, restart.

---

[← Handbook index](README.md) · [Full documentation on capitaltools.app](https://capitaltools.app/devagentforce/docs#vscode)
