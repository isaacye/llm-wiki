# Go Big or Go OOM: The Art of Scaling vLLM (AI21)

**Category**: paper

**Summary**: AI21's engineering post on scaling vLLM for LLM-as-a-Judge serving during GRPO online RL training, presenting a two-pronged approach — automated vLLM config tuning and queue-based Kubernetes autoscaling — that achieved ~2× throughput and ~2× lower latency from the same GPU budget.

**Sources**: Go big or go OOM: the art of scaling vLLM.md

**Last updated**: 2026-04-25

---

## Source

Blog post by Ella Neiman, AI21. Published 2026-02-05.

## Context

During training of the Jamba model family with online RL (GRPO), AI21 used LLMs-as-a-Judge (JLMs) to score freeform model outputs. JLMs are active only during the reward phase of each training step, leaving GPUs idle otherwise. To improve utilization, AI21 shared JLM deployments across multiple concurrent training jobs — but this exposed the deployment to unpredictable burst traffic from multiple sources simultaneously, causing it to buckle under load.

The GRPO setup is context; the infrastructure problem — a vLLM deployment that must handle bursty, high-concurrency traffic without OOM or latency collapse — is general and applies to any high-throughput serving scenario.

## Approach

Two complementary angles:

1. **Vertical**: Tune vLLM configuration per instance using automated hyperparameter search
2. **Horizontal**: Scale the number of instances dynamically using queue-based Kubernetes HPA

## Vertical: vLLM Configuration Tuning

### Workload Characterization

Before tuning, characterize the traffic:
- Sequence length distribution (min, max, average input and output)
- Traffic pattern (bursty vs. constant-rate)
- Optimization target (throughput vs. latency)

For bursty traffic, `--max-num-seqs` needs to be high to absorb request spikes. For constant-rate traffic, a lower value can reduce per-request latency.

### Automated Search

AI21 used **Auto-Tune vLLM** with NSGA-II (multi-objective genetic algorithm) optimizing over:
- `--tensor-parallel-size` ∈ {1, 2, 4, 8}
- `--max-num-seqs`
- `--max-num-batched-tokens`
- other vLLM engine args

Benchmark workload per trial: 2K input tokens (up to 8K), 100–1K output tokens, 2K concurrent requests, 5-minute trial timeout. 300 trials; 125 completed (rest hit OOM or timeout).

Optimization objectives: output tokens/sec (↑), requests/sec (↑), request latency (↓), TTFT (↓), inter-token latency (↓).

### Winning Configuration

**Model**: 32B dense attention  
**Hardware**: H100 SXM 80GB

Best configuration: `tp=4`, `--max-num-seqs=1792`, `--max-num-batched-tokens=49152`

Why tp=4 won:
- tp=1 → small KV cache per instance; KV exhaustion under burst traffic
- tp=8 → maximal KV cache but communication overhead dominates; single point of failure
- tp=4 → 4× pooled KV cache, manageable all-reduce cost; 2 instances from 8 GPUs

See [[tensor-parallelism-inference]] for the general principle.

### Results (vLLM v0.11.0, 4 GPUs total)

| Comparison | Throughput | Latency |
|---|---|---|
| vLLM v0.8.5 → v0.11.0 (same old config) | ~+15% | ~−5% |
| Old config → tuned config (same new vLLM) | ~+1.8× | significant reduction |
| **Old config v0.8.5 → tuned config v0.11.0** | **~2×** | **~2× lower** |

(source: Go big or go OOM: the art of scaling vLLM.md)

**Lesson**: Version upgrades are worthwhile but secondary. For this bursty throughput-heavy workload, the old settings (`--max-num-seqs=64`, `--max-num-batched-tokens=2048`, `tp=1`) were leaving most performance on the table.

## Horizontal: Queue-Based Autoscaling

### Metric Selection

Standard metrics fail for LLM inference (see [[autoscaling-llm-inference]] for full analysis). AI21 chose `vllm:num_requests_waiting` — mean queue depth across all pods — as the HPA trigger metric.

### HPA Configuration

```yaml
minReplicas: 2
maxReplicas: 10
metric: vllm:num_requests_waiting
target value: 1000
scale-down stabilization: 15 minutes
```

The 1000-request threshold was calibrated empirically to trigger scale-up before queue wait times exceed training job timeouts.

### Startup Latency

vLLM instances take **~3 minutes** to initialize (weight loading, profiling, CUDA kernel compilation). This drives both the threshold choice (forgiving enough to queue during cold start) and the scale-down window (conservative to avoid paying startup cost repeatedly).

## Key Takeaways

1. **Default vLLM settings are too conservative** for high-concurrency workloads. `--max-num-seqs=64` and `--max-num-batched-tokens=2048` are common culprits.
2. **TP degree is a KV-cache/comms tradeoff** — test it, don't assume tp=1 is optimal just because the model fits.
3. **Queue depth is the right autoscaling signal** — GPU utilization and throughput both give misleading signals.
4. **vLLM startup latency shapes autoscaling design** — ~3 minutes means thresholds and stabilization windows must be generous.
5. **Automated tuning finds non-obvious optima** — the tp=4 result was not obvious and would have been hard to discover via manual search.

## Related pages

- [[vllm]]
- [[tensor-parallelism-inference]]
- [[autoscaling-llm-inference]]
- [[kv-cache]]
