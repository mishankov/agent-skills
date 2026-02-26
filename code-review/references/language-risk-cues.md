# Language Risk Cues

Use these cues to focus review effort on high-probability defect patterns.

## JavaScript and TypeScript

- Async flow mistakes: missing `await`, swallowed promise rejections.
- Runtime type mismatches hidden by `any` or broad casts.
- React state staleness, effect dependency bugs, and memoization misuse.
- Node stream/backpressure misuse and event listener leaks.

## Python

- Mutable default arguments and shared state bugs.
- Broad exception handling that hides failures.
- Asyncio misuse: blocking calls in event loop, orphaned tasks.
- Dataclass/pydantic validation assumptions not enforced at boundaries.

## Go

- Goroutine leaks from missing cancellation or channel closure.
- `defer` placement/ordering bugs affecting cleanup.
- Nil interface/pointer confusion and zero-value traps.
- Data races on maps/slices or shared structs.

## Java and Kotlin

- Nullability contract violations across Java/Kotlin boundaries.
- Transaction scope mistakes causing partial writes.
- Thread pool starvation or blocking in reactive flows.
- Serialization/deserialization mismatches after model changes.

## SQL and Data Pipelines

- Join cardinality mistakes causing duplicates or dropped rows.
- Migration scripts that are non-idempotent or non-reversible.
- Missing indexes after query path changes.
- Timezone/date truncation logic causing data drift.

## Infrastructure and Config

- Env var default changes with unsafe production behavior.
- IAM/permission broadening beyond least privilege.
- Resource limits/probes/timeouts inconsistent with workload.
- Rollout strategy risks without monitoring/rollback hooks.
