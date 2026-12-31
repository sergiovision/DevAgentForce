# Templates, ideas and schedules

Save the repeat task. Grow ideas into tasks. Run work on a clock.

## Templates (`/templates`)

Preset: description, criteria, type, git flow, model rotation profile, max turns, `/task-verify`. Pick on New Task; edit what differs. For anything typed twice.

## Ideas/Backlog (`/ideas`)

Nested notes tree.
- **Expand / Decompose** (Pro) — system LLM splits an item into a sibling folder (same title) of atomic steps, each scored 0–100.
- **Roll up** — subtree summary into the parent.
- **Drag** — *between* rows to place, *onto* a folder to file. Order saved. Keyboard drag works; F2 renames; filter dims non-matches.
- **Repository binding** — a folder's repo applies to everything inside, unless overridden.
- **Multi-select** — Ctrl/Cmd-click, Shift-click range. **Delete** shows the count; folders take contents. Always confirms.
- **Counts** — pill = direct items; hover = total with sub-folders.
- **Resize** — drag the divider; remembered per browser; stacks below tablet width.

**Convert to Task** — title, body, inherited repo carry over; type from the form (coding, or `research` for a plan). No "Convert to Plan" — the DevPlan skill is unchanged (`POST /internal/generate-plan`).

**Skill Run** — opens the form as a `skill` task, Skill picker focused, the idea's text as description. Like Research, does not mark the idea converted.

**Autosave** — 2 s after you stop typing, and on switching item, leaving or handing off. *"Unsaved changes — autosaving…"* while pending; a failed save says so and keeps your text.

`@Backlog: Root/Payments` in a description hands the agent a whole folder. See *Working across more than one repository*.

Loop: dump → decompose → prune → promote. Pro: Azure DevOps connector files items straight into a folder.

## Jobs (Settings → Jobs)

Cron re-queue of an existing task — nightly checks, weekly sweeps. Run now or stop mid-flight. **Runs**: status, time, summary, `RESULT.md`. Invalid schedules refused with the reason.

---

[← Handbook index](README.md) · [Full documentation on capitaltools.app](https://capitaltools.app/devagentforce/docs#ideas)
