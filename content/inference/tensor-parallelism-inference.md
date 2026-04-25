# Tensor Parallelism for Inference

**Category**: inference

**Summary**: Tensor parallelism (TP) splits model weight matrices across multiple GPUs, enabling larger models and larger KV caches per instance — but communication overhead grows with TP degree, making the optimal choice a workload-dependent tradeoff rather than a simple "use the minimum to fit the model" decision.

**Sources**: Go big or go OOM: the art of scaling vLLM.md

**Last updated**: 2026-04-25

---

## What Tensor Parallelism Does in Inference

In tensor parallelism, each linear layer's weight matrix is sharded across N GPUs. Each GPU holds 1/N of the weights and processes 1/N of the activations; results are combined via an all-reduce collective after each layer. For inference, this has two effects:

1. **Pooled HBM**: The KV cache is distributed across all TP GPUs. A tp=4 instance has 4× the KV cache capacity of a tp=1 instance (assuming the model itself fits on a single GPU). This directly determines how many concurrent sequences the instance can hold.
2. **Communication cost**: Every layer requires an all-reduce across all TP GPUs. At tp=8, this overhead becomes significant, especially for smaller sequence batches where the compute-to-communication ratio is low.

## The Non-Obvious Tradeoff

A common assumption: if the model fits on one GPU, use tp=1 to avoid communication overhead. This is wrong for bursty or high-concurrency workloads.

At tp=1, each instance has a small KV cache budget. Under bursty load — many requests arriving simultaneously — the instance quickly exhausts its KV cache capacity and must queue or preempt sequences. The effective throughput collapses not because of compute, but because of memory pressure.

Increasing TP degree pools memory across GPUs, allowing far more concurrent sequences and dramatically improving throughput under load. The counter-pressure is communication overhead, which grows with TP degree and eventually dominates.

The optimal TP degree sits at the crossover where pooled KV cache capacity provides diminishing returns relative to the all-reduce overhead.

## Empirical Example

AI21 tested tp ∈ {1, 2, 4, 8} for a 32B dense attention model on H100 SXM 80GB, benchmarking a bursty workload with 2K–8K input tokens and 100–1K output tokens at up to 2K concurrent requests. Comparing at fixed GPU budget (8 GPUs total, so tp=4 gives 2 instances, tp=1 gives 8 instances, etc.):

- **tp=1** (8 instances): limited KV cache per instance; poor throughput under bursty load
- **tp=2** (4 instances): better, but KV cache still insufficient for peak concurrency
- **tp=4** (2 instances): **optimal** — sufficient KV cache capacity, manageable communication cost
- **tp=8** (1 instance): single instance with maximum KV cache, but communication overhead reduces throughput; no redundancy

Combined with config tuning (`--max-num-seqs=1792`, `--max-num-batched-tokens=49152`), the tp=4 configuration achieved roughly **2× throughput and 2× lower latency** vs. the original tp=1 setup, from the same 8-GPU budget.
(source: Go big or go OOM: the art of scaling vLLM.md)

Note: the tp=4 result is specific to this model, hardware, and workload. The general principle — test multiple TP degrees rather than defaulting to the minimum that fits — applies broadly.

## Key vLLM Parameters Interacting with TP

When tuning TP degree, these parameters must be co-tuned:

- **`--tensor-parallel-size`**: Sets the TP degree. Determines the number of GPUs per instance and the KV cache pool size.
- **`--max-num-seqs`**: Maximum concurrent sequences per instance. Must be large enough to use the pooled KV cache; the default (64) is often far too conservative for bursty traffic.
- **`--max-num-batched-tokens`**: Maximum total tokens across all sequences in one batch. The default (2048) is similarly conservative. At tp=4 with large KV cache, this should be much higher (e.g. 49152).

Raising `--max-num-seqs` and `--max-num-batched-tokens` without increasing TP degree can cause OOM. They should be tuned together.

## Deployment-Level Throughput Formula

When comparing TP configurations at a fixed GPU budget:

```
num_instances = total_gpus / tensor_parallel_size
total_throughput = num_instances × throughput_per_instance
```

A configuration that doubles per-instance throughput but halves the number of instances is neutral at the deployment level. The win from larger TP comes from the non-linear improvement in per-instance throughput when KV cache pressure is relieved — this needs to be measured, not assumed.

## Related pages

- [[vllm]]
- [[kv-cache]]
- [[autoscaling-llm-inference]]
