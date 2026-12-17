# Proposed delivery roadmap

| Gate | Scope | Acceptance |
|---|---|---|
| F0 | Research and contract model | Pinned source audit, alternatives, bounded state model, owner review |
| F1 | Host deterministic DAG core | Arithmetic and branch-free diamond fixtures; invalid graphs rejected; allocation failure cleanup; sanitizer and mutant tests |
| F2 | Native experimental flow.library and CLI | Disk-loadable hosted x86_64 library; independent CLI; matching SDK; lifecycle and expunge tests; memory/size evidence |
| F3 | Deferred providers and bounded scheduling | Independent progress, saturation, cancellation, late completion, loan retention and safe unload |
| F4 | Control flow and subgraphs | Explicit branch/merge, bounded loops, event waits; deterministic reference tests |
| F5 | Optional native integrations | Real consumer with inference, agents, MCP or ARexx; no mandatory dependency |
| F6 | Remote workflow adapters | ComfyUI submission, discovery, progress, artifacts, scoped cancellation; RunPod feasibility |
| F7 | Durable execution | Crash/restart fixtures, uncertain effects, reconciliation, bounded retries |
| F8 | Optional AROS workflow service | Authenticated client/server, discovery and resource limits |
| F9 | Flow Studio | Native editor using public API, graph round-trip and execution inspection |
| F10 | Portability and interoperability expansion | Measured m68k/i386/ARM profiles, import/export and additional adapters |

Sequence is proposed; research can run in parallel. No implementation authorized by this document. F1 is deliberately AI-free. F0 must resolve exact resource bounds and acceptance fixtures before coding. No stable ABI before evidence. Preserve all deferred scope.

## Express delivery

The [joint Flow Express roadmap](express-roadmap.md) selects bounded slices of F0–F5 and F9 with NodeGraph NG0–NG9 as applicable, delivering Flow Studio without requiring F6–F8 or the full F9/F10 scope. Its FE gates reuse existing evidence; all original milestones and deferred scope remain. Implementation remains subject to owner start approval.
