# Artifacts and result files

What a task produces besides code: reports, plans, exports.

## Result folder (Free)

Skill and research tasks, and any task without a repository, get `SKILL_WORK_DIR/<KEY>/` (default `docs/skill-work/<KEY>/` under the install root) with `RESULT.md`. Never inside the repository — `git status` stays clean. Scheduled tasks keep a copy per run (Settings → Jobs → **Runs**).

## Artifacts (Pro)

- **Artifacts** card on the task page (top, once finished). No card = none produced.
- **Sessions** → toolbar **Artifacts** menu: the same list.
- Click to read (Markdown with diagrams, clickable links) or **Download**. Binaries: download only.
- Appear **while the agent works**, within ~10 s of publishing.

A coding task files its approved plan, final message and its **Deliverables folder** (outside the repository). Want a file? Ask: "publish the report as an artifact".

## Limits

- 5 MB per file; 20 files per run from the folder. Latest version only.
- Read-only here — ask the agent to change one.
- Secrets redacted in view; credential files refused.
- No licence: the save is refused with the result-folder path, where the file still is.

---

[← Handbook index](README.md) · [Full documentation on capitaltools.app](https://capitaltools.app/devagentforce/docs#artifacts)
