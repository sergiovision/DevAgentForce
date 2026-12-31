# Repository memory (Pro)

What agents learned per repo: notes, facts, decisions, gotchas, optional transcripts. Searchable at once. A hint, not a verified claim. Secrets removed first.

## Settings → Memory

- **Recall** — exact-word matching beside meaning, weak-match floor, memories per prompt, related repos' same-topic memories.
- **Retention** — prefer recent; archive unused (never *helpful* ones).
- **Learning** (on) — rank by feedback, lesson on failure (repeats counted), keep transcripts.
- **Hygiene** — report-only check every 6 h; duplicate similarity, unused threshold.

## Search by meaning

Keyword search until embeddings are on. Set `EMBEDDING_PROVIDER` (`sidecar`, `openai`, `openai-compatible`, `gemini`, `ollama`) with model and key, restart. A cloud provider receives the text it embeds; `sidecar` and `ollama` can run locally. Changed provider or model? `devagentforce-admin reembed`; until then, keyword fallback.

Code and doc search ranks names and paths first, accepts up to three rewordings, lists related files.

## Memory card (repo page)

Search, filter (kind, flagged, failure lessons); facts in their own table. Per row: helpful, not helpful, flag stale/wrong with reason, invalidate (kept, not recalled).

**Health** — duplicates, outdated, flagged, unused; *Run now*. **Merge** (keep best, archive rest), **Invalidate**, **Dismiss** (until they change). Nothing deleted; the check changes nothing.

---

[← Handbook index](README.md) · [Full documentation on capitaltools.app](https://capitaltools.app/devagentforce/docs#pro)
