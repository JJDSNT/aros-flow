# Security and portability

Treat graphs, remote schemas and artifacts as untrusted data. No implicit script execution, credentials, filesystem access or paid-service authority. Allowlist providers, validate paths and lengths, bound recursion and graph size. Apply per-run budgets and explicit human approvals for sensitive effects. Loopback by default; network exposure requires authentication and secure transport or a trusted gateway. AROS shared-address-space accounting is not isolation.

Use monotonic deadlines, bounded event queues, explicit backpressure and redacted logs. Optional W3C Trace Context and OpenTelemetry export. Qualify hosted x86_64 first; evaluate emulated m68k, i386 and ARM separately. Record binary size, peak memory, task stack and throughput; smaller profiles may refuse earlier, not weaken guarantees.
