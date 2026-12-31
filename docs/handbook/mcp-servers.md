# External MCP servers for task runs

**Settings → MCP Servers** (`/settings/mcp`, free) registers external MCP servers — docs, trackers — agents may use during a task. A run never sees your own CLI's servers or the repo's `.mcp.json`: only what is registered here **and attached to the task's repository**. Not the platform's own server (*The MCP server*).

## Add one

1. **Add server** — name, then a command (stdio) or URL (http). Header and env values reference stored secrets. Or **Import from .mcp.json** on the repo page.
2. **Test & discover** reads its tools; the first set is approved as is.
3. **Attach** on the repository page. Unattached = never used.

Ask Agent can also turn a pasted entry (secrets removed) into a card that registers, attaches and tests it.

## OAuth sign-in

Hosted server answers "unauthorized" and supports browser sign-in → **Sign in** on its row; the token goes straight into the secrets store.
- Dashboard over plain http on a LAN/Tailscale address: the sign-in returns to `localhost`. Page does not load? Paste its full address into **Finish sign-in** within 10 min. HTTPS avoids this.
- Later `Unauthorized` = expired: **Sign in** again.
- Servers accepting only pre-registered clients: not supported.

## Held for review

A newly added write tool, or a changed description of an approved one → **Held for review**. Tasks keep the approved tools. **Review** → compare → **Approve**.

## Which tools an agent gets

- Read tools always; write tools only in tasks created from the dashboard.
- Delete/destroy tools also need `MCP_WRITE_TOOLS_ENABLED=true`.
- Review-loop reviewers: read only.
- Claude, Codex, Antigravity can use them; **Pi cannot**. The **Agent vendors** card shows what each CLI mounts.

---

[← Handbook index](README.md) · [Full documentation on capitaltools.app](https://capitaltools.app/devagentforce/docs#mcp-servers)
