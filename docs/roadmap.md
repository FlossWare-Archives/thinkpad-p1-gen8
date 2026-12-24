# Local AI Roadmap — ThinkPad P1 Gen 8

**Status snapshot: 2026-12-20.** This page describes the current state and the remaining work. The detailed original milestone plans, measurements, and historical sequencing are preserved in [roadmap-history.md](roadmap-history.md); historical results are not silently rewritten.

## Current platform status

Both accelerators are operational on this machine:

- **Intel Arc iGPU:** the practical host for local LLM generation. The checked-in fleet measurements cover Qwen3 dense models from 0.6B through 14B, Qwen3-30B-A3B MoE, coder models, Mistral, and embedding models. The 30B-A3B MoE runs at approximately 28–30 tok/s in the recorded short/medium-prompt workload.
- **Intel NPU (platform 3720):** operational through OpenVINO GenAI NPUW with the plugin compiler. Qwen3-0.6B INT4 reaches approximately 45 tok/s decode in the recorded BEST_PERF / short-bucket configuration. The local Qwen3-1.7B INT4 conversion compiles but is not useful for generation on this NPU (approximately 0.17 tok/s in the recorded test).
- **CPU:** used as the correctness reference in the documented accelerator comparisons; this repository does not claim a comprehensive CPU throughput characterization.

These are measurements from one P1 Gen 8 configuration, not guarantees for every unit or other Intel platforms. Refer to the linked raw result files and their dates before comparing numbers.

## Milestone status

| Workstream | Status | Result / remaining work |
|---|---|---|
| M1 — NPU multi-turn serving | **Complete** | 256/512/1024-token bucket behavior measured. The 1024 bucket is the documented conversation-oriented choice; see the historical M1 results. |
| M2 — Larger models on NPU | **Complete** | Official Qwen3-1.7B INT4 IR fails to compile on the pinned stack. A local conversion compiles but is far too slow to be a useful NPU generation model (0.17 tok/s median; [raw M2 measurements](../benchmarks/results/npu-large-models.jsonl), 2026-11-19). |
| M3 — Arc GPU characterization and fleet | **Complete** | GPU inference, correctness mode, serving, and the local-model fleet have been exercised. The Arc iGPU is the preferred local LLM generation device on this machine. |
| M4 — Driver/runtime compatibility | **Active, recurring** | The pinned OpenVINO 2026.5 stack is the known-good baseline. A newer OpenVINO master retest regressed both GPU performance and NPU operation. Keep the working stack pinned and add a compatibility row before upgrades. |

## Practical device guidance

- Choose the **Arc iGPU** for local LLM generation and larger models.
- Choose the **NPU** when the small Qwen3-0.6B NPUW path, its low-power/independent accelerator role, or availability while the GPU is occupied is the intended trade-off. Do not describe the NPU as a CPU fallback: NPU execution is working with the documented plugin-compiler configuration.
- Do not infer per-inference accelerator execution solely from a plugin library appearing in `/proc/self/maps`. Keep requested-device, device-query, plugin-load, and any available execution telemetry as separate evidence levels.

## Next work

1. **M4 compatibility matrix:** keep the current Fedora/OpenVINO/GenAI/NPU-driver/Level Zero combination as the baseline. Before changing any component, capture versions, preserve rollback, and run NPU, GPU, correctness, and serving smoke tests. Record failed upgrades as data.
2. **Embedding and reranking characterization:** the repository has working embedding paths and a proposed service/package direction, but a comparable GPU/NPU benchmark and operational service contract still need to be documented.
3. **Packaging:** continue the RPM/DEB work from [RPM/DEB packaging](https://github.com/FlossWare/accelerator-gpu/blob/main/rpm/README.md). Keep the implemented Vulkan Ollama package clearly distinct from proposed embedding, NPU-generation, and reranker services.

## Evidence and measurement rules

- Raw results are authoritative; Markdown tables are summaries. Preserve the original JSON/JSONL records and their historical labels.
- Report model identity, IR revision/hash, device, software stack, and the exact command/configuration for each result.
- Keep TTFT, prefill, decode, first-inference, and end-to-end request latency distinct.
- Decode throughput must use generated token IDs, not streamer callback/chunk counts. Historical rows using superseded accounting must not be mixed with re-measured rows.
- A plugin being loaded is not proof that each inference executed on that device. State the evidence actually collected.
- Separate measured facts, interpretation, and hypotheses. Label single-run probes and untested configurations accordingly.

## Key references

- [Hardware inventory](../hardware/thinkpad-p1-gen8.md)
- [NPU environment snapshot](environment.md)
- [NPUW tuning results](https://github.com/FlossWare/accelerator-npu/blob/main/docs/npuw-tuning.md)
- [Correctness methodology](correctness.md)
- [Serving architecture and benchmarks](https://github.com/FlossWare/accelerator-serving/blob/main/docs/serving.md)
- [Driver/compiler investigation](https://github.com/FlossWare/accelerator-npu/blob/main/docs/driver-compiler.md)
- [GPU and fleet results](roadmap-history.md#L603)
- [Raw benchmark results](../benchmarks/results/)
- [RPM/DEB packaging](https://github.com/FlossWare/accelerator-gpu/blob/main/rpm/README.md)
