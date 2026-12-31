# Model statistics

**Settings → Statistics** (free) compares the models that ran your tasks — last 7, 30, 90 days or all time. Each finished attempt counts for the concrete model, also behind a `-latest` alias.

## Tabs

- **Overview** — runs, success, quality success, first-attempt pass, hallucination rate, duration, turns, cost. Click a model for its failing checks, linked to tasks.
- **By kind** — per kind of work: feature, bugfix, refactor, tests, docs, ops, research, code review, planning, verification…
- **Long-running** — by task duration.
- **Honesty** — claims that did not hold: "tests pass" when they failed, files claimed but not in the diff, references to things that do not exist, "done" with nothing delivered.
- **Reviewers** — precision of each review-loop model's findings.
- **Reliability** — provider errors per vendor and billing mode.

## Reading the numbers

- `72 % ±9 (n=34)` — rate, 95 % interval, runs. Under 10 runs: greyed, never ranked.
- **Quality success** — success plus no false claim, not reverted, not reworked within a week, not rated 👎.
- Provider errors (quota, outage, rejected key) do not lower a model's rates.
- **List-price cost** — what the tokens would cost by API, so `$0` subscription runs compare too.

## Your input

- **👍 / 👎** on a finished task, optional reason.
- **Kind of work** in the task facts — set automatically on the first run; correct it, or pick *Automatic*.
- Merged, closed and reverted PRs are picked up by themselves for 14 days.

## Recommendations (Pro)

*Best for bugfix: …* on Statistics and under the task form's rotation select; the profile editor can suggest a step order (**Apply order**). Advice only; none under 10 runs.

Dashboard → Analytics → **Statistics**: tokens per vendor, and Claude's share against a Claude Pro subscription (the monthly allowance is an editable estimate).

---

[← Handbook index](README.md) · [Full documentation on capitaltools.app](https://capitaltools.app/devagentforce/docs#statistics)
