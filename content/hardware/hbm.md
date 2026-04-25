# High-Bandwidth Memory (HBM)

**Category**: hardware

**Summary**: HBM is the dominant GPU memory technology for AI workloads, offering very high bandwidth in a compact die-stacked package, but limited in absolute capacity per GPU.

**Sources**: SK Hynix proposes HBM and HBF hybrid for LLM inference.md

**Last updated**: 2026-04-25

---

## What HBM Is

High-Bandwidth Memory is a DRAM technology where multiple DRAM dies are stacked vertically (die-stacking) and connected through a silicon interposer to a GPU or accelerator. The wide interconnect between the HBM stack and the GPU die achieves very high memory bandwidth — far beyond what is possible with traditional GDDR or DDR memory attached via a standard bus.

HBM is the standard memory for high-end AI accelerators: NVIDIA H100 and B200, AMD MI300X, Google TPUs, and their successors all use HBM.

## Why HBM Matters for LLM Inference

LLM inference is heavily memory-bandwidth-bound. At each decode step, the model must load billions of weight parameters from memory to perform a single forward pass producing one token. The faster memory can supply data to the GPU cores, the higher the token throughput.

HBM's high bandwidth directly translates to higher tokens per second. This is why HBM capacity and bandwidth are first-order specs when sizing inference hardware.

## Capacity Constraints

HBM trades capacity for bandwidth density. A single H100 SXM ships with 80 GB of HBM3; a B200 ships with 192 GB of HBM3E. While large in absolute terms, these limits are increasingly strained by:

- **Long-context KV caches**: Llama-3.1-70B requires ~305 GB of KV cache for 1M tokens (source: Native KV Cache Offloading to Any Filesystem with llm-d.md). At 10M tokens, Llama 4 can require ~5.4 TB (source: SK Hynix proposes HBM and HBF hybrid for LLM inference.md).
- **Large model weights**: A 70B-parameter model in bf16 occupies ~140 GB before any KV cache.

When the working set exceeds HBM capacity, the system must spill to slower tiers — CPU DRAM, local SSD, or shared storage — incurring significant latency penalties. [[hbf]] is an emerging hardware approach that adds a higher-capacity flash tier on the same interposer to extend the effective memory space without the PCIe hop to CPU DRAM.

## HBM Generations

| Generation | Key improvement | Example products |
|---|---|---|
| HBM2 | Wider interface, higher density | V100 |
| HBM2E | Higher bandwidth and capacity vs HBM2 | A100 |
| HBM3 | ~2× bandwidth vs HBM2E | H100 |
| HBM3E | Higher capacity and bandwidth vs HBM3 | H200, B200 |

Future generations (HBM4, HBM4E) are in development but will not arrive in volume soon enough to address current long-context inference capacity constraints — a gap that motivates hybrid approaches like [[hbf]]. (source: SK Hynix proposes HBM and HBF hybrid for LLM inference.md)

## Related pages

- [[hbf]]
- [[kv-cache]]
- [[kv-cache-offloading]]
