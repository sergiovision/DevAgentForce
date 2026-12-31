# Editor integrations: VS Code and ACP

**Free:** the VS Code extension, one chat at a time. **Pro:** up to four parallel VS Code chats, live steering, and the ACP bridge for Zed and JetBrains IDEs.

## VS Code extension

- **Chat in the editor.** An agent edits the folder you have open. Edits stay **uncommitted** — review them in Source Control. No push, no PR.
- **Same machine only.** Talks to the local DevAgentForce, starts it if stopped. Never to a remote dashboard.
- **Pairing, no tokens to copy.** **Connect** → approve a matching code in the browser (valid 5 minutes). Revoke any machine in Settings → Integrations.
- **A chat is a task.** `VSC-…` key, visible in the dashboard; its Messages panel feeds the chat.
- **Your setup.** Your models, rotation profiles and MCP servers; still switches model when a provider fails.
- **Pro.** Named profiles, up to 4 chats (Settings → General → *Parallel editor chats*), messages that reach a working agent (Claude, Codex, Pi).

## ACP bridge for Zed and JetBrains (Pro)

- `devagentforce-acp` speaks the **Agent Client Protocol** over stdio and forwards to the [A2A gateway](a2a-gateway.md) with an Agent Peer token. The editor never sees the internal API.
- **ACP editor preset** on Agent Peers: allowed repos, human plan approval, `patch` flow, daily quota, cost and time caps.
- `devagentforce-acp --setup` checks URL and token, saves at mode `0600`. HTTPS required except `localhost` and Tailscale `.ts.net`.
- **Plan gate in the editor:** Approve plan / Reject plan. Dismissing never bypasses it.
- **Patch, not push:** `git apply --3way` after `--check`, uncommitted; your edits survive. Declined or conflicting → the `.mbox` path.

```mermaid
flowchart LR
  VS["VS Code"] -- "paired token" --> L["Local DevAgentForce"]
  Z["Zed / JetBrains"] -- "stdio" --> ACP["devagentforce-acp"]
  ACP -- "Agent Peer token" --> G["A2A gateway"] --> L
  L --> W["Agent in worktree or your folder"]
```

Keep the agent beside your code, with the same governance as the dashboard.

**Related:** [Handbook: VS Code](../handbook/vscode.md) · [Handbook: ACP](../handbook/acp.md) · [A2A gateway](a2a-gateway.md) · [MCP](mcp.md) · [Model rotation](model-rotation.md) · [Product docs](https://capitaltools.app/devagentforce/docs#vscode)
