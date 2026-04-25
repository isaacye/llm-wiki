# vLLM

**Category**: system

**Summary**: vLLM is an open-source LLM inference engine built around PagedAttention and continuous batching, widely used as the compute backend for single-node and distributed serving deployments.

**Sources**: Go big or go OOM: the art of scaling vLLM.md; Native KV Cache Offloading to Any Filesystem with llm-d.md

**Last updated**: 2026-04-25

---

## Overview

vLLM is an open-source Python inference engine for LLMs, developed initially at UC Berkeley and now maintained by a broad community. It is the de facto standard backend for many production and research serving stacks, including [[llm-d]].

Its two defining architectural contributions are:

- **PagedAttention**: Manages KV cache memory in fixed-size pages (analogous to OS virtual memory paging), eliminating memory fragmentation and enabling much higher GPU utilization and batch sizes than naive contiguous KV cache allocation.
- **Continuous batching**: Rather than waiting for an entire batch to finish before accepting new requests, vLLM continuously adds new requests to the running batch as sequences complete. This keeps GPU utilization high and reduces head-of-line blocking.

## Key Configuration Parameters

vLLM exposes many engine arguments. The following are the highest-impact for throughput-heavy deployments:

| Parameter | Default | Effect |
|---|---|---|
| `--tensor-parallel-size` | 1 | Number of GPUs per instance; pools KV cache and model across GPUs |
| `--max-num-seqs` | 64 | Max concurrent sequences; increase for bursty workloads |
| `--max-num-batched-tokens` | 2048 | Max total tokens in one batch; raise alongside `--max-num-seqs` |
| `--gpu-memory-utilization` | 0.90 | Fraction of HBM reserved for KV cache |

The defaults are conservative. For high-concurrency or bursty workloads, `--max-num-seqs` of 64 and `--max-num-batched-tokens` of 2048 leave most KV cache capacity unused. See [[tensor-parallelism-inference]] for the interaction between TP degree and these parameters.

## Performance Tuning

Manual tuning of these parameters is difficult because they interact non-linearly with sequence length distribution, batch size, and TP degree. Automated approaches using benchmark-driven hyperparameter search are more reliable:

- **Auto-Tune vLLM** (OpenShift): Uses GuideLLM for benchmarking and Optuna with NSGA-II for multi-objective optimization across throughput, latency, and TTFT simultaneously.
- **GuideLLM**: vLLM-project benchmarking tool for profiling serving performance under configurable synthetic load.

AI21 ran 300 optimization trials across tp ∈ {1, 2, 4, 8}, `--max-num-seqs`, and `--max-num-batched-tokens` for a 32B model on H100 SXM. The winning configuration (tp=4, `--max-num-seqs=1792`, `--max-num-batched-tokens=49152`) achieved **~2× throughput and ~2× lower latency** vs. the previous configuration from the same 8-GPU budget.
(source: Go big or go OOM: the art of scaling vLLM.md)

## Version Upgrade Impact

vLLM releases frequently and performance varies significantly across versions. Upgrading from v0.8.5 to v0.11.0 with identical configuration gave approximately **~15% throughput improvement and ~5% latency reduction** in AI21's JLM serving benchmark (32B model, H100 SXM, 2K/500 token in/out). Configuration tuning on the new version contributed ~1.8× additional throughput on top of that.

The lesson: version upgrades are worthwhile but will not rescue a misconfigured deployment.
(source: Go big or go OOM: the art of scaling vLLM.md)

## Startup Latency

vLLM instances take significant time to initialize: loading model weights onto GPU HBM, profiling memory, and compiling CUDA kernels and graphs. In practice, a new instance becomes ready in approximately **~3 minutes** for a 32B model on H100 SXM. This has direct implications for autoscaling — see [[autoscaling-llm-inference]].

## Observability

vLLM exposes Prometheus metrics. Key metrics for production monitoring:

| Metric | What it measures |
|---|---|
| `vllm:num_requests_waiting` | Queue depth — requests waiting to be scheduled |
| `vllm:request_queue_time_seconds` | Time requests spend in queue before processing |
| GPU utilization | High utilization is normal and expected; not a reliable overload signal |

## KV Cache Extensions

vLLM's Offloading Connector API (introduced ~early 2026) allows pluggable KV cache backends. [[llm-d]]'s filesystem backend uses this interface to offload KV blocks to shared storage, enabling cross-replica reuse and effectively unbounded KV cache capacity. See [[kv-cache-offloading]].

## Related pages

- [[kv-cache]]
- [[kv-cache-offloading]]
- [[tensor-parallelism-inference]]
- [[autoscaling-llm-inference]]
- [[llm-d]]
