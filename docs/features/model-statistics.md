# Model statistics

**Free.** Which model does which work best — measured on your own tasks, not on public benchmarks. **Pro** adds recommendations.

## What you get

- **Settings → Statistics.** Last 7, 30, 90 days or all time. Every finished attempt counts for the concrete model that ran it, also behind a `-latest` alias.
- **Tabs:** Overview, By kind (feature, bugfix, refactor, tests, docs, ops, research, code review…), Long-running, Honesty, Reviewers, Reliability.
- **Quality success.** Success with no false claim, not reverted, not reworked within a week, not rated 👎.
- **Honesty checks.** "Tests pass" when they failed. Files claimed but missing from the diff. References to things that do not exist. "Done" with nothing delivered.
- **Fair numbers.** `72 % ±9 (n=34)` with a 95 % interval. Under 10 runs: never ranked. Provider errors do not count against a model.
- **List-price cost.** Subscription runs are charged `$0` but still compare by what the tokens would cost by API.
- **Your signal.** 👍 / 👎 on a finished task; correct the *kind of work*. Merged, closed and reverted PRs are picked up for 14 days.
- **Recommendations (Pro).** *Best for bugfix: …* under the task form's rotation select; **Apply order** in the profile editor. Advice only.
- **Dashboard token share.** Tokens per vendor, and Claude's share against a Claude Pro subscription.

```mermaid
flowchart LR
  A["Finished attempt"] --> E["Evals: outcome, honesty, behaviour"]
  E --> M["Per-model metrics"]
  H["👍 / 👎, PR merged or reverted"] --> M
  M --> S["Statistics"]
  S --> R["Recommendations (Pro)"]
  R --> P["Rotation profile order"]
```

Pick the model by evidence, per kind of work.

**Related:** [Handbook: statistics](../handbook/statistics.md) · [Model rotation](model-rotation.md) · [Agent backends](agent-backends.md) · [Review loop](review-loop.md) · [Testing strategy](../engineering/testing-strategy.md) · [Product docs](https://capitaltools.app/devagentforce/docs#statistics)
