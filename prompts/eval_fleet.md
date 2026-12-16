# AICO Inspect Evaluation Fleet
## Implementation Specification — v1.0

**Project:** AICO (Internal Capability Index)  
**Component:** AICO Inspect Evaluation Fleet  
**Purpose:** Automatically execute registered Inspect Flow benchmarks, one Flow at a time, using Inspect Steward for run supervision and Inspect's built-in adaptive concurrency features.

---

# 1. Objective

Build a lightweight, persistent evaluation scheduler that integrates AICO's existing Inspect Flow Python package with Inspect Steward.

The system should allow AICO to maintain a queue of benchmark workflows and execute them automatically without requiring an operator to manually launch every benchmark.

The implementation must reuse existing Inspect capabilities wherever possible.

**Core principle: Do not recreate functionality already provided by Inspect AI or Inspect Steward.**

# 2. Architecture

The system consists of four primary components:

| Component | Responsibility |
|---|---|
| AICO Flow Registry | Identifies available benchmark Flow definitions |
| AICO Flow Dispatcher | Queues, selects, launches, and advances Flow executions |
| Inspect Steward | Supervises execution, monitors progress, handles recovery and records anomalies |
| Inspect Flow / Inspect AI | Executes benchmark workflows and generates evaluation results |

Inspect's built-in Adaptive Connections and Steward's automatic sample-concurrency ramp manage concurrency.

There will be exactly one active AICO Flow execution at a time in v1.

# 3. Existing Benchmark Package

The existing Inspect Flow Python package is the authoritative source of benchmark definitions.

Do not duplicate, rewrite, or migrate benchmark definitions.

During initial implementation:

1. Inspect the existing repository and identify all runnable Flow definitions.
2. Identify how each Flow is imported and invoked.
3. Identify dependencies, model configuration, datasets, and output locations.
4. Determine which definitions can be launched independently through Inspect Steward.
5. Preserve existing benchmark execution behavior.

The implementation must not assume that every Python module is a runnable Flow.

Create a registry that explicitly identifies runnable definitions.

Example logical registry:

| Field | Description |
|---|---|
| flow_id | Stable unique identifier |
| name | Human-readable benchmark name |
| definition_path | Path to runnable Flow configuration |
| enabled | Whether the Flow can be scheduled |
| description | Benchmark description |
| tags | Optional categorization |
| execution_order | Optional preferred ordering |

The actual paths and imports must be discovered from the existing repository rather than invented.

If Steward requires an individual `config.py` within a workspace, create a lightweight wrapper that imports the existing Flow definition. Do not copy its implementation.

# 4. Inspect Steward Integration

Use Inspect Steward as the standard run supervisor.

Each independently runnable Flow must have its own persistent Steward workspace.

A workspace should contain the appropriate Flow definition, Steward configuration, journal, status, and run artifacts.

Use the supported Steward CLI rather than implementing a second supervision engine.

Expected lifecycle:

1. Initialize the Flow's Steward workspace if necessary.
2. Make its Flow definition available as `config.py`.
3. Run the Steward smoke check.
4. Launch the evaluation.
5. Allow Steward's scheduled `tend` process to supervise the run.
6. Monitor the workspace's authoritative run status.
7. Collect final status and evaluation log references.
8. Advance the AICO queue when completion requirements are satisfied.

Do not implement custom sample monitoring, worker management, retry orchestration, or concurrency adjustment.

**Important Inspect Flow integration constraints:**

- Install the supported `inspect-steward[flow]` integration.
- Steward executes Flow with `execution_type=inproc`.
- Flow dependencies and Python environment provisioning must be handled by the installed environment.
- Do not use `flow run --resume` to resume a Steward-managed run. Use Steward's supported relaunch/recovery mechanism.
- Flow definitions using `scanner:` are currently not supported by Steward's Flow integration. Detect and report these during registration rather than allowing them to fail unexpectedly.

# 5. Adaptive Concurrency

Use both existing concurrency mechanisms.

## 5.1 Inspect Adaptive Connections

Use Inspect's built-in Adaptive Connections for model API requests.

Requirements:

- Enabled by default.
- Do not introduce a custom concurrency controller.
- Do not introduce a separate API capacity manager.
- Do not hardcode a static connection ceiling unless a particular benchmark explicitly requires one.
- Preserve the ability to configure model-specific adaptive limits in existing Flow definitions.

Inspect's default adaptive configuration starts at 20 connections per model, with a default maximum of 100.

