# Cache-Augmented Generation (CAG)

**Category**: inference

**Summary**: CAG is an inference pattern where the full context (document, knowledge base, or system state) is pre-computed into a KV cache before serving begins, making all inference requests purely read operations against a shared, static cache.

**Sources**: SK Hynix proposes HBM and HBF hybrid for LLM inference.md

**Last updated**: 2026-04-25

---

## What CAG Is

In standard retrieval-augmented generation (RAG), relevant context is retrieved at query time and included in the prompt, which is then prefilled per request. In Cache-Augmented Generation, the context is instead **pre-computed into a KV cache once** before any queries arrive. When a request comes in, the model reads the pre-computed KV cache and performs only the incremental computation for the new query tokens — no retrieval and no re-prefill of the shared context.

The defining property of CAG from an infrastructure perspective: **the shared KV cache is read-only**. Once written, it is never modified — only read across all incoming requests.

## Why CAG Matters for Infrastructure

The read-only nature of the CAG KV cache has several important infrastructure implications:

**Memory placement**: Read-only data can be placed in storage media with limited write endurance but very high read throughput — such as [[hbf]] (High-Bandwidth Flash). HBF's ~100K write cycle limit is not a constraint when the cache is written once and read millions of times.

**Cross-replica sharing**: A pre-computed KV cache can be loaded onto every node in a serving fleet from shared storage, enabling all replicas to benefit immediately without per-replica warm-up. This is a natural fit for software offloading systems like [[llm-d]].

**Scale**: CAG workloads can involve very large contexts. Llama 4 supports up to 10M token sequence lengths, which can require a **5.4 TB KV cache** (source: SK Hynix proposes HBM and HBF hybrid for LLM inference.md). This far exceeds any single GPU's HBM capacity and requires either multi-GPU distribution or a tiered storage approach.

**No prefill cost at serving time**: Because the shared prefix is already cached, query latency does not grow with context length for the cached portion — only the incremental query tokens are prefilled per request.

## CAG vs RAG

| | RAG | CAG |
|---|---|---|
| Context computation | Per-request (retrieval + prefill) | Once (pre-compute into KV cache) |
| KV cache state | Dynamic, per-request | Static, shared across all requests |
| Latency profile | Includes retrieval + prefill per query | Minimal per-query prefill |
| Context size | Bounded by what fits in one prompt | Can be very large (full corpus) |
| Infrastructure fit | Standard serving | Requires large, fast KV cache storage |

## Hardware and Software Approaches to CAG at Scale

At large context sizes, CAG requires purpose-built infrastructure to serve the shared KV cache efficiently:

- **[[hbf]]**: On-interposer flash gives µs-latency access to a KV cache up to 16× larger than HBM, without a PCIe hop. Suited for per-GPU very large read-only caches.
- **Shared storage offloading** ([[kv-cache-offloading]], [[llm-d]]): Puts the KV cache on a shared filesystem accessible to all nodes in the cluster. Enables cross-replica reuse at the cost of higher (ms-range) access latency.

## Related pages

- [[kv-cache]]
- [[kv-cache-offloading]]
- [[hbf]]
- [[llm-d]]
- [[sk-hynix-h3]]
