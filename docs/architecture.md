# Architecture

Proposed layers: graph definition and validation; immutable compiled plan; run state and scheduler; provider registry and dispatch; optional persistence, transport and artifact adapters; CLI and Studio consumers. Keep host-testable C core separate from native Exec library packaging. Use Exec tasks, ports and signals for asynchronous completion where qualified. Do not require networking or persistence for simple graphs.

A graph definition is separate from a run, a provider instance and a result. Runs pin graph and provider versions. Native adapters for inference.library, agents.library, mcp.library and ARexx are optional and must use verified public contracts. Do not block the owner task on remote calls. No new common ABI is assumed.

Optional flowd may host persistent workflows and remote clients; its API and discovery are separate from the core. DNS-SD discovery is not authorization. Bulk media uses bounded handles or artifact references, not mandatory JSON serialization.