## 5.2 Steward Automatic Sample Ramp

Enable Steward's automatic sample-concurrency ramp.

Initial configuration:

```yaml
samples_ramp: [50, 200]
```

Do not explicitly set `max_samples` in Flow definitions unless a benchmark has a documented reason to override the automatic behavior.

Steward coordinates its sample ramp with Inspect's adaptive connection controller.

The two mechanisms must remain enabled and coordinated.

Do not implement a competing concurrency algorithm.

## 5.3 Concurrency Visibility

Capture the concurrency-related information already exposed by Inspect and Steward where practical:

- Current sample concurrency.
- Current model connection limit.
- Rate-limit events.
- Worker status.
- Evaluation errors.
- Run completion status.

This is observational only. AICO must not independently tune these values in v1.

# 6. AICO Flow Dispatcher

This is the primary new component.

Implement as a lightweight Python service or daemon.

Its responsibilities are deliberately limited:

1. Load the registered Flow definitions.
2. Maintain a persistent execution queue.
3. Select the next eligible Flow.
4. Launch its Steward-managed evaluation.
5. Track the active execution.
6. Detect completion or failure.
7. Record the outcome.
8. Advance to the next eligible Flow.

The dispatcher must never execute benchmark samples itself.

## 6.1 Scheduling Rules

- Only one Flow may be active at a time.
- Flows must not overlap.
- Disabled Flows must be skipped.
- Failed launches must be recorded.
- A Flow must not be launched twice because of a dispatcher restart.
- A Flow requiring human intervention must not be silently treated as successful.
- The scheduler must support pausing and resuming the queue.
- The scheduler must support manually retrying a failed Flow.

## 6.2 Persistent State

Use SQLite for the initial single-host implementation unless AICO already has a suitable persistent database abstraction.

Keep the storage layer replaceable so PostgreSQL can be introduced later.

Suggested entities:

**FlowDefinition**
- flow_id
- name
- definition_path
- enabled
- metadata

**FlowExecution**
- execution_id
- flow_id
- status
- steward_workspace
- started_at
- completed_at
- inspect_log_location
- error_summary

**FleetState**
- scheduler_enabled
- queue_paused
- active_execution_id
- last_updated

Use durable state transitions and transactional updates.

The dispatcher must reconcile its database with existing Steward workspaces on startup before launching anything new.

# 7. Execution Lifecycle

Implement the following state machine:

```text
REGISTERED
    |
    v
QUEUED
    |
    v
PREPARING
    |
    v
SMOKE_CHECK
    |
    v
LAUNCHING
    |
    v
RUNNING
    |
    v
SUPERVISING
    |
    +----> FAILED
    |
    +----> NEEDS_REVIEW
    |
    v
COMPLETED
    |
    v
RESULTS_RECORDED
    |
    v
NEXT_FLOW
```

The state machine must distinguish:

- Execution failure.
- Infrastructure failure.
- Steward intervention required.
- Evaluation completed but awaiting review.
- Evaluation completed and eligible for the next run.

Do not equate a successful CLI exit code with a completed and valid evaluation.

Use Steward's authoritative workspace status and journal, together with the Inspect evaluation logs.

## 7.1 Automatic Advancement Policy

The default policy should be conservative:

- Clean, completed evaluations may advance automatically.
- Evaluations with unresolved anomalies or required human decisions enter `NEEDS_REVIEW`.
- Failed evaluations enter `FAILED`.
- A failed or review-pending execution must not silently advance as though it succeeded.

Provide a configuration option to stop the entire queue when a run requires intervention.

Notify the operator when a run completes or requires attention.

# 8. Recovery and Reliability

The dispatcher must be safe to stop and restart.

On startup:

1. Load persistent fleet state.
2. Identify the active execution, if any.
3. Inspect its Steward workspace.
4. Determine whether the run is active, completed, failed, or awaiting intervention.
5. Reconcile the dispatcher state.
6. Resume scheduling only when safe.

Requirements:

- Never launch a duplicate active execution.
- Preserve completed evaluation records.
- Preserve Steward journals and logs.
- Do not delete or recreate workspaces as a recovery shortcut.
- Record unexpected process termination.
- Use unique execution IDs.
- Make launch operations idempotent wherever possible.

# 9. Configuration

Keep configuration simple.

Example conceptual configuration:

