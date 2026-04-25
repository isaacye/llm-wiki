# KV Cache

**Category**: inference

**Summary**: The key-value cache stores intermediate attention tensors from the prefill stage so they can be reused during decoding, avoiding redundant computation for previously seen tokens.

**Sources**: Native KV Cache Offloading to Any Filesystem with llm-d.md; SK Hynix proposes HBM and HBF hybrid for LLM inference.md

**Last updated**: 2026-04-25

---

## What the KV Cache Is

Transformer inference has two stages:

1. **Prefill**: The model processes the entire input prompt in parallel, computing key (K) and value (V) tensors for every attention layer and every input token. This is compute-intensive and scales with prompt length.
2. **Decode**: The model generates output tokens one at a time. At each step it attends over all prior tokens — but their K/V tensors have already been computed. The KV cache stores these tensors so decode can reuse them without repeating the prefill computation.

Without a KV cache, every decode step would require reprocessing the full context from scratch, making autoregressive generation prohibitively slow.

## Why KV Cache Size Matters

KV cache memory usage grows with:
- **Context length** — each additional token adds K/V tensors for every layer
- **Batch size / concurrency** — each inflight request has its own KV state
- **Model size** — larger hidden dimensions and more layers mean larger per-token KV tensors

KV cache size grows quickly with context length and model size. Two reference points:
- Llama-3.1-70B: ~**305 GB** for 1M tokens (source: Native KV Cache Offloading to Any Filesystem with llm-d.md)
- Llama 4 at 10M token sequences: ~**5.4 TB** (source: SK Hynix proposes HBM and HBF hybrid for LLM inference.md)

This quickly exhausts GPU HBM, which typically tops out at 80–192 GB per GPU. Even with CPU DRAM offloading (e.g. 250 GB per GPU on an 8-GPU node with 2 TB DRAM), memory is finite. At scale — many concurrent users, long contexts, or large user working sets — memory-resident KV caches fill up and cache evictions cause expensive prefill re-computation.

## KV Cache Reuse

When multiple requests share a common prefix — a system prompt, a reference document, an agentic loop preamble — their KV tensors for that prefix are identical. If the system detects the match, it can skip prefilling the shared prefix entirely and serve from cache. This is called **prefix caching** or **prompt caching**.

High-value reuse scenarios:
- Shared system prompts across many users
- RAG pipelines where the same document is embedded repeatedly
- Multi-turn conversations (each turn extends the same prefix)
- Agentic loops that revisit the same context

Reuse only works if the cached KV tensors are accessible to the request being served. In a single-instance deployment this is straightforward. In a distributed fleet it requires either routing (send the request to the node that holds the cache) or shared storage.

## Memory Hierarchy for KV Cache

Modern deployments use a tiered approach:

| Tier | Typical capacity | Access latency | Notes |
|---|---|---|---|
| GPU HBM | 80–192 GB/GPU | nanoseconds | Fastest; directly used by compute kernels |
| HBF (on-interposer flash) | up to 16× HBM | microseconds | Emerging; on same interposer as GPU; read-heavy workloads only — see [[hbf]] |
| CPU DRAM | 100s of GB/node | microseconds | Offloaded via PCIe; vLLM supports this natively |
| Shared storage (NFS, Lustre, CephFS) | Effectively unbounded | milliseconds | Enables cross-replica reuse and persistence |

Each tier trades off speed for capacity and cost. The optimal strategy depends on workload: single-request latency favors higher tiers; large-scale multi-user throughput may require storage-backed caching to avoid performance collapse. [[hbf]] is an emerging hardware tier that sits between HBM and CPU DRAM on the interposer. See [[kv-cache-offloading]] for details on software storage offloading.

## Related pages

- [[kv-cache-offloading]]
- [[cache-augmented-generation]]
- [[hbf]]
- [[hbm]]
- [[llm-d]]
