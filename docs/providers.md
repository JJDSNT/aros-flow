# Provider contracts

A provider declares versioned node schemas, effects, resource requirements and execution capabilities. Separate registration, admission, dispatch, completion and release. Synchronous callbacks are the baseline; deferred providers must signal completion without blocking the scheduler. No arbitrary provider code under scheduler locks.

Identify each run/node/attempt by non-reused generation or serial. Exactly one terminal outcome is recorded; terminal does not imply quiescence. Borrowed buffers remain valid until returned. Cancellation is a request; late results cannot complete another attempt. Track effects as none, unknown or happened where justified. Quarantine outstanding loans and refuse unsafe expunge.

Bound concurrency, memory, queues, deadlines and fan-out. Measure task/stack cost. Reuse principles from https://github.com/JJDSNT/aros-mcp/blob/main/docs/operation-lifecycle.md without importing its ABI.
