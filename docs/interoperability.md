# Interoperability

ComfyUI is a de facto graph/dataflow reference, not a required runtime. Its documented routes include /prompt, /object_info, /ws, /history, /upload/image and /view (https://github.com/Comfy-Org/docs/blob/main/development/comfyui-server/comms_routes.mdx). Start with a bounded remote submission adapter, schema discovery, job correlation, progress and artifact retrieval. Verify cancellation scope per pinned server version; never issue global interruption on a shared server without explicit authority. Distinguish editor workflow JSON from execution prompt JSON. Import, native node mapping and AROS-side compatible service are separate stages. No custom-node parity promise.

RunPod is an optional remote job host; map job IDs, credentials, quotas, polling, cancellation and artifacts. LangGraph is a state/control-flow reference and potential remote adapter; Temporal is a durability reference. Evaluate Open Workflow as a declarative interchange candidate, not an adopted schema. A2A and AG-UI belong to Agency adapters; A2UI rendering is independent. Flow may invoke native agent/tool/model providers without implementing their protocols.

Reconcile inference E7g/E7h through Sapience coordination, without changing the existing roadmap here.
