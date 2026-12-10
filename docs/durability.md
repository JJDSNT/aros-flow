# Durable execution

Optional persistence layer, not a first-delivery prerequisite. Record graph version, run and attempt IDs, committed outputs, remote job IDs, effect uncertainty and checkpoint boundaries. Define atomicity and crash recovery against actual AROS filesystem guarantees; do not assume rename alone is durable.

Retry only under explicit policy with bounded attempts, backoff and idempotency evidence. Reconcile uncertain remote effects before resubmission. Human approval and timers suspend without holding workers. Distinguish process restart, host restart and remote service loss. No exactly-once guarantee. Test interrupted writes, duplicate completion, stale checkpoints and missing artifacts.
