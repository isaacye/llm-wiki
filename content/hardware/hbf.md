# High-Bandwidth Flash (HBF)

**Category**: hardware

**Summary**: HBF is an emerging NAND flash-based memory technology that offers HBM-scale read bandwidth with much larger capacity, designed to sit on the same GPU interposer as HBM and serve as a high-capacity extension for read-heavy workloads like KV cache storage.

**Sources**: SK Hynix proposes HBM and HBF hybrid for LLM inference.md

**Last updated**: 2026-04-25

---

## What HBF Is

High-Bandwidth Flash is a NAND flash memory device designed to connect to a GPU on the same silicon interposer as [[hbm]], using die-to-die (D2D) interconnects. It occupies the same physical tier as HBM — directly adjacent to the GPU — rather than sitting behind a PCIe bus like a local SSD or NVMe drive.

The key properties, as stated in the SK Hynix H³ IEEE paper:

**Advantages over HBM:**
- Up to **16× larger capacity** than HBM
- Designed to deliver bandwidth comparable to HBM for sequential reads

**Disadvantages vs HBM:**
- **Slower access latency**: nanoseconds (HBM) vs microseconds (HBF)
- **Lower write endurance**: approximately 100,000 write cycles
- **Higher power consumption**: up to 4× more than HBM

(source: SK Hynix proposes HBM and HBF hybrid for LLM inference.md)

Note: the source abstract describes HBF bandwidth as "HBM comparable," while the body distinguishes ns vs µs access latency. These are different metrics — peak sequential read bandwidth (GB/s) may approach HBM levels, but random access latency is significantly worse.

## The H³ Architecture

SK Hynix's **H³** (HBM + HBF Hybrid) design places both HBM stacks and HBF stacks on the same interposer as the GPU, connected daisy-chain style. Key architectural details:

- Each memory type has its own controller on its own base die
- The GPU accesses HBF *through* the HBM base die: an address decoder and router in the HBM base die splits requests between the HBM and HBF paths
- The GPU uses a **unified address space** with divided memory regions — both HBM and HBF appear as GPU main memory
- A **Latency Hiding Buffer (LHB)** — a prefetch buffer integrated into the HBM base die — compensates for NAND flash access latency by prefetching HBF data before it is needed

**Data placement strategy:**
- **HBF**: model weights and shared pre-computed (read-only) KV caches
- **HBM**: dynamically generated KV cache entries and other read-write data

This split is dictated by HBF's endurance profile: ~100K write cycles makes it unsuitable for frequently updated data but well-suited for data that is written once and read many times.

## Target Workload: Read-Only KV Caches

HBF is optimized for workloads where large amounts of data are pre-computed and then read repeatedly without modification. [[cache-augmented-generation]] (CAG) is the primary target use case: the full context is materialized as a pre-computed KV cache that all requests read but never write.

For such workloads, HBF's write endurance limitation is not a practical constraint — the cache is written once during setup and read across potentially millions of inference requests.

## Key Numbers

All results from simulation: Nvidia B200 GPU + 8× HBM3E stacks + 8× HBF stacks vs. B200 + 8× HBM3E only.
(source: SK Hynix proposes HBM and HBF hybrid for LLM inference.md)

| Metric | H³ vs HBM-only |
|---|---|
| Tokens/sec at 1M token KV cache | **1.25×** higher |
| Tokens/sec at 10M token KV cache | **6.14×** higher |
| Throughput per watt | **2.69×** improvement |
| Simultaneous queries at 10M token KV cache | **18.8×** more |
| GPU reduction for equivalent workload | 32 GPUs → 2 GPUs |

The gains scale with context length: at 1M tokens, much of the KV cache still fits in HBM, so the benefit is modest. At 10M tokens, HBM-only systems are severely memory-constrained and H³ provides dramatic gains.

## Comparison to Software Storage Offloading

Both HBF and software-based KV cache offloading (e.g. [[kv-cache-offloading]], [[llm-d]]) address the same root problem — HBM capacity limits — but from different layers:

| Approach | Latency | Capacity | Cross-node sharing | Deployment |
|---|---|---|---|---|
| HBF (H³) | µs (on-interposer) | up to 16× HBM | No (per-GPU) | Hardware; requires H³-equipped GPUs |
| Shared storage (llm-d FS) | ms (network/PCIe) | Effectively unbounded | Yes | Software; works with existing hardware |

HBF provides lower latency than storage offloading but does not enable cross-node KV sharing. The two approaches are complementary for different scales and constraints.

## Related pages

- [[hbm]]
- [[kv-cache]]
- [[kv-cache-offloading]]
- [[cache-augmented-generation]]
- [[sk-hynix-h3]]
