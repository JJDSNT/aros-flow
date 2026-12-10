# Graph semantics

Candidate initial model: immutable finite DAG with named nodes, typed input/output ports, explicit edges and declared graph inputs/outputs. Validate unknown nodes, duplicate IDs, missing required inputs, incompatible types, multiple writers and cycles before dispatch. No implicit coercion. A node becomes ready only when required inputs are available; failure propagates explicitly. Deterministic tie-breaking for the reference scheduler; parallel runs need not have identical timing.

Start with bool, bounded integer, byte/string and opaque typed handles; define encoding, size and ownership before adding tensors or media. Explicit fan-out retention and fan-in rules. No hidden global mutable state.

Later control-flow extensions: branch, merge, bounded loops, events, subgraphs, state transitions and human waits. Distinguish skipped, failed and cancelled nodes. Loop iteration identity and merge semantics require separate experiments. Do not silently reinterpret dataflow edges as control edges. Serialization is undecided; compare Open Workflow and ComfyUI formats before selecting a versioned native format.
