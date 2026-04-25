# Native KV Cache Offloading to Any Filesystem with llm-d

**Category**: paper

**Summary**: Describes llm-d's filesystem (FS) backend for KV cache offloading — a POSIX-based storage connector for vLLM that enables cross-replica KV sharing and throughput stability at scale, achieving up to 16.8× faster TTFT on long prompts and sustained throughput under high concurrency.

**Sources**: Native KV Cache Offloading to Any Filesystem with llm-d.md

**Last updated**: 2026-04-25

---

## Source

Blog post by Kfir Toledo, Danny Harnik, Effi Ofer, Or Ozeri, and Guy Margalit. Published 2026-02-10 on llm-d.ai.

## Problem Statement

In a distributed inference fleet, each vLLM instance maintains its own KV cache locally. This creates two scaling problems:

1. **No cross-replica reuse**: A prefix cached on one node provides no benefit to requests routed to a different node.
2. **Capacity limits**: GPU HBM (~80 GB) and CPU DRAM (~250 GB/GPU on a high-end node) are finite. As concurrency or context length grows, the working set exceeds available memory, causing cache evictions and expensive prefill recomputation — performance collapse.

## Proposed Solution

The **llm-d FS backend** stores KV blocks as files on a shared filesystem, using vLLM's native Offloading Connector. Any filesystem supporting POSIX operations works (IBM Storage Scale, CephFS, NVMe-backed FS, object storage with FS mount). The filesystem directory acts as the KV index, making the cache persistent and accessible to all nodes connected to the same path.

Design choices:
- Fully asynchronous I/O (non-blocking main path)
- Parallelized worker threads for high-throughput transfers
- GPU DMA transfers by default to minimize compute interference

## Key Takeaway

The primary value of storage offloading is **not** faster single-request latency (storage is slower than DRAM). It is **preventing throughput collapse** when the working set outgrows GPU/CPU cache. Asynchronous I/O means storage access runs in parallel with GPU compute, so even lower-bandwidth storage can improve overall throughput at high concurrency.

## Key Numbers

**Hardware for experiments 1 and 2**: 4× NVIDIA H100, IBM Storage Scale  
**Hardware for experiment 3**: 2 decode nodes × 2× NVIDIA H100, ~10 GB/s cloud storage

| Experiment | Model | Workload | Result |
|---|---|---|---|
| Single-request TTFT | Llama-3.1-70B | Varying prompt length, cache hit | Up to **16.8× faster** vs. prefill on long prompts |
| Scalability, synthetic | Llama-3.1-70B | 16K-token prompts, 1-token decode, growing user pool | Storage sustains throughput; GPU/CPU cache collapses past capacity |
| Scalability, realistic | Llama-3.1-8B | 2K-token system prompt + 256-token question, 256-token decode, 40 QPS | Storage maintains stable TTFT + throughput as user pool grows |

Additional data point: Llama-3.1-70B requires **305 GB of KV cache for 1M tokens** (source: Native KV Cache Offloading to Any Filesystem with llm-d.md).

## Comparisons

The source claims the FS backend outperforms LMCache and Dynamo KVBM on shared storage workloads and requires fewer dependencies. No benchmark data is provided for this comparison. [unsourced]

## Limitations / Caveats

- Storage is slower than GPU or CPU memory; single-request latency is worse than memory-resident caching
- Performance depends on storage bandwidth; the experiments used IBM Storage Scale (high-end enterprise) and a ~10 GB/s cloud offering
- Results are measured on llm-d + vLLM; generalization to other serving stacks requires the Offloading Connector API

## Related pages

- [[kv-cache-offloading]]
- [[kv-cache]]
- [[llm-d]]