```yaml
fleet:
  enabled: true
  max_active_flows: 1
  auto_advance: true
  stop_on_review: true

steward:
  tend_interval: 10m
  samples_ramp: [50, 200]

storage:
  backend: sqlite
  path: ./data/aico_fleet.db

notifications:
  enabled: false
```

Treat this as an application-level configuration example. Use the actual supported Steward configuration schema for Steward-specific settings.

Do not create custom adaptive concurrency settings unless a benchmark requires an explicit override.

# 10. Results Integration

AICO remains responsible for its existing benchmark result ingestion and scoring pipeline.

After a Flow finishes:

- Capture the Inspect evaluation log location.
- Capture the Steward workspace and execution identifiers.
- Record completion status.
- Preserve benchmark metadata.
- Make the result available to the existing AICO ingestion pipeline.
- Avoid modifying Inspect evaluation logs.

Do not implement new benchmark scoring or IRT calculations in this component.

Do not duplicate BenchMedic or EvalMedic responsibilities.

# 11. Operational Interface

For v1, provide a CLI.

Suggested commands:

```text
aico-fleet list
aico-fleet queue
aico-fleet status
aico-fleet start
aico-fleet pause
aico-fleet resume
aico-fleet retry <execution_id>
aico-fleet inspect <execution_id>
```

Commands should display:

- Registered Flows.
- Queued Flows.
- Active Flow.
- Current Steward status.
- Last completed Flow.
- Failed or review-pending executions.
- Next scheduled Flow.

A web interface is not required for v1.

A future FastAPI endpoint can expose the same service layer to AICO's existing UI.

# 12. Explicitly Out of Scope

Do not implement:

- Custom model capacity management.
- GPU utilization monitoring.
- Prometheus-based concurrency control.
- Custom adaptive connection algorithms.
- Custom worker pools.
- Concurrent Flow scheduling.
- Multi-endpoint load balancing.
- An autonomous AI agent that replaces Steward.
- A second evaluation engine.
- New benchmark definitions.
- New scoring systems.
- A replacement for BenchMedic or EvalMedic.

The purpose is orchestration, not reimplementation.

# 13. Testing Requirements

Provide automated tests covering:

1. Discovery of registered Flow definitions.
2. Disabled Flow exclusion.
3. Queue ordering.
4. Successful Steward launch.
5. Smoke-check failure.
6. Successful Flow completion.
7. Failed Flow execution.
8. Review-required execution.
9. Automatic advancement.
10. Queue pause and resume.
11. Dispatcher restart during an active run.
12. Recovery of a completed run after restart.
13. Duplicate-launch prevention.
14. Missing or invalid Flow definitions.
15. Steward unavailable or CLI failure.

Use mocked Steward interactions for unit tests.

Include at least one integration test using a small real Inspect Flow and a local or test model endpoint.

Never require paid API calls for the standard test suite.

# 14. Acceptance Criteria

The implementation is accepted when:

- AICO can discover and register existing runnable Flow definitions.
- AICO can queue multiple independent benchmark Flows.
- The dispatcher launches only one Flow at a time.
- Inspect Steward supervises each execution.
- Adaptive Connections is enabled.
- Steward's sample-concurrency ramp is enabled.
- Steward and Inspect manage concurrency without a custom capacity manager.
- The dispatcher detects completed and failed runs.
- Clean completed runs automatically advance the queue.
- Review-required runs are held for intervention.
- The dispatcher can restart without duplicating executions.
- Inspect logs and Steward journals remain available.
- Existing AICO result ingestion can consume completed evaluation results.

# 15. Implementation Instructions for Codex

Before writing code:

1. Inspect the existing AICO repository.
2. Locate the existing Inspect Flow Python package.
3. Identify the actual runnable Flow definitions and their invocation requirements.
4. Inspect the installed Inspect AI and Inspect Steward versions.
5. Read the installed CLI help and version-matched documentation.
6. Verify the actual Steward launch, smoke, status, collection, signoff, and recovery interfaces.
7. Verify which Flow definitions are compatible with Steward.
8. Produce a brief implementation plan identifying the files that will be created or modified.

Then implement the system.

Do not replace working benchmark definitions.

Do not assume CLI options from another version of Inspect.

Use documented interfaces and integration tests to verify behavior.

Keep the implementation small, maintainable, and focused on fleet scheduling.

**Final design principle: AICO decides WHAT runs next. Inspect Flow defines HOW the benchmark runs. Inspect Steward supervises the run. Inspect Adaptive Connections and Steward's sample ramp manage concurrency.**
