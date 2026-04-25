# SK Hynix H³: HBM and HBF Hybrid for LLM Inference

**Category**: paper

**Summary**: SK Hynix's H³ architecture combines HBM and High-Bandwidth Flash (HBF) on a single GPU interposer, using a unified address space to serve read-only data (model weights, pre-computed KV caches) from high-capacity flash while keeping dynamic data in HBM — achieving up to 6.14× higher throughput and 2.69× better throughput-per-watt vs HBM-only at 10M token context lengths.

**Sources**: SK Hynix proposes HBM and HBF hybrid for LLM inference.md

**Last updated**: 2026-04-25

---

## Source

IEEE paper by SK Hynix (authors not individually named in the blog source). Covered by Chris Mellor in Blocks & Files, published 2026-02-17. The IEEE paper is behind a paywall ($36 for non-members).

## Problem Statement

HBM capacity is a hard ceiling for long-context LLM inference. KV cache size scales with sequence length and concurrency:

- Llama-3.1-70B: ~305 GB for 1M tokens (source: Native KV Cache Offloading to Any Filesystem with llm-d.md)
- Llama 4 (up to 10M token sequences): ~5.4 TB KV cache (source: SK Hynix proposes HBM and HBF hybrid for LLM inference.md)

At these scales, HBM-only systems require dozens of GPUs just to hold the KV cache. Future HBM generations will eventually raise capacity, but not on a timeline that addresses current demand.

Existing mitigations — CPU DRAM offloading, NVMe SSD via Nvidia ICMSP — require a PCIe bus crossing, adding latency and bandwidth constraints.

## Proposed Solution: H³

H³ places both HBM stacks and HBF (High-Bandwidth Flash) stacks on the same interposer as the GPU, eliminating the PCIe hop. Key design elements:

- **Unified address space**: GPU sees HBM and HBF as a contiguous memory space with distinct regions
- **Access routing**: An address decoder and router in the HBM base die directs requests to either HBM or HBF
- **Latency Hiding Buffer (LHB)**: A prefetch buffer integrated into the HBM base die absorbs HBF's access latency (µs vs HBM's ns) for sequential access patterns
- **Data placement**: Read-only data (weights, pre-computed KV caches) → HBF; dynamic data (generated KV cache entries, activations) → HBM

HBF properties vs HBM:
- Up to 16× larger capacity
- Comparable peak read bandwidth (sequential)
- Slower latency: nanoseconds (HBM) vs microseconds (HBF)
- ~100K write cycle endurance (limits to read-heavy data)
- Up to 4× higher power consumption

## Key Numbers

All results from simulation: Nvidia B200 + 8× HBM3E + 8× HBF vs. B200 + 8× HBM3E only.
(source: SK Hynix proposes HBM and HBF hybrid for LLM inference.md)

| Metric | H³ vs HBM-only |
|---|---|
| Tokens/sec at 1M token KV cache | **1.25×** higher |
| Tokens/sec at 10M token KV cache | **6.14×** higher |
| Throughput per watt | **2.69×** improvement |
| Batch size at 10M token KV cache | **18.8×** more simultaneous queries |
| GPU reduction for equivalent workload | 32 GPUs → 2 GPUs |

The modest gain at 1M tokens (1.25×) vs the large gain at 10M tokens (6.14×) reflects that HBM-only systems are not yet memory-constrained at 1M tokens but are severely constrained at 10M tokens.

## Primary Target Workload: CAG

The H³ paper specifically highlights [[cache-augmented-generation]] (CAG) as the ideal use case. In CAG, a large context is pre-computed into a shared KV cache that is read-only at serving time — which perfectly fits HBF's endurance profile (~100K writes, unlimited reads).

## Caveats

- **Simulation only**: Results are from simulation, not measured on real hardware. HBF-equipped GPUs are not yet commercially available as of the source date (2026-02).
- **Read-only restriction**: HBF's write endurance makes it unsuitable for workloads with frequent cache updates. Dynamic KV cache entries from ongoing conversations must stay in HBM.
- **No cross-node sharing**: H³ extends the per-GPU memory space but does not enable KV cache sharing across nodes. Software offloading approaches like [[llm-d]] serve different use cases at the cluster level.
- **Power**: 4× higher power vs HBM is a significant cost and thermal consideration for dense deployments.

## Relation to Existing Wiki

This source extends the KV cache memory hierarchy in [[kv-cache]] with a new tier between HBM and CPU DRAM: on-interposer flash (HBF). It is complementary to the [[kv-cache-offloading]] approach covered by the llm-d source — hardware-level capacity extension vs. software-level shared storage.

## Related pages

- [[hbf]]
- [[hbm]]
- [[kv-cache]]
- [[cache-augmented-generation]]
- [[kv-cache-offloading]]
