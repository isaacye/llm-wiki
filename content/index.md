# LLM Infra Wiki — Index

## hardware/

- [hbm](hardware/hbm.md) — High-Bandwidth Memory: the dominant GPU memory technology for AI, its bandwidth advantages, and capacity constraints at long context lengths
- [hbf](hardware/hbf.md) — High-Bandwidth Flash: emerging on-interposer NAND flash offering up to 16× HBM capacity at µs latency; SK Hynix H³ architecture

## inference/

- [kv-cache](inference/kv-cache.md) — What the KV cache is, why it matters, and the memory hierarchy (HBM → HBF → DRAM → storage)
- [kv-cache-offloading](inference/kv-cache-offloading.md) — Offloading KV tensors to CPU DRAM or shared storage to scale cache capacity and enable cross-replica reuse
- [cache-augmented-generation](inference/cache-augmented-generation.md) — Inference pattern where a full context is pre-computed into a shared read-only KV cache, eliminating per-request prefill of the context
- [tensor-parallelism-inference](inference/tensor-parallelism-inference.md) — TP degree as a KV-cache-capacity vs. communication-overhead tradeoff; why tp=1 can be wrong for bursty workloads

## ops/

- [autoscaling-llm-inference](ops/autoscaling-llm-inference.md) — Why GPU utilization and throughput fail as autoscaling signals; queue-depth metrics and slow-startup-aware HPA design for vLLM

## system/

- [vllm](system/vllm.md) — Open-source LLM inference engine (PagedAttention, continuous batching); configuration tuning, versioning, and observability
- [llm-d](system/llm-d.md) — Open-source distributed inference platform built on vLLM, with cross-node KV sharing and storage offloading

## paper/

- [llm-d-fs-kv-offloading](paper/llm-d-fs-kv-offloading.md) — llm-d FS backend: POSIX-based KV cache offloading to shared storage; up to 16.8× faster TTFT and sustained throughput at scale
- [sk-hynix-h3](paper/sk-hynix-h3.md) — H³ hybrid HBM+HBF architecture: 6.14× higher throughput and 2.69× better perf/watt vs HBM-only at 10M token KV cache (simulation)
- [ai21-scaling-vllm](paper/ai21-scaling-vllm.md) — AI21's two-pronged vLLM scaling: config tuning (tp=4 wins, 2× throughput) + queue-based Kubernetes autoscaling
