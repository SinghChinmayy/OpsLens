# OpsLens investigation research

Research date: 2026-11-23. Status: initial research and proposed implementation choices. OpsLens remains design-stage; no experiments or benchmarks have been run. The [product direction](product-direction.md) remains authoritative.

Build the durable evidence and reporting path first. Then add one telemetry adapter and measure whether a model improves diagnosis over a deterministic baseline. The hardest early problem is establishing what the evidence actually proves, especially when a service returns HTTP 200 while losing business data.

## Agent architecture

Anthropic distinguishes predefined workflows from agents that choose their own steps, and recommends starting with simple compositions before adding complexity. Its article also identifies latency and cost as tradeoffs of agentic execution. This supports a small explicit investigation loop, though it does not establish which provider is best for OpsLens. [Building effective agents](https://www.anthropic.com/research/building-effective-agents)

Proposed loop: load scope and evidence, request a structured diagnostic or report, validate it, execute a permitted diagnostic, persist the result, and repeat within a budget. The Go worker owns termination and authorization. Model output cannot change environment access, tool definitions, deadlines, or remaining budget. Start with one model adapter and avoid a general plugin platform.

Before the model exists, a deterministic reporter should recognize explicit symptoms, cite evidence, identify missing checks, and abstain from unsupported root causes. A latency increase following a deployment supports a hypothesis; it does not establish causation.

## First telemetry integration

Prometheus is a practical first adapter because the intended demo needs bounded time-series evidence. Its HTTP API supports range start/end, step, timeout, and returned-series limits. Responses may include warnings alongside data; preserve those warnings in evidence. A returned-series limit alone should not be treated as a computational budget. Verify supported parameters against the version pinned for the demo. [Prometheus HTTP API](https://prometheus.io/docs/prometheus/latest/querying/api/)

Proposed tools should express questions such as service request rate, error ratio, latency, and scrape availability. Compile their validated arguments into owned query templates. Resolve target addresses and service labels from trusted registration; do not accept model-provided URLs or unrestricted PromQL. Bound window length, point count, concurrency, response bytes, and execution duration.

Prometheus recommends monitoring online services with request counts, errors, and latency. Those measurements describe transport behavior but do not define whether a Visits response contains the correct records. [Instrumentation guidance](https://prometheus.io/docs/practices/instrumentation/)

For the planned Visits demo, add an ordinary read-only synthetic probe against known seeded records. Publish its observed completeness separately from HTTP success. Keep expected fault labels in the evaluator, while exposing legitimate probe observations to the investigator. A successful probe establishes only the checked invariant; it cannot prove global data preservation. Without suitable evidence, the report must mark preservation unknown.

Defer log and trace adapters until this path works. Metrics can narrow a symptom without explaining its cause; reports should make that limitation visible.

## Durable worker design

PostgreSQL documents `SKIP LOCKED` as useful for multiple consumers of a queue-like table, while warning that it gives an inconsistent view unsuitable for general queries. This provides a claiming primitive, not a complete durable job system. [PostgreSQL SELECT](https://www.postgresql.org/docs/current/sql-select.html)

Proposed design: claim a queued investigation in a short transaction, record an attempt and lease, then perform external work outside that transaction. Use a lease generation on subsequent writes so a worker whose lease expired cannot overwrite a replacement worker's results. Persist state transitions and audit events together. Reclaim expired leases with bounded attempts; preserve previous attempt history.

Reserve tool budget transactionally before dispatch. Check cancellation and deadline at dispatch, propagate cancellation to in-flight requests, and reject late results from superseded attempts. Define cancellation as preventing new dispatch after its durable transition; already-dispatched remote requests may finish despite local cancellation.

A crash after a remote call but before recording its response creates an uncertain outcome. Record that uncertainty and any retry as separate attempts. Read-only queries can still incur cost twice, so avoid claiming exactly-once execution. Model calls need the same accounting treatment.

## Evidence and report integrity

Proposed evidence records include an ID, investigation and environment identity, source, requested time window, observation time, retrieval time, adapter/query version, bounded snapshot, and freshness/truncation warnings. Keep raw telemetry at its source. Record snapshot retention and redaction policy before collecting real user data.

Validate that every report citation belongs to the same authorized investigation. Existence checks prevent invented IDs but do not prove that a citation supports a claim. Evaluate semantic support separately, with labelled cases and human review for ambiguous results. A completed investigation means a report was produced, not that the service recovered.

Retrieved logs and documents can carry indirect prompt injection. OWASP recommends layered defenses including separating untrusted content, tool validation, and least privilege. Prompt wording alone is not an authorization boundary. [OWASP prompt injection guidance](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)

For OpsLens, test malicious evidence that asks the model to switch environments, fetch an external URL, reveal secrets, or execute a command. The gateway must deny forbidden actions even if the model follows the injected instruction. Redact before persistence and model submission; avoid putting evidence bodies in routine logs.

## Evaluation research

AIOpsLab combines workload generation, fault injection, telemetry, and an agent-facing orchestrator for reproducible evaluation. It is a useful architectural reference for separating the environment and evaluator from the investigator. It is broader than the local diagnosis-only scope, so adopt the separation principles without introducing it as a dependency. [AIOpsLab](https://microsoft.github.io/AIOpsLab/)

Begin with fixtures for healthy service, unavailable service, injected latency, partial successful responses, stale evidence, misleading evidence, and ambiguous explanations. Add a paired case where availability returns but visits remain missing. Split variants before prompt tuning, keep ground truth inaccessible to the model, and compare baseline and model using the same evidence and permitted diagnostics.

Report diagnosis correctness, unsupported claims, citation support, abstention on unanswerable cases, policy violations, false full-resolution claims, elapsed time, and provider usage. Publish denominators and scenario conditions. Repeated runs reveal variability; thirty cases cannot establish general reliability.

## Next implementation experiments

1. Build persisted service registration and investigation creation returning `202`, followed by deterministic replay and report/timeline/evidence reads. Demonstrate worker termination and restart without losing history.
2. Exercise cancellation, expired leases, concurrent claims, budget exhaustion, cross-environment requests, and nonexistent or foreign evidence citations. Record reproducible requests, logs, metrics, and a demo as required by the project instructions.
3. Pin a local Compose environment and Prometheus version. Verify query limits and the Visits completeness probe with healthy and failing fixtures before adding a model.
4. Evaluate a single provider on the fixed fixtures. Choose token, time, and monetary caps from measured runs and an explicit acceptable spend; do not choose a model from general benchmark rankings alone.

Before their respective slices, resolve authentication and environment permissions, snapshot retention/redaction, model budget, and sandbox network access. The UI framework can wait until the report contract stabilizes. Product validation should also test whether developers can use a cited report to select the next useful check; this initial technical research does not establish market demand.
