# KV Cache Offloading

**Category**: inference

**Summary**: KV cache offloading moves KV tensors from GPU HBM to lower tiers (CPU DRAM or shared storage) to increase effective cache capacity, enable cross-replica reuse, and maintain throughput at scale.

**Sources**: Native KV Cache Offloading to Any Filesystem with llm-d.md

**Last updated**: 2026-04-25

---

## The Problem

GPU HBM is fast but small. As concurrency or context length grows, the KV cache working set exceeds available GPU memory. Without offloading, the system must evict cached entries and recompute them via prefill on the next cache miss — at high concurrency, this causes **performance collapse**: throughput drops sharply because most requests incur full prefill cost.

CPU DRAM offloading delays this collapse (a high-end node with 2 TB DRAM across 8 GPUs gives ~250 GB DRAM per GPU vs. ~80 GB HBM) but doesn't eliminate it. Both memory tiers are limited to a single node, so cached data cannot be shared across replicas in a distributed fleet, and cache is lost on pod restart or rescheduling.

## Storage Offloading

Shared storage (NFS, Lustre, CephFS, IBM Storage Scale, NVMe with FS mount) addresses both problems:

- **Scale**: Storage capacity is orders of magnitude larger than memory and costs far less per GB, enabling a working set that grows nearly without bound.
- **Cross-replica sharing**: All nodes connected to the same shared filesystem can read and write the same KV blocks. A new node joining a cluster can immediately benefit from cached entries written by other nodes — no warm-up period needed.
- **Persistence**: KV data survives pod restarts, rescheduling, and node failures (subject to the storage system's durability guarantees). Cache is not lost during scale-down events.

### Trade-offs

Storage is slower than DRAM. Loading KV blocks from shared storage involves an additional hop through CPU DRAM before reaching GPU HBM, adding latency. For a **single request** in isolation, GPU or CPU caching will always be faster if the data fits.

The value of storage offloading is in **sustained throughput at scale**: at high concurrency with a large user working set, storage-backed caching maintains stable TTFT and throughput where memory-only caching collapses.

## llm-d FS Backend

The [[llm-d]] filesystem (FS) backend is a concrete implementation of storage KV offloading. It plugs into vLLM's native Offloading Connector and stores KV blocks as files on a shared filesystem using standard POSIX operations. Key design choices:

- **Fully asynchronous I/O**: Reads and writes do not block the main inference path, freeing GPU cycles for compute.
- **Parallelized transfers**: Worker threads run I/O in parallel to maximize storage bandwidth and reduce tail latency.
- **GPU DMA by default**: Transfers use GPU DMA to minimize interference with compute kernels.
- **Filesystem-agnostic**: Any filesystem supporting POSIX semantics works — including IBM Storage Scale, CephFS, and locally-mounted NVMe.

Compared to alternatives (LMCache, Dynamo KVBM), the FS backend claims simpler deployment (vLLM + llm-d as the only dependencies) and improved performance over state-of-the-art shared storage connectors. [unsourced — no benchmark data provided in source]

## Key Numbers

All measurements from: Native KV Cache Offloading to Any Filesystem with llm-d.md

**Single-request TTFT speedup vs. prefill (cache hit):**
- Hardware: 4× NVIDIA H100, IBM Storage Scale
- Model: Llama-3.1-70B
- Batch size: single request
- Result: up to **16.8× faster TTFT** vs. recomputing prefill, for long prompts
- Note: GPU and CPU memory caches still faster than storage for single-request workloads

**Scalability — synthetic workload:**
- Hardware: 4× NVIDIA H100, IBM Storage Scale
- Model: Llama-3.1-70B
- Workload: 16K-token requests from a growing user pool; all prompts previously seen; 1-token decode
- Result: Storage caching sustains throughput as users scale past GPU/CPU memory limits; memory-only caching shows sharp throughput collapse beyond its capacity

**Scalability — realistic mixed workload:**
- Hardware: 2 nodes, each with 2× NVIDIA H100; ~10 GB/s cloud storage
- Model: Llama-3.1-8B
- Workload: 2K-token system prompt + 256-token question, 256-token decode, 40 QPS, variable user pool
- Result: Storage offloading maintains stable throughput and TTFT as user pool grows; asynchronous storage use frees GPU for prefill/decode, achieving higher throughput than synchronous alternatives

## Tiered Caching Strategy

The right architecture stacks all three tiers:

1. **GPU HBM** — fastest; for the current batch's working set
2. **CPU DRAM** — second tier; extend capacity within the node without storage latency
3. **Shared storage** — third tier; catch the long tail of the working set, enable cross-replica reuse

CPU offloading and request routing (send a request to the replica that already holds its prefix in memory) remain valuable optimizations even when storage is available. Storage complements rather than replaces the faster tiers.

## Related pages

- [[kv-cache]]
- [[llm-d]]
