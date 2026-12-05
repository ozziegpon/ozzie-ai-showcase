# Architecture

This note expands the overview in the [README](../README.md). It describes the shape of Ozzie AI, not a public source tree. Figures that can be counted are in the README scale table (measured 2026-12-05). Older internal write-ups exist; this page does not repeat stale file-size estimates from them.

## Interfaces

Three interfaces reach the same core:

- **Telegram bot** — the primary operator-facing interface
- **CLI** — local command-line use and debugging
- **HTTP API** — a FastAPI service for programmatic access

A runtime gateway sits behind these interfaces and hands work into the request pipeline.

## Request pipeline

A request is not a single unstructured prompt call. It moves through a staged pipeline:

1. **Session** — bind the turn to a session
2. **Continuation** — continue an in-flight thread when one exists
3. **Context** — assemble the context the turn is allowed to see
4. **Routing** — decide where the request should go
5. **Plan compile** — compile an execution plan from the routed intent
6. **Tool resolution** — resolve the tools the plan may use
7. **Execute and assemble** — run the plan and assemble the response

Routing and planning sit beside one another: a semantic routing path selects a direction, and a plan engine compiles that into an execution plan. Intent is treated as a contract, not only as free text.

## DNA governance and safety

Governance is layered and is meant to outrank the runtime when the two conflict. The DNA model is organized roughly as follows:

- **L1** — constitutional limits
- **L2** — personality and risk posture
- **L3** — operating modes
- **L4** — capability blueprint (what the system is allowed to do)

User sovereignty sits above these layers. Safety boundaries, permission checks, and protocol rules constrain tools, side effects, and promotions into a more capable mode. The Quality Control Plane, described next, is part of this governance and safety surface rather than a separate product afterthought.

## Quality Control Plane

The Quality Control Plane (QCP) is an artifact-oriented quality system.

It defines stable contracts for artifacts (for example plans, patches, and evaluation evidence) and deterministic judge primitives that return an explicit decision: `pass`, `fail`, or `manual_review`. Supporting machinery includes:

- an **impact graph** over the change under review
- **mutation and regression adapters**, so test and mutation outcomes feed the same quality record
- **calibration**, so judge behavior can be checked rather than assumed
- a **grounding evaluation runner**, which records what was actually measured

A design rule in the eval path is that a missing or unavailable measurement is not treated as a measured success. Quality work is covered by dedicated tests; counts are in the README.

## Capabilities and infrastructure

Below governance, the runtime is split into capabilities and infrastructure. Capabilities cover tools, tasks, sandboxing, multimodal input, and related execution paths, including autofix. Infrastructure covers memory, hooks, observability, an executor, and a self-evolution path that remains under the same governance.

## Landing and acceptance

Engineering changes are landed through checks plus a multi-model review and acceptance workflow. Grok Build (`grok-4.7` / `grok-4.7-xhigh`) was used as a reviewer and acceptance model on that path, including quality-evaluation work. Trailer counts and sanitized examples are in the README. Continued use of that workflow was limited by quota, not by lack of a place for Grok in the process.
