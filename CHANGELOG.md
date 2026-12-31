# Changelog

Full dated history: **[capitaltools.app/devagentforce/changelog](https://capitaltools.app/devagentforce/changelog)**.

## 2.0 — current

### December 2026 update

**Agents**
- Model rotation profiles replace the backup vendor. Quota, outage or a rejected key → the next step, with a handover. Work failures never switch. Out of quota everywhere → waits, resumes by itself.
- **Switch model** on a running task. `model:<name>` in a description or message, also per phase.
- Model statistics: success, quality, honesty, cost per model and kind of work. Pro: recommendations.
- Gemini 4 Hydrogen (default), Neon, Carbon, Helium. Claude on Microsoft Foundry. Pi: Phase Router preset, import this machine's Pi setup.

**Editors**
- VS Code extension: chat with an agent in your open folder, edits left uncommitted. Pro: up to four chats.
- ACP bridge for Zed and JetBrains — Pro.

**Knowledge and tools**
- Embeddings: local by default, or OpenAI, OpenAI-compatible, Gemini, Ollama. Code search ranks names and paths, takes rewordings.
- External MCP servers: OAuth sign-in. Artifacts appear while the agent works.
- Skills `/improve-text` and `/image2text` (Pro). Ideas: autosave, **Skill Run**.
- Every task you start gets its repository's secrets (Pro).

**Operations**
- Sessions: one list grouped by task, no vendor tabs. Light or dark transcripts.
- Desktop: Intel Mac; Linux as `.deb` and `.AppImage`.
- Next.js 16 dashboard. Rust native helpers.
- `AB#<id>` links Azure work items to the PR.

### Launch

Rebuilt from the ground up. Go worker. Next.js dashboard. PostgreSQL with pgvector. Native installers and a desktop app for Linux, macOS and Windows.

**Agents**
- Four vendors: Claude Code, Codex, Antigravity, Pi.
- Pi opens any OpenAI-compatible endpoint — and local models via Ollama, LM Studio, llama.cpp, vLLM.
- Switch any vendor on or off.
- `-latest` aliases always run the newest model.
- Context overflow? Compacts once, retries free.

**Workflows and review** — Pro
- Plan → approve → implement. Plan in `PLAN.md`, code in a PR.
- Custom workflows: conditions, routing, review loops, sign-offs, USD budget.
- One review step across two or three vendors.
- Evidence-only findings. Your rules in `.daf/review-rules`.
- Artifacts page for `RESULT.md` and `PLAN.md`.

**Operations**
- Schedules keep per-run history.
- `{{placeholders}}` in templates become required inputs.
- Update: re-run the installer. A notice shows the command.
- Desktop app. Bundled database. Dictation. Nine languages.
- Bug reports from the Logs page, diagnostics attached.

**Security**
- Invisible characters stripped. Untrusted text marked as data.
- New or changed MCP write tools held for review.

[Editions](docs/editions.md) · [Features](docs/features/README.md)
