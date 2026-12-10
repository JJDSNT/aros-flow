# Research agenda

Primary references to pin and audit before implementation:
- ComfyUI server routes and graph formats: https://github.com/Comfy-Org/docs/blob/main/development/comfyui-server/comms_routes.mdx
- LangGraph state and persistence: https://docs.langchain.com/oss/python/langgraph/overview
- Temporal durable execution: https://docs.temporal.io/
- Open Workflow specification: https://open-workflow-specification.org/
- RunPod jobs: https://docs.runpod.io/
- AROS native lifecycle evidence: https://github.com/JJDSNT/aros-mcp/blob/main/docs/operation-lifecycle.md
- Sapience backlog S10–S14, S17–S21: https://github.com/JJDSNT/aros-sapience/blob/main/docs/backlog.md

Compare DAG scheduling, state machines, event-driven graphs, bounded queues, checkpoint semantics, serialization, provider ABI and licensing. Audit actual AROS SDKs and existing inference/agents/MCP contracts. Only ComfyUI route documentation was checked in this initial round; remaining references are research targets, not completed audits.
