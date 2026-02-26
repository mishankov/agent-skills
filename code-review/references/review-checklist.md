# Review Checklist

Use this checklist selectively based on changed files and risk level.

## 1) Correctness

- Validate behavior against intended requirements.
- Verify edge cases: empty inputs, nulls, boundary values, large payloads.
- Check state transitions and invariants stay valid.
- Confirm failure paths return/propagate errors correctly.

## 2) Data and Persistence

- Verify schema changes include safe migrations and rollback considerations.
- Ensure reads/writes happen in the right transaction boundaries.
- Check for duplicate writes, lost updates, and stale cache reads.
- Confirm idempotency for retried operations.

## 3) API and Contracts

- Confirm request/response contracts remain compatible.
- Detect renamed/removed fields without compatibility handling.
- Validate versioning strategy for breaking changes.
- Ensure generated clients/schemas stay aligned.

## 4) Security and Privacy

- Check auth/authz coverage for modified endpoints/handlers.
- Verify user-controlled data is validated/sanitized.
- Ensure secrets/tokens/PII are not logged or exposed.
- Check permission boundaries in background/admin paths.

## 5) Reliability and Operations

- Ensure timeouts, retry limits, and fallback behavior are explicit.
- Confirm error handling is observable and actionable.
- Evaluate queue/job semantics: retries, dedupe, ordering, poison message handling.
- Validate graceful handling of dependency outages.

## 6) Performance

- Look for N+1 queries and unbounded loops/allocations.
- Check algorithmic complexity on worst-case input sizes.
- Verify pagination, batching, and lazy-loading behavior.
- Review cache key correctness and invalidation behavior.

## 7) Concurrency

- Detect data races on shared mutable state.
- Verify lock usage/order to avoid deadlocks.
- Confirm atomicity where partial updates are unsafe.
- Validate cancellation/timeouts for concurrent work.

## 8) Tests

- Ensure tests cover changed code paths and critical failures.
- Check boundary and regression cases, not just happy paths.
- Confirm tests assert outcomes, not implementation details.
- Flag missing integration/e2e coverage for cross-component changes.

## 9) Maintainability

- Verify naming and structure communicate intent.
- Check for duplicated logic that should be unified.
- Ensure comments/docs explain non-obvious constraints.
- Confirm feature flags/config defaults are safe.
