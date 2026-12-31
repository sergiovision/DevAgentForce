# Design decisions

Eight decisions. Three structural, five runtime. Each as Context / Decision / Consequences.

```mermaid
flowchart LR
  subgraph S["Structure"]
    D1["1 Feature modules"] --> D2["2 Map checked by imports"] --> D3["3 Typed seams"]
  end
  subgraph R["Runtime"]
    D4["4 Multi-vendor"] --> D5["5 Model rotation"]
    D6["6 Error-class retries"] --> D8["8 Rate-limit backoff"]
    D7["7 Repo map"]
  end
  D3 -. "enables" .-> D4
```

## 1. Feature modules on a small kernel

- **Context.** Code grew by licence tier, not domain. AI agents do much of the development and work best when one feature is one folder.
- **Decision.** Vertical feature modules on a small platform kernel, reached in behaviour-preserving steps. The worker owns all writes.
- **Consequences.** Every step keeps the gate green against a baseline. Phase order frozen. Tests enforce: the kernel imports no feature. A Pro build without a licence runs the free capability set.

## 2. Module map checked against the import graph

- **Context.** A whiteboard map is a hypothesis. Go forbids import cycles.
- **Decision.** Validate the map against the real import graph, tests and Pro build included. Change the map where the graph disagrees.
- **Consequences.** Each placement backed by evidence. Cycle risks found before the move get seam interfaces. Platform packages import only platform packages.

## 3. Typed capability seams, one composition root

- **Context.** Free and Pro were joined by eleven mutable globals. Nobody could tell what a nil hook meant.
- **Decision.** Each seam is a typed interface owned by its consumer, with a free default matching old behaviour. One composition root wires Free or Pro.
- **Consequences.** Allowed global hooks: zero, enforced by test. One recipe per new capability. Deleting all Pro sources still builds and passes ([free-tree check](testing-strategy.md)).


```mermaid
flowchart TB
  CR["Composition root"] --> K["Platform kernel"]
  CR --> F["Free feature modules"]
  CR --> P["Pro feature modules"]
  F -- "typed seam" --> K
  P -- "typed seam" --> K
  K -. "never imports" .-> F
  K -. "never imports" .-> P
```

## 4. Multi-vendor agent backends

- **Context.** One provider means its prices, limits, outages and roadmap.
- **Decision.** One adapter per vendor: Claude Code, Codex, Antigravity (Gemini), Pi (OpenAI-compatible). Per-task model rotation profile of vendor, model and billing steps.
- **Consequences.** Four formats to parse, pinned by recorded fixtures and fake CLIs. When Google retired its old Gemini CLI, only one adapter changed.

## 5. Model rotation profiles

- **Context.** An overnight batch dead on one rate limit wastes the night. A single backup vendor, tried only after all retries, came too late and too rarely.
- **Decision.** Each task runs on an ordered profile of 1–8 vendor + model + billing steps. Only provider failures switch: quota, outage, rejected key, missing CLI. A short rate limit retries once first. Work failures never switch. The next model gets a handover: diff, commits, last failure, operator messages. Every step cooling → the task waits for quota and resumes by itself (fails after 6 h).
- **Consequences.** No human needed, no retry spent on a provider's problem. Cooldowns are shared fleet-wide (Pro). Each switch is its own event, so cost and per-model statistics stay attributable. Replaced the per-task backup vendor/model; old tasks were migrated to two-step profiles.

## 6. Retries by error class

- **Context.** "Append stderr and retry" burns sessions and repeats mistakes.
- **Decision.** 20+ classification rules across Python, TypeScript/Node, .NET, Rust, Go, Java, git, shell. Recoverable gets a hint. Hard or repeated escalates.
- **Consequences.** Fewer wasted attempts, clearer reports. Rules need upkeep. Unknown errors fall back to plain evidence.


```mermaid
flowchart TD
  E["Attempt failed"] --> C{"Classify"}
  C -- "short rate limit" --> B["Retry once, no retry spent"] --> A["Retry"]
  C -- "quota, outage, bad key" --> FO2["Next rotation step, handover"] --> A
  C -- recoverable --> H["Retry with targeted hint"] --> A
  C -- "hard or repeated" --> X["Escalate to you"]
  A --> Q{"Retries exhausted?"}
  Q -- no --> E2["Next attempt"]
  Q -- yes --> FO["Escalate: task failed"]
```

## 7. Multi-language repo map

- **Context.** Agents without a map waste turns discovering what does not exist.
- **Decision.** Regex symbol index for eleven languages before the agent starts, size-capped per deployment.
- **Consequences.** Fast, deterministic, no toolchain, draws module diagrams without an LLM. Approximate, which is fine for orientation.

## 8. Rate-limit hardening

- **Context.** Counting a rate limit as a failed attempt burns retries that waiting would fix.
- **Decision.** Backoff with jitter outside the retry count. Resumed retries send only the remediation block.
- **Consequences.** About half the tokens per retry. Rate-limit spikes show as delay, not failures.

Related: [Architecture](architecture.md) · [Testing strategy](testing-strategy.md) · [Agent backends](../features/agent-backends.md) · [Documentation](https://capitaltools.app/devagentforce/docs#vendors)
