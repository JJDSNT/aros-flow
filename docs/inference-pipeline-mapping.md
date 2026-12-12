# AROS Inference pipeline mapping

Status: non-binding integration reference, 2026-12-12. Candidates for F5 and F9; no roadmap or acceptance changes, implementation authorization, or claim of existing Flow integration.

## Candidate nodes

Based on the documented [AROS Inference capabilities](https://github.com/JJDSNT/aros-inference), primarily qualified on hosted x86_64 CPU profiles.

| Node | Existing implementation | Conceptual ports | Evidence / caveat |
|---|---|---|---|
| Audio capture | AHI | device → PCM | controlled hosted capture |
| Audio playback | AHI | PCM → playback | controlled hosted playback |
| Voice activity detection | WebRTC VAD | PCM → speech events | replay and controlled live tests |
| Echo cancellation | WebRTC AEC3 | capture and playback reference → PCM | replay only; live duplex and quality open |
| Audio processing | SpeexDSP | PCM → PCM | native replay controls |
| Keyword spotting | ncnn / IFG1 | audio features → detection | two trained models; frontend required |
| Speech recognition | JVscribe / ONNX Runtime | PCM → text | native acoustic frontend and CTC decoding; replay qualified |
| Text generation | llama.cpp | text/context → text | bounded GGUF SmolLM2 profile |
| Phonemization | eSpeak NG | text → phonemes/model IDs | native frontend |
| Speech synthesis | Piper Faber / ONNX Runtime | model IDs → PCM | pt-BR synthesis qualified |
| Image classification | ncnn | tensor → classification | MNIST fixture |
| Spiking neural network | native C SNN/LIF | stimuli → neural response | temporal execution and session-local adaptive state |

Ports are conceptual, not ABI definitions. Some components are standalone ports rather than inference.library vectors. Verify public interfaces and current evidence before implementing adapters.

## Candidate reusable graphs

- Voice assistant: AHI capture → VAD → JVscribe → LLM → eSpeak NG → Piper Faber → AHI playback. Start with bounded half-duplex turns; preserve conversation history in explicit application/run state. The documented VO9 fixed-response turn is not proof of integrated multi-turn LLM dialogue.
- Transcription: PCM source → optional VAD → JVscribe → text sink. Begin with replay; live STT and streaming require separate qualification.
- Speech synthesis: text → eSpeak NG → Piper Faber → PCM sink or AHI playback.
- Keyword activation: audio capture/replay → feature extraction and KWS → condition → action.
- Image classification: image preprocessing → tensor → ncnn classifier → result.
- SNN experiments: stimulus source → session-scoped SNN execution → response; explicit reset and learned-state handling.

## Integration boundaries

Use optional providers and adapters; do not move or duplicate inference engines, DSP implementations or native audio services into Flow. Inference provider owns model/session/request adaptation; audio and speech frontend adapters may be separate providers. Applications remain able to execute existing pipelines without Flow. Consider coarse-grained nodes and reusable subgraphs where finer granularity would impose unnecessary copying or scheduling overhead.

Provider registry may expose discoverable node descriptors, typed ports, parameters, versions, dependencies, availability and qualification evidence. Flow Studio can present these descriptors and inspect/edit reusable graph definitions through public contracts. Optional ModelHub integration can resolve model aliases and compatible local/remote references; catalog presence is not execution authorization or proof of compatibility. NodeGraph is visual representation, not execution authority.

## Evaluation at F5 and F9

At F5 consider a bounded real inference consumer and compare its output against the existing standalone baseline. Start with replay or synthesis before live audio. Evaluate ownership and lifetime of PCM/tensor handles, sample rates, channel layouts, session state, cancellation, backpressure, bounded queues, resource contention and teardown. Live audio requires explicit capture/playback coordination, gap recovery and measured latency; do not assume a generic DAG scheduler meets real-time constraints. At F9 consider a node palette, graph round-trip, parameter/model selection, execution inspection and reusable example graphs. Distinguish available, missing and unqualified providers/models.

Preserve F1's AI-free core and all existing milestones. These examples are candidates, not mandatory deliverables.

## References

- [Inference README](https://github.com/JJDSNT/aros-inference/blob/main/README.md)
- [Voice roadmap](https://github.com/JJDSNT/aros-inference/blob/main/docs/voice-roadmap.md)
- [VO9 evidence](https://github.com/JJDSNT/aros-inference/blob/main/AI_context/research/2026-12-11-half-duplex-ahi-voice.md)
- [ModelHub architecture](https://github.com/JJDSNT/aros-modelhub/blob/main/docs/architecture.md)
- [Flow architecture](architecture.md), [providers](providers.md), [roadmap](roadmap.md), [Studio](studio.md)
